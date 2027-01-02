> **Upstream Provenance & License Notice**: Original author: **xiaoyangyyy (GitHub)**; original source: https://github.com/xiaoyangyyy/world-film-cities; original license: **No License Specified (All Rights Reserved / LICENSE=NONE)**. Processing by Open Data Benchmarks: converted source files into columnar ZSTD Parquet / UTF-8 CSV and added schema documentation. No ownership is claimed; the original upstream license governs all use and redistribution.

# Wikidata Global Film Shooting vs. Narrative Cities Dataset

> Films where real filming locations differ from narrative story cities extracted from Wikidata — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-38,389-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`38,389` total rows, `0.3 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/wikidata-film-shooting-vs-narrative-cities/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `wikidata_film_shooting_vs_narrative_cities.parquet` | 38,389 | 0.30 MB | [Download Parquet](https://github.com/open-data-benchmarks/wikidata-film-shooting-vs-narra |

## Dataset Files & Schema Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `wikidata_film_shooting_vs_narrative_cities.parquet` | 38,389 | 0.30 MB | film, shot, story, shotCountry, place |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/wikidata-film-shooting-vs-narrative-cities/releases/download/v2026.12/wikidata_film_shooting_vs_narrative_cities.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("wikidata_film_shooting_vs_narrative_cities.parquet")
```

## Schema Preview (`wikidata_film_shooting_vs_narrative_cities.parquet`)

| Column | Parquet Type |
| --- | --- |
| `film` | `VARCHAR` |
| `shot` | `VARCHAR` |
| `story` | `VARCHAR` |
| `shotCountry` | `VARCHAR` |
| `place` | `VARCHAR` |
| `type` | `VARCHAR` |
| `typeEn` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-films-d&utm_source=github&utm_medium=dataset&utm_campaign=wikidata-film-shooting-vs-narrative-cities) for structured `imdb` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including xiaoyangyyy/world-film-cities and original public open records) and enriched with reproducible refresh tooling._
