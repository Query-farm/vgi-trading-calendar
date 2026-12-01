<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Trading Calendars & Market Hours in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-trading-calendar/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-trading-calendar/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-trading-calendar/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-trading-calendar?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/trading-calendar/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-trading-calendar</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker that brings **stock-exchange trading
calendars** into DuckDB/SQL: is the market open on a given date, what is the next
or previous session, how many trading days lie between two dates, and what are
the market open/close hours (including early closes) — for the NYSE, Nasdaq, LSE,
Tokyo, and ~100 other exchanges. Trading calendars come from the
[`exchange-calendars`](https://pypi.org/project/exchange-calendars/) library
(Apache-2.0), the maintained successor to Quantopian's `trading_calendars`.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/trading-calendar/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'tcal' AS tcal (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-trading-calendar@v0.6.0 vgi-trading-calendar-worker'
);

-- Whether a date is an NYSE trading session (New Year's Day is a holiday).
SELECT tcal.main.is_trading_day(DATE '2026-01-01') AS is_session;

-- The first NYSE session strictly after a given date.
SELECT tcal.main.next_trading_day(DATE '2026-01-01') AS next_session;

-- A few of the supported exchange MIC codes.
SELECT code FROM tcal.main.exchanges ORDER BY code LIMIT 5;
```

## Documentation

- **[Orchard: Trading Calendars & Market Hours](https://query.farm/products/orchard/connectors/trading-calendar/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/trading-calendar/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
