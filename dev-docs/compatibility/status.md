# Compatibility status

How to state what works, without turning a plan or a successful start into a claim.

## Current status

Nothing can be played. Every release, map and feature is **Untested**, except:

| What | Status | Evidence and limits |
|---|---|---|
| Reading `BLOOD.RFF`, `GUI.RFF` and `SOUNDS.RFF` of the shareware release | **Implemented** | 2026-12-31: names, sizes and checksums of all 636, 7 and 1,196 entries match a separate reading in Python. Says nothing about understanding what the entries hold |
| Reading `SHARE000.ART` and `BLOOD.PAL` of the shareware release | **Implemented** | 2026-12-31: sizes, animation data and pixel checksums of all 2,897 tiles, and all 256 colors, match a separate reading in Python. Offsets, number of frames and viewing sides are understood; the kind and speed of animations are not used yet |
| Reading maps `E1M1` to `E1M8` of the shareware release | **Partial** | 2026-12-31: the outline and look of every sector, every wall and the place, angle, type and look of every sprite match a separate reading in Python, and all checksums are right. Of the extra data only a sprite's state, the difficulties and games it is absent from, and its first number are read; channels are not. Version 7 maps are refused |
| Drawing walls, masked walls, floors, ceilings, the sky and sprites of `E1M1` to `E1M8` of the shareware release | **Partial** | 2026-12-31: no pixel stayed empty in 2,532 views from all starts and dudes, and about 4 million sampled pixels show the same surface as a separate calculation in Python. Pictures are not animated. Doors, lifts and sliding walls show where the map file has them, not where the game moves them at the start. 3D models are not drawn. The rooms behind links and the two mirrors of `E1M3` are: no pixel stayed empty in 9,780 views next to all 35 links, from above and below, and in 1,280 at the mirrors, and both mirrors and six views near links agree with NBlood by eye. Compared with NBlood `af094bfa6` in its classic renderer at the starts of `E1M2`, `E1M3`, `E1M4`, `E1M6` and `E1M8`, and at places with lying and translucent sprites in `E1M1`, `E1M2`, `E1M3` and `E1M7`, by eye, with 3D models switched off and NBlood's rounded proportions: surfaces, sprites, pictures and shade steps agree, apart from what is listed as missing and the moving ground of `E1M3`. NBlood is brighter, by a brightness setting we do not have. The DOS game itself was not compared |

## Target

Decided by the owner:

* The **shareware release** comes first. "The original" means that release until it works. Its exact version and files are [still to be found out](../TODO.md#mandatory-for-next-release).
* The full game, Blood **1.21**, comes next. NBlood follows 1.21, so check whether the shareware release differs before relying on it.
* Platform: **Linux with Wayland**. X11, Windows and macOS are Unsupported for now. See [Presentation](../architecture/presentation.md#platform).
* Cryptic Passage, community maps and features added by other ports come later.

## Status words

| Status | Meaning |
|---|---|
| **Implemented** | Works as defined, shown by a test or a recorded manual check |
| **Partial** | Some cases work. Name both what does and what does not |
| **Unsupported** | Left out on purpose. Say what the player sees instead |
| **Untested** | No sufficient evidence. Do not infer it from nearby work |
| **Blocked** | Cannot go on. Say what is missing |
| **Regression** | Worked before, with evidence, and fails now |

"Planned" and TODO items are direction, not status.

## Scope

Claim the narrowest thing the evidence covers: a release, a map, a feature, a platform. One map says nothing about another. Decoding a map correctly is not playing it correctly, and neither is drawing it correctly.

## Evidence

An entry other than Untested keeps enough for someone else to judge it:

* the input and where it came from, without including game content;
* Bloodbath's revision, and platform and backend where they matter;
* what was done, what was expected and what happened;
* the test, picture or record that supports it;
* limits and known deviations.

Update the status in the change that alters it. Do not remove a limitation because the usual case works.

## Quirks

An oddity of the original that some maps rely on may get a switch, with the original's behavior as the default. List each here: name, what it does, the routine it follows, and the matching switch in other ports, if any.

None yet.

## Before claiming something

1. Which exact input, behavior and platform does it cover?
2. Can someone else check the evidence lawfully?
3. What nearby is untested or missing?
4. Are fallbacks, messages and risks of lost data mentioned?

If an answer is missing, use Untested, Partial or Blocked.
