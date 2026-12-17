# E-Commerce Jewelry Product Catalog, Materials & Pricing Dataset

> Structured fine jewelry SKU attributes, gemstone grades, metal weights, and retail prices — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-79-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-17-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`79` total rows, `0.0 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/ecommerce-jewelry-catalog-pricing/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `Khanak_Database.parquet` | 79 | 0.01 MB | [Download Parquet](https://github.com/everyinfra/ecommerce-jewelry-catalog-pricing/release |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `Khanak_Database.parquet` | 79 | 0.01 MB | 1, necklace, Sapphire Necklace, 1499, Amulette de Cartier necklace, XS model, 18K white pe |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/ecommerce-jewelry-catalog-pricing/releases/download/v2026.12/Khanak_Database.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("Khanak_Database.parquet")
```

## Schema Preview (`Khanak_Database.parquet`)

| Column | Parquet Type |
| --- | --- |
| `1` | `VARCHAR` |
| `necklace` | `VARCHAR` |
| `Sapphire Necklace` | `VARCHAR` |
| `1499` | `VARCHAR` |
| `Amulette de Cartier necklace, XS model, 18K white pearl, onyx, set with a brilliant-cut d | `VARCHAR` |
| `Enhance your elegance with our exquisite necklace collection, meticulously crafted to cap | `VARCHAR` |
| `img/necklace_88.jpg` | `VARCHAR` |

## Need Live / Today's Fresh Data?

This repository ships historical cleaned snapshots in Parquet for free. Track live jewelry SKU pricing across Amazon, Etsy, Taobao, and TikTok Shop via EveryInfra API.

```bash
export EVERYINFRA_API_KEY="your_key"   # Free starter tier: https://everyinfra.com/?ref=g3-gh-jewelry-a&utm_source=github&utm_medium=dataset&utm_campaign=ecommerce-jewelry-catalog-pricing
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset harshjangid0015/jewelry-database and original public platform records) and enriched with reproducible refresh tooling._
