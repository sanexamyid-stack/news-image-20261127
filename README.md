# news-image-20261127

[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/sanexamyid-stack/news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/sanexamyid-stack/news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

One picture that sums up the world news of Friday 27 November 2026,
built as the front page of a one-day newspaper. The hero collage — a
deflated parade balloon in mustard and orange cardstock lying in flood
water beneath halftone storm clouds, a tilted row of power poles and a
black-and-white skyline — carries the day's top story: the Thanksgiving
nor'easter that knocked out power for nearly a million people and
postponed Macy's 100th parade for the first time in its history. Around
it sit the rest of the day: the EU stalling on its €45bn Ukraine loan in
Brussels, and New Zealand's ruling coalition finishing one seat short of
a majority, with a ticker of the day's remaining headlines along the
bottom — Congo's Ebola outbreak passing 12,000 cases, the UN's 16 hunger
hotspots, Brent crude nearing $98 on Hormuz fears, Gaza strikes, Russia's
155-drone barrage on Ukraine, and Spain heading to a Sunday vote.

The artwork was made as a text-free paper collage (flat slate-blue paper
field, black-and-white halftone cut-outs, cardstock accents, cream
keylines) and every letter on the page was typeset locally afterwards,
so the date — 27 NOVEMBER 2026, in the masthead, impossible to miss — is
exactly the day the page reports. The finished page is stored as
`entry.png` (JPEG bytes under a .png name, which the gate allows) at
1024 × 1024 and 311,353 bytes.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` checks the stored page before it writes anything: it confirms
the PNG-or-JPEG signature, the exact recorded byte size and the
competition's 1 MiB cap, then copies the page to `entry.png` in the
output directory and reads the copy back to prove it landed whole.
Running it twice produces the same bytes both times.

The reporting behind the page — headlines, sources and one-line facts —
is kept in `news-notes.md`.
