# Chunk-external state and per-chunk rollback integrity

Research for [issue #3](https://github.com/wScottSh/zelda-in-minecraft/issues/3), under the map in
[issue #1](https://github.com/wScottSh/zelda-in-minecraft/issues/1).

**Question.** What state does a Minecraft chunk depend on that is stored *outside* that chunk, and what
would have to be repaired for an arbitrary individual chunk to be reverted to an earlier version without
corrupting the world?

**Scope of "revert".** Overwrite one chunk's serialized NBT inside `region/r.X.Z.mca` with an older
version of that same chunk, while neighbouring chunks and every other file in the save stay at HEAD.
Java Edition, current modded versions (~1.21.x), server stopped.

---

## Verdict

**Per-chunk rollback is cheap for a purpose-built build canvas and expensive for a vanilla-worldgen world.**
The difference is one world-creation decision, and it cannot be made later.

- **Cheap tier (solved by a small tool):** light and POI are the only chunk-external state that is fully
  derivable from blocks, and the engine rebuilds both from a single flag — `isLightOn = 0` and POI
  `Valid = 0`. Entities are not derivable but are cleanly separable: revert `region/` + `entities/` + `poi/`
  for a chunk coordinate as one atomic unit.
- **Expensive tier (no repair exists):** structure references and worldgen `features` spill. Features write
  into a 3×3 chunk neighbourhood; structure membership is a graph spanning up to 8 chunks; a `full` chunk
  never re-runs either stage; and nothing in vanilla or the tooling ecosystem rebuilds structure references.
  The resulting corruption is **silent** — structure-gated mob spawning goes wrong with no visual signal.
  **Generate the build dimensions with structures disabled and undecorated terrain and this entire tier
  disappears.**
- **Irreducible tier (accept and document):** multi-block spans cut by a chunk border (doors, double chests,
  beacon pyramids, portal frames) will be half-reverted, and container contents can be duplicated. Fine in
  creative; disqualifying for survival.
- **Mods:** they do not break the format, they break the guarantee. Safe iff all authoritative chunk state
  lives in the chunk's own NBT — which is exactly what NeoForge and Fabric attachments do. Unsafe iff the
  mod keeps an out-of-chunk index into in-chunk positions. Re-audit per mod addition.
- **Git:** `.mca` cannot be the stored form. See §0.3 and the closing recommendations.

---

## 0. Preconditions that apply to every case

### 0.1 The server must be stopped

Minecraft holds loaded chunks in memory and writes them back on unload/autosave. An in-place edit of a
`.mca` file on a running server is silently overwritten by the in-memory copy. The save directory carries
`session.lock` precisely to prevent two processes from touching it at once — the wiki describes it as a file
that "prevents simultaneous access"
([Java Edition level format](https://minecraft.wiki/w/Java_Edition_level_format)).

- **Failure mode if ignored:** silent loss of the revert, or genuine file corruption if two writers
  interleave sector allocation.
- **Repair:** stop the server; never edit a live world.

### 0.2 A chunk's identity is encoded twice, and both copies must agree

The chunk's own NBT carries `xPos`/`zPos` — "X position of the chunk (in absolute chunks from world `x`,
`z` origin, **not** relative to the region)"
([Chunk format](https://minecraft.wiki/w/Chunk_format)) — while the region file's location table places it
at slot `x + 32z` within `r.X.Z.mca`
([Region file format](https://minecraft.wiki/w/Region_file_format)).

If those disagree the server logs `Chunk file at <x>,<z> is in the wrong location; relocating` and, on
modern versions, may simply delete and regenerate the chunk
([Minecraft-Region-Fixer #40](https://github.com/Fenixin/Minecraft-Region-Fixer/issues/40)).

- **Failure mode:** total loss of the reverted chunk (regenerated from seed) — **visible corruption**.
- **Repair:** the revert tool must write the old chunk NBT back into the *same* region slot. This is
  automatic if the Git representation is keyed by chunk coordinate, and a real hazard if it is keyed by
  region-file byte range.

### 0.3 Region files are not a stable byte container

Region files are built from 4 KiB sectors with a 1024-entry location table and a 1024-entry timestamp
table in the first two sectors. When a chunk grows, "the system searches for sequential free sectors. If
insufficient contiguous space exists, the chunk appends to file end"
([Region file format](https://minecraft.wiki/w/Region_file_format)).

Consequences for the Git representation:

- Rewriting *one* chunk can relocate sectors and rewrite the location table, so the `.mca` file's bytes
  change far beyond the edited chunk. A `.mca` file committed as a binary blob will therefore produce a
  whole-file diff for a one-chunk change, and cherry-picking one chunk out of it is not a Git operation at
  all — it is a custom merge driver.
- Chunk payloads are zlib-compressed by default, so even a byte-identical chunk can serialize differently.
- The timestamp table changes on every write regardless of content.

**This is the single strongest argument for exploding chunks into per-chunk files in the repo and treating
`.mca` as a build artifact, not the stored form.** Per-chunk rollback is only "a cherry-pick" if the unit
of storage is the chunk.

---

## 1. Lighting

### What it is and where it lives

Light is stored per 16×16×16 section, inside the terrain chunk, as two nibble-packed byte arrays:
`BlockLight` — "2048 Bytes stores the amount of block-emitted light in each block ... 4 bits per block, 2
blocks sharing a byte" — and `SkyLight`, same packing
([Chunk format](https://minecraft.wiki/w/Chunk_format)). A root-level `isLightOn` byte "indicates whether
lighting data has been computed" (ibid.). Proto-chunks additionally carry `Lights`, "a List of 16 lists that
store positions of light sources per chunk section" (ibid.).

Both light types are flood fills: block light "spreads using a flood fill algorithm", decrementing by 1 per
taxicab metre; sky light is 15 at sky exposure, "when it spreads down through a transparent block, the level
remains unchanged. When it spreads horizontally or upwards, it reduces its level by 1"
([Light](https://minecraft.wiki/w/Light)).

**The flood fill does not stop at chunk borders.** That is precisely the coupling: a torch one block inside
chunk A writes light values into chunk B, and both chunks store their own half of the result.

### What breaks

A reverted chunk's stored `BlockLight`/`SkyLight` describes a world that no longer exists at its borders.
The engine **trusts stored light when `isLightOn` is set** — it does not verify it against neighbours, which
is why the game gates lighting on neighbour availability in the first place: chunk lighting is performed only
once all adjacent chunks are loaded, so that propagation spreads into neighbours correctly and avoids visual
errors ([Starlight](https://github.com/PaperMC/Starlight)).

| Case | Effect | Class |
| --- | --- | --- |
| Reverted chunk had a light source that HEAD-neighbours no longer illuminate (or vice versa) | Hard-edged light/dark seam exactly on the chunk boundary; phantom lit or unlit columns | **visible corruption** |
| Sky light differs because the neighbour's terrain height changed | Dark patches under open sky, lit patches under a roof | **visible corruption** |
| Either of the above, unrepaired | Hostile mobs spawn (or fail to spawn) according to the *stored* light values, not the light the player sees | **silent corruption** — the gameplay consequence of the visible bug |

No crash. Light desync is the most benign failure in this document.

### Repair — and this one is genuinely cheap

Light is **100% derivable from blocks**. Clearing `isLightOn` (its pre-1.14 name `LightPopulated` is
"whether the light levels for the chunk have been calculated", settable to `0` in tooling —
[MCASelector NBT Changer](https://github.com/Querz/mcaselector/wiki/NBT-Changer)) makes the engine treat the
chunk as unlit and recompute it on next load. Vanilla has done a wholesale version of this before: "all
light is now re-calculated the first time a world saved in a previous version is opened" (1.14.2-pre4,
[Light](https://minecraft.wiki/w/Light)).

Starlight — the light engine used by Paper and, via Moonrise, widely on Fabric — makes the mechanism
explicit and documents the interop contract. It "modifies how light data is stored on disk", distinguishing
uninitialized from absent skylight sections (which vanilla conflates), and it "avoids propagating light into
chunks not marked as lit". On save it "marks them as 'unlit' and adds its own special tag to track whether a
chunk is actually lit", so that "lighting will not break going from Starlight to Vanilla or from Vanilla to
Starlight"
([Starlight TECHNICAL_DETAILS.md](https://github.com/PaperMC/Starlight/blob/fabric/TECHNICAL_DETAILS.md)).

Two consequences for this project:

1. **The repair is a one-byte edit per reverted chunk**, requiring no neighbour analysis. Set `isLightOn = 0`
   (and, if a Starlight-family engine is in use, strip its light tag) on the reverted chunk *and* on its
   eight neighbours — the neighbours' stored light is equally wrong, and they will not relight themselves.
2. **Relighting requires the neighbours to be loaded**, which is exactly the guarantee the engine already
   enforces. So the repair costs a chunk-load cycle, not a world regeneration.

**Not confirmed from a primary source:** the exact tag name Starlight writes (community references call it
something like `starlight.light_version`); I could not read the constant out of the source. The contract
above is quoted from the mod's own technical document, which is the part that matters.

---

## 2. Heightmaps

`Heightmaps` is a root compound of "several different heightmaps corresponding to 256 values compacted at 9
bits per value ... stored in an array of 37 Longs", containing `MOTION_BLOCKING`,
`MOTION_BLOCKING_NO_LEAVES`, `OCEAN_FLOOR`, `OCEAN_FLOOR_WG`, `WORLD_SURFACE`, `WORLD_SURFACE_WG`
([Chunk format](https://minecraft.wiki/w/Chunk_format)).

**Heightmaps are a pure function of the chunk's own 16×16 columns.** They are stored inside the chunk and
revert atomically with it. There is no cross-chunk coupling here at all.

- **Class:** **nothing**. A reverted chunk's heightmaps match its reverted blocks, which is correct.
- **Only failure mode:** if a *neighbour's* `features` pass wrote blocks into this chunk after the old commit
  (see §3), the restored heightmap is consistent with the restored blocks but the blocks themselves are
  wrong — the heightmap is a symptom, not the disease.
- **Repair if ever needed:** derivable from blocks; regenerated whenever the chunk is re-serialized after a
  block change.

The `_WG` variants are worldgen-only and irrelevant to `full` chunks.

---

## 3. Chunk status and the worldgen state machine

### What it is

`Status` "defines the world generation status of this chunk", one of `minecraft:empty`,
`minecraft:structure_starts`, `minecraft:structure_references`, `minecraft:biomes`, `minecraft:noise`,
`minecraft:surface`, `minecraft:carvers`, `minecraft:features`, `minecraft:initialize_light`,
`minecraft:light`, `minecraft:spawn`, `minecraft:full`
([Chunk format](https://minecraft.wiki/w/Chunk_format);
[ChunkStatus javadoc](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.20.6-neoforge/net/minecraft/world/level/chunk/status/ChunkStatus.html)).
Every status except `minecraft:full` denotes a **proto-chunk** — a chunk with incomplete generation
([Chunk format](https://minecraft.wiki/w/Chunk_format)). `ChunkStatus.getRange()` returns the dependency
radius for each status, i.e. how many neighbour chunks must have reached it
([ChunkStatus javadoc](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.20.6-neoforge/net/minecraft/world/level/chunk/status/ChunkStatus.html)).

**Note the format churn:** the values are namespaced (`minecraft:full`) in current versions; older saves
wrote bare strings (`full`). Anything this project builds that reads or writes `Status` must tolerate both,
because the map lists surviving version upgrades as a first-class requirement.

### The good news: a `full` chunk is never regenerated

Once a chunk reaches `minecraft:full` it is loaded as a `LevelChunk`, not a `ProtoChunk`, and the generation
pipeline does not run against it. Replacing a `full` chunk with an *older* `full` chunk therefore triggers
**no re-generation whatsoever** — the server simply deserializes what is on disk and plays it.

- **Class on its own:** **nothing**. The state machine will not fight you.

### The bad news: earlier stages already wrote across chunk borders, and will not do so again

Two stages of the pipeline are explicitly cross-chunk:

1. **`features`** — "Features are small decorations that can at most write to a 3×3 chunk area centered on
   the placement chunk"
   ([Custom world generation](https://minecraft.wiki/w/Custom_world_generation)). Trees, ore veins, vines,
   lakes, dungeon rooms placed from chunk A can put blocks in chunk B.
2. **`structure_references`** — `addStructureReferences` "finds all structures that the given chunk
   intersects, and adds references to their starting chunks to it. A radius of 8 chunks around the given
   chunk will be searched for structure starts"
   ([ChunkGenerator javadoc](https://maven.fabricmc.net/docs/yarn-1.21.4+build.1/net/minecraft/world/gen/chunk/ChunkGenerator.html)).
   See §6.

Because a `full` chunk never re-runs these, a revert **cannot** be healed by the generator:

| Case | Effect | Class |
| --- | --- | --- |
| Revert a chunk to before a neighbour's `features` pass decorated it | Trees/ore/lakes that visibly straddle the border are cut in half at the seam; the missing half never comes back | **visible corruption** |
| Revert a chunk that a neighbour later re-decorated | Under `full`, nothing re-runs, so no duplication from the generator itself. (Duplication does arise from block entity contents — §7c — not from worldgen.) | nothing, from worldgen |
| Downgrade a chunk's `Status` by hand to force regeneration | The generator overwrites the chunk from the seed, discarding all human building in it | **catastrophic** — never do this on a build canvas |

### Adjacent chunk-local fields

| Field | Meaning | Revert impact |
| --- | --- | --- |
| `DataVersion` | "Version of the chunk NBT structure" ([Chunk format](https://minecraft.wiki/w/Chunk_format)) | A reverted chunk from an older game version carries an older `DataVersion` and is re-upgraded by DataFixerUpper on load. That is the normal, supported path. **But it means a chunk reverted across a Minecraft version boundary is silently rewritten by DFU on load**, so its bytes will not match what was committed. |
| `InhabitedTime` | "The cumulative number of ticks players have been in this chunk. Used for Regional Difficulty" (ibid.) | Reverts to an older, lower value — regional difficulty drops locally. **silent**, cosmetic for a creative build canvas |
| `LastUpdate` | "Tick when the chunk was last saved" (ibid.) | Goes backwards. Harmless, but it is a source of spurious diffs — see §0.3 |
| `below_zero_retrogen` | Supports subterranean regeneration for pre-1.18 chunks (ibid.) | Only relevant to worlds carried across 1.18. If present and reverted inconsistently, retrogen can re-run. MCASelector exposes a `PreventRetrogen` field ([NBT Changer](https://github.com/Querz/mcaselector/wiki/NBT-Changer)) |
| `blending_data` | "This stores the heights to blend terrain to" at chunk boundaries, 16 doubles along the edge (ibid.) | A cross-chunk field by construction. Reverting it inconsistently produces terrain-blending seams. MCASelector exposes `ForceBlend` (ibid.) |
| `PostProcessing` | "A List of 16 lists that store positions of blocks that need to receive an update when a proto-chunk turns into a full chunk" (ibid.) | Irrelevant for `full` chunks |

**Practical rule:** normalize `LastUpdate` (and consider `InhabitedTime`) before committing, or every
untouched chunk produces a diff on every save.

---

## 4. Entities — the separate `entities/` region files (1.17+)

### What it is and where it lives

Since snapshot 20w45a, "entities have been extracted from main (terrain) once they become full chunks, and
are now stored in separate entities directory (similar to POI storage)"
([Chunk format](https://minecraft.wiki/w/Chunk_format)). Each dimension therefore has three parallel
region-file directories — `region/`, `entities/`, `poi/` — all using the same Anvil container
([Region file format](https://minecraft.wiki/w/Region_file_format)).

The `entities/r.X.Z.mca` chunk root is a different schema from terrain:

- `DataVersion` [Int]
- `Position` [Int Array] — the chunk's X and Z
- `Entities` [List] — every entity in the chunk

([Entity format](https://minecraft.wiki/w/Entity_format))

Entities are filed by their current position, derived from the entity's `Pos` tag, not by where they were
created ([Entity format](https://minecraft.wiki/w/Entity_format)).

### What breaks

**A per-chunk revert that touches only `region/` leaves `entities/` at HEAD.** The terrain goes back in
time; everything standing on it does not.

| Case | Effect | Class |
| --- | --- | --- |
| Reverting terrain away from under an item frame, painting, or hanging sign (these are **entities**, not block entities — [Entity format](https://minecraft.wiki/w/Entity_format)) | The entity's `survives()` check fails on the next block update and it pops off as an item | **visible corruption** + item loss |
| Reverting terrain *back in* underneath entities that were placed after the old commit | Entities left embedded in newly-restored blocks; mobs suffocate, armor stands clip | **visible corruption** |
| Reverting `entities/` without `region/` | Item frames/paintings restored with no supporting block — same pop-off | **visible corruption** |
| Reverting `entities/` back to a commit where a mob/minecart existed, while a copy of that entity's contents already exists elsewhere at HEAD | Duplication | **silent corruption** (dupe) |

The `Position` array must match the region slot for the same reason terrain `xPos`/`zPos` must — the
"wrong location" family of errors includes entity storage, e.g. `Wrong location for EntityItemFrame`
([Minecraft Forum, chunk file wrong location / entity errors](https://www.minecraftforum.net/forums/support/server-support-and/2331830-chunk-file-wrong-location-relocating-entity-errors)).

### Repair

There is no repair that reconstructs entities from terrain — **entities are not derivable from `region/`**.
The only correct handling is to treat the triple `region/`, `entities/`, `poi/` for a given chunk coordinate
as **one atomic revert unit**. `entities/` must be versioned and reverted in lockstep with `region/`.

> Design note: MCASelector already models it this way — its export writes "the necessary region, POI, and
> entities directories" together
> ([MCASelector Chunk Filter](https://github.com/Querz/mcaselector/wiki/Chunk-Filter)).

**Not confirmed from a primary source:** whether the server logs-and-drops or silently relocates an entity
whose `Pos` falls outside the entity chunk it was read from. Community reports show a `Wrong location`
warning, but I could not trace the exact code path in `EntityStorage`.

---

## 5. POI / village section data (`poi/`)

### What it is and where it lives

`poi/` holds "villager identified beds, job sites, and bells in the Overworld. Nether portals, bee nests,
bee hives, and lodestones also use this"
([Java Edition level format](https://minecraft.wiki/w/Java_Edition_level_format)).

Format ([Point of Interest format](https://minecraft.wiki/w/Point_of_Interest_format)):

```
DataVersion  [Int]
Sections     [Compound]  keyed by section Y
  <Y>        [Compound]
    Valid    [Byte]   "1 or 0 (true/false) - Most often true."
    Records  [List]   "A list of all point of interest blocks in the section."
      type         [String]
      free_tickets [Int]   "The number of entities that can claim this point of interest block."
      pos          [Int Array]
```

### What breaks, and the good news

Stale POI after a revert means: villagers pathing to a bed or workstation that no longer exists; villagers
refusing to claim a bed that *does* exist because no record covers it; and — because nether portals are
POI — **portal linking resolving to a portal block that is gone**.

- **Class: silent corruption.** Nothing looks wrong; behaviour is wrong.

**But POI is fully re-derivable from terrain.** Two primary confirmations:

1. The format itself specifies the self-heal: when `Valid` is false, "the entries in `Records` are removed
   and the value is set back to true when the chunk is loaded the next time"
   ([Point of Interest format](https://minecraft.wiki/w/Point_of_Interest_format)).
2. The engine has an explicit re-derivation entry point,
   `PoiManager.checkConsistencyWithBlocks(SectionPos, LevelChunkSection)`, which takes the *chunk section's
   blocks* and reconciles POI against them; the class also carries a private `updateFromSection` that
   "processes `LevelChunkSection` data", and a `mayHavePoi` fast path
   ([PoiManager javadoc, 1.20.6-neoforge](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.20.6-neoforge/net/minecraft/world/entity/ai/village/poi/PoiManager.html)).
   `PoiSection` has the matching `private boolean isValid` field and a `refresh(...)` method
   ([PoiSection javadoc](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.20.6-neoforge/net/minecraft/world/entity/ai/village/poi/PoiSection.html)).

### Repair

**Cheap and mechanical.** Either:

- set `Valid = 0` on the affected sections of the reverted chunk's POI record, and let the next chunk load
  rebuild `Records` from blocks; or
- delete the chunk's POI entry entirely.

Both are per-chunk operations requiring no neighbours.

**Caveat — POI deletion is a known footgun in the other direction:** tools that delete a corrupt terrain
chunk without deleting its POI leave crashing POI behind
([Minecraft-Region-Fixer #104](https://github.com/Fenixin/Minecraft-Region-Fixer/issues/104)). Mojira
carries POI desync reports such as
[MC-203337 "POI data mismatch: already registered"](https://bugs.mojang.com/browse/MC-203337). So the
worst case is not merely silent — **a sufficiently inconsistent POI store can throw**. Treat the
`Valid = 0` reset as mandatory on every revert, not optional.

- **Class if repaired:** nothing.
- **Class if not repaired:** silent corruption, with a tail risk of a crash.

---

## 6. Structures — starts and references

### What it is and where it lives

Inside the terrain chunk NBT ([Chunk format](https://minecraft.wiki/w/Chunk_format)):

```
structures [Compound]   "Structure data in this chunk."
  starts     [Compound] "Structures that are yet to be generated, stored by general type."
  references [Compound] "Coordinates of chunks that contain starts."
    <Structure Name> [Long Array]  "Each 64-bit number of this array represents a chunk coordinate"
```

Since 1.13 structures are no longer separate `data/*.dat` files; they live in the chunk
([Nether Fortress / structure format discussion, minecraft.wiki](https://minecraft.wiki/w/Nether_Fortress)).

**The coupling is a bidirectional graph across chunks.** A structure's `StructureStart` lives in its
*origin* chunk; every chunk the structure's bounding boxes intersect carries a back-reference to that
origin chunk. Generation builds it explicitly: `addStructureReferences` "finds all structures that the given
chunk intersects, and adds references to their starting chunks to it. A radius of 8 chunks around the given
chunk will be searched for structure starts", while `setStructureStarts` "determines which structures should
start in the given chunk and creates their starting points"
([ChunkGenerator javadoc, Yarn](https://maven.fabricmc.net/docs/yarn-1.21.4+build.1/net/minecraft/world/gen/chunk/ChunkGenerator.html)).

**Structure references are load-bearing at runtime, not just at generation.** `StructureManager` resolves
"is this block inside a structure?" by walking chunk-stored data:
`startsForStructure(SectionPos, Structure)`, `getStructureWithPieceAt(BlockPos, Structure)`,
`getStructureAt(BlockPos, Structure)`, `hasAnyStructureAt(BlockPos)`
([StructureManager javadoc](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.20.6-neoforge/net/minecraft/world/level/StructureManager.html)).

And mob spawning consults exactly that. `NaturalSpawner.mobsAt(...)` takes a `StructureManager` parameter,
and the class carries
`isInNetherFortressBounds(BlockPos, ServerLevel, MobCategory, StructureManager)`
([NaturalSpawner javadoc](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.20.6-neoforge/net/minecraft/world/level/NaturalSpawner.html)).
The wiki states the rule in gameplay terms: fortresses "use a separate list of possible mobs to spawn
regardless of the biome", and "the game checks if spawn coordinates are within the bounding box of a single
piece" ([Nether Fortress](https://minecraft.wiki/w/Nether_Fortress)).

### What breaks

| Revert case | Effect | Class |
| --- | --- | --- |
| Revert a chunk that holds a `start`, back to before the structure was placed | Neighbours still hold `references` pointing at an origin chunk with no start. Structure-gated spawning over the whole structure fails: no blazes/wither skeletons in the fortress, no guardians in the monument, no bastion piglins, no outpost patrols. Physical structure blocks in neighbours remain. | **silent corruption** — the build looks perfect and behaves wrong |
| Revert a chunk that holds only a `references` entry | That chunk stops counting as "inside the structure". Spawning and structure-gated behaviour break in exactly that chunk — a hole in the middle of an otherwise working fortress. | **silent corruption** |
| Revert a chunk forward/backward across a `features` decoration | See §3 — the neighbour's feature pass wrote blocks *into* this chunk. Trees/ore/vines appear or disappear at the seam. | **visible corruption** |
| Strongholds / `/locate` | Not affected the same way: `/locate` and eye-of-ender resolve placement from the seed, not from stored chunk references. | **nothing** |

The second row is the nastiest property of this whole investigation: **there is no visual signal**. A
builder reverting a chunk inside a Zelda-recreated dungeon that happens to overlap a vanilla structure will
not see anything wrong, ever.

### Repair

There is **no vanilla command and no first-party tool that rewrites structure references.** The closest
thing in the ecosystem is MCASelector's `DeleteStructureReference` field in its NBT Changer
([MCASelector NBT Changer](https://github.com/Querz/mcaselector/wiki/NBT-Changer)) — which *deletes*
references, i.e. it is a way to make a chunk stop claiming membership, not a way to restore correct
membership.

In principle references are re-derivable: placement is a deterministic function of the seed, and the game
already re-derives it for `/locate`. `addStructureReferences` is exactly the routine that would rebuild
them, and it needs only an 8-chunk radius
([ChunkGenerator javadoc](https://maven.fabricmc.net/docs/yarn-1.21.4+build.1/net/minecraft/world/gen/chunk/ChunkGenerator.html)).
But nothing exposes it for an already-`full` chunk. Rebuilding references for a reverted chunk is
**custom tooling this project would have to write** (a mod or a headless harness that re-runs
`addStructureReferences` against a loaded chunk and re-saves).

**Mitigation that costs nothing:** this project's world is a build canvas. If the Zelda maps are generated
into a superflat / void / `minecraft:empty`-structures dimension with structure generation disabled at
world-creation time, `structures.starts` and `structures.references` are empty everywhere and this entire
class of failure disappears. That is a world-configuration decision that has to be made **before** the
world is generated, and it is the highest-leverage single decision in this document.

---

## 7. Block entities and cross-chunk block references

### Where they live

Block entities are *inside* the terrain chunk: `block_entities` is a root-level list, "each Compound in this
list defines a block entity in the chunk"
([Chunk format](https://minecraft.wiki/w/Chunk_format)). So they revert atomically with the chunk — the good
case. Also chunk-local and atomic: `block_ticks` and `fluid_ticks` (each entry carries `i`, `p`, `t`,
`x`/`y`/`z`), and `PostProcessing`
([Chunk format](https://minecraft.wiki/w/Chunk_format)).

### What breaks

**(a) Block entity without a matching block.** If a revert leaves a `block_entities` entry whose position
now holds a different block (or air), the server logs the `Tried to load a block entity for block ... but
failed at location` / `Tried to load a DUMMY block entity` family and drops it
([Mojira MC-278282](https://bugs.mojang.com/browse/MC-278282),
[Forge forums](https://forums.minecraftforge.net/topic/108083-minecraftchunk-tried-to-load-a-block-entity-for-block-but-failed-at-location/)).
Within a single chunk this cannot happen from a clean revert — blocks and block entities move together.
It *can* happen if a mod writes a block into a neighbour chunk that expects a block entity here.

- **Class:** log spam plus lost block entity; at volume this is a real tick cost, and community reports
  describe worlds "running behind" from mass occurrences
  ([Forge forums, same thread](https://forums.minecraftforge.net/topic/108083-minecraftchunk-tried-to-load-a-block-entity-for-block-but-failed-at-location/)).
- **Repair:** none needed; vanilla self-heals by discarding.

**(b) Multi-block structures straddling a chunk border.** Double chests, beds (head/foot), doors (upper/
lower), tall flowers, large amethyst buds, piston + piston head, beacon pyramids, nether portal frames, end
portal frames. A chunk boundary can run through any of them. Reverting one side leaves a half.

- **Class:** **visible corruption** for most (a half-door, a lone bed foot); **silent** for beacons (pyramid
  no longer valid, beacon quietly stops projecting) and nether portals (frame incomplete, portal blocks
  orphaned — and see §5, the portal POI record also goes stale).
- **Repair:** none automatic. Human inspection at the seam.

**(c) Container contents — the duplication vector.** Reverting a chunk restores the *old* inventory of every
chest, shulker box, barrel and hopper in it. If those items were moved out to a chest in a neighbouring
chunk after the old commit, both copies now exist. This is a straightforward consequence of the storage
layout (`block_entities` is chunk-local, and there is no cross-chunk transaction log) rather than a cited
behaviour.

- **Class:** **silent corruption** (item duplication).
- **Repair:** none. For a creative-mode build canvas this is a non-issue; for any survival or economy
  server it is disqualifying.

**(d) Command blocks and structure blocks** store absolute coordinates in their NBT and can target anything.
Reverting a chunk restores old commands that may reference world state that has since moved.

- **Class:** silent corruption of automation.
- **Repair:** none automatic.

**(e) Redstone / observers / hoppers across a border.** Redstone state is not stored as such — it is block
state plus scheduled ticks, and `block_ticks` is chunk-local. A revert that removes one side of a circuit
leaves the other side's pending ticks pointing at nothing; the tick fires and no-ops.

- **Class:** visible (circuit stops working), no crash.

---

## 8. Global and world-level files

None of these are inside a chunk, and none of them are reverted by a per-chunk cherry-pick.

| File / path | What it holds | What a stale reverted chunk causes | Repair |
| --- | --- | --- | --- |
| `level.dat` (+ `level.dat_old`, `level.dat_new`) | "Stores global information about the level" — time of day, generator settings, world seed, spawn point, gamerules, DataVersion ([level format](https://minecraft.wiki/w/Java_Edition_level_format)) | World spawn point may now be inside restored solid blocks. Seed and generator settings are what the reverted chunk was generated *against* — if they ever change, the revert is meaningless. | Never change generator settings after world creation; treat `level.dat` as a separately-versioned, rarely-changing file. |
| `data/scoreboard.dat` | "objectives' definition, entities' scores, teams, and display slots" ([level format](https://minecraft.wiki/w/Java_Edition_level_format)) | Scores driven by a removed command block or removed marker drift out of sync | Manual; not chunk-derivable |
| `data/map_<N>.dat`, `data/idcounts.dat` | Per-map GZip NBT: 16384-entry colors array, scale, dimension, `xCenter`/`zCenter`, banner markers, `locked` byte ([Map item format](https://minecraft.wiki/w/Map_item_format)) | The map shows the pre-revert terrain | **Self-healing if unlocked**: "the world is recorded as-is during exploration, meaning that if the world is modified, a player must revisit the area while holding the map to update the map" ([Map](https://minecraft.wiki/w/Map)). **Locked maps never update**: "A locked map never changes, even when the depicted terrain changes." | 
| `data/raids.dat`, `raids_nether.dat`, `raids_end.dat` | "Information about ongoing raids in Overworld" ([level format](https://minecraft.wiki/w/Java_Edition_level_format)) | A raid referencing a village whose beds/bells were reverted away | Delete the raid file, or let raids expire |
| `data/random_sequences.dat` | "Current random sequences in a world and the random sequence settings", GZip NBT ([Random sequence format](https://minecraft.wiki/w/Random_sequence_format)) | Loot-table RNG has advanced past what the reverted chunk assumed — a restored unopened chest rolls different loot than it originally would | Nothing to repair; accept |
| `data/chunks.dat` (force-loaded chunks) | Force-load tickets ([level format](https://minecraft.wiki/w/Java_Edition_level_format); the wiki notes the purpose as undocumented) | Force-load ticket pointing at a chunk that was reverted — harmless | Nothing |
| `playerdata/*.dat` | Player position, inventory, spawn point | A player logged out standing in a chunk that has since been reverted to solid rock suffocates on login. A bed spawn point whose bed was reverted away: the player gets "You have no home bed or respawn anchor, or it was obstructed", respawns at world spawn, and the spawn point is cleared ([Bed](https://minecraft.wiki/w/Bed)). | Vanilla handles the bed case gracefully. Suffocation on login must be handled by convention (no reverts under logged-out players) |
| `advancements/`, `stats/` | Player progress JSON | Nothing chunk-implied | Nothing |
| `datapacks/`, `serverconfig/` | Datapacks and mod config | Not chunk-implied — but they *define* the blocks and structures a chunk's palette names. See §9. | Version alongside the world |
| `DIM-1/`, `DIM1/`, `dimensions/` | Other dimensions. Legacy `DIM-1`/`DIM1`, now relocated to `dimensions/` ([level format](https://minecraft.wiki/w/Java_Edition_level_format)) | Nether portal linkage is computed at travel time from POI (§5), so a revert in one dimension can break the link in the other | POI `Valid = 0` reset in **both** dimensions |

**The important structural point:** every one of these is *global*. A per-chunk revert cannot bring them
along, and there is no meaningful sense in which they can be "partially reverted". Any Git representation
must treat them as a separate, coarse-grained tier that follows HEAD.

---

## 9. Mod-added chunk data

### 9.1 Where mod state actually goes

**NeoForge Data Attachments** — the modern mechanism. Attachments can be held by "block entities, chunks,
entities, levels"; item stacks are "superceeded by vanilla's data components". Persistence is opt-in: "if
you don't want your attachment to persist, do not provide a serializer"
([NeoForged docs, Data Attachments](https://docs.neoforged.net/docs/datastorage/attachments/)).
Crucially, they serialize **into the host object's own NBT**, under a fixed key:

```java
public static final String ATTACHMENTS_NBT_KEY = "neoforge:attachments";
```
([NeoForge `AttachmentHolder.java`](https://raw.githubusercontent.com/neoforged/NeoForge/1.21.x/src/main/java/net/neoforged/neoforge/attachment/AttachmentHolder.java))

**Fabric Data Attachment API** (`fabric-data-attachment-api-v1`) — the same shape. "Fabric implements this
on `Entity`, `BlockEntity`, `ServerWorld` and `Chunk` via mixin"; persistent attachments are declared with
`persistent()` and a Codec
([`AttachmentTarget` javadoc](https://maven.fabricmc.net/docs/fabric-api-0.125.3+1.21.5/net/fabricmc/fabric/api/attachment/v1/AttachmentTarget.html),
[Fabric docs, Data Attachments](https://docs.fabricmc.net/develop/data-attachments)).
Serialization writes into the host NBT under `AttachmentTarget.NBT_ATTACHMENT_KEY`:

```java
nbt.put(AttachmentTarget.NBT_ATTACHMENT_KEY, compound);
```
([`AttachmentSerializingImpl.java`](https://raw.githubusercontent.com/FabricMC/fabric/1.21.4/fabric-data-attachment-api-v1/src/main/java/net/fabricmc/fabric/impl/attachment/AttachmentSerializingImpl.java))

**This is the good news.** Both loaders' *sanctioned* chunk-data mechanism stores mod chunk data **inside
the chunk NBT**, which means it is captured by, and reverts atomically with, a per-chunk revert. On both
loaders the mod must call the dirty-marker (`Chunk.markNeedsSaving()` on Fabric,
`BlockEntity.markDirty()`/`setChanged()` for block entities) or the data is not written at all
([`AttachmentTarget` javadoc](https://maven.fabricmc.net/docs/fabric-api-0.125.3+1.21.5/net/fabricmc/fabric/api/attachment/v1/AttachmentTarget.html)).

**The bad news is everything else.** Nothing forces a mod to use attachments. The alternatives all live
*outside* the chunk:

- `SavedData` / `PersistentState` in `<dim>/data/*.dat` — the vanilla-provided global store.
- Per-mod sidecar directories in the world folder (region-claim mods, chunk-loader mods, map mods).
- In-memory graphs rebuilt at load from block scans, or persisted as their own indexes.

### 9.2 The safety property

> **A mod is safe for per-chunk rollback if and only if all of its authoritative state describing a chunk
> lives inside that chunk's own NBT (or its block entities' NBT). A mod is unsafe if it maintains
> out-of-chunk state that references in-chunk positions.**

The asymmetry is the whole answer: a revert restores the chunk's copy but not the index that points into
it, so the index is left pointing at blocks that no longer exist, or blind to blocks that now do.

A checklist a human can run against a candidate mod, in order of decreasing signal:

1. **Does the world folder gain any files or directories the mod owns?** (`<world>/data/<modid>*.dat`,
   `<world>/<modid>/`). Any yes → unsafe by default.
2. **Does the source reference `SavedData` / `PersistentState`?** Any hit that stores `BlockPos`,
   `ChunkPos`, or a graph → unsafe.
3. **Does the mod maintain a network/graph/multiblock that spans chunk boundaries?** (energy grids, item
   pipes, contraptions, claim regions, quarry work areas). Unsafe: reverting one chunk cuts a graph the mod
   believes is connected.
4. **Does the mod use `AttachmentType` / `AttachmentRegistry` and nothing else?** Safe.
5. **Does the mod chunk-load, tick, or index positions from a global registry?** Unsafe.

Applied to the map's stated trajectory: **decorative and worldgen mods are safe; anything with a network,
a claim system, or a chunk-loading ticket store is not.** "Build canvas now, arbitrary mods later" does not
uniformly break per-chunk rollback — but it converts rollback from a property of the *format* into a
property of *the current mod list*, which has to be re-audited on every mod addition. That is the real
cost.

### 9.3 Immersive Portals specifically (a hard requirement per issue #1)

Portals are entities — "portals are now entities ... any size, any position, any orientation, any
destination" ([Immersive Portals](https://qouteall.fun/immptl/wiki/API-for-Other-Mods.html)) — so they live
in `entities/` and are covered by §4's rule that `entities/` reverts in lockstep.

The mod bundles DimLib for dynamic dimensions. Its documented persistence behaviour: "the world saving of
the removed dimension is not deleted. They will be back when you add a new dimension with the same dimension
id", and "if a portal's destination dimension does not exist, that portal will vanish"
([Immersive Portals — Dimension Management](https://qouteall.fun/immptl/wiki/Dimension-Management.html)).

- **Class:** a portal entity whose destination dimension is absent **vanishes silently** — so dimension
  registration is a global dependency that per-chunk reverts must not disturb.
- **Not confirmed from a primary source:** community documentation states dynamic dimension configuration is
  written into `level.dat`, but I could not confirm this from the mod's own wiki or source. Treat it as
  likely-but-unverified; if true, it means adding/removing a dimension is a `level.dat` change and belongs
  in the global tier of §8.

### 9.4 Registries and mod removal/upgrade

Since the 1.13 flattening, chunk sections store blocks as a **string palette** — `palette` is a list of
entries each with a `Name` (resource location) plus `Properties`, indexed by a packed `data` long array
([Chunk format](https://minecraft.wiki/w/Chunk_format)). Biomes are the same shape. This means chunk terrain
data is **registry-independent for blocks and biomes**: no numeric-ID remapping table is needed, and an old
chunk's palette resolves by name at HEAD.

That immunity does **not** extend to:

- Block entity NBT and mod attachment data that stores raw registry IDs or ordinals rather than names.
- Anything a mod serializes with a Codec whose schema changed between the old commit and HEAD. Both
  loaders' attachment implementations log a warning and continue when a Codec fails to parse — Fabric's
  serializer "include[s] error handling that logs warnings when serialization or deserialization fails,
  allowing the process to continue with remaining attachments"
  ([`AttachmentSerializingImpl.java`](https://raw.githubusercontent.com/FabricMC/fabric/1.21.4/fabric-data-attachment-api-v1/src/main/java/net/fabricmc/fabric/impl/attachment/AttachmentSerializingImpl.java)).
  So a schema change between commits produces **silent data loss with a log line**, not a crash.

**Mod removed between the old commit and HEAD.** The reverted chunk's palette names a block whose registry
entry no longer exists. NeoForge registries are "a wrapper around a map that maps registry names to
registered objects"; every object has "a unique name called its registry name, represented as an Identifier"
([NeoForged docs, Registries](https://docs.neoforged.net/docs/concepts/registries/)). An unresolvable name
cannot be restored.

- **Class:** visible corruption (missing blocks) at best; the modded ecosystem historically surfaces this as
  a "missing registry entries" prompt on world load rather than a hard crash.
- **Not confirmed from a primary source:** the exact current NeoForge/Fabric behaviour for an unknown block
  name in a chunk palette (drop to air vs. refuse to load vs. prompt). I could not find a first-party
  statement. **This is a good candidate for a throwaway prototype** — it is cheap to test and the answer
  changes how mod-list churn must be governed.

**Rule that follows:** the mod list and loader version are part of the world's identity. The repo must pin
them, and a chunk may only be reverted to a commit whose mod list is registry-compatible with HEAD.

---

## Verdict and recommendations

### Summary table

| State | Lives where | Reverts with the chunk? | Stale effect | Repair | Cost |
| --- | --- | --- | --- | --- | --- |
| Blocks, palette, biomes | chunk NBT | yes | — | — | — |
| Block entities, block/fluid ticks | chunk NBT | yes | — | — | — |
| Heightmaps | chunk NBT | yes | nothing | derivable | free |
| Light (`BlockLight`/`SkyLight`) | chunk NBT | yes, but neighbour-coupled | visible seams → silent spawn changes | `isLightOn = 0` on chunk + 8 neighbours | **cheap, mechanical** |
| POI | `poi/*.mca` | **no** | silent (villagers, portals); tail risk of throw | `Valid = 0` → auto-rebuild from blocks | **cheap, mechanical** |
| Entities | `entities/*.mca` | **no** | visible + dupe | none — must revert in lockstep | **cheap if bundled** |
| Structure `starts` / `references` | chunk NBT, graph across chunks | partially — the graph desyncs | **silent**: structure-gated mob spawning silently wrong | no vanilla or third-party repair exists | **expensive — custom tooling, or design it away** |
| Worldgen `features` spill (3×3) | neighbour chunks' blocks | no | visible seams | none — `full` never regenerates | **unrepairable; must be avoided by design** |
| `blending_data`, `below_zero_retrogen` | chunk NBT, edge-coupled | partially | visible terrain seams | force blend / prevent retrogen | moderate, and only across 1.18 |
| Multi-block spans (doors, double chests, beacons, portals) | split across two chunks | no | visible, sometimes silent | human inspection | **unbounded — no tooling can decide intent** |
| Container contents | chunk NBT | yes — which is the problem | silent duplication | none | acceptable in creative only |
| `level.dat`, `scoreboard.dat`, `raids.dat`, `random_sequences.dat`, maps, playerdata | global files | **no** | mostly benign; maps self-heal if unlocked | separate coarse-grained tier | cheap |
| Mod data via NeoForge/Fabric attachments | chunk NBT (`neoforge:attachments` / `NBT_ATTACHMENT_KEY`) | **yes** | nothing | — | free |
| Mod data via `SavedData`/sidecar files | outside the chunk | **no** | silent index desync | mod-specific, usually none | **expensive; per-mod audit** |
| Registry resolution of the palette | string names since 1.13 | n/a | fine unless a mod was removed | pin the mod list | cheap if governed |

### Is per-chunk rollback cheap or expensive?

**Cheap for what this project is actually building; expensive in the general case — and the difference is a
world-configuration decision that must be made before the world is generated.**

The failure modes sort into three tiers.

**Tier 1 — mechanically repairable, cheap.** Lighting and POI are the only two pieces of chunk-external
state that are *fully derivable from blocks* and that the engine will rebuild on demand from a flag. Both
repairs are a single byte per affected chunk (`isLightOn = 0`, `Valid = 0`) and neither needs neighbour
analysis at revert time. Entities are not derivable, but they are cleanly separable: bundle
`region/` + `entities/` + `poi/` for a chunk coordinate as one atomic unit and the problem disappears. **This
tier is solved.** It costs a revert tool that touches three files and clears two flags.

**Tier 2 — not repairable, but avoidable by design.** Structure references and worldgen `features` spill are
genuinely expensive: `features` writes into a 3×3 chunk neighbourhood, structure membership is a graph
spanning up to 8 chunks in every direction, a `full` chunk never re-runs either stage, and **no vanilla
command and no existing tool rebuilds structure references** (MCASelector can only delete them). Worse, the
resulting corruption is *silent* — a reverted chunk inside a structure's footprint stops counting as inside
it, and structure-gated mob spawning quietly changes with no visual signal at all.

The escape is that this project does not want vanilla worldgen. The world is a Zelda-map build canvas. If
the build dimensions are created with structures disabled and terrain that is flat/void or imported rather
than decorated, then `structures.starts` and `structures.references` are empty everywhere, no feature ever
writes across a chunk border, and `blending_data` never appears. Tier 2 collapses to nothing.

**This is the highest-leverage finding in this document, and it is a decision with a deadline:** generator
settings live in `level.dat` and cannot be changed after world creation without invalidating every chunk
already generated against them.

**Tier 3 — irreducible, and it bounds what "without corrupting the world" can mean.** Two things no
representation can fix:

- **Multi-block spans across a chunk border.** A door, double chest, bed, beacon pyramid, or portal frame
  cut by a chunk boundary will be left half-reverted. No tool can infer whether the builder wanted the old
  half or the new half. This is inherent to a 16×16 revert granularity and must be accepted as a known
  artifact, mitigated by human review at seams.
- **Container-content duplication.** Reverting a chunk restores its chests' old inventories. In creative
  this is irrelevant; in any survival or economy context it is disqualifying. Worth recording explicitly
  because it constrains what the world can later become.

### Does expanding to arbitrary mods break per-chunk rollback?

**It depends on the mod, and the discriminating property is sharp:**

> A mod is safe if all of its authoritative state describing a chunk lives inside that chunk's own NBT.
> A mod is unsafe if it maintains out-of-chunk state that references in-chunk positions.

Both loaders' sanctioned mechanisms are on the safe side of that line: NeoForge Data Attachments serialize
into the host's NBT under `neoforge:attachments`, and Fabric's Data Attachment API does the same under
`NBT_ATTACHMENT_KEY`, on `Entity`, `BlockEntity`, `ServerWorld` and `Chunk`. A mod that uses only
attachments reverts atomically and for free.

The unsafe class is mods with a *global index into chunks*: `SavedData`/`PersistentState` holding
`BlockPos` maps, energy/item networks spanning chunks, claim systems, chunk-loader ticket stores, and
sidecar directories in the world folder. Reverting a chunk orphans their index, and nothing rebuilds it.

So the honest answer to the deferred question is: **arbitrary mods do not break the format, they break the
guarantee.** Per-chunk rollback stops being a property of the storage design and becomes a property of the
current mod list — re-auditable on every mod addition, using the §9.2 checklist. That is a governance cost,
not an architectural blocker. Immersive Portals itself looks safe on this axis (portals are entities, so
they ride in `entities/`), with the caveat that its dynamic-dimension registration is global state.

Two additional governance rules fall out:

- **The mod list and loader version are part of the world's identity.** A chunk may only be reverted to a
  commit whose mod list resolves every name in its palette. Since 1.13 the palette is string-keyed
  (registry-independent for blocks and biomes), so this is a *removal* problem, not an ID-remapping problem.
- **Attachment Codec schema changes cause silent data loss with a log warning, not a crash** — both loaders
  catch, log, and continue. Mod updates between commits can therefore quietly drop reverted chunk data.

### What this implies for the Git representation

Not this ticket's decision, but it falls directly out of §0.3 and should be recorded:

1. **Store chunks, not region files.** `.mca` is a sector-allocating, zlib-compressed, timestamp-stamping
   container in which a one-chunk edit rewrites unrelated bytes. Cherry-picking a chunk out of a committed
   `.mca` blob is not a Git operation. Explode to one file per chunk; treat `.mca` as a build artifact.
2. **The revert unit is `region` + `entities` + `poi` for a chunk coordinate**, not `region` alone.
3. **Normalize volatile fields** (`LastUpdate`, region timestamps, compression) before committing, or the
   repo churns on every save.
4. **Global files are a separate coarse tier** that follows HEAD and is never partially reverted.
5. **A revert is a transaction, not a file copy:** write the chunk triple, then clear `isLightOn` on the
   chunk and its eight neighbours, then clear POI `Valid` on the chunk. Server stopped throughout.

### Open questions worth a throwaway prototype

- **Unknown block names in a reverted palette.** I could not find a first-party statement on current
  NeoForge/Fabric behaviour when a mod is removed between commits (drop to air / refuse to load / prompt).
  Cheap to test, and it determines how strictly the mod list must be pinned.
- **Does the light-flag repair actually produce seam-free results across a revert?** Set `isLightOn = 0` on a
  reverted chunk and its neighbours, load, and inspect the border. Cheap, and it validates Tier 1.
- **Confirm structures are genuinely absent** in the chosen build-dimension configuration by inspecting
  `structures` in generated chunk NBT. This is the load-bearing assumption behind the whole verdict.
- **Whether Immersive Portals writes dynamic-dimension config into `level.dat`** — asserted by community
  documentation, unconfirmed against the mod's own source.

---

## Sources

- [Chunk format – Minecraft Wiki](https://minecraft.wiki/w/Chunk_format)
- [Region file format – Minecraft Wiki](https://minecraft.wiki/w/Region_file_format)
- [Java Edition level format – Minecraft Wiki](https://minecraft.wiki/w/Java_Edition_level_format)
- [Entity format – Minecraft Wiki](https://minecraft.wiki/w/Entity_format)
- [Point of Interest format – Minecraft Wiki](https://minecraft.wiki/w/Point_of_Interest_format)
- [Light – Minecraft Wiki](https://minecraft.wiki/w/Light)
- [Custom world generation – Minecraft Wiki](https://minecraft.wiki/w/Custom_world_generation)
- [Map item format – Minecraft Wiki](https://minecraft.wiki/w/Map_item_format) · [Map – Minecraft Wiki](https://minecraft.wiki/w/Map)
- [Random sequence format – Minecraft Wiki](https://minecraft.wiki/w/Random_sequence_format)
- [Bed – Minecraft Wiki](https://minecraft.wiki/w/Bed) · [Nether Fortress – Minecraft Wiki](https://minecraft.wiki/w/Nether_Fortress)
- [ChunkGenerator javadoc (Yarn 1.21.4)](https://maven.fabricmc.net/docs/yarn-1.21.4+build.1/net/minecraft/world/gen/chunk/ChunkGenerator.html)
- [StructureManager javadoc](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.20.6-neoforge/net/minecraft/world/level/StructureManager.html) · [NaturalSpawner javadoc](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.20.6-neoforge/net/minecraft/world/level/NaturalSpawner.html)
- [PoiManager javadoc](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.20.6-neoforge/net/minecraft/world/entity/ai/village/poi/PoiManager.html) · [PoiSection javadoc](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.20.6-neoforge/net/minecraft/world/entity/ai/village/poi/PoiSection.html)
- [ChunkStatus javadoc](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.20.6-neoforge/net/minecraft/world/level/chunk/status/ChunkStatus.html)
- [Starlight – TECHNICAL_DETAILS.md](https://github.com/PaperMC/Starlight/blob/fabric/TECHNICAL_DETAILS.md) · [Starlight README](https://github.com/PaperMC/Starlight)
- [NeoForged docs – Data Attachments](https://docs.neoforged.net/docs/datastorage/attachments/) · [Registries](https://docs.neoforged.net/docs/concepts/registries/)
- [NeoForge `AttachmentHolder.java`](https://raw.githubusercontent.com/neoforged/NeoForge/1.21.x/src/main/java/net/neoforged/neoforge/attachment/AttachmentHolder.java)
- [Fabric docs – Data Attachments](https://docs.fabricmc.net/develop/data-attachments) · [`AttachmentTarget` javadoc](https://maven.fabricmc.net/docs/fabric-api-0.125.3+1.21.5/net/fabricmc/fabric/api/attachment/v1/AttachmentTarget.html) · [`AttachmentSerializingImpl.java`](https://raw.githubusercontent.com/FabricMC/fabric/1.21.4/fabric-data-attachment-api-v1/src/main/java/net/fabricmc/fabric/impl/attachment/AttachmentSerializingImpl.java)
- [Immersive Portals – Dimension Management](https://qouteall.fun/immptl/wiki/Dimension-Management.html) · [API for Other Mods](https://qouteall.fun/immptl/wiki/API-for-Other-Mods.html)
- [MCASelector – NBT Changer](https://github.com/Querz/mcaselector/wiki/NBT-Changer) · [Chunk Filter](https://github.com/Querz/mcaselector/wiki/Chunk-Filter)
- [Minecraft-Region-Fixer #40](https://github.com/Fenixin/Minecraft-Region-Fixer/issues/40) · [#104](https://github.com/Fenixin/Minecraft-Region-Fixer/issues/104)
- [Mojira MC-203337](https://bugs.mojang.com/browse/MC-203337) · [MC-278282](https://bugs.mojang.com/browse/MC-278282)
