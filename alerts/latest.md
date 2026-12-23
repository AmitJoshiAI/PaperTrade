# Catalyst scanner: top alerts, last 24 hours

Generated 2026-12-23 16:15 IST. High score = 6+. Feeds OK: NSE results, BSE announcements (via cffi_api), ET Markets, ET Stocks, Business Standard, BusinessLine, Moneycontrol (via curl_cffi HTML listing), CNBC top news. Failed: NSE announcements (ParseError: no element found: line 1, column 392090).
Quotes: 53 symbols checked, 2 moving.

Paper trading only. Nothing here is an order; the reviewer routine (SCANNER_PROMPT.md) only writes notes and draft theses for the user to approve.

## 1. [8 HIGH] SBI Mutual Fund acquires 2.28% stake in Syrma SGS Technology

- Time: 2026-12-23 09:58 IST
- Source: Moneycontrol
- Link: https://www.moneycontrol.com/news/business/markets/sbi-mutual-fund-acquires-2-28-stake-in-syrma-sgs-technology-14109573.html
- Matched symbols: SBIN
- Keywords: stake sale, M&A
- Thesis match: none
- Score: 8
- Alert id: 9e863b91f229
- Second-order candidates: False match: the scanner matched SBIN, but SBI Mutual Fund is an asset manager buying a minority stake in SYRMA (EMS maker); it is not SBI the bank. A 2.28% fund purchase is portfolio flow, not a business event.

## 2. [7 HIGH] Bharat Electronics Ltd: Announcement under Regulation 30 (LODR) - Bagging/receiving of order(s) or contract(s)

- Time: 2026-12-23 15:34 IST
- Source: BSE announcements
- Link: https://www.bseindia.com/xml-data/corpfiling/AttachLive/08903c83-7716-4bef-b2f6-cf7b5f18c32c.pdf
- Matched symbols: BEL
- Keywords: order win
- Thesis match: none
- Score: 7
- Alert id: 63b382103b4b
- Second-order candidates: Winner: BEL, adds to its defence electronics order book; order size and customer not readable (BSE PDF host blocked from this sandbox), so the size relative to its order book is unknown. / Losers: none clear; defence electronics orders are typically nominated or tendered among a few players and the filing names no rival. / Catalyst: surprise - a routine order-win filing; no dated follow-up known - too thin to draft a thesis without the order value. / Thesis fit: none

## 3. [6 HIGH] CoreWeave debt protection costs ease for fifth day; Nvidia CDS spread widens after S&P rating downgrade

- Time: 2026-12-23 13:47 IST
- Source: Moneycontrol
- Link: https://www.moneycontrol.com/news/business/markets/coreweave-debt-protection-costs-ease-for-fifth-day-nvidia-cds-spread-widens-after-s-p-rating-downgrade-14110015.html
- Matched symbols: CRWV (moving today: CRWV)
- Keywords: rating
- Thesis match: none
- Score: 6
- Alert id: 5bb6cc5b142f
- Second-order candidates: Winner: CoreWeave (CRWV) credit, as its CDS cost eases for a fifth day, so refinancing risk on its GPU-backed debt is fading; headline not opened (sandbox blocks the host), read from the scanner text only. / Losers: Nvidia (NVDA) as its credit spread widens after the S&P downgrade, which raises its financing cost for vendor-financing of customers like CoreWeave; no clear Indian-listed loser, since Indian AI-capex exposure (e.g. data-centre builders) is indirect. / Catalyst: surprise - an S&P rating action; no scheduled event ahead that a position could be taken before. / Thesis fit: none (US names are outside the thesis sleeve's scope; no draft)

## 4. [6 HIGH] Sensex today | Stock Market Live: Sensex trades flat, Nifty touches 25,400; Tech Mahindra, IndiGo lead losers

- Time: 2026-12-23 12:55 IST
- Source: BusinessLine
- Link: https://www.thehindubusinessline.com/markets/sensex-nifty50-today-stock-market-live-updates-23rd-december-2026/article71846269.ece
- Matched symbols: TECHM, INDIGO
- Keywords: none
- Thesis match: none
- Score: 6
- Alert id: c9cffe3a321e
- Second-order candidates: False match: intraday market live blog (round-up), same article series as [18fc7a354996] and [09aa014725df]; IndiGo's weakness is the crude-above-$90 story already noted under [b8cf8038098f].

## 5. [6 HIGH] Sensex today | Stock Market Live: Sensex down 300 pts, Nifty slips below 25,400; Tech Mahindra, IndiGo lead losers

- Time: 2026-12-23 11:34 IST
- Source: BusinessLine
- Link: https://www.thehindubusinessline.com/markets/sensex-nifty50-today-stock-market-live-updates-23rd-december-2026/article71846269.ece
- Matched symbols: TECHM, INDIGO
- Keywords: none
- Thesis match: none
- Score: 6
- Alert id: 09aa014725df
- Second-order candidates: False match: an intraday market live blog (round-up), same series as [18fc7a354996]; no single company event.

## 6. [6 HIGH] Larsen & Toubro Limited: Acquisition (including agreement to acquire)

- Time: 2026-12-23 11:09 IST
- Source: NSE announcements
- Link: https://nsearchives.nseindia.in/corporate/xbrl/REG30_Restructuring_2203_WebXMLFile_20261223_110900413.xml
- Matched symbols: LT
- Keywords: M&A
- Thesis match: none
- Score: 6
- Alert id: 264f7addaa91
- Second-order candidates: Winner: unclear; the filing text could not be opened from this sandbox (NSE archive host blocked), so the target and size are unknown. Likely a bolt-on for L&T's own business, not a re-rating event. / Losers: none clear. / Catalyst: surprise - a Reg 30 acquisition filing; no dated follow-up known. Re-check the XML for target and consideration before any thesis. / Thesis fit: none

## 7. [6 HIGH] L&T Technology Services Ltd: Announcement under Regulation 30 (LODR)-Analyst / Investor Meet - Intimation

- Time: 2026-12-23 11:02 IST
- Source: BSE announcements
- Link: https://www.bseindia.com/xml-data/corpfiling/AttachLive/d29f8605-27a9-4b71-ab9d-c74aff41fc03.pdf
- Matched symbols: LT
- Keywords: results
- Thesis match: none
- Score: 6
- Alert id: b538fb638df0
- Second-order candidates: 

## 8. [6 HIGH] L&T Technology Services Limited: Board Meeting to be held on 19-Jan-2027 to inter-alia consider and approve the Unaudited Financial results of the Company for the Quarterly ended December 2026 .

- Time: 2026-12-23 10:48 IST
- Source: NSE announcements
- Link: https://nsearchives.nseindia.in/corporate/xbrl/PRIOR_INTIMATION_14235_WebXMLFile_20261223_104818493.xml
- Matched symbols: LT
- Keywords: results
- Thesis match: none
- Score: 6
- Alert id: 09206a067c54
- Second-order candidates: Winner: none clear; these are date intimations, an investor-meet notice and a trading-window closure, not news. Matched symbol LT is the parent; the subject is LTTS (a separate listed company). / Losers: none clear. / Catalyst: scheduled - LTTS Q3 results on 19 Jan 2027, 27 days ahead (the trading window closure is the routine pre-results blackout); too far out to draft a catalyst thesis. / Thesis fit: none

## 9. [6 HIGH] L&T Technology Services Limited: the details of Earnings Call for Q3 FY27 scheduled to be held on January 19, 2027 at 18:15 Hours IST.

- Time: 2026-12-23 10:42 IST
- Source: NSE announcements
- Link: https://nsearchives.nseindia.in/corporate/LTTS_23122026104042_LTTSBMIntimation19012027sd.pdf
- Matched symbols: LT
- Keywords: results
- Thesis match: none
- Score: 6
- Alert id: 8fbfee946a49
- Second-order candidates: 

## 10. [6 HIGH] L&T Technology Services Ltd: Closure of Trading Window

- Time: 2026-12-23 10:39 IST
- Source: BSE announcements
- Link: https://www.bseindia.com/xml-data/corpfiling/AttachLive/54209fd5-ea7d-4f5b-8aee-a5fce9dfdc34.pdf
- Matched symbols: LT
- Keywords: results
- Thesis match: none
- Score: 6
- Alert id: 49ac355eebcd
- Second-order candidates: 

## 11. [6 HIGH] L&T Technology Services Ltd: Board Meeting Intimation for Consideration And Approval Of Unaudited Standalone And Consolidated Financial Results For The Quarter And Nine Months Ending December 31, 2026.

- Time: 2026-12-23 10:18 IST
- Source: BSE announcements
- Link: https://www.bseindia.com/xml-data/corpfiling/AttachLive/484f2cb3-0ca2-4e7c-a7a6-de0f5d3a61d5.pdf
- Matched symbols: LT
- Keywords: results
- Thesis match: none
- Score: 6
- Alert id: effa78d11184
- Second-order candidates: 

## 12. [6 HIGH] Trade Spotlight: How should you trade Engineers India, Titan Company, Acutaas Chemicals, Paras Defence, L&T Technology, and others on December 23?

- Time: 2026-12-23 09:58 IST
- Source: Moneycontrol
- Link: https://www.moneycontrol.com/news/business/markets/trade-spotlight-how-should-you-trade-engineers-india-titan-company-acutaas-chemicals-paras-defence-l-t-technology-and-others-on-december-23-14109785.html
- Matched symbols: TITAN, LT
- Keywords: none
- Thesis match: none
- Score: 6
- Alert id: 0d651438742a
- Second-order candidates: False match: a daily round-up of technical trade ideas; TITAN and LT are only names in a list, there is no single company event.

## 13. [6 HIGH] Sensex today | Stock Market Live: Sensex trades flat, Nifty above 25,450; Tech Mahindra, IndiGo lead losers

- Time: 2026-12-23 09:47 IST
- Source: BusinessLine
- Link: https://www.thehindubusinessline.com/markets/sensex-nifty50-today-stock-market-live-updates-23rd-december-2026/article71846269.ece
- Matched symbols: TECHM, INDIGO
- Keywords: none
- Thesis match: none
- Score: 6
- Alert id: 18fc7a354996
- Second-order candidates: False match: an intraday market live blog (round-up); IndiGo's weakness is the crude-above-$90 story already noted under [b8cf8038098f].

## 14. [6 HIGH] Jio Financial Services Limited: Investment in Allianz Jio Reinsurance Limited, joint venture of the Company and Allianz Europe B.V.

- Time: 2026-12-22 16:47 IST
- Source: NSE announcements
- Link: https://nsearchives.nseindia.in/corporate/JIOFINANCIAL_22122026164224_JFSL.pdf
- Matched symbols: JIOFIN
- Keywords: M&A
- Thesis match: none
- Score: 6
- Alert id: 3e782a26f7d0
- Second-order candidates: Winner: JIOFIN (adds a reinsurance leg to its insurance push, with Allianz bringing the underwriting expertise); capital outlay is a small equity infusion into a new JV. / Losers: none clear; Indian reinsurance is dominated by GIC Re and New India Assurance (GICRE, NIACL), but a new JV only competes for incremental capacity over years, so no near-term displacement. / Catalyst: surprise - a Reg 30 acquisition/investment filing; no dated event, the JV needs regulator (IRDAI) licensing before it writes business. / Thesis fit: none

## 15. [6 HIGH] Jio Financial Services Ltd: Announcement under Regulation 30 (LODR)-Acquisition

- Time: 2026-12-22 16:47 IST
- Source: BSE announcements
- Link: https://www.bseindia.com/xml-data/corpfiling/AttachLive/f8d16676-b825-4a6a-a3db-46f147050955.pdf
- Matched symbols: JIOFIN
- Keywords: M&A
- Thesis match: none
- Score: 6
- Alert id: 8850a7cd0eb7
- Second-order candidates: 
