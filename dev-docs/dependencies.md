# Dependencies

## Blood first

Decided by the owner. Look in this order:

1. `std` and Blood's own packages (`blood pkg search`);
2. packages by others, written in Blood;
3. our own Blood code.

A package that brings some C code is fine if it helps; the owner decided this for `bwl`. Say so when proposing one, and ask before adding a C library such as SDL. Calling the operating system from Blood is fine. Look inside a package before trusting the words "pure Blood".

## Adding one

Before adding one, check and record:

* what it does for us that `std` does not;
* its license, and whether it fits GPL-3.0-or-later;
* maintenance and maturity. Many of Blood's own packages are marked early; say so as a risk;
* platforms it supports, and what it brings along;
* the host access it asks for. Grant only the `caps` it needs, and question a file reader that wants the network;
* whether it needs C code (`allow_ffi`), which gives up Blood's safety there.

Pin Git dependencies to a tag or full commit. Commit `package.lock`. Record what we include in [THIRD_PARTY.md](../THIRD_PARTY.md). Do not add one that breaks a supported platform without the owner's decision.

## In use

* **`image`** (Blood's own, 0.1.0), in `devtools` only: writes PNG, which `std` cannot. MIT, which fits GPL-3.0-or-later. Written in Blood, without dependencies, C code or access to the computer (`caps: []`). Its version follows the compiler's, so it changes with it.

* **`bwl`**, in `devtools` only: the window, keyboard and mouse on Wayland. MIT. We use its client window and nothing else of it.
  * Written in Blood, apart from one C file of 587 lines that passes file descriptors to the desktop (`allow_ffi`). It does not use `libwayland`.
  * Early: version 0.1.0 without a release tag, so it is pinned to the commit `c3d0e6f`. Large: 47,000 lines with its tests, most of them for writing a desktop.
  * Blood checks a package as a whole, so it needs `caps` for the clock, environment, files, network (the socket), random numbers and terminal, although the window uses only the environment and the socket.
  * Linux on x86-64 only. It brings Blood's own `xml` package.
  * Its window cannot catch the mouse, go fullscreen or ask for a title bar.

## Upgrading one, or the compiler

1. **Say why.** A fix, a needed feature, or maintenance. Reproduce the problem or measure on the old version first.
2. **Read what changed** over the whole range. Look past compile errors, at defaults, stricter checks, error behavior and file formats. For the compiler, see `blood guide upgrading`.
3. **Keep it alone.** No unrelated changes or optional new features in the same commit. Read the lock file's differences for surprises.
4. **Verify what we use it for.** Run the narrow check, then the full set. For graphics, sound or input, run the real program.
5. **Decide.** If it does not deliver what step 1 promised, leave it and record why.

The README's minimum Blood version changes with the compiler we need.
