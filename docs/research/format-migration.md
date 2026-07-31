# World-format migration across Minecraft versions

Research for [issue #8](https://github.com/wScottSh/zelda-in-minecraft/issues/8). Establishes what a
Minecraft version upgrade **costs** for a world stored one-file-per-chunk in Git. It does **not**
recommend a strategy; that is a later ticket.

Every claim below is cited. Where a claim rests on a secondary source or on reasoning rather than a
document, it is marked **[inference]** or **[low confidence]**.

---

## 0. Headline

1. **Chunk migration is not byte-deterministic, and is not even close.** Three independent
   nondeterminism sources stack: a wall-clock-ish timestamp table in the region container, a
   `HashMap`-backed NBT compound whose serialization order is not contractually stable, and
   zlib output that is not guaranteed identical across JDK builds. Two independent migrations of the
   same world will not produce byte-identical output. A migration commit is therefore **not
   reproducible**, and not reviewable as a diff.
2. **Upgrading rewrites every chunk.** There is no partial or opt-out path that keeps old chunks in
   the old format long-term — the game upgrades each chunk the first time it loads it, so the rewrite
   happens either all at once (`--forceUpgrade`) or trickled out unpredictably over months of play.
3. **The rewritten bytes do not delta-compress.** Chunk payloads are zlib-compressed; Git's delta
   heuristic operates on the stored blob content, and compressed binary defeats it. Assume a version
   upgrade roughly **doubles** pack size, and repeats on every future upgrade.
4. **Pinning is viable for years but not free.** Fabric Loader is version-agnostic and old versions
   remain downloadable, but Immersive Portals — a hard dependency per issue #1 — tops out at MC
   1.21.1 while the game has since moved to year-based versions (26.1, 26.2, 26.3). Mojang has no
   published security-support policy for old versions.
5. **A format-independent source representation exists in partial form** (Sponge Schematic v3,
   Amulet's "universal" format) but none of them are format-independent in the strict sense — Sponge
   v3 stores a `DataVersion` precisely because it is not — and all of them discard the derived state
   that makes a world a world (lighting, heightmaps, structure references, POI, tick queues).

---

## 1. What is actually on disk, and what changes

### 1.1 The container: region files

A world's chunks live in `.mca` region files, 32×32 = 1024 chunks each. Per the Minecraft Wiki's
[Region file format](https://minecraft.wiki/w/Region_file_format):

- The file opens with **two 4 KiB header sectors**. Sector 0 is a 1024-entry location table of
  big-endian 32-bit ints: three bytes of sector offset, one byte of sector count.
- **Sector 1 is a timestamp table** — 1024 four-byte entries recording "the last update of said
  chunks."
- Each chunk payload is a 4-byte big-endian length, then a compression-scheme byte: `1` = GZip
  (RFC1952, unused in practice), `2` = **Zlib (RFC1950)** — the normal case, `3` = uncompressed,
  `4` = LZ4 (since snapshot 24w04a), `127` = custom algorithm named by a namespaced string.
- Chunk data is **padded to a multiple of 4096 bytes**; when a chunk grows, the writer looks for a
  run of free sectors and otherwise appends to the end of the file.
- A chunk exceeding 255 sectors (~1 MiB) is spilled to an external `c.<x>.<z>.mcc` file, signalled by
  adding 128 to the compression-scheme byte.

Source: <https://minecraft.wiki/w/Region_file_format>

**Consequence for a per-chunk Git repo.** A repo storing one file per chunk is by construction
*not* storing `.mca` files — it is storing exploded chunk payloads. That is a real advantage:
it discards the timestamp table, the sector allocation order, and the 4 KiB padding, all of which
are pure container noise. **Container-level nondeterminism is eliminated by the exploded layout.**
The NBT-level and compression-level nondeterminism below are not. **[inference]**

### 1.2 The payload: chunk NBT

Current top-level chunk tags, per [Chunk format](https://minecraft.wiki/w/Chunk_format):
`DataVersion`, `xPos`/`zPos`/`yPos`, `Status`, `LastUpdate`, `InhabitedTime`, `sections`
(containing `block_states` and `biomes` as paletted containers), `block_entities`, `block_ticks`,
`fluid_ticks`, `Heightmaps`, `structures`, `blending_data`, `PostProcessing`.

Two of these are **time-varying state, not content**:

- `LastUpdate` — "Tick when the chunk was last saved."
- `InhabitedTime` — "The cumulative number of ticks players have been in this chunk."

Source: <https://minecraft.wiki/w/Chunk_format>

Both change on every save regardless of whether a single block changed. They are a permanent source
of churn in a per-chunk repo, entirely independent of version upgrades. **[inference from the two
quoted definitions]**

### 1.3 The version stamp: `DataVersion`

Every saved object carries a `DataVersion`: "a positive integer used in a world saved data to denote
a specific version, and determines whether the player should be warned about opening that world due
to client version incompatibilities." Every version since snapshot 15w32a, including snapshots, has
its own monotonically increasing DataVersion. On load, "the game then prompts the user whether they
want to back up their world before playing it if the world is older, or warn them that their world
may become corrupted if the world is newer."

| Release | DataVersion |
|---|---|
| 1.12.2 | 1343 |
| 1.13 | 1519 |
| 1.14 | 1952 |
| 1.15 | 2225 |
| 1.16 | 2566 |
| 1.17 | 2724 |
| 1.18 | 2860 |
| 1.19 | 3105 |
| 1.20 | 3463 |
| 1.21 | 3953 |
| 26.2 (current) | 4903 |

Source: <https://minecraft.wiki/w/Data_version>

Note the shape of that column: **~3560 DataVersion increments have elapsed since 1.12.2**, and the
game emits a new one for every snapshot. There is no "stable format" plateau to sit on.

`DataVersion` is what the game compares against its own to decide whether a chunk needs fixing. See
§2.

### 1.4 Format-change history

See the History section of <https://minecraft.wiki/w/Chunk_format>. Confirmed restructurings:

| Version | Snapshot | What changed |
|---|---|---|
| 1.2.1 | — | Anvil replaces McRegion (new region/chunk layout) |
| 1.13 | 17w47a | "The Flattening": numeric block IDs → namespaced block-state palettes; e.g. `carried` + `carriedData` merged into `carriedBlockState` |
| 1.15 | 19w36a | Biome storage goes 3D: 256 ints → 1024 ints |
| 1.17 | 20w45a | **Entities moved out into separate region files** (`entities/`) |
| 1.18 | 21w43a | Chunk root flattened: the `Level` wrapper removed and all fields hoisted one level up; biomes relocated into paletted section containers; world height extended |

Source: <https://minecraft.wiki/w/Chunk_format> (History)

The important pattern: **1.13 and 1.18 were not additive.** They moved and renamed the top-level
structure of every chunk. Under a per-chunk repo, either of those is a commit in which every file's
content is unrecognizably different from its parent — no textual or structural diff of any value.
1.17's entity split is worse in a different way: it changes the *set of files*, not just their
contents.

---

## 2. Migration mechanics: how and when chunks get rewritten

### 2.1 Default is lazy, per-chunk, on load

The game applies its DataFixerUpper fixes to a chunk when that chunk is loaded, if the chunk's
`DataVersion` is behind the game's. Chunks that are never loaded are never upgraded — a world can sit
half-migrated indefinitely.

Sources: <https://minecraft.wiki/w/DataFixerUpper> (note: this wiki page is an explicit stub and
does not document load-time application); the lazy-on-load behavior is corroborated by the
[Optimize world](https://minecraft.fandom.com/wiki/Optimize_world) page and server-operator
documentation. **[medium confidence — the wiki's DFU page is incomplete]**

### 2.2 Eager migration: `Optimize World` / `--forceUpgrade`

- Single-player: the world-selection screen offers **Optimize World**, which upgrades every chunk in
  one pass rather than waiting for players to walk to them.
  (<https://minecraft.fandom.com/wiki/Optimize_world>)
- Dedicated server: **`--forceUpgrade`** "forces upgrades of all chunks in the world to the chunk
  data formatting of the selected server version on server restart" — available on 1.13+ servers.
- **`--eraseCache`** additionally erases cached derived data for the world "including light levels
  and biomes, among other things" — available on 1.14+ servers.

Source: <https://xgamingserver.com/blog/optional-minecraft-server-startup-parameters-in-xgamingserver-panel/>
**[secondary source; the flags themselves are standard and long-documented, but this citation is not
first-party]**

**So: migration can be done incrementally (that is the default), but incrementality buys nothing
here.** In a version-controlled world the incremental path is strictly worse: instead of one
whole-repo commit you get an unbounded series of partial commits, each mixing genuine builder edits
with format churn, spread over the entire time anyone plays the world. The rewrite is not avoided,
only smeared. **[inference]**

### 2.3 Downgrade

There is no supported downgrade path. DFU fixes are one-directional rewrite rules from an older
schema to a newer one (<https://github.com/Mojang/DataFixerUpper> — Schema + DataFix are described
purely as forward rewrite rules). Third-party downgrade exists only via converters (§5).

**Bearing on cherry-pick rollback (issue #1's core mechanism):** once the repo crosses a format
boundary, cherry-picking a pre-upgrade chunk blob back into a post-upgrade world reintroduces a chunk
with a stale `DataVersion`. The game will lazily re-fix it on next load — meaning the restored chunk
is *silently rewritten again* and will not match what was cherry-picked. Rollback across a format
boundary is therefore not an identity operation. **[inference — this follows directly from lazy
on-load fixing in §2.1, but has not been empirically tested; worth a prototype ticket]**

### 2.4 Is upgrading lossless?

Not unconditionally.

- **`--eraseCache` explicitly destroys** light levels and other cached data, which must then be
  recomputed. That is by design and is routinely recommended alongside `--forceUpgrade` to fix
  lighting artifacts after an upgrade — which is itself evidence that upgrades commonly leave
  lighting wrong. (same source as §2.2) **[secondary]**
- **Modded blocks.** Nothing in vanilla DFU knows how to fix a mod's chunk data or its block IDs
  across the Flattening. This is a known category of loss but is not documented by Mojang.
  **[low confidence — no primary source found; flagged as a gap]**
- **`blending_data`** exists in the modern chunk root specifically to record 1.18 world-height
  blending state (<https://minecraft.wiki/w/Chunk_format>), i.e. the 1.17→1.18 upgrade adds
  *new derived state* that did not exist before and cannot be recomputed from the old world alone.

---

## 3. THE KEY QUESTION: is migration deterministic?

**Verdict: no. Not byte-identical, with high confidence. Semantically identical, probably, but that
is unverified.**

Four independent failure points, in increasing order of how hard they are to remove:

### 3.1 Region container timestamps — *eliminated by the exploded layout*

Sector 1 of every `.mca` is a table of per-chunk last-update timestamps
(<https://minecraft.wiki/w/Region_file_format>). Two migrations run at different wall-clock times
produce different region files even if every chunk payload is identical. Sector allocation order and
4 KiB padding add more. **A repo storing raw `.mca` files is non-reproducible on this ground
alone** — but the per-chunk exploded layout under discussion sidesteps all of it. **[inference]**

### 3.2 NBT compound serialization order — *the hard one*

`CompoundTag` (historically `NBTTagCompound`) is backed by a plain `HashMap`, and serialization
iterates its `keySet()` in map order:

```java
private Map map = new HashMap();

void write(DataOutput dataoutput) {
    Iterator iterator = this.map.keySet().iterator();
    while (iterator.hasNext()) {
        String s = (String) iterator.next();
        NBTBase nbtbase = (NBTBase) this.map.get(s);
        a(s, nbtbase, dataoutput);
    }
    dataoutput.writeByte(0);
}
```

Source: <https://github.com/Bukkit/mc-dev/blob/master/net/minecraft/server/NBTTagCompound.java>
(Mojang-decompiled server source). Modern mappings still declare the field only as
`private final Map<String, Tag>` — the interface type, not a sorted or insertion-ordered
implementation (<https://mappings.dev/1.20.1/net/minecraft/nbt/CompoundTag.html>).

Why this matters: **NBT has no canonical key order.** The order tags are written in is whatever
`HashMap` iteration yields, which is a function of `String.hashCode`, the map's current capacity, and
the insertion sequence (bucket-internal chaining order, and treeification thresholds). `String.hashCode`
is specified and stable across JVMs, so for an *identical key set built by an identical code path*
the order is in practice stable. But it is **not contractually stable** — `HashMap` explicitly makes
no ordering guarantee — and it *does* change if the map is built by a different path with a different
initial capacity or a different insertion sequence, which is exactly what a DataFixer does when it
reconstructs a compound. **[inference from the quoted source plus the `java.util.HashMap` contract;
this is the single most important claim in this document and it deserves empirical falsification —
see §7]**

Note the asymmetry: this makes upgrade output *fragile*, not *random*. Repeated runs on the same
build very likely agree. Runs on different builds, different DFU versions, or via a third-party
library almost certainly do not.

### 3.3 Zlib output

Chunk payloads are zlib-compressed (compression byte `2`). Java's `Deflater` is a thin JNI wrapper
over zlib, and neither the JDK nor zlib guarantees byte-identical output across versions or vendors.
The reproducible-builds community treats zlib output stability as a known hazard — CPython hit
exactly this when delegating to `zlib.compress` changed the emitted OS byte and broke reproducible
builds.

Sources: <https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/zip/Deflater.html>,
<https://lists.reproducible-builds.org/pipermail/rb-general/2024-September/003526.html>,
<https://github.com/python/cpython/pull/114116>

In practice, within one JDK major version output is very likely stable
(<https://candrews.integralblue.com/2020/06/reproducible-builds-in-java/> — "if your project is built
with Java 11.0.0, then again with Java 11.0.7, the output artifacts will (almost certainly) be
identical"). Across JDK majors or vendors, no guarantee. **[medium confidence]**

*This one is removable*: a per-chunk repo can store **uncompressed** NBT and let Git's own zlib
handle compression. That trades repo-side determinism against a larger working tree, and it also
makes Git's delta compression actually work (§4.2). **[inference]**

### 3.4 Recomputed derived state

An upgrade does not only rewrite; it recomputes. Heightmaps, `isLightOn`/light data, structure
references, and 1.18 `blending_data` are all derived and can be regenerated at load
(<https://minecraft.wiki/w/Chunk_format>). `--eraseCache` deliberately throws light away so it *will*
be regenerated. Light propagation is deterministic given identical inputs **[inference — no primary
source found stating this; flagged as a gap]**, but any variation in *which* neighbouring chunks are
loaded at the time of recomputation can change the result at chunk boundaries, and the loading order
during a `--forceUpgrade` pass is not something the operator controls. **[low confidence — plausible
mechanism, unverified]**

### 3.5 Third-party migration paths make no determinism claim either

- **Chunker** (<https://github.com/HiveGamesOSS/Chunker>) — maintained by Hive Games, funded by
  Mojang Studios; converts Java↔Bedrock and version→version across Java 1.8.8–1.21.11. Its README
  makes **no losslessness or determinism claim**, and explicitly lists **entities (excluding
  paintings/item frames)** and **structure data (villages, strongholds)** as unsupported.
- **Amulet** (<https://amulet-core.readthedocs.io/>) — its "universal" format claims to be "a superset
  of all the different block formats from every platform and game version" such that "every block
  from any platform or game version can be represented in the universal system without any data
  loss." That claim is about *blocks*, not about chunks, and in practice its translation database
  has gaps: <https://github.com/Amulet-Team/Amulet-Map-Editor/issues/997> reports missing translations
  for vanilla 1.20 blocks including `white_concrete` and `cyan_stained_glass`.
- No library was found that documents a **canonical / normalized NBT** output ordering, which is what
  would be needed to make chunk output diffable and reproducible. **[gap — this is a build-it-yourself
  problem]**

### 3.6 What this means for the repo

A migration commit in a per-chunk repo is:

- **not reproducible** — a second person running the same migration on the same input cannot be
  expected to produce the same commit;
- **not reviewable** — every file changes, and for the 1.13/1.18-class changes the content is
  structurally unrecognizable;
- **not verifiable by diff** — you cannot separate "the format changed" from "the world changed" by
  inspecting the commit.

The only tractable verification is a **semantic** one: decode both sides and compare block/biome/
block-entity content through a version-independent lens, ignoring key order, compression, and derived
state. That tool does not exist off the shelf. **[inference]**

---

## 4. What a whole-repo-rewriting commit costs in Git

### 4.1 Object cost

Git stores a full new blob for every changed file plus a rewritten tree for every directory on the
path. A commit touching every chunk therefore creates one new object per chunk plus the entire tree
spine. Nothing is shared with the parent commit's blobs.

Source: [Pro Git — Git Internals: Packfiles](https://git-scm.com/book/en/v2/Git-Internals-Packfiles)

### 4.2 Delta compression will not save you

Git's delta selection, per
<https://github.com/git/git/blob/master/Documentation/technical/pack-heuristics.adoc>:

- Objects are sorted by **type**, then **basename/path hash**, then **size descending**. "Different
  objects never delta with each other." Same-named files in different directories land in nearby
  buckets so they become delta candidates.
- Packing walks that list with a **sliding window** (default 10) looking for a diffable base, and
  limits **delta depth** (default 10).
- Larger objects are preferred as bases for smaller ones, "removing data is cheaper than adding data."

That machinery works on the object's content. **If the stored chunk blob is already zlib-compressed,
a small logical change to the chunk produces a globally different byte string, and no useful delta
exists.** Git provides `-delta` in `.gitattributes` precisely for this case: "Delta compression will
not be attempted for blobs for paths with the attribute `delta` set to false"
(<https://git-scm.com/docs/gitattributes>), and `core.bigFileThreshold` for the same reason.

**Practical implication:** the format of what you commit is a live design lever, not a given. Storing
**uncompressed** chunk NBT (or a normalized text/JSON-ish projection) is what makes Git's delta and
zlib layers earn their keep; storing the game's own compressed payload verbatim turns Git into a
dumb blob store where every version upgrade adds a full second copy of the world.
**[inference from the two cited docs]**

Also note the window default of 10 and the basename-hash sort: with millions of same-shaped chunk
files, the window is tiny relative to the candidate set, so even uncompressed chunks are only ever
compared against a handful of neighbours in sort order — not against their own previous revision
specifically. **[inference]**

### 4.3 Scale limits

GitHub, from <https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github>:

- Files > **50 MiB** warn; files > **100 MiB** are **blocked**. (Chunks are KB-scale, so this binds
  only on stray artifacts.)
- Web-UI uploads cap at 25 MiB.
- "We recommend repositories remain small, ideally less than **1 GB**, and less than **5 GB** is
  **strongly recommended**."
- Repositories that "negatively impact infrastructure" get an email from GitHub Support "asking you
  to take corrective action."

**The 5 GB guidance is the binding constraint, and a single format migration is the fastest way to
blow through it** — it roughly doubles pack size in one commit, and does so again on every subsequent
upgrade. **[inference]**

Git's own file-count scaling, from Microsoft's work on the Windows monorepo
(<https://devblogs.microsoft.com/devops/introducing-scalar/>,
<https://github.blog/open-source/git/make-your-monorepo-feel-small-with-gits-sparse-index/>):

- The Windows repo index holds **over three million entries**; a newer index format compressed it
  from **400 MB to 250 MB**.
- Sparse index testing was done against a repo with **over two million files at HEAD**, with the
  working directory populated to ~100,000 files.
- Mitigations that exist and work: **partial clone** (`--filter=blob:none`), **sparse-checkout** +
  **sparse index**, and a **filesystem monitor** to avoid rescanning the worktree.

So millions of chunk files is a *known-survivable* shape for Git — but only with the scaling
features deliberately turned on, and Scalar/sparse-index assume most of the tree is *not* checked
out. A world repo where a bulk importer writes across the whole tree does not match that assumption.
**[inference]**

### 4.4 Does history stay usable?

- `git log -- <path>` for one chunk stays cheap; the commit-graph walk is per-path.
- `git log` / `git show` on the migration commit itself is unusable — millions of binary file
  entries.
- `git blame` on a chunk is meaningless post-migration: the migration commit becomes the last toucher
  of every line of every file, destroying provenance for all prior builder work in one stroke.
- Clone cost grows by roughly the size of the second copy of the world, for every clone, forever —
  unless shallow/partial clone is mandated.

**[inference from §4.1–4.3; no primary source measures this specific case]**

### 4.5 Prior art

**GitMC** (<https://modrinth.com/project/wE28pnbv>) is the only found project doing Git-backed
Minecraft worlds. It embeds JGit inside a Fabric mod, keeps a `.git` inside the save directory, and
supports restoring "specific `.mca` chunk files from any past commit without touching the rest of
your world." Note: it versions at the **region-file** level, not per chunk, and its documentation
says nothing about NBT normalization or version upgrades — i.e. **it does not solve either of the two
problems this ticket is about.**

---

## 5. Pinning the version indefinitely: what is given up

### 5.1 The game has moved on, fast

Mojang switched to **year-based version numbers in 2026**. The 1.21.x line ended and was followed by
26.1 ("Tiny Takeover", released 24 March 2026), 26.1.1, 26.1.2, 26.2 ("Chaos Cubed", 16 June 2026),
with 26.3 in snapshot since 23 June 2026 and full release expected Q3 2026. Several named drops now
ship per year.

Source: <https://minecraft.wiki/w/Java_Edition_version_history>;
<https://www.minecraft.net/en-us/article/minecraft-new-version-numbering-system>
**[the minecraft.net article did not load within the fetch timeout; version/date facts are from the
wiki version-history page]**

A faster release cadence means **more format-boundary events per year**, which directly multiplies
the §4 cost if the project tracks upstream.

### 5.2 Mod loader: not the constraint

**Fabric Loader is deliberately version-agnostic** — the repo describes itself as "Fabric's
mostly-version-independent mod loader," and loader builds cover MC 1.14.4 through 26.1. Fabric **API**,
by contrast, is version-specific and is published for all versions down to 1.14.4.

Sources: <https://github.com/FabricMC/fabric-loader>, <https://fabricmc.net/>

So the loader itself will run on a pinned old version indefinitely. **The loader is not what forces
an upgrade.**

### 5.3 Immersive Portals *is* the constraint

Per issue #1, Immersive Portals must run server-side and is non-negotiable. Its Modrinth listing shows
support for **1.16.5, 1.17.x, 1.18.x, 1.19.x, 1.20–1.20.2, 1.20.4, and 1.21.1** — Fabric only — last
updated roughly 8 months ago.

Source: <https://modrinth.com/mod/immersiveportals/versions>

**1.21.1 is the ceiling.** The game is on 26.2. Immersive Portals is already ~a year and an entire
versioning scheme behind, and the gap is widening. This inverts the usual framing: the project is not
choosing whether to pin — **it is already pinned by its mod dependency**, and the open question is
what happens when a future required mod's floor rises above Immersive Portals' ceiling. That
collision, not Mojang's release cadence, is the thing most likely to force a migration.
**[inference]**

Note the asymmetry the map's "build canvas now, expand to arbitrary mods later" constraint creates:
each new mod adopted narrows the viable version window from both ends. **[inference]**

### 5.4 Security

- Mojang publishes **no support-lifecycle policy** for old versions. **[gap — none found]**
- The Log4Shell precedent (CVE-2021-44228) is the one data point, and it is **encouraging**. Per
  Mojang's official notice, a fix was pushed for **all client versions 1.8 and newer**, and
  server-side remediation was published for every version back to 1.7:
  - 1.18 → upgrade to 1.18.1
  - 1.17 → JVM arg `-Dlog4j2.formatMsgNoLookups=true`
  - 1.12–1.16.5 → supplied config file plus `-Dlog4j.configurationFile=log4j2_112-116.xml`
  - 1.7–1.11.2 → supplied config file plus `-Dlog4j.configurationFile=log4j2_17-111.xml`

  Source: <https://www.minecraft.net/en-us/article/important-message--security-vulnerability-java-edition>
  (also mirrored at <https://help.minecraft.net/hc/en-us/articles/4416199399693>). **[the article did
  not load directly within the fetch timeout; these details are from search extraction of that
  article's text — high confidence but re-verify before quoting.]**

  Read carefully, this is *precedent, not policy*: Mojang chose to remediate a catastrophic RCE on
  ancient versions, but published no commitment to do so again.
- A pinned, self-hosted, two-person server with a known player set is a materially smaller attack
  surface than a public one, which changes the risk calculus but does not remove it. **[inference]**

### 5.5 Availability of old versions

Old versions remain downloadable through Mojang's version manifest
(`launchermeta.mojang.com` / `piston-meta.mojang.com`), which is how every third-party launcher and
server-provisioning tool works. **There is no published guarantee that this archive is permanent.**
**[gap — no first-party commitment found]**

---

## 6. The alternative shape: a format-independent source representation

The idea: keep a version-independent description of the world in Git, and regenerate the live world
from it on upgrade. Then a version upgrade touches *no* source files.

### 6.1 What exists

| Format | What it captures | Version-independent? |
|---|---|---|
| **Sponge Schematic v3** (<https://github.com/SpongePowered/Schematic-Specification/blob/master/versions/schematic-3.md>) | Version, **DataVersion**, Width/Height/Length, Offset, Blocks (palette + data + block entities), Biomes (palette + data), Entities, Metadata (name, author, date, required mods) | **No.** It stores a DataVersion explicitly "to allow for block and entity data to be validated and auto-converted from older versions" — i.e. it is version-*stamped* and relies on downstream conversion, not version-*free*. |
| **Amulet universal format** (<https://amulet-core.readthedocs.io/en/stable/getting_started/blocks/amulet.html>) | Blocks only. Claims to be "a superset of all the different block formats from every platform and game version," representable "without any data loss." Translators can reach into neighbouring blocks to resolve split states (e.g. old doors). | **Closest thing that exists** — but it is a *block* abstraction, not a *world* abstraction, and its translation database has documented gaps (<https://github.com/Amulet-Team/Amulet-Map-Editor/issues/997>). |
| **Chunker** (<https://github.com/HiveGamesOSS/Chunker>) | Whole-world conversion Java↔Bedrock and version→version, 1.8.8–1.21.11 | Not a storage format — a converter. **Drops entities (except paintings/item frames) and structure data.** |

### 6.2 What a source representation cannot capture cheaply

Reading the modern chunk root (<https://minecraft.wiki/w/Chunk_format>), everything below is either
derived state or runtime state that no schematic format carries:

- `Heightmaps` — derived, recomputable, but recomputation is the expensive part of world load.
- Light (`isLightOn`, per-section BlockLight/SkyLight) — derived; `--eraseCache` exists specifically
  because regenerating it is the standard repair.
- `structures` — structure starts and **references**. Chunker explicitly does not convert these.
  Structure references are cross-chunk, which means they cannot be reconstructed from any per-chunk
  source blob in isolation. **[inference]**
- `block_ticks` / `fluid_ticks` — scheduled updates; live simulation state.
- `PostProcessing` — blocks awaiting finalization.
- `Status` — the chunk's generation stage; a regenerated world would have to reproduce this exactly
  or terrain generation will re-run over already-built areas.
- `InhabitedTime` — affects local difficulty; genuinely irrecoverable once discarded.
- POI data (separate `poi/` files), entity data (separate `entities/` files since 1.17).
- Entity **UUIDs**, container/inventory contents, world seed and generator settings, and any
  mod-added chunk or level data.

The deeper problem for this project specifically: a source representation is only version-independent
if the *thing it describes* is version-independent. A world containing 1:1 Zelda geometry made of
vanilla blocks is largely describable as (position → block state), which *is* fairly stable across
versions. But the moment mods contribute blocks, the representation inherits those mods' own
versioning problem, with no DFU equivalent to fix it. **[inference]**

### 6.3 Prior art for regenerate-on-upgrade

**None found.** No project was located that treats a schematic/source representation as the system of
record and regenerates the playable world on version upgrade. Litematica, WorldEdit `.schem`, and
structure-block `.nbt` are all *paste-in* formats for build fragments, not world-of-record formats.
**[gap — searched; absence of evidence, and this is the kind of thing that might exist unpublished]**

---

## 7. Open questions this research could not close

These are empirical and want a prototype ticket, not more reading:

1. **Falsify or confirm §3.2.** Run `--forceUpgrade` twice on identical copies of the same world, on
   the same JDK and MC build, and compare exploded chunk NBT byte-for-byte. Then repeat on a
   different JDK vendor/major. This is the single highest-value experiment in the whole ticket.
2. **Measure §4.2.** Commit a real chunk set as (a) raw compressed payloads and (b) uncompressed NBT,
   apply a simulated format change, and measure pack growth after `git gc --aggressive` under each.
3. **Test §2.3's rollback claim.** Cherry-pick a pre-upgrade chunk into a post-upgrade world, load it,
   and see whether the resulting bytes match what was committed.
4. Confirm the Log4Shell back-patch scope (§5.4) from the first-party article.
5. Establish whether light recomputation at chunk boundaries is order-sensitive (§3.4).
