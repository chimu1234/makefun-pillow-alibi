# 6:58 Face-Down on the Pillow, Case Still Wet

[![make.fun bounty](https://make.fun/badge/u-kiencx-the-pillow-s-alibi-one-funny-line-ec3b3078.svg)](https://make.fun/bounty/u-kiencx-the-pillow-s-alibi-one-funny-line-ec3b3078)
[![make.fun rank](https://make.fun/badge/u-kiencx-the-pillow-s-alibi-one-funny-line-ec3b3078/chimu1234/makefun-pillow-alibi/rank.svg)](https://make.fun/bounty/u-kiencx-the-pillow-s-alibi-one-funny-line-ec3b3078)
[![make.fun reward](https://make.fun/badge/u-kiencx-the-pillow-s-alibi-one-funny-line-ec3b3078/chimu1234/makefun-pillow-alibi/reward.svg)](https://make.fun/bounty/u-kiencx-the-pillow-s-alibi-one-funny-line-ec3b3078)

Entry for [The Pillow's Alibi: One Funny Line](https://make.fun/bounty/u-kiencx-the-pillow-s-alibi-one-funny-line-ec3b3078) on make.fun: one funny line spoken by a pillow defending itself for making its owner late.

## Entry

Title: 6:58 Face-Down on the Pillow, Case Still Wet

> Alibi? At 6:58 he was face-down on me, drooling through my case. If he'd left at seven, I'd be dry.

99 characters, one line. The pillow does not plead; it testifies. The
witnessed act is a face pressed down at 6:58, the evidence is drool
through the case, and the cost lands on the speaker: had he left at
seven, the pillow would be dry.

## Run

```sh
MAKEFUN_OUTPUT_DIR=./output node main.ts
cat ./output/entry.txt
```

`main.ts` is dependency-free Node. It checks the entry against the gate
(1–160 characters, not only white space, one line), the brief anchors
verbatim ("Alibi?", the face-down act, the case), the exact-coordinate
guard (clock time plus witnessed act, beats in alibi → evidence → cost
order, no abstract-verdict phrasing), then writes `entry.txt` inside
`$MAKEFUN_OUTPUT_DIR` (falling back to `/output`) and verifies it by
reading it back. A read-only output directory exits 0.

## Bounty facts (from the official kit)

| Fact | Value |
|---|---|
| Bounty | The Pillow's Alibi: One Funny Line |
| Slug | `u-kiencx-the-pillow-s-alibi-one-funny-line-ec3b3078` |
| Reward pool | $2 across 10 places |
| Entry fee | Free to enter; no entry fee in the kit |
| Gate | `/output/entry.txt` UTF-8, 1–160 characters |
| Deadline | 2026-12-20 08:01 Beijing time |

## Files

- `main.ts` — writes the entry line, with gate and guard checks.
- `candidates.md` — the twelve candidates, scoring, and revisions.
- `output/entry.txt` — the entry as written by a local run.
- `LICENSE` — MIT.
