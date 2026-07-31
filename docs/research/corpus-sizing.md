# Sizing the Zelda corpus at 1:1 scale

Research for [issue #2](https://github.com/wScottSh/zelda-in-minecraft/issues/2). Sizes the storage
and chunk budget that every other decision on [map #1](https://github.com/wScottSh/zelda-in-minecraft/issues/1)
hangs off.

**Status:** research findings, not a decision. Nothing here is settled until a human resolves #2.

---

## Bottom line

| Quantity | Figure | Confidence |
|---|---|---|
| Metre-defined playable footprint, whole corpus | **~314 km²** | Medium-high |
| Surface blocks (1 block = 1 m²) | **~314 million** | Medium-high |
| Chunks (256 m² each) | **~1.23 million** | Medium-high |
| Region files (1024 chunks each) | **~1,200** (~1,400 with edge waste) | Medium |
| Bytes of `.mca`, fully built | **~5 GB floor, 15–25 GB expected, ~47 GB pessimistic** | Medium-low |

Three facts dominate everything else:

1. **Breath of the Wild and Tears of the Kingdom are 77% of the corpus.** 248 km² of the ~314 km² total.
   Every other game combined is smaller than BotW alone.
2. **The Wind Waker is the second-largest map and is 99% empty water.** 49 km² — 16% of all chunks —
   holding maybe 0.5 km² of land. Same story for Skyward Sword's Sky (~10 km², almost all air).
   Roughly **19% of the chunk count carries ~1% of the content.**
3. **The 2D games do not move the budget.** At any scale between 1 and 8 metres per tile the entire
   2D corpus is 0.3–20 km², i.e. 0.1%–6% of the total. The 2D scale question is a *fidelity* decision,
   not a *sizing* decision. See [The 2D scale question](#the-2d-scale-question).

---

## Method and standard of evidence

Every metre figure below traces to one of:

- **Decompilation source** — `zeldaret/*` repos, read directly. Highest trust.
- **ROM- or disc-extracted game data** — collision headers, `.kcl` meshes, `.bzs` stage files, datamined
  GeoJSON — parsed by a named tool or committed verbatim in a public repo.
- **Own measurement** over that extracted data, with the method stated.

Fan wikis, listicles, and Reddit arithmetic were used only to *locate* primary sources, never as the
source of a number. Where a widely-circulated figure is wrong, it is named and rejected rather than
silently dropped.

**Unit conventions, verified per engine** — these matter, because the common "1 unit = 1 cm"
assumption is wrong for the N64 games:

| Engine | Games | Unit | Basis |
|---|---|---|---|
| Z64 | OoT, MM | **1 unit ≈ 2.5 cm** (range 2.0–3.0) | `Player_GetHeight()` returns 68.0f adult / 44.0f child ([oot `z_actor.c`](https://github.com/zeldaret/oot/blob/main/src/code/z_actor.c), [mm `z_actor.c`](https://github.com/zeldaret/mm/blob/main/src/code/z_actor.c)); player collider `{radius 12, height 60}` identical in both. At adult Link = 1.68 m, 1 unit = 2.47 cm. |
| JSystem (GC/Wii) | TWW, TP | **1 unit = 1 cm** | TP's own fall-damage code multiplies by `0.0099999998f` to produce display metres — the engine states the conversion itself ([tp `d_a_alink_wolf.inc`](https://github.com/zeldaret/tp/blob/main/src/d/actor/d_a_alink_wolf.inc), `mHeight` 180.0f human / 115.0f wolf). TWW Link's cylinder tops out at 125.0 u = 1.25 m for Toon Link ([tww `d_a_player_main.cpp`](https://github.com/zeldaret/tww/blob/main/src/d/actor/d_a_player_main.cpp)). |
| Skyward Sword | SS, SS HD | **1 unit ≈ 1 cm (inferred)** | No constant or height anchor found in [zeldaret/ss](https://github.com/zeldaret/ss); Link's dimensions load from runtime params. Inferred from interior geometry and draw distances. Medium confidence. |
| BotW/TotK (HAVOK) | BotW, TotK | **1 unit = 1 m, natively** | The games' own coordinate readout is in metres; the map-unit grid is defined in 1000-unit = 1 km cells in [`zeldamods/objmap`](https://github.com/zeldamods/objmap/blob/master/src/util/map.ts). |

The Z64 conversion is the weakest link in the chain: it depends on an *assumed* real-world height for
Link. A gravity-based cross-check gives 2.04 cm/unit; the interior-geometry check gives ~2.5 cm.
OoT and MM areas below could be off by ±40% because of this. It does not affect the total materially
(they are ~0.6% of the corpus).

---

## Scoping: what counts as a distinct map

The unit of interest is **distinct geometry to build**, not distinct SKUs to buy.

**Counted once, at highest-fidelity source:**

- **Remakes and HD ports that preserve geometry.** OoT 3D, MM 3D, Wind Waker HD, Twilight Princess HD,
  Skyward Sword HD, Link's Awakening (2019). For OoT 3D this is *verified*, not assumed: parsing the
  3DS `spot00_info.zsi` scene file gives Hyrule Field bounds `min (−11048, −1095, −1755)`,
  `max (6732, 669, 16668)` — X identical to the N64, Y/Z within 1% from the remesh. Skyward Sword HD
  is a straight port with no reported geometry change.

**Counted as distinct:**

- **BotW's Hyrule and TotK's Hyrule.** Identical coordinate frame and extents — `zeldamods/objmap-totk`'s
  `map.ts` is byte-identical to `objmap`'s in the relevant lines — but the terrain differs materially
  (Upheaval chasms, sky-fall craters, raised Hyrule Castle). Two builds over one footprint.
- **TotK's three layers.** Surface, Depths, Sky are separate geometry.
- **ALttP's Light and Dark Worlds**, Oracle of Ages' present and past, Holodrum and Subrosia — each a
  distinct tile map even where topologically paired.

**Judgement calls, flagged:**

- **A Link Between Worlds.** Its Hyrule is a faithful re-realisation of ALttP's Light World topology;
  its Lorule diverges substantially from the Dark World (notably the missing water). Treated here as
  ~1 additional distinct map, not 2. Reversible either way; it changes the total by well under 1 km².
- **Echoes of Wisdom.** Reuses the ALttP/ALBW Hyrule silhouette with new content. Counted as 1
  distinct map. No measured data exists for it.

**Excluded from the area budget, with reasoning:**

- **Four Swords, Four Swords Adventures, Tri Force Heroes.** Level-based, no contiguous overworld to
  place in a world. FSA additionally reuses ALttP's art and layout wholesale. If these are ever built
  they are self-contained arenas, sized like dungeons, not overworlds.
- **Dungeons and interiors, all games.** Every game's interior volume is real work but is not overworld
  *surface area* and does not consume new chunk columns if placed underground or in a separate
  dimension. Sizing them is a separate ticket's job. Rough scale: OoT's dungeons are a small fraction
  of its 1.14 km² overworld; BotW's 120 shrines are individually tiny.

---

## The measured table

### 3D games — metre scale is well-defined

| Game | Measured extent | Footprint (km²) | Basis | Confidence |
|---|---|---|---|---|
| **Ocarina of Time** | 21 overworld scenes; Hyrule Field 17,780 × 18,340 u = 439 × 453 m | **1.14** (sum of scene bounding boxes) | ROM-extracted `CollisionHeader` structs committed verbatim in [`cadmic/oot-setups`](https://github.com/cadmic/oot-setups/blob/main/src/collision_data.cpp); struct layout per [oot `bgcheck.h`](https://github.com/zeldaret/oot/blob/main/include/bgcheck.h) | High on units, medium on metres |
| **Majora's Mask** | not resolved | **~0.8 (estimate)** | Unit scale confirmed identical to OoT (`CollisionHeader` in [mm `z64bgcheck.h`](https://github.com/zeldaret/mm/blob/main/include/z64bgcheck.h), same player collider). **No public source commits MM's numeric collision bounds.** Figure is an OoT-analogy estimate. | **Low** |
| **The Wind Waker** | 7 × 7 sea sectors, sector = 100,000 u = 1.00 km; playable indices 1–7 = ±350,000 u | **49.0** (7.0 × 7.0 km) — of which **<1% is land** | Decomp constant, [tww `d_a_sea.cpp`](https://github.com/zeldaret/tww/blob/main/src/d/actor/d_a_sea.cpp): `idx = (v + 450000.0f) / 100000.0f`, height lattice `u8 mHeight[9][9]` ([`d_a_sea.h`](https://github.com/zeldaret/tww/blob/main/include/d/actor/d_a_sea.h)) | **High** |
| **Twilight Princess** | Hyrule Field (`F_SP121`) 176,090 × 182,193 u = 1.761 × 1.822 km | **3.78** (walkable footprint, 7 regions) | Own measurement: parsed shipped `room.kcl` collision (Nintendo KCL octree), reconstructed triangles, rasterised floor prisms (normal y > 0.5) onto a 10 m grid | High on raw, medium on "playable" |
| **Skyward Sword** | Sky (`F020`) 358,271 × 277,333 u ≈ 3.6 × 2.8 km; three surface provinces 0.10–0.26 km² each | **~10.6** — of which the Sky is ~10, almost all air | Own measurement from retail BZS stage files ([`MrCheeze/skywardsword-tools`](https://github.com/MrCheeze/skywardsword-tools)) via [`ssrando sslib/bzs.py`](https://github.com/ssrando/ssrando/blob/main/sslib/bzs.py); cross-checked against the independent hand-authored `mapBounds` table in [`lepelog/ss-object-map`](https://github.com/lepelog/ss-object-map/blob/master/src/util.ts) — two unrelated methods agree within 10–20% | Medium-high |
| **Breath of the Wild** | X ∈ [−5000, +5000], Z ∈ [−4000, +4000] metres | **80.0** (10 × 8 km) | [`objmap/src/util/map.ts`](https://github.com/zeldamods/objmap/blob/master/src/util/map.ts): `col = (x+5000)/1000`, `row = (z+4000)/1000`; `initMapUnitGrid()` loops `i<10, j<8` at 1000 m — a 10 × 8 grid of 1 km cells, A-1…J-8. Independently confirmed by summing the 94 datamined `FieldMapArea.beco` climate polygons: **79.99 km²**, bbox −5000…+5000 × −4000…+3998.5 | **Very high** |
| **TotK — Surface** | identical extents and coordinate frame to BotW | **80.0** | [`objmap-totk/src/util/map.ts`](https://github.com/zeldamods/objmap-totk/blob/main/src/util/map.ts) byte-identical to BotW's in the relevant lines | **Very high** |
| **TotK — Depths** | X −5000.5…4999.5, Z −4000.5…3999.5, at negative Y | **80.0 footprint**, partly solid rock | Shoelace sum of the 108 `MinusField.json` field-map-area polygons = 80.00 km² exactly | High on footprint |
| **TotK — Sky** | 64 island-cluster hulls | **~8.5 upper bound**; true land likely 2–4 | Shoelace sum of the 64 polygons in `sky_polys.json` = 8,525,095 m². These are concave hulls around whole *clusters*, so inter-island air is counted; objmap-totk's own UI labels the layer "approximate" | Medium |
| **Phantom Hourglass** | 4-quadrant World Sea | **no measured data** | No datamining project found exposing DS world units | — |
| **Spirit Tracks** | 4-realm New Hyrule | **no measured data** | ditto | — |
| **Echoes of Wisdom** | — | **no measured data** | Only sourced statement is a developer claim of "about 8× the Link's Awakening remake" — relative, unverifiable, and the baseline itself has no metre scale | — |
| | | **~314 km² total** | | |

Notes on the total:

- Sums OoT 1.14 + MM 0.8 + TWW 49.0 + TP 3.78 + SS 10.6 + BotW 80 + TotK 168.5 = **313.8 km²**.
- **Excluded deliberately:** TP's `F_SP118 R02`, noclip-labelled "Bulblin Camp Beta Room" — 2.55 km² of
  *cut content* that never shipped as playable. Including it would take TP from 3.78 to 6.33 km².
- **Discontiguity is structural, not incidental.** Every OoT and MM scene has its own local origin;
  there is no shared world coordinate space, so "total contiguous extent" is not a well-posed question
  for those two. Skyward Sword is worse: Faron, Eldin and Lanayru have *zero* direct links to each
  other — every surface-to-surface route passes through the Sky (`F020`). It is a hub-and-spoke graph,
  not a landmass. Only the Wind Waker's Great Sea, BotW, and TotK are single shared coordinate spaces.
  This matters for world layout and for Immersive Portals.

### Figures rejected

- **"BotW is 86,163 km² / 33,268 sq mi."** Not lore, and not measured — a **2016 pre-release fan
  extrapolation** from the E3 demo, scaling Link's walking speed against the demo area to yield
  "168 × 198 miles". It got laundered into official-sounding articles. No Nintendo statement and no
  in-game text makes this claim. It is off by a factor of ~1,000. *(The ticket describes this as lore;
  it is more accurately fan arithmetic. Same conclusion either way.)*
- **"12× Twilight Princess."** A real Nintendo statement, but relative and unusable. Also inconsistent
  with the measurements here (80 / 3.78 ≈ 21×).
- **"Hyrule is 77–101 football fields."** Derived from assumed Link heights, not game files.

### Genuinely disputed

- **BotW: 61.2 km² vs 80.0 km².** Same map, different definitions. 80.0 is the full playable rectangle;
  61.2 counts only walkable land, excluding water and cliff faces. **For a Minecraft build, 80 is the
  right number** — water and cliffs are still blocks that must exist. Summing BotW's climate polygons
  by name puts sea/lake-classified area at 7.2 km², implying ~72.8 km² "land-ish", though coastlines
  are included in those polygons so true land is lower.
- **TotK "3× BotW".** Comes from naively stacking three 80 km² layers. Defensible framing is
  80 + 80 (partly solid) + ~8.5, i.e. **under 2.2× by footprint** and less by walkable area.
- **TotK Depths walkable fraction.** The Depths terrain is the surface heightmap *inverted* — surface
  mountains become basins, surface water becomes impassable rock. The walkable floor is a substantial
  but sub-total fraction of 80 km². **No rigorous measurement of that fraction exists.** Any percentage
  quoted anywhere is unsourced.

---

## The 2D scale question

For the 2D-era games the metre scale is **definitional, not measurable**. A Link's Awakening tile has
no metre value; it has a pixel value. Below is what *is* measurable, then the options. **Not picking one
— that is a later ticket's decision.**

### Measured tile geometry

| Game | Structure | Total overworld tiles |
|---|---|---|
| The Legend of Zelda (NES) | 16 × 8 screens, each 16 × 11 tiles of 16 px | 256 × 88 = **22,528** |
| Zelda II | 4 overworld maps, each **64 tiles wide**, heights variable and RLE-encoded ([Data Crystal ROM map](https://datacrystal.tcrf.net/wiki/Zelda_II:_The_Adventure_of_Link/ROM_map)) | ~64 × ~75 × 4 maps ≈ **19,000** (heights not pinned) |
| A Link to the Past | 8 × 8 areas of 32 × 32 tiles (16 px) → **4096 × 4096 px** per world | 256 × 256 = **65,536** per world; **131,072** for Light + Dark |
| Link's Awakening (+ DX, + 2019 remake) | 16 × 16 screens, each 10 × 8 tiles (16 px) | 160 × 128 = **20,480** |
| Oracle of Seasons / Ages | Same GBC engine: 16 × 16 tiles, rooms 10 × 8 tiles | ~**20,480** per world (Holodrum, Labrynna, + Subrosia and Ages' past as variants) |
| The Minish Cap | Maps up to 64 × 64 tiles; 16 px metatiles built from four 8 px subtiles ([zeldaret/tmc `TileMap` docs](https://zeldaret.github.io/tmc/TileMap.html)) | overworld spans several maps; **not fully enumerated** |
| A Link Between Worlds | Reuses ALttP topology at a more zoomed-in camera; Lorule diverges | ~ALttP-equivalent |
| Echoes of Wisdom | ALttP-lineage silhouette | no data |

Corpus-wide, generously, **~300,000 overworld tiles**.

### Scale options and their consequences

| Option | Rationale | ALttP Light World becomes | Whole 2D corpus |
|---|---|---|---|
| **A. 1 tile = 1 block** | The obvious mapping; a 16 px tile is already the game's atomic unit | 256 × 256 m = 0.065 km² | **~0.3 km²** |
| **B. 1 tile = 1 block at 8 px granularity** | Preserves sub-tile detail present in the art | 512 × 512 m = 0.26 km² | ~1.2 km² |
| **C. Sprite calibration** | Link's sprite ≈ 16 px tall ≈ 1.4 m → 1 tile ≈ 1.4 m | 358 × 358 m = 0.13 km² | ~0.6 km² |
| **D. Cross-game lore parity** | Scale ALttP's Hyrule to match OoT's Hyrule Field (~440 m across) → ~1.7 m/tile | 435 × 435 m = 0.19 km² | ~0.9 km² |
| **E. Playability upscale, 1 tile = 4–8 blocks** | Makes a "forest" wider than 20 blocks; matches a Minecraft player's sense of scale | 1.0–2.0 km² | **~5–20 km²** |

**Trade-offs:**

- Options A–D all land within a factor of 4 of each other and all produce **a Hyrule you can cross in
  under 30 seconds of sprinting**. Faithful to the source data; cramped as a Minecraft place. A "forest"
  is ~20 blocks wide. Every building is smaller than its Minecraft equivalent.
- Option E produces a place that reads as a world, but **requires inventing geometry that is not in the
  source**. Every upscaled tile is a design decision, not a conversion. It also breaks any claim that the
  build is a faithful 1:1 recreation, which the 3D games *can* claim.
- **The budget is nearly indifferent below ~8 m/tile.** Even at 8 m/tile the entire 2D corpus is ~20 km²
  against ~314 km² of 3D — 6% of the total. Only at 16 m/tile or beyond (~77 km²) does the choice start
  to move the number. **Decide this on build quality and authorial honesty, not on storage.**

---

## Deriving the Minecraft budget

### Format facts (primary)

From the [Minecraft Wiki region file format page](https://minecraft.wiki/w/Region_file_format):

- A region file stores **32 × 32 = 1,024 chunks**, covering **512 × 512 blocks**.
- Sectors are **4 KiB** ("equal to the common memory page size"). Chunk data is allocated in whole
  sectors — **a chunk costs at least 4 KiB on disk regardless of content.**
- The header is **two sectors, 8 KiB**: a chunk-offset table and a timestamp table.
- Compression is **zlib (RFC1950)**, "compression scheme 2", by the official client.
- Max 256 sectors per chunk = **1 MiB**; beyond that the chunk spills to an external `.mcc` file.

Derived conversions:

- 1 chunk = **256 m²** of surface
- 1 region = **262,144 m²** of surface
- **1 km² = 3,906.25 chunks = 3.815 regions**
- Minimum size of a fully populated region file: **~4,104 KiB** (1024 × 4 KiB + 8 KiB header)

### Chunk and region budget

| Map | km² | Chunks | Regions |
|---|---:|---:|---:|
| Ocarina of Time | 1.14 | 4,453 | 4.3 |
| Majora's Mask (est.) | 0.80 | 3,125 | 3.1 |
| The Wind Waker | 49.0 | 191,406 | 186.9 |
| Twilight Princess | 3.78 | 14,766 | 14.4 |
| Skyward Sword | 10.6 | 41,406 | 40.4 |
| Breath of the Wild | 80.0 | 312,500 | 305.2 |
| TotK — Surface | 80.0 | 312,500 | 305.2 |
| TotK — Depths | 80.0 | 312,500 | 305.2 |
| TotK — Sky | 8.5 | 33,203 | 32.4 |
| 2D corpus (option A) | 0.3 | 1,172 | 1.1 |
| **Total** | **~314** | **~1,227,000** | **~1,198** |

Add **10–20% for edge waste** — maps do not align to 512-block region boundaries, and any world layout
with separation between maps burns partial regions. **Plan on ~1,300–1,450 region files.**

### The layering decision changes the chunk count by 28%

TotK's Depths and Sky occupy the **same X/Z footprint** as its Surface, at different Y. Two options:

- **Stacked in one dimension** — Depths at low Y, Sky at high Y, within the same chunk columns. TotK
  costs **312,500 chunks** instead of 658,203. Corpus total drops to **~880,000 chunks / ~860 regions**.
  Requires a world height far beyond vanilla's 384 (Depths floor to sky islands is well over 1,000 m of
  real vertical separation, though it could be compressed). Each chunk gets heavier, so bytes barely move.
- **Separate dimensions** — the ~1.23 M figure above. Simpler, matches how the games actually work,
  costs 346,000 more chunk columns.

This is a real architectural fork and belongs in an ADR. It roughly halves or doubles TotK's contribution
to the chunk count while leaving total bytes similar.

### Bytes on disk

This is the least certain figure in the document. Anchors, weakest to strongest:

1. **Hard floor from sector quantisation:** 4 KiB/chunk. 1.23 M chunks → **4.7 GiB**. Not achievable in
   practice but a true lower bound.
2. **Measured vanilla pregeneration:** a 20,000 × 20,000 block world (1.56 M chunks) reported at
   **12.3 GB uncompressed** → ~7.9 KB/chunk. A 4,000 × 4,000 world (62,500 chunks) at 600 MB →
   ~9.6 KB/chunk. Community sources, method not fully documented.
3. **Modern heavy vanilla:** 30–90 KB/chunk quoted for 1.21 worlds with deep caves, trial chambers and
   structures across the full 384-block height. Upper end of anything realistic.
4. **First-principles for imported terrain:** a chunk with ~6 non-empty 16³ sections at ~5 bits/entry
   palette encoding is ~15 KB raw before zlib; terrain compresses ~3–5×, giving **~4–8 KB/chunk**.
   Consistent with anchor 2.

Imported Zelda terrain sits **below** vanilla-generated terrain in cost: no deep cave systems, no ore
distribution noise, low-entropy palettes over large areas. Hand-built detail sits above it.

| Scenario | KiB/chunk | 1.23 M chunks |
|---|---:|---:|
| Sector floor | 4 | 4.7 GiB |
| Imported heightmap terrain, sparse detail | 8 | 9.4 GiB |
| **Expected: mixed terrain + hand-built** | **13–21** | **15–25 GiB** |
| Dense hand-built everywhere | 40 | 47 GiB |

**Weighted estimate.** Roughly 232,000 chunks (19%) are Wind Waker open sea and Skyward Sword open sky —
near-uniform water or air, compressing close to the 4–6 KiB sector floor. The remaining ~995,000
content-bearing chunks at ~20 KiB give ~19 GiB, plus ~1.2 GiB for the empty regions:
**~20 GiB expected, call it 15–25 GiB.**

Two things not in that figure and worth flagging for #1: **(a)** it is one snapshot, and the map is about
*version control*, so total repo size is this figure times a history factor; **(b)** the 4 KiB sector
quantisation means a one-block edit rewrites a minimum of 4 KiB, and Anvil's chunk-relocation behaviour
can rewrite far more of a region file than the chunk you touched. Both are downstream tickets.

---

## Confidence summary

| Claim | Confidence | Why |
|---|---|---|
| BotW = 80.0 km² | **Very high** | Two independent primary derivations agree exactly |
| TotK Surface = 80.0 km², Depths = 80.0 km² footprint | **Very high / High** | Decomp-equivalent source + polygon sum |
| TWW Great Sea = 49 km² | **High** | Decomp constant |
| TP = 3.78 km² | **Medium-high** | Own measurement over shipped collision; "walkable" is a judgement |
| SS = ~10.6 km² | **Medium** | Own measurement, two methods agree, but unit scale is inferred |
| OoT = 1.14 km² | **Medium** | Bounds are ROM-extracted; metre conversion rests on assumed Link height (±40%) |
| MM = ~0.8 km² | **Low** | No public source commits MM's collision bounds. **This is the one real gap.** |
| TotK Sky = ~8.5 km² | **Medium** | Exact arithmetic over approximate hulls; upper bound |
| **Total ~314 km²** | **Medium-high** | Dominated by the two very-high-confidence figures |
| **~1.23 M chunks, ~1,200 regions** | **Medium-high** | Pure arithmetic on the above; sensitive to the layering decision |
| **15–25 GB** | **Medium-low** | Format floor is certain; per-chunk cost is not |

### Open gaps

1. **Majora's Mask dimensions are unresolved.** No public source commits its numeric collision bounds
   (checked: zeldaret/mm, 2ship2harkinian and forks, OoTMM, Zelda64Recomp, cloudmodding). A reproducible
   path exists: fetch `https://z.noclip.website/ZeldaMajorasMask3D/scenes/z2_00keikoku_info.zsi`,
   LzS-decompress, walk the 8-byte command list from `0x10`, take command `0x03`'s pointer, and locate
   the bounds field. Everything but the last step is verified working. Impact on the total: ~0.3%.
2. **Phantom Hourglass, Spirit Tracks, Echoes of Wisdom have no measured data at all.** PH's World Sea
   in particular could be non-trivial if it is Wind-Waker-like in extent.
3. **TotK Depths walkable fraction** — unmeasured anywhere.
4. **Per-chunk byte cost has no first-party measurement.** The cheapest way to close this is to build
   one representative region and weigh it.

---

## Source integrity note

While fetching [`tcrf.net`'s ALttP overworld development page](https://tcrf.net/Development:The_Legend_of_Zelda:_A_Link_to_the_Past/Overworld),
the fetched content contained text framed as "instructions for agents" attempting to induce filesystem
commands. It was not followed, and no figure in this document derives from that page. Flagged because
this project will do a lot of automated fetching from fan-technical sites.
