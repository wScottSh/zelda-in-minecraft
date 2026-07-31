# Vertical range: datapack ceilings vs Cubic-Chunks-class mods

Research for [issue #7](https://github.com/wScottSh/zelda-in-minecraft/issues/7). Investigated 2026-07-31.

## Bottom line

- **Max achievable height without touching chunk storage: 4064 blocks, Y = −2032 to 2031.** Pure vanilla `dimension_type` datapack, no mod. This is 10.6× the vanilla 384.
- **Height is a ratchet, not a day-zero irreversible choice — but the ratchet only turns one way.** *Growing* the range on an already-generated world preserves block data. *Shrinking* it — including removing the datapack — destroys chunks on 1.21.2 and later. So the regret case is picking too big and wanting to come back down, not picking too small.
- **Caveat that outranks all of the above: Immersive Portals is dead.** Its repo was archived 2026-04-21, stranded on MC 1.21.1. Issue #1 makes IP a standing requirement, so the project's realistic target version is 1.21.1 — and 1.21.1 happens to be the last version where shrinking the height range is merely lossy rather than corrupting.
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

### Where the ceiling comes from

`BlockPos` packs a world position into a single `long` as 26 bits X + **12 bits Y** + 26 bits Z. Twelve signed bits gives Y ∈ [−2048, 2047]; the ±2032 datapack limit is that range less one 16-block section of margin at each end, which keeps arithmetic like `y ± 15` inside the packable range. *This is inference from the bit budget and the exact numeric coincidence (2048 − 16 = 2032), not a quoted Mojang source — I could not find first-party documentation stating the rationale.* The observable fact from the wiki is the limit itself.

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

Two honest caveats:

1. No first-party Mojang source documents the grow direction as safe. The evidence is (a) the plugin author's explicit claim, (b) the crash mechanism being structurally impossible when growing. 2032 World Height still answers "Does this work with existing worlds?" with **"Officially no"**. Treat growing as *very likely safe but unvalidated* — worth a throwaway prototype before relying on it.
2. Growing `min_y` downward leaves a **generation seam**: old chunks still have bedrock at y=−64, new chunks at the new floor. Cosmetic for an imported map, but real.

### Migration path

There is one, and it is a rebuild, not an in-place fix. 2032 World Height's own page points at a [chunk-transfer procedure](https://www.reddit.com/r/feedthebeast/s/2uv5jOTJTW) for moving existing chunks into a world created with the pack, and a [recovery procedure](https://www.reddit.com/r/feedthebeast/comments/1m7qcy6/how_to_recover_world_from_chunk_height_corruption/) for worlds already damaged. Both amount to: make a new world at the target height, then copy chunk NBT across with external tooling.

Tooling support is poor. [MCA Selector](https://github.com/Querz/mcaselector) is the standard tool and is actively maintained (v2.8, 2026-06-15), but [issue #497 — "MCA Selector does not support viewing worlds with modified world height" — has been open since 2024-08-23](https://github.com/Querz/mcaselector/issues/497), with users still reporting in 2025 that the render limit cannot be moved below −64.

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

**Consequence for this ticket:** if IP stays a hard requirement, the target is **1.21.1** — which is *before* the 1.21.2 corruption change. On 1.21.1, removing a height datapack merely deletes blocks above the vanilla limit rather than discarding chunks. That materially de-risks the height decision, and it is the single most useful coincidence in this report.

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
2. **Does growing the range really preserve data?** Build in a 384 world, apply a 1024 datapack, reload, verify blocks and check the log for the `Ignoring heightmap data` warning without an accompanying AIOOBE. Cheap; directly validates the ratchet claim.
3. **Does `region-file-compression=none` shrink the Git repo?** Commit the same world twice under `deflate` and under `none`, with per-chunk file explosion, and compare packed repo size after a few edit generations.

## 9. Open questions I could not close

- No first-party Mojang source documents the 1.21.2 behavior change; the strongest evidence is the Paper stack trace plus datapack authors' warnings. The 1.21.2 changelog says nothing about chunk height or world upgrading.
- Whether *growing* is safe is inferred, not attested by Mojang (see prototype 2).
- Whether sky light for empty sections is written (see prototype 1).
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
- [MCA Selector issue #497](https://github.com/Querz/mcaselector/issues/497)

**Mods**
- [CubicChunks](https://github.com/OpenCubicChunks/CubicChunks), [CubicChunks2](https://github.com/OpenCubicChunks/CubicChunks2), [CubicChunks3](https://github.com/OpenCubicChunks/CubicChunks3)
- [Dynamic Height](https://modrinth.com/mod/dynamic-height), [Towering Heights](https://modrinth.com/mod/towering-heights), [C2Chunk](https://modrinth.com/mod/c2chunk), [Increased World Height](https://modrinth.com/mod/increased-world-height)
- [Distant Horizons](https://modrinth.com/mod/distanthorizons), [Tectonic](https://modrinth.com/mod/tectonic)
- [ImmersivePortalsMod](https://github.com/iPortalTeam/ImmersivePortalsMod) (archived), [ForNeo](https://github.com/iPortalTeam/ImmersivePortalsModForNeo), [live fork](https://github.com/DigitalWolf1313/ImmersivePortalsMod-Updated), [Dimension Stack docs](https://qouteall.fun/immptl/wiki/Dimension-Stack.html), [Dimension API docs](https://qouteall.fun/immptl/wiki/API-for-Other-Mods.html)

**Git / GitHub**
- [About large files on GitHub](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)
- [git-config](https://git-scm.com/docs/git-config) — `core.bigFileThreshold`, delta compression
