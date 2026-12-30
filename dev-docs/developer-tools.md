# Developer tools

Tools for making Bloodbath, not for playing it: listings, reports, measurements and pictures of a view. They live in the `devtools` package and run as `bloodbath dev TOOL`. Candidates for more are in the [TODO](TODO.md).

## Tools

`bloodbath dev --help` lists them, and `bloodbath dev TOOL --help` explains one. A tool ends with status 0, with 1 after a failure, which names the file, and with 2 if it was called wrongly.

* **`bloodbath dev rff FILE`** lists an RFF archive: its version, and the type, name, size, position and number, if any, of each entry. It reads only the directory, so it does not show whether the contents are undamaged.
* **`bloodbath dev tile GAME_DIR TILE OUT.png`** saves a tile as a picture, in the colors of the game's main palette. It finds the tile and archive files in `GAME_DIR` whatever the case of their names, and replaces an existing `OUT.png`. See-through pixels stay see-through, also in full-screen pictures, where the game shows them black. It does not show shading, recoloring or animation. The pictures are game content: never commit them.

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
