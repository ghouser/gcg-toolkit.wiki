# Meta data: the packages behind the decks

The `gundam_packages` tool shows the analysis the decks are built from. Use `--source tournament` or `--source online`.

## packages

A **package** is a single-color group of cards that are always played together (a pilot and the Units that Link to it, a Unit and its supports). Core members are in 90% or more of the decks that run the package.

```
$ .venv/bin/python -m tools.gundam_packages.cli packages --source online --limit 4
== packages, online example decks since 2026-09-24, per 10000 decks (10000 decks) ==

Marida Kshatriya  [pkg:GD01-044]  2114 decks ( 21%)  red
    ties: 1 combo, 1 synergy
    core     GD01-044  Kshatriya                          100%
    core     GD01-093  Marida Cruz                        100%
    variant: core only  (2114 decks)

Mikazuki Barbatos  [pkg:GD02-054]  2069 decks ( 21%)  purple
    ties: 2 combo
    core     GD02-054  Gundam Barbatos 1st Form           100%
    core     GD03-056  Gundam Barbatos Adapt              100%
    core     ST05-010  Mikazuki Augus                     100%
    variant: core only  (2069 decks)

Suletta Aerial  [pkg:ST13-006]  1653 decks ( 17%)  red
    ties: 1 combo
    core     ST13-006  Gundam Aerial                      100%
    core     ST13-012  Suletta Mercury                    100%
    variant: core only  (1653 decks)

Char Zeong  [pkg:GD04-017]  1450 decks ( 14%)  green
    ties: 1 combo, 1 synergy
    core     GD04-017  Zeong                              100%
... (2 more lines)
```

## package: everything played with one

```
$ .venv/bin/python -m tools.gundam_packages.cli package pkg:ST11-001 --source online
Char Aznable  [pkg:ST11-001]: played in 332 of 10000 decks =   3.3%
  played with no other package: 35 of 332 decks =  10.5%

its own cards (copies of 1328 possible = 4 x 332 decks):
  core     Char's Z'Gok (ST11-001)                      1328/1328 100.0%
  core     ZnO (ST11-004)                               1230/1328  92.6%
  core     Char Aznable (ST11-011)                      1328/1328 100.0%

played with (rates add up to more than 100% when decks run 3+ packages; each partner is its own view):

  with Mikazuki Barbatos: 174 of 332 decks =  52.4% of Char Aznable's decks (joint   1.7% of all)
      Gundam Barbatos 1st Form (GD02-054)          100.0% in those decks ->  52.4% from Char Aznable
      Gundam Barbatos Adapt (GD03-056)             100.0% in those decks ->  52.4% from Char Aznable
      Mikazuki Augus (ST05-010)                    100.0% in those decks ->  52.4% from Char Aznable

  with Amuro Ray: 123 of 332 decks =  37.0% of Char Aznable's decks (joint   1.2% of all)
      Gundam (ST01-001)                            100.0% in those decks ->  37.0% from Char Aznable
      Amuro Ray (ST01-010)                         100.0% in those decks ->  37.0% from Char Aznable

other cards in its decks (copies of 1328 possible), top 20:
  Gundam Leopard (ST11-007)                    1328/1328 100.0%  (synergy)
  Daughseat (ST11-008)                         1328/1328 100.0%  (synergy)
  Kapool (ST11-009)                            1328/1328 100.0%  (synergy)
  Gundam Exia Repair (GD05-050)                1132/1328  85.2%  (other)
  Guntank (GD01-008)                           1024/1328  77.1%  (free floating)
  A Show of Resolve (GD01-100)                  762/1328  57.4%  (free floating)
... (8 more lines)
```

## pairs: pilots and Units

`pairs` shows which pilots make a Unit Link, or which Units a pilot serves, ranked by how real decks pair them:

```
$ .venv/bin/python -m tools.gundam_packages.cli pairs GD01-044 --source online
== pilots that make GD01-044 Kshatriya Link (kind='pilot_name' fragment='Marida Cruz') ==
   rate = how often decks that run GD01-044 also run it (online example decks since 2026-09-24, per 10000 decks); price = TCGPlayer market

   GD01-093  Marida Cruz                        red     pilot       95.3%  $0.45
   ST12-012  Ple-Twelve                         purple  pilot       23.4%  $0.21
```

## Other views

    packages squads --source online     # cards that do the same job (squads)
    packages card GD01-044              # one card: its package, partners, bridges and squads
    packages archetypes --source online # package combinations (= decks), with typical picks
    packages compare                    # tournament vs online: each package's rate in both
