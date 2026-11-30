# The World — 29 November 2026

[![make.fun · news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/Hendr1010/news-image-20261129-entry/rank.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/Hendr1010/news-image-20261129-entry/reward.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)

Entry for the make.fun bounty **news-image-20261129**: sum up 29 November's world news in one image.

The image is a newspaper front page for Sunday 29 November 2026, drawn entirely in code as flat vector symbols — no photographs, no people depicted. Its lead stories are the blast beside a school in Kunar (10 dead, 110 hurt, toll rising 7 to 10), the airstrike on a wedding in Moe Bye, Myanmar (21 dead, five of them children), and Spain voting in its snap election — 44 stories in all, with a numbers panel, a UTC timeline, a world map, and a DATE CHECK box. The DATE CHECK is the point of this page: the Kuwait drone strike, the Macy's parade, Black Friday's $13.1bn and the Cloud One hack all lead other front pages today, but none of them first broke on 29 November, so they were left out — and Myanmar's "60 dead" is a three-day toll, not one day's.

## How it runs

`main.ts` (Node, standard library only) finds `entry.png` next to itself — from the program file's own location, never from the working directory — and copies it byte-for-byte to `/output/entry.png`, verifying the PNG signature and the copy's SHA-256 hash.
