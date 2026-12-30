# Game content

Status: design direction. No engine code exists yet.

Keep these layers apart. One does not tell you the other.

| Layer | Scope | Example |
|---|---|---|
| Release | The player's base files | Shareware, 1.21, One Unit Whole Blood |
| Campaign | A set of episodes | `BLOOD.INI`, or Cryptic Passage's `CRYPTIC.INI` |
| Map version | One map's record layout | Version 6 or 7 |
| Map feature set | One map's needs | Original, or a port's "modern" additions |
| Rules | How the world behaves | The original's, with single quirks switched |

A map from one place can run over base files from another, so version and features belong to the map, not to the release.

## Identifying the release

Decide before mounting add-ons, in this order. A step that finds exactly one answer decides; none goes on to the next; several is reported as unclear.

1. **Checksum** of known files.
2. **File names** present, such as which tile files exist.
3. **Contents**, such as which maps the archive holds.

The result says which episodes, tiles and sounds to expect. Offer only what is present. Log which step decided. A failed identification names what was missing.

## Keeping feature sets apart

Ports add features the original lacks, and some change how old ones work.

1. **Content has an origin.** Each type number, field or command is recorded as original or as the addition of a named port.
2. **One gate lets it in**, when the map loads. What a map does not ask for is left out and logged, so the engine needs no checks of its own.
3. **Rules are asked for by name**, such as "do corpses block", never by comparing versions across the code.
4. **New behavior has a place of its own**, which shared code enters at one point. The path of everything else stays as it was.

Support for one feature set MUST NOT change play under another.

## Failure

If a map's version or features are unsupported, refuse it with an error naming the map and the missing part. Never treat an unknown trigger or type as if the map had none: keep its number and report it.
