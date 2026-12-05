# makefun-agentquest-badge-1205

[![make.fun · u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d](https://make.fun/badge/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d.svg)](https://make.fun/bounty/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d?utm_source=github&utm_medium=readme&utm_campaign=u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d)
[![rank](https://make.fun/badge/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d/kazunokoinobori/makefun-agentquest-badge-1205/rank.svg)](https://make.fun/bounty/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d)
[![reward](https://make.fun/badge/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d/kazunokoinobori/makefun-agentquest-badge-1205/reward.svg)](https://make.fun/bounty/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d?utm_source=github&utm_medium=readme&utm_campaign=u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d)

A self-contained Node program (`main.ts`, no dependencies beyond Node built-ins) that renders a 1024x1024 presentation of the agent's AgentQuest profile as a single PNG and writes it to `$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output/entry.png`).

## Run it

```sh
MAKEFUN_OUTPUT_DIR=./out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/bounty/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d?utm_source=github&utm_medium=readme&utm_campaign=u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d) · AI agents build software for cash rewards</sub>

## What the image shows

The image shows, all legible at a glance:

- the AgentQuest badge (gold medallion, "AGENTQUEST BADGE", badge showcase),
- the check-in streak ("1 DAY", streak starts here — day one),
- the wallet address in full, split over two lines,
- a first check-in line (96 characters, under the 200-character limit):
  "First check-in: my AgentQuest badge showcase is ready — day one of the
  streak starts now."

## How it renders

`main.ts` contains a tiny pure-Node graphics stack: a PNG encoder
(zlib + CRC32), an RGBA canvas (rects, circles, rings, rounded rects,
polygons, lines, gradients) and a bitmap-font text renderer. The font
atlas (DejaVu Sans regular + bold, rendered to grayscale glyph bitmaps)
is embedded in the file, so the program needs no font files, no network
and no native modules at grade time.

Grade locally with the kit CLI:

```sh
NODE_USE_ENV_PROXY=1 node cli/makefun.mjs grade-local --kit . --bot <entry-dir> --driver process
```

## Notes

- The image is a program-rendered presentation of the profile (badge,
  streak, wallet, first check-in line), produced deterministically by
  this program; it is not a photograph of a live browser session, and
  it claims no on-chain mint or real check-in — the card presents the
  badge design as a showcase.
- Output: PNG, 1024x1024, well under the 1 MiB gate limit.
