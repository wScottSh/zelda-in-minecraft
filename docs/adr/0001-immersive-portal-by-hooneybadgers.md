# Use Immersive Portal (Hooneybadgers), not Immersive Portals (qouteall)

Seamless portals are load-bearing for this project: they make a dimension-per-game layout possible while still reading as one contiguous world, which is why a mod loader is required at all. The obvious pick is qouteall's **Immersive Portals** — 9M downloads, years of history — but its GitHub repository was archived read-only in April 2026 and it targets Minecraft 1.21.1 and earlier. We are instead using **Immersive Portal** (singular) by Hooneybadgers, a separate CurseForge-only Fabric mod that credits and re-implements the same idea, because it is actively maintained and is the only one of the two that runs on current Minecraft.

## Considered options

- **Immersive Portals (qouteall)** — proven and widely deployed, but archived upstream and capped at MC 1.21.1. Adopting it would pin the world to a Minecraft version that is already a year behind at the start of a multi-year build, against a map whose stated requirement is surviving version upgrades.
- **Immersive Portals Continued (mysticpasta1)** — community fork, but also capped at 1.21.1 and lightly maintained.
- **Immersive Portal (Hooneybadgers)** — chosen. Fabric, MC 1.21.11 / 26.x, rapid release cadence as of mid-2026.
- **No portal mod at all** — one tiled Overworld dimension. Still open as a layout option (see issue #10), but it removes the third layout shape rather than being a like-for-like substitute.

## Consequences

- **Fabric, not NeoForge.** The mod ships Fabric builds only, which settles the loader half of issue #6 before the performance investigation begins.
- **Minecraft version floor is 1.21.11.** The mod does not exist for older versions, so the world cannot start on 1.20.x or 1.21.1. This constrains the version-upgrade strategy (#15) and world-format migration (#8), and it thins the available mod ecosystem — anything the project needs must also have a 26.x build.
- **Client-side install is mandatory.** The mod is client-and-server, not server-only; every player runs a modded client. This is consistent with the map's standing constraint that client-side mods are acceptable, but it does mean a vanilla client can never join.
- **Bus factor is a live risk.** Single author, roughly three months old, ~36K downloads, CurseForge-only with no public source repository located. The established alternative is archived, so there is no well-maintained fallback on current Minecraft. Revisit if the mod goes quiet — and note this decision is the reversible half of the pair: the layout choice it enables (#10) is what would be expensive to undo.
