# Sovereign Wealth Engine v2.5 — System Overview

**Sovereign Wealth Engine v2.5** is an automated, self-custodied portfolio engine that protects capital during market crashes, compounds dividends weekly, screens out weak companies using live SEC government filings, and minimizes taxes—running directly inside your own brokerage account at `$0/mo` serverless cost.

---

## 1. The Core Strategy: The "Barbell" Approach

* **Flagship Core (`70% – 100%` of account):** Blue-chip market leaders (`MSFT`, `NVDA`, `JPM`, `UNH`, `XOM`, `WMT`) and high-income ETFs (`SCHD`, `JEPQ`, `SPYI`, `JEPI`, `XDTE`) priced at `$5.00+`. Built for steady compounding, crash survival, and monthly cash flow.
* **Satellite Pocket (`0% – 30%` of account, matched to risk tolerance):** Screened `$1.50 – $10.00` small- and mid-cap turnaround stocks (`SOFI`, `PL`, `HIMS`, `USEA`, `CURI`). When a Satellite position spikes `+25%` to `+75%`, the engine automatically **sells 50% of the unrealized gain** and sweeps that cash upstream into your Flagship Core.

---

## 2. Three Layers of Crash & Macro Defense

* **Two-Key DEFCON Crash Shield:** If the S&P 500 drops `-3.5%+` in a single day *and* market fear (`VIX`) spikes above `32.0`, the engine triggers a **48-hour buy freeze**, halts risky trades, and sweeps idle cash into **0–3 Month U.S. Treasury Bills (`SGOV`)**. Once `VIX` cools back below `24.0`, it automatically releases that cash back into equities at bargain prices.
* **6 Real-Economy Warning Sensors:** Tracks **shipping/freight (`IYT`)**, **diesel fuel (`HO=F`)**, and **10-Year Treasury yields (`^TNX`)**. When freight slows down or fuel spikes, the engine raises its cash safety floor from **`16%` to `18%`** and tilts toward defensive sectors (Healthcare, Utilities, Consumer Staples).
* **Smart Dip-Buying ("Water vs. Plant" & Red-Day Filter):** Prioritizes watering quality holdings you *already own* when they dip (`RSI <= 38`) ahead of opening new positions, and refuses to chase green intraday spikes unless backed by a verified high-volume earnings breakout.

---

## 3. Built-In Quality & Live SEC Watchdog

* **5-Point Cash-Flow & Liquidity Filter:** Blocks companies with negative operating/free cash flow, heavy debt strain, recent reverse stock splits (`< 90 days`), or thin daily trading volume (`< $500K/day` Satellite, `< $5M/day` Core).
* **Live SEC EDGAR Filing Sentinel:** Scans official SEC filings in real time to **block `S-3` / `F-3` / `424B5` share-dilution shelf offerings** and **reward verified `Form 4` open-market insider purchases** by company executives.

---

## 4. The `10 / 10` Dividend Cascade

1. **Tax Reserve First:** In taxable accounts, ordinary/non-qualified payouts (covered-call ETFs, REITs) automatically set aside your estimated marginal tax rate in `SGOV` so you are never caught short at tax time.
2. **`75% / 25%` Split:** Net dividends route **`75%` into Flagship Core** and **`25%` into Satellite Backstop**.
3. **Weekly `100 / 50` (`2:1`) Dividend Sprinkles:** Every 7 days (when `VIX < 28`), the engine deploys **`2 parts` into your highest-yielding held Core stock** and **`1 part` into your highest-yielding held Satellite stock**—guarded by full cash-flow coverage and a `10-day` crash filter.
4. **Dividend-Growth Shield:** Companies raising dividends by **`+25%` or more** receive a higher profit-trim ceiling (up to **`+75%`**) and a **14-day ex-dividend sell shield** so you never miss a payout.
5. **Self-Paying Low-VIX Margin (`1.35x` Cap):** In calm bull markets (`VIX < 19.0`), eligible taxable accounts (`$2,000+`) can use up to `1.35x` buying power on Core dips—and the instant any margin is used, **new borrowing locks shut** until dividends and trims pay debt back down to `$0.00`.
## 5. Automated Tax Protection & 7-Tier Scaling

* **`366-Day` Long-Term Capital Gains Shield:** Pauses non-emergency profit trims on winning lots held between **335 and 365 days** until they cross **Day 366**, cutting federal capital gains tax rates roughly in half.
* **Cross-Account Wash-Sale Locks:** Automatically blocks re-buying any stock (or substantially identical ETF group like `SPY`/`VOO`/`IVV`) within **31 days** of a loss sale across *all* linked accounts.
* **Q4 Tax-Loss Harvesting (`Nov 15 – Dec 31`):** Harvests qualifying year-end losers to offset gains plus up to `$3,000` of ordinary income while rotating immediately into a non-identical sector peer.
* **50-State U.S. & Global Tax Routing:** Automatically configures tax rates and rules by permanent domicile state (`OK`, `NE`, `CA`, `TX`, etc.) or international wrapper (`US Roth IRA`, `UK ISA/GIA`, and `190+` countries).
* **7-Tier Capital Ladder (`$1,000` to `$100M+`):** Dynamically scales position limits, concentration caps, and order execution (`LIMIT`, `TWAP`, `VWAP`, `POV`) with a `5%` hysteresis buffer to prevent tier flip-flopping.

---

## 6. Competitor Feature Comparison

| Feature / Capability | **Sovereign v2.5** | **J.P. Morgan 55ip** | **Alphathena** | **Wealthfront / Betterment** |
| :--- | :--- | :--- | :--- | :--- |
| **Investment Strategy** | Active Core + Capped Satellite Barbell | Passive index tracking | Passive index tracking | Static ETF / index pies |
| **Crash Defense** | **Two-Key DEFCON (`SGOV`)** + 6 macro sensors | Rides full drawdowns | Rides full drawdowns | Rides full drawdowns |
| **Dividend Engine** | **`75/25` Cascade + Weekly `100/50` Sprinkles** | Basic rebalancing | Basic reinvestment | Basic reinvestment |
| **SEC & Cash-Flow Gates** | **Live SEC `Form 4` & `S-3` dilution blocker** | None | None | None |
| **Tax Optimization** | **`366d` LTCG shield**, Q4 TLH, wash locks, **50-state + global** | Strong U.S. TLH | Strong U.S. TLH | Basic U.S. TLH |
| **Account Minimum & Cost** | **`$1,000+` \| `$0/mo` serverless** | `$50K–$100K+` \| `0.20–0.40%` | `$25K–$100K+` \| `0.15–0.35%` | `$10–$500` \| `0.25%` AUM |

---

## 7. 10-Year Compounding Scenarios (`$5,116` Starting Example, Zero Deposits)

| Strategy / Benchmark | Modeled CAGR | 5-Year Value | 10-Year Value | Crash Behavior |
| :--- | :---: | :---: | :---: | :--- |
| **Sovereign v2.5 — Growth (`HIGH + SPEC`)** | **`~21.0%`** | `$13,270` | **`$34,419`** | DEFCON `SGOV` shield + `30%` Satellite ratchet |
| **Sovereign v2.5 — Baseline (`MODERATE`)** | **`~18.0%`** | `$11,705` | **`$26,777`** | Shallow drawdowns (`~ -2.8%` in 2022 vs. `-18.2%` `SPY`) |
| **Sovereign v2.5 — Conservative (`LOW`)** | **`~14.5%`** | `$10,069` | **`$19,815`** | 100% Blue-Chip Core + `1.0x` cash-only safety |
| **S&P 500 Index (`SPY`)** *(10-Yr Avg)* | `~14.0%` | `$9,868` | `$19,034` | Unhedged (`-18.2%` in 2022, `-34%` in 2020) |
| **Berkshire Hathaway (`BRK-B`)** *(10-Yr Avg)* | `~13.8%` | `$9,763` | `$18,632` | Strong value anchor, no automated tax harvesting |
| **ARK Innovation (`ARKK`)** *(10-Yr Avg)* | `~9.5%` | `$8,054` | `$12,679` | Severe `-75%+` drawdowns in rate-hike cycles |

*(Disclaimer: Modeled and historical figures are for educational illustration only and do not guarantee future performance.)*
