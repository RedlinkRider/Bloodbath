# Resources

Status: the readers for RFF archives, ART files, palettes, shade tables, the blend table and version 6 maps exist, in the `resources` package. The rest is design direction.

## Decision

Finding a resource is separate from reading its container and from decoding its content:

1. **Containers** know RFF archives and ART files as bytes and directories.
2. **Decoders** turn bytes into data: palettes, tiles, maps, animations, sounds.
3. **The store** decides which file wins, gives out handles and reports errors.

Readers do not know the store, and callers of the store do not see reader types. Mod support can then add sources without replacing this.

## What the game brings

| File | Holds |
|---|---|
| `BLOOD.RFF` | Maps, palettes, animations, voxels and more |
| `GUI.RFF` | Menu and window parts |
| `SOUNDS.RFF` | Sound definitions and samples |
| `TILES000.ART` to `TILES017.ART`, or `SHARE000.ART` in the shareware release | Pictures, called tiles |
| `SURFACE.DAT`, `VOXEL.DAT` | A surface material and a voxel number per tile |
| `BLOOD.INI` | Episodes, levels, titles, music and messages |

An RFF archive starts with the signature `RFF` and byte 0x1A, a version, the position of its directory and the number of entries. In version 3 archives the directory is scrambled with a simple key. Entries can carry a flag saying that the first 256 bytes of their content are scrambled too. An entry has a type of up to three letters, a name of up to eight, and an optional number. If two entries have the same type and name, the last one counts. The shareware archives are version 0x301. References: `Resource::Init`, `Resource::Reindex` and `Resource::Crypt` in NBlood.

An ART file starts with version 1, a number of tiles that cannot be trusted, and the numbers of its first and last tile. Then come all widths, all heights, all animation data, and the pixels: one palette index per byte, column by column. A tile of width or height 0 has no picture. The animation data holds the number of further frames (6 bits), the kind of animation (2 bits), offsets across and down (a signed byte each), the speed (4 bits) and how the thing looks from other sides (3 bits). References: `artReadHeader`, `artReadManifest`, `tileConvertAnimFormat` and `viewProcessSprites` in NBlood.

A palette is a PAL entry of 768 bytes: red, green and blue for each of 256 colors, from 0 to 255. The game's main palette is `BLOOD.PAL` in `BLOOD.RFF`. Color 255 means see-through in pictures with holes, and black elsewhere. Reference: `scrLoadPalette` in NBlood.

A shade table is a PLU entry of 64 rows with 256 colors each: which color stands for which, from step 0 to the darkest. The game has 15, from `NORMAL.PLU` to `P4.PLU`. Reference: `scrLoadPLUs` in NBlood.

The blend table is the entry `TRANS.TLU` of 256 rows with 256 colors each: which color comes out where two mix. The one that gives the row counts for about two thirds. Reference: `scrLoadPalette` in NBlood.

A map is a MAP entry. It starts with the signature `BLM` and byte 0x1A and a version, then a header, the sky tiles, and all sectors, walls and sprites. If a sector, wall or sprite has extra data, that follows it directly. The header also says how the sky is bent, and the sky tiles say which pictures make it up, once around the horizon, each counted from the tile of the surface that shows the sky. All shareware maps use 16 in rising order. The last four bytes are a checksum (CRC-32) of everything before them, and the original refuses a map whose checksum is wrong. The shareware maps are version 6.3. Version 7 maps are also scrambled; the reader refuses them for now. The header holds a starting place, but it counts only for a player without a start marker (sprite type 1). All shareware maps have eight markers, and the place in the header lies elsewhere. The first number in a marker's extra data (`data1`) is the player, counted from 0. A sprite's extra data also says at which of the five difficulties, and in which kinds of game, it is absent. References: `dbLoadMap` and `warpInit` in NBlood.

Two markers with the same number (`data1`) link two sectors: types 7, 9, 11 and 13 stand in the upper one, 6, 10, 12 and 14 in the lower one, for links, water, stacks and goo. The distance between the markers is that between the rooms. One passes at the height of the floor or ceiling, but with types 7 and 6 at that of the marker. The shareware maps have 35 such pairs. References: `warpInit` and `CheckLink` in NBlood.

A sector's floor and ceiling each have a height, a slope, a tile, a shade, a palette, offsets and flags; a wall and a sprite have a tile, a shade, a palette, repeats, offsets and flags. A slope rises with the distance from the sector's first wall, 4,096 being 45 degrees, but counts only if its flag is set. The meaning of each flag that we read is next to its name in `resources/map.blood`. References: `buildtypes.h` and `getzsofslopeptr` in NBlood.

## Rules

* Look up by type and name, or type and number. Fold case in one place, and keep the original spelling for messages.
* A handle names both its source and its entry, never a bare index, so mounting another file cannot redirect it.
* Later sources win over earlier ones. Loose files over archive entries, as in the original: confirm the exact order against the reference before building it.
* Check all arithmetic on offsets, counts and sizes before use.
* Do not allocate for a count before checking that the file can hold it.
* Tolerating a defect is explicit and leaves a warning. Silently accepting damage is not compatibility. Record it in the [findings log](../compatibility/findings.md).
* Missing files are reported together, by name, before the game starts.
* Decode to plain, renderer-neutral data: tiles stay palette indexes. Conversion for the GPU is a later step.
* Cache decoded data when reuse is shown to pay for it.
* A decoded map stays unchanged. The engine builds its own state from it.

## Loading

1. Mount the base files and identify the [release](game-content.md).
2. Mount add-ons in the order given.
3. Decode the chosen map completely, or fail with its name.
4. Build the level and the scene from the same decoded map.

Loading reports its stages, so a screen can show them without the reader knowing about screens.

## Open questions

* Which add-on formats come first, and how do they override single tiles?
* Which files does the shareware release ship in full? See the [TODO](../TODO.md).
