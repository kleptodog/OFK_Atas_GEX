# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A two-part trading toolkit for the E-mini Nasdaq-100 (NQ) and E-mini S&P 500 (ES) futures, driven by options-derived dealer-positioning levels (GEX, DEX, VEX, CEX, walls, gamma flip, pin strikes):

- **`OFK_GEX_Pipeline/`** — Python pipeline that scrapes CME and CBOE option chains, computes Greeks Exposure levels, enriches with VIX/macro context, and writes one JSON file per instrument. Also generates an AI daily briefing (Claude Code CLI → JSON → ReportLab PDF).
- **`OFK_ATAS/`** — C# / .NET 10 ATAS indicators (Windows/WPF) that read those JSON files and draw the levels live on charts, plus a Context Score sub-pane, a floating panel, an intraday replay window, and 12 alert types.

**The two halves never talk over a network.** The entire contract between them is a JSON file on local disk (`full_levels_NQ.json` / `full_levels_ES.json`). Python produces it; C# consumes it. This decoupling is the single most important architectural fact — see the JSON schema notes below before changing field names on either side.

## Repository layout

```
OFK_GEX_Pipeline/   Python pipeline (has its own detailed CLAUDE.md — read it for pipeline work)
OFK_ATAS/           C# ATAS indicators (.NET 10 / WPF)
dist/               Precompiled OFK_Atas_GEX.dll shipped to end users
docs/integration_handoff/   7-doc output contract for external JSON consumers
README.md           End-user install + usage guide
```

`OFK_GEX_Pipeline/CLAUDE.md` is the authoritative deep-dive for the Python side (module-by-module API, data flow, regime semantics, the 12 alert types, full JSON field list). Read it before doing pipeline work — do not duplicate its contents here.

## Commands

### Python pipeline (run from `OFK_GEX_Pipeline/`)
```bash
pip install -r requirements.txt
playwright install chromium          # required: CME scraping uses headless Chromium

python run_morning_NQ.py             # full NQ pipeline: CME scrape → CBOE → merge → snapshot → briefing → PDF
python run_morning_ES.py             # same for ES
python run_intraday_refresh.py NQ --loop --interval 300   # 5-min RTH refresh loop (CBOE + VIX + macro re-merge)

# individual stages for debugging
python cme_NQ_browser_fetch.py       # CME scrape only
python data_fetcher_NQ.py            # CBOE fetch only
python claude_agent_NQ.py            # AI briefing only
python generate_pdf_NQ.py            # PDF render only
```

### Tests (run from repo root)
```bash
pytest OFK_GEX_Pipeline/tests/ -v                       # full suite (26 tests)
pytest OFK_GEX_Pipeline/tests/test_vix.py -v            # one file
pytest OFK_GEX_Pipeline/tests/test_vix.py::test_name    # one test
```
Tests cover `data_quality`, `vix_fetcher`, `market_calendar`, `backup_snapshots`. The scrapers and live-data fetchers are not unit-tested (they hit external sites).

### C# indicators (run from `OFK_ATAS/`)
```bash
dotnet build OFK_Atas_GEX.csproj -c Release
# output: bin/Release/net10.0-windows/OFK_Atas_GEX.dll
# install: copy that DLL to %AppData%\ATAS\Indicators\, then restart ATAS
```
Building requires the ATAS Platform DLLs referenced in the csproj (`ATAS.Indicators`, `ATAS.DataFeedsCore`, `OFT.Rendering`), resolved via `<ATASPath>` (default `C:\Program Files (x86)\ATAS Platform`). Without ATAS installed locally, the C# project cannot compile. End users normally use the precompiled `dist/OFK_Atas_GEX.dll` rather than building.

## NQ / ES symmetry

Almost everything exists as a near-identical NQ/ES pair: `run_morning_NQ.py` / `run_morning_ES.py`, `cme_NQ_browser_fetch.py` / `cme_ES_browser_fetch.py`, `data_fetcher_NQ.py` / `data_fetcher_ES.py`, `claude_agent_*`, `generate_pdf_*`, and on the C# side `OFK_NQ_GEX_Levels.cs` / `OFK_ES_GEX_Levels.cs` plus the two Context Score files. **A change to one symbol almost always needs the mirror change applied to the other.** When editing, search for the sibling file and keep them in sync unless there's a deliberate reason not to.

CBOE has no NQ/ES options, so the pipeline uses ETF proxies: QQQ for NQ, SPY for ES. Levels are computed in ETF strikes then converted to futures prices via the day's spot ratio (~42.6 for NQ/QQQ, ~10.0 for ES/SPY). Many JSON fields come in `*_qqq`/`*_nq` (or `*_spy`/`*_es`) pairs.

## The JSON contract (cross-language coupling)

`config.JSON_SCHEMA_VERSION` (currently `"1.0"`) is written into every `full_levels_*.json` at the root as `json_schema_version`. The C# `GexLoader` reads it and raises a `schema_mismatch` alert when it differs from what the indicator expects. **If you change the JSON structure, bump this version and update both sides:**

- Python writers: `run_morning_*.py`, `run_intraday_refresh.py` (and the merge logic / `config.py`).
- C# readers: `OFK_ATAS/OFK_GexShared.cs` (`GexSnapshot`, `MetaSnapshot`, `GexLoader`) — this is the single shared loader for both indicators.

VIX, macro, and health fields live at the **root** of the JSON (not nested in a `_meta` object), even though C# models them as `MetaSnapshot`. `macro_current_event` / `macro_next_event` are objects (or null). `data_quality` is `"ok"` / `"partial"` / `"error"` and is computed by `config.compute_data_quality()`. The full field inventory and semantics are in `OFK_GEX_Pipeline/CLAUDE.md` §7 and `docs/integration_handoff/`.

## Configuration & paths

`OFK_GEX_Pipeline/config.py` centralizes all paths. Each is `os.environ.get(VAR, <default relative to PIPELINE_ROOT>)`, so outputs can be redirected without editing code (e.g. `GEX_DATA_DIR`, `NQ_FULL_JSON`, `ES_FULL_JSON`, `CLAUDE_CMD`, `GEX_HISTORY_MAX_DAYS`). The AI briefing shells out to the Claude Code CLI via `CLAUDE_CMD` (default `claude.cmd`).

End users are expected to install the repo at `C:\OFK_Atas_GEX\` because the ATAS indicator default settings hardcode that path for the JSON, Python scripts, and PDF folder. Installing elsewhere means editing each indicator's parameters in the ATAS UI.

## Runtime data is gitignored

`OFK_GEX_Pipeline/data/` (JSON, PDFs, `history/`, `backups/`, `logs/`) is runtime output and gitignored, **except** `data/samples/` which holds committed example outputs. C# build artifacts (`OFK_ATAS/bin/`, `obj/`) are also gitignored. Don't read `data/history/` or `data/backups/` — they're large and machine-specific.

## Conventions

- **Timezones:** all internal logic and JSON timestamps are UTC (`datetime.now(timezone.utc)`); console logs use local time for readability; ATAS chart displays use the chart's own timezone. RTH/holiday/early-close logic goes through `market_calendar.py` (NYSE via `pandas_market_calendars`, DST-aware).
- **C# project:** namespace `OFK_GEX`, assembly `OFK_Atas_GEX.dll`, ATAS category "OFK Suite", nullable enabled but several CS86xx null warnings suppressed via `NoWarn` in the csproj.
- **License:** PolyForm Noncommercial 1.0.0 — non-commercial use only.

## Caveats

- The pipeline `CLAUDE.md` references a `.github/workflows/ci.yml` and a `.env.example`; neither currently exists in the tree. There is no CI configured. Don't assume CI will run your changes — run `pytest` and (if you have ATAS) `dotnet build` locally.
- The scrapers depend on the current HTML/JSON shapes of CME, CBOE, Yahoo Finance, and Forex Factory. They have no auth but break when those sites change.
