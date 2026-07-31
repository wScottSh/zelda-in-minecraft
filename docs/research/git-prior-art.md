# Git version control of Minecraft worlds at chunk granularity — prior art and technique evaluation

Research for [issue #4](https://github.com/wScottSh/zelda-in-minecraft/issues/4), under [map #1](https://github.com/wScottSh/zelda-in-minecraft/issues/1).
Date: 2026-07-31. Sources are primary: vanilla source (decompiled, Mojang mappings), minecraft.wiki format specs, project repos and their issue trackers, and official Git/GitHub documentation. Forum opinion is excluded except where a maintainer states their own reasoning.

---

## 0. Headline

1. **An unmodified chunk is NOT byte-identical after a save. Not close.** Bytes differ at four independent layers, and — the killer — vanilla marks a chunk dirty during *loading*, so chunks nobody touched get rewritten. Raw `.mca` or raw per-chunk compressed payloads will show ~100% churn. Per-chunk content-addressed dedupe is still achievable, but only above a canonicalization layer that discards the region container and normalizes decoded NBT. See §1.
2. **Almost no prior art commits at chunk granularity.** Everything shipped and used commits whole `.mca` files as opaque blobs, usually via Git LFS, and restores the whole world. Exactly one project (`mcagit`) does the real thing; it is three months old with zero users. See §2.
3. **Git's dedupe itself works perfectly and is not the problem.** Tree churn is ~200 bytes packed per touched region. The blockers are absolute scale (~1M files, GB per snapshot) and the fact that pre-compressed payloads make Git's zlib+delta layer dead weight. See §3.
4. **The one production-scale collaborative build (Build The Earth) refuses world-level VCS entirely** — isolated plot worlds, schematic paste, SQL metadata, human review gate. See §2.5.

---

## 1. Determinism: is an unmodified chunk byte-identical after save?

**Verdict: no, at four independent layers.**

### 1.1 Region container churn (always)

Spec: [Region file format](https://minecraft.wiki/w/Region_file_format) — 8 KiB header, sector 0 = 1024 big-endian `offset<<8 | sectorCount` ints, sector 1 = 1024 big-endian **timestamps** "for the last update of said chunks".

Vanilla `net/minecraft/world/level/chunk/storage/RegionFile.java` (1.21.1):

```java
private static int getTimestamp() { return (int)(Util.getEpochMillis() / 1000L); }   // lines 208-211
```

`protected synchronized void write(ChunkPos, ByteBuffer)` (391–428) ends with `this.offsets.put(...)`, `this.timestamps.put(i, getTimestamp())`, `this.writeHeader()` — and `writeHeader()` (452–456) rewrites **all 8192 header bytes** on every single chunk write. `clear(ChunkPos)` (376–389) stamps a timestamp too. The stamp is wall-clock epoch seconds, not game time: two saves one second apart produce different files.

Write path: `ChunkMap.save` → `ChunkStorage.write` → `IOWorker.store` → `RegionFileStorage.write` (`RegionFileStorage.java:89–104`) → `RegionFile.getChunkDataOutputStream` → `NbtIo.write` → `RegionFile$ChunkBuffer.close()` (506–530) back-patches the length and calls `RegionFile.write`.

**Sector relocation.** `RegionBitmap.allocate` is a plain first-fit `BitSet` walk — no compaction, no defragmentation, no preference for the chunk's previous location. Critically, `RegionFile.write` calls `usedSectors.allocate(...)` (407/414) **while the chunk's old sectors are still marked used**, and only frees them at line 426. So rewriting a chunk with the *same* sector count still moves it. In a hole-free region file first-fit lands at EOF, so the file grows and fragments over time.

`RegionFile.close()` → `padToFullSector()` (473–504) rounds the file to a 4096 multiple; the constructor opens `CREATE|READ|WRITE` even for pure reads (74–81). A read-only pass over a cleanly-closed file changes nothing; over a crash-truncated one it does.

Good news: the region file is *not* rewritten if no chunk in it changed — `RegionFileStorage` only touches a `RegionFile` on read/write/clear. The unit of churn is the chunk. But one dirty chunk rewrites the whole header.

### 1.2 Compression churn (across environments)

`RegionFileVersion.java` (1.21.1) registers: 1 gzip (registered, never selected), 2 `deflate` (**`DEFAULT = VERSION_DEFLATE`**, line 59), 3 `none`, 4 `lz4` (`net.jpountz.lz4.LZ4BlockOutputStream`), 127 `VERSION_CUSTOM` (both wrappers `throw new UnsupportedOperationException()`). `+128` on the scheme byte = external `.mcc`, triggered at `EXTERNAL_CHUNK_THRESHOLD = 256` sectors (`write()` 402–411, `createExternalStub()` 430–437).

`region-file-compression` **does exist** — added 1.20.5 / 24w04a, values `deflate|lz4|none`, default `deflate` ([Server.properties](https://minecraft.wiki/w/Server.properties)), wired to `RegionFileVersion.configure(String)` (95–109). It only sets the global `selected` version for newly-opened region files; existing chunks keep their old scheme byte until rewritten, so one `.mca` can mix schemes.

**Deflate level is not set anywhere.** `new DeflaterOutputStream(out)` → `new Deflater()` → `DEFAULT_COMPRESSION` (-1 → zlib level 6), default strategy, zlib-wrapped. No knob in vanilla.

Determinism of `java.util.zip.Deflater`: for fixed input, level, strategy and no intermediate `Z_SYNC_FLUSH` (default `syncFlush=false`), output is deterministic on a given JDK build — input chunking by the wrapping stream does not matter. **Across JDKs it is not guaranteed.** `java.util.zip` is a JNI shim over a zlib that ships in the JDK and gets bumped ([JDK-8324632, zlib → 1.3.1](https://mail.openjdk.org/pipermail/jdk8u-dev-changes/2024-June/005089.html)), and builds can link the *system* zlib via `--with-zlib=system`, standard for distro JDKs ([JDK-8249963](https://bugs.openjdk.org/browse/JDK-8249963), [JDK-8079759](https://bugs.openjdk.org/browse/JDK-8079759)). Temurin-21-on-Alpine and a distro JDK on Debian can emit different bytes for identical NBT.

LZ4 is worse: `LZ4BlockOutputStream` defaults to `LZ4Factory.fastestInstance().fastCompressor()`, which picks JNI-native vs Unsafe-Java vs safe-Java at runtime by platform — all valid LZ4, not necessarily byte-identical. `region-file-compression=none` removes the whole variable.

### 1.3 NBT serialization churn (map iteration order)

`net/minecraft/nbt/CompoundTag.java` (1.21.1): `private final Map<String, Tag> tags;` (194), public ctor `this(Maps.newHashMap())` (203) — **plain `java.util.HashMap`**. Write path (207+) is `for (String s : this.tags.keySet())` — no sort, no insertion order. `copy()` (620) and `shallowCopy` (615) rebuild with different initial capacities than a map grown by repeated `put`, so the same key set can iterate in a different order.

Iteration order is a function of (key set, `String.hashCode` — specified, stable across JVMs — and table capacity, which is *not* specified and depends on insertion/removal history). Same JVM + same key set + same insertion count → same order. Different capacity → same content, different order.

**But vanilla never round-trips the loaded compound anyway.** `SerializableChunkData.copyOf(ServerLevel, ChunkAccess)` (1.21.4:345) reconstructs the entire chunk NBT from live game objects; `write()` (425+) builds a fresh `CompoundTag`. Concretely:

- `block_entities` is built from `ChunkAccess.getBlockEntitiesPos()` (1.21.4:149–153), which returns `Sets.newHashSet(...)` — a **`HashSet<BlockPos>`**. Any chunk with ≥2 block entities reorders on round trip.
- `structures.starts` / `References` come from `Maps.newHashMap()` fields (1.21.4:80–81).
- Order-*preserving*: `ListTag`, and section palettes — `PalettedContainer` rebuilds palette in on-disk order via `BLOCK_STATE_CODEC`, so `block_states.palette` and packed `data` survive intact if no block changed.

### 1.4 Semantic churn on a pure load→save

| Field | Changes on mere load+save? | Evidence |
|---|---|---|
| `LastUpdate` | **Always** (unless game time frozen) | `ChunkSerializer.write`: `putLong("LastUpdate", getGameTime())` (1.21.1:337); 1.21.4 `SerializableChunkData.copyOf` (405) / `write()` (429). Writes *now*, not what was read. |
| region timestamp word | **Always** | §1.1 |
| sector offset | **Almost always** | §1.1 |
| `block_ticks`/`fluid_ticks` `t` delays | Always, if any tick scheduled | `SavedTick` stores relative delay `t` (`SavedTick.java:19,66`); `load` rebases `gameTime + delay` (76); `copyOf` re-derives via `getTicksForSerialization(getGameTime())` (SCD 396). |
| `block_entities` list order | Whenever ≥2 block entities | §1.3 |
| `InhabitedTime` | Only if a player was within spawning range | `ServerChunkCache.tickChunks` → `incrementInhabitedTime` guarded by `anyPlayerCloseEnoughForSpawning` (1.21.1:380–424). Notably does **not** mark the chunk unsaved (`ChunkAccess.java:439–442`). |
| `DataVersion` | Only on version upgrade | `ChunkStorage.upgradeChunkTag` short-circuits when version matches (1.21.4:41–47); save always writes current. |
| `isLightOn` / `Light` arrays | Flag stays true; arrays recomputed only when `isLighted()` false | `ChunkSerializer.read`:244; `ThreadedLevelLightEngine.lightChunk`:199/209; `ChunkStatusTasks.isLighted`:26–29 |
| `Heightmaps` | Recomputed, but deterministic given identical blocks | `ChunkSerializer.read` 245–262 |
| `blending_data`, `below_zero_retrogen` | Only on old-world upgrade paths | `ChunkSerializer.write` 347/357 |
| `entities/` region file | **Always rewritten on unload**, unconditionally | §1.5 |
| `poi/` region file | Only if a POI section dirty, **or** on DFU upgrade | `SectionStorage` `dirtyChunks` (49), `flushAll` (110–115); `unpackChunk` dirties everything on `versionChanged()` (220–231) |

### 1.5 The killer: untouched chunks get rewritten anyway

The dirty gate is real — `ChunkMap.save(ChunkAccess)` (1.21.1:902–912):

```java
this.poiManager.flush(p_140259_.getPos());
if (!p_140259_.isUnsaved()) { return false; }
p_140259_.setUnsaved(false);
```

(1.21.4 renames to `markUnsaved()` / `tryMarkSaved()` / `isUnsaved()`, `ChunkAccess.java:264–279`.) Autosave (`ChunkMap.saveAllChunks`, 479–508) and unload (`processUnloads` → `save`, 608) both honor it.

**But the flag is set during loading, with no player involvement.** `ChunkAccess.setLightCorrect(boolean)` calls `setUnsaved(true)` **unconditionally** (1.21.1 `ChunkAccess.java:464–468`; 1.21.4 `markUnsaved()`, 397–400). Deserialization calls it (`ChunkSerializer.read`:244). The light status step calls it twice more — `ThreadedLevelLightEngine.lightChunk` sets false then true (196–212), reached via `ChunkStatusTasks.light` (172–178) **even when `isLighted(chunk)` is already true**; the boolean only controls whether light is *propagated*, not whether the flag is stamped.

Net: **every chunk loaded from disk and driven to `full` status is marked unsaved and will be written back at the next autosave or unload, having been touched by nobody.** This is the single most important fact for the dedupe question. You cannot make vanilla skip the write without patching `ChunkAccess.setLightCorrect` / `ThreadedLevelLightEngine.lightChunk` (Mixin).

Entities are worse — **no dirty flag at all**. `PersistentEntitySectionManager.storeChunkSections` (1.21.4:174–194) calls `storeEntities` on unload whenever status is `LOADED`, including the empty case (185 → `EntityStorage.storeEntities` → `write(pos, null)` → `RegionFile.clear`, which stamps a timestamp). `entities/r.x.z.mca` churns on every load/unload cycle regardless of change.

### 1.6 Churn sources ranked by difficulty to eliminate

1. **Trivial — strip at the container layer.** Region timestamps, sector offsets/order, padding, file length, `.mcc` externalization. Content-address the decompressed per-chunk NBT; never the `.mca`.
2. **Trivial — recompress yourself.** Deflate level / zlib version / LZ4 implementation variance. Hash the *plaintext* NBT, or set `region-file-compression=none`. Never hash compressed bytes.
3. **Easy — normalize during encode.** Compound key order (sort lexicographically); `block_entities` (sort by y,z,x), `structures` (sort by namespaced id), `entities` (sort by UUID).
4. **Easy — mask one field.** `LastUpdate` → zero or exclude. Purely informational; nothing in vanilla reads it for behavior.
5. **Moderate, with semantic cost.** `InhabitedTime` — masking destroys real information (mob spawning cost, mansion/monument logic). Quantize, or hash separately from terrain.
6. **Moderate.** Tick lists — normalize relative `t` to absolute trigger ticks, or hash as a delay-invariant multiset.
7. **Moderate.** `entities/` — unconditional rewrite means hashing decoded, order-normalized entity lists with volatile fields (`Motion`, `Air`, `PortalCooldown`, `TicksFrozen`, tick-stamped brain memories) excluded. UUID is stable. Expect real churn regardless: entities move.
8. **Hard.** `DataVersion` + DFU. Content addressing is only meaningful *within* a DataVersion; a version bump is a full cache invalidation. Directly relevant to map #1's "surviving Minecraft version upgrades is first-class".
9. **Hard, low value.** Light arrays — deterministic given identical blocks and not recomputed when `isLighted()`, but large, and any relight rewrites them.
10. **Hardest — cannot fix from outside.** The `setLightCorrect → markUnsaved` path. A canonicalization layer must treat "identical content, new write" as the *normal* case, not the exception.

### 1.7 What a canonicalization layer must do

1. **Own the container.** Parse `.mca` per chunk index. Discard offset table, timestamp table, padding, file length, compression scheme byte. Inline `+128` external `.mcc` payloads.
2. **Decompress before hashing.** zlib/LZ4 output is not a stable function of input across JDKs/platforms.
3. **Canonically re-encode.** Sort compound keys byte-wise on the modified-UTF-8 key. Preserve `ListTag`/array order (semantically meaningful for palettes and packed data). Sort the lists vanilla emits in hash order.
4. **Zero or exclude volatile scalars.** `LastUpdate` always; `DataVersion` folded into the cache namespace, not the content hash; optionally `InhabitedTime`.
5. **Normalize tick lists** to absolute trigger ticks.
6. **Hash `region/`, `entities/`, `poi/` separately** — different volatility budgets. `entities/` churns constantly; `region/` is stable under this scheme; `poi/` is dirty-tracked and mostly stable within a DataVersion.
7. **If also writing deterministically:** pin the encoder (vendored deflate at a fixed level, or `none`), and lay chunks out sequentially from sector 2 in index order, MCA-Selector style, carrying original timestamps forward instead of stamping `now`.

With 1–5 in place, a load-and-unload with genuinely zero world change hashes identically. Without them, it never does.

No widely-used "mca normalizer" exists. MCA Selector's writer (`io/mca/MCAFile.java:122–155`) walks indices 0..1023 writing back-to-back from `globalOffset = 2` and writes `chunk.getTimestamp()` — the **preserved** original, not `now`. That is a compacting canonical layout, arrived at almost by accident, and the two hardest container-level problems solved. But it re-serializes via `Querz/NBT` `CompoundTag`, itself `new HashMap<>(8)` (`CompoundTag.java:23,32`), and recompresses with a bare `new DeflaterOutputStream` at the JDK default (`io/mca/Chunk.java:61–69`) — so key order and compressed bytes are as fragile as vanilla's. Amulet's Python `TAG_Compound` is dict-backed (insertion order survives a pure read→write), but its pipeline decodes to a universal IR and re-encodes, so ordering is not preserved end to end. `fastnbt`, `hematite`, `anvil-parser`, `nbt2json` — none advertise canonical output. **Canonical NBT has to be built.**

---

## 2. Prior art

### 2.1 mcagit — the only real chunk-granular VCS

[github.com/BangRocket/mcagit](https://github.com/BangRocket/mcagit) — Rust, GPL-3.0, created 2026-06-03, last push 2026-07-06, **0 stars, 0 forks, 12 open issues, solo author.** Commit log shows heavy agent-assisted development.

- **Granularity: chunk.** Object id = `blake3(uncompressed canonical NBT)`, zstd-compressed, packfiles. Diffs are semantic — region → chunk → NBT element, matching list elements by *identity* (block coords, entity UUID, inventory slot, `id`) so a reorder is not a rewrite. **It independently arrived at the same canonicalization conclusion as §1.7.**
- **Round-trip: semantically lossless, not byte-identical.** Its own README: "Region files written on checkout are valid Anvil (zlib chunks) but **not byte-identical to Minecraft's own output** — semantic diff / `verify` is the equivalence check (an unchanged chunk hashes identically regardless of on-disk compression)." Handles zlib/gzip/none/lz4, external `.mcc`, standalone `.dat`, paletted `block_states`/`biomes`. Issue #40 "Per-chunk isolation for unsupported (type-127 Custom) chunks" — modded chunks are a known gap, directly relevant to map #1's mod-expansion question.
- **Partial restore: yes.** `checkout --region X,Z` (repeatable); `clone --filter blob:none` promisor partial clone backfills leaf chunks on demand.
- **Concurrency: unaddressed.** Offline CLI over the world dir. No save-off/save-on, no mod component. Its biggest practical gap.
- **Self-reported perf** (`dobbscraft`, 2.4 GB, 312,717 chunks, 8 cores): cold commit ~44 s, incremental ~12 s, checkout ~57 s, semantic diff 23–26 s, 8 snapshots ≈19 GB raw → **2.2 GB deduped** (8.6×). Persistent `chunkcache.json` skips decode of unchanged chunks. Unreplicated — one dev, one world.
- Full git work-alike surface: add/commit/branch/merge/rebase/stash/bisect/reflog/gc, SSH-signed commits, hooks, http/ssh/s3/azure remotes. Cross-object pack deltas not implemented.
- Open RFCs worth reading as a design map: #33 retroactive grief forensics + surgical rollback, #34 diff-to-schematic export, #36 MCA-Selector-compatible chunk query language, #37 region pruning across history, #38 backup-grade reliability.

**Closest thing to map #1's problem statement that exists, and unproven.**

### 2.2 FastBack — mature, region granularity, and the best concurrency answer

[github.com/pcal43/fastback](https://github.com/pcal43/fastback) · [docs](https://pcal43.github.io/fastback) — Java, GPL-2.0, 202★, last push 2026-07-10, release `0.34.0+26.2.0`, MC 26.2 on Fabric + Forge, client and dedicated server. The only mature git-based world tool with real adoption.

- **Granularity: whole file.** Auto-writes a `.gitattributes` routing `*.mca`, `*.dat`, `*.dat_old`, `*.jar`, `*.xz`, `*.zip` through **Git LFS**; `.gitignore` is just `session.lock` and `.DS_Store`.
- **Round-trip: byte-exact.** Never parses NBT — it copies files.
- **Partial restore: no.** `/backup restore <snapshot>` writes a full copy elsewhere; "files in the current world are never touched by restore." Manual `git checkout` of a snapshot branch is documented but has no chunk/region selection.
- **Concurrency: solved properly — steal this.** `MinecraftServerMixin` injects at `saveAllChunks`/`saveEverything` HEAD and **hard-cancels vanilla saves while a backup is in progress** ("Allows us to disable vanilla saving during 'git add' to avoid coherency problems in the backup snapshots"), and redirects `autoSave` to fire `autoSaveCompleted()` so backups chain off a completed autosave.
- **Maintainer's stated ceilings** (faq.md): designed for worlds **up to ~5 GB**; "if you're running a server with a 200GB world, you're probably better off sticking with rsync"; GitHub only recommended **under 500 MB**.
- On the git-for-binaries objection: "most people think that 'git is bad for binary files.' But with careful handling, git can actually be used to store just about anything. *Technical detail: FastBack disables delta compression, stores each backup snapshot in an **orphan branch** and aggressively prunes reflogs and tracking branches.*"
- **The orphan-branch choice matters:** snapshots are `snapshots/<world-uuid>/<timestamp>` orphan branches — **no linear history, no diffing between snapshots**. It is a dedup-by-content store wearing git's clothes, not a version history. Incompatible with map #1's cherry-pick requirement.
- **A reversed decision worth noting:** as of 0.17.1 native `git` + `git-lfs` on `PATH` are required; JGit mode dropped. Reason (native-git.md): "JGit … has proven to have some annoying differences from native git and is also much less performant. And it's just become too burdensome to support two modes, especially when one of them is unreliable. Requiring native git also ensures that backups will always be manageable with the standard git command-line tool (which is not a guarantee with jgit)."

### 2.3 MineGIT — healthiest of the mods

[github.com/ModMonster/MineGIT](https://github.com/ModMonster/MineGIT) · [Modrinth](https://modrinth.com/mod/minegit) — MIT, Java, 29★, last push 2026-07-24, ~3,000 downloads, MC 1.0 → 26.3-snapshot including Beta 1.5, across Fabric/Forge/NeoForge/Babric/Ornithe. Client-side cloud-save. Granularity: changed files in the save folder, committed on exit-to-title, pushed to GitHub/GitLab/Codeberg/Gitea/Forgejo. Byte-exact (file copy). No partial restore. Sidesteps concurrency by only committing on world exit.

### 2.4 The GitMC cluster — all toys, all effectively abandoned

The name "GitMC" is contested; there are four separate mods, none with meaningful adoption.

| Project | Repo | Granularity | Status |
|---|---|---|---|
| **GitMC** (Modrinth `wE28pnbv`) | [Aleksej-Ranke/gitmc](https://github.com/Aleksej-Ranke/gitmc) | Whole world dir via embedded JGit; per-world `.git`; `.gitignore` excludes `session.lock` + `playerdata/`. Claims "restore specific region files from previous commits" — **region, not chunk**. | **Dead.** MIT, Kotlin, 2★, 6 commits total, all on 2026-04-03, never touched since. 43 downloads. Fabric, MC 26.1 singleplayer only. |
| **MCGit** | [itzmetanjim/mcgit](https://github.com/itzmetanjim/mcgit) | **Genuinely different — block-level.** Tracks individual blocks/entities staged by coordinate (`/git add <coords>`, cuboids, `hollow`/`outline`) and *replays* them by issuing `setblock` commands, because it is client-side. Supports clone/fork/pull/push of other people's builds. | GPL-3.0, Kotlin, 5★, 168 downloads, last push 2026-07-02. README admits `"Couldn't set block"` errors are "perfectly normal" and credentials are "stored unencrypted as plaintext". |
| **GitWorlds** (`MkTZNUbs`) | not linked from Modrinth | Whole world, per-session branch, auto-commit every 10 min. Requires system git. | NeoForge, MC 1.21.8, 64 downloads, ~10 months stale. |
| **Git Craft** | [NekoMonci12/Git-Craft](https://github.com/NekoMonci12/Git-Craft) | An in-game git CLI for Paper servers. Repo-level, nothing Minecraft-aware. | 51 downloads, ~1 year stale, MC 1.21–1.21.6. |

**Why they stalled:** no maintainer statement exists for any of them. The evidence is the commit clocks (GitMC: 6 commits in one 17-minute burst) and download counts in the low double digits.

### 2.5 Build The Earth — deliberately does NOT version-control the world

Surveyed the entire [BuildTheEarth org](https://github.com/BuildTheEarth) (46 repos). **There is no world-versioning, world-backup, world-sync, or world-diff repo of any kind.** The repos are `terraplusplus` (terrain gen, 135★, active), `BuildTeamTools`, `BTETerraRenderer`, `projection`, `CubicPaper`, plus Discord bots and websites. `docs`, `docs-site`, `BTE-Server`, `Plot-System-BTE.net` are **archived**.

Their actual model is **schematic-level, not world-level, and database-mediated**:

- [AlpsBTE/Plot-System](https://github.com/AlpsBTE/Plot-System) (MIT, Java, active, last push 2026-07-10). Builders never touch the main world. Each builder is teleported into an isolated **plot world** (focus mode = void island; inspiration mode = plot + surroundings; city-inspiration mode = shared world, explicitly "not fully stable and still in BETA"). Plot state lives in **SQL** (`src/main/resources/DATABASE.sql`); plots move as **schematics** (`PlotSchematicPasteTask.java`, `AbstractPlotGenerator.java`, `DefaultPlotGenerator.java`). Completed plots pass a **review** workflow (`ReviewPlotTogglesMenu.java`) before being pasted.
- `BuildTheEarth/GeneratorCollections` is "A collection of schematics that are used by the Generator in the BuildTeamTools plugin."

So the only planet-scale collaborative build's answer to the merge problem is: **don't merge worlds — merge schematics through a review gate, and keep metadata in SQL.** Caveat: no explicit written statement "we rejected VCS" was found; the finding is absence-of-artifact plus the affirmative design of Plot-System.

Independently, [syncmatica](https://github.com/sakura-ryoko/syncmatica) (server-wide shared litematics, MC 1.16.5–1.21.11, actively maintained fork) reaches the same conclusion by a different route: **lock-based, single-copy-on-server, not versioned** — unlock a placement to edit, re-lock to publish. Pessimistic locking, not merging.

### 2.6 Amulet — lossy, and now commercial. Do not build on it.

[Amulet-Team/Amulet-Core](https://github.com/Amulet-Team/Amulet-Core) — 246★. Two live lines: stable `1.9.x` (Python, `1.9.43` on 2026-07-27, very active) and the **`2.0` rewrite as default branch** — a **C++ core with pybind11 bindings** (`src/amulet/core/{chunk,block,block_entity,entity,biome,palette,selection}/*.cpp`, CMake), latest tag `2.0.10a0` (2026-07-11), still alpha. v2 restructures a chunk into **components** (`block_component`, `block_entity_component`, `biome_3d_component`, `section_array_map`) — architecturally a much better fit for per-chunk addressing than v1.

- **Per-chunk API: yes** — v1 `amulet.api.level.base_level.chunk_manager`, `FormatWrapper` subclasses, `amulet.api.chunk` with `blocks`/`biomes`/`entities`/`block_entities`/`status`.
- **Lossless round-trip: NO — disqualifying.** Amulet is a *converter*: it decodes into a universal IR and re-encodes; data outside its model is dropped. Its own tracker: [#1080 "NBT Data not being copied over"](https://github.com/Amulet-Team/Amulet-Map-Editor/issues/1080), [#787 "(Unopened) containers dont retain their NBT-Data (loot-tables) after conversion"](https://github.com/Amulet-Team/Amulet-Map-Editor/issues/787), [#887 "Deleting or replacing blocks with NBT data does not remove NBT data"](https://github.com/Amulet-Team/Amulet-Map-Editor/issues/887).
- **License is a hard blocker.** `Amulet-Core/LICENSE` on branch `2.0`, added 2026-01-14 (commit "Add licence (#450)"), in full: *"Copyright (c) 2026 Amulet-Team. All rights reserved. **A licence must be purchased to use this software.** See https://www.amuletmc.com/"*. GitHub reports `NOASSERTION` for Amulet-Core and Amulet-Map-Editor. Amulet-Map-Editor (2,217★) now says "**Purchase and download** the installer … from amuletmc.com". **Incompatible with map #1's public repo.**

### 2.7 MCA Selector — healthy, MIT, and can splice individual chunks

[Querz/mcaselector](https://github.com/Querz/mcaselector) — MIT, Java 21, 4,692★, last push 2026-07-18, release 2.8 on 2026-06-15. MC 1.2.1 → 26.2+ (DataVersion 4902+), including separate `region`/`poi`/`entities` folders.

- **Yes, it splices individual chunks between worlds.** [CLI mode](https://github.com/Querz/mcaselector/wiki/CLI-Mode) (`--headless`) has `select`, `export`, `import`, `delete`, `change`, `cache`, `image`. `export` extracts chunks by filter query or CSV selection; `import` inserts chunks into a target world with X/Z chunk offsets, Y section offsets, and `--overwrite`; `change` mutates NBT across a selection. Selections persist as **CSV** — a clean interchange format for "which chunks changed". Filter language supports `AND`/`OR`/parens (`"xPos >= 0 AND xPos <= 31"`); 2.x ships Groovy JSR-223 scripting for custom filters.
- **Round-trip:** operates on raw chunk NBT via Querz/NBT, not a universal IR, so far closer to lossless than Amulet.
- **Caveats from its own tracker:** [#94 headless mode will not export poi regions](https://github.com/Querz/mcaselector/issues/94), [#180 export mode is modifying source files](https://github.com/Querz/mcaselector/issues/180) — you cannot treat the source world as read-only. 236 open issues. README: "MCA Selector modifies and deletes chunks in your Minecraft world. Please make backups."
- **Concurrency:** none. Offline tool, no server integration.
- [Querz/NBT](https://github.com/Querz/NBT) — MIT, Java, 221★, last push **2025-10-27** (quiet, not dead). mcaselector 2.8 pins it to commit `13516d666a` via JitPack — the maintainer pins rather than tracks.

### 2.8 The counter-argument camp

- [elytra/BTFU](https://github.com/elytra/BTFU) — Scala, no license file, 16★, **last push 2021-05-04**. Explicitly rejects the approach in its README: "instead of a homebrewed half-baked jvm attempt at incremental backups … BTFU uses standard tools" — `rsync -ra --delete` + `cp -al` hardlink snapshots every 5 minutes with intelligent culling. Crucially it **"assumes control of the save-off and save-on commands. It turns off saving for each backup, then turns it back on."** Same concurrency solution as FastBack, no VCS.
- [nicolaschan/minecraft-backup](https://github.com/nicolaschan/minecraft-backup) — the mainstream server answer: tar or **restic**, RCON/screen/tmux/docker aware. No git, no version semantics.
- FastBack's FAQ is the best-argued *pro*-git primary source, and it concedes the 5 GB ceiling.

### 2.9 Library building blocks

| Library | Lang | License | Last push | Note |
|---|---|---|---|---|
| [Querz/NBT](https://github.com/Querz/NBT) | Java | MIT | 2025-10-27 | NBT + `.mca` read/write, custom tags. De-facto JVM choice; mcaselector's backend. |
| [VilleOlof/mca](https://github.com/VilleOlof/mca) | Rust | — | active | Claims fastest `.mca` reader/writer; auto chunk decompression. |
| [HubTou/MCA2NBT](https://github.com/HubTou/MCA2NBT) | C | BSD-3 | 2024-03-30 | **Literally the exploder**: `.mca` → one uncompressed NBT file per chunk. 17★, dormant, tiny, forkable. |
| [bartimaeusnek/RegionSplitter](https://github.com/bartimaeusnek/RegionSplitter) | Java | MIT | 2019-04-22 | "Get chunks as files out of Minecraft's MCA files." 1★, abandoned, exact primitive. |
| [fidian/mca-json](https://github.com/fidian/mca-json) | TS | NOASSERTION | 2026-03-01 | MCA + NBT ↔ JSON **and back**. Round-trip-oriented, which most parsers are not. |
| [MonnaiRealms/region_converter](https://github.com/MonnaiRealms/region_converter) | Rust | MIT | 2026-07-12 | MCA ↔ Linear / BLinear v2/v3. Relevant if a git-friendlier on-disk format is wanted. |
| [HiveGamesOSS/Chunker](https://github.com/HiveGamesOSS/Chunker) | Java | MIT | 2026-07-05 | 945★, Mojang/Hive-backed Java↔Bedrock converter with CLI. Best-maintained format abstraction, and genuinely MIT — the Amulet replacement. |
| [Fenixin/Minecraft-Region-Fixer](https://github.com/Fenixin/Minecraft-Region-Fixer) | Python | GPL-3 | 2026-03-22 | 618★, maintained. Canonical reference for the corruption modes you will hit writing `.mca`. |
| [mircokroon/minecraft-world-merger](https://github.com/mircokroon/minecraft-world-merger) | Java | none | 2019-05-05 | Merges worlds by combining `.mca`, overwrite/skip on overlap. Prior art for merge semantics; no license, abandoned. |
| [owengage/fastnbt](https://github.com/owengage/fastnbt) | Rust | — | active | Serde-style NBT/Anvil codec. |
| [maruohon/litematica](https://github.com/maruohon/litematica) + [syncmatica](https://github.com/sakura-ryoko/syncmatica) | Java | — | active | Schematic-granularity alternative; see §2.5. |

---

## 3. Technique evaluation

### 3.1 Exploded chunks + Git dedupe

**Content addressing — dedupe is free and exact.** Object id = SHA-1 of `"blob <bytesize>\0" + content`, zlib-deflated into `.git/objects/` ([Git Internals — Git Objects](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects)). Identical bytes ⇒ identical hash ⇒ stored once, globally, across paths and commits. An unchanged chunk in a new commit costs **zero** new blob storage.

**Measured** (1024 files `r.0.0/c.X.Z.nbt`, ~10 KB zlib-compressed NBT-like payload each):

| Measurement | Value |
|---|---|
| Tree object for a 1024-entry region dir | **39,296 bytes** raw (~38.4 B/entry: mode + name + NUL + 20-byte binary SHA) |
| Repo after commit 1 (1024 blobs) | 10,317,648-byte packfile vs 10,274,816 bytes of input — **pack larger than input** |
| Commit 2 = re-save all 1024, change exactly 1 | `git status` reports **1** modified; 4 new loose objects (blob, region tree, root tree, commit), 34 KiB |
| Packfile growth for that commit | **+10,256 bytes** — the 10,034-byte blob plus **~200 bytes** for both trees and the commit |

**Tree churn is a non-issue once packed** — successive versions of a 1024-entry tree delta beautifully (~200 bytes). Before `gc` it is real: each commit touching one region writes a fresh ~24 KiB loose tree; 1,000 small commits ⇒ ~24 MB of loose trees until repacked.

**Scale of a 1024×1024-chunk world** = 1,048,576 chunks = 1,024 region dirs × 1,024 chunks ⇒ **~1.05 M blobs + 1,025 tree objects per commit-state** (region trees ≈ 40 MB raw / ~25 MB stored). At 2–8 KB compressed per chunk, one snapshot is **~2–8 GB of blobs**.

**Delta compression / gc: neutral-to-harmful.** `--window` default 10, `--depth` default 50 (max 4095); `pack.windowMemory` unlimited; `pack.deltaCacheSize` 256 MiB; `pack.deltaCacheLimit` 1000 ([pack config](https://raw.githubusercontent.com/git/git/master/Documentation/config/pack.adoc), [git-pack-objects](https://git-scm.com/docs/git-pack-objects)). `core.bigFileThreshold` default **512 MiB** — above it objects are not deltified ([core config](https://raw.githubusercontent.com/git/git/master/Documentation/config/core.adoc)); chunk blobs are ~10 KB, so it never fires and Git burns CPU trying to deltify all of them. **NBT chunk data in region files is already zlib-compressed** — compressed bytes are high-entropy, and a one-byte upstream change desynchronizes the whole deflate stream, so deltas between two zlib streams of near-identical NBT are worthless. The measured pack came out 0.4% *bigger* than input.

> **Storing chunks decompressed (raw canonical NBT) is the single highest-leverage decision.** It makes both zlib-in-pack and xdelta actually work, and it is the same decision §1.7 forces for determinism. The two requirements agree.

**GitHub limits.** Files >50 MiB warn, >100 MiB blocked; repos "ideally less than 1 GB", "strongly recommended less than 5 GB" ([About large files](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)). A 1024×1024-chunk world blows past this on the first commit.

**Index/worktree performance at 1M+ files** — the known-hard regime Microsoft attacked. The Windows repo: "over three million entries" in the index (400 MB → 250 MB with index v4), 90 M objects, 100+ GB compressed ([Introducing Scalar](https://devblogs.microsoft.com/devops/introducing-scalar/)); fsmonitor took `git status` from **12.2 s → 1.5 s at 700,000 populated files**. GitHub's sparse-index work: a 2 M-file monorepo with a 180 MB index and 1.3 s `git status`, dropping to <10 MB and <200 ms ([Make your monorepo feel small](https://github.blog/open-source/git/make-your-monorepo-feel-small-with-gits-sparse-index/)). Mitigations, all first-class today: `feature.manyFiles` (= `index.version=4`, `index.skipHash=true`, `core.untrackedCache=true`) ([feature config](https://raw.githubusercontent.com/git/git/master/Documentation/config/feature.adoc)), `core.fsmonitor=true`, commit-graph, multi-pack-index, [scalar](https://git-scm.com/docs/scalar), sparse-checkout, partial clone. Partial clone's documented caveat bites: "Dynamic object fetching invokes fetch-pack once **for each item**… This may incur significant overhead" ([partial-clone](https://git-scm.com/docs/partial-clone)) — jumping to a far-off biome would trigger thousands of individual fetches.

**Filesystem tax.** NTFS default cluster 4 KB ([NTFS overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview)); ext4 default block 4 KiB. Exploded chunks of 2–20 KiB average ~50% slack at the small end, plus one MFT/inode record each — order **1–2 GB of pure slack + metadata for 1 M chunks**, and directory enumeration of 1,024 × 1,024 on every `git status` unless fsmonitor/untracked-cache is on.

**Verdict:** dedupe works perfectly; tree churn is cheap after gc. The killers are absolute scale and pre-compressed payloads.

### 3.2 Textconv diff driver for NBT

`diff.<driver>.textconv` takes a filename and emits text on stdout. **"Diffs generated by textconv are not suitable for applying"**; only `git diff`, the `git log` family and `git show` convert — `git format-patch` never does ([gitattributes](https://git-scm.com/docs/gitattributes)). `diff.<driver>.cachetextconv=true` caches indefinitely in `refs/notes/textconv/<driver>`, invalidated when the textconv config changes. `diff.<driver>.binary=true` keeps binary treatment *and* textconv — needed because the `binary` macro is literally `[attr]binary -diff -merge -text`, which would otherwise disable the driver.

**Storage, merge, and blob identity are entirely unaffected. Textconv is display-only.**

Prior art is thin and hobbyist: a [PHP NBT textconv gist](https://gist.github.com/Radon8472/fdf8f698accc0e2cb5953ec21b9fc7be) (`*.dat *.nbt *.mca diff=nbt` + `git config diff.nbt.textconv "php nbt-gitdiff.php"`, JSON output, noted UTF-8 mangling), an older ["Versioning your saves" gist](https://gist.github.com/in5ikt/817448), and GitMC (§2.4), which does whole-`.mca` commits with no diffing story. Nothing production-grade.

**What an NBT diff actually looks like, and why it misleads.** A section's `block_states` is `palette` + `data`, "a packed array of 4096 indices pointing to the palette, stored in an array of 64-bit integers", index width = "the minimum amount of bits required to represent the largest index in the palette, and then set to a minimum size of 4 bits" ([Chunk format](https://minecraft.wiki/w/Chunk_format)). Since 1.16, "the indices are **not packed across multiple elements** of the array" — an index that doesn't fit in the remaining bits starts at bit 0 of the next long.

Placing one block that introduces a 17th palette entry:

- bits/entry 4 → 5; entries per long floor(64/4)=16 → floor(64/5)=12; array length ceil(4096/16)=**256 longs (2048 B)** → ceil(4096/12)=**342 longs (2736 B)**.
- Every one of the 4096 indices moves to a new bit offset. **100% of the `data` array bytes change** for a one-block edit, and it grows 688 bytes.
- Without a width change, a single edit rewrites one long (8 B) — but under the pre-1.16 straddling scheme it could touch two.

So a textconv driver that prints `data` as hex/longs produces a full-array diff for a one-block change. A *useful* driver must decode palette + bitpack into per-coordinate block names (`[3,7,11] minecraft:stone -> minecraft:torch`). That is a real decoder, not `nbt2json`. And it changes nothing about storage: the blob still differs by ~2.7 KB.

### 3.3 Custom merge drivers

`merge.<driver>.driver = cmd %O %A %B %L %P` — `%O` ancestor, `%A` current (**result must be written here**), `%B` other, `%L` conflict-marker size, `%P` final pathname, plus `%S/%X/%Y` labels; exit 0 = clean, non-zero = conflict, >128 = driver crashed. `merge.<driver>.recursive` picks the driver for inner merges of multiple ancestors ([gitattributes](https://git-scm.com/docs/gitattributes)).

Working precedents for structured/binary merge:

- **nbdime** for Jupyter `.ipynb` — installs diff and merge drivers via gitattributes (`nbdime config-git --enable --global`), understands notebook structure, auto-resolves generated fields like execution counts, falls back to conflict markers plus a web mergetool ([docs](https://nbdime.readthedocs.io/en/latest/)). **Best-case template**: schema-aware 3-way merge over an addressable tree of independent cells — structurally the same shape as a chunk of independent block coordinates.
- **UnityYAMLMerge** for Unity scenes/prefabs — ships with the Editor, `driver = UnityYAMLMerge.exe merge --force --fallback none %O %B %A %P`, with a `mergespecfile.txt` fallback chain ([Unity manual](https://docs.unity3d.com/6000.3/Documentation/Manual/SmartMerge.html)). Works because scenes are YAML documents of GUID-keyed objects. Practitioner consensus remains "helps a lot, but avoid scene conflicts in the first place", and there are documented cases of it silently not being invoked ([github-for-unity#943](https://github.com/github-for-unity/Unity/issues/943)).

**Is a 3-way chunk merge semantically meaningful?** Partially, and only after decoding:

- **Yes** for spatially disjoint edits: decode both sides to per-coordinate maps, merge coordinate-wise, re-pack the palette. Achievable, and structurally what nbdime does for cells.
- **No** at byte level: §3.2's bit-repacking guarantees two independent one-block edits produce totally different `data` arrays from the same ancestor. Any textual/binary 3-way merge conflicts 100% of the time.
- **Ill-defined** for the rest: block entities; entity lists (UUID identity but continuous position); `Heightmaps` and lighting (derived — recompute, don't merge); tick queues (`block_ticks`/`fluid_ticks` are scheduled-time-relative; merging can produce physically impossible states); `InhabitedTime`; POI and structure references that span chunks. Merging chunk X cleanly while chunk X+1 came from the other branch can break multi-chunk structures and portal linkage — **directly relevant to map #1's Immersive Portals requirement.**

Practical stance: a driver that (a) decodes, (b) merges block-by-block, (c) takes-ours/takes-theirs on derived fields and recomputes heightmaps/light on next load, (d) conflicts loudly on entity/tick divergence, is buildable. Byte-level or textconv-based merging is not.

### 3.4 Alternatives

- **Git LFS.** Pointer is three lines: `version`, `oid sha256:…`, `size` ([spec](https://github.com/git-lfs/git-lfs/blob/main/docs/spec.md)); bytes live in `.git/lfs/objects/` sharded by SHA-256, whole-file, **no delta, no sub-file dedupe**. It does *not* defeat per-chunk dedupe if you explode chunks — identical bytes ⇒ identical SHA-256 ⇒ one object. What it defeats is scale sanity: 1 M chunks means 1 M pointer files (~130 B each ≈ 130 MB of Git blobs, plus the same 1 M index entries) and 1 M HTTP object transfers per clone. Limits: per-file 2 GB Free/Pro, 4 GB Team, 5 GB GHEC ([about LFS](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage)); quota 10 GiB storage + 10 GiB bandwidth Free/Pro, 250 GiB each Team/GHEC ([LFS billing](https://docs.github.com/en/billing/concepts/product-billing/git-lfs)). A 5 GB world snapshot exhausts a Free plan on commit one.
- **git-annex** — [same key/value out-of-band model](https://git-annex.branchable.com/), many special remotes, location tracking. Same per-file overhead; better if the bulk payload lives on your own storage.
- **Xet-style content-defined chunking** — rolling-hash variable-size chunks, dedupe within *and* across file versions rather than per file; HuggingFace report 50% storage/transfer improvement over LFS, CORD-19 uploads 47 min → 24 min ([From files to chunks](https://huggingface.co/blog/from-files-to-chunks)). Architecturally the closest match to "a world is 99% unchanged bytes", and notably it would let you keep **whole region files** rather than exploding them — CDC finds the unchanged spans itself. But it only works on *decompressed* data, for the same reason deltas do. **Does not give per-chunk cherry-pick**, so it fails map #1's standing constraint as a primary mechanism, though it is a candidate for the bulk-storage layer.
- **DVC / plain object storage / purpose-built CAS.** Given ~1 M objects per snapshot, the honest option is: Git for the small, human-meaningful, mergeable metadata (datapacks, `level.dat`, config, scripts), and a CAS keyed by canonical chunk hash for the bulk, with Git holding a manifest. This is exactly what `mcagit` built.
- **`filter.<driver>.clean/smudge` as the canonicalization hook.** The correct place to put §1.7: clean = decompress + canonicalize on check-in, smudge = recompress on checkout. `clean` must be idempotent; neither may touch the disk (pure stdin/stdout); `%f` gives the filename; `filter.<driver>.required=true` makes failure fatal instead of silent passthrough; changing a clean filter requires `git add --renormalize .` ([gitattributes](https://git-scm.com/docs/gitattributes)). **Performance catch:** the default protocol spawns one process per blob — 1 M process spawns, fatal on Windows. `filter.<driver>.process` uses the long-running process protocol (pkt-line handshake, capabilities `clean`/`smudge`/`delay`) to handle all blobs for the lifetime of one Git command ([protocol doc](https://raw.githubusercontent.com/git/git/master/Documentation/technical/long-running-process-protocol.adoc)). If you build a clean/smudge filter, `process` is mandatory. Note the smudge side means the checked-out world is not byte-identical to what Minecraft wrote — **round-trip fidelity of your NBT encoder becomes a correctness requirement**, which is precisely the equivalence check `mcagit` implements as `verify`.

---

## 4. Implications for map #1

- **Per-chunk cherry-pick is not blocked by determinism** — but it is blocked by naive determinism. It requires a canonicalization layer (§1.7) as a precondition, not an optimization. Budget for building canonical NBT; nothing off the shelf does it.
- **Both determinism (§1.7) and Git efficiency (§3.1) independently demand storing decompressed, canonically-ordered NBT.** That convergence is the strongest signal in this research.
- **Concurrency has one settled answer, used by every serious project**: disable vanilla saving for the duration of the snapshot. FastBack does it with a `saveAllChunks`/`saveEverything` mixin; BTFU seizes `save-off`/`save-on`. A mod loader is already a standing constraint, so the mixin route is open.
- **Scale is the unresolved risk, not correctness.** GitHub recommends <5 GB; FastBack's maintainer puts git-over-worlds at ~5 GB local / 500 MB on GitHub. A 1024×1024-chunk world is 2–8 GB per snapshot before history. Millions of Zelda-map chunks needs a sizing prototype and probably `feature.manyFiles` + fsmonitor + sparse-index + partial clone, or splitting the payload out of GitHub entirely.
- **`mcagit` is the design to read before designing anything.** Chunk-granular, canonical-NBT-hashed, semantic diff, partial checkout by region, promisor partial clone. Zero users, no concurrency story, GPL-3.0. Treat as a reference design and a fork candidate, not a dependency.
- **`DataVersion` / DFU makes content addressing valid only within a Minecraft version.** A version bump invalidates every hash. Given "surviving Minecraft version upgrades is a first-class requirement", the version-upgrade commit is a full-world rewrite by construction — worth an explicit ADR.
- **Modded chunks are a known open problem** even in the one project that tried (`mcagit` #40, type-127 Custom chunks). Vanilla's `VERSION_CUSTOM` wrappers literally `throw new UnsupportedOperationException()`.
- **Amulet is off the table** on license grounds alone. Use Querz/NBT or HiveGamesOSS/Chunker (both MIT) for format handling, MCA Selector CLI for chunk splicing and CSV selections.
- **The schematic-granularity escape hatch is real and production-proven** (BTE plot system, syncmatica locking). If per-chunk Git proves untenable at scale, "isolated build worlds + reviewed schematic paste + SQL metadata" is the only approach with a planet-scale existence proof — at the cost of abandoning map #1's core mechanism.
