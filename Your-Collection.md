# Your collection

## The file

Your cards live in a plain text file, `shared/data/gundam_collection/my_tcg_collection`: one card per line, a card number and a quantity, in either order. Text after `#` is a comment and blank lines are skipped.

    GD02-041 1          card number, then quantity
    4 GD05-002          quantity, then card number
    ST01-001+ 3         a trailing +, ++ or LK marks an alternate art
    ST05-004 x2         x2 and 2x are fine
    ST05-006 ?          a placeholder for a quantity you still need to count
    # fixed product     a comment

Each line must be exactly a card number and a quantity (no card names). Alt arts (`+`, `++`, `LK`) are tracked but never recommended for purchase. To start a file for the sets you own, `template` prints a line with a `?` for every card in them, for you to fill in or delete:

```
$ .venv/bin/python -m tools.gundam_collection.cli template ST05
# ST05: 16 unique cards with a normal printing in this set. Replace each ? with the quantity,
# or delete the line if the product has none of it (some cards are only in the bonus pack).
ST01-014 ?  # Unforeseen Incident
ST05-001 ?  # Gundam Barbatos 4th Form
ST05-002 ?  # Gundam Barbatos 2nd Form
ST05-003 ?  # CGS Mobile Worker
ST05-004 ?  # Graze Custom
... (11 more lines)
```

## Check it

`check` finds typos, unknown card numbers and cards typed twice before anything else reads the file:

```
$ .venv/bin/python -m tools.gundam_collection.cli check
shared/data/gundam_collection/my_tcg_collection: 629 lines read, 612 distinct cards, 1504 copies counted
  unit 367 cards / 890 copies, pilot 90 cards / 244 copies, command 106 cards / 244 copies, base 49 cards / 126 copies

WARNING (6)
  line 41: ST01-014 Unforeseen Incident is on lines 4, 41; they add up to 4 (typed twice?)
  line 57: ST03-013 Close Combat is on lines 23, 57; they add up to 4 (typed twice?)
  line 73: ST05-014 Fatal Strike is on lines 55, 73; they add up to 6 (typed twice?)
  line 471: GD02-010 Raider Gundam is on lines 462, 471; they add up to 3 (typed twice?)
  line 501: GD03-012 Messala (MA Mode) is on lines 491, 501; they add up to 2 (typed twice?)
  line 609: GD04-063 GN Armor Type-E is on lines 594, 609; they add up to 5 (typed twice?)

OK, 6 warning(s) to look at
```

The warnings above are not errors: a card listed twice adds up, and `check` tells you the total so you can see if it was a mistake.

## Import it

`import` turns your file into `collection.json`. You rarely need to run it yourself: every view re-imports the file when it is newer and has no errors.

## See what it is worth

`value` splits your collection by price band using TCGPlayer market prices. It also separates the bulk (cards worth under $0.50) from the cards worth selling:

```
$ .venv/bin/python -m tools.gundam_collection.cli value
== my collection: 612 cards, 1504 copies, worth $732.98 at TCGPlayer market prices (pulled 2026-10-08 18:06 UTC) ==
   with the bulk ignored (cards of $0.50 or more, the ones worth selling): $537.69 from 74 cards, 165 copies
   bulk (under $0.50 a card): $195.29 from 538 cards, 1339 copies; the total above includes it
   each card is valued at the cheapest regular printing's market price, so an alt art or a pricier printing is valued as the base…

== $10 or more: 3 cards, 9 copies, worth $255.82 ==
   card                                                 copies      each      worth
   Gundam Barbatos 1st Form (GD02-054)                       4    $43.44    $173.76
   Wing Gundam Zero (GD01-024)                               3    $17.34     $52.02
   Argama (GD02-129)                                         2    $15.02     $30.04

== $5 to under $10: 8 cards, 17 copies, worth $122.75 ==
   card                                                 copies      each      worth
   Gundam Barbatos Adapt (GD03-056)                          4     $9.16     $36.64
   Darkness Finger (GD05-110)                                3     $7.91     $23.73
   Corsica Base (ST02-016)                                   3     $6.59     $19.77
   Silver Bullet (GD04-068)                                  2     $5.76     $11.52
   GFreD (GD03-035)                                          2     $5.64     $11.28
   Gundam Epyon (GD02-002)                                   1     $7.31      $7.31
   Gundam Exia (Trans-Am) (GD03-049)                         1     $6.28      $6.28
   GQuuuuuuX (Omega Psycommu) (GD03-034)                     1     $6.22      $6.22

... (70 more lines)
```
