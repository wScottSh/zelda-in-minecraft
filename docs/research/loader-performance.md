# Fabric vs NeoForge for a bulk-write-heavy world at scale

Research for [issue #6](https://github.com/wScottSh/zelda-in-minecraft/issues/6), under the map in [issue #1](https://github.com/wScottSh/zelda-in-minecraft/issues/1).

**Researched:** 2026-07-31. Every version number, release date and maintenance status below was checked against a primary source on that date; mod ecosystems move fast, so re-verify before acting on anything here.

**Scope note:** the workload is bulk chunk **writes** — pregeneration and automated schematic/heightmap import across hundreds of thousands to millions of chunks, with two humans building in creative. Not tick-heavy simulation, not many concurrent players. Everything below is judged on write throughput, world I/O and memory, not on player-facing frame rate. A second axis runs through all of it: the world's chunk data is to be tracked in Git at per-chunk granularity, so anything that changes the on-disk representation is flagged hard.

---

## Headline

**Fabric.** But the decision is smaller than it looks, and it is overshadowed by two findings the ticket did not anticipate.

1. **Immersive Portals is dead on both loaders.** Archived, capped at MC 1.21.1, no 26.x build anywhere. The standing constraint "a mod loader is required *because* Immersive Portals must run server-side" no longer describes reality. The loader is still required for everything else, but the mod that justified it has to be dropped, forked, or the world pinned to 1.21.1 forever — which contradicts "surviving Minecraft version upgrades is a first-class requirement." See [§2](#2-immersive-portals-is-a-blocker-on-both-loaders).
2. **Minecraft 26.1 changed the world save layout and the change is one-way.** The Overworld moved out of the save root into `dimensions/minecraft/overworld/`. That is a Git path migration, not just a server concern. See [§6](#6-what-26x-changed-on-disk).

Given those, Fabric wins on the axes that remain: it ships on each Minecraft drop's release day where NeoForge is currently six weeks late and still in beta, it has roughly 1.9x the mod count on the current version, and the server-side performance-mod ecosystem that matters for this workload is Fabric-native.

---

## 1. Loader currency and upgrade survival

Minecraft moved to `year.drop.hotfix` versioning in 2026. MC **26.1** ("Tiny Takeover") released **2026-03-24**; MC **26.2** released **2026-06-16**. ([26.1](https://minecraft.wiki/w/Java_Edition_26.1), [26.2](https://minecraft.wiki/w/Java_Edition_26.2))

Two changes in 26.1 reshape the loader question:

- **Minecraft is no longer obfuscated.** 26.1 is the first unobfuscated release. Fabric's own announcement: *"26.1 is the first version of Minecraft to not be obfuscated. Because of that, no mods from 1.21.11 or before will work without, at a minimum, recompilation."* **Yarn is no longer officially supported by Fabric**; developers move to Mojang's official mappings. ([fabricmc.net, 2026-03-14](https://fabricmc.net/2026/03/14/261.html))
- **Java 25 is the minimum.** Same source, and [NeoForge's 26.1 post](https://neoforged.net/news/26.1release/) (2026-03-24).

Unobfuscation flattens what used to be a real Fabric-vs-NeoForge distinction (Yarn vs Mojmap mappings) and is a net win for bulk world-writing tooling on either loader — official names, no mapping indirection.

**Release cadence, measured not assumed:**

| | Fabric | NeoForge |
|---|---|---|
| MC 26.1 (2026-03-24) | announced **2026-03-14**, 10 days early | released **2026-03-24**, release day |
| MC 26.2 (2026-06-16) | announced **2026-06-15**; Fabric API `0.152.1+26.2` published **2026-06-15**, 8 releases since, latest `0.156.0+26.2` on **2026-07-28** | **still beta as of 2026-07-31** — all 41 published 26.2 builds are `-beta`, latest `26.2.0.41-beta`; no stable line |

Sources: [Fabric 26.2 post](https://fabricmc.net/2026/06/15/262.html), [Fabric API versions on 26.2](https://api.modrinth.com/v2/project/fabric-api/version?game_versions=[%2226.2%22]), [NeoForge maven version list filtered to 26.2](https://maven.neoforged.net/api/maven/versions/releases/net/neoforged/neoforge?filter=26.2) (independently re-checked 2026-07-31 — 41 versions, `26.2.0.0-beta` through `26.2.0.41-beta`, zero non-beta).

NeoForge has published **no announcement for 26.2 at all**; the newest post on [neoforged.net/news](https://neoforged.net/news/) is a security note from 2026-05-11 and the newest release post is 26.1. NeoForge hit 26.1 on release day, so the lag is not structural — but 26.2 is the live data point, and [NeoForge's versioning docs](https://docs.neoforged.net/docs/gettingstarted/versioning/) document no beta-to-stable promotion policy, so there is no published commitment to point at. *Unverified: when 26.2 goes stable.*

There is a structural reason for the asymmetry. Fabric Loader is largely version-agnostic — one loader spans versions, and the version-specific surface is Fabric API. NeoForge ships one artifact per Minecraft version, so every drop is a full port. For a project whose first-class requirement is *surviving version upgrades*, that difference compounds.

**Verdict on this axis: Fabric.**

---

## 2. Immersive Portals is a blocker on both loaders

This is the finding that most changes the picture.

- **The Fabric repo is archived.** [`iPortalTeam/ImmersivePortalsMod`](https://github.com/iPortalTeam/ImmersivePortalsMod) — archived, read-only, last push **2026-04-21**, **398 open issues**, default branch still `1.21`. README, verbatim: *"Update: this repo is not being maintained now. Forks are welcomed."* (Independently confirmed via the GitHub API on 2026-07-31: `archived: true`.)
- **Modrinth caps it at MC 1.21.1**, last updated **2025-11-21**, ~1.57M downloads, Fabric only, `server_side: required` **and** `client_side: required`. ([project](https://modrinth.com/mod/immersiveportals))
- **CurseForge agrees** — latest release 2025-11-21, max 1.21.1, and the page states it is incompatible with many mods due to deep game modifications and that it is *"not recommended to use with Sinytra Connector."* ([page](https://www.curseforge.com/minecraft/mc-mods/immersive-portals-mod))
- **The NeoForge port is stale**, not archived: [`ImmersivePortalsModForNeo`](https://github.com/iPortalTeam/ImmersivePortalsModForNeo) last push **2025-06-18** — over a year dead. Its [Modrinth listing](https://modrinth.com/project/zf4Szzx2) also caps at 1.21.1, updated 2025-06-18.
- **The community fork is stale too** — "Immersive Portals Continued", Fabric, max 1.21.1, last updated **2025-02-10**.
- **No seamless-portal mod exists for any 26.x on either loader.** A Modrinth search for portal mods on 26.2 returns only cosmetic and nether-portal-tweak projects; zero non-Euclidean portal mods.

**Consequence.** Immersive Portals does not discriminate between the loaders — it is equally dead on both. What it does do is force a choice the map has not yet made:

- pin the world to **MC 1.21.1** (pre-unobfuscation, pre-`dimensions/` layout) and never upgrade, contradicting the standing "survive version upgrades" requirement; **or**
- drop Immersive Portals; **or**
- fork and port it yourself — the archived README explicitly invites forks, but this is a deep-hooks rendering mod with 398 open issues and it needs porting across the unobfuscation boundary.

This should go back to the map as a decision, not be resolved inside a performance ticket.

---

## 3. Server-side performance mods

Status as of 2026-07-31, from Modrinth `updated` fields and GitHub push timestamps. MC **26.3 snapshots** are already live, so 26.2 is the current stable target.

| Mod | Loaders | Max MC | Last update | Status | Touches chunk save/IO? |
|---|---|---|---|---|---|
| **C2ME** (Fabric) | fabric | 26.2 + 26.3-snap | 2026-07-30 | Very active | **Yes — its core purpose** |
| **C2ME** (NeoForge) | neoforge | 26.2 | 2026-07-21 | Active, trails Fabric | Yes |
| **Moonrise** | fabric, neoforge | 26.2 | 2026-06-26 | Active | **Yes — chunk system + saving** |
| **Lithium** | fabric, neoforge, quilt | 26.2 | 2026-07-29 | Very active | **No — removed in 0.19.0** |
| **FerriteCore** | fabric, forge, neoforge, quilt | 26.2 | 2026-03-24 | Maintained | No (heap only) |
| **ScalableLux** | fabric, neoforge | 26.2 | 2026-07-12 | Active | Lighting only, but **writes NBT** |
| **Krypton** | fabric only | 26.2 | 2026-07-14 | Active | No (network + entity tracker) |
| **VMP** | fabric only | 26.2 | 2026-07-02 | Active but **alpha-only** | No |
| **Noisium** | — | 1.21.6 | 2025-06-24 | **DEAD — archived** | n/a |
| **ThreadTweak** | fabric, quilt | 1.21.11 | 2026-02-20 | **Stalled, not on 26.x** | No |

**Only two of these are levers for this workload.** Being stranded on 1.21.x is the tell for abandonment.

- **C2ME** ([C2ME-fabric](https://github.com/RelativityMC/C2ME-fabric), last commit 2026-07-30, dev branch `dev/26.2.0`) is the single highest-leverage mod here — the only one whose stated purpose is chunk generation *and I/O* throughput. Relevant modules: `c2me-rewrites-chunkio`, `c2me-rewrites-chunk-serializer`, `c2me-opts-chunkio`, `c2me-rewrites-chunk-system` (with `async_chunkio/AsyncSerializationManager`). **But see the conflict below before installing it.**
- **[C2ME-neoforge](https://github.com/RelativityMC/C2ME-neoforge)** (last commit 2026-07-21) tracks Fabric upstream with a lag — commits read "Updated Upstream". If C2ME is the critical dependency, **Fabric is the lower-risk loader.** This is the concrete, mod-level version of §1's argument.
- **Moonrise** ([Tuinity/Moonrise](https://github.com/Tuinity/Moonrise)) covers "chunk ticking/loading/generation/**saving**". Its config exposes `ioThreads` (RegionFile I/O threads), `workerThreads`, `autoSaveInterval` (default `5m`) and **`maxAutoSaveChunksPerTick` (default `12`)** — a hard throttle that would need raising for bulk imports ([MoonriseConfig.java @ mc/26.2](https://raw.githubusercontent.com/Tuinity/Moonrise/mc/26.2/src/main/java/ca/spottedleaf/moonrise/common/config/moonrise/MoonriseConfig.java)). It also mutates chunk NBT — see the risk table.
- **Lithium and Moonrise did not merge.** They are separate projects with a compat shim; Moonrise's README says it "will automatically disable conflicting parts of Lithium" and that this "needs to be manually validated for each Moonrise and Lithium release" — a standing risk for a pinned server.
- **Lithium is now nearly irrelevant here.** Its 0.19.0 changelog reads *"Remove incompatible chunk saving optimization"* (dropped for 1.21.9) ([versions](https://api.modrinth.com/v2/project/lithium/version)). It is purely tick-loop/AI/collision now — safe, but not a write-throughput lever, despite Chunky's FAQ still recommending it.
- **FerriteCore is the memory lever**, and it is clean. Per its own [`summary.md`](https://github.com/malte0811/FerriteCore): blockstate neighbor tables (~600 MB), blockstate property storage (~170 MB), blockstate cache dedup (~200 MB), and a `ThreadingDetector`/`PalettedContainer` optimization that **scales with loaded chunks**. Every item is a heap-layout change; nothing writes to disk. Note the `PalettedContainer` item is *"disabled by default, since it seems to cause (very) rare race conditions"* — leave it off under heavy concurrency. (MB figures are benchmarked against 2020-era 1.16 packs; directional only.)
- **Noisium is dead** — [repo archived 2025-11-06](https://github.com/Steveplays28/noisium), and the successor attempt `noisiumchunkmanager` is *also* archived (2026-06-25). This is a genuine loss: its niche was fast blockstate placement into palette storage during worldgen, which is precisely this workload. Nothing verified as replacing it.
- **Skip Krypton, VMP, ThreadTweak.** Krypton is networking and entity tracking. VMP's wins are high-player-count ones and every release is `alpha` ("still in early development and things may break"). ThreadTweak has no 26.x build.
- **Do not install standalone Starlight** — it is vendored into Moonrise and forked into ScalableLux.

### The conflict: Chunky's own FAQ says remove C2ME

This is the most important practical finding in the section, and the two primary sources disagree.

Chunky's [FAQ](https://github.com/pop4959/Chunky/wiki/FAQ) **explicitly names C2ME, Starlight and Dimensional Threading as causing slowdowns or crashes** and says to remove them temporarily during pregeneration. C2ME's own repo, meanwhile, is actively developed against 26.2/26.3 and exists to accelerate exactly this.

Neither source is stale enough to dismiss (Chunky pushed 2026-07-23, C2ME 2026-07-30). Do not resolve this by argument — **benchmark it.** Chunky prints chunks/sec to console, which makes this a cheap A/B: run a fixed radius with C2ME in and out, on the real hardware. Treat "C2ME accelerates pregeneration" as a hypothesis, not a fact. Note that the pregen phase and the ongoing-server phase can use different mod sets, so a win in one does not oblige the other.

### JVM and GC

[Paper's Aikar's Flags page](https://docs.papermc.io/paper/aikars-flags/) (updated 2025-04-19) is the reachable primary source — `-Xms` = `-Xmx`, `+AlwaysPreTouch`, G1 with `MaxGCPauseMillis=200`, `MaxTenuringThreshold=1`, `InitiatingHeapOccupancyPercent=15`. It does not discuss heaps above 12GB and never mentions ZGC.

**Judgment: do not blindly copy Aikar's flags here.** That profile is tuned to suppress *tick-time pause spikes* on player-facing servers, deliberately trading throughput for low pause latency. This workload has few players, is not tick-bound, and cares about allocation throughput — pause latency barely matters. Keep `-Xms=-Xmx` and `AlwaysPreTouch`; benchmark plain G1 with a larger pause target, and Generational ZGC, against the real import job.

*Unverified:* aikar.co returns HTTP 403 to automated fetch, so the widely circulated >12GB flag adjustments could not be confirmed at their primary source. The "Generational ZGC for large heaps" advice appears only in commercial hosting blogs and in no primary source — a hypothesis to benchmark, not guidance.

### On-disk format risk

The ticket asked for anything that would interfere with per-chunk Git tracking. Ranked.

**CHANGES FORMAT — do not install**

- **[LinearReader](https://www.curseforge.com/minecraft/mc-mods/linearreader)** — replaces `.mca` with **Zstd-compressed `.linear`** whole-region files. **This is alive and shipping on MC 26.2 for Fabric, Forge *and* NeoForge** (latest file 2026-07-12), so the trap is live, not historical. Its own page warns: *"LinearReader modifies the way chunk data is saved and makes it more complex. Corruption may occur due to bugs or in unexpected edge cases."* It also discloses AI-assisted authorship, and the [upstream `.linear` spec](https://github.com/xymb-endcrystalme/LinearRegionFileFormatTools) has been stale since 2025-06-23 while the mod ships on top of it. **Hard no.**
- **[paper-zstd](https://github.com/UltraVanilla/paper-zstd)** — Zstd chunks via algorithm id 127. Paper-only and MC 1.20.4, so not applicable; listed so it is not rediscovered as a good idea later.

**CHANGES CHUNK NBT (not the container format) — a real decision**

- **Moonrise** and **ScalableLux** both vendor Starlight, whose `SaveUtil.java` adds `starlight.blocklight_state`, `starlight.skylight_state` and `starlight.light_version` to saved chunks, **removes vanilla `BlockLight`/`SkyLight`** and rewrites its own under the same keys, and forces `isLightOn=false` so vanilla relights rather than trusting the data. ([Moonrise @ mc/26.2](https://raw.githubusercontent.com/Tuinity/Moonrise/mc/26.2/src/main/java/ca/spottedleaf/moonrise/patches/starlight/util/SaveUtil.java), [ScalableLux](https://raw.githubusercontent.com/RelativityMC/ScalableLux/ver/1.21.4/src/main/java/ca/spottedleaf/starlight/common/util/SaveUtil.java))
- **Moonrise has no config option to disable Starlight** — verified against `MoonriseConfig.java`, whose sections are ChunkLoading, ChunkSaving, WorkerPool, BugFixes, TickLoop, with no lighting toggle. You take the NBT change or you do not use Moonrise.
- Impact: additive and degradation-safe, but it produces **per-chunk diff noise uncorrelated with block edits** — light payload churns on chunks whose blocks never changed — and the world stops being byte-comparable to vanilla output. For a project whose whole premise is per-chunk diffing, that is a cost to accept knowingly, not by accident.

**CONFIGURABLE RISK**

- **C2ME is format-safe but flips durability off by default.** `MixinRegionBasedStorage` in `hide_sync_disk_writes_behind_flag` sets `this.dsync = Boolean.parseBoolean(System.getProperty("com.ishland.c2me.chunkio.syncDiskWrites", "false"))` — i.e. **C2ME overrides vanilla's `sync-chunk-writes` to false.** That is the §5 throughput lever taken automatically, with the same trade: a crash mid-import can leave **torn region files**, and in this design a torn write risks becoming a *committed* bad state. Mitigation: run imports with dsync off, then `save-all flush` and verify before each commit.
- **Vanilla itself is the largest latent hazard** — see §6. The `region-file-compression` toggle silently changes every rewritten chunk's bytes, and compression type ≥127 spills chunk data to `c.x.z.mcc` sidecar files. Not a mod, and unavoidable by loader choice.

**SAFE — no on-disk effect**

- **C2ME's serializer and IO rewrites.** Verified by reading the source, not the docs: `C2MEStorageThread` writes through vanilla `RegionBasedStorage`/`RegionFile` via `invokeWriteChunk`; it *reads* the compression format (`ChunkCompressionFormat.getCurrentFormat()`) and never sets it; a code search for `lz4` returns **zero** hits and every `zstd` hit is confined to the OpenCL shader cache, not world data. The "chunk serializer rewrite" is a faster off-heap NBT encoder emitting standard NBT, not a new format, and C2ME has **no compression config at all** across its 10 config classes.
- **Lithium** (tick/AI/collision only), **FerriteCore** (heap only), **Krypton** (networking), **Chunky** (drives vanilla generation, writes nothing custom), **VMP** and **ThreadTweak** (runtime/threading only).

**UNVERIFIABLE — flagged**

- **"Nitori"** — no such repo found via GitHub repo search or web search. Cannot confirm it exists.
- Modrinth's `/v2/search` endpoint returned zero hits for the performance-mod sweep queries, so an exhaustive search for obscure region-format mods was not possible. LinearReader was found via CurseForge. **A long-tail format-changing mod could exist that this did not surface** — re-check before finalizing any mod list.

---

## 4. Pre-generation tooling

**Chunky is the answer, and it is healthy.** [`pop4959/Chunky`](https://github.com/pop4959/Chunky) — last push **2026-07-23**, not archived, 750 stars, only **14 open issues**. Modrinth: **15.6M downloads**, loaders **Bukkit, Fabric, Folia, Forge, NeoForge, Paper, Spigot, Sponge**, game versions through **26.2**, updated **2026-07-23**. ([Modrinth API](https://api.modrinth.com/v2/project/chunky))

Responsiveness is excellent: an issue asking for 26.2 support was [opened and closed the same day](https://github.com/pop4959/Chunky/issues/481) (2026-06-23), a week after MC 26.2 shipped.

Loader parity is real but not simultaneous — as of 2026-07-31, Chunky **1.5.4** ships for NeoForge/Forge (2026-07-23) and **1.5.3** for Fabric (2026-05-04), both covering **26.1–26.2**. ([version list](https://api.modrinth.com/v2/project/chunky/version?game_versions=[%2226.2%22])) Neither loader is disadvantaged here.

**Headless and resumable — yes, both.**

- Chunky is driven from the server console; the wiki's whole workflow is console commands (`chunky radius 5000`, `chunky start`). No GUI, no player required. ([Pregeneration](https://github.com/pop4959/Chunky/wiki/Pregeneration))
- `chunky pause` *"pause[s] current tasks and save[s] progress. These tasks can be resumed via the continue command."* `chunky continue` resumes without data loss. `chunky cancel` is the non-resumable variant. ([Commands](https://github.com/pop4959/Chunky/wiki/Commands))
- **Crucially, resume-across-restart is off by default.** The `continue-on-restart` config option determines whether saved tasks auto-continue when the server restarts; **default `false`**. For an unattended multi-day import this must be turned on. ([Configuration](https://github.com/pop4959/Chunky/wiki/Configuration))
- Progress output includes **chunks per second**, percentage, and ETA, printed to console at `update-interval` seconds (default 1). That is the throughput instrument — measure on the real hardware rather than trusting any published number.

**Throughput tuning, from Chunky's own FAQ** ([FAQ](https://github.com/pop4959/Chunky/wiki/FAQ)):

- *"High single threaded performance is important"* — chunk generation does not parallelize as well as the core count suggests.
- **SSD required**; HDDs *"will not be able to keep up."* This is the I/O-bound half of the workload stated by the tool's own maintainers.
- At least **4GB RAM**, more if crashing; Aikar's flags recommended for GC behavior.
- **Recommends Lithium for Fabric servers.**
- **Explicitly names C2ME, Starlight and Dimensional Threading as causing slowdowns or crashes**, and says to remove them temporarily during pregeneration. This directly contradicts the intuition that C2ME is the obvious pregeneration accelerator — see §3.

**System properties for tuning** ([System Properties](https://github.com/pop4959/Chunky/wiki/System-Properties)), set as `-Dchunky.x=y` before `-jar`:

| Property | Default | Effect |
|---|---|---|
| `chunky.maxWorkingCount` | `50` | max chunks in flight; the main throughput/stability dial |
| `chunky.tickingLoadDuration` | `0` | post-generation ticking (fluid settling) — leave at 0 for raw throughput |
| `chunky.awaitTicketRemoval` | `false` | prevents runaway ticking chunk counts when combined with the above |
| `chunky.updateChunkNbt` | `false` | upgrades chunk data during processing — relevant for version migration |
| `chunky.sampleInterval` | `30` | rate/ETA averaging window only |

**Alternatives.** "Chunk Pregenerator" (TinyModularThings) covers Fabric/Forge/NeoForge/Quilt and is separately maintained, but Chunky's cross-platform reach, issue hygiene and update speed make it the default choice. There is no reason found to prefer an alternative on either loader.

---

## 5. What actually degrades at hundreds of thousands of chunks

The important framing: **pregenerated chunks that are never loaded cost disk, not RAM or startup time.** The degradation is in I/O paths and file counts, and in a handful of specific vanilla behaviors.

**Region file handles.** Region files exist precisely to keep handle counts down — 32x32 = 1,024 chunks per `.mca`, so a 1M-chunk world is roughly 1,000 region files per dimension, not 1M files. ([Region file format](https://minecraft.wiki/w/Region_file_format)) The server caches open region files rather than holding all of them; the well-known cache bound is **256** open region files, and the reason it exists is that *a large world would otherwise exhaust the process handle limit (commonly 1024) and stall or crash the server*. That bound is configurable on Paper (`region-file-cache-size`, default 256) — but Paper is off the table here, so on Fabric/NeoForge you inherit the vanilla cache with no first-party knob. ([PaperMC global configuration](https://docs.papermc.io/paper/reference/global-configuration/), [PaperMC PR #163](https://github.com/PaperMC/Paper/pull/163/files)) *Partly secondary: the 256 figure is documented as Paper's default; vanilla's exact current bound was not verified from Mojang source in 26.x.*

**Save-on-shutdown and autosave lag.** The documented failure mode during heavy pregeneration is that **autosave cannot keep up with the generation rate**, and the server hangs on "Saving chunks." Chunky's issue tracker and related trackers carry multiple instances of this. Practically: bound `maxWorkingCount`, and expect shutdown to take real time proportional to dirty chunks in memory, not to world size on disk.

**Memory.** Pregeneration is inherently memory-churny — chunks cycle through the heap rapidly, which Chunky's FAQ describes as normal. But there is a genuine vanilla leak in the neighborhood: [Chunky #128, "Memory Leak caused by POIs"](https://github.com/pop4959/Chunky/issues/128), attributed to Minecraft itself rather than Chunky, with a [third-party fix mod](https://github.com/Juloos/MCMod.GenMemoryLeakFix) written specifically because the leak *"is exposed in Chunky among other things."* Verify whether this persists in 26.x before a long unattended run.

**The single biggest write-throughput lever is a vanilla setting, not a mod:**

> `sync-chunk-writes` — boolean, **default `true`** — *"Whether to enable synchronous chunk writes. This prevents data loss and corruption after a crash."* ([server.properties](https://minecraft.wiki/w/Server.properties))

Since 1.16, region files are opened in synchronous mode to prevent corruption after a crash ([Anvil file format history](https://minecraft.wiki/w/Anvil_file_format)). For a bulk-import workload this is the dominant cost: every chunk write is durability-fenced. Setting `sync-chunk-writes=false` during import trades crash-safety for throughput — an acceptable trade **specifically because** this project keeps the world in Git, so a crashed import is recoverable by reverting rather than by fsync. Turn it back on for normal operation. This lever is loader-independent and likely worth more than any performance mod.

Note that **C2ME pulls this lever for you whether or not you ask** — it defaults `dsync` to false, overriding `sync-chunk-writes` (§3). If you install C2ME, you have already taken this trade; make it a decision rather than a side effect.

---

## 6. What 26.x changed on-disk

Flagged hard, because it touches the Git representation directly.

**The save layout moved in 26.1, one way.** As of 26.1 snapshot 6, Overworld data moved from the save root into `dimensions/minecraft/overworld/` (including `region/`, `entities/`, `poi/`); the Nether moved from `DIM-1` to `dimensions/minecraft/the_nether`; the End from `DIM1` to `dimensions/minecraft/the_end`. Mojang forced a backup on first load of the snapshot cycle and stated that **after upgrading you cannot load the world in an older version at all.** ([Minecraft 26.1 Snapshot 6](https://www.minecraft.net/en-us/article/minecraft-26-1-snapshot-6), [Java Edition level format](https://minecraft.wiki/w/Java_Edition_level_format)) Fabric's release post underlines it: *"we recommend all players make backups of their worlds, especially due to the major changes to world storage in this version."* ([fabricmc.net](https://fabricmc.net/2026/03/14/261.html))

Git consequences: a version upgrade produces a **whole-tree path rename** of every chunk file. Git handles renames, but a commit that moves a million paths is not free, and any per-chunk tooling that hardcodes `region/` or `DIM-1` breaks. Plan the upgrade as a deliberate, single, well-labeled commit.

**`level.dat` got less monolithic — this is good news.** Shared world state is now split across `data/minecraft/game_rules.dat`, `scoreboard.dat`, `weather.dat`, `world_gen_settings.dat`, `raids.dat`, `custom_boss_events.dat`. ([level format](https://minecraft.wiki/w/Java_Edition_level_format)) Less unrelated churn in one binary blob per commit.

**No evidence of an Anvil format overhaul in 26.2.** The [26.2 wiki page](https://minecraft.wiki/w/Java_Edition_26.2) lists worldgen, rendering (Vulkan), datapack format 107.1 and management-protocol changes, and notes only that *"upgrading certain worlds from before 26.1 can now be faster"* — no region-file or compression change. Secondary blog posts claiming Mojang *"fundamentally redesigned how block states, light maps, entity payloads, and chunk data are compressed and written to disk"* in 26.x could **not** be corroborated against any primary source and should be treated as SEO noise until proven otherwise.

**Vanilla facts that constrain per-chunk Git tracking** ([Region file format](https://minecraft.wiki/w/Region_file_format)):

- One `.mca` holds 32x32 = 1,024 chunks over a 512x512 block area. Chunk-level granularity is *not* file-level granularity in vanilla — a single chunk edit rewrites bytes inside a shared 1,024-chunk file.
- Header is two 4KiB sectors: a location table (offset + length in 4KiB sectors, capping an inline chunk at 1MiB) and a **timestamp table**. That timestamp table is a churn source: touching one chunk dirties a shared header.
- Sectors are 4KiB. When a chunk grows and no contiguous free run fits, data is appended at end-of-file — meaning **an edit to one chunk can relocate sectors and change bytes attributable to unrelated chunks**. Byte-identical re-saves of an unchanged region are not something to assume.
- Per-chunk compression is a type byte: GZip (1), Zlib (2, the default), Uncompressed (3), **LZ4 (4)**. Adding 128 externalizes the chunk to `c.x.z.mcc`.

**And a vanilla setting that changes on-disk bytes:**

> `region-file-compression` — `deflate` (default) | `lz4` | `none`. *"Chunks are not automatically recompressed when changed."* ([server.properties](https://minecraft.wiki/w/Server.properties))

Two things follow. First, changing it does not rewrite the world — it applies gradually as chunks are re-saved, so a world can end up with **mixed compression across chunks**, which is a diff-stability hazard for anything hashing region bytes. Second, `none` plus filesystem-level compression is a legitimate configuration, and for a Git-tracked world *uncompressed chunk payloads would diff and delta far better than compressed ones*. That is worth prototyping under issue #1 — it is arguably the single highest-leverage vanilla knob for the version-control half of the map. It is loader-independent.

---

## 7. Hybrid loaders (Bukkit API on a mod loader): the trap they appear to be

Already excluded by the map's standing constraints, but confirmed on the evidence:

- **Mohist** is now [`Teneted/Tenet`](https://github.com/MohistMC/Mohist) ("formerly Thermos/Cauldron/MCPC+") — last push **2026-01-16**, **341 open issues**, still Forge-based and years behind current Minecraft.
- **Arclight** ([`IzzelAliz/Arclight`](https://github.com/IzzelAliz/Arclight)) — last push **2026-05-09**, **432 open issues**, and its own description still reads *"A Bukkit(1.20/1.21) server implementation"* — i.e. targeting 1.21 while Minecraft is on 26.2.
- **Banner** (Bukkit API on Fabric) is described by trackers as compiling and running but with poor plugin compatibility.

The generic problem, and it is decisive: bugs occur on hybrids that would not occur on a normal server, so **plugin developers routinely refuse support when a hybrid is in use, and mod developers frequently do the same.** ([Madeline Miller, "Should you use a hybrid Minecraft server?"](https://madelinemiller.dev/blog/minecraft-hybrid-servers/) — secondary, but the maintenance and version-lag evidence above is primary and points the same way.)

For this project the calculus is worse than usual: hybrids are the *slowest* software in the ecosystem to reach a new Minecraft version, and "surviving Minecraft version upgrades" is a first-class requirement. **A trap. Stay out.**

---

## 8. Recommendation

**Fabric**, for four reasons, in order of weight:

1. **Upgrade survival.** Fabric shipped 26.2 support the day before Minecraft 26.2 released; NeoForge is six weeks past release with 41 beta builds and no stable line, and published no announcement for the drop. Fabric Loader's version-agnostic architecture means each drop is a Fabric API update rather than a full loader port. Against a first-class "survive version upgrades" requirement this is the deciding factor.
2. **Ecosystem depth where it counts.** On MC 26.2, Modrinth lists ~8,300 Fabric mods vs ~4,400 NeoForge (~1.9x), and for `server_side: required` mods specifically ~4,560 vs ~2,800 (~1.6x).
3. **C2ME — the one real chunk-write lever — is Fabric-first.** `C2ME-neoforge` is a downstream port whose commits read "Updated Upstream" and which trailed Fabric by nine days at time of writing. If the critical performance dependency is C2ME, the loader it is developed on is the lower-risk host. Krypton and VMP are Fabric-only too, though neither matters here.
4. **Nothing on the tooling side prefers NeoForge.** Chunky ships equally for both. Immersive Portals is dead on both. FerriteCore, Lithium, Moonrise and ScalableLux are all cross-loader.

**Candidate stack:** Fabric + **FerriteCore** (memory, format-safe) + **Chunky** (pregen driver), with **C2ME** adopted only if it wins the §3 benchmark, and **Moonrise** adopted only if its chunk-saving throughput is judged worth permanently adding Starlight tags to every chunk. Skip Lithium (no longer touches the write path), Krypton, VMP and ThreadTweak.

**The honest counterargument**, and it is real: **Sinytra Connector runs Fabric mods on NeoForge**, not the reverse — so a NeoForge host is the one that can reach the union of both ecosystems. It is alive ([repo](https://github.com/Sinytra/Connector) pushed 2026-07-30, 743 stars) but **299 open issues**, still a `3.0.0-beta.5+26.1.2` prerelease targeting **26.1 not 26.2**, and Modrinth shows its max *stable* game version as 1.21.1. It also cannot rescue Immersive Portals — IP's own CurseForge page says not to use them together. A beta compatibility layer one Minecraft drop behind is not a foundation for a "survive upgrades" requirement. It does not overturn the recommendation, but if the mod list later comes to depend on NeoForge-exclusive mods, this is the door back.

**Loader-independent actions that matter more than the loader choice:**

- Set `sync-chunk-writes=false` for bulk import runs; restore it afterwards. Likely the largest single write-throughput win available.
- Set Chunky's `continue-on-restart=true` before any multi-day unattended import.
- Prototype `region-file-compression=none` for the Git-tracked world (§6) — potentially the highest-leverage knob for the version-control half of the map, and it must be chosen *before* bulk import, since chunks are never retroactively recompressed.
- Benchmark C2ME in/out on real hardware before trusting either primary source (§3).
- Take the Immersive Portals question back to the map (§2).
- Treat `.mca` byte-diffing as unproven. Between vanilla sector reshuffling, the timestamp table, the compression toggle, and Starlight's NBT additions, the Git layer will very likely need to **canonicalize chunks to decompressed NBT before diffing** rather than hash region bytes. That is an issue #1 question, but this research pushes hard toward it.

---

## Open questions this research could not close

- **Whether C2ME helps or hurts Chunky pregeneration.** Two current primary sources flatly contradict each other (§3). Only a benchmark settles it.
- **When NeoForge 26.2 goes stable.** No published promotion policy or roadmap found.
- **Whether the vanilla (non-Paper) region file cache bound is still 256 in 26.x.** The figure is documented as Paper's default; Mojang's current value was not verified from source.
- **Whether the POI memory leak still reproduces in 26.x.** The report and its fix mod predate the 26 series.
- **Whether re-saving an unchanged region produces byte-identical output.** The sector-relocation and timestamp-table behavior in §6 says probably not in general; this needs a prototype under issue #1, and the answer determines whether `.mca` files can be tracked directly at all.
- **Fabric vs NeoForge dedicated-server API ergonomics.** No primary-source comparison exists. The widely repeated claims (Fabric lighter, NeoForge better for content mods) appear only in hosting-provider blogs and are explicitly *not* relied on above.
