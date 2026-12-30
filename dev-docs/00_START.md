# Start here

Read this before working on Bloodbath. It gives the principles and says which document to read for which task.

In these documents "Blood" means the programming language, and "the original" or "the game" means the 1997 game.

## Documents

Always:

* [AGENTS.md](../AGENTS.md): working rules, licensing and approvals.
* [Engineering standards](engineering-standards.md): code, tests, commits, documentation, provenance.
* [Verification](verification.md): which check proves which claim, and how to report it.
* [Glossary](glossary.md): the terms to use in code and documents.
* [Working TODO](TODO.md): the plan and the queue.

By subject:

* [Architecture overview](architecture/overview.md): the layers, who owns what, and how a game step becomes a picture.
* [Resources](architecture/resources.md): archives, lookup, decoding, loading.
* [Game content](architecture/game-content.md): releases, map versions and rules, kept apart.
* [Simulation](architecture/simulation.md): the fixed step, random numbers, identity of objects, channels.
* [Presentation](architecture/presentation.md): window, rendering, screens, sound and command line.
* [Saved games](architecture/saved-games.md): what a save holds.
* [Compatibility status](compatibility/status.md): how to state what works.
* [Findings log](compatibility/findings.md): damaged data and wrong readings of formats.
* [Research](research.md): investigations and measurements.
* [Library interfaces](library-interfaces.md): designing what other packages call.
* [Dependencies](dependencies.md): adding and upgrading.
* [Developer tools](developer-tools.md): tools for us, not for players.
* [Changelog and versions](changelog-policy.md).

The architecture documents describe intended design. Most of it does not exist yet; each document says what does, and nothing else in them is a claim that something works. When code lands, its change updates them to say what exists.

## Principles

* **Blood first.** Write what is natural in Blood. Do not bring over C, C++ or Rust habits in Blood syntax.
* Value correctness, maintainability, performance and long-term coherence.
* **Keep the game's identity.** Reproduce how it plays without inheriting its technical limits. Matching the original software renderer pixel by pixel is not a requirement.
* **Performance is a goal**, reached by measuring, not by guessing.
* Gameplay and development abilities come before customization.
* Design so that saved games, mods, larger maps and better rendering stay possible, but build only what is needed now. Avoid early abstractions.
* **Stay independently designed.** Use libraries where they clearly help. Do not adopt a general-purpose game engine.
* When something goes wrong for a player, help them find the file or missing feature involved.

## Making decisions

For a significant technical decision:

1. Compare several workable approaches.
2. Weigh immediate and long-term consequences.
3. Name the assumptions and limits.
4. Recommend one, with the reason.
5. Record it in the document of its subject, with the alternatives and the date.

Keep established requirements, proposals and experiments apart. A proposal is not a requirement until the owner approves it. Respect earlier decisions, but reopen one when there is new evidence. Do not make a commitment that is hard to undo without discussing it.
