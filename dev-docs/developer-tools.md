# Developer tools

Tools for making Bloodbath, not for playing it: listings, reports, measurements and pictures of a view. They live in the `devtools` package and run as `bloodbath dev TOOL`. Candidates for more are in the [TODO](TODO.md).

## Tools

`bloodbath dev --help` lists them, and `bloodbath dev TOOL --help` explains one. A tool ends with status 0, with 1 after a failure, which names the file, and with 2 if it was called wrongly.

* **`bloodbath dev rff FILE`** lists an RFF archive: its version, and the type, name, size, position and number, if any, of each entry. It reads only the directory, so it does not show whether the contents are undamaged.
* **`bloodbath dev tile GAME_DIR TILE OUT.png`** saves a tile as a picture, in the colors of the game's main palette. It finds the tile and archive files in `GAME_DIR` whatever the case of their names, and replaces an existing `OUT.png`. See-through pixels stay see-through, also in full-screen pictures, where the game shows them black. It does not show shading, recoloring or animation. The pictures are game content: never commit them.
* **`bloodbath dev map GAME_DIR MAP OUT.png`** draws a map from above, such as `E1M1`, and replaces an existing `OUT.png`. Solid walls are white and portal walls red. Green squares are player starts, orange ones dudes and blue ones items, wherever they are placed for any skill or game type; the line on a start or dude shows where it looks. Other sprites are not drawn. The longest side always has the same length, so the scale differs between maps. Parts of a map that lie above each other overlap. The pictures are game content too.
* **`bloodbath dev view GAME_DIR MAP OUT.png`** saves what one sees from a place in a map, and replaces an existing `OUT.png`. It looks from where player 1 starts, from another start with `--start 2` to `8`, or from any place with `--at X,Y,Z`; `--angle` turns the view and `--size 960x720` sets its size, and `--skill` from 1 to 5 chooses the difficulty, 3 without it, as some things are there only at some of them. It shows a game of a single player. It prints the place, so one can go on from there with `--at`. It draws walls, floors and ceilings with their pictures and darkness, masked walls such as fences, the sky, and sprites. The rooms seen through links and mirrors are missing, and doors and lifts show where the map file has them. The pictures are game content too.
* **`bloodbath dev fly GAME_DIR MAP`** shows a map in a window, with the same options as `dev view` for the place, direction, size and difficulty. It needs Linux with Wayland. The picture always fills the window, so a larger window shows more pixels. W, A, S and D fly, Space and C go up and down, Shift is faster. The arrow keys look around, and so does the mouse while its left button is held. 1 to 8 jump to where that player starts, and Esc closes. The eye stays inside the map, but nothing else stops it. Down through a linked floor or a water surface it comes out in the room below, and up again in the one above. On closing, the tool prints the place as options for `dev view`; how far the eye looked up or down is not among them. The window has no title bar; on KDE, hold Meta to move it with the mouse.

## Rules

* Tools stay apart from the game. They sit behind the word `dev`, never among the player's options, and the game reaches them in one place only. The game never depends on what a tool does.
* Tools use the same public interfaces as any other caller. If one needs a workaround, improve the library.
* Libraries never depend on tools or samples.
* Tools run without a window wherever possible, so tests and agents can use them.
* Output is plain and stable, so two runs can be compared.
* A tool reports facts about game files. It does not write their content into the repository.
* Switches that change how the game runs for development share one prefix, are off by default and do one thing each.
* Player options stay in the application. Moving or renaming one needs the owner's approval.
* A sample teaches one task, works as written and is easy to follow for someone new to Blood.
* Document each tool here: what it answers, how to run it and what it cannot show.
