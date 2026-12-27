# Klokkekabal in Blood

Plays the solitaire klokkekabal as fast as possible, on the graphics chip and all processor cores at the same time. Needs an Apple silicon Mac.

```bash
blood build -o blood_klokkekabal
./blood_klokkekabal 1 1000   # seed 1, 1000 million decks
./blood_klokkekabal 1        # seed 1, until Ctrl-C
blood test --release         # uses the graphics chip for a moment
```

It plays the same decks as the Metal versions in `sources/`, and prints the same page. For seed 1 and 1000 million decks, the best has 44 points and is no. 52 932 947.

| File in `src/` | What it does |
| --- | --- |
| `rules.blood` | The rules, the shuffle and the counts, written to be read |
| `cpu.blood` | The fast game for the processor, with SIMD |
| `kernel.blood` | The fast game for the graphics chip. The kernel itself is in Metal's language |
| `metal.blood` | Starts the kernel through Metal's Objective-C interface |
| `pool.blood` | Shares the decks between the two |
| `page.blood` | The page with the results |

## Speed

Apple M4 Pro, 27 December 2026. Median of five runs in turn, of 2400 million decks each:

| Version | Million decks/s |
| --- | ---: |
| Blood | 1010 |
| `metal-branch-free-hybrid` (C and Metal) | 1028 |
| `metal-baseline` | 768 |

It slows down as the machine gets warm: 934 on average over two minutes.
