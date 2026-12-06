New to this? Do these in order, skipping any you already have.

1. Python 3.9 or later. Skip if `python --version` prints 3.9 or later; otherwise see [Install Python](Install-Python).
2. Pillow, only for the image commands (`consistency`, `sheet`). See [Install Python](Install-Python#for-the-image-commands-pillow).
3. cardwright itself, as below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

```text
/plugin marketplace add m4bwav/cardwright
/plugin install cardwright
```

Or clone the repository and run the script directly:

```sh
git clone https://github.com/m4bwav/cardwright.git
python cardwright/scripts/cw.py --help
```

## A first check

Card lists are CSV or JSON with `name, cost, rarity, attack, health` columns. With a `cards.csv`:

```sh
python cardwright/scripts/cw.py curve cards.csv
```

Or ask the agent: "check my deck's mana curve". Remap differently named columns with `--map cost=mana`.
