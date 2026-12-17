<!--
Copyright 2026 NOT REAL GAMES
SPDX-License-Identifier: CC-BY-4.0
-->

# NRG\_interactivity\_scene

## Contributors

- NOT REAL GAMES

## Status

Draft. The `NRG` prefix has not yet been registered with Khronos. Everything in this document can change.

## Dependencies

Written against the glTF 2.0 spec. Requires `KHR_interactivity`.

## Overview

A behavior graph is confined to the asset that contains it. A game is usually more than one asset: rooms, chapters, episodes.

This extension lets an asset list other glTF assets it can lead to, and adds interactivity operations to preload one and to switch to it. It also defines a small store of named values that survives the switch, so a decision made in one asset can be read in the next.

## Concepts

### Linked assets

A linked asset is another glTF file, referred to by a relative URI. It is a complete asset with its own scenes and, usually, its own behavior graph.

### Switching

Switching replaces the running asset with a linked one. The current behavior graph is terminated, its delays, interpolations and animations are cancelled, and the linked asset's default graph starts as if the asset had just been opened, including `event/onStart`.

### Shared values

Custom variables of `KHR_interactivity` live and die with their graph. A _shared value_ is declared by name and type in this extension and is kept by the host for as long as the session lasts. Two assets that declare a shared value with the same name and type see the same value.

## Extending the glTF root

The `NRG_interactivity_scene` extension object is added to the root-level `extensions` property.

| Property   | Type    | Description | Required |
|------------|---------|-------------|----------|
| **assets** | `array` | Entries with `uri` (relative URI of a `.gltf` or `.glb` file) and optional `name`. | No |
| **shared** | `array` | Entries with `name`, `signature` (a `KHR_interactivity` type signature other than `ref`) and optional initial `value`. | No |

```json
{
    "extensionsUsed": [ "KHR_interactivity", "NRG_interactivity_scene" ],
    "extensions": {
        "NRG_interactivity_scene": {
            "assets": [
                { "name": "Harbor", "uri": "harbor.glb" }
            ],
            "shared": [
                { "name": "trustedMara", "signature": "bool", "value": [ false ] },
                { "name": "entrance", "signature": "int", "value": [ 0 ] }
            ]
        }
    }
}
```

URIs **MUST** be relative and **MUST NOT** contain a scheme or an authority. Hosts **MAY** refuse to load linked assets from outside the directory tree of the first asset.

The initial `value` of a shared value is applied only if the host does not already hold a value of that name and type.

## Extending glTF 2.0 Asset Object Model

| Pointer                                                 | Type   | Access    |
|---------------------------------------------------------|--------|-----------|
| `/extensions/NRG_interactivity_scene/assets.length`     | `int`  | read-only |
| `/extensions/NRG_interactivity_scene/assets/{}/loaded`  | `bool` | read-only |
| `/extensions/NRG_interactivity_scene/shared.length`     | `int`  | read-only |
| `/extensions/NRG_interactivity_scene/shared/{}/value`   | the entry's type | read-write |

The `value` pointer of a shared value is the preferred way to read and write it: `pointer/get` and `pointer/set` carry the type in their `type` configuration, so one graph can work with shared values of any number of types. Writing a value of another type than the entry's activates the `err` flow of `pointer/set`.

## Interactivity operations

Declarations of these operations **MUST** set `extension` to `NRG_interactivity_scene`.

### Preload a linked asset

|                         |                  | |
|-------------------------|------------------|-|
| **Operation**           | `scene/load`     | Fetch and prepare a linked asset without showing it |
| **Input flow sockets**  | `in`             | Starts loading |
| **Input values**        | `int asset`      | Index into `assets` |
| **Output flow sockets** | `out`            | Activated as soon as loading has started |
|                         | `done`           | Activated when the asset is ready to be switched to |
|                         | `err`            | Activated if the index is invalid or loading fails |

### Switch to a linked asset

|                         |                  | |
|-------------------------|------------------|-|
| **Operation**           | `scene/switch`   | Replace the running asset with a linked one |
| **Input flow sockets**  | `in`             | Starts the switch |
| **Input values**        | `int asset`      | Index into `assets` |
| **Output flow sockets** | `err`            | Activated if the index is invalid or the asset cannot be loaded |

If the linked asset is not loaded yet, it is loaded first and the current asset keeps running until it is ready. There is no `out` flow: on success the current graph no longer exists.

### Read and write shared values

|                         |                     | |
|-------------------------|---------------------|-|
| **Operation**           | `scene/getShared`   | Read a shared value |
| **Configuration**       | `int shared`        | Index into `shared` |
| **Output values**       | `T value`           | The current value |

|                         |                     | |
|-------------------------|---------------------|-|
| **Operation**           | `scene/setShared`   | Write a shared value |
| **Configuration**       | `int shared`        | Index into `shared` |
| **Input flow sockets**  | `in`                | Performs the write |
| **Input values**        | `T value`           | The new value |
| **Output flow sockets** | `out`               | Activated after the write |

`T` is the type given by the entry's `signature`. `KHR_interactivity` considers two declarations equal when their operation, extension and input value sockets are the same, and rejects graphs with equal declarations. A graph can therefore declare `scene/getShared` for one type only; graphs that read shared values of several types **MUST** use the `value` pointers instead. An invalid `shared` configuration has no default, so the graph is rejected, as with `variable/get` and `variable/set`.

## Behavior without this extension

A runtime that does not support this extension replaces these operations with no-ops, so the first asset stays loaded and shared values read as type defaults.

## Open issues

- Showing a linked asset in addition to the current one, for streamed set pieces.
- Transitions: fades and loading screens during a switch.
- Whether shared values should persist across sessions, or whether that belongs in a separate state extension.
- Passing an entry point to the linked asset without a shared value.

## Known Implementations

None yet.
