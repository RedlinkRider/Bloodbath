# Working TODO

This is Bloodbath's mutable development queue. Add, remove, reorder, split and expand items whenever implementation evidence changes the useful next steps. It is not a release plan, compatibility promise or permanent record.

Keep near-term items concrete. Keep distant items coarse until their prerequisites and architecture are understood. Completed items should normally be removed; significant completed work belongs in Git history.

## Implementation plan

Work through these in order. Expand a step only when it becomes active.

- [ ] List the contents of an `.RFF` archive from the command line. The reader exists in the `resources` package.
- [ ] Read palettes and `.ART` tiles, and show one image. This needs a complete set of game data; the set examined so far has no `.ART` file.
- [ ] Load a map and draw it from above in 2D.
- [ ] Draw the map in 3D and walk around in it. Build maps have no BSP tree: drawing starts in the player's sector and continues through portal walls into its neighbours. Floors can slope.
- [ ] Add channels, the numbered messages map objects send each other, and use them for doors, switches and lifts.
- [ ] Add weapons, enemies, sound and menus.

## Mandatory for next release

- [ ] Support the shareware release of Blood as game data, alongside the full game. NBlood's README lists only the files of Blood 1.21, and the shareware set differs from it.
  - [ ] Find out which files the shareware release ships and what its tile file is called. It may be `SHARE000.ART` instead of `TILES000.ART` to `TILES017.ART`; this is unconfirmed, as the set examined so far had no `.ART` file.
  - [ ] Detect which release the player's files belong to.
  - [ ] Offer only the content that is present. The `BLOOD.INI` examined names four episodes but lists maps only for the first, `e1m1` to `e1m8`.
- [ ] Report missing or incomplete game data with an error that names the files, and exit cleanly. NBlood (`af094bfa6`) crashes with a segmentation fault when no `.ART` file is found.

## Window, input and sound

Linux with Wayland only for now. Direction, restrictions and trial results: [Presentation](architecture/presentation.md#platform).

- [ ] Open a window from Bloodbath without C code, by replacing the C file of `bwl`. Decide whether to change a copy, propose it to its author, or write our own small client.
- [ ] Add captured mouse movement and fullscreen, and check key press and release.
- [ ] Try `blood-gamepad` with a real controller.
- [ ] Play a test tone without a C library. No such Blood package was found.

## Checklist for each active item

- [ ] State the observable result and current exclusions.
- [ ] Establish a baseline diagnostic, fixture or measurement.
- [ ] Add focused behavior, boundary and malformed-input tests where relevant, using synthetic or freely licensed data only.
- [ ] Record external technical references in `THIRD_PARTY.md`.
- [ ] Update documentation when facts change.
- [ ] Run `blood check` and `blood test` before completing implementation work.

## Brainstorm

- [ ] Have a separate folder, with default value but also with potential cli flag used to find game files.