<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `cw.py` 0.5.1, printed from the tool's own help.

| command | what it does |
|---|---|
| [`curve`](#curve) | cost curve with gaps and spikes |
| [`rarity`](#rarity) | rarity mix against target bands |
| [`vanilla`](#vanilla) | stat total against cost, outliers only |
| [`dupes`](#dupes) | exact twins and strictly better cards (warnings) |
| [`rules`](#rules) | rules text lint |
| [`manifest`](#manifest) | copies needed at max players, cards the rules never name |
| [`baseline`](#baseline) | greedy bot every deck must beat |
| [`matchup`](#matchup) | deck-vs-deck win/loss ledger |
| [`drawsim`](#drawsim) | match-or-retry draw odds (Monte Carlo) |
| [`starter`](#starter) | recommended first-game set lint |
| [`economy`](#economy) | resource produced against consumed per average hand |
| [`consistency`](#consistency) | art outliers across a set (Pillow) |
| [`sheet`](#sheet) | print-and-play sheets (Pillow) |

## Options for every command

```text
usage: cw.py [-h] [--map MAP]
             {curve,rarity,vanilla,dupes,rules,manifest,baseline,matchup,drawsim,starter,economy,consistency,sheet} ...

cardwright CLI: balance and art checks for a card set, and print-and-play sheets.

positional arguments:
  {curve,rarity,vanilla,dupes,rules,manifest,baseline,matchup,drawsim,starter,economy,consistency,sheet}
    curve               cost curve with gaps and spikes
    rarity              rarity mix against target bands
    vanilla             stat total against cost, outliers only
    dupes               exact twins and strictly better cards (warnings)
    rules               rules text lint
    manifest            copies needed at max players, cards the rules never name
    baseline            greedy bot every deck must beat
    matchup             deck-vs-deck win/loss ledger
    drawsim             match-or-retry draw odds (Monte Carlo)
    starter             recommended first-game set lint
    economy             resource produced against consumed per average hand
    consistency         art outliers across a set (Pillow)
    sheet               print-and-play sheets (Pillow)

options:
  -h, --help            show this help message and exit
  --map MAP             column remap, e.g. cost=mana,attack=power
```

## curve

Cost curve with gaps and spikes

<details><summary>Usage and options</summary>

```text
usage: cw.py curve [-h] [--max-share MAX_SHARE] cards

positional arguments:
  cards

options:
  -h, --help            show this help message and exit
  --max-share MAX_SHARE
```

</details>

## rarity

Rarity mix against target bands

<details><summary>Usage and options</summary>

```text
usage: cw.py rarity [-h] [--bands BANDS] [--tolerance TOLERANCE] cards

positional arguments:
  cards

options:
  -h, --help            show this help message and exit
  --bands BANDS         JSON, e.g. {"common":0.6,"uncommon":0.3,"rare":0.1}
  --tolerance TOLERANCE
```

</details>

## vanilla

Stat total against cost, outliers only

<details><summary>Usage and options</summary>

```text
usage: cw.py vanilla [-h] [--per-cost PER_COST] [--base BASE] [--tolerance TOLERANCE]
                     [--by-rarity]
                     cards

positional arguments:
  cards

options:
  -h, --help            show this help message and exit
  --per-cost PER_COST
  --base BASE
  --tolerance TOLERANCE
                        outlier tolerance (1.5); with --by-rarity, rare-over-common tolerance
                        (1.0)
  --by-rarity           mean stat surplus per rarity
```

</details>

## dupes

Exact twins and strictly better cards (warnings)

<details><summary>Usage and options</summary>

```text
usage: cw.py dupes [-h] cards

positional arguments:
  cards

options:
  -h, --help  show this help message and exit
```

</details>

## rules

Rules text lint

<details><summary>Usage and options</summary>

```text
usage: cw.py rules [-h] [--glossary GLOSSARY] [--max-words MAX_WORDS] [--max-grade MAX_GRADE] file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --glossary GLOSSARY   lines 'term: alias1, alias2'
  --max-words MAX_WORDS
  --max-grade MAX_GRADE
                        Flesch-Kincaid grade cap (rulebook prose only)
```

</details>

## manifest

Copies needed at max players, cards the rules never name

<details><summary>Usage and options</summary>

```text
usage: cw.py manifest [-h] --players PLAYERS [--rules RULES] cards

positional arguments:
  cards

options:
  -h, --help         show this help message and exit
  --players PLAYERS
  --rules RULES      rules file to search for card names
```

</details>

## baseline

Greedy bot every deck must beat

<details><summary>Usage and options</summary>

```text
usage: cw.py baseline [-h] [--deck DECK] [--size SIZE] [--games GAMES] [--seed SEED]
                      [--min-win MIN_WIN] [--factor FACTOR]
                      pool

positional arguments:
  pool               card pool the greedy bot builds from

options:
  -h, --help         show this help message and exit
  --deck DECK        deck list to race against the greedy deck
  --size SIZE
  --games GAMES
  --seed SEED
  --min-win MIN_WIN
  --factor FACTOR    autopick: ratio over pool median
```

</details>

## matchup

Deck-vs-deck win/loss ledger

<details><summary>Usage and options</summary>

```text
usage: cw.py matchup [-h] [--record A B WINNER] [--min-games MIN_GAMES] [--lopsided LOPSIDED] log

positional arguments:
  log                   CSV with a, b, winner (deck name or draw)

options:
  -h, --help            show this help message and exit
  --record A B WINNER   append one result first
  --min-games MIN_GAMES
  --lopsided LOPSIDED
```

</details>

## drawsim

Match-or-retry draw odds (Monte Carlo)

<details><summary>Usage and options</summary>

```text
usage: cw.py drawsim [-h] [--match MATCH] [--counts COUNTS] [--target TARGET] [--draws DRAWS]
                     [--trials TRIALS] [--seed SEED] [--max-forced MAX_FORCED]
                     [cards]

positional arguments:
  cards                 set file (or use --counts)

options:
  -h, --help            show this help message and exit
  --match MATCH         card field to match on (default tier)
  --counts COUNTS       deck by value, e.g. low=10,mid=6,high=4
  --target TARGET       one value to test (default: every value)
  --draws DRAWS         max draws, last one forced
  --trials TRIALS
  --seed SEED
  --max-forced MAX_FORCED
                        warn when forced share exceeds this
```

</details>

## starter

Recommended first-game set lint

<details><summary>Usage and options</summary>

```text
usage: cw.py starter [-h] [--max-cards MAX_CARDS] [--max-cost MAX_COST] [--max-words MAX_WORDS]
                     [--complex COMPLEX]
                     cards

positional arguments:
  cards

options:
  -h, --help            show this help message and exit
  --max-cards MAX_CARDS
  --max-cost MAX_COST
  --max-words MAX_WORDS
  --complex COMPLEX     comma-separated high-complexity terms (replaces the default list)
```

</details>

## economy

Resource produced against consumed per average hand

<details><summary>Usage and options</summary>

```text
usage: cw.py economy [-h] [--hand HAND] [--refill REFILL] [--low LOW] [--high HIGH] [--json] cards

positional arguments:
  cards            set with 'produces'/'consumes' columns, e.g. ammo:1;gold:2 (and optional
                   copies)

options:
  -h, --help       show this help message and exit
  --hand HAND      cards played per turn (default 5)
  --refill REFILL  free gain per turn, e.g. ammo=1
  --low LOW
  --high HIGH
  --json
```

</details>

## consistency

Art outliers across a set (Pillow)

<details><summary>Usage and options</summary>

```text
usage: cw.py consistency [-h] [--z Z] [--json] images [images ...]

positional arguments:
  images      image files or one folder

options:
  -h, --help  show this help message and exit
  --z Z
  --json
```

</details>

## sheet

Print-and-play sheets (Pillow)

<details><summary>Usage and options</summary>

```text
usage: cw.py sheet [-h] --out OUT [--page {letter,a4}] [--dpi DPI] [--card CARD] [--bleed BLEED]
                   [--grid GRID] [--no-marks] [--backs CARDS] [--duplex BACK [BACK ...]]
                   [--flip {long,short}]
                   images [images ...]

positional arguments:
  images                image files or one folder

options:
  -h, --help            show this help message and exit
  --out OUT             sheet.pdf, or sheet.png for one PNG per page
  --page {letter,a4}
  --dpi DPI
  --card CARD           card size in mm, WxH
  --bleed BLEED         bleed in mm included in each image
  --grid GRID
  --no-marks
  --backs CARDS         card list with deck and back columns; fail if two decks share a back
  --duplex BACK [BACK ...]
                        back image(s): one for all, or one per card; adds mirrored back pages
  --flip {long,short}   duplex binding edge (long: columns mirrored, short: rows)
```

</details>
