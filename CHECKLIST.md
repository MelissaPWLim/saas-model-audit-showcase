# The 19 tests

Every model gets all 19, in order. Severity is the default for that test. Some tests escalate when the figure goes into an investor or board pack.

| # | Test | What it checks | Default severity |
|---|---|---|---|
| 1 | Deferred revenue on annual upfront billing | Revenue on annual contracts is recognised over the service period, not when invoiced | Critical |
| 2 | SaaS metric definitions | Each KPI matches its stated definition, ties to the ARR bridge and P&L, and uses one period basis | High, Critical in a board pack |
| 3 | ARR definition | ARR counts only contracted recurring subscription revenue and the definition is stated | High, Critical in a board pack |
| 4 | Balance sheet integrity | The balance sheet balances without a plug and cash flow is derived from it | Critical |
| 5 | Payroll loading | Personnel cost is built per role with employer on-costs, hire dates and current country rules | High |
| 6 | Multi-entity and FX | Intercompany matches and is eliminated, and translation uses the right rate type and direction | High (Medium for rate type or stale rates) |
| 7 | Cash bridge | Closing cash equals opening cash plus EBITDA, capex, working capital and financing | Critical |
| 8 | Opex completeness | Each summary P&L line ties to the full subtotal on its detail tab | Critical |
| 9 | COGS classification | Hosting, embedded licences and customer support sit in cost of revenue | High |
| 10 | Runway | Runway uses average net burn after capex and working capital, and shows n/a when cash generative | High |
| 11 | Check rows and cross-tab ties | Check rows exist, can fail, and tie summaries to detail | High |
| 12 | Hardcodes and inputs | Inputs sit on input sheets and output sheets hold formulas only | Medium (High if it drives cash) |
| 13 | Formula consistency along rows | Each row uses one formula pattern across periods | Medium (High in a key output) |
| 14 | Time logic | One latest-closed-period input drives the Actual and Forecast split, with real dates in headers | Medium |
| 15 | Forecast assumption realism | Each driver agrees with recent actuals, or the departure is evidenced | Medium (High if together they change the cash story) |
| 16 | Revenue actuals from ledger | Actual revenue is booked revenue, not a formula | Medium |
| 17 | Source data hygiene and tie-out | Source data is clean, consistently mapped and ties to the model | Medium |
| 18 | Conventions and labels | Sign and variance conventions are consistent and labels match the logic | Low |
| 19 | Circularity | No circular references, or any intended one sits behind a documented switch | High |

The procedure and red flags behind each test are not published.
