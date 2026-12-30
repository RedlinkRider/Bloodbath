# Saved games

Status: design direction. No engine code exists yet.

## What a save holds

What play can change in one level, and what it takes to load the same map again:

* the campaign, map, difficulty, options, and checksums of the map and files;
* sprites with their extra data, handles and animations;
* sectors and walls: state, position, light, and whether a trigger is used up;
* queued events, with their time and order;
* players: body, inventory, weapon, keys;
* the position of the random generator, and the level's time and counters.

Geometry, lookup structures and pictures are not saved. Loading starts the map as a new game does and puts the saved state over it, so there is no second way to start a level.

**The test:** a level played on after loading must match, step by step, the same level played on without saving.

## Rules

* Save between steps only, so nothing half done has to be stored.
* Begin the file with a format number. Refuse another number with a message.
* Store names or fixed numbers, never the position of an enum variant, which can change.
* A save is untrusted input. A damaged or unfitting one leaves the running game as it is and says so.
* If the map differs, say which files are expected. If only other files differ, load with a notice.
* Write to a temporary name, then rename, so a failed write never costs an older save.
* Loading saves of the original is not a goal unless the owner decides so.
