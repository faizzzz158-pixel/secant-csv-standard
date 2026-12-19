# Secant CSV Standard (9-column format)

Public reference for the **9-column CSV format** used by [Secant](https://secantlabs.app/tools/wheel-calculator) (by Secant Labs) to import and export options-wheel cycle ledgers, along with the accounting conventions used by the calculator.

| File | What it is |
| --- | --- |
| [`sample-cycles.csv`](sample-cycles.csv) | A worked example: one AAPL wheel cycle (put sale → roll → assignment → covered call → dividend → called away) |
| [`FORMULAS.md`](FORMULAS.md) | Column definitions, transaction-code mapping, FIFO matching and the formulas for realized P&L, adjusted cost basis, capital at risk, days in trade and annualized ROC |

## Format at a glance

```
Activity Date, Process Date, Settle Date, Instrument, Description, Trans Code, Quantity, Price, Amount
```

- Dates: `M/D/YYYY` in the file, stored and shown as `YYYY-MM-DD` (UTC calendar day)
- `Amount` is the signed cash amount (positive = credit, negative = debit; `($148.00)` means −148.00)
- Option legs are identified from `Description`, e.g. `AAPL 10/17/2026 Put $145.00`

## Scope

- Pure documentation and sample data. No code, no dependencies.
- Conventions are deterministic and rounding is half-to-even to cents; see `FORMULAS.md`.
- Educational and informational reference only. Nothing here is a recommendation to buy or sell any security or contract.
