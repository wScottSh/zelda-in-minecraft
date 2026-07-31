# Git and GitHub scale limits at millions of chunk files

Research note for [issue #5](https://github.com/wScottSh/zelda-in-minecraft/issues/5), under map [#1](https://github.com/wScottSh/zelda-in-minecraft/issues/1).

Every claim below cites a primary source: Git's own documentation and release notes, the Git
source tree, GitHub's published limits, and GitHub's own `git-sizer` thresholds. Where no
first-party number exists, this note says so rather than repeating folklore.

**Status**: research only. No decision is made here; the ADR is downstream.

---

## 0. TL;DR — the thresholds

Planning unit: one Minecraft chunk stored as one file (see [§1](#1-the-corpus-budget)),
averaging ~20 KiB of already-zlib-compressed Anvil data.

| Topology | Stops working at | What breaks first |
| --- | --- | --- |
| One monorepo, full clone | **~50k chunks** (1 GiB) comfortable, **~500k chunks** (10 GiB) at GitHub's stated ceiling | Repo **bytes**, not file count. GitHub's on-disk recommendation, then clone time for newcomers |
| One monorepo + sparse-checkout | Same ceiling — sparse-checkout shrinks the *worktree*, not the *repo* | Identical byte wall. Sparse-checkout alone fetches every object |
| One monorepo + partial clone (`blob:none`) + sparse-checkout | **~500k–1.5M chunks** of lifetime history | `uniqueBlobCount` and total pack bytes on the **server** side; the client is fine |
| One repo per game + submodules | **~500k chunks per game repo**, ~20 repos | Byte wall per repo — but see [§6](#6-topology-evaluation): submodules **break the per-chunk cherry-pick constraint** |
| One repo + sidecar content store | Not bounded by Git | Git holds only manifests; the store holds bytes. Loses per-chunk history *in Git* unless the manifest is content-addressed |

The single most important finding: **the binding constraint is bytes, not file count.** Chunk
data is already zlib-compressed, so Git's own compression and delta encoding recover almost
nothing ([§3](#3-packfiles-against-incompressible-blobs)). A repo of N chunks costs ~N × 20 KiB
on disk, *plus the same again for every rewrite of every chunk over history*. File-count
mitigations (sparse index, fsmonitor, untracked cache) fix `git status` latency; none of them
move the byte wall.

### Minimum Git versions

| Feature | Min version |
| --- | --- |
| `core.untrackedCache` | 2.5 (config UI 2.8) |
| Partial clone (`blob:none`) | 2.17 |
| `--filter=tree:0` | 2.20 |
| `feature.manyFiles`; `core.commitGraph` on by default | 2.24 |
| `git sparse-checkout` builtin + cone mode | 2.25 |
| `git maintenance` | 2.29 |
| `git repack --geometric` | 2.32 |
| Sparse index (`index.sparse`) format | 2.32 |
| Multi-pack-index bitmaps | 2.34 |
| Sparse index for `add`/`merge`/`rebase`/`cherry-pick` | 2.34 |
| Cruft packs (`git repack --cruft`); built-in fsmonitor (**Windows/macOS**) | 2.37 |
| `scalar` in-tree | 2.38 |
| `index.skipHash` | 2.40 |
| **Built-in fsmonitor on Linux** (inotify) | **2.55** |

Sourced per-feature in the sections below. **Git 2.37 is the practical floor** for this workload
and **2.55 if the host is Linux and you want the built-in fsmonitor** — before 2.55 that needs a
Watchman hook instead. The 2.54 installed on this machine covers everything except Linux
fsmonitor.

---

## 1. The corpus budget

### Chunk geometry

- A Minecraft chunk is **16×16 blocks**; a region file stores **32×32 chunks = 1,024 chunks**,
  covering 512×512 blocks ([Minecraft Wiki, Region file format](https://minecraft.wiki/w/Region_file_format)).
- At 1:1 scale (1 block = 1 m), **1 km² ≈ 3,814 chunks**.

### Chunk bytes

- Chunk payloads inside a region file are **zlib-compressed NBT** (RFC1950) — the scheme the
  official client uses; LZ4 was added in 24w04a and a custom scheme in 24w05a
  ([Region file format](https://minecraft.wiki/w/Region_file_format)).
- A region file is **4 KiB sector-aligned**, and a chunk is capped at **1 MiB (256 sectors)**
  inside the region; above that the payload moves to an external `c.<x>.<z>.mcc` file
  ([Region file format](https://minecraft.wiki/w/Region_file_format)).

So a per-chunk file is bounded above at ~1 MiB, and in practice runs from a few KiB (ocean,
flat terrain) to tens of KiB (varied terrain) to 100 KiB+ (dense player building). **This note
plans on 20 KiB average.** That figure is an assumption, not a cited measurement — it should be
falsified with a prototype against real pregenerated Zelda terrain before any ADR relies on it.

### Corpus scale

Using ~3,814 chunks/km², an 80 km² overworld is **~305,000 chunks** for a single map, before
sky or underground layers. Across the mainline series at 1:1 the corpus is plausibly **2–5M
chunks**, consistent with issue #1's "millions of chunks". This note uses **3M chunks** as the
planning number, i.e. **~60 GB of chunk bytes for one snapshot with zero history**.

Hold that number against GitHub's limits in [§5](#5-githubs-published-limits): it is **6× the
stated on-disk maximum for a whole repository**, at a single commit.

---

## 2. Index scaling: what degrades first

### `git status` degrades first, and worst

It pays two O(n) costs on every invocation: `refresh_index` (lstat every tracked file) and the
untracked-file walk. GitHub's published measurements
([Improve Git monorepo performance with a file system monitor](https://github.blog/engineering/infrastructure/improve-git-monorepo-performance-with-a-file-system-monitor/)):

**Full `git status` on a clean worktree:**

| Worktree | Files | No FSMonitor | FSMonitor + untracked cache |
| --- | --- | --- | --- |
| Chromium | 393k | 17.6 s | 0.827 s |
| Synthetic | 1M | 41.1 s | 0.590 s |
| Synthetic | 2M | **85.1 s** | 0.750 s |

**`refresh_index` phase alone:**

| Worktree | Files | lstat only | + preload threads | + FSMonitor |
| --- | --- | --- | --- | --- |
| Chromium | 393k | 26.9 s | 12.3 s | 0.024 s |
| Synthetic | 1M | 66.9 s | 30.2 s | 0.050 s |
| Synthetic | 2M | **136.6 s** | 73.2 s | 0.096 s |

`refresh_index` scales **linearly in file count** (26.9 → 66.9 → 136.6 s). The untracked search
plateaus instead (10.5 → 11.2 s), because it tracks **directory** count, not file count — both
synthetic repos had 111k directories. For a chunk repo, that means fan-out width is a real tuning
knob independent of total file count.

At 3.5M files Microsoft reported `git status` ≈ **10 minutes**, `git checkout` up to **3 hours**,
`git clone` **12+ hours** on the Windows repo before VFS
([Announcing GVFS](https://devblogs.microsoft.com/devops/announcing-gvfs-git-virtual-file-system/)).

**Ordering: `status` → `add`/`commit` → `checkout`.** At 2.1M paths, `git status` 3.167 s and
`git add` 3.076 s ([sparse-index RFC cover letter](https://www.spinics.net/lists/git/msg398900.html)).
`checkout` degrades on file writes. **No published wall-clock numbers found** for `git gc` or
`git grep` as a function of tracked-file count — those scale with object count and worktree
content respectively, not with N at HEAD.

### The index file itself

Per-entry cost is ~62 fixed bytes (SHA-1) plus path plus padding
([gitformat-index](https://raw.githubusercontent.com/git/git/master/Documentation/gitformat-index.adoc)).
Measured sizes:

| Files | Index size |
| --- | --- |
| ~2.1M paths | **~186 MB** ([sparse-index RFC](https://www.spinics.net/lists/git/msg398900.html)) |
| ~2M | **180 MB**, vs **<10 MB** sparse ([GitHub](https://github.blog/open-source/git/make-your-monorepo-feel-small-with-gits-sparse-index/)) |
| 3M+ (Windows) | **400 MB**, → **250 MB** with v4 ([Introducing Scalar](https://devblogs.microsoft.com/devops/introducing-scalar/)) |

**The whole index is rewritten on every mutating command.** Upstream confirms this framing when
motivating split index: it "aims at reducing the time it takes to **repeatedly write these
indexes**" ([git-update-index](https://git-scm.com/docs/git-update-index)), and Git 2.1's notes
cite the "I/O cost of rewriting a large index when only small part of the working tree changes"
([RelNotes 2.1.0](https://raw.githubusercontent.com/git/git/master/Documentation/RelNotes/2.1.0.adoc)).
A trailing hash over the whole file is a second O(n) pass — hence `index.skipHash` (Git **2.40**),
which skips it to "accelerate Git commands that manipulate the index"
([config/index.adoc](https://raw.githubusercontent.com/git/git/master/Documentation/config/index.adoc)).

Index **v4** adds path prefix compression and drops post-path padding
([gitformat-index](https://raw.githubusercontent.com/git/git/master/Documentation/gitformat-index.adoc)),
worth **~37.5%** on Microsoft's real 3M-entry index. It is stable since 2012 but still not the
upstream default, blocked on JGit support; it costs ~2% more CPU on read
([patchwork: index format default to v4](https://patchwork.kernel.org/project/git/patch/56374128136fe9377503d446daf98e67847194aa.1537823728.git.gitgitgadget@gmail.com/)).
`index.version` "does not affect existing repositories" — converting needs
`git update-index --index-version 4`.

### What each mechanism buys, and its version

| Mechanism | Min version | Buys | Caveat |
| --- | --- | --- | --- |
| `core.untrackedCache` | **2.5** (config UI 2.8) | ~2× on untracked walk | Needs FS that updates directory mtime; test with `git update-index --test-untracked-cache` |
| `core.splitIndex` | 2.1 (config 2.13) | Avoids full index rewrite | **Mutually exclusive with sparse index**; no published benchmark; recent bugs |
| fsmonitor **hook** (Watchman) | 2.16-ish | See table above | External daemon |
| fsmonitor **built-in daemon** | **2.37** — **Windows/macOS only** | 85.1 s → 0.750 s at 2M files | **Linux support only landed in 2.55**, via inotify |
| `git sparse-checkout` + cone | **2.25** | Shrinks worktree | Non-cone patterns took **40 min** to evaluate; cone made it 3–4 s |
| **Sparse index** (`index.sparse`) | **2.32** format, **2.34** for add/merge/rebase/cherry-pick, ~**2.37** broadly | Index ops go **O(HEAD) → O(Populated)** | Needs cone mode; unconverted commands call `ensure_full_index()` and are **worse than full index** |
| `sparse.expectFilesOutsideOfPatterns` | ~2.36 | Removes an O(HEAD) scan | For virtual filesystems |
| `core.commitGraph` | default since **2.24** | `git log --graph` 6.103 s → 0.009 s | Scales with **history**, not file count — does nothing for `status` |
| `feature.manyFiles` | 2.24 | Sets `index.version=4`, `index.skipHash=true`, `core.untrackedCache=true` | **Does NOT enable fsmonitor, sparse index, sparse-checkout, or split index** |
| `scalar` in-tree | **2.38** | Partial clone + sparse-checkout + maintenance by default | Deliberately sets `feature.manyFiles=false` and sets validated knobs individually |

Sources: [RelNotes 2.5](https://raw.githubusercontent.com/git/git/master/Documentation/RelNotes/2.5.0.adoc),
[2.13](https://raw.githubusercontent.com/git/git/master/Documentation/RelNotes/2.13.0.adoc),
[2.40](https://raw.githubusercontent.com/git/git/master/Documentation/RelNotes/2.40.0.adoc),
[config/feature.adoc](https://raw.githubusercontent.com/git/git/master/Documentation/config/feature.adoc),
[sparse-index](https://git-scm.com/docs/sparse-index),
[git-fsmonitor--daemon](https://git-scm.com/docs/git-fsmonitor--daemon),
[scalar.c](https://raw.githubusercontent.com/git/git/master/scalar.c),
[Highlights from Git 2.37](https://github.blog/open-source/git/highlights-from-git-2-37/),
[The Story of Scalar](https://github.blog/open-source/git/the-story-of-scalar/),
[What's new in Git 2.55](https://about.gitlab.com/blog/whats-new-in-git-2-55-0/).

**Sparse index payoff**, on ~2.1M paths with ~68k populated
([RFC cover letter](https://www.spinics.net/lists/git/msg398900.html)):

| | Full index | Sparse index |
| --- | --- | --- |
| Index size | ~186 MB | **~5.5 MB** |
| `git status` | 3.167 s | **239.5 ms** |
| `git add` | 3.076 s | **218.0 ms** |

Two caveats that matter operationally:

1. **fsmonitor on Linux requires Git 2.55.** Before that, `core.fsmonitor=true` does nothing on
   Linux and a Watchman hook is required. If the server is Linux — which for a self-hosted
   Minecraft server it will be — this is the single most version-sensitive item in this note. It
   also needs **one inotify watch per directory**, and the usual
   `fs.inotify.max_user_watches` default of 8192 must be raised
   ([git-fsmonitor--daemon](https://git-scm.com/docs/git-fsmonitor--daemon)).
2. **Split index and sparse index are mutually exclusive** — the sparse-index design doc lists
   split-index among the conditions that disable the sparse index
   ([sparse-index](https://git-scm.com/docs/sparse-index)). Neither `feature.manyFiles` nor Scalar
   enables split index. Prefer sparse index.

### Hard limits

- Index entry count is a **32-bit** field → ~4.29 billion. Never the binding limit; wall-clock
  walls arrive three orders of magnitude earlier
  ([gitformat-index](https://raw.githubusercontent.com/git/git/master/Documentation/gitformat-index.adoc)).
- Path length: the 12-bit name-length field stores `0xFFF` as a **sentinel**, not a cap — Git reads
  to the NUL. Real limits are OS/filesystem. **No upstream hard cap found.**
- **No documented hard cap on tree entry count**, and **no published measurement** of the
  single-huge-directory cliff. The mechanism is structural: trees are immutable and list all
  entries sorted, so touching one file in an N-entry directory writes a fresh O(N) tree plus every
  ancestor. This is why git-sizer flags `maxTreeEntries` > 1,000
  ([§5](#5-githubs-published-limits)) and why fan-out width matters.

**Bottom line for this project: none of these mechanisms move the byte wall.** They make a
large-N worktree usable — which matters, and sparse index is genuinely transformative — but the
constraint that kills topologies A–C in [§6](#6-topology-evaluation) is total repository bytes,
and no index optimization touches it.

---

## 3. Packfiles against incompressible blobs

### Git will try to delta every chunk, and every attempt will fail

Git's deltification is content-agnostic — there is no text/binary heuristic. The pack-objects man
page names the only two exclusions:

> "delta compression is not used on objects larger than the `core.bigFileThreshold` configuration
> variable and on files with the attribute `delta` set to false."
> ([git-pack-objects](https://git-scm.com/docs/git-pack-objects))

`core.bigFileThreshold` defaults to **512 MiB**
([core.adoc](https://raw.githubusercontent.com/git/git/master/Documentation/config/core.adoc)), so
at 1–100 KiB **every chunk is a delta candidate**. Git compares each object against
`pack.window` = **10** neighbours, sorted "by type, size and optionally names", with
`pack.depth` = **50** max chain length ([git-pack-objects](https://git-scm.com/docs/git-pack-objects)).

Because the window sorts same-path blobs adjacently, Git will repeatedly attempt — and repeatedly
fail — to delta successive revisions of the same chunk against each other. The data is already
zlib-compressed NBT; the delta will not compress. **This is pure wasted CPU and RAM at every
repack, proportional to the whole object count.**

The fix is the `delta` attribute, not `core.bigFileThreshold` (lowering that to `1k` would also
disable diffs repo-wide). Note the built-in `binary` macro is `[attr]binary -diff -merge -text` —
it does **not** include `-delta` ([gitattributes](https://git-scm.com/docs/gitattributes)), so both
lines are needed:

```gitattributes
*.chunk binary
*.chunk -delta
```

**No published benchmark found** for the repo-size cost vs. repack-time saving of `-delta` on an
incompressible corpus. This is a prototype-sized question: `git repack -adf` with and without the
attribute, comparing `.pack` bytes and peak RSS.

### Repack memory is the operational ceiling

Two first-party figures for per-object repack cost:

- Git's own `struct object_entry` was **136 bytes** on x86-64, reduced to **96 bytes** in 2018;
  the thread cites ~800 MB of bookkeeping for 6.48M objects on linux-2.6.git, `git gc` peaking at
  **1.7 GB**, and an estimated **7–8 GB** for a ~23M-object fork network
  ([public-inbox thread](https://public-inbox.org/git/20180305092842.GA28090@ash/T/),
  [commit ac77d0c](https://github.com/git/git/commit/ac77d0c370dc5b23ac1ec4a13c754fe7ffa48564)).
- GitHub states "each object requires ~150 bytes during repacking"
  ([Scaling Git's garbage collection](https://github.blog/engineering/architecture-optimization/scaling-gits-garbage-collection/)).

At 3M chunks with modest history — say 10M objects — that is **~1–1.5 GB of bookkeeping alone**,
before the delta window. And the window is the dangerous part: `pack.windowMemory` defaults to
**unlimited**, and "Actual memory usage is limit × number of threads"
([git-repack](https://git-scm.com/docs/git-repack)); `pack.threads` defaults to **0 = auto-detect
CPU count** ([git-pack-objects](https://git-scm.com/docs/git-pack-objects)). On a many-core box
this multiplies without bound.

`git repack -a -d -f` passes `--no-reuse-delta`, discarding every existing delta and redoing the
entire search ([git-repack](https://git-scm.com/docs/git-repack)). **On this corpus that is the
command that OOMs the machine.**

### The maintenance strategy that does work

| Mechanism | Min version | What it buys |
| --- | --- | --- |
| `git repack --geometric=<d>` | **2.32** | Avoids the quadratic all-into-one repack; "the number of packs grow logarithmically over time" |
| MIDX bitmaps (`--write-midx -b`) | **2.34** | Reachability bitmaps spanning multiple packs |
| `git repack --cruft` | **2.37** | Unreachable objects go to a cruft pack instead of **loose files** |
| `git maintenance` + `incremental-repack` | **2.29** | Scheduled, bounded repacking |

Sources: [RelNotes 2.32](https://raw.githubusercontent.com/git/git/master/Documentation/RelNotes/2.32.0.adoc),
[2.34](https://raw.githubusercontent.com/git/git/master/Documentation/RelNotes/2.34.0.adoc),
[2.37](https://raw.githubusercontent.com/git/git/master/Documentation/RelNotes/2.37.0.adoc),
[2.29](https://raw.githubusercontent.com/git/git/master/Documentation/RelNotes/2.29.0.adoc),
[git-repack](https://git-scm.com/docs/git-repack), [git-maintenance](https://git-scm.com/docs/git-maintenance).

GitHub's published payoff from geometric repacking + MIDX bitmaps: **5.67 CPU days saved every
hour** fleet-wide, average repack time per repo **~1 minute → ~15 seconds**; bitmaps cut a full
object walk on linux.git from **33 s to 1.57 s**
([Scaling monorepo maintenance](https://github.blog/open-source/git/scaling-monorepo-maintenance/)).

**Cruft packs are effectively mandatory here.** With every chunk rewritten repeatedly, unreachable
blobs are the dominant garbage source, and pre-2.37 `gc` ejects them to *loose* form for the
two-week grace period — millions of loose files. GitHub: "Having too many files (especially too
many in a single directory) can lead to performance problems, including exhausting your system's
available inodes in the extreme case." Their results: one repo **186 GB → 2 GB**; `github/github`
**57 GB → 27 GB** and **60M → 11.8M objects**
([Scaling Git's garbage collection](https://github.blog/engineering/architecture-optimization/scaling-gits-garbage-collection/)).

Caveat from the docs: `incremental-repack`'s batch size "defaults to zero, which is a special case
that attempts to repack all pack-files into a single pack-file" — **it must be set non-zero**, or
you get the all-into-one repack you were avoiding ([git-maintenance](https://git-scm.com/docs/git-maintenance)).

### Rename detection is quadratic and must be turned off

`diff.renames` defaults to **true**; `diff.renameLimit` defaults to **1000**; `merge.renameLimit`
falls back to **7000**
([diff.adoc](https://raw.githubusercontent.com/git/git/master/Documentation/config/diff.adoc),
[merge.adoc](https://raw.githubusercontent.com/git/git/master/Documentation/config/merge.adoc)).

The limit is a bound on the *pair matrix*, not the file count —
`too_many_rename_candidates()` in
[diffcore-rename.c](https://raw.githubusercontent.com/git/git/master/diffcore-rename.c) checks
`num_destinations × num_sources <= rename_limit²`. At the default that is 10⁶ pairs, blown through
instantly by a bulk chunk import. Setting `renameLimit=0` means *the largest value Git can use*,
not unlimited — i.e. an O(n²) content comparison across millions of paths.

**Set `diff.renames=false` and `merge.renames=false` explicitly.** Chunk files are positionally
named; rename detection has no semantic value here anyway.

---

## 4. Partial clone and sparse-checkout

### What each mechanism actually elides

This is the distinction that decides the topology question:

- **sparse-checkout** shrinks the **working tree**. The repo still contains every object; the
  clone still transfers every byte.
- **partial clone** (`--filter`) shrinks the **object transfer**. This is the one that moves the
  byte wall for a newcomer.

They are complementary and the newcomer story needs both:

```sh
git clone --filter=blob:none --no-checkout <url>
git sparse-checkout set --cone maps/breath-of-the-wild
git checkout main
```

`--sparse` on clone starts "with only files in the toplevel directory initially being present"
([git-clone](https://git-scm.com/docs/git-clone)).

### GitHub supports exactly two filters

> "On `github.com` and GitHub Enterprise Server 2.22+, there are two options available:
> 1. **Blobless clones:** `git clone --filter=blob:none <url>`
> 2. **Treeless clones:** `git clone --filter=tree:0 <url>`"
> ([Get up to speed with partial clone and shallow clone](https://github.blog/open-source/git/get-up-to-speed-with-partial-clone-and-shallow-clone/))

`blob:limit=<n>` is **not** named as supported in GitHub's own statement, and no first-party doc
confirms it — treat it as unverified. GitHub also notes "the server can choose to deny your filter
and revert to a full clone."

`--filter=tree:0` is wrong for this use case: it elides trees, so any path-scoped operation
lazy-fetches trees constantly. **`blob:none` is the filter.** It is also the ideal filter for this
corpus specifically — because the blobs *are* the near-totality of the bytes and none of them
delta away, the win is far larger here than in the text repos GitHub benchmarked.

### Dynamic fetch is the trap

From Git's own design doc
([partial-clone.adoc](https://raw.githubusercontent.com/git/git/master/Documentation/technical/partial-clone.adoc)):

> "Dynamic object fetching invokes fetch-pack once **for each item** because most algorithms
> stumble upon a missing object and need to have it resolved before continuing their work."
> "This may incur significant overhead -- and multiple authentication requests -- if many objects
> are needed."

Batching exists in exactly one place: "`checkout` (and any other command using `unpack-trees`) has
been taught to bulk pre-fetch all required missing blobs in a single batch." Everything else —
`git log -p`, `git blame`, `git grep` over history, `git diff` across old commits — degrades to
**one network round trip per object**.

Against GitHub's documented 15 read-ops/sec/repo recommendation
([Repository limits](https://docs.github.com/en/repositories/creating-and-managing-repositories/repository-limits)),
**an accidental `git log -p` on a blobless clone of this repo is a self-inflicted denial of
service.** Any ADR adopting partial clone should ship repo-local config and contributor docs that
steer people away from history-wide content operations.

### Published clone numbers

GitHub's data-driven study, average response time / client Git CPU
([Git clone: a data-driven study](https://github.blog/open-source/git/git-clone-a-data-driven-study-on-cloning-behaviors/)):

| Clone | jquery (40 MB) | swift (750 MB) | linux (4,000 MB) |
| --- | --- | --- | --- |
| Full | 2,000 ms / 450 ms | 50 s / 8 s | 5 min / 60 s |
| `--depth=1` | 300 ms / 15 ms | 8 s / 3 s | 1.2 min / 40 s |
| `--filter=tree:0` | 900 ms / 270 ms | 16 s / 13 s | 2.4 min / 120 s |
| `--filter=blob:none` | 900 ms / 300 ms | 22 s / 15 s | 3 min / 130 s |

Note that filtered clones cost **more client CPU** than a full clone (130 s vs 60 s on linux) —
the server cannot hand over a pre-built pack. **No published number found** for clone size in
bytes with vs. without `--filter=blob:none`; GitHub publishes times only.

### Shallow clone is the wrong tool here

`--depth` "Implies `--single-branch`" ([git-clone](https://git-scm.com/docs/git-clone)), and
GitHub warns that "calculating a shallow fetch is computationally more expensive compared to a
full fetch" because the server works "without the advantage of performance features like
reachability bitmaps", with a pathological case where a fetch below the shallow boundary means
"the server needs to walk the full history and serve the client what amounts to almost a full
clone!" ([Get up to speed with partial clone and shallow clone](https://github.blog/open-source/git/get-up-to-speed-with-partial-clone-and-shallow-clone/)).

For a corpus whose bytes are all in blobs, **partial clone strictly dominates shallow clone**: it
keeps history cheap (commits and trees are small) while eliding the expensive part, and it
degrades gracefully rather than pathologically. Shallow clone also directly conflicts with the
issue #1 constraint that arbitrary chunks be revertible **to any earlier commit** — you cannot
cherry-pick from history you truncated away.

---

## 5. GitHub's published limits

### Repository size

GitHub publishes two different framings, and they disagree in tone:

- "We recommend repositories remain small, **ideally less than 1 GB**, and **less than 5 GB is
  strongly recommended**."
  ([About large files on GitHub](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github))
- The dedicated limits page lists a recommended maximum **on-disk size of 10 GB**, explicitly
  meaning "the `.git` folder (the compressed form of the repository)"
  ([Repository limits](https://docs.github.com/en/repositories/creating-and-managing-repositories/repository-limits)).

Neither is an automatic hard block. The stated enforcement is human: "If your repository
excessively impacts our infrastructure, you might receive an **email from GitHub Support asking
you to take corrective action**"
([About large files on GitHub](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)).
GitHub's docs state no public/private or plan distinction for repository size.

**Threshold**: at 20 KiB/chunk, 10 GB of packed `.git` ≈ **500,000 chunks including all
history**; the 1 GB "ideal" ≈ **50,000 chunks**.

### Structural limits (recommended maxima)

From [Repository limits](https://docs.github.com/en/repositories/creating-and-managing-repositories/repository-limits):

| Limit | Value |
| --- | --- |
| On-disk repository size | 10 GB |
| **Directory width** (entries in one directory) | **3,000** |
| **Directory depth** | **50** |
| Number of branches | 5,000 |
| Repositories per account/org | 100,000 |

Directory width is the one that shapes the on-disk layout. 3M chunks cannot live in one
directory; nested at ≤3,000 entries per level, 3,000² = 9M, so **two levels of fan-out suffice**
(e.g. `region/<rx>.<rz>/<cx>.<cz>.nbt`). Depth 50 is not a constraint here.

### Hard, enforced limits

| Limit | Recommended | **Enforced** |
| --- | --- | --- |
| Single object (file) size | 1 MB | **100 MB** |
| Push size | — | **2 GB** |
| Git read operations | 15/sec/repo | — |
| **Push rate** | **6 pushes/min/repo** | — |

([Repository limits](https://docs.github.com/en/repositories/creating-and-managing-repositories/repository-limits))

Files >50 MiB warn and >100 MiB are blocked; browser uploads cap at 25 MiB
([About large files on GitHub](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)).

Two of these matter directly for the workload in issue #1:

1. **Push size is hard-capped at 2 GB.** A 60 GB initial import **cannot be pushed as one
   push** — it must be split into ≥30 pushes, and realistically many more.
2. **Push rate is 6/min/repo (recommended).** An automated bulk importer writing millions of
   chunks cannot commit-and-push in tight batches without being throttled. Bulk import must
   batch large and push slowly.

Per-chunk file size is a non-issue: chunks cap at 1 MiB, comfortably under both the 100 MB hard
block and even the 1 MB recommendation (marginally).

### git-sizer: GitHub's own concern thresholds

GitHub publishes [`git-sizer`](https://github.com/github/git-sizer) as the tool for judging repo
health. Its README gives prose guidance — "Ideally, Git repositories should be under 1 GiB; they
become unwieldy over 5 GiB", "avoid creating directories with more than a couple of thousand
entries" — but the numeric reference values live in the source. These are the values at which
"level of concern" reaches 1
([`sizes/output.go`](https://github.com/github/git-sizer/blob/master/sizes/output.go)):

| Metric | Concern-1 threshold |
| --- | --- |
| `uniqueBlobCount` | **1,500,000** |
| `uniqueBlobSize` | **10 GB** |
| `uniqueTreeCount` | **1,500,000** |
| `uniqueTreeEntries` | 50,000,000 |
| `maxTreeEntries` | **1,000** |
| `maxCheckoutBlobCount` | **50,000** |
| `maxCheckoutBlobSize` | **1 GB** |
| `maxCheckoutPathDepth` | 10 |
| `maxCheckoutPathLength` | 100 |
| `maxCheckoutSubmoduleCount` | **100** |
| `uniqueCommitCount` | 500,000 |
| `referenceCount` | 25,000 |

Read these together and they corroborate the byte arithmetic independently: `uniqueBlobSize`
10 GB and `uniqueBlobCount` 1.5M both land in the same place — **~500k chunks at 20 KiB**.

`maxCheckoutBlobCount` = **50,000 files** is the striking one: GitHub considers a *checkout* of
more than 50k files already worth flagging. A full-world checkout of 3M files is 60× that.
This is the number sparse-checkout exists to fix, and the one it genuinely does fix.

`maxTreeEntries` = 1,000 is stricter than the 3,000 directory-width figure on the limits page.
Fan-out should target ≤1,000 entries per directory, not 3,000.

### Git LFS is not relevant here

LFS per-file limits are 2 GB (Free/Pro), 4 GB (Team), 5 GB (Enterprise Cloud)
([About Git LFS](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage)).
LFS exists to keep *large* files out of the packfile; chunk files are kilobytes. Pointing LFS at
millions of KiB-sized objects replaces cheap in-pack storage with one tracked pointer file plus
one out-of-band object per chunk, adding round trips and billed storage/bandwidth while removing
the delta and packing machinery — and it does nothing about the total byte count, which is the
actual constraint. **LFS is the wrong tool at this file size.**

### Rate limits on dynamic fetching

GitHub documents 15 Git read operations/sec/repo as the recommended maximum, and secondary rate
limits allowing "no more than 100 concurrent requests"
([Repository limits](https://docs.github.com/en/repositories/creating-and-managing-repositories/repository-limits),
[Rate limits for the REST API](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)).
This bounds how aggressively a partial-clone client can back-fill missing blobs, though Git
batches those requests ([§4](#4-partial-clone-and-sparse-checkout)).

---

## 6. Topology evaluation

All four options are scored against the same budget: **3M chunks, ~20 KiB each, ~60 GB per
snapshot**, with a rewrite factor R = the average number of times a chunk is committed over the
project's life. Bulk pregeneration, then schematic import, then heightmap correction, then human
building means **R is realistically 5–20, not 1**.

The byte cost of history is `N × 20 KiB × R`, with **no delta savings** ([§3](#3-packfiles-against-incompressible-blobs)).
That single fact drives every result below.

### A. One monorepo, sparse-checkout only

| | |
| --- | --- |
| **Stops working at** | ~500k chunks total-including-history (10 GB); ~50k for the 1 GB "ideal" |
| **Breaks first** | Repo bytes on the server |
| **Newcomer cost** | Full clone of every byte — 60 GB+ |

Sparse-checkout shrinks the worktree, not the repo. A newcomer wanting one map still downloads
every chunk of every map. At R=10 the 10 GB ceiling is hit at **~50,000 chunks** — about 13 km²,
a fraction of one map. Secondary failures: the initial import cannot be pushed (2 GB hard cap
means 30+ pushes), and push rate is throttled at 6/min.

**Verdict: dead well before one map.**

### B. Monorepo + partial clone + sparse-checkout + sparse index

| | |
| --- | --- |
| **Stops working at** | ~500k chunks lifetime on GitHub; unbounded-ish self-hosted |
| **Breaks first** | Server-side repo bytes — the client is fine |
| **Newcomer cost** | Good: commits+trees only, then one map's blobs |

This is the best *client* story available and it genuinely solves the newcomer problem. It does
**not** solve the host problem: the repo on GitHub still contains every byte ever committed.
`uniqueBlobSize` 10 GB and `uniqueBlobCount` 1.5M both trip at ~500k chunks
([§5](#5-githubs-published-limits)), and at R=10 that is **~50k distinct chunks**.

Additional strain: `uniqueTreeCount` (git-sizer concern at 1.5M). With 3M files fanned out at
~1,000 per directory, every commit touching a spread of chunks rewrites the whole path chain, so
tree objects accumulate fast — GitHub's own explanation is "every time a file is modified, Git has
to create a new copy of every tree" ([git-sizer](https://github.com/github/git-sizer)).

**Verdict: correct mechanism, wrong denominator. Survives only if total bytes stay under ~10 GB,
which 3M chunks do not.**

### C. One repo per game + submodules

| | |
| --- | --- |
| **Stops working at** | ~500k chunks *per game repo* — so ~10M corpus-wide on bytes alone |
| **Breaks first** | **The per-chunk cherry-pick constraint**, not size |
| **Newcomer cost** | Good — clone one game repo directly |

On bytes this is the only in-Git option that fits: ~20 repos × 150k chunks × 20 KiB ≈ 3 GB each,
inside GitHub's 10 GB, though at R=10 each repo is back over the line. 20 submodules is far under
git-sizer's `maxCheckoutSubmoduleCount` concern threshold of 100.

**But it violates a standing constraint from issue #1.** A submodule is recorded in the
superproject as a **gitlink — a single pinned commit SHA**; "the commit recorded in the
superproject will be checked out in the submodule on a detached `HEAD`"
([git-submodule](https://git-scm.com/docs/git-submodule)). Therefore:

- A cherry-pick or revert **in the superproject moves an entire game wholesale**, not one chunk.
- Per-chunk revert requires a commit *inside* the submodule plus a re-pin commit in the
  superproject: two commits in two repos, non-atomic.
- There is no atomic world-state commit spanning a game boundary — exactly the situation at map
  borders.

Issue #1 states per-chunk cherry-pick is "the mechanism, not a means to an end". Submodules make
the unit of superproject history *the game*, not *the chunk*.

**Verdict: survives on size, fails on the constraint that defines the project.**

### D. One repo + sidecar content store (content-addressed manifests)

| | |
| --- | --- |
| **Stops working at** | Not bounded by Git at any plausible corpus size |
| **Breaks first** | Sidecar hosting cost and ops, not Git or GitHub |
| **Newcomer cost** | ~200 MB Git clone, then fetch only the chunks they want |

Git tracks **manifests**, not chunk bytes: one line per chunk, `<chunk coords> <content hash>`.
Shard the manifest per region (1,024 chunks each, matching the Anvil region grid from
[§1](#1-the-corpus-budget)):

- 3M chunks ÷ 1,024 = **~2,930 manifest files**
- each ~1,024 lines × ~72 bytes ≈ **72 KiB**
- total **~210 MB** — against every GitHub and git-sizer threshold in [§5](#5-githubs-published-limits), this is unremarkable

Now compare against every metric that killed the other options:

| Metric | Concern threshold | Option D at 3M chunks |
| --- | --- | --- |
| Checkout file count | 50,000 | ~2,930 |
| Unique blob size | 10 GB | ~210 MB × history |
| Unique blob count | 1,500,000 | ~2,930 × R |
| Directory width | 1,000–3,000 | controllable |
| Push size | 2 GB enforced | trivially satisfied |

**History is now cheap, and this is the crux.** Manifests are *text*, so Git's delta compression —
useless against chunk bytes ([§3](#3-packfiles-against-incompressible-blobs)) — works properly.
A commit changing 50 chunks in one region produces a small delta against the previous manifest,
not 50 fresh incompressible blobs. The rewrite factor R stops being a byte multiplier.

**Per-chunk cherry-pick becomes trivially exact**, which is the decisive point. Reverting one
chunk to any earlier commit is a one-line edit to one region manifest — an ordinary `git revert`
/ `git checkout <old-commit> -- <path>` plus a line-level selection. Arbitrary chunks, any
commit, atomically, in a single repo. Two builders editing different chunks in the same region
produce line-level merges that resolve cleanly if the manifest is deterministically sorted.

Because the store is content-addressed, an unchanged chunk has the same hash and costs no new
bytes, and every historical version stays retrievable by hash — the store needs no versioning of
its own. `git-annex` is the off-the-shelf shape of this pattern: it "commits symlinks" to keys
while "the actual file content" lives "somewhere under `.git/annex/`", with a separate
`git-annex` branch tracking which repositories hold which value
([git-annex, how it works](https://git-annex.branchable.com/how_it_works/)).

**Costs and open questions, stated honestly:**

- It **moves** the 60 GB rather than eliminating it. The bytes still need public hosting, and
  issue #1 requires the repo be public — so the store must be publicly readable, which is a cost
  and ops question this note does not answer.
- It needs a sync tool between the store and the live world directory. Issue #1 already flags
  "tooling for agent-driven imports" as unspecified; this is that.
- Git no longer verifies content integrity end-to-end by itself — the manifest hash does, but
  only if the sync tool checks it.
- Backup/DR moves to the store, which issue #1 also lists as unspecified.

**Verdict: the only option that survives the corpus budget *and* preserves per-chunk
cherry-pick.**

### Summary

| Option | Chunk threshold (R=1) | Chunk threshold (R=10) | Fatal flaw |
| --- | --- | --- | --- |
| A. Monorepo + sparse-checkout | ~500k | ~50k | Newcomer downloads everything |
| B. + partial clone | ~500k | ~50k | Server-side bytes unchanged |
| C. Repo per game + submodules | ~500k/repo | ~50k/repo | Gitlink granularity is the *game*, not the chunk |
| D. Manifests + sidecar store | ~30M+ | ~30M+ | Moves bytes out of Git; needs hosting + tooling |

**Only D survives 3M chunks.** B is the right *client* technique and should be layered onto
whatever wins — but as a topology it fails for the same reason A does. C is disqualified by the
standing constraint rather than by scale.

---

## 7. Recommended settings, whichever topology wins

Minimum Git **2.37**, or **2.55** for built-in fsmonitor on Linux.

```gitconfig
[core]
    untrackedCache = true
    fsmonitor = true      # no-op on Linux before Git 2.55; use a Watchman hook there
    sparseCheckout = true
    sparseCheckoutCone = true
[index]
    version = 4           # needs `git update-index --index-version 4` on an existing repo
    skipHash = true       # Git >= 2.40
    sparse = true         # requires both core.sparseCheckout* above
[diff]
    renames = false
[merge]
    renames = false
[pack]
    windowMemory = 256m   # multiplied by pack.threads
    threads = 4
[repack]
    writeBitmaps = true
```

Do **not** set `core.splitIndex` — it disables the sparse index, which is worth far more.
`feature.manyFiles` covers only `index.version`, `index.skipHash`, and `core.untrackedCache`; the
rest must be set explicitly. Raise `fs.inotify.max_user_watches` well above the 8192 default if
fsmonitor runs on Linux.

```gitattributes
*.chunk binary
*.chunk -delta
```

Maintenance: `git repack --geometric=2 -d --write-midx -b --cruft`, scheduled via
`git maintenance` with `incremental-repack` and an explicit **non-zero** batch size. Never bare
`git gc` or `git repack -adf`.

Clone: `git clone --filter=blob:none --no-checkout` then `git sparse-checkout set --cone`.

---

## 8. What this note does not settle

- The **20 KiB/chunk average** is an assumption, not a measurement. Falsify it against real
  pregenerated Zelda terrain before any ADR depends on the thresholds above.
- **No published benchmark** exists for `-delta` on an incompressible corpus, or for partial-clone
  size (as opposed to time) deltas. Both are prototype-sized questions.
- Where the sidecar store lives, what it costs, and how it stays public.
- Whether manifest-level granularity interacts badly with Minecraft version upgrades, which issue
  #1 names a first-class requirement.
