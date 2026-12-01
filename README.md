<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query Fivetran Connections, Sync History and Schema Config in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-fivetran/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-fivetran/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-fivetran/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-fivetran?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/fivetran/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-fivetran</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Fivetran's ELT control plane as SQL, read-only, through the
[Fivetran REST API v1](https://fivetran.com/docs/rest-api/api-reference): which
connections are broken, paused or late, what every sync did over the last week, which
tables and columns are blocked or hashed, and who can touch what.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/fivetran/">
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

ATTACH 'fivetran' AS fivetran (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-fivetran'
);

-- The connections table's status columns (binds only; create a fivetran
-- secret and drop LIMIT 0 for rows)
SELECT id, service, setup_state, sync_state, succeeded_at, failed_at
FROM fivetran.main.connections
LIMIT 0;

-- The unified.runs columns (binds only; create a fivetran secret and drop
-- LIMIT 0 for rows)
SELECT orchestrator, run_id, pipeline, status, started_at
FROM fivetran.unified.runs
LIMIT 0;

-- Which account the secret points at
SELECT id, account_name FROM fivetran.main.accounts;
```

## Documentation

- **[Orchard: Query Fivetran Connections, Sync History and Schema Config](https://query.farm/products/orchard/connectors/fivetran/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/fivetran/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # bun unit tests (window clamping, masking, status mapping, paging, backoff)
make test-sql                  # test/sql/fivetran.test through Haybarn 2.0 (stdio)
make test-sql TRANSPORT=http   # …over HTTP (also: launch)
make check                     # everything CI runs
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
