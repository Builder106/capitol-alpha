# JOURNAL: CapitolAlpha

> random notes on decisions, pivots, bugs, and quotes worth keeping around.
> newest stuff at the top.

## 2026-11-25: added an insider-purchase positive control for the null #decision #milestone

a null can just mean your test is blind, so i added a positive control running the exact same calendar-time copy portfolio on corporate officers' and directors' open-market buys. committed `docs/specs/insider-control.md` before computing any insider return: if 62-day alpha isn't positive with p < 0.05, the paper has to say the Congress null is weak.

Thomson Reuters insider tables gave permission denied on Wesleyan WRDS, so i pulled public SEC Form 4 files instead (SEC rejects requests without a contact in User-Agent, good to remember).

came out to 8.50%/yr alpha at 62 days (t = 2.64) across 73,986 buys, still holds without 2020 and on stocks >= \$5, and the Congress CI excludes it :) noted in the paper that the control plan was written after seeing Congress results. still need to publish a new Zenodo version and figure out if the cleaned event list can go up since it has CRSP IDs.

## 2026-11-13: third review fixes (open entry, intercept wording, share-type sort) #decision #fix

third review asked for a tradeable entry and caught that the pre-specified plan never said how to handle the pre-event intercept. `pipeline.crsp` pulls `dlyopen` and `dlyclose` now, buying at the open on the first trading day after disclosure gives -1.66%/yr at 62 days (t = -0.67) right next to our -1.63%.

updated the paper, README, and results doc so dropping the intercept is framed as a post-results choice, making event-level CARs exploratory while the calendar-time test stays pre-specified.

also fixed `link_events` sorting share-type codes backwards (`SB` or `UG` could beat `NS`), ordinary shares rank first now and the refetch matched identically. missing returns hit 0.09% of held stock-days; published v1 code record predates this.

## 2026-11-13: second review checks (close entry, non-US issuers, delay share) #decision #milestone

second outside review asked whether the copy portfolio was grabbing overnight moves an investor couldn't actually trade since CRSP daily returns are close-to-close. buying at entry-day close gives -2.23%/yr at 62 days (t = -0.90), slightly worse, so the null holds.

CRSP filter didn't check issuer domicile either, fetched `usincflg` and found 240 primary buys (89 stocks) were non-US issuers; dropping them moves alpha to -1.10% (t = -0.45).

stopped calling the 6.6% late-disclosure share a lower bound since amendments can push it either way (7.3% including >1yr trades, 6.7% with earliest-filing dedup). reviewer's claim about no Zenodo DOI was stale too, draft DOIs exist (`10.5281/zenodo.24185824` paper, `10.5281/zenodo.24197346` code), just unpublished.

## 2026-11-12: fixed entry_day off-by-one and ran the 5-factor check #fix #decision

outside review of the draft caught that the copy portfolio entered one trading day after the first trading day on/after disclosure, meaning weekend and holiday filings entered a day late :/ `entry_day` fixes that; primary alpha nudged from -1.82% (t = -0.74) to -1.63% (t = -0.66), still null.

finally ran the planned 5-factor model too (-1.25% at 62d, t = -0.53) and added exploratory holding-window CARs, Newey-West lags 21/62, amount-minus-equal weighting (8.83%, t = 1.65), and trade-to-entry abnormal return (-0.24%, p = 0.046).

pinned the cutoff at `ANALYSIS_END` (2025-12-31), clarified the House 30d/45d deadline rule, and fixed the sales check to hold sold stocks long instead of shorting them. gotta update resumes quoting -1.82%.

## 2026-11-12: drafted the working paper for Zenodo #milestone #decision

wrote `docs/paper/paper.tex` (12 pages) for a single Zenodo DOI (if SSRN goes up later it'll link there). reading Fischer & Sacerdote and Belmont et al. in full changed the framing: they already cover all 331 members to 2023 from trade date, so our contribution is the disclosure-date calendar-time test, 2024-2025, and the pre-written plan.

Q1 stays House-only since Senate disclosure dates weren't recovered, and the skipped 5-factor check is noted as a departure. TikZ figures generate via `docs/paper/make_figures.py` from `site/data/figures.json`, so the PDF builds without pgfplots or CRSP.

## 2026-11-11: site v2 with one dot per purchase #decision #pivot

first rebuild felt too empty once live, half the scroll was a blank grid with one dot on a line and a flat mean doesn't really show why a null is interesting.

turned the stage into a canvas where every one of the 3,942 disclosed buys is a dot: they drop under the dome, leave for day 0 using the real lag histogram, fan out across daily abnormal returns while the mean sits near zero, then zoom 18x at day 62 into the mean and 95% band. went dark navy so the dots pop as points of light, and dropped a dot shimmer that was lagging phones.

## 2026-11-11: rebuilt the site around event time #milestone #decision

site was still leading with the retracted +2.58%, so i tore it down instead of patching. now it's one event-study scroll from the estimation window through day +125 where the 95% band sits over zero the whole way.

`pipeline.site_figures` exports aggregates only to `site/data/figures.json` so zero stock-level CRSP data leaves the build box. drew the Capitol dome, stamp, and alpha mark in Glaxnimate (GSAP scrubs the stamp), ditched finance green since it implied gains we didn't find, put GSAP in `site/lib/` because sync tools skip `vendor`, and moved the e2e server from 8080 to 4317.

## 2026-11-11: robustness checks hold the null and fixed permno ties #milestone #fix

every robustness check and market-model CAR came back insignificant (amount weighting gave the biggest positive bump at 7.12%/yr, t = 1.43).

noticed two fetches disagreed slightly (20d alpha 1.93% vs 1.96%) because 14 buys had two CRSP common-stock records on the trade date and an unstable sort picked between them. lowest permno wins deterministically now, and 365 unmatched buys are mostly ETFs, OTC foreign shares, and closed-end funds.

## 2026-11-11: primary test shows no outperformance; dropped intercept from CARs #milestone #decision

primary 4-factor alpha from disclosure is -1.82%/yr (t = -0.74, H = 62), flat null. first run's event-level CARs looked significantly negative only because `abnormal_returns` subtracted each stock's pre-event intercept (+1.65% over 63d since members buy recent winners), which the plan didn't specify.

fixed `abnormal_returns` to remove factor betas only and every CAR turned insignificant. since this happened after seeing results, `docs/results/event-study.md` reports both.

## 2026-11-11: locked CRSP via WRDS as the price source #decision

Wesleyan WRDS gives us CRSP in CIZ format through 2025-12-31. wrote down the mapping rules before touching returns: match tickers to `permno` by transaction date (since `META` used to be an ETF), keep `EQTY`/`COM`/`NS` common stock excluding ADRs, and keep CIZ delisting rows since `dlyret` already folds them in. CRSP prices never enter git.

## 2026-11-10: redid the old +2.58% headline as a pre-planned event study #decision #incident

audited the old +2.58% result and yikes: it only covered 220 Senate-only trades, `Purchase|buy` dropped every House `P` row, it priced only the top 50 tickers from trade date instead of disclosure, and "alpha" was just return minus SPY assuming beta = 1 :/ plus the trade CSVs had been overwritten by 3-line test output in `aac906f`.

restored the full extract as `data/snapshots/legislative_trades_821d6e5.csv` with a hash guard, and locked `docs/specs/event-study.md` (4,586 disclosed purchases, factor model, calendar-time test, multiple-testing rules) before running any new numbers.

## 2026-11-06: added offline committee and sector activity signals #milestone #decision

added `pipeline/committee_signals.py` to compute contingency counts, phi correlations, and sector activity signals from canonical trades, historical committee intervals, and public sector/jurisdiction CSVs.

membership is checked on transaction dates while eligibility uses a trailing disclosure window, merging overlapping intervals to avoid double counting. signals use transaction counts rather than dollar midpoints and describe activity rather than predicting returns.

## 2026-11-06: added automated ticker resolution and entity mapping #milestone #decision

House and Senate filings are messy with CUSIPs and tickers (sometimes tucked in parentheses or missing completely), so i wrote `pipeline/entity_linking.py` to extract tickers via regex and bidirectional company maps into `corporate_entity`, skipping bonds, T-bills, and crypto.

## 2026-11-06: fail closed when official PTR ingestion is incomplete #decision

official House/Senate scrapers now retry 3 times (1s/2s backoff) and stop the run on failed reports, empty chamber results, or scanned House PDFs needing OCR instead of silently dropping records.

`house_fetcher` and `senate_fetcher` also deduplicate report URLs, catch Senate pagination stalls, keep explicit tickers separate from descriptions, and write staged CSVs atomically per file after both chambers finish.

## 2026-11-06: removed dead Stock Watcher S3 endpoints #cleanup #decision

third-party Stock Watcher S3 buckets started 403ing and the repo went stale (issue #29). since live ingestion already uses official House Clerk and Senate eFD scrapers via `--use-official`, deleted the dead S3 constants and unused imports.

## 2026-08-07: added Fama-French 3-factor model and PTR monitor #milestone #docs

added `pipeline/fama_french.py` for CAPM and Fama-French 3-factor risk adjustment, `pipeline/monitor.py` to watch PTR disclosure changes, and `docs/METHODOLOGY.md` to document normalization heuristics.

## 2026-07-22: wrapped utils in __main__ guards #milestone #decision

`utils/check_covid.py`, `utils/mappings.py`, and `utils/patch_code.py` had top-level code running on import, wrapped them in `if __name__ == '__main__':` so tests can import them cleanly.

## 2026-05-19: three site skins in one day, landed on equity-research note #decision #pivot

reskinned the old findings page three times in one afternoon: broadsheet/FT look first, then tore it out for an equity-research note (cool off-white paper, finance-green headline, numbered Exhibits, and a "not investment research" footer). redid the favicon the same day since the 3-part CA + bar + arrow turned to mush at 16x16, swapped for a bold serif alpha.

## 2026-05-19: deleted my own deploy workflow since Vercel already handles it #incident #decision

added a GitHub Actions deploy workflow and deleted it the same day once i realized Vercel's GitHub integration already auto-deploys `main` and the Action was racing it lol. also had to exclude `/_vercel/*` from cache headers so Vercel analytics beacons wouldn't get swallowed.

## 2026-05-18: LICENSE wouldn't trigger GitHub's MIT chip #incident

GitHub ignored `LICENSE` until i stripped the custom preamble i'd added above the canonical MIT text. swapped the README banner to SVG the same day so it wouldn't look blurry on retina.

## 2026-05-18: renamed repo to CapitolAlpha and set up baseline #milestone #decision

renamed the project to CapitolAlpha and added the README, MIT LICENSE, CONTRIBUTING, CI checks, and themed banner/social-card assets, chasing the renamed URLs through badges afterward.

## 2026-04-30: final reflection: data-engineering project in a stats hat #milestone #decision

main takeaway from writing the Final Reflection: merging 16,000+ messy trades (scanned House PDFs needing pdfplumber/OCR vs digitized Senate tables with different columns) was 90% of the battle, not the t-test. also made sure to frame the old headline plainly: most legislators don't beat the market, the +2.58% alpha lived in a small tail of trades.

## 2026-04-06: added COVID pre-crash sell-timing analysis #milestone

added `check_covid.py` to split early-2020 sales into pre-crash (Jan 15-Feb 19) vs post-crash (Feb 20-Mar 31) and isolate the top 5% sellers by dollar volume. framed strictly as suggestive, not causal, since disclosures can't separate inside info from sector tilt or advisors.

## 2026-04-01: beat House DataTables 50-row pagination with injected JS #decision #incident

`disclosures-clerk.house.gov` hides results behind a 50-row DataTables pager, so a naive scrape silently dropped most records. fixed `house_official.py` by running `dt.page.len(-1).draw()` via Playwright's `evaluate` so all rows render at once, plus added `parse_house_pdf` and a `date_received` fallback.

## 2026-03-31: scaffolded pipeline with official-vs-fallback data sources #decision #milestone

wired up the Senate + House merge into `legislative_trades.csv` with two modes: `--use-official` scrapes the government sites directly via Playwright (slow, authoritative), while default pulls cached Senate JSON from `timothycarambat/senate-stock-watcher-data` so flaky government scrapers don't stall notebook work.

## 2026-03-31: course reviewer feedback that shaped the framing #feedback #quote

course reviewer feedback set our guardrails early: on scraping (*"how would you address potential questions about the ethics of scraping?"* / *"curious if these sources have some sort of firewalls"*), we drew a clear line between automating public data vs bypassing CAPTCHAs/access controls.

on statistical rigor (*"till you find a stat. significant result, you can't really say that it's 'abnormal', right?"*) and storytelling (*"pick out the anomalies (highest/lowest returns) and focus on their stories!"*), that led directly to our anomalies-in-the-tails framing and plain-English definitions of Jensen's Alpha and Sharpe.
