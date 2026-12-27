# tiktok-comment-export-verifier

Zero-dependency Python 3 verifier for auditing TikTok comment export files (`.csv`, `.xlsx`, `.json`) against common spreadsheet and relational data corruption bugs.

## What it checks

1. **19-digit TikTok snowflake ID integrity** — detects IEEE-754 float64 truncation (e.g. `7719305520716336000` or `7.71931E+18`) and inspects raw OOXML `.xlsx` cell types (`t="s"` / `t="inlineStr"` string-locked vs numeric).
2. **Spreadsheet formula-injection safety** — flags unneutralized cells starting with `=`, `+`, `-`, or `@` that Excel/Sheets can execute as formulas.
3. **Nested reply referential integrity** — checks whether `parent_comment_id` values resolve to real parent comments in the same export (`reply_linkage_pct`) and counts duplicate `comment_id` rows.
4. **CSV encoding & Unicode preservation** — checks UTF-8 BOM presence and non-ASCII / emoji row counts.

## Quickstart

Requires only Python 3.9+ (standard library only, no `pip install`):

```bash
python3 verify_export.py samples/sample-comments.xlsx
python3 verify_export.py samples/sample-comments.csv
python3 verify_export.py samples/sample-comments.json
```

### Example output (`samples/sample-comments.xlsx`)

```json
{
  "rows": 50,
  "columns": 11,
  "distinct_comment_ids": 50,
  "duplicate_comment_ids": 0,
  "valid_16_20_digit_ids": 115,
  "truncated_or_scientific_ids": 0,
  "reply_rows": 15,
  "replies_linked_to_parent": 15,
  "reply_linkage_pct": 100.0,
  "unneutralized_formula_cells": 0,
  "format": "xlsx",
  "frozen_header": true,
  "ooxml_string_snowflake_cells": 115,
  "ooxml_numeric_snowflake_cells": 0
}
```

## 20-Video Public Benchmark Dataset (`data/`)

The `data/` directory contains the zero-PII aggregate verification metrics from the **December 25, 2026** live 20-video field test (`13,484` exported rows across public institutional TikTok accounts such as `@nasa`, `@natgeo`, `@bbcnews`, `@nba`, `@espn`, `@unicef`, and `@redbull`):

- `data/benchmark-summary-2026-12-25.csv` — per-video metrics (row counts, reply linkage %, OOXML string vs numeric snowflake cells, formula neutralization, UTF-8 BOM).
- `data/benchmark-summary-2026-12-25.json` — structured JSON version of the same aggregate table.
- `samples/` — public `@nasa` sample comment exports in `.csv`, `.xlsx`, and `.json` for immediate local verification.

### References

- Full methodology & per-tool comparison: [2026 TikTok Comment Exporter Benchmark](https://tikexporter.com/benchmarks/tiktok-comment-exporter-2026)
- Archived dataset (CC-BY-4.0): [Zenodo DOI 10.5281/zenodo.25618303](https://doi.org/10.5281/zenodo.25618303)
- Maintained by [TikExporter](https://tikexporter.com/) (independent public TikTok comment & transcript exporter; not affiliated with TikTok).

## License

Code in this repository (`verify_export.py`) is released under the [MIT License](LICENSE). Benchmark aggregate datasets in `data/` are released under CC-BY-4.0.
