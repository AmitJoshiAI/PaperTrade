# CHANGELOG - strategy and rule changes (date, old -> new, why, evidence, revert condition)

## 2026-11-18: India short options block exposure margin, as Zerodha does (user's request)

Old: a covered short option blocked only its spread's max loss (strike gap x units); a debit spread blocked
nothing. New: India (INR) short options also block exposure margin, 2% of spot x units for NIFTY/BANKNIFTY and
3.5% for stocks (config.OPT_EXPOSURE_MARGIN_PCT). The 10% per-order rule still measures the spread's max loss only,
so what the user may risk is unchanged; only the cash held back changes. US: unchanged (US brokers hold max loss).
Why: the first run with a Kite token showed Zerodha's basket margin far above the paper figure (NIFTY 29 Dec iron
condor Rs 69,232 vs Rs 13,000 paper). Evidence: 31 structures on 18 Nov; Zerodha total = premium paid + exposure
on each short + spread max loss, fitting 2.00% (index) within Rs 250 and 3.5% (ICICIBANK). After the change, on the
same data: debit spreads match (paper 32,796 + premium vs Zerodha 35,462), credit spreads about 4% above Zerodha,
iron condors 10-13% above (the engine charges both sides' max loss, DEFERRED 24d). 61 unit tests pass. Not done:
the condor overcharge, and SEBI's extra 2% on the expiry day. Revert: set both percentages to 0.
Also: Kite quotes in batches of 200 (500 BANKNIFTY keys gave HTTP 400), so all three chains now come from Zerodha.

## 2026-11-17: F&O and US sleeves: credit structures in the candidates, and an event-trade rule (user's decision)

Why: both sleeves were at zero trades after a month (22 trading days). The user asked to raise the 10% per-order
limit to 30%; the journals showed the limit was not the blocker (a NIFTY spread used about 1% of the sleeve and
passed for up to 9 lots; the reviewer wrote "no view" daily, and the strategist wrote "credit structure, not
buildable" for the RBI decision of 4 Dec). The limit stays at 10%; the user agreed to these two changes instead.

1. Candidates (both sleeves) now table bull put spreads, bear call spreads and iron condors beside the debit
   structures: short strikes about one expected move (the ATM straddle) from ATM, wings 2 steps out in India and 1
   listed strike in the US. PASS/FAIL is the engine's own check run leg by leg on a copy of the book. Every row
   shows max loss as % of the sleeve, an "event-trade size" marker (max loss <= 2%), a fill estimate and a quote
   label. DEFERRED 17 done.
2. Event-trade rule (ROUTINE_PROMPT.md 5c, STRATEGIST_PROMPT.md step 5, RISK_LIMITS.md): for every scheduled
   catalyst that touches an index or a held or queued name, each sleeve takes one structure, one lot, max loss at
   most 2% of the sleeve, queued 3-10 trading days before the event, closed at the first open after it or at 50%
   of max gain. The kind follows the strategist's view type. First case: RBI 4 Dec.
3. Two pricing errors found while proving the fills (structural):
   - US: before the US open Yahoo shows no bid/ask and a junk implied vol; the engine priced legs at $0.00 and
     rejected them, so NO US option order could fill at the usual run time. Now priced from the IV backed out of
     the last session's trades, labelled a model price; an order with no usable price waits instead of being
     rejected.
   - India: fills used NSE's listed per-strike IV, which can disagree with the bid/ask (BANKNIFTY 62,700 CE:
     listed 13.67%, mid implies 14.63%). Fills now use the IV implied by the strike's bid/ask mid when both
     sides are quoted. A BANKNIFTY condor tabled at 71.14 credit filled at 38.84 before and 59.63 after.

Evidence: in a copy of the repo, on real NSE chains of 16 Nov and the real 17 Nov open, a NIFTY bull put spread
and a BANKNIFTY iron condor written as the table prints them filled, margin and equity balanced, and a naked
short was still rejected; an EEM bear call spread filled pre-market on live Yahoo data; a full daily run in a
second copy on 17 Nov produced the new tables without errors (81 PASS rows); 52 unit tests pass. Not proven: no
trade has been placed by the reviewer yet; US fills were checked on one pre-market snapshot only; the Kite margin
column was not exercised; the dashboard text change was not viewed in a browser. Known engine gaps are DEFERRED 24.

Review and revert: count event trades in the weekly strategist review. At 10 closed event trades, keep, resize or
stop the rule on their net P&L after charges. Stop it earlier if event trades have lost 5% of either sleeve
(Rs 25,000 / about $265) in total. Reverting the rule is a prompt edit; the candidates rows can stay.

Addendum, same day (after the first real run with the new tables, 17 Nov 18:51 IST): the reviewer wrote that no
RBI trade was expected, for two reasons, both fixed. (1) The 14 Nov strategist review still said "credit structure,
not buildable, no order"; ROUTINE_PROMPT.md now says to read that as the "priced in" view type. (2) The December
expiry block came only from thesis events, and the Bajaj thesis was closed on 14 Nov, so only the 23 Nov expiry was
tabled. New calendar file strategy_reviews/events.json (kept by the strategist) feeds the candidates: each listed
F&O event gets its own expiry block and its chain is fetched; US events are listed with the tabled expiry that
covers them. Seeded with RBI 4 Dec, FOMC 9 Dec, US CPI 10 Dec. Evidence: a full run in a copy fetched the real
29 Dec NSE chains and tabled NIFTY and BANKNIFTY iron condors, PASS, event-trade size fits, all four legs with
two-sided quotes; 59 unit tests pass. Not yet seen in the real journal (first on 18 Nov).

## 2026-11-11: US sleeve ignores an unfinished US session (structural: data error)

Old: the US market date was the newest daily bar Yahoo returned. GitHub starts the scheduled 17:33 IST run 5-10
hours late (Actions log: 23:00-04:10 IST on every weekday since 22 Oct), so some runs land while New York is
open; the run of 01:08-01:28 IST on 11 Nov recorded "US market date 2026-11-10" from a partial bar and wrote a
2026-11-10 row to state/us_equity_curve.csv. New: a bar for today's New York date fetched before 16:20 New York
is dropped before the cache is written; the market date is the last completed session. While a session is open,
option orders wait (the chain is intraday), options are marked by the labelled Black-Scholes fallback, the US
candidates file is not rewritten, and the journal says so in one line. Stock orders still fill at the open of a
completed session. Evidence: real Yahoo bars with the clock set to 14:58 New York on 10 Nov give market date
2026-11-09, and at 16:30 give 2026-11-10; 20 unit tests pass. Not yet seen on a live mid-session run. Nothing is
restated: the US sleeve has never traded, and the next run after a close rewrites the 2026-11-10 row. Cron
times are unchanged. Open gaps are DEFERRED 22. Revert: none expected; remove if the daily run is moved to a
trigger that cannot land in US hours.

## 2026-11-07: FINRA TAF 2024-25 rates -> dated table 2025-2029 (structural: fee error)

Old: $0.000166 per share sold (max $8.30), $0.00279 per option contract (the 2024-25 rates). New: a table by
calendar year from finra.org's SR-FINRA-2024-019 fee adjustment schedule (read directly 7 Nov 2026): 2026
$0.000195 / $9.79 / $0.00329; 2027 $0.000232 / $11.61 / $0.00390; 2028 and 2029 as listed. Picked by the
year of the run, so the 1 Jan steps apply themselves. Proposed by the strategist's fourth run today
(PROPOSAL 2026-11-07, DEFERRED 20). Effect: a few cents per US sell; the US sleeve has not traded, nothing is
restated. The fortnight limit in the change policy is for strategy rules, not for corrections of a published
fee to its source; this is the second such US correction in a week and both are closed. Revert: a new FINRA
filing.

## 2026-11-07: NSE cash transaction charge 0.00297% -> 0.00307% (structural: fee error)

Old: `NSE_TXN = 0.0000297` (Rs 297/crore, the pre-March transaction charge without the IPFT contribution).
New: `NSE_TXN = 0.0000307` (Rs 307/crore each side). Evidence: NSE circular NSE/FA/73061 dated 27 Feb 2026,
effective 1 Mar 2026, read directly (https://nsearchives.nseindia.com/content/circulars/FA73061.pdf), and
zerodha.com/charges shows 0.00307%. Futures (Rs 183/crore) and options (Rs 3,553/crore of premium) in the
same circular match the code; DEFERRED 6 and 19 closed. Effect: Rs 1 per Rs 10 lakh traded per side plus GST,
about Rs 0.14 on a Rs 1.2 lakh round trip; no past trade is restated. Revert condition: a later NSE circular.

## 2026-11-07: Zerodha Kite Connect, data only (design)

Decision: subscribe to Kite Connect on the user's own account and use it for DATA ONLY: option chains with
depth, the broker's official open/close for a daily fill check against Yahoo, and basket margins. No order,
modify or cancel call may exist in the code (test-enforced). Static IP not bought: SEBI's April 2026 rule
needs it only for API order placement. Design, phases and the user's setup steps: KITE_SETUP.md. Phase 1
changes no fill, mark, rule or prompt; it measures. Revert condition: if the fill check shows Yahoo and
Zerodha opens within 5 bps on 20 trading days, phase 2 is not needed and the subscription can be dropped.

## 2026-11-06 - F&O candidates: event expiry when a catalyst falls after the current monthly expiry

- **Why** (DEFERRED.md #12): the Bajaj Finance thesis is built around the RBI decision of 4 Dec 2026, but the
  candidates listed only the 23 Nov monthly expiry (plus NIFTY's weekly), so the reviewer could not price any
  structure still open on the event day.
- **What changed**: `candidates.fno_event_dates(market_day)` lists every proposed or open catalyst /
  second_order thesis whose event_date (or rule_due_date, if later) is after the market date and whose
  post_event_applied is empty. For each, the first monthly expiry ON or after the event
  (`chains.event_expiry`, holiday shifts from NSE's list) is added to the candidates as
  "event: <slug> <date>" (journal heading "Event: bajaj-finance-rbi-december 2026-12-04 expiry 2026-12-29").
  NIFTY and BANKNIFTY get it for every such event; a stock only for its own theses' events. It is skipped
  when it is an expiry already shown (event before the current monthly expiry), and replaced by a warning
  when NSE does not list it yet (stocks list about three monthlies). The daily fetch asks NSE for the same
  expiry (`chains.refresh(..., event_dates=)`, resolved against the listed dates, only if listed) so the rows
  are real chain mids, not the model. On 6 Nov: NIFTY, BANKNIFTY and BAJFINANCE get 2026-12-29; ONGC,
  HINDPETRO and ICICIBANK do not. Journal headings now capitalise the first letter only (`.title()` mangled
  the slug); the dashboard card's summary line keeps showing the monthly expiry. ROUTINE_PROMPT.md step 5c
  tells the reviewer what the "Event:" expiry is.
- **Deliberate exclusion**: crude-ongc-vs-hpcl has rule_due_date 2026-12-15 (its time box) but its rule fired
  on 6 Nov (post_event_applied filled, exits queued), so it adds no event expiry. Drop that check and ONGC and
  HINDPETRO would get 2026-12-29 too.
- **Evidence**: a fetch from a home connection on 6 Nov 2026 21:08 IST returned BANKNIFTY 2026-12-29 (146
  strikes in the +/- band, 225 two-sided quotes, ATM IV 14.0%); the cached snapshot (same date) was rewritten
  with it, the 23 Nov bid/ask/IV unchanged. Most December strikes off the 500-point grid had bid/ask spreads of
  Rs 400-640 (59,100 CE 1,021 / 1,658), so those mids are rough.
- **Not changed**: the current monthly and weekly expiries and their labels, `resolve_expiry` ("current" /
  "next"), marks, fills, the US candidates (except "Nearest in range" heading capitalisation). The reviewer
  still writes the exact expiry date shown in an order.
- **Revert if**: the extra expiry fetch makes the NSE step fail or time out on the runner, or the event rows
  mislead (for example a far-month structure passes on wide-spread mids that the fill does not get).

## 2026-11-06 - US SEC Section 31 fee 0.0000278 -> 0.0000206 (structural: wrong constant)

- **Why**: the first weekly strategist review found the code carried the old $27.80 per million; the SEC
  advisory for fiscal 2026 sets $20.60 per million from 4 April 2026. Read directly on sec.gov
  (rules-regulations/fee-rate-advisories/2026-2) on 6 Nov 2026; the advisories index (updated 21 Aug 2026)
  shows no newer Section 31 advisory. No past figure changes: the US sleeve has not traded.
- **Revert**: if a later Section 31 advisory sets a different rate (the rate lasts until 60 days after the
  fiscal 2027 appropriation is enacted).

## 2026-11-06 - US candidates: macro ETFs, PASS-only tables, pre-market pricing

- **Why**: the 5 Nov review found the US 10% per-order limit (about $529) binding: one SPY / QQQ contract
  costs $800-1,600. The fix is instrument choice, not a looser limit.
- **Universe** (`config.US_CANDIDATE_TICKERS`): SPY and QQQ kept for reference; added XLF, KRE, XLE, XLU,
  XLP, XLV, GDX, SLV, EWZ, EEM, TLT; the five cheap stocks stay. Non-reference tickers are shown only while
  their close is <= `US_CANDIDATE_MAX_PRICE` ($65); the rest are named in one line. On 6 Nov that kept XLF,
  XLE, XLU, SLV, EWZ, EEM and left out KRE, XLP, XLV, GDX, TLT.
- **Tables list only what passes** (both candidates sections and the dashboard cards): strike rows where at
  least one side fits the 10% limit, PASS structures; each failing structure is one line; an underlying
  where nothing fits is one line under "Did not fit".
- **Pre-market pricing**: at 17:33 IST (US pre-market) Yahoo shows bid = ask = 0 and a meaningless IV on every
  contract, so the 5 Nov candidates were mostly "no quote". Yahoo's IV is now trusted only with a bid or ask;
  otherwise one IV is backed out of the latest session's near-the-money last trades (median) and every strike
  is priced from it, labelled "model (BS on IV implied by last trades)". A spread whose debit falls outside
  0..strike gap is shown n/a (inconsistent prices) instead of PASS.
- **Not changed**: the US sleeve's own fills and marks (us.py quote()) still need a two-sided quote or the
  stored IV; pre-market they fall back the same way as before.

## 2026-11-04 - F&O and US candidates, real NSE option chains, 2026 charge rates, lot-size fixes

- **Why**: in 12 daily reviews the F&O and US sleeves never traded. The journal gave the reviewer only
  index levels, VIX and the SPY price: no premiums, expiries or structures, so it always decided "none".
- **New journal sections** "## F&O candidates" (after "## India F&O sleeve") and "## US candidates" (after
  "## US sleeve"), the same data in `docs/data.json` ("candidates") and two dashboard cards. Code:
  `papertrade/candidates.py`. India: NIFTY, BANKNIFTY and every `FNO_STOCKS` symbol held by an open thesis
  or named by a queued thesis order (today ONGC, HINDPETRO, ICICIBANK, BAJFINANCE); current monthly expiry
  plus NIFTY's nearest weekly; ATM-2..ATM+2 CE/PE per unit, per lot and as % of sleeve equity; bull call
  spread, bear put spread and long straddle with max loss / gain / breakeven and PASS/FAIL computed the way
  `derivbook.check_open` will check the orders. US: SPY, QQQ, F, PFE, INTC, SOFI, BAC
  (`config.US_CANDIDATE_TICKERS`), nearest monthly 14-42 days out, real yfinance chain mids. Every row is
  labelled with its pricing source.
- **Real NSE option chains** (`papertrade/chains.py`): the daily run fetches them with curl_cffi Chrome
  impersonation and cookie priming (as scanner.py), caches each to `state/chains/<SYM>.json` (latest only,
  committed). The endpoints the brief named (`option-chain-indices`, `option-chain-equities`) answered 404
  and `{}` on 4 Nov 2026: NSE replaced them with `option-chain-contract-info` (expiry list) and
  `option-chain-v3` (one expiry per call), which are used; the old ones are tried only as a fallback.
  Effect on the F&O sleeve: option MARKS use the chain's bid/ask mid when two-sided (else Black-Scholes on
  the chain's IV, else the old VIX / realised-vol model); FILLS stay on the model at the next open but use
  the IV of the latest chain dated BEFORE the fill day (no look-ahead) instead of VIX. Expiry dates snap to
  NSE's listed dates (a holiday moves an expiry a day earlier: 24 Nov 2026 -> 23 Nov). A failed fetch is
  soft: the run continues on the model and the journal's F&O observations say why. The sleeve had no
  positions or orders when this changed, so no past number moves.
- **Charges** (`costs.py`): futures STT 0.02% -> 0.05% sell side (from 1 April 2026, Zerodha's bulletin;
  verified in broker notes 4 Nov 2026). NSE transaction charges futures 0.00173% -> 0.00183% and options
  0.03503% -> 0.03553% (2026 sources; NOT verified on NSE: VERIFY). Effect on the thesis sleeve: a new paper
  SHORT pays 0.05% STT; the open HINDPETRO short's cover is a buy (no STT), so its exit cost changes only by
  the 0.0001% txn difference (about Rs 0.07).
- **Lot sizes** (`config.FNO_STOCKS`), checked against NSE's fo_mktlots.csv (NOV-26 series) on 4 Nov 2026:
  HDFCBANK 550 -> 650 and TCS 175 -> 225 (both were wrong); BAJFINANCE added (lot 750, step 10) for the
  queued Bajaj Finance thesis order. NIFTY 65, BANKNIFTY 30 and the rest confirmed. JAN-27 series changes
  HDFCBANK to 750, INFY to 500, TCS to 250: update config then. The daily run re-checks the table against
  NSE and warns on any mismatch. Tuesday expiries confirmed (broker notes, 4 Nov 2026, and NSE's list).
- **Momentum and thesis sleeves**: no rule change. Evidence: see the 2026-11-04 commit message (journal and
  state diffs of the same-date re-run).
- **Revert if**: the NSE fetch breaks the daily run (it is wrapped: it should never), or chain marks prove
  unreliable (for example one-sided quotes after hours); the model path is unchanged and is the fallback.

## 2026-10-17 - Thesis sleeve added (momentum sleeve unchanged)

- **What**: a second, separate paper book for macro / economic-theme positions held weeks to years, each
  with a written thesis in `theses/<slug>.md`. Code in `papertrade/thesis.py`; review process in
  THESIS_REVIEW.md (weekly, Fridays).
- **Capital: ADDED, not carved out.** `THESIS_CAPITAL = 500000` is new paper money on top of the momentum
  sleeve's Rs 5,00,000, kept in a new `state/thesis_portfolio.json` (created by the first run). Total paper
  capital is now Rs 10,00,000. (First drafted as Rs 2,00,000; raised to Rs 5,00,000 at the
  user's request before any run used it, so no thesis state ever existed at 2,00,000.) Carving it out of the Rs 5,00,000 was rejected because it would mean
  rewriting `state/portfolio.json`, the equity curve and past journals. The momentum sleeve's capital,
  rules, files and Rs 1,250/day target are unchanged.
- **Rules of the sleeve**: max 25% of sleeve equity per thesis (`THESIS_MAX_POSITION_PCT`; a thesis file
  may set lower); orders queued in `decisions/thesis_orders.json` fill at the next open with the same CNC
  charges and 0.05% slippage; a numeric `invalidation_price` hit on the close queues a SELL for the next
  open automatically. Any NSE symbol is allowed, not only Nifty 50.
- **Evidence the momentum sleeve did not change**: old and new code were run on the same inputs (the
  committed state for 2026-10-15, and an 8-day replay 2026-10-06..15 from an empty book with fills and a
  same-day re-run). `state/*`, `decisions/pending_orders.json`, `decisions/executed_*.json` (except the
  wall-clock `generated_at`), the momentum part of every journal and of `docs/data.json` were
  byte-identical. Journals gain a "## Thesis sleeve" section above "## Claude's review"; the dashboard's
  hero is relabelled "Momentum sleeve equity".
- **Revert if**: the thesis step ever changes a momentum file or fails a daily run. It is wrapped so a
  failure is logged and the momentum run is still saved.

## 2026-10-17 - Thesis sleeve: catalyst theses (momentum sleeve unchanged)

- **What**: thesis files gain `type: theme | catalyst` (missing = theme, so existing files are unchanged).
  A catalyst thesis is positioned BEFORE a scheduled event and must give `event`, `event_date` (ISO) and
  `post_event_rule`; the run rejects the file (with a journal warning) if any is missing. New optional
  field `post_event_applied`, filled in by the reviewer.
- **Engine**: shows a "### Catalyst theses" table with days to the event; from the first trading day after
  `event_date` it writes "CATALYST RULE DUE" until `post_event_applied` is set, a SELL for the thesis is
  queued, or it is closed. It does not apply the rule itself: the rules are free text.
- **Review**: catalysts are checked on the first trading day after the event, any weekday
  (THESIS_REVIEW.md "Catalyst check", ROUTINE_PROMPT.md step 9). The reviewer may queue only the SELL the
  post-event rule specifies.
- **Why**: the user's examples (an IPO listing, a +20% day after results plus a dividend) were made by
  holding before a known date; the theme type had no notion of a date.
- **Evidence the momentum sleeve did not change**: same old-vs-new comparison as the entry above
  (committed 2026-10-15 state, and the 8-day replay with a catalyst thesis added): byte-identical.

## 2026-10-17 - Thesis sleeve: second-order theses and paper shorts (momentum sleeve unchanged)

- **What**: thesis files gain `type: second_order`: an event, the obvious winner held LONG and the
  non-obvious losers held SHORT, as a `legs:` block of `{symbol, side, weight, rationale}` (plus optional
  `market` / `currency`). It needs the catalyst fields; optional `rule_due_date` moves the post-event rule's
  due date (a reaction trade is often opened after the event, so the rule cannot fall due the day after
  the event). Single-symbol theses are unchanged: they are treated as one LONG leg.
- **Paper shorts**: `decisions/thesis_orders.json` accepts `side: SHORT | COVER` and a `leg`. A short is
  negative qty, proceeds credited at entry, charged as a Zerodha futures trade (new `FUT` product in
  `costs.py`: brokerage min(0.03%, Rs 20), STT 0.02% sell, NSE 0.00173%, SEBI 0.0001%, stamp 0.002% buy,
  GST 18%; marked VERIFY against zerodha.com). Total short notional <= 50% of the lower of sleeve capital
  and equity (`THESIS_MAX_SHORT_PCT`); a SHORT is clipped to it. Short proceeds cannot fund a BUY (buys
  are limited to cash minus open short value). Every short is labelled "PAPER SHORT: needs F&O to execute"
  in the ledger (`label` column and reason), journal, dashboard and CLI.
- **US tickers**: `market: US` (or an explicit Yahoo ticker containing a '.', with `currency`). Prices
  stay in USD; cash, P&L and equity are in INR at the fixed `USD_INR = 84.0` (placeholder) in config.
  `data.download_symbols` maps such symbols to the right Yahoo ticker; the Nifty 50 download is unchanged.
- **Fills**: each leg fills at its own first open after the decision date (a US leg on the US calendar).
  Previously the fill day was the first date in the combined price index; for symbols trading on the
  same calendar this is the same day.
- **Ledger**: `state/thesis_trades.csv` gains columns `thesis, leg_side, currency, fx, label` (the file
  did not exist yet; an older file keeps its header). `price` is in the listing's currency, money columns
  in INR.
- **Journal / dashboard**: "### Second-order theses (winner vs losers)" with each leg's unrealised and
  realised P&L and the thesis' combined P&L; dashboard cards show winner vs losers side by side. The
  catalyst due-flag covers every leg: it stays up until each held leg has an exit queued.
- **Evidence**: (1) a scratch test drove a long INR leg and a short USD leg through entry, a mark up, a
  mark down and exit, plus the 50% short limit and bad orders: every number matched a hand calculation to
  the paisa. (2) Old and new `thesis.py` on the same single-symbol scenario (cap-sized BUY, BUY by amount,
  invalidation SELL, catalyst flag): portfolio, equity curve, trades, journal lines and thesis-file edits
  identical. (3) `run --offline` on the committed state, old vs new code: `state/*` and the journal
  byte-identical; `pending_orders.json` and the momentum part of `docs/data.json` identical apart from
  the wall-clock `generated_at` stamps.
- **Not done**: no per-leg stop (`invalidation_price` is ignored on second-order theses); lot sizes,
  futures margin blocking, F&O-list membership and FX moves are not modelled.
- **Revert if**: a short or a US leg ever changes a momentum file, or the FUT rates turn out wrong (fix
  the rates first).

## 2026-10-17 - Catalyst scanner added (no trading rule changed)

- **What**: `papertrade/scanner.py` pulls free news feeds (NSE announcements and results RSS, BSE
  corporate announcements via BSE's public JSON, ET Markets and ET Stocks RSS, Moneycontrol RSS, CNBC top
  news RSS) and Yahoo quotes for `watchlist.yaml` (Nifty 50 + open/proposed thesis symbols + WAAREEENER,
  META, CRWV, NBIS). Flags a move of more than 4% vs the previous close or volume above 3x the 20-day
  average; scores headlines on watchlist names, catalyst keywords, moving symbols and thesis matches.
  Writes `alerts/<date>.json`, `alerts/latest.md`, `docs/alerts.json`. New dashboard section "Alerts"
  under the header. `.github/workflows/scanner.yml` runs it every 30 minutes, 09:00-15:30 IST, weekdays.
  `SCANNER_PROMPT.md` is the brief for an hourly cloud routine that writes second-order notes to
  `alerts/notes/` and may draft theses under `theses/proposed/` (not read by the engine). New dependency:
  PyYAML 6.0.3.
- **Why**: the Waaree IPO (Oct 2024) and Meta GPU-rental (1 July 2026) examples were found after the
  move. The scanner exists to see such events on the day.
- **Evidence it does not touch trading**: it reads only `theses/*.md` and `watchlist.yaml`, writes only
  `alerts/` and `docs/alerts.json`, and imports nothing from engine, strategy, portfolio or thesis.
  First real run, 2026-10-17 03:45 IST (a Saturday, so Friday's data): 6 of 7 feeds OK (Moneycontrol 403),
  54 symbols priced, 7 flagged (TECHM +8.5% on 8.1x volume, WIPRO +6.0%, TCS +4.9%, INFY +4.6%,
  BHARTIARTL volume 3.7x, CRWV -11.9%, NBIS -12.2%), 58 alerts kept, 8 HIGH.
- **Found while building**: Yahoo's daily bar for 2026-10-16 on NSE symbols had volume but no Close.
  Dropping it silently judged Thursday's move instead (it flagged NESTLEIND -7.8%, a Thursday move, and
  missed TECHM's +8.5% Friday). The scanner now uses the last 5-minute price for such a bar. The momentum
  sleeve's own download (`data.py`) drops rows without a Close and was NOT changed; worth checking
  whether its 17:30 run ever sees the same gap.
- **Revert if**: the scanner commits ever conflict with the daily run, or the alerts are judged noise
  after two weeks of use (then tune `HIGH_SCORE`, the keyword weights or `watchlist.yaml` first).

## 2026-10-17 - India F&O and US sleeves added; Claude made the decision-maker (momentum and thesis sleeves unchanged)

- **What**: two more separate paper books, Rs 5,00,000 each, ADDED on top (total paper capital Rs 20,00,000):
  - **India F&O** (`papertrade/fno.py`): NIFTY, BANKNIFTY and the stocks in `config.FNO_STOCKS`; futures priced
    spot x (1 + 6.5% x days/365); options by Black-Scholes on the spot with India VIX (index) or 1.5x 30-day
    realised vol (stock): mark-to-model, not market quotes. Monthly expiry, auto-roll of futures, options settle
    at intrinsic. Margin 12% (index) / 20% (stock) of notional, blocked from cash.
  - **US** (`papertrade/us.py`): Rs 5,00,000 at the fixed USD_INR 84 ($5,952.38); stocks/ETFs long and paper
    short; options at the mid of real Yahoo option chains, with a labelled Black-Scholes fallback on the chain's
    implied vol. Zero commission, SEC fee and FINRA TAF.
  - Shared accounting and risk rules in `papertrade/derivbook.py`, enforced in code: max 5 positions, risk per
    order at most 10% of sleeve equity, no naked short options, free cash must cover margin, daily-loss circuit
    breaker at 3% of capital (no new positions until the next Monday). All limits listed in the new
    `RISK_LIMITS.md`.
  - Costs: new `OPT` product and `us_charges()` in `costs.py`; `data.download_tickers()` for raw Yahoo tickers
    (`download_symbols` behaves exactly as before). Journal gains "## India F&O sleeve", "## US sleeve" and
    "## All sleeves"; dashboard gains a four-sleeve strip in the header, two new sections and a combined chart;
    CLI gains `fno status` and `us status`.
- **Values that differ from the brief that commissioned this** (the brief said to verify them; 2026 sources
  say otherwise, so the newer values are used; all marked VERIFY in config/costs):
  NIFTY lot 65 and BANKNIFTY 30 (not 75 / 35: revised from the January 2026 series); stock futures expire on
  the last Tuesday (not Thursday: NSE moved all equity derivatives to Tuesday in September 2025); options STT
  0.15% of sell premium and of exercised intrinsic (not 0.1%: raised from 1 April 2026 by Budget 2026-27).
  **Not changed, flagged**: futures STT in `costs.py` is still 0.02%; the same sources say 0.05% since
  1 April 2026. Changing it would change the thesis sleeve's paper-short costs, so it is left for the user.
- **Autonomy (the user's decision)**: the daily reviewer (ROUTINE_PROMPT.md) now takes all paper decisions for
  the thesis, F&O and US sleeves without waiting for approval: it may activate drafted theses from
  `theses/proposed/`, open new theses of any type it can justify with the checklist, queue F&O and US orders
  (each with a written `reason` and `risk_check`; the engine rejects an OPEN without them) and close positions.
  Every decision gets a dated entry in the journal's "Claude's review"; rule-level changes go here. The hourly
  catalyst reviewer (SCANNER_PROMPT.md) may activate at most one drafted second_order or catalyst thesis per
  run when every checklist answer is concrete. Neither may edit code, config, limits or the momentum sleeve's
  orders. THESIS_REVIEW.md and DAILY.md updated to match (the old "a new position needs the user's agreement"
  rule is gone).
- **Consequence to know**: at this capital the 10% per-order rule rejects every future in the list (one NIFTY
  lot needs about Rs 1.8 lakh margin against a Rs 50,000 limit). The F&O sleeve can in practice hold long
  options and covered spreads only. Left as specified; changing it is the user's call.
- **Evidence**: hand-checked against raw Yahoo bars (future entry, carry, margin, MTM, roll; long call vs a
  numerical integration of the lognormal payoff; covered short call; US stock long; US long and short call from
  the real AAPL chain): every figure matched to the paisa / cent (one 1-paisa rounding difference in futures
  sell charges). Old (HEAD) and new code on copies of the committed state, `run --offline` and `run`: momentum
  `state/*`, `decisions/pending_orders.json` (apart from the wall-clock `generated_at`), the momentum and thesis
  parts of the journal and of `docs/data.json` byte-identical; thesis state and orders identical. That state has
  no fills (Yahoo's 16 Oct NSE bar has no Close), so a 9-day replay from an empty book (5-15 Oct, 15 momentum
  fills) was also run old vs new: every momentum and thesis file and journal part identical.
- **Not modelled**: SPAN margin changes after entry, early exercise, option skew/liquidity, FX moves, tax.
- **Revert if**: either new sleeve ever changes a momentum or thesis file or fails a daily run (each step is
  wrapped so a failure is logged and the other sleeves are still saved).

## 2026-10-17 - USD/INR: daily Yahoo rate replaces the fixed 84.0; US sleeve re-initialised

- **Why**: the fixed `USD_INR = 84.0` was wrong. Yahoo `USDINR=X` closed at 95.78, 95.29, 95.15, 94.52 and
  94.96 over the last five bars (13-17 Oct 2026). At 84 the US sleeve's Rs 5,00,000 was $5,952; at the
  real rate it is about $5,290.
- **What**: new `papertrade/fx.py`. `get_usd_inr(date)` / `lookup(date)` download USDINR=X daily closes
  (same yfinance path as `data.py`), cache them in `state/fx_rates.csv` (date, rate, source, fetched_at)
  and return the close on or before the date; if the download fails, the cache; only with no cache,
  `config.USD_INR_FALLBACK = 95.0`. Each source is logged and named in the journal. `engine.run_day` sets
  the NSE-date rate into `config.USD_INR` / `FX_TO_INR["USD"]` before the thesis sleeve runs (thesis US legs
  use it); the US sleeve uses the close on or before its US market date.
- **US sleeve**: starting capital is Rs 5,00,000 / USD/INR of its start date, stored as `start_fx` in
  `state/us_portfolio.json`. INR equity each day = USD equity x that day's rate, so a rupee move is P&L;
  `state/us_equity_curve.csv` gains `usd_inr, fx_date, day_pnl_inr, day_fx_pnl_inr, total_pnl_inr,
  fx_pnl_inr`, and the journal and dashboard show "of which FX". Limits and the circuit breaker stay in
  USD (an FX move alone never trips the breaker).
- **Re-initialised**: `state/us_portfolio.json` and `state/us_equity_curve.csv` had been created on
  2026-10-16 at 84.0 ($5,952.38). No US order had ever filled, so the first run with this code
  re-created them at 94.5248 (Yahoo close of 2026-10-16): $5,289.62. The code does this only when the
  book has no `start_fx` AND no position or trade; otherwise it keeps the book and labels 84.0 as its
  legacy start rate.
- **Evidence**: HEAD vs new code on copies of the committed state (`run` and `run --offline`; the online
  run included real momentum fills at the 16 Oct open): momentum and thesis state, `pending_orders.json`
  (apart from `generated_at`), F&O state and orders, and the journal's momentum, thesis and F&O sections
  byte-identical. The thesis export differs only in `usd_inr` (84.0 -> the day's rate); no thesis has a US
  leg today. FX split checked by hand: rate 94.5248 -> 95.00 with a $10 loss gives INR P&L 1,563.63, of
  which FX 2,513.63 on the day (previous USD equity x rate change).
- **Revert if**: Yahoo's USDINR=X proves unreliable (it had a 93.55 print on 2026-08-26 between 95.70 and
  95.43, likely a bad tick); then switch the source, not back to a fixed rate.

## 2026-10-21 - Stale-data guard; repair of the 2026-10-16 rows corrupted on 2026-10-19

- **What happened**: on 2026-10-19 at 18:41 and 18:49 UTC two daily runs (commits `8e4cf79`, `ce21afe`,
  "daily run 2026-10-16") ran after the run that had processed 2026-10-19 (`24fb905`). Yahoo returned a
  history ending 2026-10-16, and `engine.run_day()` treated the 16th as today: it re-marked every sleeve as of
  the 16th, rewrote the 16th's equity rows and journal, and regenerated `pending_orders.json` from the 16th's
  close, which replaced the COALINDIA SELL decided on the 19th until a later run re-proposed it.
- **Damage found** (HEAD `99b6f80` vs the last good run `24fb905`):
  - `state/thesis_equity_curve.csv` 2026-10-16: `352087.14, 147241.6, 499328.74, 4, 284.76`
    (cash, market value, equity, positions, costs), although the thesis positions were opened at the
    19 Oct open. Correct row: `500000.0, 0.0, 500000.0, 0, 0.0`.
  - `state/thesis_portfolio.json`: WAAREEENER `highest_close` 2565.40 (the 16 Oct close, before the
    position existed) instead of 2516.26.
  - `journal/2026-10-16.md` regenerated with the 19th's positions.
  - `docs/data.json`: the thesis and combined equity curves carried the bad 16 Oct row.
  - Momentum, F&O and US 16 Oct rows: same values as `24fb905` (no positions changed between the days, or
    none held), so not corrupted. `pending_orders.json` was already corrected by later runs (COALINDIA SELL,
    decision 2026-10-19). The US sleeve also got a 2026-10-19 row from data of a session still in progress
    (the run was during US hours); later runs replaced it with the final bar.
- **Repair**: the thesis curve, the WAAREEENER `highest_close` and `journal/2026-10-16.md` restored
  byte-for-byte from `24fb905` (the journal never had a written review). `docs/data.json` regenerated by
  `export` from prices cut at 2026-10-19; it differs from the committed file only in those 16 Oct values
  and `generated_at`. `journal/2026-10-19.md` not touched.
- **Guard** (`papertrade/staleness.py`): after the download and BEFORE anything is written (including the
  price cache), the latest price date is compared with the latest date in `state/equity_curve.csv`,
  `thesis_equity_curve.csv`, `fno_equity_curve.csv` and the cached parquet. Older: log
  `stale data from Yahoo (<date> < <recorded>)`, write nothing, exit code 3. Equal: the same idempotent
  re-run as before. Newer: a new day. The thesis and F&O sleeves re-check their own curve; the US sleeve
  (own calendar) is skipped, untouched, if its data ends before its last row; the USD/INR cache ignores a
  history that ends before it; `export` ignores a price cache older than the recorded state.
- **Workflow**: `daily.yml` turns exit code 3 into a warning and skips the commit and Pages steps; any other
  failure fails the job before the commit step, so nothing partial is committed.
- **Evidence**: a scratch test (stale online and offline: exit 3 and no file changed; equal date run twice:
  identical files apart from `generated_at`; equal date online: passes; US-only stale: skipped and untouched;
  FX stale: cache untouched). Old vs new code on copies of the repaired state, `run` and `run --offline`, plus
  a 9-day replay with momentum fills: momentum, thesis and F&O output byte-identical.
- **Not fixed (follow-up)**: the US sleeve can still record a row from a US session that is in progress
  when a run starts after 13:30 UTC (the retry and push-triggered runs); the next run re-marks it.

## 2026-10-28 (daily reviewer)
- Applied the Waaree catalyst post-event rule one day after the results (reported 27 Oct evening; estimated date was 28 Oct). Set event_date to 2026-10-27 as the thesis rule allows. PROPOSAL (not applied): have the engine/scanner flag a catalyst thesis when its company files results before the estimated event_date. Evidence: Waaree exit one day late.

## 2026-11-06 (orchestrator, Claude)
- **Momentum entry rule**: a buy now also requires a positive 63-day return (`strategy.propose`, entry
  candidates only; the trend filter, ranking and all exits are unchanged). Old value: any rank <= 5 name
  passing the trend filter; new value: the same, and `momentum > 0`.
- **Why**: a momentum strategy that buys names with a negative lookback return because only 3-5 names pass
  the trend filter is buying the absence of momentum. Evidence (small sample, 3 closed trades): all three
  closed trades were entries with a negative 63-day return and all three lost (COALINDIA -1,827, HDFCLIFE
  -3,041, ADANIPORTS -2,679); the five current holdings all have positive 63-day returns today. Counter-
  example: DRREDDY was bought at -0.5% and is +12%. Proposed by the daily reviewer on 19, 21, 22 and 23 Oct.
- **Side effect checked**: the gate is on entries only, so no held name is force-sold; verified on 6 Nov
  closes that all five holdings have positive 63-day returns (+7.9% to +21.8%).
- **Revert if**: after 20 closed trades the gated strategy's average closed P&L is below the ungated one on a
  paper replay, or the sleeve sits in cash for more than 15 consecutive trading days while the Nifty rises.
- **Deferred**: the 5-day re-entry cooldown after a trend-break sell (one case, ADANIPORTS; subsumed by this
  gate since that re-entry was at -0.9%).

## PROPOSAL (2026-11-06) - US sleeve: SEC Section 31 fee rate (weekly strategist; not applied)

- **Old -> new**: `US_SEC_FEE = 0.0000278` ($27.80 per million of sell notional) -> `0.0000206` ($20.60 per million).
- **Evidence (structural: a cost error)**: SEC Fee Rate Advisory 2026-2 (https://www.sec.gov/rules-regulations/fee-rate-advisories/2026-2,
  issued 27 Feb 2026): fiscal 2026 rate $20.60 per million from 4 April 2026, in force until 60 days after the FY2027 appropriation
  is enacted; FINRA Information Notice 3/17/26 repeats it. Read via WebSearch excerpts (WebFetch blocked in the routine sandbox).
- **Expected effect**: US sell-side regulatory fees about 26% lower (a $500 sale: $0.0139 -> $0.0103). No past number changes:
  the US sleeve has never traded.
- **Revert if**: the sec.gov page, read directly by the user's session, shows a different rate in force.


## PROPOSAL (2026-11-07) - US sleeve: FINRA Trading Activity Fee 2026 rates (weekly strategist; not applied)

- **Old -> new**: `US_FINRA_TAF_SHARE` 0.000166 -> **0.000195**; `US_FINRA_TAF_CAP` 8.30 -> **9.79**;
  `US_FINRA_TAF_CONTRACT` 0.00279 -> **0.00329** (rates effective 1 Jan 2026).
- **Evidence (structural: a cost error)**: FINRA SR-FINRA-2024-019 fee adjustment schedule, fetched directly 7 Nov 2026
  (https://www.finra.org/rules-guidance/rule-filings/sr-finra-2024-019/fee-adjustment-schedule): 2024 and 2025 $0.000166/share
  (max $8.30) and $0.00279/contract; **2026 $0.000195/share (max $9.79), $0.00329/contract**; 2027 $0.000232 (max $11.61),
  $0.00390; 2028 $0.000240 (max $12.05), $0.00404; 2029 $0.000249 (max $12.50), $0.00420; "fee increases take effect on
  January 1 of the year stated". The code holds the 2024-25 figures. (The finra.org rulebook page still displays the old
  footnote by default; its 2026 version was not opened.)
- **Suggested shape**: a small dated table so the 1 Jan 2027 step ($0.000232 / $11.61 / $0.00390) applies by itself.
- **Expected effect**: about 17% higher TAF on US sells (100 shares: $0.0166 -> $0.0195). No past number changes: the US sleeve has never traded.
- **Fortnight rule**: this is the second US-sleeve cost correction within 14 days (SEC fee, 6 Nov). Both are data
  corrections, not strategy rules; the user's session decides whether the policy's one-per-fortnight limit applies to them.
- **Revert if**: the finra.org Schedule A version dated 1 Jan 2026 shows different figures.

## PROPOSAL (2026-11-14) - Delivery DP charge 15.93 -> 15.34 (weekly strategist; not applied)

- **Old -> new**: `DP_CHARGE_PER_SELL` 15.93 -> **15.34** (Rs per scrip per delivery sell day, GST included).
- **Evidence (structural: a cost error)**: https://zerodha.com/charges, fetched directly 14 Nov 2026: "DP charges: Rs 15.34
  per scrip (Rs 3.5 CDSL fee + Rs 9.5 Zerodha fee + Rs 2.34 GST)". The code comment says Rs 13.5 + 18% GST = 15.93. The
  rest of the delivery and options rows on the same page match `costs.py`.
- **Expected effect**: Rs 0.59 less per delivery sell (momentum SELLs, thesis SELLs); about Rs 6 over the 4 + 3 sells to
  date. Past trades are not restated.
- **Fortnight rule**: a fee correction to its published source, like the NSE, SEC and FINRA fixes (CHANGELOG 2026-11-07).
- **Revert if**: a Zerodha contract note or a newer charges page shows Rs 15.93.

## PROPOSAL (2026-11-28) - US sleeve: risk-free rate in the Black-Scholes fallback 0.04 -> 0.042 (weekly strategist; not applied)

- **Old -> new**: `US_RISK_FREE_RATE` 0.04 -> **0.042** (`papertrade/config.py`, marked "VERIFY / update by hand").
- **Evidence (structural: an input out of date)**: Federal Reserve H.15, https://www.federalreserve.gov/releases/h15/,
  fetched 28 Nov 2026: 25 Nov 2026 3-month Treasury bill (secondary market) 4.16%, 3-month constant maturity 4.34%,
  effective fed funds 3.88%. A 25 bp FOMC hike on 9 Dec is ~98-99% priced (CME FedWatch via search excerpts), which
  lifts bill yields further.
- **Expected effect**: cents per contract on 3-4 week US options priced by the fallback (all four EEM condor legs are
  model-priced before the US open). No restatement. DEFERRED #26.
- **Fortnight rule**: the only US-sleeve proposal since the FINRA fix (7 Nov).
- **Revert if**: H.15 3-month bill yield falls below 3.9%.

## PROPOSAL (2026-12-26) - US sleeve: FINRA TAF table 2027-2029 rows two years early (weekly strategist; not applied)

Structural (wrong constant). `US_FINRA_TAF_BY_YEAR` in `papertrade/costs.py` holds 2027 (0.000232, 11.61, 0.00390),
2028 (0.000240, 12.05, 0.00404), 2029 (0.000249, 12.50, 0.00420). FINRA's fee adjustment schedule
(https://www.finra.org/rules-guidance/rule-filings/sr-finra-2024-019/fee-adjustment-schedule, fetched 26 Dec 2026)
keeps $0.000195 per share, max $9.79 per trade, $0.00329 per contract for 2026, 2027 AND 2028; the step to
0.000232 / 11.61 / 0.00390 comes on 1 Jan 2029, then 0.000240 / 12.05 / 0.00404 (2030) and 0.000249 / 12.50 /
0.00420 (2031). Proposed: 2027 and 2028 -> (0.000195, 9.79, 0.00329); 2029 -> (0.000232, 11.61, 0.00390); add
2030 (0.000240, 12.05, 0.00404) and 2031 (0.000249, 12.50, 0.00420). Expected effect: from 1 Jan 2027 US sells are
charged about 16% less TAF than the code would charge (options $0.0006 per contract; at most $1.82 per capped
share trade); cents on the SLV condor close (14 Jan). Nothing to restate (no 2027 trade yet) if done before the
Mon 4 Jan run. Revert condition: a later FINRA filing that moves the 2027 rate. DEFERRED #35.

## PROPOSAL (2027-01-02) - India F&O: stock lot sizes for the JAN-27 series (weekly strategist; not applied)

Structural (data out of date). `FNO_STOCKS` in `papertrade/config.py` holds HDFCBANK 650, INFY 400, TCS 225; NSE
fo_mktlots.csv for the JAN-27 series (the current monthly since the 29 Dec expiry) gives HDFCBANK **750**, INFY **500**,
TCS **250** (daily run 1 Jan 2027, F&O observations: "LOT SIZE MISMATCH ... Fix config.FNO_*"; the config comment itself
says to update these lines when the January 2027 series becomes current). Proposed: set the three lots to 750 / 500 / 250
and clear the "from the JAN-27 series" comments. Expected effect: candidate sizing, premium and margin of any stock option
on those names are 15-25% too small today; nothing held (the sleeve holds only a BANKNIFTY condor), nothing to restate.
Fortnight rule: first F&O-sleeve proposal since 17 Nov. Revert if: NSE fo_mktlots.csv shows other figures for the
current series. DEFERRED #37.
