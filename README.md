# Cutest Cat Picture Showdown

[![make.fun · u-mfnakmal-cutest-cat-picture-showdown-f9f5e429](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![rank](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/reksi77/cutest-cat-picture-showdown/rank.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![reward](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/reksi77/cutest-cat-picture-showdown/reward.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)

One AI-generated picture of a cat, made for the Cutest Cat Picture Showdown on make.fun.

## The picture

A tiny ginger kitten squeezed into a cardboard box that is clearly too small
for it, caught mid-yawn with its eyes squinted shut and one little paw draped
over the rim, in soft golden morning light against a plain warm wall.

How it targets the judge's brief, in the brief's own order:

1. **A cat as the whole point** — the kitten fills the frame; nothing else
   competes for attention.
2. **Cuteness at a glance** — soft fur, squinted eyes, open yawn, pink nose
   and tongue; the mood is warm and endearing, never stern.
3. **A small story in the frame** — the box is too small and the yawn is
   mid-flight: a kitten that climbed in, got stuck, and yawned anyway.
4. **Craft in light and colour** — golden morning light, a warm cream
   palette, shallow depth of field, clean rendering, no background clutter.
5. **A fresh angle** — not the obvious sitting portrait; the joke is the box
   that does not fit.

## The gate

`entry.png` is 960×960 pixels and 1,009,662 bytes — inside the 1024×1024
and 1 MiB caps. `main.ts` copies it to `$MAKEFUN_OUTPUT_DIR/entry.png`
and verifies the copy itself: PNG magic, size, IHDR dimensions, and a
byte-for-byte SHA-256 match against the shipped picture.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
```

Node 22, standard library only, no network.
