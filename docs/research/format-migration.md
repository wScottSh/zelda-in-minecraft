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
2. **Upgrading rewrites every chunk older than the last format boundary — and there is no opt-out.**
   Migration is lazy and per-chunk by default, which sounds like containment but is the opposite: the
   rewrite is not avoided, only smeared across months of play, mixed in with real builder edits.
   `--forceUpgrade` at least confines it to one identifiable commit (and skips already-current
   chunks); `--recreateRegionFiles` genuinely touches everything.
3. **The rewritten bytes do not delta-compress.** Chunk payloads are zlib-compressed; Git's delta
   heuristic operates on the stored blob content, and compressed binary defeats it. Assume a version
   upgrade roughly **doubles** pack size, and repeats on every future upgrade. This is the one cost
   the project can actually design away, by storing uncompressed NBT (§4.2).
4. **Pinning is viable for years but not free.** Fabric Loader is version-agnostic and old versions
   remain downloadable, but Immersive Portals — a hard dependency per issue #1 — tops out at MC
   1.21.1 while the game has since moved to year-based versions (26.1, 26.2, 26.3). Mojang has no
   published security-support policy for old versions.
5. **Not all format changes are chunk-NBT changes, and the non-NBT ones are worse.** 1.14 added
   `poi/`, 1.17 split out `entities/`, and 26.1 moved every dimension into a new `dimensions/` tree.
   Those change the *set and paths of files*, which is precisely what a per-chunk repo's addressing
   scheme is built on. A content rewrite costs storage; a path rewrite costs the mechanism.
6. **A format-independent source representation exists in partial form** (Sponge Schematic v3,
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
| 26.1 | 4786 |
| 26.2 (current) | 4903 |

Source: <https://minecraft.wiki/w/Data_version>

Note the shape of that column: **~3560 DataVersion increments have elapsed since 1.12.2**, and the
game emits a new one for every snapshot. There is no "stable format" plateau to sit on.

`DataVersion` is what the game compares against its own to decide whether a chunk needs fixing. See
§2.

### 1.4 Format-change history

Caveat: the History section of <https://minecraft.wiki/w/Chunk_format> carries an explicit
maintenance banner — *"This history section is missing a significant number of changes, including
most of the 1.13 changes, mainly the region file format."* Entries below are quoted from the wiki
where possible; gaps are flagged.

| Version | Snapshot | What changed | Confidence |
|---|---|---|---|
| Beta 1.3 | — | McRegion: chunks grouped 32×32 into `.mcr`, "to reduce disk usage by cutting down on the number of file handles Minecraft had open at once." Timestamp table added by Mojang. | high |
| **1.2.1** | 12w07a | **Anvil.** "Chunks are now divided into 16 individual 16×16×16 block sections. Blocks, Data, BlockLight, and SkyLight arrays are now housed in individual chunk Sections." `.mcr`→`.mca`, height 128→256, block order XZY→YZX, biomes saved per column. Container (4 KiB sectors, offset+timestamp tables) unchanged. | high |
| **1.13** | 17w47a | **The Flattening.** "Numeric block IDs no longer exist"; "numeric block metadata completely phased out in favor of block states." Section `Blocks`/`Add`/`Data` byte arrays → `Palette` (namespaced block states) + `BlockStates` (packed long array). Entity/block-entity merges: `carried`+`carriedData`→`carriedBlockState`, `Block`+`Data`→`BlockState`, etc. | palette-in-17w47a is **low** (the gap the wiki admits); the rest high |
| 1.14 | 18w43a | "Moved light storage from chunks to a separate structure" — light becomes derived/cacheable rather than authoritative chunk data. | high |
| 1.14 | 18w45a | `LIGHT_BLOCKING` heightmap removed. | high |
| **1.14** | 19w11a | **POI system added** — `poi/` region files replace `villages.dat`. A new *file family*, not just a new tag. | high |
| **1.15** | 19w36a | "The `Biomes` array in the `Level` tag for each chunk now contains 1024 integers instead of 256, allowing biomes to differ based on altitude." | high |
| **1.16** | 20w17a | "`BlockStates` in `Sections` elements no longer contain values stretching over multiple 64-bit fields." Repacking: with 5-bit indices the array grows 320→342 longs. **Every section's block data is re-encoded.** | high |
| 1.16 | 20w14a | Region files "now opened in synchronous mode to prevent data loss and corruption after crash." | high |
| **1.17** | 20w45a | **Entities extracted** into a separate `entities/` region directory, "similar to POI storage." | high |
| **1.18** | 21w39a | `Sections[].BlockStates`→`sections[].block_states.data`, `Palette`→`block_states.palette`; biomes become paletted containers at `Sections[].biomes.{palette,data}`; `CarvingMasks[]` `byte[]`→`long[]`. | high |
| **1.18** | 21w43a | **`Level` wrapper removed**, everything hoisted: `Level.TileEntities`→`block_entities`, `Level.TileTicks`+`ToBeTicked`→`block_ticks`, `Level.LiquidTicks`+`LiquidsToBeTicked`→`fluid_ticks`, `Level.Sections`→`sections`, `Level.Structures`→`structures`. Added `yPos`, `below_zero_retrogen`, `blending_data`. Height → −64..319; **+64 added to every heightmap value**. | high |
| 1.20.2 | 23w32a | Mob effects stop using numeric IDs; ~8 tag renames in effect data. | high |
| 1.20.5 | 24w04a | **LZ4** region compression (type 4) added, selectable in `server.properties`; 24w05a adds type 127 (custom). | high |
| 1.21 | 24w21a | `Attributes`→`attributes`, modifier `UUID`+`Name`→ single `id`, `Operation` int→string. | high |
| 1.21.2 | 24w39a | Container `Lock`→`lock`, now a compound item-predicate. | high |
| 1.21.5 | 25w07a/25w09a | Many block-entity fields no longer preserved on removal; defaults changed. | high |
| **26.1** | snapshot 6 | **Level-directory restructure** — see §1.5. | medium |

Sources: <https://minecraft.wiki/w/Chunk_format>, <https://minecraft.wiki/w/Anvil_file_format>,
<https://minecraft.wiki/w/Region_file_format>, <https://minecraft.wiki/w/Java_Edition_17w47a>,
<https://minecraft.wiki/w/Java_Edition_20w17a>,
<https://minecraft.wiki/w/Java_Edition_1.14/Development_versions>,
<https://minecraft.wiki/w/Point_of_Interest_format>, <https://minecraft.wiki/w/Java_Edition_1.18>

Three distinct classes of change, each with a different blast radius in a per-chunk repo:

1. **Content re-encoding** (1.13 flattening, 1.16 repacking, 1.18 paletted biomes) — every file's bytes
   change. Diff is worthless but the file set is stable.
2. **Structural rename** (1.18's `Level` removal) — every file's *shape* changes.
3. **File-set change** (1.14 POI, 1.17 entities, 26.1 directories) — files appear, disappear, or move.
   This is the one that also breaks path-addressing, which is what a per-chunk repo is built on.

A commonly-repeated claim that 1.14 changed biome storage appears to be **wrong** — that was
1.15/19w36a. **[the agent found no primary changelog entry for a 1.14 biome change]**

### 1.5 The 26.1 level-directory restructure — the worst case for a path-addressed repo

Per <https://minecraft.wiki/w/Java_Edition_level_format>, the 2026 drop moved dimensions into a
`dimensions/` tree:

- `DIM-1` → `dimensions/minecraft/the_nether`; `DIM1` → `dimensions/minecraft/the_end`
- The Overworld's `region/`, `entities/`, `poi/` move into their own dimension directory
- `data/` contents become namespaced (`data/minecraft/...`); player data moves to `players/`;
  `resources.zip` → `resourcepacks/`
- `level.dat`'s `Player` tag replaced by `singleplayer_uuid`; dragon-fight, wandering-trader,
  boss-event, weather, scheduled-event, gamerule, and worldgen data split into separate `.dat` files

**[medium confidence — from the level-format page's history summary; the agent could not find the
corresponding snapshot changelog entries]**

This is not a chunk-NBT change at all, and yet **it is arguably the most damaging kind of change for
this project**: every chunk's *path* changes. Git may or may not detect these as renames (rename
detection is heuristic and defaults are tuned for far fewer files), and a per-chunk repo's entire
addressing scheme — the thing cherry-pick-a-chunk depends on — is defined by path.
**[inference]**

---

## 2. Migration mechanics: how and when chunks get rewritten

### 2.1 Default is lazy, per-chunk, on load

Each chunk carries its own `DataVersion` (§1.3). When a chunk is read and its DataVersion is behind
the game's, the DataFixerUpper pipeline runs the chain of fixes from that chunk's version up to
current, and the chunk is written back at the new version. **A world with old chunks is fully
playable without any full-world pass.** Unvisited chunks stay at the old version indefinitely, and a
single region file can legitimately hold chunks at many different DataVersions.

Sources: <https://minecraft.wiki/w/Data_version> (per-chunk `DataVersion` in the chunk NBT root),
<https://minecraft.wiki/w/DataFixerUpper> (stub page — does not itself document load-time
application), <https://minecraft.wiki/w/World_Options>.

### 2.2 Eager migration: three different flags with three different blast radii

**Single-player — Optimize World** (<https://minecraft.wiki/w/World_Options>; `Optimize_world`
redirects there). Reached from the world-selection Edit menu. Added in **1.13 Pre-release 10**.
It will "upgrade the level data of the world to the latest format," after which "a world is no longer
compatible with previous level formats." Options offered: *Erase cached data*, *Create backup and
load* (backup to `.minecraft/backups/`), *I know what I'm doing!*, *Cancel*.

**Crucial nuance, and a correction to the obvious assumption:**

> "Chunks generated in 1.19 or later are skipped, as they use the current format. The rest of the
> chunks are reformatted."

So Optimize World / `--forceUpgrade` does **not** touch every chunk — it skips chunks already at the
current format and reports upgraded/skipped/total counts separately. The blast radius is "every chunk
older than the last format boundary," not "every chunk." **[high confidence — direct quote]**

**Dedicated server** (<https://minecraft.wiki/w/Tutorial:Setting_up_a_Java_Edition_server>; also
`java -jar server.jar --help`):

| Flag | Effect |
|---|---|
| `--forceUpgrade` | "Optimize the world by upgrading the level data to the latest format." Covers `region/`, `entities/`, `poi/`. |
| `--eraseCache` | "Erase cached data like light levels and biome data, which must then be regenerated." |
| `--recreateRegionFiles` | Like `--forceUpgrade` but "rewrites all the chunks independently of whether they have been upgraded, creating fresh and defragmented region files." Added ~1.20.5 alongside the LZ4 compression option; required after changing region compression in `server.properties`. |
| `--safeMode` | "Ensure the server only loads the vanilla data pack." |

One-shot flags; you remove them after a single run.

`--recreateRegionFiles` is the genuinely-every-chunk operation. Note that **changing the region
compression setting alone forces it** — meaning a purely operational config change, not a version
upgrade, can also produce a whole-repo rewrite. **[inference]**

**A secondary but well-argued source** — [madelinemiller.dev on `--forceUpgrade`](https://madelinemiller.dev/blog/minecraft-server-forceupgrade/),
by a Paper contributor — argues against routine force-upgrading on the grounds that lazy upgrade is
fast enough and that a force upgrade "is guaranteed to affect every single chunk in the world,"
maximizing exposure to any DFU bug in that release. **[secondary]**

### 2.3 Can migration be incremental? Yes — and that is worse, not better

Incremental *is* the default (§2.1). But in a version-controlled world the incremental path is
strictly worse than the atomic one: instead of one identifiable whole-repo commit you get an
unbounded series of partial commits, each mixing genuine builder edits with format churn, spread
across the entire lifetime of the world. The rewrite is not avoided, only smeared — and smeared in a
way that makes it impossible to tell, from any single commit, whether a chunk changed because someone
built something or because someone walked past it. **[inference]**

For a project whose core mechanism is per-chunk cherry-pick rollback, that is the more corrosive
failure mode of the two.

### 2.4 Downgrade

Not supported. The game's own warning, quoted at
<https://minecraft.wiki/w/Tutorial:Downgrading_a_world>:

> "Downgrading a world is not supported. This world was last played in version [X]; you are on
> version [Y]. Downgrading a world could cause corruption — we cannot guarantee that it will load or
> work."

There are no downward datafixers — DFU Schemas and DataFixes are forward rewrite rules only
(<https://github.com/Mojang/DataFixerUpper>). Documented consequences of attempting it: blocks,
items, entities, enchantments, effects, biomes and advancements absent from the target version are
removed; chunk wiping; inventory loss; hard chunk borders; biomes replaced (typically with plains).
**The damage is permanent even if you subsequently re-upgrade.** (The wiki page is itself banner-
flagged as unsupported by Mojang.)

**Bearing on rollback across a format boundary.** This is the sharpest finding for issue #1's core
mechanism. Cherry-picking a pre-upgrade chunk blob into a post-upgrade world reintroduces a chunk
with a stale `DataVersion`. Two things follow:

1. The game will lazily re-fix it on next load, so the restored chunk is **silently rewritten again**
   and will not match what was cherry-picked.
2. Cherry-picking a *newer* chunk into an older world is the downgrade case, with the corruption
   warning above.

So rollback across a format boundary is not an identity operation in either direction.
**[inference — follows directly from §2.1 plus the quoted downgrade warning; untested, and worth a
prototype ticket]**

**Bearing on cherry-pick rollback (issue #1's core mechanism):** once the repo crosses a format
boundary, cherry-picking a pre-upgrade chunk blob back into a post-upgrade world reintroduces a chunk
with a stale `DataVersion`. The game will lazily re-fix it on next load — meaning the restored chunk
is *silently rewritten again* and will not match what was cherry-picked. Rollback across a format
boundary is therefore not an identity operation. **[inference — this follows directly from lazy
on-load fixing in §2.1, but has not been empirically tested; worth a prototype ticket]**

### 2.5 Is upgrading lossless?

No. It is best-effort, with several documented loss channels.

1. **Cache erasure is loss by design.** `--eraseCache` / the Optimize-World checkbox erases "data
   like light levels and biome data, which must then be regenerated"
   (<https://minecraft.wiki/w/World_Options>). On a 1.15+ world that means biomes get regenerated
   *from the current generator*, which can visibly change biomes in a world whose generator has since
   changed. This is the standard prescribed fix for post-upgrade lighting artifacts — which is itself
   evidence that upgrades routinely leave lighting wrong.
2. **The Flattening and modded/unknown blocks.** DFU only carries vanilla mappings. Blocks from a
   namespace the running version does not recognize have no fix rule and are dropped. This is why
   the modded ecosystem needed third-party tooling (Monument Data Fix, midas-silver/shiftmca,
   mcaselector's NBT Changer). **[low confidence — no primary Mojang statement found; well-attested
   community knowledge only]**
3. **1.18 height extension and blending.** Old chunks are *extended* from 0..255 to −64..319 rather
   than regenerated. The −64..0 band is filled by `below_zero_retrogen`, and `blending_data`
   (edge-height doubles plus `min_section`/`max_section`) smooths the join to newly generated
   terrain; every heightmap value gains +64. So the 1.17→1.18 upgrade **synthesizes new state that
   did not exist before and cannot be derived from the old world alone.** Documented failure modes:
   [MC-239878](https://bugs.mojang.com/browse/MC-239878) "Blending does not work with worlds from old
   1.18 snapshots" and [MC-244776](https://bugs.mojang.com/browse/MC-244776) "1.18 Chunk Blending
   does not blend…". **[titles only — bugs.mojang.com serves a JS shell and could not be fetched;
   issue bodies unverified]**
4. **One-way ratchet.** Optimize World's own confirmation states the world "is no longer compatible
   with previous level formats," and it offers a backup precisely because the operation is
   irreversible and unguaranteed.
5. **Snapshot / experimental worlds are the worst case.** MC-239878 is exactly this: worlds from
   *old 1.18 snapshots* don't blend. Snapshot DataVersions are intermediate and their DFU rules can
   be revised before release — meaning a world touched by a snapshot may have no correct upgrade path
   at all. **[medium confidence]**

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
the §4 cost if the project tracks upstream. And the very first year-based drop, 26.1, shipped the
level-directory restructure in §1.5 — the path-rewriting class of change, which is the most damaging
one for this repo topology.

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

- Mojang publishes **no support-lifecycle policy** for old versions — no LTS, no security-patch
  guarantee, no EOL table. Fixes land in the newest release; anything older is expected to upgrade.
  **[gap — searched minecraft.net help articles, nothing found]**
- The Log4Shell response (CVE-2021-44228, Dec 2021) is the one concrete data point, and read
  carefully it is **less reassuring than it first appears**. Mojang fixed the shipping release
  (1.18.1) and pushed a launcher-side client mitigation described as covering 1.8 and newer — but for
  older *servers* it did **not** backport patched binaries. It published manual mitigations:
  - 1.17.x → JVM arg `-Dlog4j2.formatMsgNoLookups=true`
  - 1.12–1.16.5 → supplied log4j2 config XML plus `-Dlog4j.configurationFile=log4j2_112-116.xml`
  - 1.7–1.11.2 → a different supplied config plus its own arg
  - 1.7.10 and older were not vulnerable

  Source: <https://www.minecraft.net/en-us/article/important-message--security-vulnerability-java-edition>,
  corroborated by <https://purpurmc.org/docs/purpur/log4j/> and
  <https://multimc.org/posts/log4j-remote-execution.html>. **[the Mojang article timed out on
  repeated fetch attempts; details reconstructed from search extraction plus these third-party docs —
  exact wording is low confidence, the pattern is high confidence.]**

  The pattern to plan against: **Mojang patches the current version and hands old versions a config
  workaround.** That is precedent, not policy.
- **The Java runtime floor moves forward unilaterally**, and this is the closest thing to a stated
  policy: Java 17+ required since 1.18 Pre-release 2, **Java 25 required for 26.1**
  (<https://minecraft.wiki/w/Tutorial:Update_Java>) — explicitly because older JDKs stop receiving
  public security updates. A pinned old Minecraft is also pinned to an old JDK, and the JDK has its
  own, faster-moving EOL clock that Mojang does not control. **[inference on the last sentence]**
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
4. Confirm the Log4Shell back-patch scope (§5.4) from the first-party article (it timed out here).
5. Establish whether light recomputation at chunk boundaries is order-sensitive (§3.4).
6. **Confirm the 26.1 level-directory restructure (§1.5) against snapshot changelogs**, and test
   whether Git rename-detects a full `region/` → `dimensions/minecraft/overworld/region/` move at
   millions-of-files scale, or records it as delete-all + add-all.
7. Read MC-239878 / MC-244776 bodies (§2.5) — Jira was not machine-fetchable; a browser is needed.
