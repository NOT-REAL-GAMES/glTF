<!--
Copyright 2026 NOT REAL GAMES
SPDX-License-Identifier: CC-BY-4.0
-->

# NRG\_interactivity\_input

## Contributors

- NOT REAL GAMES

## Status

Draft. The `NRG` prefix has not yet been registered with Khronos. Everything in this document can change.

## Dependencies

Written against the glTF 2.0 spec. Requires `KHR_interactivity`.

## Overview

`KHR_node_selectability` and `KHR_node_hoverability` let a behavior graph react to pointing at a node. A game also needs input that is not aimed at anything: confirm, go back, move, look around, open a menu.

This extension lets an asset declare a list of named _input actions_ and adds interactivity operations that fire when the player triggers them. The asset never names a key, a button or a device. The host binds each action to whatever its platform offers, so the same asset works with a keyboard, a gamepad, a touch screen or an XR controller.

## Concepts

### Input actions

An input action is an abstract control the player can operate. Each action has one of three kinds.

| Kind     | Value                        | Typical binding                          |
|----------|------------------------------|------------------------------------------|
| `button` | pressed or released          | a key, a face button, a tap              |
| `axis1d` | one float in [-1, 1]         | a trigger, a pair of keys, a scroll wheel |
| `axis2d` | two floats, each in [-1, 1]  | a stick, WASD, a touch drag              |

### Binding hints

An action **MAY** carry a `hint` that tells the host which conventional control the author has in mind. Hosts **SHOULD** bind a hinted action to the platform's customary control for that hint and **MAY** let the player rebind it. An action without a hint, or with a hint the host does not know, is bound at the host's discretion using its `name`.

| Hint       | Kind     | Meaning                                  |
|------------|----------|------------------------------------------|
| `confirm`  | `button` | Accept, advance, interact                |
| `cancel`   | `button` | Go back, dismiss                         |
| `menu`     | `button` | Open or close the pause menu             |
| `next`     | `button` | Move to the next item                    |
| `previous` | `button` | Move to the previous item                |
| `move`     | `axis2d` | Move a character or a cursor             |
| `look`     | `axis2d` | Turn the view                            |

## Extending the glTF root

The `NRG_interactivity_input` extension object is added to the root-level `extensions` property. It contains an `actions` array.

| Property    | Type      | Description                                             | Required             |
|-------------|-----------|---------------------------------------------------------|----------------------|
| **name**    | `string`  | Name shown to the player in binding screens.            | Yes                  |
| **kind**    | `string`  | One of `button`, `axis1d`, `axis2d`.                    | Yes                  |
| **hint**    | `string`  | Binding hint as described above.                        | No                   |
| **enabled** | `boolean` | Whether the action produces events and values.          | No, default: `true`  |

```json
{
    "extensionsUsed": [ "KHR_interactivity", "NRG_interactivity_input" ],
    "extensions": {
        "NRG_interactivity_input": {
            "actions": [
                { "name": "Interact", "kind": "button", "hint": "confirm" },
                { "name": "Walk", "kind": "axis2d", "hint": "move" }
            ]
        }
    }
}
```

## Extending glTF 2.0 Asset Object Model

| Pointer                                                  | Type   | Access    |
|----------------------------------------------------------|--------|-----------|
| `/extensions/NRG_interactivity_input/actions/{}/enabled` | `bool` | mutable   |
| `/extensions/NRG_interactivity_input/actions.length`     | `int`  | read-only |

A disabled action produces no events, and reading it yields a released button and a zero value.

## Interactivity operations

Declarations of these operations **MUST** set `extension` to `NRG_interactivity_input`.

In every operation below, the `action` configuration value is an index into the `actions` array. If it is missing, not a literal number, negative, or not less than the number of actions, the default configuration is used, in which the interactivity node is never activated and its output values keep their initial values.

### Pressed event

|                         |                         | |
|-------------------------|-------------------------|-|
| **Operation**           | `event/onInputPressed`  | Input action pressed event |
| **Configuration**       | `int action`            | Index of the input action |
| **Output values**       | `int controllerIndex`   | Index of the controller that generated the event |
|                         | `ref event`             | The event reference |
| **Output flow sockets** | `out`                   | The flow to be activated when the action is pressed |

For `axis1d` and `axis2d` actions, "pressed" means that the magnitude of the value rises above a host-defined threshold.

### Released event

|                         |                         | |
|-------------------------|-------------------------|-|
| **Operation**           | `event/onInputReleased` | Input action released event |
| **Configuration**       | `int action`            | Index of the input action |
| **Output values**       | `int controllerIndex`   | Index of the controller that generated the event |
|                         | `float duration`        | Seconds the action was held |
|                         | `ref event`             | The event reference |
| **Output flow sockets** | `out`                   | The flow to be activated when the action is released |

### Reading an action

|                         |                         | |
|-------------------------|-------------------------|-|
| **Operation**           | `input/get`             | Read the current state of an input action |
| **Configuration**       | `int action`            | Index of the input action |
| **Output values**       | `bool pressed`          | True while the action is held |
|                         | `float2 value`          | Current value. A `button` yields (1, 0) or (0, 0). An `axis1d` uses the first component. |

This operation has no flow sockets. Its output values are sampled once per rendered frame, before `event/onTick` is activated, and stay constant for the rest of that frame.

The initial output values are false and (0, 0), `controllerIndex` is -1, `duration` is NaN and `event` is null.

## Behavior without this extension

A runtime that does not support this extension replaces these operations with no-ops, as `KHR_interactivity` requires. Graphs **MAY** test `/extensions/KHR_interactivity/asset/extensions/NRG_interactivity_input/enabled` and offer selectable nodes as an alternative control scheme.

## Open issues

- Should the held state of several controllers be readable separately?
- Should text entry be covered here or in `NRG_interactivity_ui`?
- Haptic feedback.

## Known Implementations

None yet.
