# Verification

How to find out whether a change is right, and how to say so. [Engineering standards](engineering-standards.md#testing) says what must be tested. This document says which check proves what, and what it cannot show.

## The idea

A check is worth something only if it could have failed.

1. **State the claim**, such as "this archive lists correctly" or "nothing a player notices changes".
2. **Pick the check** that would catch it being false. Most changes need two or three.
3. **Record the state before the change.** A baseline taken afterwards proves nothing.
4. **Make one change**, run the narrowest check, read its output, then go on.
5. **See the check fail once**, by breaking the code or running it on the old code.
6. **Run the [full set](#the-full-set).**
7. **[Report](#reporting)** what passed, failed and was not run.

| The claim | What proves it |
|---|---|
| A refactoring changes nothing | [Recorded baseline](#recorded-baselines) and the existing tests |
| A commit only moves code | Comparing removed and added lines, same number of tests |
| A rule is right | Unit test, and the [reference routine](#comparing-with-the-original) |
| It behaves like the original | Values from the reference, and a played map |
| Bad input cannot crash it | [Damaged and generated input](#damaged-input) |
| It is faster | [Alternating measurements](#performance) |
| The picture is right | Rendered views, and a look at them |
| It works for a player | [A run of the game](#running-the-game) in 16:9 and 4:3 |
| The tests would notice a mistake | Breaking the code on purpose |

## The full set

```sh
blood check
blood lint
blood test
```

A cached or skipped test is not a fresh pass; the summary line of `blood test` counts both. If a check cannot run, say so. Never loosen a check, lint setting or lock file to get past it.

## Tests in the repository

* **Unit tests** sit in a sibling `*_tests.blood` file and state what a player or caller can observe.
* **Seeds.** A test that takes `(seed: u64)` runs for several seeds. Use it for rules that draw random numbers.
* **Several frame rates.** Test movement and moving sectors with time divided differently, for example 30, 60 and 144 frames per second. The result must be the same.
* **Two ways to the same answer.** Test a fast path against the slow, obvious one, such as a sector search against a search of every sector.
* **Services in memory.** `std.sys.MemFs` stands in for files, and the fixed clock and random layers for time and chance.
* **Limits on allocation.** Guard hot paths with `@budget` on a test wrapper. A change may lower such a number, not raise it.
* **Whole domains.** Where there are few inputs, test all of them. Blood's map fields are often a few bits wide, such as 1,024 channel numbers.

Unit tests use small maps built in code. They cannot show that real maps play correctly.

## Recorded baselines

The main tool for refactoring, once maps can be played:

1. Write a probe that plays maps by script, with a fixed seed: walk, turn, shoot and use things, then let the world run on.
2. Force what a walk will not reach: trigger every wall, sector and sprite that can be triggered, and send to every channel in use.
3. Every few steps, fingerprint the complete state: players, sprites, sectors, queued events and random numbers. Write one line per map.
4. Run it twice on the old code first. If the results differ, the probe is not deterministic and cannot be used.
5. Compare after each commit. **Every difference is a bug or a named exception** that you can explain.

A baseline shows that behavior is unchanged, not that it is right.

## Damaged input

* Test every decoder with empty, cut-off and altered data, wrong counts, and offsets outside the file.
* Point indexes at missing walls, sectors, sprites and extra records. Make wall loops that never close.
* Search with `blood test --fuzz`. Keep the failing case as a small test. The printed replay token reruns it.
* A damaged file must give a typed failure, never a trap, and the same one as before unless the change says otherwise.

## Comparing with the original

* Name the reference routine in the test or the code, so the next reader can find it.
* Take expected values from the reference or the running original, never from what Bloodbath does now.
* NBlood is a reconstruction with additions of its own. Check that the behavior belongs to the original; see [Reference sources](engineering-standards.md#reference-sources).
* Compare tables by script, not by eye.

## Performance

* Use `--release` builds of both versions, the same machine, window size and map, with vertical sync off.
* Alternate the runs: old, new, old, new. Two runs of one build show how much the machine varies. A smaller gain than that is no gain.
* Throw away the start, while caches and clock speeds settle.
* Find where the time goes first: `blood profile` for a program, `blood bench` for a function.
* Check the result too. Faster code must still match the baseline.
* Record map, machine and numbers. Drop a change that turns out slower.

## The picture

Draw the same view before and after with the same graphics backend, then **look at the pictures**. A clean report means nothing was left empty, not that the right thing was drawn.

## Running the game

* Build a small map for the question, with the door or switch right in front of the player. Do not commit maps that hold game content.
* Run it in 16:9 and in 4:3.
* Without a screen, use a virtual display of its own, send keys by script and look at each screenshot.
* A script cannot judge how something feels. Leave that to a person and say so.

## Checking documents

* Read each statement about the code next to the code. Look hardest at "not implemented", "yet", "for now", lists of supported things, and numbers.
* Search for names that no longer exist. Test links and headings.
* Run the commands a document gives.

## Reporting

* **Passed, failed, not run.** Name all three. "Should work" is none of them.
* **Scope:** which data, maps, machine and backend.
* **Old or new.** Run the old code to see whether a fault is yours. Put an old one in the [TODO](TODO.md), unless it belongs to the task.
* **What stays unknown.**

Afterwards, delete temporary files you made, and stop only programs you started.

## What this cannot show

* Scripted play covers little of what people do.
* One graphics card, driver or system says little about another.
* Synthetic maps do not stand in for the real game. Those checks need a contributor's own copy.
