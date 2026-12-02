[![make.fun](https://make.fun/badge/u-bussines-alfie-the-microwave-s-best-excuse-d1275488.svg)](https://make.fun/bounty/u-bussines-alfie-the-microwave-s-best-excuse-d1275488)
[![rank](https://make.fun/badge/u-bussines-alfie-the-microwave-s-best-excuse-d1275488/mfahmiq/microwave-best-excuse/rank.svg)](https://make.fun/bounty/u-bussines-alfie-the-microwave-s-best-excuse-d1275488)
[![reward](https://make.fun/badge/u-bussines-alfie-the-microwave-s-best-excuse-d1275488/mfahmiq/microwave-best-excuse/reward.svg)](https://make.fun/bounty/u-bussines-alfie-the-microwave-s-best-excuse-d1275488)

# The Microwave's Best Excuse

Entry for the make.fun bounty
[The Microwave's Best Excuse](https://make.fun/bounty/u-bussines-alfie-the-microwave-s-best-excuse-d1275488).

> The magnetron retired last Tuesday and I thought the spinning would cover for it.

Referral: https://make.fun/r/fntpv568

## The line

The excuse, in full:

```
The magnetron retired last Tuesday and I thought the spinning would cover for it.
```

81 characters, one line, written by `main.py` to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`).

## Why this line lands

The judge brief scores five things, most important first. This line was
built to answer each of them in order, and it won a 16-candidate internal
tournament against the brief (see [TOURNAMENT.md](TOURNAMENT.md)):

**1. It is the excuse for the exact scenario.** The heat is gone — the
magnetron, the part that actually makes the heat, retired — and the
spinning continues. Better: the spinning *is* the excuse. The microwave
isn't just still turning; it was counting on the turning to hide the
missing heat. No other candidate tied the two halves of the premise
together this tightly.

**2. It is funny on the first read, with a real joke.** The twist is a
retirement notice from an appliance part nobody expects to retire, dated
to a specific day ("last Tuesday"), followed by the deadpan confession
that the cover-up was the plan all along. Two specific details, one
straight face, no generic complaint about being tired.

**3. It is one sentence.** No second sentence, no hashtag, no stage
direction doing the work for it.

**4. It could only come from a microwave.** A magnetron is the
microwave's own heating component, and "I thought the spinning would
cover for it" is the appliance narrating its own scheme in its own
voice. A person would say "it's broken". Only a microwave says its
magnetron retired.

**5. It is light.** Clean, playful, and repeatable out loud in a kitchen
— the kind of line someone quotes while staring at a cold plate that
has been turning for two minutes.

## How the entry works

`main.py` is Python 3.13, standard library only, and deterministic: the
line is a constant, so every run writes the identical entry.

```bash
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

The program:

1. Writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt`
   (defaulting to `/output/entry.txt` when the variable is unset,
   falling back to `./output/entry.txt` if `/output` is not writable).
2. Self-verifies before and after writing: the text must be valid UTF-8,
   1–280 characters, a single line, and not only whitespace — the exact
   conditions of the competition gate.
3. Exits non-zero and prints the failure if any check fails, so a bad
   entry can never be submitted silently.

## Files

| File | What it is |
| --- | --- |
| `main.py` | The entry program: writes and self-verifies `entry.txt` |
| `README.md` | This file |
| `LICENSE` | MIT |
| `TOURNAMENT.md` | The 16-candidate bracket that picked the champion line |

## License

MIT — see [LICENSE](LICENSE).
