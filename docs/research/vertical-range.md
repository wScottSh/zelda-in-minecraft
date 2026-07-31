# Vertical range: datapack ceilings vs Cubic-Chunks-class mods

Research for [issue #7](https://github.com/wScottSh/zelda-in-minecraft/issues/7). Investigated 2026-07-31.

## Bottom line

- **Max achievable height without touching chunk storage: 4064 blocks, Y = −2032 to 2031.** Pure vanilla `dimension_type` datapack, no mod. This is 10.6× the vanilla 384.
- **Height is a ratchet, not a day-zero irreversible choice — but the ratchet only turns one way.** *Growing* the range on an already-generated world preserves block data. *Shrinking* it — including removing the datapack — destroys chunks on 1.21.2 and later. So the regret case is picking too big and wanting to come back down, not picking too small.
- **Caveat that outranks all of the above: Immersive Portals is dead.** Its repo was archived 2026-04-21, stranded on MC 1.21.1. Issue #1 makes IP a standing requirement, so the project's realistic target version is 1.21.1. (The widely-repeated claim that 1.21.1 is the last "safe" version for shrinking turns out to be **unverified** — see the honesty note in §3. Plan as if shrinking is catastrophic on every version.)
- **No Cubic-Chunks-class mod has shipped on any modern Minecraft.** Anything claiming more than 4064 is rewriting chunk storage and says so in its own corruption warnings.

---

## 1. Version reality check

Minecraft Java moved to `year.drop.hotfix` versioning in December 2025. `1.21.11` was the last of the old scheme; **26.1** was the first 2026 drop (first fully unobfuscated release, requires Java 25); **26.2** shipped 2026-06-16; 26.3 is in snapshot.
Sources: [Java Edition version history](https://minecraft.wiki/w/Java_Edition_version_history), [new version numbering system](https://www.minecraft.net/en-us/article/minecraft-new-version-numbering-system), [Java Edition 26.1](https://minecraft.wiki/w/Java_Edition_26.1), [Java Edition 26.2](https://minecraft.wiki/w/Java_Edition_26.2).

But the version this project can actually run is set by Immersive Portals, not by Mojang — see §5.

## 2. Maximum height via dimension-type datapack

The [Dimension type](https://minecraft.wiki/w/Dimension_type) wiki page (documented current through snapshot 26.2-snap1) states the constraints verbatim:

- `min_y` — "Must be between -2032 and 2031 and be a multiple of 16"
- `height` — "Must be between 16 and 4064 and be a multiple of 16"
- `logical_height` — "Cannot be greater than [Int] height"
- "The maximum building height = min_y + height - 1, which cannot be greater than 2031"

**So the ceiling is 4064 blocks total, Y = −2032 … 2031, and it is unchanged as of 26.2.** No mod, no format change, no loader required. This is 254 chunk sections per column versus vanilla's 24.

Two datapacks package exactly this and are current:

| Pack | Range | MC versions | Last updated |
|---|---|---|---|
| [2032 World Height](https://modrinth.com/mod/2032-world-height) | Y≤2031, all dimensions | 1.17 → 26.3-snapshot-6 | 2026-07-06 |
| [Higher Heights](https://modrinth.com/datapack/higher-heights-datapack) | 512 / 1024 / 2032 / 4064 variants | 1.17 → 26.2 | 2026-07-29 |

Higher Heights' own page states the 4064 variant gives "Overworld: 4064 blocks (from y=-2032 to y=2032); The Nether: 2032 blocks (from y=0 to y=2032); The End: 4064". It also warns: **"PLEASE DO NOT use the 4064 Height Limit version for Default/Amplified/Single Biome world presets (These worlds generate bedrock on y=-64, wasting height limit and thus performance, as well as causing bugs with nether travel). Superflat worlds work just fine with it."** For a fully-imported custom map that restriction is not binding, but it flags that vanilla worldgen does not adapt to the taller range — it still builds a 384-block world inside a 4064-block box.

The mod [Tectonic](https://modrinth.com/mod/tectonic) (current, 26.2, 2026-07-06) exposes the same range as config sliders — `min_y` −2032…−64 and `max_y` 256…2032, step 16 — which independently confirms the vanilla bounds.

### Where the ceiling comes from — the actual code

Because 26.1 is the first fully unobfuscated release, this can be read rather than inferred. `net.minecraft.world.level.dimension.DimensionType` (26.2):

```java
public static final int BITS_FOR_Y = BlockPos.PACKED_Y_LENGTH;   // 12
public static final int MIN_HEIGHT = 16;
public static final int Y_SIZE  = (1 << BITS_FOR_Y) - 32;        // 4064
public static final int MAX_Y   = (Y_SIZE >> 1) - 1;             // 2031
public static final int MIN_Y   = MAX_Y - Y_SIZE + 1;            // -2032
```

Two stacked constraints produce the number:

1. **12 bits of Y in packed block coordinates.** [Java Edition hard limits](https://minecraft.wiki/w/Java_Edition_hard_limits): "Certain systems in Java Edition use packed block coordinates, which compress a block coordinate into a single 64-bit value, allocating 26 bits for each horizontal direction and 12 bits vertically." That gives 4096 addressable Y values.
2. **The `− 32`, i.e. one section at each end.** Not lighting margin, as usually claimed. **Section Y is serialized as a signed NBT byte** — `SerializableChunkData` writes `putByte("Y", (byte) sectionY)`, range −128…127 — and the save loop iterates `lightEngine.getMinLightSection() … getMaxLightSection()`, which extends one section *beyond* the world at each end. So the world must stop one section short of the byte range: sections −127…126, i.e. Y −2032…2031. Exactly 4096 − 32 = 4064.

Two schema-vs-runtime nuances the wiki blurs:

- `logical_height`'s codec range is `0…4064`, not `0…height`. The `logical_height ≤ height` rule is a runtime `IllegalStateException`, not schema validation.
- The multiple-of-16 rules and the `min_y + height ≤ 2032` rule are likewise constructor assertions thrown *after* codec validation passes.

Do **not** cite `Level.MAX_LEVEL_SIZE` for the vertical cap — that is the horizontal 30,000,000-block limit and is unrelated.

`Y_SIZE` has been 4064 since these limits were introduced in 1.17 (20w49a added `min_y` and `height`), and the constants are unchanged in 1.20.1, 1.21.11 and 26.2.

*Source caveat: the code above is from community decompilation mirrors, not a Mojang-hosted jar. Since 26.1 ships unobfuscated with real identifier names the mirrors should be faithful, and three independent version mirrors agree with each other and with the wiki-documented bounds — but re-derive from an official jar if you need certainty.*

## 3. The crux: reversibility

**Confirmed. Shrinking a world's height range on 1.21.2+ destroys chunk data. It is not a rumor.**

### The primary attestations

The [2032 World Height](https://modrinth.com/mod/2032-world-height) project page (updated 2026-07-06, supports through 26.3 snapshots) says, verbatim:

> **WARNING**: Starting with Minecraft 1.21.2 removing the datapack/mod will corrupt your world!

> Removing the datapack/mod in 1.17-1.21.1 will make everything above normal build limit disappear, but since 1.21.2 it will corrupt the world, thus the warning at the top.

[Higher Heights](https://modrinth.com/datapack/higher-heights-datapack) says the same in weaker terms: "once you load into a world with this datapack, it will be very difficult to remove it from the save without causing corruption, due to how Minecraft handles chunk saving."

### Exactly what breaks — the mechanism

[PaperMC issue #13422](https://github.com/PaperMC/Paper/issues/13422) (open, filed 2025-12-22) is the smoking gun: a world moved to a smaller height range, on MC 1.21.10. The log shows both failure modes at once, per chunk:

```
WARN: Ignoring heightmap data for chunk [-5, 419], size does not match; expected: 37, got: 43
ERROR: Failed to parse chunk data ... chunk data will be lost
java.lang.ArrayIndexOutOfBoundsException: Index 24 out of bounds for length 24
    at net.minecraft.world.level.chunk.ChunkAccess.getOrCreateOffsetList(ChunkAccess.java:461)
    at net.minecraft.world.level.chunk.ChunkAccess.addPackedPostProcess(ChunkAccess.java:380)
    at net.minecraft.world.level.chunk.storage.SerializableChunkData.read(SerializableChunkData.java:419)
```

The reporter's description: *"The server was upgraded from version 1.20.4 to 1.21.10, and the map archive was damaged after entering the server. The specific manifestation was the lack of buildings, and the missing parts generated new terrain and blocks."*

Reading the two numbers:

- **`length 24`** is the section count of a vanilla 384-block world. **`Index 24`** is a stored section sitting above that range. The chunk's section index is derived from its stored section-Y relative to the *current* `min_y`; when the current range is smaller than the range the chunk was written under, the index runs off the end of the array. The exception propagates out of `SerializableChunkData.read`, the chunk fails to parse, and **"chunk data will be lost"** — the server then regenerates fresh terrain in its place. That is the corruption: not a scrambled file, but silent wholesale replacement of built chunks with new worldgen.
- **`expected: 37, got: 43`** is the heightmap. Heightmaps are 256 values packed into longs at `ceil(log2(height+1))` bits each, `floor(64/bits)` values per long. Vanilla 384 → 9 bits → 7 per long → **37 longs**, which is exactly the figure the [Chunk format](https://minecraft.wiki/w/Chunk_format) wiki page documents ("256 values compacted at 9 bits per value... stored in array of 37 Longs"). 43 longs → 6 values per long → 10 bits → the source world had `height` 512. So the height range is encoded into the *bit width* of every heightmap in every chunk, and changing height invalidates all of them.

### Reconciling the crash with the source

Reading `SerializableChunkData` (26.2) complicates the story in a way worth spelling out, because it changes how much of the "1.21.2" framing you should believe.

The **section-loading loop is bounds-checked, and always has been.** In `parse()`:

```java
int y = sectionTag.getByteOr("Y", (byte)0);
if (y >= levelHeight.getMinSectionY() && y <= levelHeight.getMaxSectionY()) {
   ... section = new LevelChunkSection(blocks, biomes);
} else {
   section = null;          // out-of-range section silently discarded
}
```

The equivalent guard exists in 1.20.1's `ChunkSerializer` (`if (l >= 0 && l < alevelchunksection.length)`) and in 1.21.11. **On this path, out-of-range sections are silently dropped both before and after 1.21.2 — the behavior is unchanged.** That is the "blocks above the limit disappear" outcome.

But the Paper stack trace does not fail on that path. It fails in `ChunkAccess.getOrCreateOffsetList` reached from `addPackedPostProcess` — the **post-processing list**, a different array indexed by section, which evidently does *not* bounds-check. That is what turns a lossy load into a thrown exception and a discarded chunk.

So the most defensible reading is: **shrinking has always deleted out-of-range blocks; what changed is that some adjacent per-section array stopped tolerating out-of-range indices, escalating "blocks vanish" into "whole chunk discarded and regenerated."** I could not pin that escalation to 1.21.2 specifically from source — see the honesty note below.

Also load-bearing: **`yPos` is written but never read back.** `SerializableChunkData` sets `minSectionY` at parse time from the *current* dimension (`levelHeight.getMinSectionY()`), then on save writes `putInt("yPos", this.minSectionY)`. There is no mismatch detection, no rescaling, no padding, no truncation warning, and no `DataVersion`-driven migration. The game simply re-stamps each chunk with whatever the dimension type currently says and drops what no longer fits. **This is why no world-upgrade path for height exists: the format has no concept of a height change.**

So the concrete breakage list is:

| Data | On height change |
|---|---|
| `sections` list | **Fatal if any section falls outside the new range** — AIOOBE, whole chunk discarded and regenerated |
| `Heightmaps` | Bit width changes → silently ignored, recalculated. Recoverable. |
| `yPos` | Written per chunk; becomes inconsistent with the new `min_y` |
| Light (`BlockLight`/`SkyLight`) | Per-section; follows the sections |
| `below_zero_retrogen`, `blending_data` | 1.18-era fields tied to the old range; not re-derivable |

### The asymmetry — this is the actual answer

The failure is **out-of-range section indices**, and that can only happen when the range *shrinks*. Growing the range makes the section array bigger, so every previously-stored section index remains in bounds, and blocks keep their absolute Y. What changes is heightmap bit width — which the loader already handles by ignoring and recalculating, as the Paper log shows it doing.

The author of the [CustomWorldHeight](https://github.com/Lumine1909/CustomWorldHeight) Paper plugin, working at exactly this layer, states the same asymmetry in the README:

> "Increasing the height will only cause the chunk's height map to be recalculated, and all the data will be properly preserved."

> "Once you set the height of a certain world, it will be VERY DANGEROUS to shrink the world height, all the data will lose."

**Therefore: world height is a ratchet.** You can enlarge the range on an already-generated world; you can never reduce it. "Removing the datapack" is the maximal shrink, which is why it is the case everyone hits.

Caveats — and one of them is a genuine trap in the "safe" direction:

1. **Stale heightmaps can be silently accepted when growing.** `Heightmap` sizes its packed array from `Mth.ceillog2(chunk.getHeight() + 1)`, and `setRawData()` only rejects a stored heightmap when the *array length* mismatches — in which case it logs `Ignoring heightmap data for chunk {}, size does not match` and recomputes, which is fine. But heightmap values are stored as **blocks above the bottom of the world**. If a height change does not cross a power-of-two boundary in bit width — e.g. `min_y` −64 → −128 while keeping `height` 384, still 9 bits — the stale array is **accepted** and every value is now off by the `min_y` delta. Result: silently wrong sky light, mob spawning, and precipitation, with no warning. **Avoid height changes that preserve the heightmap bit width**; a change that alters the bit width is paradoxically safer because it forces a recompute.
2. New sections created by a grow are filled from the default biome container — **plains**, not the surrounding biome.
3. Light data is still queued for sections whose `chunkSection` came back null, leaving orphaned light entries. Non-fatal, but untidy.
4. Growing `min_y` downward leaves a **generation seam**: old chunks still have bedrock at y=−64, new chunks at the new floor. Existing chunks are not retro-generated; `below_zero_retrogen` and `blending_data` exist in chunk NBT but are specific to the 1.17→1.18 Caves & Cliffs migration and have no equivalent for arbitrary datapack height changes.
5. No first-party Mojang source documents the grow direction as safe. The evidence is the plugin author's claim plus the section-loading code being structurally incapable of dropping data when the range grows. 2032 World Height still answers "Does this work with existing worlds?" with **"Officially no"**. Worth a prototype before relying on it.

### Honesty note on the "1.21.2" boundary

The *asymmetry* (grow-safe, shrink-destructive) is code-verified and solid. The specific claim that **1.21.2** upgraded shrinking from "blocks vanish" to "world corrupts" is **a community claim I could not corroborate against Mojang**:

- Its only real source is the datapack authors' project pages, quoted above. Higher Heights states the corruption risk with **no version qualifier** at all.
- The [1.21.2 changelog](https://minecraft.wiki/w/Java_Edition_1.21.2) says nothing about chunk height, world upgrading, or `DataVersion` handling. The 1.21.2 refactor (`ChunkSerializer` → the `SerializableChunkData` record, done for off-main-thread chunk save/load) did not change the section-range semantics.
- **Mojira is no longer readable anonymously.** `bugs.mojang.com` is now an SPA over `mojira.atlassian.net`; the REST API returns "Issue does not exist or you do not have permission to see it" for direct keys and empty result sets for any JQL query. No ticket body could be read. **Someone with browser access should read [MC-207366](https://bugs.mojang.com/browse/MC-207366) and [MC-199545](https://bugs.mojang.com/browse/MC-199545) directly** — search snippets suggest MC-207366 describes *adding* a height datapack causing a crash and *removing* it being fine, which points the opposite way from the code reading and cannot be reconciled without the text.

Treat the 1.21.2 boundary as unproven and plan as if shrinking is catastrophic on every version. The practical guidance does not change; only the confidence in "1.21.1 is a safe harbor" does.

### Migration path

There is one, and it is a rebuild, not an in-place fix. 2032 World Height's own page points at a [chunk-transfer procedure](https://www.reddit.com/r/feedthebeast/s/2uv5jOTJTW) for moving existing chunks into a world created with the pack, and a [recovery procedure](https://www.reddit.com/r/feedthebeast/comments/1m7qcy6/how_to_recover_world_from_chunk_height_corruption/) for worlds already damaged. Both amount to: make a new world at the target height, then copy chunk NBT across with external tooling.

**No tool advertises height conversion as a capability.** Checked directly:

- **[MCA Selector](https://github.com/Querz/mcaselector)** — actively maintained (v2.8, 2026-06-15). Its [NBT Changer](https://github.com/Querz/mcaselector/wiki/NBT-Changer) offers a `DeleteSections` field taking a section index or inclusive range, and 1.11 added per-section import/merge. But there is **no field for changing `yPos` or re-basing a world's height range**, and [issue #497 — "does not support viewing worlds with modified world height" — has been open since 2024-08-23](https://github.com/Querz/mcaselector/issues/497), with users still reporting in 2025 that the render limit cannot be moved below −64. It can delete sections; it cannot rebase them.
- **[Chunker](https://learn.microsoft.com/en-us/minecraft/creator/documents/chunkerworldsettings)** — Microsoft's official world-settings reference contains **no height / `min_y` / dimension-bounds field at all** for Java. The height helpers that do exist ("Allow Older Chunk Versions", "Depth Fixer") are for cross-edition conversion into *fixed vanilla* bounds. Microsoft's own warning: "Editing these values can cause unintended behavior, world corruption, or unstable gameplay if set incorrectly."
- **Amulet** — not verified; the most plausible remaining candidate for a scripted section rebase, and worth a look if this becomes load-bearing.
- **Cubiomes** — irrelevant. It is a seed/biome-generation library, not a chunk rewriter.

**For this project specifically, the migration path is unusually cheap and that changes the risk calculus.** The world is derived from an import pipeline over Zelda geometry, and the whole world lives in Git. Regenerating at a different height is re-running the importer, not hand-recovering a save. Height is therefore *less* of a one-way door here than for an ordinary survival world — provided the decision is made before the import pipeline's output is treated as the source of truth.

## 4. Cubic-Chunks-class mods

**Nothing usable has shipped on a modern version.**

| Project | Status |
|---|---|
| [CubicChunks](https://github.com/OpenCubicChunks/CubicChunks) (1.12 line) | Only ever-playable release. Forge **1.12.2**. Modrinth lists 1.10.2/1.11.2/1.12.2 only, last updated 2021-12-14. Repo commits continue (last 2025-11-11) but are build/publishing fixes. |
| [CubicChunks2](https://github.com/OpenCubicChunks/CubicChunks2) | **ARCHIVED** 2024-10-04. Was the 1.16–1.18 Fabric rewrite. Dead. |
| [CubicChunks3](https://github.com/OpenCubicChunks/CubicChunks3) | The live effort. `gradle.properties` pins `minecraft_version=1.21.6`, `neo_version=21.6.4-beta` — **NeoForge, not Fabric**. **Zero releases, zero tags.** Last commit 2025-12-14. README opens: "Not yet usable or functional, don't try." |
| [CubicChunksConverter](https://github.com/OpenCubicChunks/CubicChunksConverter) | Last commit 2024-12-27. |

Cubic Chunks has always used its own region format (hence `RegionLib` and the converter) — it **breaks Anvil in every generation**, which would invalidate the entire per-chunk-file Git representation issue #1 is built around.

Mods claiming beyond 4064 today, all doing violence to the chunk format, all warning about it themselves:

- **[Dynamic Height](https://modrinth.com/mod/dynamic-height)** — claims 32,000 blocks. Fabric + NeoForge, builds for 1.21.1 / 1.21.11 / 26.1.1. Its own page: removing the mod or mis-setting heights makes the world unloadable until reset; you cannot change height on a server directly ("may result in errors or world corruption"), you must pre-generate in singleplayer and upload.
- **[Towering Heights](https://modrinth.com/mod/towering-heights)** — ±16,384 Y, bought by **shrinking horizontal range** (re-packing the coordinate bits — the same 64-bit budget described in §2). 1.21.11 Fabric only. Author: "Distant Horizons breaks above ~6000 blocks and Voxy doesn't work very high up either, and this is an issue I can't fix with just my mod."
- **[C2Chunk](https://modrinth.com/mod/c2chunk)** — the only current claimant to true 16³ cubic chunking on 1.21.x. Alpha, published 2026-06-28, ~350 downloads, **no source, no issue tracker, anonymous author**. Treat as unproven.
- **[Increased World Height](https://modrinth.com/mod/increased-world-height)** — claims 4000+, but its [linked repo](https://github.com/OutbreakMalwareThreat/IWH-Continued) README reads, in full, "Permanently Discontinued". Contradictory; not trustworthy.

**[Distant Horizons](https://modrinth.com/mod/distanthorizons) is LOD rendering only and does not extend height** — confirmed against its own project page. It is very much alive (3.2.0-b-26.2, 2026-07-07, 30.7M downloads) and is relevant only as a viewing aid, with the caveat above that it misbehaves at extreme altitude.

## 5. Immersive Portals — the binding constraint

**[iPortalTeam/ImmersivePortalsMod](https://github.com/iPortalTeam/ImmersivePortalsMod) was archived (read-only) on 2026-04-21.** Its README now opens: *"Update: this repo is not being maintained now. Forks are welcomed."* 398 open issues, frozen.

- Last release **v6.0.6-mc1.21.1**, 2024-11-29, Fabric. [Modrinth](https://modrinth.com/mod/immersiveportals) lists max 1.21.1.
- NeoForge line, [ImmersivePortalsModForNeo](https://github.com/iPortalTeam/ImmersivePortalsModForNeo): not archived but idle — last commit and release v6.0.7 both 2025-06-18, also MC 1.21.1.
- The only genuinely live fork is [DigitalWolf1313/ImmersivePortalsMod-Updated](https://github.com/DigitalWolf1313/ImmersivePortalsMod-Updated) (v6.0.9, MC 1.21.1 Fabric, last commit 2026-07-29), GitHub-source only, whose README says it contains "some AI Generated code" and *"I am also **Not** porting this mod to later version."*

**Ceiling: MC 1.21.1 on both loaders.** Nothing for 1.21.2+, nothing on 26.x.

Interactions:

- **Custom dimensions: supported.** IP's Dimension API (moved into DimLib as of v5.0.0) adds dimensions at `SERVER_DIMENSIONS_LOAD_EVENT`, persisted into `level.dat`, requiring a working chunk-generator codec ([API docs](https://qouteall.fun/immptl/wiki/API-for-Other-Mods.html)).
- **Non-vanilla height: undocumented.** The API docs say nothing about `min_y`/`height`, and there is no issue, wiki page, or commit addressing it. One open, now-unfixable issue is relevant: [#1560 "Dimension stacking stops rendering at 11666 blocks out"](https://github.com/iPortalTeam/ImmersivePortalsMod/issues/1560).
- **Cubic Chunks compat: never existed.** One speculative 2021 issue ([#578](https://github.com/iPortalTeam/ImmersivePortalsMod/issues/578)), long closed. No compatibility work in either direction.
- **Loader conflict.** CubicChunks3 is NeoForge; the live IP fork is Fabric. Even if CubicChunks3 shipped, you could not run both on the maintained IP.

**Consequence for this ticket:** if IP stays a hard requirement, the target is **1.21.1**. That is *before* the alleged 1.21.2 corruption change, which would be a useful coincidence — but §3 could not verify that boundary, and the section-dropping code is identical either side of it. Do not treat 1.21.1 as a safe harbour for shrinking. What it *does* mean is that the project is pinned to a version line Mojang no longer supports, which is its own problem for issue #1's "surviving Minecraft version upgrades is a first-class requirement" constraint.

One further flag, **unverified**: 26.1 reportedly stopped allowing dimension types to be inlined in the dimension definition (requiring a separate `dimension_type` file) and moved the on-disk dimension folder layout (`DIM-1` → `dimensions/minecraft/the_nether`, etc.) behind an "Upgrade and Play" world-upgrade gate. If true, this changes *where files live*, not the height bounds — but a dimension-folder relocation matters directly to issue #1's per-chunk Git topology and should be confirmed before any 26.x migration is planned.

## 6. What a taller world costs

### Per-chunk bytes

From the [Chunk format](https://minecraft.wiki/w/Chunk_format) page, per 16³ section:

| Component | Size |
|---|---|
| `block_states.data` | 4096 indices at ≥4 bits → **2048 B minimum**, ~4096 B at 8 bits |
| `block_states.palette` | ≤4096 entries; tens–hundreds of bytes typical |
| `biomes` | 64 indices at ≤6 bits → ≤48 B; 0 B for a single-biome palette |
| `BlockLight` | **2048 B** ("omitted if no light reaches this section") |
| `SkyLight` | **2048 B** |

So a terrain-bearing section is roughly **6–8 KiB uncompressed**; a lit-but-empty air section costs ~2 KiB if its `SkyLight` array is written.

Section counts: vanilla 384 = **24**; 1024 = 64; 2032 = 127; 4064 = **254**.

**The cost question turns entirely on whether empty air sections above terrain get serialized.** If they do, a 4064-height world pays ~230 extra sections × ~2 KiB ≈ **+470 KiB uncompressed per chunk** for sky light alone. If the light engine elides fully-lit columns above the highest block, the marginal cost of a tall declared range is near zero until you build into it. *I could not resolve this from primary sources — the [Light](https://minecraft.wiki/w/Light) wiki page does not cover storage of air sections.* **This is the single highest-value thing to prototype** (see §8), because it decides whether "declare 4064 now, build later" is free or ruinous.

Note that uniform sky-light arrays (all `0xFF`) compress to almost nothing under DEFLATE, so the disk cost and the *Git* cost diverge sharply — see below.

### Heightmaps

256 values at `ceil(log2(height+1))` bits, `floor(64/bits)` per long:

| Height | Bits | Longs per map | × 6 maps |
|---|---|---|---|
| 384 (vanilla) | 9 | 37 | 222 longs = 1776 B |
| 512 | 10 | 43 | 258 longs |
| 1024 / 2032 | 11 | 52 | 312 longs |
| 4064 | 12 | 52 | 312 longs |

Negligible in absolute terms, but — as §3 shows — it is the field whose bit width silently encodes the world height into every chunk.

### Git

The Anvil format stores chunks 32×32 to a region file ([Region file format](https://minecraft.wiki/w/Region_file_format)), so per-chunk Git granularity requires exploding regions into per-chunk files regardless of height. Given that, **repo size scales with the serialized section count per chunk** — the same question flagged above.

The decisive lever is compression. Since **1.20.5 (snapshot 24w04a/24w05a), `region-file-compression` in `server.properties` accepts `deflate`, `lz4`, or `none`**, default `deflate` ([Server.properties](https://minecraft.wiki/w/Server.properties)). `none` is a first-party, server-readable option.

This matters more than it looks:

- DEFLATE-compressed NBT is high-entropy binary. Git's own zlib pass and delta compression get almost nothing from it, and a one-block edit rewrites the whole compressed blob, so every commit stores a full new object. (`core.bigFileThreshold`, default 512 MiB, is not the issue here — chunk files are far below it, so Git *attempts* delta and simply fails to find any.)
- Uncompressed chunk NBT, by contrast, is highly redundant and locally similar between revisions — exactly what Git delta compression and packfile zlib are built for. *Storing chunks uncompressed will very likely produce a dramatically smaller repo than storing them pre-compressed, despite larger working-tree files.* **This is reasoned inference from how Git packing works, not a measured result — it needs a prototype, and it is arguably the most consequential unmeasured claim in issue #1's whole architecture.**

GitHub's limits ([about large files](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)): warning at **50 MiB**, hard block at **100 MiB** per file, repository "less than 5 GB is strongly recommended", ideal under 1 GB. Per-chunk files are nowhere near the file limit at any height; the binding constraint is total repo size across millions of chunks. Also relevant: Anvil caps a single chunk at 256 sectors = **1 MiB** before it spills to an external `.mcc` file — a tall, densely-built chunk is a plausible candidate for that spill.

## 7. The alternatives issue #7 asked to surface

### (a) Vertical scaling below 1:1

Community datamining puts Tears of the Kingdom's range at roughly **−1166 m to +3300 m** — about 4466 m, which *exceeds even the 4064 datapack ceiling* ([iGV](https://blog.igv.com/tears-of-the-kingdom-map-height-revealed/), [Hyrule Archive](https://hyrulearchive.com/tears-of-the-kingdom/map); community sources, not primary, and I found no first-party Nintendo figure). Surface-only Breath of the Wild is far smaller — roughly sea level to ~2600 m.

The consequences:

- **Surface-only Hyrule at 1:1 vertical fits inside 4064 comfortably**, and needs roughly 2600–3000 usable blocks — so somewhere in the 2032–4064 band, well beyond vanilla.
- **Full TotK including Sky and Depths does not fit at 1:1 in any datapack configuration.** Something must give: compression, or splitting.
- A modest vertical scale — say 0.5:1 — puts surface Hyrule inside ~1300 blocks and full TotK inside ~2200, both reachable. The cost is that vertical proportion no longer matches horizontal, which is visually noticeable on cliffs and towers.

Worth naming plainly: **vertical compression is the only option here that requires no mod, no format risk, and no reversibility gamble.** It is the conservative baseline against which the others should be judged.

### (b) Stacked dimensions

Immersive Portals ships this as a first-class feature — **[Dimension Stack](https://qouteall.fun/immptl/wiki/Dimension-Stack.html)** — and it is a much better fit for Zelda's actual geography than the ticket implies. From its own wiki:

- Dimensions are joined by vertical connecting portals; configured in a GUI at world creation, or afterwards via `/portal dimension_stack` (available since MC 1.18).
- **Per-dimension `TopY`/`BottomY`** define the portal boundaries, defaulting to the dimension type's own properties.
- **Per-dimension `Scale`** — so a stacked layer can run at a different spatial ratio (the docs give 1:8 as an example).
- Bedrock at the seam is replaced with a configurable block.
- `Loop` wraps the bottom of the stack to the top.
- A dimension may appear more than once in the stack.
- Stated limitation: a dimension cannot hold two connections on the same floor or ceiling.

This maps almost suspiciously well onto TotK's three-tier world: Depths / Surface / Sky are *already* three vertically separated layers with dead space between them. Stacking them as three dimensions of ordinary height, rather than one 4064-block dimension mostly full of air, would:

- keep every dimension at or near vanilla height, which sidesteps the entire reversibility problem;
- avoid paying storage for the vast empty gaps between layers;
- keep each dimension's chunk files small and Git-friendly;
- and, per §6, dodge the unresolved sky-light-in-empty-sections question altogether.

Against it: it depends on a **dead mod** (§5), the known open bug [#1560](https://github.com/iPortalTeam/ImmersivePortalsMod/issues/1560) about dimension stacking failing to render past ~11,666 blocks, and it makes each layer a separate dimension folder — which interacts with the per-chunk Git topology in ways issue #1 has not yet settled.

## 8. Recommended prototypes

Issue #1 calls for throwaway prototypes where a claim needs falsifying. Three claims in this document need it:

1. **Does an empty, fully-lit air section get serialized?** Generate one chunk in a 384 world and one in a 4064 world, both with identical terrain, and diff the on-disk bytes. This decides whether declared height is nearly free or costs ~470 KiB/chunk. Highest value of the three.
2. **Does growing the range really preserve data?** Build in a 384 world, apply a 1024 datapack, reload, verify blocks and check the log for the `Ignoring heightmap data` warning without an accompanying AIOOBE. Cheap; directly validates the ratchet claim. **Run a second variant that keeps the heightmap bit width constant** (e.g. `min_y` −64 → −128 at `height` 384) to confirm the silent stale-heightmap trap in §3 is real.
3. **Does `region-file-compression=none` shrink the Git repo?** Commit the same world twice under `deflate` and under `none`, with per-chunk file explosion, and compare packed repo size after a few edit generations.

## 9. Open questions I could not close

- **The 1.21.2 boundary is unproven.** Mojira is unreadable anonymously; [MC-207366](https://bugs.mojang.com/browse/MC-207366) and [MC-199545](https://bugs.mojang.com/browse/MC-199545) need a human with browser access. MC-207366's search snippet appears to contradict the code reading and must be read in full.
- Whether *growing* is safe is inferred from source, not attested by Mojang (see prototype 2).
- Whether sky light for empty sections is written (see prototype 1).
- Whether 26.1 really relocated dimension folders and banned inline dimension types (§5). Matters to issue #1's Git topology.
- Whether Amulet can script a section rebase — the last untried migration avenue.
- Whether the archived Immersive Portals, or its one live fork, tolerates a non-vanilla-height dimension at all. Nobody appears to have tried.

---

## Sources

**Minecraft first-party / wiki**
- [Dimension type](https://minecraft.wiki/w/Dimension_type) — min_y/height/logical_height constraints
- [Chunk format](https://minecraft.wiki/w/Chunk_format) — section NBT, heightmap packing, light arrays
- [Region file format](https://minecraft.wiki/w/Region_file_format) — compression schemes, 1 MiB chunk cap, `.mcc` spill
- [Server.properties](https://minecraft.wiki/w/Server.properties) — `region-file-compression`
- [Java Edition 1.21.2](https://minecraft.wiki/w/Java_Edition_1.21.2), [26.1](https://minecraft.wiki/w/Java_Edition_26.1), [26.2](https://minecraft.wiki/w/Java_Edition_26.2), [version history](https://minecraft.wiki/w/Java_Edition_version_history)
- [New version numbering system](https://www.minecraft.net/en-us/article/minecraft-new-version-numbering-system)

**Reversibility**
- [PaperMC issue #13422](https://github.com/PaperMC/Paper/issues/13422) — the stack trace
- [2032 World Height](https://modrinth.com/mod/2032-world-height) — the 1.21.2 warning
- [Higher Heights](https://modrinth.com/datapack/higher-heights-datapack)
- [CustomWorldHeight](https://github.com/Lumine1909/CustomWorldHeight) — grow-vs-shrink asymmetry
- [MCA Selector issue #497](https://github.com/Querz/mcaselector/issues/497), [NBT Changer docs](https://github.com/Querz/mcaselector/wiki/NBT-Changer)
- [Chunker world settings](https://learn.microsoft.com/en-us/minecraft/creator/documents/chunkerworldsettings) — no height field
- [C2ME issue #353](https://github.com/RelativityMC/C2ME-fabric/issues/353) — the `Ignoring heightmap data` warning in the wild

**Source code (26.2, unobfuscated; community mirrors)**
- [`DimensionType.java`](https://raw.githubusercontent.com/Renekovski/26.2-mcp/main/src/net/minecraft/world/level/dimension/DimensionType.java) — `Y_SIZE`, `MIN_Y`, `MAX_Y`, codecs
- [`SerializableChunkData.java`](https://raw.githubusercontent.com/Renekovski/26.2-mcp/main/src/net/minecraft/world/level/chunk/storage/SerializableChunkData.java) — section range guard, `yPos` write-only
- [`Heightmap.java`](https://raw.githubusercontent.com/Renekovski/26.2-mcp/main/src/net/minecraft/world/level/levelgen/Heightmap.java) — bit width, `setRawData` length check
- [1.20.1 `ChunkSerializer.java`](https://raw.githubusercontent.com/Blackjack200/minecraft_client_1_20_1/master/net/minecraft/world/level/chunk/storage/ChunkSerializer.java) — pre-1.21.2 comparison
- [Java Edition hard limits](https://minecraft.wiki/w/Java_Edition_hard_limits) — packed coordinate bit budget

**Mods**
- [CubicChunks](https://github.com/OpenCubicChunks/CubicChunks), [CubicChunks2](https://github.com/OpenCubicChunks/CubicChunks2), [CubicChunks3](https://github.com/OpenCubicChunks/CubicChunks3)
- [Dynamic Height](https://modrinth.com/mod/dynamic-height), [Towering Heights](https://modrinth.com/mod/towering-heights), [C2Chunk](https://modrinth.com/mod/c2chunk), [Increased World Height](https://modrinth.com/mod/increased-world-height)
- [Distant Horizons](https://modrinth.com/mod/distanthorizons), [Tectonic](https://modrinth.com/mod/tectonic)
- [ImmersivePortalsMod](https://github.com/iPortalTeam/ImmersivePortalsMod) (archived), [ForNeo](https://github.com/iPortalTeam/ImmersivePortalsModForNeo), [live fork](https://github.com/DigitalWolf1313/ImmersivePortalsMod-Updated), [Dimension Stack docs](https://qouteall.fun/immptl/wiki/Dimension-Stack.html), [Dimension API docs](https://qouteall.fun/immptl/wiki/API-for-Other-Mods.html)

**Git / GitHub**
- [About large files on GitHub](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)
- [git-config](https://git-scm.com/docs/git-config) — `core.bigFileThreshold`, delta compression
