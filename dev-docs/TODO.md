# Working TODO

This is Bloodbath's mutable development queue. Add, remove, reorder, split and expand items whenever implementation evidence changes the useful next steps. It is not a release plan, compatibility promise or permanent record.

Keep near-term items concrete. Keep distant items coarse until their prerequisites and architecture are understood. Completed items should normally be removed; significant completed work belongs in Git history.

## Implementation plan

Work through these in order. Expand a step only when it becomes active.

- [ ] Draw the map in 3D and walk around in it. `bloodbath dev view` draws walls, masked walls, floors, ceilings, the sky and sprites.
  - [ ] Apply the shade and palette of a mirror to what it shows. Both are 0 in the shareware.
  - [ ] Draw what one sees through linked walls (`kWallStack` in NBlood). The shareware has none.
  - [ ] Color the view under water, and let it wave.
  - [ ] Move doors, lifts and sliding walls to their starting position when a map starts (`trInit` in NBlood). They now show where the map file has them, so a secret bookcase near (-30460, 22112) in E1M2 stands open.
  - [ ] Draw 3D models (voxels), such as weapons, keys and chairs. Their pictures stand in for them.
  - [ ] Walk around, once there is a window.
- [ ] Add channels, the numbered messages map objects send each other, and use them for doors, switches and lifts.
- [ ] Add weapons, enemies, sound and menus.
- [ ] Read version 7 maps, which are scrambled. Needs the full game's files to test with. Only version 6 is read so far.

## Mandatory for next release

- [ ] Support the shareware release of Blood as game data, alongside the full game. NBlood's README lists only the files of Blood 1.21, and the shareware set differs from it.
  - [ ] Find out which files the shareware release ships in full, and its exact version. Its tile file is `SHARE000.ART` instead of `TILES000.ART` to `TILES017.ART`.
  - [ ] Detect which release the player's files belong to.
  - [ ] Offer only the content that is present. The `BLOOD.INI` examined names four episodes but lists maps only for the first, `e1m1` to `e1m8`.
- [ ] Report missing or incomplete game data with an error that names the files, and exit cleanly. NBlood (`af094bfa6`) crashes with a segmentation fault when it finds no `TILES000.ART`, as with the shareware release.

## Window, input and sound

Linux with Wayland only for now. Direction, restrictions and trial results: [Presentation](architecture/presentation.md#platform).

- [ ] Catch the mouse and add fullscreen. Both need a change in `bwl`: propose it to its author, or keep our own copy.
- [ ] Make `bloodbath dev fly` less clunky, as the owner asked after trying it.
  - [ ] Look around with the mouse without holding a button. Needs the mouse caught, see above.
  - [ ] Add a noclip key, to fly through walls, floors and ceilings. Decide what to show while the eye is outside every room, where there is nothing to draw from.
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