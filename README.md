# FilingWire US New-Business Filings & Sales-Tax Permits Sample

Real 323-row snapshot of US new-business filings, business licenses and sales-tax permits from the live FilingWire public API. The snapshot was captured on 2026-12-24. It contains zero synthetic rows and no personal data.

- Public dataset mirror: https://github.com/benthepythondev00/filingwire-new-business-filings-sample
- Raw CSV mirror: https://raw.githubusercontent.com/benthepythondev00/filingwire-new-business-filings-sample/main/filingwire-us-new-business-filings-sales-tax-permits-sample.csv
- Raw JSONL mirror: https://raw.githubusercontent.com/benthepythondev00/filingwire-new-business-filings-sample/main/filingwire-us-new-business-filings-sales-tax-permits-sample.jsonl
- Raw metadata card: https://raw.githubusercontent.com/benthepythondev00/filingwire-new-business-filings-sample/main/metadata-card.json
- Raw JSON Schema: https://raw.githubusercontent.com/benthepythondev00/filingwire-new-business-filings-sample/main/schema.json
- CSV file: `filingwire-us-new-business-filings-sales-tax-permits-sample.csv` (74,549 bytes)
- JSONL file: `filingwire-us-new-business-filings-sales-tax-permits-sample.jsonl` (155,122 bytes)
- JSON Schema: `schema.json`
- Machine-readable metadata card: `metadata-card.json`
- Provenance and file hashes: `provenance.json`
- Schema.org Dataset JSON-LD: `dataset.jsonld`
- Live probe evidence: `live-run.json`

## Live paid feed and API

This sample is a static preview. The live feed refreshes daily at 7:00 AM ET and is sold as FilingWire subscriptions.

- Live product and registry directory: https://filings.listingrail.com/
- Free keyless sample CSV: https://filings.listingrail.com/api/sample.csv?state=TX (up to 25 rows, no account)
- Live feed state coverage: https://filings.listingrail.com/states (18 configured state registries; 17 active with synced rows)
- New-business lead hub: https://filings.listingrail.com/new-business-leads
- Developer docs: https://filings.listingrail.com/docs
- REST API: https://filings.listingrail.com/api/v1/filings (Agency plan Bearer key)
- OpenAPI document: https://filings.listingrail.com/openapi.json
- Pricing: https://filings.listingrail.com/pricing (Starter $99/month or $990/year; Pro $149/month or $1,490/year; Agency $249/month or $2,490/year; month-to-month with 1-click cancel, annual prepay gets 2 months free)
- Open schema and Clay/n8n starter: https://github.com/benthepythondev00/filingwire-open-schema
- Terms of use: https://filings.listingrail.com/terms
- Privacy policy: https://filings.listingrail.com/privacy

## Provenance and method

`scripts/build_datarade_sample.py` requests the keyless 25-row sample for every active state plus the Texas and Pennsylvania sales-tax permit queries (19 queries, 475 raw rows), removes duplicate registry IDs, and writes the CSV, JSONL and `provenance.json`. Retained values are copied from the live API response. Blank cells are real source gaps and are not imputed.

The public Datarade sample keeps only registered business entities (LLC, Corporation, Nonprofit, LP) with a business-name indicator. It drops 152 rows: sole proprietorships and `Other` entity rows that include individual licensees, person-like names without a company indicator, and Cincinnati license-fee ledger lines (`LICENSE INTEREST` and `LICENSE APPLICATION FEE`) that have no entity type or NAICS. It also omits four direct-identifier columns from the public sample:

- `entity_id`: official registry entity ID.
- `street_address`: street address.
- `postal_code`: postal code.
- `registered_agent`: can be an individual name.

The paid feed includes those four attributes. The public sample exists to show structure, coverage and field completeness without exposing personal data, in line with Datarade's Samples Explained and Data Compliance rules.

Rows are interleaved across states with each state's newest `filing_date` first and undated rows last, so the first 10 preview rows show 10 states and current multi-state filings.

## Schema

CSV uses the header below. JSONL uses one object per line with the same keys; empty CSV cells are `null` in JSONL. All values are strings or `null`.

| Column | JSONL type | CSV format | Description |
|---|---|---|---|
| `state` | string | 2-letter uppercase state code | US state of the registry. |
| `filing_kind` | string | `sos_entity`, `business_license` or `sales_tax_permit` | Registry record type. |
| `entity_name` | string | plain | Legal business entity name as published by the registry. |
| `dba_name` | string or null | plain or empty | Trade or DBA name when the source publishes one. |
| `entity_type` | string | `LLC`, `Corporation`, `Nonprofit` or `LP` | Registered business entity type. |
| `status` | string | `Active`, `Inactive` or `Unknown` | Registration or license status. |
| `filing_date` | string or null | `YYYY-MM-DD` or empty | Registry filing or registration date. |
| `first_sales_date` | string or null | `YYYY-MM-DD` or empty | First sales or license date when published (Texas sales-tax permit rows). |
| `naics_code` | string or null | 2 to 6 digits or empty | NAICS or source commodity code when published. |
| `naics_description` | string or null | plain or empty | Industry or commodity description exactly as published. |
| `city` | string or null | plain or empty | City of the registered business location. |
| `county` | string or null | plain or empty | County name or source county code when published. |
| `source_agency` | string | plain | Official state or municipal agency that publishes the registry. |
| `source_dataset` | string | https URL | Official government open-data dataset URL for the row. |

`schema.json` is the JSON Schema (draft 2020-12) for one JSONL record. The paid feed's 18-field schema is in the public open-schema repository linked above; the paid feed adds `entity_id`, `street_address`, `postal_code` and `registered_agent` and can also contain Sole Proprietorship and Other rows.

## Data quality at snapshot time

- Rows: 323. Unique rows: 323 by `state`, `filing_kind`, `entity_name` and `source_dataset`.
- States represented: 16 (17 active states live; the 25 latest Cincinnati, OH rows are fee-ledger lines and are excluded).
- Source agencies: 18. Official source datasets: 18.
- Filing kinds: `sos_entity` 178, `business_license` 135, `sales_tax_permit` 10.
- Entity types: LLC 209, Corporation 110, Nonprofit 3, LP 1.
- Field coverage: `city` 323/323 (100.0%), `source_dataset` 323/323 (100.0%), `filing_date` 228/323 (70.6%), `naics_description` 119/323 (36.8%), `county` 111/323 (34.4%), `dba_name` 67/323 (20.7%), `naics_code` 29/323 (9.0%), `first_sales_date` 10/323 (3.1%).
- Live snapshot health from https://filings.listingrail.com/health: 19,127 synced filings, 4,480 in the last 7 days, 18 state registries configured, 17 with data, latest sync 2026-12-24T11:01:13Z.
- Known source quirks preserved without editing: New Jersey `naics_description` values are NJSAVI commodity-code descriptions rather than 6-digit NAICS titles; Texas `county` can be a numeric county code; DE, MA, MO, NJ and Texas permit rows often have no `filing_date` because the source does not publish one.
- Personal data: none. The sample contains registered business-entity records only, no consumer emails, phone numbers, SSNs, street addresses, postal codes, registered agent names or official entity IDs.

## Official source and compliance

- Official public-record sources include state Secretaries of State, state revenue/comptroller open-data portals and city business-license portals in Los Angeles, San Francisco, Seattle, Chicago, New Orleans, Kansas City, Norfolk and Cambridge. Every row keeps its `source_agency` and `source_dataset` URL.
- Public-record notice: some source records can name sole proprietors or business addresses. The public sample excludes those direct identifiers and sole-proprietor rows; the paid feed includes public-record business fields where the official registry publishes them.
- Buyer compliance: buyers are responsible for lawful B2B use under TCPA, Do-Not-Call, CAN-SPAM and applicable state law. No consumer credit data, SSNs, personal email addresses or personal phone numbers are included.
- Attribution disclaimer: FilingWire is an independent open-data normalization service and is not affiliated with any US Secretary of State, State Comptroller, city licensing agency, Salesgenie, Data Axle or LeadsPlease.
- Product terms: https://filings.listingrail.com/terms. Privacy policy: https://filings.listingrail.com/privacy.

## Datarade sample upload notes

- CSV is 74,549 bytes, under the 10 MB CSV limit. JSONL is 155,122 bytes, under the 1 MB JSON limit.
- CSV header has 14 unique names, no empty header cells and no line breaks. The first row is the header.
- Datarade previews the first 10 CSV rows. Rows are interleaved across 10 states with each state's newest filing first so the preview shows recent multi-state filings.
- The sample file names include the product name (`US New-Business Filings & Sales-Tax Permits`) plus the FilingWire brand.
- Commission-only plan allows 1 sample per product. Upload the CSV as the one sample; the JSONL carries the same rows.
