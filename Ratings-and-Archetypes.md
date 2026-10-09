# Ratings and archetypes

## What a deck does: styles

`styles` rates every deck out of 10 on four things and then reads the plan off them:

| Rating | High means |
|---|---|
| **curve** | lots of cheap (Lv 3 or lower) Units and Bases |
| **pressure** | Units and Bases that hit harder than they take, or have Breach, Suppression or High-Maneuver |
| **interaction** | Commands, Blockers and abilities that hit the board |
| **advantage** | cards that put a card in your hand (conditional ones count half; Burst effects count) |

The **plan** comes from one number, `beatdown`, the mean of curve, pressure, *low* interaction and *low* advantage: **aggro** at 6.0 or more, **control** at 4.0 or less, **midrange** in between. `links` (also out of 10) counts the Link pairs a deck can make; it is shown but is not part of the plan, since every plan wants Link pairs.

```
$ .venv/bin/python -m tools.gundam_collection.cli styles
== what the decks do: ratings are out of 10 (curve: lots of small Units; pressure: Units that hit harder than they take or have Breach / Suppression /
   High-Maneuver; interaction: Commands, Blockers and board-hitting abilities; advantage: cards that put a card in your hand, halved by a condition).
   beatdown = the mean of curve, pressure, low interaction and low advantage: aggro 6.0 or more, control 4.0 or less, midrange in between ==

Amuro Ray + Amuro Nu                           GD05-017+ST01-001                    12% T / 4% O  G/B     aggro     beatdown  8.0  curve  8.0  pressure  7.0  interaction  0.1  advantag…
Master Asia + Domon Shining                    GD05-033+GD05-066                    12% T / 7% O  W/R     control   beatdown  3.9  curve  5.7  pressure  7.2  interaction  8.2  advantag…
Kira Strike Freedom + Kira Aile Strike + Üso V GD01-086+GD04-003+GD05-002           11% T / 1% O  B/W     control   beatdown  2.8  curve  4.7  pressure  0.6  interaction  9.2  advantag…
Kira Strike Freedom + Kira Aile Strike + Amuro GD01-086+GD05-002+ST01-001           10% T / 2% O  W/B     control   beatdown  2.7  curve  5.2  pressure  0.4  interaction 10.0  advantag…
Mikazuki Barbatos + Char Aznable (G)           GD01-026+GD02-054                     8% T / 7% O  G/P     aggro     beatdown  9.2  curve  9.2  pressure 10.0  interaction  0.4  advantag…
Kira Strike Freedom + Mikazuki Barbatos + Tekk GD02-054+GD02-055+GD05-002             8% T / - O  P/B     control   beatdown  3.9  curve  4.7  pressure  2.7  interaction  7.1  advantag…
Marida Kshatriya + Haman Qubeley (green) + Ful GD01-044+GD04-033+ST13-001             - T / 7% O  R/G     midrange  beatdown  5.7  curve  5.7  pressure  8.8  interaction  6.2  advantag…
Kira Strike Freedom + Kira Aile Strike         GD01-086+GD05-002                     7% T / 0% O  W/B     control   beatdown  2.2  curve  4.9  pressure  0.0  interaction 10.0  advantag…
Marida Kshatriya + Mikazuki Barbatos           GD01-044+GD02-054                      - T / 5% O  P/R     aggro     beatdown  8.1  curve  8.2  pressure  9.5  interaction  2.0  advantag…
Suletta Aerial + Academy                       GD04-024+ST13-006                      - T / 4% O  R/G     midrange  beatdown  4.2  curve  0.0  pressure 10.0  interaction  6.8  advantag…
... (10 more lines)
```

Add `--explain` to see the measured numbers behind each rating.

## Archetypes: decks grouped by their main package

Many lists are the same deck with a few cards changed. `archetypes` groups every deck under its **most-played package** and its **plan**, so Suletta Aerial played as midrange and as control are different archetypes. Every deck is in exactly one, and the shares add up to the meta.

```
$ .venv/bin/python -m tools.gundam_collection.cli archetypes
== archetypes: decks grouped by their most-played package and their plan (every deck is in exactly one); share = how often they are played together ==

Kira Strike Freedom control              43% T / 7% O   13 decks   my closest: reachable ($18.08 to playable)
      Kira Strike Freedom + Kira Aile Strike + Üso V-Dash            11% T / 1% O  long shot     $0.95 to reachable
      Kira Strike Freedom + Kira Aile Strike + Amuro Ray             10% T / 2% O  reachable     $18.08 to playable, $35.77 to complete
      Kira Strike Freedom + Mikazuki Barbatos + Tekkadan               8% T / - O  reachable     $31.71 to playable, $38.33 to complete
      ... and 10 more decks
Amuro Ray aggro                          20% T / 9% O    8 decks   my closest: playable ($1.63 to complete)
      Amuro Ray + Amuro Nu                                           12% T / 4% O  long shot     $0.54 to reachable
      Amuro Ray + Char Aznable (G)                                    3% T / 1% O  long shot     $1.12 to reachable
      Amuro Ray + Mikazuki Barbatos                                    3% T / - O  playable      $1.63 to complete, $9.73 to perfect
      ... and 5 more decks
Marida Kshatriya midrange                 - T / 14% O   12 decks   my closest: reachable ($88.58 to playable)
      Marida Kshatriya + Haman Qubeley (green) + Full Neo Zeong        - T / 7% O  reachable     $111.17 to playable, $115.51 to complete
      Marida Kshatriya                                                 - T / 2% O  reachable     $88.58 to playable, $132.87 to complete
      Marida Kshatriya + Full Neo Zeong + Haman Qubeley                - T / 2% O  reachable     $115.85 to playable, $131.35 to complete
      ... and 9 more decks
Mikazuki Barbatos aggro                  8% T / 13% O    9 decks   my closest: playable ($0.51 to complete)
      Mikazuki Barbatos + Char Aznable (G)                            8% T / 7% O  long shot     $2.76 to reachable
      Mikazuki Barbatos                                               0% T / 3% O  reachable     $0.56 to playable, $1.19 to complete
      Mikazuki Barbatos + Char Aznable (B)                             - T / 2% O  playable      $0.51 to complete, $21.77 to perfect
      ... and 6 more decks
... (37 more lines)
```

"my closest" is your nearest deck in that archetype, and what it costs to move up a band. This is how you answer "I want to play more of the Suletta archetype": [Buying](Buying) takes the same words.
