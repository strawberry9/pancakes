# Ten show-off programs in CobaltC

Each is one standalone `.cb` file with its build line and extra modes in the header comment. Each checks its own results against an independent reference and exits non-zero if anything disagrees. Rerun on 2026-12-13: all ten exited 0, every build reported "lowered pathless and decided", and the 12 unit tests across five of the files passed. The files are formatted with `cobfmt`.

| File | What it is | How it is checked | Measured on this machine (4 cores) |
|---|---|---|---|
| `sat.cb` | CDCL SAT solver (watched literals, clause learning, restarts) | every model is checked against the original clauses; a small unsatisfiable case is confirmed by trying every assignment | Sudoku as SAT in 36 conflicts; 40 hard random problems in 1.2 s |
| `regex.cb` | Regex engine: parser → bytecode → Pike VM, with captures | a table of 22 cases with expected results | `(a?){160}a{160}` in about 10 ms, where a backtracking engine needs 2¹⁶⁰ steps |
| `tiny.cb` | A small language: lexer, one-pass compiler with constant folding, stack VM, disassembler | 5 programs against expected output, 5 compile-error cases | 80–100 million VM instructions a second |
| `sql.cb` | In-memory SQL: joins, GROUP BY/HAVING, aggregates, ORDER BY, LIKE, NULL | 7 query results compared with what SQLite gave for the same statements | instant |
| `pi.cb` | Digits of pi with home-made big-number arithmetic | Machin's and Størmer's formulas agree on every digit; known landmarks; digit frequencies | 20,000 digits in 0.8 s |
| `fibonacci.cb` | F(1,000,000) by fast doubling and number-theoretic-transform multiplication | schoolbook multiplication, the standard library's `BigUint`, modular residues, Cassini's identity | 208,988 digits in 0.33 s |
| `btree.cb` | Generic B-tree map with full deletion and range walks | 1,000,000 random operations against a `HashMap`, with shape invariants checked along the way | 0 wrong answers |
| `compress.cb` | DEFLATE compressor and decompressor from RFC 1951, plus a gzip tool | the standard library's inflate reads its output and it reads the library's; `gzip` reads its files and it reads `gzip`'s | 3,000 damaged files: none decoded to wrong data |
| `psort.cb` | Stable parallel merge sort where every merge round uses all threads | identical to the standard library's stable sort on six input shapes and awkward lengths | 4 million records: 512 ms on one thread, 211 ms on four |
| `perft.cb` | Bitboard chess move generator | perft counts on six standard positions, plus capture/castle/check/mate breakdowns | 119,060,324 at depth 6 from the start; about 30 million positions a second |

## Things that are weaker than the table suggests

- **`btree.cb`** is about 4× slower than `HashMap` on inserts (440 ms against 105 ms for a million keys) and 11× on lookups (439 ms against 40 ms). It wins only on range queries (736 µs against 11,075 µs for the top 1% of keys).
- **`compress.cb`** packs slowly: 3–27 MB/s on everything except the trivial all-one-byte input. Its output is slightly smaller than the standard library's on the large samples, but 39 bytes larger than `gzip -9` on `sql.cb` (10,544 against 10,505).
- **`psort.cb`** speeds up 2.4× on four cores, not 4×.
- **`sql.cb`**: the SQLite results are written into the source as expected values; SQLite is not run by the program. The three error-message cases are compared with the author's own expected wording, not SQLite's.
- **`pi.cb`** grows with the square of the digit count. `NOTES.txt` records 100,000 digits in 21 s; that was not rerun.
- **Five files have no unit tests** (`sat`, `tiny`, `sql`, `pi`, `fibonacci`); their checks are in the demonstration itself.

## Running everything

```
for f in *.cb; do cobc -o "${f%.cb}" "$f" && "./${f%.cb}" > /dev/null; echo "$f: $?"; done
for f in *.cb; do grep -q '^unittest' "$f" && cobc --unittest --run "$f" | tail -1; done
```

The slowest demonstrations are `perft` (about 12 s), `psort` (8 s) and `compress` (6 s); the rest finish in about 3 s or less.

Extra modes, from the header comments: `./perft "FEN" DEPTH`, `./compress pack FILE FILE.gz`, `./compress unpack FILE.gz FILE`, `./regex PATTERN FILE`, `./sat problem.cnf`, `./tiny prog.tiny`, `./tiny -d prog.tiny`, `./sql -`, `./pi 2000 all`, `./fibonacci 90 all`, `./psort 50000000`.
