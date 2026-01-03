# Data Anchor - Project Context

## Project Overview

Data Anchor is a Minecraft library mod that provides a framework for attaching custom persistent data to game objects (chunks, entities, block entities, levels) with built-in serialization and client-server synchronization.

## Architecture

### Module Structure

- `common/` - Shared code for all mod loaders
- `fabric/` - Fabric mod loader implementation
- `forge/` - Forge mod loader implementation
- `neoforge/` - NeoForge mod loader implementation (WIP)

### Key Components

- **TrackedDataContainer** - Interface for objects that can hold tracked data
- **TrackedData** - Base interface for persistent data attached to game objects
- **TrackedDataRegistry** - Registry system for tracked data types
- **Mixins** - Inject TrackedDataContainer into Minecraft classes (ChunkAccess, Entity, BlockEntity, Level)

### Data Types

- `ChunkTrackedData` - Data attached to chunks (LevelChunk, ProtoChunk)
- `EntityTrackedData` - Data attached to entities
- `BlockEntityTrackedData` - Data attached to block entities
- `LevelTrackedData` - Data attached to levels/dimensions

## Build System

- Gradle with Kotlin DSL
- Architectury for multiloader support
- Uses Mixin for bytecode injection

## Important Files

- `common/src/main/java/dev/corgitaco/dataanchor/mixin/ChunkAccessMixin.java` - Chunk data attachment
- `common/src/main/java/dev/corgitaco/dataanchor/mixin/LevelMixin.java` - Level data and block entity ticking
- `common/src/main/java/dev/corgitaco/dataanchor/data/TrackedDataContainer.java` - Core container interface

## Known Considerations

- ImposterProtoChunk must be skipped to avoid memory leaks (temporary worldgen wrapper)
- Use non-blocking chunk access to maintain C2ME compatibility
- All network packets should null-check the level parameter

## Build Commands

```bash
./gradlew build          # Full build
./gradlew compileJava    # Compile only
```

## License

Mozilla Public License 2.0 - Original code by Corgi Taco.
