# KRX-FIN-001 — Kraken CLI Financial Instruments, Paper Trading and Risk Assessment

**Record type:** Draft financial-risk and simulation case-study note
**Disposition:** PROPOSED — NOT ADOPTED — NOT FILED — NON-EXECUTORY — NOT IMPLEMENTED — NOT FUNDED
**Governance posture:** S0 HOLD — ACTIVE
**Execution authority:** 0.0000 / NONE
**Authorized capital allocation:** $0.00
**Runtime and trading verification:** Not performed

This note examines financial instruments, paper-trading assumptions, leverage, liquidation, funding, and jurisdictional constraints visible in Kraken CLI v0.6.0 source and documentation. It is not a trading recommendation, suitability determination, investment analysis, profitability estimate, or authorization to use live funds.

No market operation, paper trade, live trade, account transaction, deposit, withdrawal, funding, Earn allocation, or futures action was performed. No financial capital was committed. This note does not modify FIA-KNOW-001 v0.1, FIA-R01 through FIA-R06, FIA-AUTH-001 v0.1, or any other FIA baseline.

## 1. Scope and evidence basis

**Product:** Kraken CLI

**Product release:** v0.6.0

**Upstream source commit inspected:** `981418e32c40f523628d0f359af729194fe936c7`

**A11 repository placement:** Separate branch `docs/kraken-cli-financial-risk-assessment`

**Evidence states:**

- **DOCUMENTED:** Present in repository documentation.
- **SOURCE-INSPECTED:** Located in the pinned source tree.
- **STATICALLY ANALYZED:** Behavior inferred from source and tests without execution.
- **RUNTIME-VERIFIED:** Not established in this note.
- **INDEPENDENTLY VERIFIED:** Not established in this note.

The separately reported A11 commit and upstream Kraken CLI commit identify different repositories and artifacts. This note does not establish correspondence between source revision, release artifact, or a deployed binary.

## 2. Financial instruments visible in the product

Repository documentation identifies the following product classes:

| Instrument class | Source/documented scope | Principal risk questions |
|---|---|---|
| Crypto spot | Approximately 1,400 spot pairs | Liquidity, fees, slippage, custody, pair eligibility, market outages |
| Tokenized U.S. stocks and ETFs (xStocks) | Approximately 170 instruments; source documentation says unavailable to U.S. persons | Current eligibility, instrument availability, contractual and custody terms |
| Forex | Approximately 12 fiat pairs | Currency eligibility, trading hours, spreads, execution, jurisdiction |
| Perpetual futures | Approximately 200+ contracts | Leverage, mark/index prices, funding, liquidation, maintenance margin, venue outages |
| Fixed-date and inverse futures | Approximately 22 contracts in the documented examples | Contract specifications, settlement, basis, leverage, expiration and margin |
| Earn and staking | Multiple flexible, bonded, timed and instant strategies | Liquidity, lockups, counterparty risk, rewards, penalties and state changes |

Instrument count and availability are product claims, not evidence that a particular customer, entity, or U.S. jurisdiction can access or legally use a product. The controlling framework remains:

**Product availability != customer eligibility != account permission != execution authority.**

## 3. U.S. jurisdiction and eligibility boundary

The repository documentation states that xStocks are unavailable in the United States or to U.S. persons. The scope of that statement, legal advice, account classification, and current enforcement was not independently established.

Futures and margin products require separate examination of:

- Customer residency and entity classification.
- Account-level eligibility.
- Product availability.
- Legal and contractual restrictions.
- Exchange permission flags.
- Institutional authority and funding source.
- Applicable anti-abuse, sanctions, tax, accounting, and fiduciary requirements.

No U.S. xStock instrument was treated as available for A11 analysis. No conclusion was made regarding eligibility for other products.

## 4. Spot paper-trading model

The source describes spot paper accounts as event-sourced journals. An epoch starts from configured capital and may apply maker/taker fees and a flat slippage rate.

### 4.1 Documented/source-inspected mechanics

- Market orders fill at once against the simulated ask or bid adjusted by slippage.
- Crossing limit orders fill at once at the touch; crossing is evaluated against bid/ask.
- Resting limits are settled when a later paper verb reconciles them against current live quote state.
- A resting buy/sell fills at the limit price once the market crosses the limit, not at a more favorable market price.
- Maker/taker roles determine the fee model.
- No partial fills are documented for the spot paper engine.
- Spot paper balances are journal-reproduced from event records.
- Reset starts a new epoch and retains historical journal data rather than erasing it.

### 4.2 Source code distinctions

The spot paper engine:

- Uses exact `Decimal` calculations.
- Calculates the fill price from bid/ask plus configured slippage.
- Refuses an order when the account lacks the cash or balance required.
- Records a journal event for decisions and settlements.
- Rebuilds account state by folding the journal.
- Treats a venue/quote failure as a best-effort input to some account reads rather than silently claiming a live fill.

These source characteristics support internal reproducibility of a simulated journal for a specified implementation. They do not establish market realism.

### 4.3 Known fidelity limits

The spot paper model does not establish:

- Queue priority or order-book position.
- Partial fills.
- Market impact.
- Depth-based fill prices.
- Exchange fee changes during a simulated run.
- Latency between signal and submission.
- Cancel and amend races.
- Repeated state changes caused by concurrent venues or processes.
- Partial network responses or exchange interruptions.
- Consistent behavior during unusual spreads or stale quotes.
- Counterparty or settlement risk.

Paper P&L is therefore a result under assumptions, not a forecast or an execution guarantee.

## 5. Futures paper-trading model

The repository describes futures paper trading as a near-parity margin simulation with all eight named order types, position netting, leverage, liquidation, funding, and margin tracking. It also lists several deliberate differences from live futures.

### 5.1 Source/documented mechanics

The futures paper engine models:

- Market, limit, post-only, stop, take-profit, trailing-stop, IOC, and FOK placement.
- Collateral and available margin.
- Position leverage and netted exposure.
- Margin reservations for open orders.
- Position aggregation/netting.
- Mark-price valuation.
- Liquidation when a breaching mark reaches the modeled liquidation threshold.
- Funding accrual based on public funding rate data.
- Partial fills for IOC and reduce-only orders.
- Depth-based fill calculations for accepted futures IOC/FOK requests.

The source uses exact `Decimal` arithmetic and locks state during futures paper reads and mutations.

### 5.2 Known or documented simplifications

The repository explicitly identifies:

- Resting limit and post-only orders fill as soon as the market reaches the price, with no maker queue priority.
- Fills use a bid/ask snapshot and do not model depth-based slippage outside IOC/FOK or reduce-only logic.
- A post-only order is treated as crossing at or through the last trade or mark; live venue behavior may differ.
- Edit behavior for post-only can differ in edge cases.
- `order-status` accepts a single ID in paper mode, while live mode may accept multiple IDs.
- Futures paper state is global rather than assigned to spot-style named workspaces.
- Resting add-on orders reserve margin at the lower of existing and requested leverage until fill.
- Market, mark/index/last, and public funding feeds can be unavailable or stale.

These differences are material and must be included in any future backtest or simulation analysis.

### 5.3 Liquidation and funding limitations

The source reconciliation logic:

- Checks liquidation against a modeled maintenance-margin threshold.
- Liquidates breached positions at the available mark price.
- Accrues funding in whole interval units.
- Skips funding and reconciliation on unpriced symbols.
- Marks positions at entry when marks are unavailable.

The implementation does not establish actual venue liquidation behavior, bankruptcy/insurance-fund rules, partial liquidation behavior, slippage during forced liquidation, fees during liquidation, or margin-mode-specific live execution semantics.

## 6. Paper/live stage separation

The following stages must remain distinct:

| Stage | What it establishes | What it does not establish |
|---|---|---|
| Strategy proposal | A hypothesis or rule set exists | Historical performance or live suitability |
| Historical backtest | Performance under explicitly chosen assumptions | Real fills, queue priority, or live profitability |
| Paper simulation | State transitions under the pinned paper engine | Live execution quality or profitability |
| Live execution | Transactions occurred under venue and account conditions | Independent evidence that the strategy is suitable or profitable |
| Reconciled results | Local records were compared with authoritative account records | Institutional approval or compliance |

Paper performance must not be promoted into live suitability merely because the command vocabulary is similar.

## 7. Workspace promotion and financial control

`workspace promote` is a live allocation transition, not a conversion of paper fills into live transactions.

Source and documentation indicate that promotion:

- Requires qualifying experiment evidence.
- Refuses active sessions and open paper orders.
- Requires backing in the master account.
- Provides a live-trading briefing.
- Requests confirmation.
- Rechecks allocation backing.
- Writes a journal era marker and changes the workspace manifest to live.

The live named workspace remains an accounting allocation over the real Kraken account. It is not a venue subaccount. Kraken does not enforce the allocation against the rest of the account.

Therefore:

- Promotion creates a live execution context.
- It changes which ledger and venue fills subsequent commands address.
- It may expose real account funds and API permissions already available to the process.
- It does not create independent custody, separate ownership, or separate legal authority.
- It does not by itself establish that the trade strategy is legally or financially suitable.

## 8. Leverage and liquidation risk

Futures paper support for leverage and liquidation is useful for modeling, but it is not an assurance of safe live futures behavior.

Potential unverified live risks include:

- Sudden gap moves.
- Mark-price divergence.
- Index or last-price divergence.
- Limit and stop slippage.
- Insufficient depth.
- Partial fills.
- Liquidation slippage.
- Funding-rate changes.
- Maintenance-margin changes.
- Collateral movement and cross-margin interactions.
- Realized and unrealized P&L timing.
- Position netting across contracts or accounts.
- Margin pool and venue availability.
- Single-symbol or platform outages.
- Loss beyond a simplistic modeled collateral balance where live venue terms permit.

No advertising or documentation leverage figure establishes a customer's actual leverage entitlement.

## 9. Fees, slippage, and execution-quality assumptions

Financial conclusions must identify the exact fee and slippage assumptions.

For spot paper:

- Maker/taker fee terms can be configured offline or copied from account fees.
- Flat slippage applies to taker fills.
- Default slippage is zero.
- Limit crossing may fill at the touch or limit depending on configuration.

For futures paper:

- A fee fraction is initialized at account creation/reset.
- Taker-style placement, resting fills, liquidations, and funding interact differently.
- No full live fee schedule, fee-tier change, or venue-specific order-cost model is proof of actual execution cost.

Neither paper model establishes spread capture, adverse selection, latency arbitrage, or market-impact effects.

## 10. Cross-market and economic-data generalization

Only a general architecture was source-inspected. Kraken CLI is primarily a Kraken execution and market-data interface. It does not itself establish a complete A11 intelligence engine for:

- Equities.
- ETFs.
- Broader foreign-exchange markets.
- Commodities.
- Macroeconomic indicators.
- Corporate financial statements.
- Proprietary alternative data.
- Independent valuation models.
- Cross-venue reconciliation.

Any future multi-asset use requires separate sources, schemas, validation, and reconciliation. Instrument and currency normalization must not erase revision history or source-specific terms.

## 11. Failure, recovery, and duplicate-risk scenarios

Financial research and execution systems must preserve:

- Retrieval failure.
- Timeout and partial response.
- Stale or missing marks.
- Invalid or contradictory prices.
- Authentication failure.
- Insufficient-margin rejection.
- Rejected order state.
- Network ambiguity after a write.
- Duplicate submission risk.
- Partial cancel or partial fill.
- Interrupted session.
- Restart and replay behavior.
- Reconciliation against actual ledger and venue state.

Source-visible error contracts include `verify_first` for uncertain writes. A future live implementation must treat a write as unconfirmed until independently reconciled; a blind retry can duplicate an order or cause unintended additional risk.

## 12. Financial evidence register

| ID | Question | Status |
|---|---|---|
| KRX-F01 | Which source/release is modeled? | Pinned source v0.6.0 / commit `981418e32c40f523628d0f359af729194fe936c7`; release artifact not verified |
| KRX-F02 | Is xStock unavailable to U.S. persons? | DOCUMENTED; current legal and account applicability not independently verified |
| KRX-F03 | What spot fill assumptions apply? | SOURCE/DOC-INSPECTED: live/touch bid/ask, fees, flat slippage, no spot partial fills |
| KRX-F04 | What spot paper assumptions remain untested? | Queue priority, partial fills, depth, latency, impact, outages |
| KRX-F05 | What futures paper assumptions apply? | SOURCE/DOC-INSPECTED: leverage, margin, netting, mark/trigger/liquidation/funding, limited depth model |
| KRX-F06 | How accurately do futures paper liquidations match live? | NOT ESTABLISHED |
| KRX-F07 | How are funding intervals modeled? | SOURCE-INSPECTED; live schedule and exchange treatment not independently verified |
| KRX-F08 | Does paper P&L prove profitability? | NO; no runtime or live outcome evidence |
| KRX-F09 | Does promotion convert paper fills into live fills? | NO; source confirms paper-to-live allocation transition only |
| KRX-F10 | Is a live workspace a separate venue account? | NO; it is an allocation ledger over the master account |
| KRX-F11 | Are live derivatives suitable for JBCW/A11? | NOT DETERMINED |
| KRX-F12 | Are live or paper results independently reproducible? | OPEN |

## 13. Proposed A11 financial-record assertions

Future financial records should explicitly preserve, at minimum:

- Instrument and venue identifiers.
- Customer/entity eligibility status.
- Asset, currency, and contract multipliers.
- Observation and retrieval timestamps.
- Bid, ask, mark, index, last, and order-book context where applicable.
- Source identity and revision.
- Raw snapshot or immutable reference.
- Fee, slippage, funding, and margin assumptions.
- Simulation or live mode.
- Software and schema versions.
- Reconciliation state.
- Execution and fill uncertainty.
- Verification and reviewer status.

This is a record-design recommendation. It does not establish that any record currently exists or that a control is satisfied.

## 14. Source references

Primary pinned-source references:

- [`README.md`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/README.md)
- [`guides/paper-trading.md`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/guides/paper-trading.md)
- [`guides/workspaces.md`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/guides/workspaces.md)
- [`crates/kraken-paper/README.md`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-paper/README.md)
- [`crates/kraken-paper/src/spot/engine.rs`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-paper/src/spot/engine.rs)
- [`crates/kraken-paper/src/futures/engine/mod.rs`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-paper/src/futures/engine/mod.rs)
- [`crates/kraken-paper/src/futures/engine/placement.rs`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-paper/src/futures/engine/placement.rs)
- [`crates/kraken-paper/src/futures/engine/reconcile.rs`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-paper/src/futures/engine/reconcile.rs)
- [`crates/kraken-paper/src/futures/engine/margin.rs`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-paper/src/futures/engine/margin.rs)
- [`DISCLAIMER.md`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/DISCLAIMER.md)

## 15. Disposition

**KRX-FIN-001 remains proposed and non-executory.**

- Financial instruments: DOCUMENTED and SOURCE-INSPECTED.
- Spot paper mechanics: SOURCE-INSPECTED and STATICALLY ANALYZED.
- Futures paper mechanics: SOURCE-INSPECTED and STATICALLY ANALYZED.
- Paper/live fidelity: NOT RUNTIME-VERIFIED.
- U.S. eligibility: DOCUMENTED; independently applicable legal status NOT VERIFIED.
- Leverage suitability: NOT DETERMINED.
- Live execution risk: NOT TESTED.
- FIA control satisfaction: NOT ESTABLISHED.
- Implementation authority: NOT ESTABLISHED.
- Authorized capital: $0.00.
- S0 HOLD: ACTIVE.

This note does not authorize account access, paper trading, live trading, deposits, withdrawals, staking, Earn allocation, derivatives activity, margin use, or any financial commitment.
