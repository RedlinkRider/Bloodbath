# Glossary

Use these terms in code, documents and commit messages. They follow the original game, the Build engine and their community. Do not invent a name for something that already has one. Add a term before using it; ordinary programming words need no entry.

Names in code font are identifiers in NBlood, given as a reference.

## The engine and the map

* **Build.** Ken Silverman's engine, which the game is built on.
* **Sector.** A room or part of one: a closed outline of walls with a floor and a ceiling. Close to Doom's sector, but the floor and ceiling can slope.
* **Wall.** One edge of a sector. It names the next wall of its loop (`point2`).
* **Portal wall.** A wall shared with another sector, which one can see and walk through (`nextsector`). Often called a red wall, after its color in the editor.
* **Sprite.** Any object placed in a sector: enemies, items, decorations, markers. Close to Doom's thing. It can face the viewer, or lie flat on a wall or floor.
* **Masked wall.** A portal wall with a picture that has see-through parts, such as a fence.
* **Mirror.** A wall that shows its own room the wrong way round. Like a link one can see through, it is marked by tile 504 (`kMirrorTile`).
* **Eye.** The place, height and direction from which a view is drawn.
* **Slope.** The tilt of a floor or ceiling (`floorheinum`, `ceilingheinum`).
* **Parallax.** A floor or ceiling drawn as distant sky.
* **Type.** The number that says what a sector, wall or sprite is. The Build field is called `lotag`.
* **Extra data.** Blood's additional record for a sector, wall or sprite, such as its channels and state (`XSECTOR`, `XWALL`, `XSPRITE`). Not every object has one.
* **Status list.** The group a sprite belongs to, such as items, projectiles or dudes (`kStatItem`, `kStatDude`).
* **Marker.** An invisible sprite that gives a place to something else, such as a start or the axis of a turning sector.
* **Stack, link.** A pair of markers joining two sectors so that one seems to be above the other. Water and goo surfaces work the same way.

## Map units

* **x, y.** Position in the plane.
* **z.** Height. It grows **downwards**, and is 16 times finer than x and y.
* **Angle.** 2,048 steps to a full turn.

## Triggers

* **Channel.** A number that connects senders and listeners. User channels are 100 to 1023; lower ones are reserved.
* **TX, RX.** The channel an object sends on, and the one it listens on (`txID`, `rxID`).
* **Command.** What is sent: off, on, toggle, lock and so on (`kCmdOn`).
* **State.** Whether an object is off or on.
* **Busy.** How far an object is between off and on, such as a door halfway open.
* **Trigger flags.** What sets an object off: push, touch, impact, vector, sight, proximity, enter, exit.
* **Vector.** A shot that hits at once, without a flying projectile. Doom calls it hitscan.
* **Event queue.** The list of commands and callbacks waiting for their time (`evProcess`).

## Creatures and objects

* **Dude.** Any living creature, enemies and players included.
* **Thing.** An object with physics and health, such as a barrel. **Not** Doom's meaning of the word.
* **Item, weapon, ammunition.** What a player picks up.
* **Projectile.** A flying shot. The original says missile.
* **Gib.** Flying pieces of something destroyed.

## Resources

* **RFF.** The archive format of `BLOOD.RFF`, `GUI.RFF` and `SOUNDS.RFF`.
* **ART.** A file of tiles.
* **Tile.** One picture, known by its number (`picnum`).
* **PAL.** A palette of 256 colors.
* **PLU.** A table that maps palette colors for each shade, for darkness and recoloring.
* **TLU.** The blend table: which color comes out where one shines through another. The first of the two counts for more.
* **CLU.** A table that maps values to palette colors, used by the fire effect.
* **Shade.** How dark something is drawn, before distance darkens it further.
* **Visibility.** How fast it gets dark with distance. Higher is darker.
* **Voxel, KVX.** A solid model of small cubes, and its file type.
* **SEQ.** An animation of a sprite, wall, floor or ceiling, frame by frame.
* **QAV.** A screen animation, such as the weapon in hand.
* **SFX, RAW.** A sound's definition, and its samples.
* **INI.** The file that describes episodes and levels.

## Time

* **Tick.** 1/120 of a second, the unit of the original's clock.
* **Step.** One advance of the game: 4 ticks, 1/30 of a second. The original calls it a frame, which we keep for drawn pictures.

## Bloodbath's own terms

Kept apart from the above. Never give one of our ideas an established name.

* **Release.** Which edition of the game the player's files are.
* **Store.** The part that mounts files and finds resources.
* **Quirk.** An oddity of the original kept on purpose.
