# Keeping data fresh

Prices, the banned list and the packages go stale. The repository ships with data as of its last commit; these commands update it.

| What | Command |
|---|---|
| Card prices (tcgcsv, at most once a day) | `gundam_cards sync-tcgplayer` (`--force` to refetch) |
| Banned and restricted cards | `gundam_cards sync-restrictions` (pass `--url` for a newer announcement) |
| Tournament events | `gundam_meta sync` |
| Re-derive the packages after new data | `gundam_packages build` and `gundam_packages build --source online` |

Each is run as `.venv/bin/python -m tools.<tool>.cli <command>`. Raw responses are cached under each tool's `data/raw/` folder (not part of the repository), so a re-run does not hit the sites again.

## The banned and restricted list in force

```
$ .venv/bin/python -m tools.gundam_cards.cli restrictions
== banned / restricted cards, list of 2026-09-25 (https://www.gundam-gcg.com/en/news/01_279.html) ==
   banned (no copies): GD01-020 Anksha
   restricted (2 copies at most): ST02-016 Corsica Base
   banned pair: ST01-010 Amuro Ray  +  ST05-010 Mikazuki Augus
   banned pair: GD01-008 Guntank  +  GD05-015 M1 Astray Shrike
   vanilla group (a Unit card that is Lv.2 with cost 1, 2 AP, and 2 HP, and without effects): any two different ones are a banned pair; at most 4 cop…
```

The list is applied to the decks the tools find and to the decks they suggest: a deck that breaks it is flagged `!`, and `suggest` never builds one.

## How current is what I am looking at?

- `value` prints when its prices were pulled.
- `coverage` and `packages` say which source and window they read (for example, the online example decks since a date).
- Everything is computed from the data on disk, so run `sync-tcgplayer` before you shop.
