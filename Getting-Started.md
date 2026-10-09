# Getting started

## Install

You need Python 3.14 or newer and git.

    git clone git@github.com:ghouser/gcg-toolkit.git
    cd gcg-toolkit
    ./bootstrap.sh

`bootstrap.sh` creates a virtual environment in `.venv`, installs the three dependencies and runs the test suite. Card data, prices, meta data and the package analysis are stored in the repository, so a fresh clone works straight away; see [Keeping data fresh](Keeping-Data-Fresh) to update them.

## How commands are written

Everything runs from the repository root as:

    .venv/bin/python -m tools.<tool>.cli <command> [options]

There are four tools:

| Tool | What it is for |
|---|---|
| `gundam_collection` | **you will use this one most**: your cards, decks, bands, buying, suggesting |
| `gundam_packages` | the packages, pairs and squads behind the decks |
| `gundam_cards` | the card catalog, prices and banned list |
| `gundam_meta` | tournament events and the online ranking |

Every command has `--help`:

```
$ .venv/bin/python -m tools.gundam_collection.cli --help
usage: python -m tools.gundam_collection.cli [-h]
                                             {check,template,import,coverage,card,decks,styles,suggest,archetypes,buy,nickname,deck,value} ...

Collection tools (see tools/gundam_collection/design.md).

    .venv/bin/python -m tools.gundam_collection.cli check                     # validate my_tcg_collection: bad lines, unknown cards, duplicates
    .venv/bin/python -m tools.gundam_collection.cli check --file other.txt    # check another file
    .venv/bin/python -m tools.gundam_collection.cli template ST05 ST06        # the unique cards in a product, as "CARD ?" lines to fill in
... (45 more lines)
```

Most views take `--source tournament|online|both` (the collection views default to both) and `--limit N`.

## Ask about a card

The quickest way to see what the toolkit knows is to ask about one card:

```
$ .venv/bin/python -m tools.gundam_collection.cli card GD01-044
GD01-044  Kshatriya  (unit, red, Lv5, cost 4)
  price:  $44.29  (TCGPlayer market, product 643193, pulled 2026-10-08)
  owned:  0 copies

  --- tournament (gd05) ---
  in package Marida Kshatriya (4.3% of decks) as a core card  [home]
    I own 4 of 8 critical copies (50%): reachable; $88.58 to playable, $177.16 to complete; to complete: $177.16
      missing 4 x Kshatriya (GD01-044) @ $44.29; similar cards, not counted: Unicorn Gundam 02 Banshee (Destroy Mode) GD01-003
    associated cards (rate = how often played with Marida Kshatriya; need = copies half the decks run):
      card                                               why                          rate need own     price
      Marida Cruz (GD01-093)                             its package (core)         100.0%    4   4     $0.45
      Kira Yamato (GD05-081)                             with Kira Strike Freedom    65.9%    4   0     $1.44
      Strike Freedom Gundam (GD05-002)                   with Kira Strike Freedom    56.8%    3   0     $7.60
      Victory Gundam (GD04-003)                          with Üso V-Dash             27.3%    4   0     $4.41
      Üso Ewin (GD04-081)                                with Üso V-Dash             27.3%    4   0     $0.78
      Zoloat (League Militaire) (GD04-016)               with Üso V-Dash             27.3%    4   1     $0.18
      Reineforce Jr. (GD04-121)                          with Üso V-Dash             20.5%    3   1     $0.58
      V-Dash Gundam (GD04-006)                           with Üso V-Dash             18.2%    3   0     $0.69
      Gundam (ST01-001)                                  with Amuro Ray              18.2%    4   2     $3.42
      Amuro Ray (ST01-010)                               with Amuro Ray              18.2%    4   4     $0.61
      GQuuuuuuX (Omega Psycommu) (GD03-034)              with Nyaan GQuuuuuuX         4.5%    2   1     $6.22
      GFreD (GD03-035)                                   with Nyaan GQuuuuuuX         4.5%    2   2     $5.64
      Nyaan (GD03-092)                                   with Nyaan GQuuuuuuX         4.5%    2   4     $0.15
      Unicorn Gundam 02 Banshee (Destroy M (GD01-003)    synergy                     59.1%    -   0    $10.18
      Kshatriya (GD01-051)                               synergy                      9.1%    -   4     $0.11
      Full Frontal (ST03-010)                            synergy                      9.1%    -   3     $0.19
      Shamblo (GD01-047)                                 synergy                      2.3%    -   0     $0.25
      Airframe Seizure (GD05-111)                        free floating               77.3%    -   4     $0.99
      Close Combat (ST03-013)                            free floating               77.3%    -   4     $1.19
      A Show of Resolve (GD01-100)                       free floating               68.2%    -   2     $1.40
      Improved Technique (GD03-109)                      free floating               68.2%    -   0    $10.83
      Mining Asteroid Palau (GD01-128)                   free floating               50.0%    -   0     $2.45
      Kindhearted (GD04-101)                             free floating               34.1%    -   1     $0.41
      Darkness Finger (GD05-110)                         other                       75.0%    -   3     $7.91
      Strike Rouge (Ootori) (GD05-005)                   other                       45.5%    -   2     $0.41
      Victory Gundam (GD04-011)                          other                       20.5%    -   0     $0.09
      Kira's Strike Rouge (GD05-010)                     other                       18.2%    -   1     $0.14
      Rewloola (ST03-015)                                other                       15.9%    -   2     $0.23
      Neo Zeong (GD04-033)                               other                        9.1%    -   0     $1.53

... (43 more lines)
```
