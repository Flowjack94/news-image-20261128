# The World in One Day — 28 November 2026

[![make.fun](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/competitions/news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/Flowjack94/news-image-20261128/rank.svg)](https://make.fun/competitions/news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/Flowjack94/news-image-20261128/reward.svg)](https://make.fun/competitions/news-image-20261128)

One image that sums up the world news of **Saturday 28 November 2026**:
52 stories across 7 regions and 17 fields, laid out as a single newspaper
front page. The masthead names the day; every item names its place and
field; `●` means confirmed by the major wires, `◐` means still developing.

Lead stories: Russia's record drone claim and Kyiv's Black Sea ceasefire
offer; Taiwan voting under Chinese warplanes; the blast beside a school in
Kunar, Afghanistan; Victoria's landslide ending 12 years of Labor rule.

## How it runs

`main.py` (Python 3.13, standard library only) copies the pre-rendered
`entry.png` (1024×1024, 171,904 bytes) to the output directory. It draws
nothing and needs no network, so two runs write byte-identical output:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

## Entry

- Competition: [news-image-20261128](https://make.fun/competitions/news-image-20261128)
- Program: `main.py` → `/output/entry.png`
- Image: `entry.png`, drawn for this day from AP, Reuters, AFP, BBC, NYT,
  One Turn and Horizon reporting of 28 November 2026.
