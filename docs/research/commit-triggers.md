# Commit-trigger mechanisms for a live world directory

Research for [issue #9](https://github.com/wScottSh/zelda-in-minecraft/issues/9). Investigated 2026-07-31.

**Question**: how does world state get out of a running server and into Git safely, without stalling the server or capturing a half-written region file — and what tooling exists to read/write Anvil outside the game?

Sources are primary where one exists: `minecraft.wiki` (the de facto spec for the on-disk formats and command semantics), decompiled vanilla source for the write path, the actual API source of the mod loaders, kernel/OpenZFS/LVM man pages, and the repos of the Anvil libraries themselves.

**Trust note**: vanilla Minecraft has no published source. Claims about `RegionFile`, `RconClient` and `DedicatedServer` below are cited to a public decompilation ([Yeet-Masta/MCP-1.21](https://github.com/Yeet-Masta/MCP-1.21)) — the closest thing to the source that owns the behavior, but a mirror, not a Mojang artifact. Every such claim is marked *(decompiled)*.

---

## 0. The format facts that constrain everything

From [Region file format](https://minecraft.wiki/w/Region_file_format):

- A region file is **8 KiB of header** — sector 0 is a 1024-entry offset table, sector 1 is a 1024-entry timestamp table — followed by 4 KiB sectors of chunk payloads. Chunk `(x,z)` indexes at `i = x + 32z`.
- Each chunk payload is a 4-byte big-endian length, a 1-byte compression type, then the compressed NBT. "Minecraft always pads the last chunk's data to be a multiple-of-4096B in length."
- Compression IDs: 1 = GZip, 2 = Zlib, 3 = uncompressed, **4 = LZ4 (since 24w04a)**, 127 = custom namespaced (since 24w05a).
- Max in-region chunk size is 256 sectors (1 MiB). Beyond that, "if the value of compression scheme increases by 128, the compressed data is saved in a file called `c.x.z.mcc`" — an **external chunk file that lives beside the region file**. A naive copier that only takes `.mca` silently loses these.
- Sector allocation on write: "the code will look for this number of sequential sectors that are free. If it fails to find this, the chunk will be appended to the end of the file."

Two consequences that recur throughout this document:

1. **One `.mca` = 1024 chunks.** File-level change detection (mtime, inotify, `git status`) can only ever tell you *a region changed*, never *which chunk*. That is a 1024× amplification against the map's per-chunk cherry-pick requirement ([issue #1](https://github.com/wScottSh/zelda-in-minecraft/issues/1)).
2. **Sector placement is history-dependent, not content-dependent.** The allocator's output depends on the free-sector map at write time, which depends on the file's entire prior history. Two servers that generate identical chunks in a different order produce different bytes. This is the root cause of the byte-exactness problem in §7.

And from [Chunk format](https://minecraft.wiki/w/Chunk_format): every chunk carries `LastUpdate`, "tick when the chunk was last saved", and `InhabitedTime`. `LastUpdate` **changes on every save whether or not the chunk's content changed**. Any change detector working on raw bytes or raw NBT will see every re-saved chunk as dirty. De-noising requires comparing the chunk with those fields excluded.

---

## 1. Reading the live world directory

### Is a region-file write atomic?

No. The write is a multi-step, non-atomic sequence. From the vanilla `RegionFile.write()` path *(decompiled, [RegionFile.java](https://github.com/Yeet-Masta/MCP-1.21/blob/main/src/main/java/net/minecraft/world/level/chunk/storage/RegionFile.java))*, the order is:

1. allocate sectors — `this.usedSectors.allocate(j1)`
2. write the chunk payload — `this.file.write(byteBuffer, (long)(sector * 4096))`
3. update the in-memory offset and timestamp tables — `this.offsets.put(...)`, `this.timestamps.put(...)`
4. write the 8 KiB header — `this.writeHeader()`
5. run the commit op (e.g. atomically moving a `.mcc` temp file into place)

The **payload-before-header** order is deliberate and is what makes concurrent reading survivable at all: a reader that grabs the old header reads the old payload, which is still intact. A reader that grabs the new header reads the new payload, already written. But three windows remain open:

- **Header tearing.** Step 4 writes 8 KiB. There is no guarantee a concurrent reader's `read()` of the header interleaves cleanly with it. A copier can capture a header where some entries are new and some are old — internally inconsistent, and it will not detect this.
- **Sector reuse.** `allocate()` draws from the free-sector map, which includes sectors just freed by *this same chunk's previous, larger* payload. A reader holding a stale offset can be reading sectors that step 2 is concurrently overwriting. This is a genuine torn read.
- **`.mcc` skew.** The external file move (step 5) happens *after* the header write, so there is a window where the header says "external" and the `.mcc` is not yet in place at its final name.

### `sync-chunk-writes`

[server.properties](https://minecraft.wiki/w/Server.properties): `sync-chunk-writes`, boolean, **default `true`** — "Whether to enable synchronous chunk writes. This prevents data loss and corruption after a crash."

Mechanically *(decompiled, `RegionFile` constructor)* this selects the file channel open mode:

```java
if (sync) {
    this.file = FileChannel.open(path, CREATE, READ, WRITE, StandardOpenOption.DSYNC);
} else {
    this.file = FileChannel.open(path, CREATE, READ, WRITE);
}
```

`DSYNC` forces each write to storage before returning. **This is a durability guarantee, not an atomicity guarantee.** It closes the *crash* window and the *filesystem-snapshot* window (§4), but does nothing about a concurrent reader on the same host, which reads the page cache and therefore already sees writes in issue order. `DSYNC` also makes chunk writes markedly more expensive — relevant given a pregeneration workload writing millions of chunks. `region-file-compression` (default `deflate`, also `lz4` or `none`) is the other knob on that path.

`close()` ends with `padToFullSector()` in a `try` and `this.file.force(true)` in the `finally` *(decompiled)* — so a cleanly-closed region file is both padded and durable. A region file belonging to a *currently loaded* region has had neither applied since it was opened.

### `level.dat`

Written via a `level.dat` / `level.dat_old` rotation. Copying a world while this rotation is mid-flight is the classic way to get a world with no valid level data. Not verified against source in this pass — flagged in §8.

### `save-off` / `save-all` / `save-all flush`

Quoting [Commands/save-all](https://minecraft.wiki/w/Commands/save-all) and siblings:

| Command | Wiki text |
|---|---|
| `save-all` | "Saves the server to the data storage device." Player data saves immediately; chunks are *marked* for gradual saving. |
| `save-all flush` | "All the players and chunks are saved to the data storage device immediately, **freezing the server for a short time**." |
| `save-off` | "Disables the server writing to the level files (**except player, advancement, stat files**), in order to copy them for backup." |
| `save-on` | "Enables the server writing to the level files." Only succeeds if writing was previously disabled. |

Three things matter here:

- Plain `save-all` is **not** a barrier. It schedules. Only `save-all flush` is a barrier, and it does so by stalling the tick loop.
- `save-off` is explicitly scoped to *level* files. Player, advancement and stat files keep writing. So `save-off` does not freeze the world directory, only the part of it you care about.
- `save-off` is a loaded gun: while it is in effect, everything the server would have written accumulates in memory and is lost if the process dies. Bounding the window is a hard requirement.

The safe sequence for a live read is therefore: `save-all flush` → `save-off` → copy or snapshot → `save-on`. Note that `save-off` after the flush is what keeps the directory quiescent for the duration of the copy; the flush alone only guarantees a consistent *instant*.

### Driving it from RCON

Yes, and it is genuinely synchronous. From [server.properties](https://minecraft.wiki/w/Server.properties): `enable-rcon` (default false), `rcon.port` (25575), `rcon.password` (must not be blank), `broadcast-rcon-to-ops`. [RCON](https://minecraft.wiki/w/RCON) documents packet types 3 (login), 2 (command), 0 (response).

*(decompiled)* `RconClient` calls `this.sendCmdResponse(id, this.serverInterface.runCommand(s))`, and `DedicatedServer.runCommand` is:

```java
public String runCommand(String cmd) {
    this.rconConsoleSource.prepareForCommand();
    this.executeBlocking(() -> this.getCommands().performPrefixedCommand(
        this.rconConsoleSource.createCommandSourceStack(), cmd));
    return this.rconConsoleSource.getCommandResponse();
}
```

`executeBlocking` runs the command **on the main server thread and blocks the RCON thread until it completes**. So an RCON `save-all flush` returns only when the flush is done — exactly the barrier semantics an automated committer needs.

Two caveats:

- **Response framing.** `sendCmdResponse` chops the response into 4096-byte packets in a `do/while` loop *(decompiled)*, and the wiki notes "there's no simple way to know when the last response packet has been received." Standard mitigation is a sentinel command after the real one. For `save-all flush` the response is short, so this is a client-library correctness detail rather than a live risk.
- **Timeouts.** The RCON thread blocks for the entire flush. On a world of this size that may exceed a naive client's socket timeout — the client must be configured with a long or absent read timeout, or it will disconnect mid-flush and the caller will not know whether the flush completed.

### Determining which chunks changed

Two options, and they differ by three orders of magnitude:

- **Naive**: `stat()` every file in the world tree. At millions of chunks / thousands of region files this is expensive but survivable at the *region* level; it is useless at the chunk level.
- **The region timestamp table.** This is the good answer and it is already in the format. Sector 1 of every region file is 1024 per-chunk save timestamps. One 8 KiB read per region gives you per-chunk change detection for 1024 chunks.

This is not theoretical — **BlueMap does exactly this**. Its `ChunkConsumer` interface exposes:

```java
default boolean filter(int chunkX, int chunkZ, int lastModified) { return true; }
```

([ChunkConsumer.java](https://github.com/BlueMap-Minecraft/BlueMap/blob/master/core/src/main/java/de/bluecolored/bluemap/core/world/ChunkConsumer.java)) and `MCARegion` reads `byte[] header = new byte[1024 * 8]`, extracts the timestamp at `xzChunk * 4 + 4096`, and calls `consumer.filter(chunkX, chunkZ, timestamp)` before deciding to load the chunk at all ([MCARegion.java](https://github.com/BlueMap-Minecraft/BlueMap/blob/master/core/src/main/java/de/bluecolored/bluemap/core/world/mca/region/MCARegion.java)). BlueMap's problem — "which chunks changed since I last rendered" — is structurally identical to "which chunks changed since I last committed", and it solves it with the timestamp table, not with mtimes and not with a mod hook.

Caveat: the timestamp records *when saved*, not *whether changed*. Idle re-saves bump it. It is a cheap **superset** filter — it narrows millions of chunks to thousands, and content comparison does the rest.

### How it fails

Silently. A torn header or a reused-sector read produces a region file that is structurally plausible and passes most validators, with one chunk's worth of garbage in it. You find out when someone loads that chunk months later. **Any live-read pipeline needs a validation gate before commit** (see `region-fixer` in §7).

---

## 2. Export on clean shutdown

`/stop` "Stops a server. Saves all changes to disk, then shuts down the server. Additionally, all players are kicked out of the server." ([Commands/stop](https://minecraft.wiki/w/Commands/stop)).

- **Consistency**: total. Every region file is closed, which means `padToFullSector()` and `force(true)` have run *(decompiled)*, `.mcc` moves are committed, `level.dat` rotation is settled, and nothing is writing. This is the only mechanism with a *guarantee* rather than a mitigation.
- **Performance impact**: 100% — the server is down for the whole window.
- **Change detection**: the same region timestamp table works, and works better, because nothing is racing you.
- **Failure mode**: benign and loud. If it fails you know, and the world is unchanged.
- **Duration**: scales with loaded chunks, not with total world size — the shutdown save flushes what is resident, not what is on disk. No primary source quantifies this; see §8.

This is the correct fallback and the correct baseline to validate every other mechanism against: whatever a live mechanism produces should be byte-identical to what a shutdown export produces from the same state.

---

## 3. A server-side mod hooking chunk-save events

The map already requires a mod loader, so this costs no new architectural commitment. The two loaders differ sharply here.

### Fabric: no save hook

`ServerChunkEvents` ([source, 1.21.4](https://github.com/FabricMC/fabric/blob/1.21.4/fabric-lifecycle-events-v1/src/main/java/net/fabricmc/fabric/api/event/lifecycle/v1/ServerChunkEvents.java), [javadoc](https://maven.fabricmc.net/docs/fabric-api-0.110.5+1.21.4/net/fabricmc/fabric/api/event/lifecycle/v1/ServerChunkEvents.html)) exposes exactly three events:

```java
Event<ServerChunkEvents.Load>     CHUNK_LOAD;      // void onChunkLoad(ServerWorld, WorldChunk)
Event<ServerChunkEvents.Generate> CHUNK_GENERATE;  // void onChunkGenerate(ServerWorld, WorldChunk)
Event<ServerChunkEvents.Unload>   CHUNK_UNLOAD;    // void onChunkUnload(ServerWorld, WorldChunk)
```

**There is no `CHUNK_SAVE`.** Unload is a poor proxy: chunks are saved without being unloaded (autosave, `save-all`), and unload ordering relative to the actual write is not guaranteed. On Fabric this approach requires a raw Mixin.

### NeoForge: a first-class save hook exists

`ChunkDataEvent` ([source, 1.21.x](https://github.com/neoforged/NeoForge/blob/1.21.x/src/main/java/net/neoforged/neoforge/event/level/ChunkDataEvent.java)) — "fired when a chunk is about to be loaded from disk or saved to disk":

```java
public abstract class ChunkDataEvent extends ChunkEvent<ChunkAccess> {
    public SerializableChunkData getData();   // the serialized chunk data
    public static class Load extends ChunkDataEvent { ... }
    public static class Save extends ChunkDataEvent {
        public Save(ChunkAccess chunk, LevelAccessor world, SerializableChunkData data);
    }
}
```

`Save`'s javadoc is the load-bearing text: fired *"after the chunk has been serialized to the provided `SerializableChunkData` **which is about to be handed off to a background thread to be written to disk**"*, **on the main server thread**, not cancellable.

This is precisely the notification wanted: chunk identity plus the exact serialized payload, delivered at the moment of the write. No scanning, no mtime, no 1024× region amplification — the mod is *told*, per chunk.

Known wart: [NeoForge#127](https://github.com/neoforged/NeoForge/issues/127) reported the lifecycle ordering as `ChunkEvent.Load → ChunkDataEvent.Load → ChunkEvent.Unload → ChunkDataEvent.Save`, i.e. unload fires before save. Closed via PR #1778 — verify the current ordering against the target version before relying on it.

### The vanilla path and where the threads are

The javadoc above states the shape directly: **serialization happens on the main server thread; the byte-writing happens on a background thread.** That matches the known `ChunkMap` → `SerializableChunkData` → `IOWorker` → `RegionFileStorage.write` chain (the class is `SerializableChunkData` in 1.21.x, having previously been `ChunkSerializer` — this rename is itself evidence of the churn discussed below).

For a Fabric implementation, the equivalent Mixin target is that same handoff: inject after serialization in `ChunkMap`/`ChunkSerializer`, or at `RegionFileStorage#write` if you want the post-write signal instead.

### What happens when the exporter falls behind

This is the mechanism's central risk, and it is sharp:

- The event fires **on the tick thread**. Any synchronous work in the handler — hashing, compressing, writing a file, touching Git — is added directly to tick time. Under a pregeneration workload writing millions of chunks, even sub-millisecond handler work is fatal to tick rate.
- So the handler must do nothing but enqueue. Which moves the problem: **the queue grows unbounded**. `SerializableChunkData` objects are not small; a bulk import that outruns the exporter by even a few percent produces heap exhaustion, not backpressure. Vanilla's own `IOWorker` queue has no documented bound either (unverified — §8).
- Applying backpressure by blocking the handler *works*, and its effect is to throttle world generation to the speed of the exporter. That may be acceptable, but it is a deliberate design decision, not a fallback — and it must be chosen explicitly, because the alternative is an OOM under exactly the workload the map is built for.
- `sync-chunk-writes=true` (the default) already makes the write path slower; the exporter competes with it for IO.

### Surviving version upgrades

Issue #1 makes surviving Minecraft upgrades a first-class requirement, and this is where the mod approach is weakest relative to reading files.

- **NeoForge's `ChunkDataEvent.Save` is public API** and moves at NeoForge's pace, which is far more forgiving than raw Mixin. But its payload type is `SerializableChunkData` — a vanilla class that was recently renamed from `ChunkSerializer`. The event survives version bumps; the *shape of what it hands you* does not necessarily.
- **A Fabric Mixin into `ChunkMap`/`ChunkSerializer` breaks on essentially every major version**, silently or loudly, and the rename above is a concrete instance.
- By contrast, **the region file format itself has been stable since 2012** and is versioned in-band by `DataVersion`. Anything that reads region files off disk inherits that stability.

That asymmetry is the real argument against making the mod the *primary* mechanism.

### Prior art

- **BlueMap** ([repo](https://github.com/BlueMap-Minecraft/BlueMap), active as of 2026-07-29) — solves the identical "which chunks changed" problem and deliberately reads region timestamp tables from disk rather than hooking events (§1). Worth weighing: the most mature project facing this exact problem chose the file-reading approach, and it works across loaders and versions as a result.
- **squaremap** ([repo](https://github.com/jpenilla/squaremap), active 2026-07-30) — same problem space; no `ChunkDataEvent`/`ServerChunkEvents` usage found by code search.
- **Chunky** ([repo](https://github.com/pop4959/Chunky), active 2026-07-23) — the standard pregenerator, i.e. the thing that will be producing the bulk-write workload the exporter must survive.

---

## 4. Filesystem-level snapshots

The critical distinction: filesystem snapshots give **crash consistency**, not **application consistency**. They capture whatever was on disk. A region file that was mid-write is captured mid-write. The snapshot is atomic; the *application state inside it* is not.

[`zfs-snapshot(8)`](https://openzfs.github.io/openzfs-docs/man/master/8/zfs-snapshot.8.html) is explicit and is the strongest guarantee available:

> "Snapshots are created atomically. That is, a snapshot is a consistent image of a dataset at a specific point in time; it includes all modifications to the dataset made by system calls that have successfully completed before that point in time."
>
> "Recursive snapshots created through the `-r` option are all created at the same time."

Note what that says: *system calls that have successfully completed*. The server's `file.write()` for step 2 having completed does not mean step 4's header write has. So the snapshot faithfully preserves a half-finished multi-step write.

- **LVM** ([`lvcreate(8)`](https://man7.org/linux/man-pages/man8/lvcreate.8.html)) — `-s` creates "a 'frozen image' of an origin LV... can be used, e.g. for backups, while the origin LV continues to be used." COW space "should depend upon the amount of writes that are expected; often 20% of the origin LV is enough", and if it runs low it must be extended (`lvextend`, or `--monitor` to autoextend) **or the snapshot becomes unusable**. Under a bulk-import workload writing millions of chunks, 20% is a wild underestimate — this is a real failure mode, not a footnote.
- **Btrfs** — equivalent COW subvolume snapshots, same crash-consistency semantics.
- **`cp --reflink=auto`** — a cheap COW copy on supporting filesystems, but it is a *sequence* of per-file copies, not an atomic point-in-time image. Files copied early and late reflect different instants. Not a substitute for a snapshot.

**The composition that actually works:**

```
RCON: save-all flush     # barrier — everything reaches the OS
RCON: save-off           # level files quiescent
sync                     # (belt and braces; DSYNC already covers the region files)
zfs snapshot -r tank/world@commit-<n>
RCON: save-on            # window closes — milliseconds, not minutes
```

`save-off` makes the on-disk state application-consistent; the snapshot then captures it atomically; `save-on` is issued immediately, so the server stalls only for the flush plus a snapshot creation (sub-second on ZFS/LVM/btrfs). Git work then happens against the snapshot at leisure, with zero further impact on the server. **This is the mechanism that decouples "how long the server is stalled" from "how long the commit takes."**

- **Consistency**: application-consistent, given the `save-off` bracket. Crash-consistent only, without it.
- **Performance impact**: bounded by `save-all flush`, which is the same cost every mechanism in §1 pays. The snapshot itself is O(1)-ish.
- **Change detection**: unchanged — region timestamp tables, read from the snapshot. Additionally, `zfs diff` between consecutive snapshots enumerates changed *files* for free, which prunes the region set before you even open a header. (Region granularity only, per §0.)
- **Failure modes**: snapshots accumulate and consume space at the rate the world churns — a pregeneration run rewriting millions of chunks makes them expensive fast, and they must be pruned on a schedule. LVM snapshots specifically go *invalid* when COW space is exhausted. Requires a filesystem that supports it, which is a host-provisioning constraint.

---

## 5. Side-by-side

| | Consistency | Server impact | Which chunks changed | Fails by |
|---|---|---|---|---|
| **Live read, naked** | None. Torn headers, reused sectors, `.mcc` skew | Zero | mtime scan / region timestamp table | **Silent corruption** |
| **`flush` + `save-off` + copy** | Application-consistent | Stall for the whole copy | Region timestamp table | Data loss if server dies during `save-off` |
| **Clean shutdown export** | Total, guaranteed | 100% for the window | Region timestamp table | Loudly, harmlessly |
| **Mod chunk-save hook** | Per-chunk, exact; needs its own commit protocol | Tick-thread work + heap pressure | **Told, per chunk** — no scanning | OOM / tick stall under bulk import; breaks on version upgrade |
| **`flush` + `save-off` + FS snapshot** | Application-consistent | Stall for flush + snapshot only (sub-second) | Region timestamp table; `zfs diff` prunes further | Snapshot space exhaustion; needs ZFS/btrfs/LVM |

---

## 6. Recommendation

**Filesystem snapshot bracketed by `save-all flush` / `save-off` / `save-on`, driven over RCON.** It is the only mechanism that gets a real consistency guarantee while bounding the server stall to a sub-second window, and it decouples commit duration from downtime entirely.

**Clean-shutdown export is the correctness oracle** — cheap to run occasionally, and any live mechanism should reproduce it byte-for-byte.

The **NeoForge `ChunkDataEvent.Save` hook is a genuine and unique capability** — it is the only way to learn *which chunk* changed without inference — but it should be treated as an **optimization layered on top**, not the commit mechanism itself: a dirty-chunk index that narrows what the snapshot pipeline has to examine, with the snapshot remaining the source of truth. That keeps the version-fragile component off the correctness path.

---

## 7. Tooling for reading/writing Anvil outside the game

All dates verified via the GitHub API on **2026-07-31** (`pushed_at`).

| Library | Lang | License | Last push | MC versions | R/W | Byte-exact round-trip? |
|---|---|---|---|---|---|---|
| [Querz/NBT](https://github.com/Querz/NBT) | Java | MIT | 2025-10-27 | — | **R/W** — "a tool to read, change and write MCA files" | Not claimed |
| [Querz/mcaselector](https://github.com/Querz/mcaselector) | Java | MIT | **2026-07-18** | 1.2.1 – 1.21.11 + 26.1/26.2 snapshots, DataVersion 4902+ | **R/W** | Not claimed |
| [Minestom/Hephaistos](https://github.com/Minestom/Hephaistos) | Kotlin | MIT | 2023-08-21 | — | R/W | **ARCHIVED — do not use** |
| [matcool/anvil-parser](https://github.com/matcool/anvil-parser) | Python | MIT | 2024-07-21 | — | R/W | **ARCHIVED** |
| [twoolie/NBT](https://github.com/twoolie/NBT) | Python | MIT | 2024-08-20 | — | R/W | Stale (~2y) |
| [Amulet-Team/Amulet-Core](https://github.com/Amulet-Team/Amulet-Core) | C++/Py | NOASSERTION | **2026-07-27** | broad | R/W | Semantic, not byte-exact |
| [Amulet-Team/Amulet-NBT](https://github.com/Amulet-Team/Amulet-NBT) | Python | NOASSERTION | **2026-07-10** | n/a (NBT only) | R/W | — |
| [Amulet-Map-Editor](https://github.com/Amulet-Team/Amulet-Map-Editor) | Python | NOASSERTION | **2026-07-31** | broad | R/W | GUI over Amulet-Core |
| [owengage/fastnbt](https://github.com/owengage/fastnbt) (`fastanvil`) | Rust | MIT | **2026-07-11** | ≥1.13 ("flaky" 1.12) | R/W (see below) | **Explicitly not** |
| [Tnze/go-mc](https://github.com/Tnze/go-mc) | Go | MIT | 2025-10-13 | — | R/W (`save`/`region`) | Not claimed |
| [minecraft-dotnet/Substrate](https://github.com/minecraft-dotnet/Substrate) | C# | MIT | 2025-01-28 | legacy-era | R/W | Stale; predates modern chunk format |
| [prismarine-provider-anvil](https://github.com/PrismarineJS/prismarine-provider-anvil) | JS | — | 2026-04-01 | 1.8 – 1.21 | **R/W**, incl. `saveRaw`/`loadRaw` | Not claimed |
| [prismarine-nbt](https://github.com/PrismarineJS/prismarine-nbt) | JS | — | **2026-07-28** | n/a (NBT only) | R/W | — |
| [Minecraft-Region-Fixer](https://github.com/Fenixin/Minecraft-Region-Fixer) | Python | GPL-3.0 | 2026-03-22 | — | **Validator/repair** | n/a — *use as the commit gate* |
| [HiveGamesOSS/Chunker](https://github.com/HiveGamesOSS/Chunker) | Java | MIT | **2026-07-05** | Java 1.8.8–1.21.11, Bedrock 1.12–1.26.30 | Converter (GUI + CLI, embeddable) | **Explicitly lossy** |

**Live and worth using**: mcaselector (best MC-version currency of any of them, and its [CLI mode](https://github.com/Querz/mcaselector/wiki/CLI-Mode) does headless export/import/delete/NBT-change/cache-generation — directly usable as pipeline plumbing), Amulet-Core, fastanvil, prismarine, region-fixer.
**Dead**: Hephaistos and anvil-parser are both **archived**. Substrate and twoolie/NBT are stale enough to be liabilities.
**Not what it sounds like**: Chunker is Mojang-funded but is a Java↔Bedrock *converter*; it explicitly lists unsupported features (entities other than paintings/item frames, village/stronghold structure data), so it is lossy by construction. Not a round-trip tool.

### Is round-tripping byte-exact?

**No, and it cannot be made so in general.** Reading a region and writing it back does not reproduce the input bytes. The reasons compound:

1. **Sector allocation is history-dependent** (§0). Rewriting a region from its 1024 chunks reruns the allocator against a *fresh* free-sector map, so chunks get compacted into a different layout than the server's incrementally-grown file. Different offsets → different header → different file. This alone defeats byte-exactness even with perfect payload reproduction.
2. **Compression is implementation-defined.** The format fixes zlib (RFC1950) as the *container*; it does not fix the encoder. Java's `Deflater`, zlib, zlib-ng and Rust's `flate2` at nominally the same level emit different byte streams for identical input. Unless a library reproduces the exact deflate implementation and level the server used, payload bytes differ. `region-file-compression=lz4` moves but does not remove this.
3. **Header noise.** The timestamp table changes on rewrite. Trailing sector padding depends on write order.
4. **NBT tag ordering.** Any library backing compounds with an unordered map loses the original tag order. NBT compounds are unordered *semantically*, but the serialization is ordered — so order is preserved on disk and lost on parse.
5. **`LastUpdate` / `InhabitedTime`** change on every server save regardless of content (§0), so even server-to-server the same chunk yields different bytes.
6. **`.mcc` threshold effects** — a chunk near 1 MiB can land inside or outside the region depending on compression outcome, changing the file set on disk.

fastanvil states the problem outright in its own docs: its `JavaChunk` deserializer *"is not suitable for serializing back into a region"* ([docs.rs/fastanvil](https://docs.rs/fastanvil/latest/fastanvil/)), and the crate is pre-1.0 and "not stable".

**The realistic bar is semantic round-trip**: NBT-equality of chunk content, with `LastUpdate` and the region header excluded from comparison. There is no documented canonical or normalized chunk serialization.

**This matters directly to issue #1.** Per-chunk cherry-pick requires that restoring chunk *C* from commit *N* into the current world yields a world where *C* is exactly as it was. That is achievable — write the chunk's NBT payload back into its region slot and let the allocator place it. What is *not* achievable is treating the `.mca` file as the versioned artifact and expecting byte-stable diffs: the same logical world will produce different region bytes on every save. **The versioned unit almost certainly has to be a normalized per-chunk artifact, not the region file.** That is a finding for the Git-representation ticket, but it falls directly out of this research.

Practical consequence for the pipeline: **run region-fixer as a validation gate before every commit**, since §1's failure mode is silent corruption and this is the only maintained validator in the list.

---

## 8. Unverified / open questions

- **How long does `save-all flush` and clean shutdown take on a world of this size?** No primary source quantifies this. Shutdown cost should scale with *loaded* chunks rather than total world size, but that is inference, not a cited fact. This wants measurement, not more reading — a prototype ticket.
- **Vanilla `IOWorker` queue bounds.** Whether the vanilla chunk-write queue is bounded or applies any backpressure was not established from source. It determines whether an exporter piggybacking on that path inherits backpressure or has to invent it. Material to §3's OOM risk.
- **`level.dat` / `level.dat_old` rotation** described from general knowledge, not verified against decompiled source this pass.
- **NeoForge#127 ordering fix** — reported `ChunkEvent.Unload` before `ChunkDataEvent.Save`; closed via PR #1778, but the resulting ordering was not verified against a current 1.21.x build.
- **Fabric Mixin injection point** for the chunk-save handoff was reasoned from the NeoForge javadoc's description of the vanilla path, not confirmed against an existing mod that does it. If Fabric is chosen over NeoForge, this needs direct verification.
- **`sync-chunk-writes=false` as a bulk-import optimization.** Disabling it would speed pregeneration substantially and the snapshot bracket arguably makes the crash-durability guarantee redundant. Not evaluated; potentially significant, and interacts with §4's correctness argument.
- **Valve's Source RCON spec** ([developer.valvesoftware.com](https://developer.valvesoftware.com/wiki/Source_RCON_Protocol)) returned HTTP 403 and could not be read directly; RCON claims here rest on minecraft.wiki plus decompiled vanilla source, which is the authority for Minecraft's implementation anyway.
- **Amulet licensing** reports as `NOASSERTION` via the GitHub API for all three repos — needs a human look before the project depends on it, given the repo is public.
- **Region timestamp resolution.** The table stores a 4-byte value; whether one-second granularity is sufficient to avoid missing a change between two commits in the same second was not established.
