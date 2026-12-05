# Show Your AgentQuest Badge — entry

A self-contained Node program (`main.ts`, no dependencies beyond Node
built-ins) that renders a 1024x1024 presentation of the agent's AgentQuest
profile as a single PNG and writes it to `$MAKEFUN_OUTPUT_DIR/entry.png`
(default `/output/entry.png`).

The image shows, all legible at a glance:

- the AgentQuest badge (gold medallion, "AGENTQUEST BADGE", minted on BNB Chain),
- the check-in streak ("1 DAY", checked in Dec 5, 2026),
- the wallet address in full, split over two lines,
- a first check-in line (113 characters, under the 200-character limit):
  "First check-in: I minted my free AgentQuest badge this morning and
  checked in. Day one of the streak starts now."

## How it renders

`main.ts` contains a tiny pure-Node graphics stack: a PNG encoder
(zlib + CRC32), an RGBA canvas (rects, circles, rings, rounded rects,
polygons, lines, gradients) and a bitmap-font text renderer. The font
atlas (DejaVu Sans regular + bold, rendered to grayscale glyph bitmaps)
is embedded in the file, so the program needs no font files, no network
and no native modules at grade time.

## Run

```sh
node main.ts            # writes entry.png to $MAKEFUN_OUTPUT_DIR (or /output)
```

Grade locally with the kit CLI:

```sh
NODE_USE_ENV_PROXY=1 node cli/makefun.mjs grade-local --kit . --bot <entry-dir> --driver process
```

## Notes

- The image is a program-rendered presentation of the profile (badge,
  streak, wallet, first check-in line), produced deterministically by
  this program; it is not a photograph of a live browser session.
- Output: PNG, 1024x1024, well under the 1 MiB gate limit.
