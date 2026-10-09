# Suggesting decks

`suggest` builds a **new** 50-card deck you might not have seen in anyone's list. You give it a package, a plan and colors; it fills the deck from what real decks do and from how well each card fits the plan.

    suggest barbatos aggro PB

The words can come in any order: a package (`barbatos`), a plan (`aggro`, `midrange`, `control`) and two color letters (`PB` for purple/blue; R, B, G, W, P). Leave the colors off and you get one deck per second color.

## How it decides

1. The **core** of the package is locked in.
2. The **shape** (how many Units, pilots, Commands and Bases) comes from found decks with the same plan.
3. Cards are chosen by how often real decks run them and by **plan fit**: cheap hard-hitting Units and Bases for aggro, Blockers and interaction for control.
4. **Links matter.** A pilot adds its stats to a Unit and lets it act the turn it is played, so pilots are valued by the Unit copies they pair with. A Linked Unit without a pilot is a weaker body but is not ruled out. Another package that supplies the pilot comes in **whole** (a partner package).
5. It stays close to known lists (the `--novelty` budget), obeys the banned and restricted list, and ends on exactly 50 cards.

```
$ .venv/bin/python -m tools.gundam_collection.cli suggest barbatos aggro PB --pool 0 --alt-from 99
== suggest: Mikazuki Barbatos aggro  (colors B/P; prefer fit, novelty 0.2) ==

== B/P: Mikazuki Barbatos aggro ==
   reference: 5 found deck(s) with it in these colors: Mikazuki Barbatos, Amuro Ray + Mikazuki Barbatos, Mikazuki Barbatos + Char Aznable (B) ...
   rating of this 50: B/P     aggro     beatdown  8.8  curve 10.0  pressure 10.0  interaction  2.2  advantage  2.6  links  6.7  (finisher 0.0, resilience 4.0)
   you own 43 of 50 copies; band playable; to build the rest: $28.28   ($0.31 to complete, $28.28 to perfect)
   note: 6 found deck(s) with this package are another plan and were not used for known cards
   link pairs: 8 possible (26 Linked Unit copies, 8 pilot copies): a Linked Unit can be used the turn it is played and takes its pilot's stats
   -- core (the package) --
      4 x Gundam Barbatos 1st Form           (GD02-054) unit    own  4    $43.44  the package's core
      4 x Gundam Barbatos Adapt              (GD03-056) unit    own  4     $9.16  the package's core
      4 x Mikazuki Augus                     (ST05-010) pilot   own  6     $0.20  the package's core
   -- partner package: Char Aznable --
      4 x Char's Z'Gok                       (ST11-001) unit    own  2     $1.82  partner package Char Aznable: in 35% of the reference decks
      3 x ZnO                                (ST11-004) unit    own  4     $0.20  partner package Char Aznable: in 35% of the reference decks
      4 x Char Aznable                       (ST11-011) pilot   own  4     $0.25  partner package Char Aznable: in 35% of the reference decks
   -- known cards (found lists) --
      2 x A Show of Resolve                  (GD01-100) command own  2     $1.40  in 100% of the reference decks; aggro fit -0.7
      1 x Corsica Base                       (ST02-016) base    own  3     $6.59  in 100% of the reference decks; aggro fit +0.8
      3 x Hyakuren                           (ST05-006) unit    own  3     $1.61  in 95% of the reference decks; aggro fit +0.8
      3 x Gundam Exia Repair                 (GD05-050) unit    own  0     $8.11  in 91% of the reference decks; aggro fit +0.4
      4 x Hizack                             (GD02-013) unit    own  3     $0.12  in 88% of the reference decks; aggro fit +0.4
      1 x Kapool                             (ST11-009) unit    own  4     $0.60  in 57% of the reference decks; aggro fit +0.2
      3 x Gundam Leopard                     (ST11-007) unit    own  3     $0.26  in 50% of the reference decks; aggro fit +0.8
      2 x Marasai                            (GD02-015) unit    own  3     $0.08  in 50% of the reference decks; aggro fit +0.4
      2 x ReZEL                              (GD01-018) unit    own  2     $1.52  in 34% of the reference decks; aggro fit +0.8
      2 x Efreet Schneid                     (ST12-008) unit    own  3     $0.18  in 17% of the reference decks; aggro fit +0.4
      4 x Acguy                              (ST11-002) unit    own  3     $0.19  in 14% of the reference decks; aggro fit +0.8
   -- pilots and who they pair with --
      4 x Mikazuki Augus                 (ST05-010) Links: Gundam Barbatos 1st Form (GD02-054) x4, Gundam Barbatos Adapt (GD03-056) x4
... (10 more lines)
```

## Reading the output

- **rating of this 50**: the same ratings as `styles`, including `links`.
- **you own X of 50 copies; band; cost**: how close you already are and what the rest costs.
- **link pairs**: how many pilot copies can pair with a Linked Unit copy.
- **sections**: the package core, any partner package, known cards (from found lists), and novel cards (in no found list).
- **pilots and who they pair with**, then **other pilots worth a look**: pilots not in the deck, ranked by how well the Units they Link fit the plan, with their stats added.

The same run, further down:

```
...
      4 x Char Aznable                   (ST11-011) Links: Char's Z'Gok (ST11-001) x4, Acguy (ST11-002) x4, Efreet Schneid (ST12-008) x2
   -- other pilots worth a look --
      Rosamia Badam (GD04-082): aggro fit 5.0; pairs with 2 Unit copies in this deck; would also Link Asshimar (GD05-007), Gabthley (GD02-008), Gaplant (GD04-010)
      Paptimus Scirocco (GD03-084) own 1: aggro fit 4.6; pairs with 2 Unit copies in this deck; would also Link Asshimar (GD05-007), Gabthley (GD02-008), Messala (MA Mode) (G…
      Four Murasame (GD02-085) own 1: aggro fit 4.6; pairs with 2 Unit copies in this deck; would also Link Asshimar (GD05-007), Gabthley (GD02-008), Gaplant (GD04-010)
      Sarah Zabiarov (GD03-087) own 2: aggro fit 4.6; pairs with 2 Unit copies in this deck; would also Link Asshimar (GD05-007), Gabthley (GD02-008), Messala (MA Mode) (GD03…
      Jerid Messa (GD02-086) own 3: aggro fit 4.2; pairs with 2 Unit copies in this deck; would also Link Asshimar (GD05-007), Gabthley (GD02-008), Gaplant (GD04-010)
      Shinn Asuka (ST09-008): aggro fit 3.9; pairs with 0 Unit copies in this deck; would also Link Sword Impulse Gundam (GD04-056), Destiny Gundam (GD04-050), Rey's Blaze Za…
      Yazan Gable (GD03-086) own 3: aggro fit 3.9; pairs with 2 Unit copies in this deck; would also Link Asshimar (GD05-007), Gabthley (GD02-008), Gaplant (GD04-010)
      Kamille Bidan (ST10-011): aggro fit 3.9; pairs with 0 Unit copies in this deck; would also Link Gundam Astray Gold Frame Amatsu (EB01-006), Gundam TR-1 "Hazel-Rah" (EB0…
```

## Options

    suggest suletta control GR --prefer owned --novelty 0.4
    suggest barbatos aggro PB --pool 6       # also list the next best cards by kind
    suggest barbatos aggro --alt-from 99     # no alternatives lines (they are shown for cards of $5 or more)

`--prefer fit|owned|cost` breaks near ties toward the best fit, cards you own, or cheaper cards. `--novelty` (0 to 1) is how many cards outside the found lists it may use.
