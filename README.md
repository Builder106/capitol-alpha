# CapitolAlpha

[![CI](https://github.com/Builder106/capitol-alpha/actions/workflows/ci.yml/badge.svg)](https://github.com/Builder106/capitol-alpha/actions/workflows/ci.yml)

CapitolAlpha tests what a public investor could earn by copying congressional stock purchases after disclosure. In the primary test, a portfolio that bought disclosed House purchases on the first trading day after disclosure and held them for 62 trading days had an estimated four-factor alpha of −1.63% per year (95% CI −6.48% to +3.22%, p = 0.509).

[Explore the findings](https://capitolalpha.vercel.app) · [Full results](docs/results/event-study.md) · [Study plan](docs/specs/event-study.md)

## What the study measured

The 2020 to 2025 sample contains 4,456 purchases matched to CRSP common stock. The primary test used 3,942 eligible House purchases. Senate records in the snapshot lack disclosure dates, so they contribute only to the trade-date checks. The analysis ends in December 2025, which leaves some late trades with shorter follow-up.

The portfolio test was specified in advance. The event-level abnormal returns are exploratory because the treatment of the pre-event intercept was chosen after the first run. The [results](docs/results/event-study.md) report both versions and the robustness checks. The same portfolio method detected positive alpha in the [corporate insider comparison](docs/results/insider-control.md). The study addresses returns available to a public follower. It cannot establish what lawmakers knew when they traded.

The project began in Wesleyan University's Data for Good course. The [journal](JOURNAL.md) records the audit that led to this event study, and the original [abstract](docs/abstract/abstract.pdf) and [reflection](docs/Final_Reflection/Final_Reflection.pdf) remain available.

## How the results reach the site

The event study uses a pinned trade snapshot and licensed market data. The site reads aggregate results exported as JSON.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/pipeline-dark.png">
  <img src="assets/diagrams/pipeline.png" alt="The pinned snapshot and WRDS CRSP data feed the event and return files. Those files and the French factors feed both the event study and the aggregate figure export." width="849">
</picture>

[Edit the diagram](assets/diagrams/pipeline.html).

## Reproduce the study

Use Python 3.12+, [uv](https://docs.astral.sh/uv/), and a WRDS account with CRSP access. Configure your WRDS password through `~/.pgpass` and choose a private directory for the licensed extract.

```bash
uv sync --frozen --group dev
uv run --with "psycopg[binary]" python -m pipeline.crsp --user WRDS_USER --out-dir DIR
uv run python -m pipeline.run_event_study --data-dir DIR
uv run python -m pipeline.site_figures --data-dir DIR
```

The CRSP command reads the [pinned disclosure snapshot](data/snapshots/legislative_trades_821d6e5.csv). The event study fetches the French factors, and the site export uses those cached factors and writes to `site/data/figures.json`. Keep the licensed extract out of Git.

See the [data collection guide](pipeline/README_PIPELINE.md) to fetch fresh filings or run the pipeline tests. The [disclosure-lag results](docs/results/disclosure-lag.md) and [insider comparison](docs/results/insider-control.md) cover the additional analyses.

## License

The code uses the [MIT License](LICENSE). The underlying filings are public records. The assembled [trade CSV](data/legislative_trades.csv) is released under the same terms.
