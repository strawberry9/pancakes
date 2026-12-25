# Ten games and toys in CobaltC

Each is one standalone `.cb` file with its build line and arguments in the header comment. Five are animations drawn in the terminal, five are things to play. All ten compile cleanly, `cobc -v` reports "lowered pathless and decided" for each, and the files are formatted with `cobfmt`.

| File | What it is | Try |
|---|---|---|
| `sand.cb` | Falling-sand world: sand, water, oil, plants that drink water, lightning, fire and smoke | `./sand` |
| `mandelzoom.cb` | Mandelbrot dive to 10 billion times magnification, each frame rendered by 16 threads on disjoint bands of one picture (`slice_parts`) | `./mandelzoom`; a third argument of 2 or 3 picks another spot |
| `raymarch.cb` | Ray-marched 3D scene with soft shadows and floor reflections, also threaded | `./raymarch` |
| `maze.cb` | Wilson's algorithm grows a uniformly random maze, a flood colours it by distance, then the shortest path is traced | `./maze` |
| `wfc.cb` | Wave function collapse: learns 3×3 patches from a 16×16 sample and invents a larger picture from them | `./wfc` (islands), `./wfc 2` (circuits) |
| `reversi.cb` | Bitboard Reversi with an alpha-beta opponent that plays the last 12 moves exactly | `./reversi`, `./reversi demo` |
| `dungeon.cb` | Roguelike: three dug levels, lamp-lit field of view, monsters that hunt you, and a bot that can play it | `./dungeon`, `./dungeon demo` |
| `sudoku.cb` | Makes unique-solution puzzles, grades them by human techniques, and solves any 81-character puzzle | `./sudoku`, `./sudoku hard` |
| `bullscows.cb` | Bulls and Cows with a solver that picks the most informative guess, and tells you how many bits each of your guesses earned | `./bullscows`, `./bullscows stats` |
| `lighthouse.cb` | An original text adventure with a tide that comes and goes and a deadline | `./lighthouse`, `./lighthouse demo` (spoilers) |

Build any of them with `cobc -o NAME NAME.cb`.

## What was checked, and what was not

On 2026-12-13 every file was rebuilt and run once in a mode that needs no typing; all exited 0:

- `./bullscows stats`: over all 5,040 codes the solver averages 5.257 guesses and never needs more than 8.
- `./dungeon demo 0 N` for N = 1 to 40: the bot won 28 of the 40 dungeons.
- `./reversi demo`, `./lighthouse demo` (solved in 24 turns), `./sudoku 7`, `./sudoku hard`: each ran to its end; both sudoku puzzles report a single solution.
- `./maze 0 5`, `./wfc 1 0 42`, `./wfc 2 0 42`, `./sand 100 0 7`, `./mandelzoom 20 0`, `./raymarch 20 0`: each drew its frames and finished.

Not checked that day: the pictures themselves, and the interactive modes (`./bullscows`, `./bullscows think`, `./dungeon`, `./reversi`, `./lighthouse`), which need someone typing. `NOTES.txt`, written when the games were, says the animations' frames were checked then by converting the output to images, not by watching a live terminal.

None of the ten has unit tests. Unlike the programs in `showoff/`, `network/` and `algorithms/`, they do not check their own results against a reference.

## Things to know before running

- **Terminal:** the five animations draw with 24-bit colour half-blocks and want a truecolor terminal about 100–120 columns wide and 32 rows tall.
- **Input is line-based:** the standard library has no raw keyboard mode, so the games take typed commands followed by Enter. In `dungeon` several moves can go on one line, such as `dddds`.
- **Threads:** `mandelzoom` always starts 16 threads and `raymarch` 12, whatever the machine has; this one has 4 processors.
- **Pacing:** `./lighthouse demo` pauses between turns and takes about 17 s. The animations take a pause in milliseconds as their second argument; 0 runs them flat out.
