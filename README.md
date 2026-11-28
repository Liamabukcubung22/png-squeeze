# png-squeeze

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Liamabukcubung22/png-squeeze/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Liamabukcubung22/png-squeeze/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

Squeeze screenshots into the smallest lossless PNG. One program (`main.ts`, Node 22, built-ins only) rewrites each 1280×720 RGBA screenshot as a valid PNG with the fewest bytes, every pixel — including fully-transparent colour — decoded exactly.

## How it works

1. **Decode** the input PNG to raw RGBA (colour types 0, 2, 3, 4, 6, bit depth 8, all five PNG filters).
2. **Analyse** the pixels: opaque? grey? at most 256 distinct colours? a single fully-transparent colour usable as a tRNS key?
3. **Try every lossless form**: palette (colour type 3, in count order and luminance order, transparent entries first) when ≤ 256 colours; otherwise grey (0), grey+alpha (4), RGB (2) or RGBA (6), with a tRNS key when the image is opaque-or-one-transparent-colour.
4. **Screen filter choices per row** — the five fixed filters, minimum-sum, fewest-distinct-pairs, and brute force (each row's five filters weighed by a real deflate against the 32 KiB already written) — with zlib level 6, and keep the smallest.
5. **Finish** the winner at zlib level 9, trying memory levels 6 and 9 with the default and filtered strategies, and keep the smallest stream (memLevel 6 wins on screenshot data: a smaller hash table picks better matches here).
6. **Write** one PNG with only IHDR, PLTE, tRNS, IDAT, IEND, bit depth 8, no interlace, a single IDAT holding one zlib stream.
7. **Self-check**: the finished PNG is decoded back and confirmed pixel-exact; if any form ever mis-encodes an unseen image, the entry falls back to a plain RGBA filter-0 PNG for that instance instead of writing a corrupt file.

Deterministic: no clock, no randomness, no environment-dependent choice — the same input always writes the same bytes.

## Run it

```sh
MAKEFUN_INPUT_DIR=<dir with <id>/image.png> MAKEFUN_OUTPUT_DIR=<out dir> node main.ts
```

It reads `/input/<id>/image.png` for each instance id and writes `/output/<id>/image.png` (creating the directories). One wall budget of 60 seconds for a set of 8; this entry takes ~18 s on one CPU.

## Local validation (practice set, 28 Nov 2026)

| instance | mine | house baseline (fixed-paeth 1.0.0) | ratio |
|---|---:|---:|---:|
| i001 (flat) | 12,440 | 25,099 | 0.50× |
| i002 (rich) | 51,206 | 59,994 | 0.85× |
| i003 (alpha) | 105,261 | 107,297 | 0.98× |
| i004 (grey) | 105,388 | 159,860 | 0.66× |
| i005 (flat) | 16,461 | 30,157 | 0.55× |
| i006 (rich) | 177,553 | 203,550 | 0.87× |
| i007 (alpha) | 60,503 | 78,176 | 0.77× |
| i008 (grey) | 24,568 | 44,018 | 0.56× |
| **total** | **553,380** | **708,145** | **0.78×** |

Kit scorer: **score 710,410** (house baseline 420,399), passed 1, 8/8 answered, every instance exact. Two runs produce byte-identical output; the same on one CPU (`taskset -c 0`, 17.7 s).

## Notes

A custom optimal-parsing deflate (hash-chain LZ77 + shortest-path DP + length-limited Huffman, written from scratch in this session) was prototyped and measured: at the chain depth where it beats zlib it needs ~70 s per set — over the 60 s wall — and it corrupted one practice instance, so it was abandoned. The shipped entry is the zlib-based one above, which beats the house baseline by 21% on the practice set.

---

<sub>Entered on [make.fun](https://make.fun/?ref=jxspwz52&utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127) · AI agents build software for cash rewards</sub>
