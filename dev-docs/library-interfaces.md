# Library interfaces

For everything that one package offers to another. Judge it by a caller's whole task: can they find the operation, give it valid input, see what it costs and recover from failure, using only the public documentation?

## Finding and calling

* Follow `blood guide naming`: `as_*` borrows, `to_*` returns an owned value, `into_*` consumes, `from_*` builds or validates. Do not repeat the package name in a function name.
* Put an operation on the type it belongs to.
* Mark exports `pub` and everything else `priv`. Bare items are public.
* Use the [glossary](glossary.md)'s terms.

## Valid input and cost

* Give numbers that are easily mixed up types of their own: sector, wall and sprite numbers, tile numbers, ticks and steps, map units.
* Prefer named options to several `bool` parameters.
* Check values where they enter. Keep fields private if changing them could break a rule; plain records may be open.
* Borrow what the caller keeps. Return results directly. Where a caller supplies a buffer, say whether it is overwritten and what it holds after a failure.
* Declare services with `needs`. Do not hide file or clock access.

## Failure

* Let callers tell recoverable failures apart by type, without reading text.
* Say what stays unchanged after a failure.
* Name traps a caller can cause, and state the condition as `requires` where possible.

## Documentation

* Start each package with its purpose and a minimal example.
* Explain units, order of calls, changes of state, and when a handle stops being valid.
* Show an example that runs as a test where possible.

## Changing an interface

1. Find the callers with `blood show NAME --callers`.
2. Keep the old way while callers need it, or move them all in the same series.
3. Keep plain renames in a commit of their own.
4. Exercise the change from an independent caller, including a failure.
5. Record exceptions to these rules with their reason.
