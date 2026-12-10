# RUN — Minecraft 1.21.1 Fabric Horror Mod

A pure-code psychological horror mod for **Minecraft Java Edition 1.21.1** built on **Fabric**. **RUN** transforms survival nights into a found-footage survival experience with custom 3D procedural entity rendering, line-of-sight stalker AI, dynamic multi-point lighting, procedural audio, and a VHS camera HUD.

## Gameplay & Engineering Highlights

- **Void Stalker AI (`VoidStalkerEntity.java`):** Spawns at ground level in the player's blind spot and remains completely motionless until spotted via dot-product gaze detection (`dot > 0.88`) and line-of-sight checks. Eye contact triggers a freeze-frame audio cue followed by a high-speed (`3.2D`) chase that smashes through leaves and glass and inflicts Darkness on hit.
- **Procedural 3D Wire Renderer (`VoidStalkerRenderer.java`):** Renders a 7.5-block tangled black-wire silhouette with crooked overhead arms, splayed claws, an inverted triangle head, and full-bright glowing red eyes using `RenderType.entityCutoutNoCull`—pitching horizontal (`86 deg`) into an Exorcist spider-crawl during chases.
- **Flickering Lantern Flashlight (`RUN.java`):** Holding a standard Lantern projects three dynamic `LightBlock` points ahead of the player (`3.0`, `7.5`, and `12.5` blocks) with randomized voltage dimming.
- **VHS & Paranoia HUD (`RunClient.java`):** Draws a live `REC // TAPE_04` found-footage overlay, proximity-scaled jump-scare flashes, and a dripping blood border synced over custom network packets (`ParanoiaPayload`).
- **Atmosphere, Mixins & Procedural Audio:** Locks world time to full-moon midnight (`18000L`) with a blood-tinted moon (`MoonMixin`), thick distance fog (`FogMixin`), chase-only camera jitter (`CameraMixin`), ground smoke particles, a 10-beat slasher piano ostinato, and distant ambient screams.

## Installation (Players)

1. Install **Minecraft Java Edition 1.21.1** with **Fabric Loader** and **Fabric API**.
2. Download **`run-1.0.0.jar`** from the **Releases** sidebar on this repository.
3. Place `run-1.0.0.jar` into your `.minecraft/mods` folder and launch the game.

## Building from Source (Developers)

- **Requirements:** Java 21+ and macOS/Linux/Windows terminal.
- **Run test client:** `./gradlew runClient`
- **Build mod `.jar`:** `./gradlew build` (outputs to `build/libs/run-1.0.0.jar`)

## Project Structure

- `io.github.heidiseckman.run.RUN` — Entity registration, networking payload, midnight lock, flashlight raycast, and stalker spawning.
- `io.github.heidiseckman.run.VoidStalkerEntity` — Gaze detection, chase state machine, block breaking, and melee effects.
- `io.github.heidiseckman.run.VoidStalkerRenderer` — Custom procedural vertex geometry and spider-crawl animation.
- `io.github.heidiseckman.run.RunClient` — Client tick audio engine, particle atmosphere, and VHS HUD rendering.
- `io.github.heidiseckman.run.mixin.*` — `FogMixin`, `MoonMixin`, and `CameraMixin`.

## License

Released under the **CC0-1.0** public domain dedication.
