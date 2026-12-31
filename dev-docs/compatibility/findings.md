# Findings log

Damaged game data, limits of our readers, and wrong readings of formats or map geometry. Keep an entry after the problem is fixed, so later changes know why the code is as it is.

Never include game content. Give only what is needed to find the case in one's own copy. Newest first.

## Entry format

```markdown
### YYYY-MM-DD: What went wrong, in one line

- Observed with: file, release and map, or "generated".
- Symptom:
- Cause:
- Recovery: what the code does now, and what it still refuses.
- Regression: the test that covers it.
- Scope: what was checked, and what was not.
```

## Findings

### 2026-12-31: Pictures of odd height sat at the wrong place

- Observed with: the sky of every shareware map, against NBlood at the starts of `E1M3` and `E1M4`; then found in the code for walls too.
- Symptom: the sky lay 4 rows too low.
- Cause: walls and skies count their vertical offset in 256ths of the rows after which a picture repeats. The original takes the next power of two for that, 512 for a sky of 400 rows. Rows the picture does not have show its next columns.
- Recovery: we do the same (`repeat_rows` and `color_upright` in `render/paint.blood`).
- Regression: `render/sky_tests.blood` and `render/wall_tests.blood`.
- Scope: seen in the sky. On walls taken from NBlood's code (`setup_globals_wall2`), not compared by eye; 15 walls of the shareware maps have such a picture and an offset.

### 2026-12-31: Our views were a quarter too tall

- Observed with: every map, before the first comparison with NBlood.
- Symptom: floors and ceilings lay further from the horizon than in NBlood.
- Cause: we took the original's scale to be the same in both directions. It gives 128 rows of height for 160 columns of width. Our check in Python did not notice, as it used the same wrong number.
- Recovery: corrected, together with the horizon, which lies above the middle.
- Regression: the tests of `render/view_tests.blood` work out the rows by hand.
- Scope: five maps compared with NBlood's classic renderer.

### 2026-12-31: The shareware tile file gives a wrong number of tiles

- Observed with: `SHARE000.ART`, shareware release.
- Symptom: the header says 3,996 tiles, but the tables hold 4,096, for tiles 0 to 4095.
- Cause: the number in the header is not kept up to date. NBlood ignores it too (`artReadHeader`).
- Recovery: we take the number of tiles from the first and last tile number.
- Regression: the files built in `resources/art_tests.blood` give a wrong number on purpose.
- Scope: with 4,096 entries, the tables and pixels end exactly at the end of the file. No other release was checked.

### 2026-12-30: A set of game files without tiles crashes NBlood

- Observed with: a contributor's files, the shareware release; NBlood `af094bfa6`.
- Symptom: segmentation fault right after "Initializing dynamic fire".
- Cause: NBlood looks only for `TILES000.ART` and so on, while the shareware tiles are in `SHARE000.ART`. An earlier version of this entry wrongly said that the set had no `.ART` file. Loading tiles reports success although none were found. The fire effect then writes to tile 2342, which has no memory. Read from two core dumps and `tileInit` and `DoFireFrame`. Confirmed on 2026-12-31: with `SHARE000.ART` copied to `TILES000.ART`, NBlood starts, and the five maps tried (`E1M2`, `E1M3`, `E1M4`, `E1M6`, `E1M8`) open.
- Recovery: none in Bloodbath yet. It must report the missing files by name; see the [TODO](../TODO.md#mandatory-for-next-release).
- Regression: none yet.
- Scope: NBlood on Linux only.
