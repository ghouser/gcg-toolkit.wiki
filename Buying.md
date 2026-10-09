# Buying

`buy` plans what to buy to play more of an **archetype**, cheapest path first. It never buys anything: it prints a plan and can write a list you paste into TCGPlayer's Mass Entry.

## The plan

```
$ .venv/bin/python -m tools.gundam_collection.cli buy suletta
== buy: Suletta Aerial midrange, Suletta Aerial control  (4 decks) ==
   greedy and deterministic: the deck cheapest to make Playable first; its copies then count as bought, and the next deck is chosen by its extra cost.
   premium cards ($10+) are considered but SKIPPED (not bought, not in the totals) until you approve them; near mint, cheapest printing, never past 4 copies.

-- you can already play --
   Suletta Aerial + Haman Qubeley (green)                       playable

-- step 1: Suletta Aerial + Academy  [GD04-024+ST13-006]  - T / 4% O --
   to make it Playable: $0.28 for 1 copies   (running total $0.28)
      1 x Gundam Schwarzette [GD05]  $0.28 = $0.28   core of Academy

-- step 2: Suletta Aerial  [ST13-006]  - T / 2% O --
   to make it Playable: $0.75 for 3 copies   (running total $1.03)
      3 x Michaelis [GD01]  $0.25 = $0.75   in 67% of its lists

-- step 3: Suletta Aerial + Athrun Aegis  [ST04-006+ST13-006]  - T / 4% O --
   to make it Playable: $3.70 for 2 copies   (running total $4.73)
      1 x Aegis Gundam [ST04]  $1.84 = $1.84   core of Athrun Aegis
      1 x Gundam Aerial [ST13]  $1.86 = $1.86   core of Suletta Aerial; also needed by 3 other deck(s) of this archetype

   total (without the skipped premium cards): $4.73
```

How it chooses: the deck cheapest to make **Playable** goes first; its copies then count as bought, and the next deck is chosen by its extra cost. So shared cards are bought once. Rules it keeps: near mint, the cheapest regular printing, never an alt art, never past 4 copies of a card number.

## Premium cards

Cards of **$10 or more** are premium. They are *considered but skipped*: the plan shows them, marks them `SKIPPED`, and leaves them out of the totals until you approve them with `--include-premium`. A deck blocked only by a premium card stays in the plan, so you can see what is holding it back.

## Alternatives

For every pick of $5 or more (change it with `--alt-from DOLLARS`) the plan lists same-job alternatives, marked *better*, *equal* or *trade-off*, and tells you which ones you already own. Alternatives are offered as redundancy (a reprint alongside the card), never silently swapped in.

## Going further

    buy suletta --polish                 # also plan the move from Playable to Complete
    buy suletta --polish --export        # write TCGPlayer Mass Entry lines
    buy --package "char aznable (b)"     # every deck containing a package
    buy --deck GD02-054+ST11-001         # one deck, by id, nickname or name
    buy marida --include-premium         # plan the $10+ cards too

The exported lines look like `4 Char's Gelgoog [GD01]`: quantity, name and set. The tool writes the list; you paste it in yourself.
