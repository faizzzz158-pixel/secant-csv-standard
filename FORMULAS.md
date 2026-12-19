# Secant 9-Column CSV — Format and Calculation Conventions

Reference for the CSV format accepted and produced by [Secant](https://secantlabs.app/tools/wheel-calculator) (Secant Labs), and the deterministic accounting rules behind its cycle ledger. See [`sample-cycles.csv`](sample-cycles.csv) for a worked example.

## 1. Columns

```
Activity Date, Process Date, Settle Date, Instrument, Description, Trans Code, Quantity, Price, Amount
```

| Column | Required | Notes |
| --- | --- | --- |
| Activity Date | yes | Trade/activity date. File format `M/D/YYYY`; stored and displayed as `YYYY-MM-DD` (UTC calendar day). |
| Process Date | no | Broker processing date; informational. |
| Settle Date | no | Settlement date; informational. |
| Instrument | yes | Ticker symbol, e.g. `AAPL`. Supports characters `.`, `/`, `-` (e.g. `BRK.B`, `BRK/B`). Not truncated. |
| Description | yes | Free text. For option rows it identifies the contract: `TICKER M/D/YYYY Call|Put $STRIKE` (also matches strings like `Option Assignment for AAPL 10/17/2026 Put $145.00`). |
| Trans Code | yes | See §2. |
| Quantity | yes* | Unsigned integer > 0 after removing commas and a trailing `S`/`L` suffix (`"1S"` → 1). May be empty for `CDIV` (= 0). |
| Price | no | Per-share or per-contract price; tolerates `$` and commas. May be empty. |
| Amount | yes* | Signed cash amount: `312.00`, `$312.00`, `-148.00`, `-$148.00`, `($148.00)` (parentheses = negative). May be empty only for `OEXP`, `OEXCS`, `OASGN` (treated as 0). |

\* Rows with an empty/non-numeric Quantity or Amount where required are rejected (row error) rather than guessed.

## 2. Transaction codes

| Trans Code | Meaning | Ledger destination |
| --- | --- | --- |
| `STO` | Sell to open | Put → opens a Wheel cycle; Call → attaches to a cycle holding enough unencumbered shares |
| `BTC` | Buy to close | Closes an open short option leg (same contract key: ticker + expiration + right + strike), FIFO across cycles. If a same-ticker/same-right/same-quantity `STO` on a different contract occurs within 0–3 days, the pair is treated as a roll: old leg `rolled`, new leg appended to the same cycle |
| `BTO` | Buy to open | Long option pool (not a Wheel cycle); shown in preview; not counted toward saved snapshot capacity |
| `STC` | Sell to close | Closes a long option (preview only for snapshot capacity) |
| `OEXP` | Expiration | Closes open short leg (`expired`, `closeDebit = Amount`) or long option |
| `OEXCS` | Exercise | Closes long option |
| `OASGN` | Assignment | Matches an open short leg with the same contract key (FIFO; partial assignments split the leg). Put assignment → stock lot at `strike × shares`. Call assignment → shares called away at strike |
| `BUY` | Stock purchase | Reconciles to an assigned stock lot (same ticker, shares, within 3 days, price within $0.05): `totalPurchaseCost = |Amount|`; otherwise a standalone lot |
| `SELL` | Stock sale | Reconciles to a called-away/disposed lot (within 3 days, amount within max($5, 2%)): `totalSaleProceeds = Amount` |
| `CDIV` | Cash dividend | Attached to the matching held stock lot (see §3) |
| `ACH`, `INT`, `GOLD`, `SLIP`, `MINT`, `DFEE`, `WIRE`, `RTP`, `REC`, `AFEE`, `GLD`, `SPL`, `SXCH`, `XENT`, `FUTSWP`, `MISC` | Cash/administrative events | Ignored and reported as warnings |

Same-day events are ordered deterministically: expiration/exercise/assignment (0) → `BTC`/`STC` (1) → stock `BUY` (2) → `CDIV` (3) → stock `SELL` (4) → `STO`/`BTO` (5). If the same contract has both an opening `STO` and a closing event on one day, the closing event is ordered after (6). If a ticker has both an `OASGN` and stock trades on one day, `BUY` (7) and `SELL` (8) follow the assignment. Rows are processed in ascending date order, preserving original row order within a day.

## 3. Deterministic FIFO matching

Stock-leg matching never enumerates subsets. For a `BUY` row, candidate lots are the same ticker, unreconciled, and acquired within 3 days of the activity date, sorted by `(acquiredDate, original row index)`. The matcher consumes lots in that order until the row's quantity is met, preferring lots whose price is within $0.05 and then filling across prices (weighted). `|Amount|` is allocated across the matched lots in proportion to each lot's cost with half-to-even rounding to cents, so broker fees follow original cost. `SELL` matching is symmetric (candidates disposed within 3 days, amounts allocated by shares). Lots that cannot be matched stay unreconciled and raise a warning; they are never silently dropped.

Dividends (`CDIV`) attach to a cycle that holds stock of the same ticker with `acquiredDate < dividend date` (earliest such acquisition); if none, to the most recently disposed cycle within 35 days. Unattached dividends raise a warning. The full dividend amount is used (not prorated by shares or days).

## 4. Precision and rounding

- All money is handled in integer cents (no binary floating-point accumulation).
- Proportional splits and per-share displays use **half-to-even (banker's) rounding**; allocation remainders are distributed to cents.
- Display: amounts 2 decimals, per-share cost 4 decimals, percentages 2 decimals. Division by zero yields `null` and is shown as `-`.

## 5. Formulas (per cycle)

```
netOptionPremium       = Σ (open credit − close debit) over option legs in the cycle
totalDividends         = Σ attached CDIV amounts
stockPnL               = totalSaleProceeds − totalPurchaseCost      (null if not disposed)
totalRealizedPnL       = netOptionPremium + totalDividends + stockPnL
adjustedCostBasisPerShare = (totalPurchaseCost − netOptionPremium − totalDividends) / shares
                            (only when a stock lot with shares > 0 exists; otherwise null)
ifCalledPerShare       = strike − adjustedCostBasisPerShare
ifCalledTotal          = ifCalledPerShare × shares   (= totalRealizedPnL when no extra sale fees)
capitalAtRisk          = max(peak concurrent open put collateral, totalPurchaseCost)
peak put collateral    = max over time of Σ (strike × 100 × contracts) for open put legs
daysInTrade            = max(1, closeDate ?? asOfDate − openDate) in UTC calendar days
annualizedROC          = totalRealizedPnL / capitalAtRisk × 365 / daysInTrade × 100
```

`openDate` is the first short-put `STO` date of the cycle (or `min(lot.acquiredDate, STO date)` for a cycle created from a standalone stock lot plus a covered call). `closeDate` is the day the cycle closes; `asOfDate` defaults to the latest event date in the file and may be supplied explicitly.

## 6. Worked example (`sample-cycles.csv`)

AAPL: sell $150 put for $312.00; roll to the $145 put (buy back $148.00, sell new put $420.50); assigned 100 shares at $145 (a $14,500.00 `BUY` row reconciles to the assignment); sell a $155 call for $552.00; receive $25.00 `CDIV`; called away at $155 (a $15,500.00 `SELL` row reconciles).

With `asOfDate = 2026-10-31` (before the call assignment):

| Field | Value |
| --- | --- |
| netOptionPremium | 1136.50 |
| totalDividends | 25.00 |
| stockPnL | null (not yet sold) |
| totalRealizedPnL | 1161.50 |
| adjustedCostBasisPerShare | 133.3850 |
| capitalAtRisk | 15000.00 |
| daysInTrade | 91 |
| annualizedROC | 31.06% |

With the call assignment and sale (`asOfDate` after 2026-11-21):

| Field | Value |
| --- | --- |
| stockPnL | 1000.00 |
| totalRealizedPnL | 2161.50 |
| adjustedCostBasisPerShare | 133.3850 |
| capitalAtRisk | 15000.00 |
| daysInTrade | 112 |
| annualizedROC | 46.96% |
| if-called check | (155 − 133.385) × 100 = 2161.50 |

If `asOfDate` defaults to the latest event date in the file (2026-10-30) in the pre-assignment state, `daysInTrade = 90` and `annualizedROC = 31.40%`.

## 7. Scope and disclaimer

These conventions are provided for transparency and interoperability. They are informational only and are not a recommendation to buy or sell any security or option. Verify figures against your own broker records before relying on them.
