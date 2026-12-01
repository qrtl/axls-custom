`stock_valuation_fifo_lot` values a receipt as one pool: the FIFO run takes the
pool's average unit cost, rounded to the currency, whichever lot leaves. The
ledger splits a value-only layer (landed cost, price difference, revaluation)
per lot, rounded per lot. The two roundings can differ, e.g. a landed cost of
JPY 11 on a receipt of two serials at 100:

- the ledger gives the serials 5 and 6;
- the first serial delivered is charged 106 (half of 211, rounded), leaving 105
  on the other.

To keep each lot equal to its remaining value, the allocation of a delivery
brings every lot of the receipts it consumed from to its remaining value: the
serial delivered gets -105, and the serial still in stock a value-only row of
-1. A lot can therefore carry rows from a delivery it was not part of, worth
at most a rounding step each.

Until a lot is out of stock, its remaining value may have more decimals than the
currency, so the ledger matches it to within a rounding step only.
