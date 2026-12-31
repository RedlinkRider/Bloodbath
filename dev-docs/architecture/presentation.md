# Presentation

Status: the `render` package draws the walls, floors and ceilings of a map with their pictures, darkness and recoloring. The rest is design direction. The rules on wide screens, screen changes and holes are in [Engineering standards](../engineering-standards.md#display).

## Platform

* The application owns the window and the event loop. Types of the window library stay there.
* Input is translated into actions such as "use" or "fire". The engine receives commands, never keys.
* Decided by the owner: **Blood first**. Use Blood's own packages first, then other packages written in Blood, then our own code. See [Dependencies](../dependencies.md#blood-first).
* Draw the picture on the CPU, as the original did, and hand the finished frame to the window. No GPU library is needed for that.
* Decided by the owner: for now Bloodbath runs on **Linux with Wayland only**. Keep system code behind one boundary so that others can be added.

The window comes from `bwl`, chosen by the owner. So far only `bloodbath dev fly` opens one (`devtools/desktop.blood`).

Restrictions that follow from Blood first, as far as we know:

| Restriction | Consequence |
|---|---|
| No Blood package plays sound | We write the connection to the sound service |
| `bwl`'s window has no mouse capture, fullscreen or title bar | They need a change in `bwl`; it has the protocol definitions. Propose it to its author or keep our own copy: the owner decides |
| No C-free X11 package found | X11 desktops are unsupported |
| No C-free window, mouse capture, gamepad and sound for Windows and macOS | Both are unsupported |

SDL would remove most of these. The owner chose to go without it; reconsider if another system becomes a goal.

Trials on 2026-12-31, Blood 0.0.28, KDE on Wayland, outside this repository:

* `bwl` at `c3d0e6f` showed a 320x200 test picture enlarged to 960x600: 287 frames in 2 seconds. Keyboard and mouse were not tried.
* Blood passed a file descriptor over a socket by calling `sendmsg` and `recvmsg` itself, without C code or `std.Unsafe`.

Candidates. Only `bwl` is in use:

| Need | Candidate | Known limits |
|---|---|---|
| Window, keyboard, mouse | [`bwl`](https://github.com/ribelo/bwl), MIT | Linux x86-64 with Wayland only; one 587-line C file; no release tag; mouse capture has protocol definitions, but its window does not use them yet |
| Gamepad | [`blood-gamepad`](https://github.com/JustAGuy3103/blood-gamepad) 0.1.0, MIT | Linux only; by its README, not tested with every real controller |
| Mixing and resampling | Blood's `audio` | Does not play to a device |
| Playing sound | Our own code, talking to the system's sound service | To be written |

Not suitable: Blood's `ui`, because it has no mouse capture and needs the non-Blood `wgpu-native` on Linux; SDL and raylib, because they are C.

## World view

### How a view is drawn

Decided on 2026-12-31. For each column of the picture a ray leaves the eye. In each sector it reaches, the ceiling, the floor and the wall where the ray leaves are drawn. Through a portal wall it goes on, limited to the opening that is left, until a solid wall ends it or nothing is left open.

* Nothing needs sorting or preparation, and sectors that overlap in the plan stay apart. Slopes need no special case.
* `draw_on_cores` cuts the picture into upright strips and draws them on several cores: first the rooms of all strips, then the things that any strip saw. The picture is the same as from `draw`, which uses one core. Measured on 2026-12-31 with 12 cores in four shareware maps, including slow views: 640x360 in 1 to 1.5 ms, 1280x720 in 3 to 6 ms and 1920x1080 in 7 to 12 ms, about a fifth of the time on one core. Turning the picture into colors for the window adds 0.2, 1 and 2 ms.
* A ray that finds no wall leaves its pixels undrawn and counts them as holes. A sound map has none.
* Alternatives: sorting whole walls from near to far, as the Build engine does, which draws long walls with less work but has cases that cannot be ordered; and drawing triangles with a depth buffer, which suits a graphics card. Compare speed before changing.
* The view spans 90 degrees sideways in a 4:3 picture, and more in a wider one. Heights look 0.96 times as large as widths, as in the original at 320x200: 128 rows for each 160 columns, on a screen whose pixels were 1.2 times as high as wide. NBlood rounds this to 1. The horizon lies at 90 of 200 rows, a little above the middle, as in the original (`defaultHoriz`).

### Sprites

Sprites that face the viewer are drawn after the rooms, from far to near, together with the covers of masked walls. In each column a sprite shows in the rows that the last wall in front of it leaves open. Whether a wall is in front is decided for the sprite's place, not for each pixel, as in the original. A distance per pixel would be simpler, but would cut sprites in half where they stand close to a slanted wall, and make pictures that lie on a floor flicker with it. References: `renderDrawMasks`, `classicDrawSprite` and `viewProcessSprites` in NBlood.

A sprite that hangs like a wall has its own depth in each column, and is compared with the walls there. If it hangs exactly on a wall, it shows only on the side of its own sector.

A sprite that lies like a floor is met by each row at its own depth, like a floor, but walls hide it by its place, like a sprite that faces the viewer.

Many things have a picture for each of eight sides, or for five of them, whose mirror images serve for the rest. Others depend on their state, such as switches. The next view starts after the frames of the one before, so its number is known only once that tile is loaded.

### Masked walls

While the rooms are drawn, each column notes the walls its ray reached and which rows stay open past each. Afterwards the covers of masked walls are drawn from far to near, each within the rows left open there. Pixels of color 255 are left out. Reference: `renderDrawMaskedWall` in NBlood.

### Translucent things

A translucent sprite or masked wall is mixed with what is already drawn behind it, through the game's blend table, after darkening. A flag chooses which of the two counts for two thirds. This is one more reason to draw from far to near. Reference: `tvlineasm1` in NBlood.

### Sky

A surface that shows the sky has no height: its pictures lie side by side around the viewer, once around the horizon, and only the viewing angle counts. One row of the picture is one of 200 rows of the view, and the middle of the picture lies on the horizon. The map chooses between columns spread evenly and columns in their true direction. Between two sectors that both show the sky no edge is drawn. Reference: `parascan` in NBlood.

### Links

Where a ray meets a floor or ceiling that shows the room behind a [link](../glossary.md#the-engine-and-the-map) (tile 504), the rows of that surface stay open. A further ray then fills only those rows. It starts in the linked room, as deep as the first one came into the sector, with the eye moved as far as the two markers lie apart. It may meet further links, up to 32 in a row, as some maps link rooms in a circle. The things in the linked room are drawn before those in front of the link. The upper floor decides whether one sees through in both directions. Reference: `InitMirrors` and `DoRoomOverRoom` in NBlood.

* NBlood draws the whole view once for each link and covers it with the nearer rooms. It names two limits: no links seen through other links' rooms, and no links and mirrors at once. Ours has neither, which is a deliberate difference.
* A creature that stands in a link shows only the part on its own side. The original draws the rest in the other room (`sub_557C4`). To do once creatures move.

### Mirrors

A solid or portal wall with tile 504 is a mirror. It works like a link that leads back into its own room: the eye is moved to the place behind the wall where its reflection stands, and the columns are counted from the other side. Of the things there, only those in front of the mirror show. Links and mirrors count together towards the 32 in a row. A mirror's own shade and palette, which darken and recolor what it shows, are not applied yet; both are 0 in the shareware. Reference: `DoWallMirrors` and `TranslateMirrorColors` in NBlood.

### Darkness

Each color goes through a shade table of 64 steps, from bright to black. A surface's own shade gives the first step, and each 524,288 units of depth, divided by the map's visibility (often 800), add one. A sector can multiply this. Depth is measured straight ahead, not along the line of sight, so a wall one faces is evenly dark. The table is chosen by the palette number of the wall, floor or ceiling, which also recolors it. References: `getpalookup`, `prepwall` and `setup_globals_wall2` in NBlood.

### Rules

* Drawing starts from the sector the camera is in and continues through portal walls. Links and mirrors continue the view elsewhere. Water surfaces do so only where the map says, as most show a solid picture.
* Leaving out hidden parts must err on the side of drawing: a visible surface left out is a hole.
* Follow the drawn heights and positions, not the stored ones. An opening door must not show its room a frame late.
* Only fully opaque surfaces hide others. Masked walls, translucent surfaces and sky do not.
* Keep tiles as palette indexes and shade through the game's lookup tables, so light and color match. Consider true color as an addition.
* Record how slopes, voxels and mirrors are drawn as each is built, with the alternatives considered.

## Screens

* The screen layer owns layout: text, menus, HUD. It receives plain values and returns pictures to draw and actions. It does not read engine state or change the game.
* The engine reports events, such as "door is locked". It knows nothing of fonts or positions.
* Build screens from the player's files. Measure pictures instead of assuming sizes. If something does not fit, leave it out rather than cover another item.
* Text and titles come from the game's data, never from tables in screen code.
* Our own drawings may fill gaps where the files have nothing suitable.

## Sound

* Decoding belongs to resources, mixing to the sound layer, and the choice of sound to the engine and application.
* Sound never advances or pauses the game. A lost sound device gives a warning, and the game goes on.
* A fixed number of voices plays at once. Which sound gives way to which follows the reference.
* The device callback must not wait, allocate or read files.

## Command line

* Only the application reads arguments. It turns them into a launch request that the other layers understand.
* Offer the names players know from the original and its ports where they fit, such as `-map` and `-ini`. Unknown options are errors.
* Options for players and options for developers stay apart; see [Developer tools](../developer-tools.md).
* When there is a configuration file, keep a complete example of it in `dev-docs/`, updated with every setting.
