# Ten famous algorithms in CobaltC

Each is one standalone `.cb` file: the algorithm, a demonstration that runs with no arguments, and unit tests. Every demonstration checks its own results against something that does not share the algorithm's code, and exits non-zero if anything disagrees. On the final run after formatting, all ten exited 0, every build reported "lowered pathless and decided", and the 35 unit tests passed.

| File | The algorithm | What it is checked against | Measured here (4 cores, one used) |
|---|---|---|---|
| `fft.cb` | Fast Fourier Transform (Cooley–Tukey, in place), with Bluestein's method for lengths that are not powers of two | the n² definition for every length 1–70 and some larger; a 40,000-digit product against the standard library's big integers | 1,048,576 points in 227 ms; two 20,000-digit numbers multiplied in 3.7 ms |
| `astar.cb` | Dijkstra's algorithm, A*, and Dijkstra from both ends, on one binary heap | Bellman–Ford on 2,309 pairs of points in 200 random maps; every path re-added edge by edge | 1500 × 1500 map: Dijkstra settles 1,096,878 cells (180 ms), A* 261,149 (48 ms), both ends 663,151 (149 ms) |
| `maxflow.cb` | Maximum flow by Dinic's algorithm, with bipartite matching and image clean-up as uses | a cut of equal capacity for every flow (the max-flow min-cut proof); Edmonds–Karp; every assignment / every picture on small cases | 200,002 nodes and 1,192,000 pipes in 1.1 s; 4.5 ms where Edmonds–Karp takes 1.4 s |
| `simplex.cb` | The simplex method in exact fractions, two phases, Bland's and Dantzig's rules | a dual solution, Farkas vector or unbounded ray checked from the problem alone; every corner enumerated on 2,000 random problems | Beale's problem cycles under Dantzig's rule after 6 pivots; Klee–Minty in 12 dimensions takes it 4,095 pivots, Bland's rule 465 |
| `rsa.cb` | RSA with its own big numbers: Miller–Rabin, Montgomery multiplication, CRT, PKCS #1 v1.5 signatures | the standard library's `BigUint`; a sieve; known primes and pseudoprimes; OpenSSL (see below) | a 2048-bit key in about 250 ms; private operation 2.2 ms with CRT, 8.4 ms without |
| `suffix.cb` | Suffix array in linear time (SA-IS), common prefixes (Kasai), Burrows–Wheeler transform, backward search | a merge sort of the suffixes; a linear-time validity check; every text over two letters up to length 13; pattern counts by scanning | 4 MB of prose indexed in 1.4 s; 20,000 pattern counts in 130 ms; a million repeated letters in 38 ms |
| `diff.cb` | Myers' shortest edit script in linear space, printed as a unified diff | the textbook LCS table on 7,000 random pairs and every pair of two-letter strings up to length 7; `patch` and GNU `diff --minimal` (see below) | 400,000 lines with 2,000 edits in 77 ms |
| `reedsolomon.cb` | Reed–Solomon codes over GF(256): Berlekamp–Massey, Chien search, Forney's formula, errors and erasures | the QR standard's example and generator polynomials; multiplication without tables; every one- and two-byte error in a short block | encoding about 18 MB/s, decoding with 16 errors per block 2.0 MB/s |
| `dlx.cb` | Knuth's Dancing Links for exact cover: pentominoes, N queens, Langford pairs, a 17-clue sudoku | published counts (2,339 tilings of 6 × 10 and three more; queens to 12; Langford to 12); a bitmask queens solver; every subset of rows on 1,500 random tables | 6 × 10 pentominoes in 3.1 s; 12 queens in 105 ms |
| `backprop.cb` | A neural network trained by backpropagation and Adam | every slope against nudging the weight (agreement to 1 part in 10⁷ or better); a network worked by hand; the best possible rule for the noisy digits | two spirals learned in 0.9 s, 1,992 of 2,000 new points right; digits 96.2% where the optimum is 96.6% |

## Checked from outside as well

- `./rsa --export DIR` writes the key and a signature. OpenSSL reports `RSA key ok` for the private key and `Verified OK` for the signature, and OpenSSL's own signature made with that key is byte-identical to ours.
- `./diff OLD NEW` on five pairs of files (the reference card against an edited copy in both directions, two unrelated sources, a file against itself, an empty file against a full one): `patch` rebuilt NEW exactly each time, and the number of changed lines equalled GNU `diff --minimal`'s.
- `./suffix FILE PATTERN...` on the 220 KB reference card: counts and first positions equal `grep -o` and `grep -b`.

## Limits worth knowing

- **`rsa`** is a demonstration. Its running time depends on the secret numbers, which a real implementation must avoid. It signs with PKCS #1 v1.5 only and has no encryption padding.
- **`simplex`** keeps a dense table of fractions in 128-bit integers. A problem whose numbers outgrow them stops the program (checked arithmetic) instead of answering wrongly, so it is for small problems. An unbounded answer is proved by its ray, but cannot be compared with the corner search.
- **`fft`** multiplies in `f64`. The products were exact at every size tested; no bound is proved for much longer numbers. It recomputes its table of roots on every call and uses no SIMD.
- **`astar`**: the guess is for grids. The two-ended search is plain Dijkstra from each end, so it beats Dijkstra but not A* here.
- **`suffix`** keeps the whole suffix array for locating matches (a real FM-index samples it), and about 13 bytes per byte of text in all. Indices are 32-bit.
- **`diff`** reads whole files, which must be UTF-8. On two unrelated inputs the textbook table was faster (118 ms against 205 ms for 6,000 symbols each): Myers' method wins when the inputs are alike, which is the usual case. Where several shortest scripts exist, ours need not be the one GNU diff prints.
- **`reedsolomon`** has one field and blocks of at most 255 bytes, and is slow beside table-driven or SIMD coders. Past its limit a decoder can in principle return a valid block that is not the one sent; that did not happen in any trial with 32 check bytes, and is likelier with few.
- **`dlx`** is the slowest demonstration, 7.4 s, nearly all of it the pentominoes (about 650 million link updates, after confining the X piece to remove mirror images).
- **`backprop`** is fully connected layers with tanh only. Its training results are for the fixed seed in the file; the gradient check is the part that does not depend on a seed.

## A compiler bug found on the way

An exclusive slice parameter passed on as a shared slice passed `cobc --check` and then failed in the C compiler. `cobc-bug-found.txt` has a 17-line reproduction. It is fixed as of compiler commit ac6716d (2026-12-13), and `diff.cb` no longer works around it.

## Running everything

```
for f in *.cb; do cobc -o "${f%.cb}" "$f" && "./${f%.cb}" > /dev/null; echo "$f: $?"; done
for f in *.cb; do cobc --unittest --run "$f" | tail -1; done
```

The demonstrations take about 25 s in all. `rsa` makes a new key from the operating system's random numbers each run; everything else is seeded and repeats exactly.
