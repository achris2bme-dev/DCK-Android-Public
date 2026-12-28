# DCK Android

**Build and playtest your own classic Doom maps — directly on your Android phone.**

DCK Android is an independent, touch-first level editor inspired by Ben Morris's original Doom Construction Kit. Draw rooms, build mechanisms, add things, and test your original levels without a desktop map editor.

## Download

**[v0.1.10 — Icon Edition](https://github.com/achris2bme-dev/DCK-Android-Public/releases/tag/v0.1.10)**

Version 0.1.10 introduces DCK's custom launcher artwork, with adaptive and legacy Android icon resources. It retains the editor and playtest behavior of v0.1.9, including the enlarged MOVE controller and revised OK/Menu button order. Its application ID and release signing certificate are unchanged, allowing an in-place upgrade from the previous signed release on compatible Android devices.

The release provides the signed Android APK, its complete corresponding source archive, SHA-256 checksums, and a public APK signature report. Download the APK from this repository's Releases page.

## Features

- Vertex, linedef and sector editing with grid snapping, multi-selection and undo/redo
- Room creation, extension, joining, sector insertion, splitting, elevation editing and stairs
- Split and merge compatible linedefs; merge remains available after saving and reopening
- Place player starts, enemies, keys, weapons and other things
- Doors, lifts, crushers, stair actions, teleporters, lighting and exits, with visual trigger-to-sector connections
- Search and select wall textures and floor/ceiling flats from your own game data; apply themes across supported multi-selections
- Selectable square map areas, persistent grid spacing, standard sector labels and map checks
- Recoverable project backups and playtesting unfinished maps without a missing-exit prompt
- Save editable `.dck` projects, recover drafts and export single-map PWADs
- Native playtesting and return directly to the editor
- Classic Doom I and Doom II map slots, including secret-map slots

## Requirements

- Android 8.0 or later (API 26+), with ARM64 or ARMv7 support.
- A compatible, lawfully obtained full `DOOM.WAD` or `DOOM2.WAD` IWAD.
- Permission to install the APK from your chosen Android file manager if prompted.

**No commercial game WADs or game assets are included.** The editor and native engine do not replace your copy of Doom or Doom II. Use your own game data.

## Getting started

1. Download the signed APK from Releases and install it.
2. Open **DCK Android Beta**.
3. Use **WADs** to import your compatible Doom I or Doom II IWAD and select the game.
4. Choose **New Map** from the folder menu and select the map slot and map area.
5. In **Vertex → Draw**, tap grid points to outline a room, then close it.
6. In **Things**, place a Player 1 start inside the room.
7. Save the editable project as a `.dck` file.
8. Press **Play** to test; select **Return to editor** when finished.
9. Export a separate PWAD when you want a playable map file.

The base IWAD is maintained read-only by the editor. Back up your editable projects separately.

## Beta notes

This is an early public beta tested primarily on one Android phone. Compatibility with every Android device is not established. Native sound effects are supported; music is not yet verified. This release handles its supported classic single-map workflow and DCK-generated PWADs, not arbitrary WAD formats, all possible Doom specials, custom resource imports or complete multi-map campaigns. Normal and secret exits follow the base game's routing. Use trusted WADs and keep backups.

Report reproducible issues with your Android version, device model, selected game and map slot, steps to reproduce, and an original minimal `.dck` file if useful. Please do not upload commercial IWADs or private files.

## Source and licence

The [release](https://github.com/achris2bme-dev/DCK-Android-Public/releases/tag/v0.1.10) includes `DCK-Android-v0.1.10-SOURCE.zip`, the matching Android project, required pinned DoomGeneric sources and headers, full licensing notices, build/adaptation scripts and tests.

Extract the source archive to read the included build instructions. The project uses JDK 17, Gradle 8.9, Android SDK 35, Android NDK 27.0.12077973 and CMake 3.22.1. Engine preparation can use its bundled, checksum-verified source tree.

Newly authored DCK Android code is licensed GPL-2.0-or-later. The combined Android executable is distributed under GNU GPL version 2. The individual upstream copyright notices and licence grants are retained in the corresponding-source archive and APK. See [LICENSE](LICENSE), [NOTICE.md](NOTICE.md) and the complete notices in the source archive. A private signing key is not required to build your own debug APK and is never distributed.

## Credits

- DCK Android — maintained by **achris2bme-dev**.
- Inspired by [Ben Morris's original Doom Construction Kit](https://github.com/benpetermorris/DCK).
- Native playtest engine: [DoomGeneric](https://github.com/ozkl/doomgeneric), with contributions from the Doom engine, Chocolate Doom and related communities.

This is an unofficial community project. It is not affiliated with id Software, Doom's publisher, or the original DCK author.
