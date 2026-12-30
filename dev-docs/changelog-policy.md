# Changelog and versions

Applies from the first version on. Until then there is no `CHANGELOG.md`; the Git history is enough.

## Changelog

* Keep an `Unreleased` section with what matters to a player or caller: features, fixed bugs, architecture, breaking changes, known limitations.
* Update it with the work, not at release time. Merge and reword entries as the work grows. Do not list every commit.
* Put an important limitation in the same entry as the ability it limits. Do not overstate compatibility, speed or completeness.
* A fixed bug is never dropped, only merged where it stays recognizable.
* Keep entries short: at most 40 words.
* Released entries change only to correct an error.

## Versions

* The owner decides the number, the date and whether it is published. Do not infer them from progress.
* A version ends with a commit of its own, after all others. It updates the version in `package.blood`, any version shown to players, and the changelog. Its subject is `chore(release): v0.1.0`, with that version's number.
* The owner tags that commit. Tags are not pushed without their direction.
* Write the entry from the complete difference since the last version, not from memory.
