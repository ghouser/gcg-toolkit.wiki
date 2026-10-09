# Decks and bands

The tools find the decks players actually run (from tournaments and the online meta), then score each one by **how much of it you own**.

## The bands

A deck needs its **core** (the package cards and the bridges between packages) and its **staples** (cards at least half of its lists run). Optional cards are not counted. The share of those copies you own gives the band:

| Band | You own | Meaning |
|---|---|---|
| Perfect | 100% | everything |
| Complete | 90% or more | all but a couple of cards |
| Playable | 75% or more | you can sit down and play it |
| Reachable | 50% or more | a few purchases away |
| Long shot | 25% or more | |
| Not happening | under 25% | |

A percentage alone can hide a missing key card, so the top three bands also need **every core card at half its copies** (2 of 4). That is why a deck at 90% can still be only Playable.

## decks: the whole meta by band

```
$ .venv/bin/python -m tools.gundam_collection.cli decks
...
-- perfect: 0 --
   none

-- complete: 1 --
   deck                                               id                                      played in    archetype % colors plan         C    P    I    A    core      all  opt…
   Domon Shining + Master Asia + MF                   GD05-033+GD05-042+GD05-066             - T / 4% O  12% T / 11% O W/R    control    4.3  6.8 10.0 10.0 36/37    47/50     0/…

-- playable: 6 --
   deck                                               id                                      played in    archetype % colors plan         C    P    I    A    core      all  opt…
   Master Asia + Domon Shining                        GD05-033+GD05-066                    12% T / 7% O  12% T / 11% O W/R    control    5.7  7.2  8.2  9.0 33/34    44/50     17…
   Mikazuki Barbatos + Char Aznable (B)               GD02-054+ST11-001                      - T / 2% O   8% T / 13% O P/B    aggro     10.0  9.1  3.8  3.8 21/23    43/50     4/…
   Kira Aile Strike + Heero Wing + Heero Wing Zero    GD01-024+GD01-086+GD05-067             - T / 2% O    6% T / 3% O W/G    control    2.7  5.2 10.0  2.3 23/24    37/42     11…
   Amuro Ray + Mikazuki Barbatos * !                  GD02-054+ST01-001                      3% T / - O   20% T / 9% O B/P    aggro     10.0  4.3  1.8  2.3 18/20    34/42     6/…
   Amuro Ray + Char Aznable (B)                       ST01-001+ST11-001                      - T / 1% O   20% T / 9% O B/P    aggro      9.8  5.8  5.0  3.4 16/20    40/50     0/…
... (19 more lines)
```

Each row shows the deck's id, how often it is played (`T` tournament, `O` online), its archetype's share, colors, plan, the ratings (see [Ratings and archetypes](Ratings-and-Archetypes)), how many core and total copies you own, and **what it costs to reach the next band**. `*` marks decks with few results (copy counts are uncertain) and `!` marks a deck that breaks the banned or restricted list as found.

Useful options:

    decks --all                  # include the lower bands
    decks --sort played          # by meta coverage instead of cheapest first
    decks --min-rate 0.10        # leave out decks played in under 10% of decks
    decks --ids                  # show each deck's id

## deck: one deck in detail

Pick a deck by its id (`GD05-033+GD05-066`, in any order or case), a nickname you gave it, or words from its name. If several decks match the words, `deck` lists them with their ids so you can pick one:

```
$ .venv/bin/python -m tools.gundam_collection.cli deck GD05-033+GD05-066
== Master Asia + Domon Shining  [PLAYABLE] ==
   id: GD05-033+GD05-066
   archetype: Domon Shining control, 12% T / 11% O of decks (this deck: 12% T / 7% O)
   packages: Master Asia [home], Domon Shining [home]
   played in: 12% T / 7% O
   style: W/R     control   beatdown  3.9  curve  5.7  pressure  7.2  interaction  8.2  advantage  9.0  links 10.0  (finisher 8.8, resilience 4.7)
   core 33/34 copies   core + staples 44/50 (88%)   options 17/20
   to finish the core: $7.91   to finish core + staples: $28.07
   to complete: $0.12 for 1 copies: 1 x Shining Gundam (GD05-042)
   to perfect: $28.07 for 6 copies

-- core (core package cards and the bridges between them) --
   card                                                             have     price  why
   Master Gundam (GD05-033)                                        4/4       $1.29  core of Master Asia
   Shining Gundam (GD05-066)                                       4/4       $2.19  core of Domon Shining
   Gundam Maxter (GD05-069)                                        4/4       $0.88  core of Domon Shining
   Rising Gundam (GD05-072)                                        4/4       $0.15  core of Domon Shining
   Master Asia (GD05-089)                                          4/4       $1.28  core of Master Asia
   Domon Kasshu (GD05-097)                                         4/4       $0.67  core of Domon Shining
   Darkness Finger (GD05-110)                                      3/4       $7.91  bridge between Master Asia and Domon Shining
   Shining Finger (GD05-120)                                       2/2       $0.16  core of Domon Shining
   Cyclone Punch (GD05-121)                                        4/4       $0.14  core of Domon Shining

-- staples (cards at least half of its lists run, most-run first) --
   card                                                             have     price  why
   Overflowing Affection (GD01-118)                                4/4       $1.20  in 100% of its lists
   Airframe Seizure (GD05-111)                                     4/4       $0.99  in 100% of its lists
   Shining Gundam (GD05-042)                                       1/3       $0.12  in 67% of its lists
   Argama (GD02-129)                                               2/3      $15.02  in 63% of its lists  ★ PREMIUM
   Mining Asteroid Palau (GD01-128)                                0/2       $2.45  in 61% of its lists

-- options: 17/20 copies owned (use --options to list) --

-- picks: what to get for this deck, in order (9 copies) --
... (17 more lines)
```

`--cards` lists every card with need, owned, short and price; `--options` includes the optional layer; `--alternatives` shows same-job cards for what you are missing (they are never counted toward the band, because decks run reprints alongside each other, not instead of each other).

## Nicknames

Deck ids are exact but long. Give a deck a name you will remember:

    nickname "Suletta Aerial + Academy" redletta
    deck redletta
    nickname --list

## coverage: package by package

`coverage` does the same for single packages rather than whole decks, and says whether each one is a **home** package (you already own at least half), **adjacent** (shares a bridge with one) or **new**:

```
$ .venv/bin/python -m tools.gundam_collection.cli coverage --source online --limit 4

== coverage, online (example decks, 2026-09-24 on) ==
   critical copies = the core members at the number of copies half of their decks run; home = I own at least 50% of them;
   band: perfect 100%, complete 90%, playable 75% (with every core card at half its copies), reachable 50%, long shot 25%; cost = the cheapest copies that reach the next…

package                          band          stage      critical  share  cost to the next band(s)                 played in
Mikazuki Barbatos                perfect       home        12/12     100%  -                                        20.7% of decks
Domon Shining                    perfect       home        23/23     100%  -                                        11.8% of decks
Master Asia                      perfect       home         7/7      100%  -                                        11.4% of decks
Kira Aile Strike                 perfect       home         8/8      100%  -                                         9.5% of decks
```
