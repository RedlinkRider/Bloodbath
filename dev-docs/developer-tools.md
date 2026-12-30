# Developer tools

Tools for making Bloodbath, not for playing it: listings, reports, measurements and pictures of a view. None exist yet; candidates are in the [TODO](TODO.md).

## Rules

* Tools use the same public interfaces as any other caller. If one needs a workaround, improve the library.
* Libraries never depend on tools or samples.
* Tools run without a window wherever possible, so tests and agents can use them.
* Output is plain and stable, so two runs can be compared.
* A tool reports facts about game files. It does not write their content into the repository.
* Switches that change how the game runs for development share one prefix, are off by default and do one thing each.
* Player options stay in the application. Moving or renaming one needs the owner's approval.
* A sample teaches one task, works as written and is easy to follow for someone new to Blood.
* Document each tool here: what it answers, how to run it and what it cannot show.
