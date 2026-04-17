# Delisted Stocks List - NYSE & NASDAQ Delistings

Complete list of 36,000+ delisted stocks from NYSE, NASDAQ, and OTC exchanges - updated daily from SEC EDGAR since 2002. Every stock delisting (Form 25) and voluntary deregistration (Form 15), with ticker symbols, CIK, filing dates, exchange, and direct links to SEC filings.

**[Delisted Stocks List on Apify](https://apify.com/blackfalcondata/delisted-stocks-list)**

---

## Key features

**36,000+ delisted securities** - Covers NYSE, NASDAQ, NYSE American, NYSE Arca, CBOE, and OTC. Common stocks, ETFs, bonds, warrants, and preferred shares.

**SEC filing provenance** - Every record links directly to its source filing on EDGAR, with CIK, accession number, and filing URL. Full audit trail from filing to delisting.

**Daily updates** - New filings are checked daily at 06:00 UTC. Use `updatedSince` for incremental pulls that return only records added since your last run.

**Delisting vs. deregistration** - Clearly distinguishes exchange-initiated delistings (Form 25) from voluntary deregistrations (Form 15-12G, 15-15D).

**Survivorship-bias correction** - Designed for quant researchers and backtesting workflows that need the complete historical universe of US-listed securities.

---

## Use cases

**Backtesting**
Survivorship bias inflates backtest returns because delisted stocks (which often went to zero) are missing from historical data. This dataset lets you reconstruct the actual investable universe at any point in time.

**Daily monitoring pipeline**
Use `updatedSince` to pull only new records since your last run. Typical output is 3-5 new records on business days. Automate with the Apify API for a fully hands-off delisting alert system.

**Compliance and regulatory monitoring**
Track exchange-initiated delistings (Form 25) separately from voluntary deregistrations (Form 15). Filter by exchange, date range, and form type for targeted compliance reports.

**Delisting calendar**
Each Form 25 record includes a computed `effectiveDelistingDate` (10 business days after filing). Build a forward-looking calendar of upcoming delistings.

---

## Output fields

Each record contains 20+ fields:

| Field | Description |
|-------|-------------|
| `ticker` | Resolved ticker symbol (e.g. WSTN, GE) |
| `issuerName` | Company or issuer name |
| `cik` | SEC Central Index Key (zero-padded) |
| `formType` | SEC form type (25, 25-NSE, 15-12G, 15-15D) |
| `fileDate` | SEC filing date (YYYY-MM-DD) |
| `effectiveDelistingDate` | Computed delisting date (Form 25 only) |
| `exchange` | Normalized exchange (NYSE, NASDAQ, OTC, etc.) |
| `securityType` | Security classification (Common Stock, ETF, Bond, etc.) |
| `filingUrl` | Direct URL to SEC EDGAR filing |
| `confidence` | Resolution confidence score (0.0-1.0) |

---

## Quick start

```json
{
  "year": 2024,
  "equityOnly": true
}
```

Returns all common stocks delisted in 2024.

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `year` | integer | - | Filter by filing year |
| `dateFrom` | string | - | Filings on or after this date (YYYY-MM-DD) |
| `dateTo` | string | - | Filings on or before this date (YYYY-MM-DD) |
| `updatedSince` | string | - | Records ingested after this ISO datetime |
| `ticker` | string | - | Exact ticker match |
| `cik` | string | - | SEC Central Index Key |
| `issuerNameContains` | string | - | Substring match on company name |
| `exchange` | enum | All | NYSE, NASDAQ, NYSE_AMER, NYSE_ARCA, CBOE, OTC |
| `formType` | enum | All | 25, 25-NSE, 15-12G, 15-15D |
| `equityOnly` | boolean | false | Only return common stock |
| `limit` | integer | 0 | Max records (0 = unlimited) |

---

## FAQ

**How often is the data updated?**
New SEC filings are checked daily at 06:00 UTC. Records typically appear within 24 hours on business days.

**How far back does the data go?**
SEC EDGAR filings from 2002 to present. Coverage is most complete from 2004 onwards.

**What is the difference between delisting and deregistration?**
Delisting (Forms 25, 25-NSE) means the exchange removes the security. Deregistration (Forms 15-12G, 15-15D) means the company voluntarily stops SEC reporting.

**Is this legal to use?**
The source filings are public SEC EDGAR records. Users are responsible for their own downstream compliance.

---

## Links

- [Delisted Stocks List on Apify](https://apify.com/blackfalcondata/delisted-stocks-list)
- [Sample dataset (200 records)](https://console.apify.com/storage/datasets/nKdbdRjuYPmBDPNJT)
- [Apify API documentation](https://docs.apify.com/api/v2)
