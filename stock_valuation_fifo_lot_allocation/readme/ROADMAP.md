`stock_valuation_fifo_lot` values a receipt as one pool: the FIFO run takes the
pool's average unit cost, rounded to the currency, whichever lot leaves. The
ledger splits a value-only layer (landed cost, price difference, revaluation)
per lot, rounded per lot. The two roundings can differ, e.g. a landed cost of
JPY 11 on a receipt of two serials at 100:

- the ledger gives the serials 5 and 6;
- the first serial delivered is charged 106 (half of 211, rounded), leaving 105
  on the other.

The delivery is still charged 106, so that it adds up to its layer value. Right
after it, each lot of the receipts it consumed from whose ledger differs from
its remaining value gets an adjustment row on its own last incoming layer,
described as *Rounding adjustment: <delivery>*: here +1 for the serial
delivered and -1 for the one still in stock, both on the receipt. Like the
opening adjustments of the backfill, these rows carry no quantity, are not part
of their layer's value, and take its date, so they appear on the receipt date
although the delivery caused them. Filter on *Adjustments* to list them.

Until a lot is out of stock, its remaining value may have more decimals than the
currency, so the ledger matches it to within a rounding step only.
