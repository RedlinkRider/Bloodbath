# Simulation

Status: design direction. No engine code exists yet.

## The fixed step

The original's clock runs at 120 ticks per second. The game advances once every 4 ticks, 30 times per second. Bloodbath advances its rules in exactly these steps, whatever the frame rate.

* Keep times in ticks or steps, as the original does, in data and in code. Say which of the two in the name or type.
* Draw positions and heights between the last two steps, so motion looks smooth.
* Apply mouse turning to the drawn view every frame, and to the player at the next step.
* After a long stall, limit how much time is made up, so the game does not race.

Alternatives not chosen: a higher step rate, because every speed and timer would need converting and would only come close; and separate clocks for different objects, because the order of events would become arbitrary.

## Order of a step

Order is behavior: it decides who acts first. Keep it in one visible place. In NBlood's `ProcessFrame` it is: players, moving sectors and other objects in transition, queued events, animations, texture panning, sprites, then cleanup of removed ones, then sound and view effects.

## Numbers

Decided by the owner: positions, angles and speeds are integers in the original's units, as in the original. Results are then exact and the same on every machine, and values can be compared with the reference. Convert to floating point only for drawing. Give units that are easily mixed up types of their own; see [Map units](../glossary.md#map-units).

## Random numbers

* All game rules draw from one seeded generator owned by the level, at the points where the reference does.
* Effects that only affect the picture or sound use another one, so they cannot change play.
* Keep it behind one type, so the generator can be replaced.

Playing back recorded demos from the original is not a goal unless the owner decides so. It would need the exact sequence and order.

## Identity

Sprites come and go, and their slots are reused. An owner, target or saved reference MUST use a handle that stops working when its sprite is removed, never a bare slot number. Look it up at each use and handle its absence.

## Channels and events

* A trigger sends a command on a channel, and everything listening on that channel receives it. User channels are 100 to 1023; lower numbers are reserved, such as those for ending a level.
* Delayed effects wait in one event queue, ordered by time. Events due at the same time need a defined order, taken from the reference.
* Maps can build loops of triggers. They must not hang or overflow the stack.
* Unknown commands and types are kept and logged, not dropped.

## Collision and lookup

* Build lookup structures from checked map data. Test them against a plain search.
* Sectors form a graph through portal walls, not a tree. Any walk over it must remember where it has been, and must not recurse without a limit.
* A sector's floor and ceiling can slope, and sectors can move and rotate. Do not store heights or edges as if they were fixed.

## Definitions

Keep what mods may later change, such as properties, animations and damage, in definitions, not in code that asks for one particular enemy.
