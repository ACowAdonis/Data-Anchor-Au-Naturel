# Data Anchor

A Minecraft library mod for attaching persistent data to game objects with built-in networking support.

## Overview

Data Anchor provides a framework for attaching custom persistent data to chunks, entities, block entities, and levels. It handles serialization, client-server synchronization, and lifecycle management, allowing mods to store and sync arbitrary data without implementing their own attachment and networking systems.

## Features

- Attach data to entities, chunks, players, and worlds
- Automatic serialization and persistence
- Built-in client-server synchronization
- Low boilerplate API
- Multiloader support (Forge, Fabric, NeoForge)
- Independent implementation (does not use mod loader internal data attachment systems)

## Supported Versions

- Minecraft 1.20.1 (Forge/Fabric)

## Fork Information

This repository is a fork of [Data-Anchor by CorgiTaco](https://github.com/CorgiTaco-MC/Data-Anchor).

### Changes from Upstream

- Fixed memory leak caused by circular references in `TrackedDataContainer` for `ImposterProtoChunk` instances
- Added non-blocking chunk access in `LevelMixin` to prevent deadlock with async chunk loading mods (C2ME)
- Added null safety to client-side packet handlers

## License

This project is licensed under the [Mozilla Public License 2.0](LICENSE).

Original code copyright (c) 2025 Corgi Taco.
