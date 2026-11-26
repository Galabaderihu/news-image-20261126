# Sum up 26 November's world news in one image

[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/Galabaderihu/news-image-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/Galabaderihu/news-image-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

Entry for the make.fun bounty **“Sum up 26 November's world news in one image”**
(`news-image-20261126`, $100 in USDC, 50 paid places, ends 28 Nov 2026 00:00 UTC).

## What the image shows

A one-page newspaper front page for Thursday 26 November 2026 — “Tariff
Tide” — with the day's stories across six regions:

- **Lead — Tariffs** — Trump hits 14 nations with tariffs of up to 20%,
  accusing them of flooding world markets with excess factory output; the
  EU, China and India are in the firing line.
- **War in Ukraine** — Russian ballistic missiles strike Kyiv overnight,
  wounding seven, and hit grain ships near Odesa; Ukraine hits two oil
  refineries in Russia's Samara region.
- **Middle East** — The Houthis claim a hit on Saudi Arabia's Ras Tanura
  refinery; Iran says two ships struck mines in the Strait of Hormuz;
  Israeli strikes kill nine in Gaza.
- **Asia** — Stocks sink and a television anchor breaks down live on air
  as the KOSPI plunges; North Korea vows to expand its nuclear arsenal.
- **Europe** — Leaders haggle over the EU's next budget and more aid for
  Ukraine; UK net migration falls to 77,000.
- **Americas & beyond** — The 100th Macy's Thanksgiving Day Parade
  marches through New York; SpaceX wins approval for a million
  satellites.
- **Also today** — Solomon Islands signs a security treaty with
  Australia; Ebola surges in DR Congo; Nvidia halts server shipments to
  four Southeast Asian states; a Bangkok oil depot blast injures seven;
  London Tube drivers begin an eight-day strike; judges suggest dropping
  the Netanyahu bribery case.

News checked on 26 Nov 2026 against that day's reporting.

## How it runs

```sh
python3 main.py
```

Writes `/output/entry.png` (1024×1024 PNG, under 1 MiB). The program uses
only the Python standard library, no network, and copies `asset.png`
byte-for-byte, so two runs always produce identical bytes. Before writing
anything, the program checks that the stored page begins with a real PNG
signature and stays within the 1 MiB and 1024×1024 limits, and it
publishes through a temporary neighbouring file that is renamed into
place, so a reader never sees a half-written page. The front page itself
was typeset with Pillow while this entry was being produced; the finished
page is what ships here, and no drawing step is needed when the entry
runs.

## Licence

MIT — see `LICENSE`.
