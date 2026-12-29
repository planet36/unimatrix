# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

UniMatrix is a single-file Python 3 terminal program that simulates the "Matrix" digital-rain
effect using `curses`. Nearly all logic lives in `unimatrix.py`; the rest of the repo is
packaging metadata and font assets. Based on CMatrix — `unimatrix -n -s 96 -l o` reproduces
CMatrix's default output.

## Commands

```bash
python3 unimatrix.py            # run directly (no build step needed)
python3 unimatrix.py -h         # extended help (prints help_msg, not argparse's)
pip install .                   # install as `unimatrix` console script (entry point: unimatrix:main)
nix build                       # build via flake.nix -> default.nix
```

There is no test suite, linter config, or CI. Verifying changes means running the program in a
real terminal and watching the animation (curses requires a TTY; it will not render under piped
output). Time-box a visual check with `-t`, e.g. `python3 unimatrix.py -t 3`.

## Architecture

The program is procedural at module scope, then object-oriented inside the render loop:

1. **Module-level setup (top of file):** argparse builds `args`; `char_set` maps single-letter
   codes to character-set strings; `-l` concatenates those strings into the global `chars`,
   or `-u` / the default `'m'` set is used.  `colors_str` maps color names to curses constants,
   and `fg_keys` / `bg_keys` map key codes to color names.  These globals (`args`, `chars`,
   `start_color`, `start_bg`, `start_delay`, `runtime`) are read directly by the classes below —
   there is no config object.

2. **`_main(screen)`** (wrapped by `curses.wrapper` via `main()`): the outer `while True` loop
   rebuilds the `Canvas` on every terminal resize; the inner loop drives one animation frame per
   iteration, spawning nodes, drawing, culling expired nodes, and sleeping for `key.delay`
   in short slices (`wait_for_next_frame`) so that keys and `-t` still respond at low speeds.

3. **Core classes:**
   - `Canvas` — snapshot of screen size; owns one `Column` per every-other terminal column, plus
     the live `nodes` list and `flashers` set. Recreated on resize.
   - `Column` — a per-column countdown timer that alternates spawning `writer` and `eraser` nodes.
   - `Node` — a point descending a column. A `writer` draws characters; an `eraser` overwrites
     with spaces. `white` heads draw a bright leading char and repaint the one above in green
     (`last_char` tracks it).
   - `Writer` — owns curses color pairs (1 = fg/bg, 2 = white head, 3 = status bar) and draws the
     nodes and flashers.
   - `Status` — the top-left status message shown when a setting changes, with a countdown to clear.
   - `KeyHandler` — non-blocking `getch` loop mutating `args` and `self.delay` live; owns the
     runtime speed value. `sys.exit()` is called directly from here to quit.

## Conventions and gotchas

- Draw with `safe_addstr`, never `screen.addstr`.  Curses raises an error for text that runs off
  the screen, and also after it successfully draws the bottom-right cell.
- Runtime settings are changed by **mutating the global `args` object** (e.g. keypresses flip
  `args.asynchronous`, `args.no_bold`). New toggleable options should follow this pattern.
- **Speed vs. delay are inverted:** user-facing "speed" (−999..100) is stored internally as a
  `delay` in ms (`delay = (100 - speed) * 10`); higher delay = slower.
- The help text exists in **two places** that must be kept in sync: the `help_msg` string in
  `unimatrix.py` and the "Manual" section of `README.md`. `-h` prints `help_msg`.
- The Klingon sets `'p'` and `'P'` in `char_set` look like empty strings in most editors and
  terminals, but they hold private-use code points (from U+F8D0) that need a font from
  `klingon_fonts/` to display.  Take care not to drop them when editing those lines.
- `version` differs across `setup.py` (0.1.0) and `default.nix` (1.0.0); there is no single source
  of truth for it.
