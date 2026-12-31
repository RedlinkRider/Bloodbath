# Architecture overview

Status: design direction, except for the parts [listed below](#packages).

## The guiding question

**What changes the world, and how does that world become a frame?**

A developer should be able to follow both paths in the code. Every change to the game has an engine operation with a clear owner, in a visible order, that can run without a window. In the other direction it is clear which state each stage reads, and where anything the renderer reports comes back as explicit input.

## Layers

Each may use the ones below it, never the ones above.

| Layer | Owns |
|---|---|
| Application | Process, window, input bindings, launch options, coordination |
| Screens | Menus, HUD, text layout. Turns plain values into pictures to draw |
| Scene | Turns engine state and resources into data to draw |
| Renderer, sound | Drawing and playback. Know nothing of game rules |
| Engine | Game rules and state: level, sprites, players, channels |
| Resources | Archives, lookup, overrides, decoding |
| Definitions | Shared types and names without behavior |

The engine builds a level from decoded data; it does not read archives. The renderer and sound do not depend on the engine. The application or scene layer carries values between them.

Start as one package. Split off a layer when a second program needs it alone, when it needs C code or different `caps`, or when mixing them causes mistakes. Size alone is no reason. Until then, keep the direction by namespace and check it in review.

### Packages

`workspace.blood` lists them:

| Package | Holds | May use |
|---|---|---|
| `resources` | Readers for the game's file formats. So far: RFF archives, ART tiles, palettes, shade tables, the blend table and maps | Nothing from the computer: bytes in, data out |
| `render` | Draws a map as a picture of palette indexes. It also moves an eye that flies through a map (`render/flight.blood`), as that follows the same walls as a line of sight | `resources`; nothing from the computer |
| `devtools` | The [developer tools](../developer-tools.md): commands, their options and output | `resources`, `render`, `image`, `bwl`, files, the terminal, the desktop |
| `bloodbath` | The program. So far it only hands `dev` to the tools | Not restricted yet |

`resources` is a package of its own so that tools can use it without the game, and so that `caps: []` keeps it from opening files. `render` is one so that the tools can draw without the game. `devtools` is one so that the tools stay apart from the game: none of the other packages may depend on the game, and the game names `devtools` in one place only, where it sees the word `dev`.

## Inside the engine

Suggested order, earliest first:

```text
map meaning -> level state -> sprites and damage -> players
            -> sector motion and lights -> triggers and channels -> world step
```

When an earlier part must tell a later one something, it leaves a record that the later one takes, rather than calling upwards.

## From start to frame

1. The application turns arguments into a launch request.
2. Resources mounts the files, identifies the game and decodes the chosen map.
3. The engine builds the level; the scene layer builds what is drawn.
4. Input becomes commands. The engine advances in [fixed steps](simulation.md#the-fixed-step).
5. The scene layer updates moving parts between the last two steps, and the renderer draws.

Document shared numbers, units and timing wherever they cross a layer. Sector, wall and sprite numbers keep the order of the map file.

## Usable without the game

The lower layers should serve another program, such as a map viewer or a command-line tool. [Developer tools](../developer-tools.md) are the first such callers. If one needs a workaround, the library is at fault, not the tool.
