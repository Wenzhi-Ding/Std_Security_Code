# Usage Guide

This guide explains how to read the link tables, and how to handle the most common question: **one identifier (e.g., an ISIN) is mapped to multiple values** (e.g., two GVKEYs).

## Table structure

Each table is a Parquet file with three types of columns:

| Column | Meaning |
|---|---|
| Key | The identifier you look up (e.g., `isin`). |
| Value | The linked identifier (e.g., `gvkey`, `cusip`, `ticker`). |
| `source` | The vendor/dataset that provided this row (e.g., `Compustat NA`, `Capital IQ`, `Refinitiv ESG`). |
| `update` | When this row was added to or last refreshed in the table. |

The tables are **not** one-to-one by design. Forcing one row per key would silently drop valid links.

## Why one ISIN can map to multiple identifiers

Both reasons below are normal, not data errors.

**1. Different sources define entities differently.** Vendors disagree on issuer vs. guarantor, parent vs. operating company, and security trees. The same ISIN can therefore legitimately link to different IDs in different sources.

**2. Corporate events.** GVKEYs (and similar company-level IDs) are assigned to *companies*, while ISINs and CUSIPs belong to *securities*. When a company merges, splits, or reorganizes, Compustat registers the new listed entity under a new GVKEY, while the security keeps its ISIN. Real examples from the December 2026 refresh:

| ISIN | Corporate event | Old mapping | New mapping |
|---|---|---|---|
| `US29476L1070` | Equity Residential merged with AvalonBay; the combined company is Vivmark Residential (ticker `VMRK`) | `28733` (Equity Residential) | `77074` (Vivmark Residential) |
| `US22052L1044` | Corteva separated into two listed companies; the ISIN stays with the Corteva (crop protection) side | `35168` (Corteva Inc.) | `77301` (new Corteva entity) |

The old row is kept so the historical mapping is not lost.

## How to handle duplicates

**If you need a single mapping per ISIN**, pick one source and keep the latest `update` within it:

```python
df = (df[df["source"] == "Compustat NA"]
      .sort_values("update")
      .groupby("isin")
      .tail(1))
```

**If you are building a panel**, keep all mappings and merge your financial and price data on the identifier plus date. The old and new entities typically do not overlap in calendar time (the pre-event company stops reporting where the post-event company starts), so after merging, the data is not duplicated on the `(gvkey, date)` dimension. The same logic applies to `(isin, date)`.

## The `update` column

`update` records when the row entered this table, not when the link became valid:

- Rows from WRDS snapshot refreshes carry the snapshot date (e.g., `2026-12-04`).
- Rows added by earlier processing runs may carry a full processing timestamp (e.g., `2026-03-12 13:10:49`).

Only compare `update` values within the same `source`. A larger `update` across different sources says nothing about which link is more correct.

## Known quirks

- **`ISIN alias` rows.** A few ISINs exist in non-standard spellings (e.g., a US CUSIP-based ISIN written with a `USG` prefix). Rows with source `ISIN alias` map the alternate spelling to the same entity, so both spellings resolve.
- **Ticker and CUSIP often change together with the GVKEY.** In the merger example above, the ticker changed from `EQR` to `VMRK` while the ISIN stayed. If your merge keys include tickers or CUSIPs, check `ticker.pq` / `cusip.pq` for the same event.

If you believe a link is wrong, please email me (wenzhi.ding@outlook.com).
