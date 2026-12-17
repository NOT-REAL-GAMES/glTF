<!--
Copyright 2026 NOT REAL GAMES
SPDX-License-Identifier: CC-BY-4.0
-->

# NRG\_interactivity\_ui

## Contributors

- NOT REAL GAMES

## Status

Draft. The `NRG` prefix has not yet been registered with Khronos. Everything in this document can change.

## Dependencies

Written against the glTF 2.0 spec. Requires `KHR_interactivity`.

## Overview

A narrative game needs to say things to the player and ask the player things: a line of dialogue, a set of choices, a prompt on an object. glTF has no way to express that.

This extension adds a string table to the asset and a small set of interactivity operations that _request_ an interface element by meaning. It does not describe layout, fonts, colors or widgets. The host draws each request in its own style and with its own input handling, and reports the outcome back to the behavior graph. An asset therefore reads the same in a desktop engine, a web viewer and a headset, while each presents it in the way that suits the platform.

## Concepts

### String table

`KHR_interactivity` has no string value type. Text is stored in the asset and referred to by integer index, which also makes localization possible without touching the graph.

The asset lists its `locales` as BCP 47 language tags. Every entry of `strings` holds one text per locale, in the same order. The host selects the active locale; if the player's language is not offered, the first locale is used.

Text **MAY** contain the placeholder `{n}`, where `n` is a non-negative integer. Operations that accept arguments substitute them at display time.

### Speakers

A speaker gives a line its attribution. It has a name from the string table and **MAY** refer to a glTF node, which lets the host place a speech bubble, turn a camera or drive a subtitle color.

### Requests

Each operation below starts a _request_. A request is _active_ from the moment the host accepts it until it is completed, cancelled or replaced. At most one line and one set of choices are active at a time; starting a new one of the same kind completes the previous one with its `done` flow not activated.

## Extending the glTF root

The `NRG_interactivity_ui` extension object is added to the root-level `extensions` property.

| Property     | Type       | Description                                   | Required |
|--------------|------------|-----------------------------------------------|----------|
| **locales**  | `string[]` | BCP 47 language tags, at least one.           | Yes      |
| **strings**  | `array`    | Entries with a `text` array, one per locale.  | Yes      |
| **speakers** | `array`    | Entries with `name` (string index) and optional `node` (glTF node index). | No |

```json
{
    "extensionsUsed": [ "KHR_interactivity", "NRG_interactivity_ui" ],
    "extensions": {
        "NRG_interactivity_ui": {
            "locales": [ "en", "is" ],
            "strings": [
                { "text": [ "Mara", "Mara" ] },
                { "text": [ "You came back.", "Þú komst aftur." ] },
                { "text": [ "I promised I would.", "Ég lofaði því." ] },
                { "text": [ "Say nothing.", "Þegja." ] }
            ],
            "speakers": [
                { "name": 0, "node": 12 }
            ]
        }
    }
}
```

## Extending glTF 2.0 Asset Object Model

| Pointer                                             | Type   | Access    |
|-----------------------------------------------------|--------|-----------|
| `/extensions/NRG_interactivity_ui/locale`           | `int`  | read-only |
| `/extensions/NRG_interactivity_ui/lineActive`       | `bool` | read-only |
| `/extensions/NRG_interactivity_ui/choicesActive`    | `bool` | read-only |

## Interactivity operations

Declarations of these operations **MUST** set `extension` to `NRG_interactivity_ui`.

A string index that is negative or not less than the length of `strings` makes the operation activate its `err` flow without starting a request. A speaker index of -1 means no speaker.

### Show a line

|                         |                    | |
|-------------------------|--------------------|-|
| **Operation**           | `ui/showLine`      | Present one line of text |
| **Input flow sockets**  | `in`               | Starts the request |
|                         | `cancel`           | Removes the line without activating `done` |
| **Input values**        | `int text`         | String index of the line |
|                         | `int speaker`      | Speaker index, or -1 |
|                         | `float duration`   | Seconds to show the line. NaN or a non-positive value means until the player dismisses it. |
| **Output flow sockets** | `out`              | Activated as soon as the request is accepted |
|                         | `done`             | Activated when the line has been dismissed or its duration has elapsed |
|                         | `err`              | Activated if the request cannot be started |

Hosts **SHOULD** let the player dismiss a timed line early and **MAY** extend durations for accessibility.

### Show choices

|                         |                      | |
|-------------------------|----------------------|-|
| **Operation**           | `ui/showChoices`     | Ask the player to pick one of up to four options |
| **Input flow sockets**  | `in`                 | Starts the request |
|                         | `cancel`             | Removes the choices without activating `chosen` or `timeout` |
| **Input values**        | `int prompt`         | String index of the question, or -1 |
|                         | `int text0` … `int text3` | String index of each option, or -1 to leave the option out |
|                         | `bool enabled0` … `bool enabled3` | Whether each option can be picked |
|                         | `float timeout`      | Seconds allowed. NaN or a non-positive value means no limit. |
| **Output values**       | `int choice`         | Index of the picked option, or -1 |
| **Output flow sockets** | `out`                | Activated as soon as the request is accepted |
|                         | `chosen`             | Activated when the player picks an option |
|                         | `timeout`            | Activated when the time runs out |
|                         | `err`                | Activated if the request cannot be started |

The operation always has four option slots, so every asset declares it with the same value sockets. An option whose text index is -1 is absent: it is not shown and cannot be picked. A text index that is neither -1 nor a valid string index activates the `err` flow.

Options **MUST** be presented in slot order. A disabled option **MAY** be shown as unavailable or hidden. If no option is both present and enabled, the `err` flow is activated. The `choice` output value is the slot number of the picked option; it is updated before `chosen` is activated and is -1 initially and after a timeout.

### Show a prompt on a node

|                         |                    | |
|-------------------------|--------------------|-|
| **Operation**           | `ui/showPrompt`    | Attach a short label to a node, such as "Open" on a door |
| **Input flow sockets**  | `in`               | Shows the prompt |
|                         | `hide`             | Removes the prompt |
| **Input values**        | `ref node`         | The glTF node the prompt belongs to |
|                         | `int text`         | String index of the label |
|                         | `int action`       | Index of an `NRG_interactivity_input` action to show beside the label, or -1 |
| **Output flow sockets** | `out`              | Activated after the prompt is shown |
|                         | `err`              | Activated if the request cannot be started |

A prompt is informative only. Reacting to the player is done with `event/onSelect` or `event/onInputPressed`.

## Accessibility

Hosts **SHOULD** expose every request to platform accessibility services and **SHOULD NOT** rely on color alone to mark the selected or disabled option.

### Omitted input values

A declaration lists only the input value sockets a graph uses. An input value socket that is not declared behaves as follows: a string index (`text`, `prompt`, `text0` … `text3`), `speaker` and `action` are -1; `enabled0` … `enabled3` are true; `duration` and `timeout` mean no limit.

## Behavior without this extension

A runtime that does not support this extension replaces these operations with no-ops, so no flow leaves them. Graphs that should remain usable elsewhere **SHOULD** test `/extensions/KHR_interactivity/asset/extensions/NRG_interactivity_ui/enabled` and take a default branch when it is not true.

## Open issues

- Arguments for `{n}` placeholders need a value socket design.
- Rich text: emphasis, pauses, per-word timing for voiced lines.
- More than four options in one request, for example by paging.
- Free text entry and numeric entry.
- A persistent element such as an objective or an inventory list.
- Plural forms and gendered forms in the string table.

## Known Implementations

None yet.
