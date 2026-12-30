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

### 2026-12-30: A set of game files without tiles crashes NBlood

- Observed with: a contributor's files, probably the shareware release, without any `.ART` file; NBlood `af094bfa6`.
- Symptom: segmentation fault right after "Initializing dynamic fire".
- Cause: loading tiles reports success although none were found. The fire effect then writes to tile 2342, which has no memory. Read from two core dumps and `tileInit` and `DoFireFrame`; not retested with the tiles in place.
- Recovery: none in Bloodbath yet. It must report the missing files by name; see the [TODO](../TODO.md#mandatory-for-next-release).
- Regression: none yet.
- Scope: NBlood on Linux only.
