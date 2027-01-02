# EcomFlow Hub Cross-Border E-Commerce Software, Marketplace Fees & Workflow Automation Benchmark (`Dataset 2.2.1` / `v2027.01.02`)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25823390.svg)](https://doi.org/10.5281/zenodo.25823390)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Hugging Face Dataset](https://img.shields.io/badge/HuggingFace-Dataset-yellow.svg)](https://huggingface.co/datasets/EcomFlowHub/ecommerce-software-benchmark-2026)
[![Kaggle Dataset](https://img.shields.io/badge/Kaggle-Dataset-blue.svg)](https://www.kaggle.com/datasets/ecomflowhub/ecomflow-hub-2026-e-commerce-saas-and-fee-benchmark)

**[EcomFlow Hub](https://ecomflowhub.com/en)** is an independent, neutral, data-driven cross-border e-commerce software benchmark and workflow research platform—not a SaaS vendor storefront and not a pay-to-rank directory, with zero sponsored rankings and zero synthetic star ratings (`Live sponsored links: 0. Active partners: 0.` verified at release).

This repository mirrors **Dataset Revision `2.2.1`** (`v2027.01.02`, **CC-BY-4.0**, CERN Concept DOI: [`10.5281/zenodo.25823390`](https://doi.org/10.5281/zenodo.25823390), temporal coverage `2026-12/2027-01`; live release manifest: [`open-data-release.json`](https://ecomflowhub.com/data/open-data-release.json)): **8 paired datasets (16 UTF-8 CSV and JSON files, 1,093,355 bytes)** in [`datasets/`](./datasets/). This release covers 250 tools across five stages and 21 seller-fee records across seven sales channels. The companion site has 694 bilingual URLs, 60 blueprints and operational guides, 43 pricing audits, 22 seller tool stacks (6 general and 16 vertical), and six login-free seller utilities (one specification checker and five calculators). The public changelog contains 20 entries.

## Key Empirical Findings (`n = 250`, Temporal Coverage `2026-12/2027-01`)

### 1. Mutually Exclusive 5-Bucket Licensing & Price Confirmation

The aggregate split is unchanged. Mandatory subscriptions account for 115 tools (46.0%). Among the remaining tools, 87 are freemium (34.8%), 44 free (17.6%), 3 pay-as-you-go (1.2%) and 1 a one-time purchase (0.4%). Access conditions are recorded separately. Katana moved from mandatory subscription to freemium without a mandatory subscription. Stamped.io moved in the opposite direction.

| Operational Stage (`n = 50` each) | Mandatory Subscription | Free | Pay-as-you-go without mandatory subscription | Freemium without mandatory subscription | One-Time License | Public Entry Price Confirmed |
|---|---:|---:|---:|---:|---:|---:|
| Product Research (`research`) | 32 (64.0%) | 5 (10.0%) | 0 (0.0%) | 13 (26.0%) | 0 (0.0%) | 44 (88.0%) |
| AI Visuals (`visuals`) | 31 (62.0%) | 1 (2.0%) | 1 (2.0%) | 16 (32.0%) | 1 (2.0%) | 41 (82.0%) |
| Listing Preflight (`preflight`) | 0 (0.0%) | 34 (68.0%) | 0 (0.0%) | 16 (32.0%) | 0 (0.0%) | 45 (90.0%) |
| Multi-Channel ERP (`erp`) | 28 (56.0%) | 3 (6.0%) | 2 (4.0%) | 17 (34.0%) | 0 (0.0%) | 23 (46.0%) |
| Lifecycle Growth (`growth`) | 24 (48.0%) | 1 (2.0%) | 0 (0.0%) | 25 (50.0%) | 0 (0.0%) | 48 (96.0%) |
| **Total (`n = 250`)** | **115 (46.0%)** | **44 (17.6%)** | **3 (1.2%)** | **87 (34.8%)** | **1 (0.4%)** | **201 (80.4%)** |

*Access-condition boundary:* The five buckets report `mandatory_subscription` and `pricing_model` field values only, without inferring open self-serve registration. In `datasets/billing-transparency.csv`, 85 of the 87 non-mandatory freemium tools have `free_access_gate = freemium_open` (while `weshop-ai` records `time_limited_trial` and `postscript` records `paid_only`), and 2 of the 3 non-mandatory pay-as-you-go tools record `free_access_gate = not_disclosed`.

### 2. Billing & Pricing Transparency (`datasets/billing-transparency.csv`)
- The snapshot confirms numeric pricing or an explicitly free product for 201 of 250 tools (80.4%). Public pricing was not confirmed for the remaining 49 (19.6%, peaking at 54.0%, 27/50, in multi-channel ERP).
- Credit expiry policy (`credit_expiry_policy`): **86.0%** (`215/250`) `not_disclosed`, **6.4%** (`16/250`) `monthly_reset`, **6.0%** (`15/250`) `no_credits_or_unlimited`, **1.2%** (`3/250`) `non_expiring`, and **0.4%** (`1/250`) `rollover_capped` (On monthly Clay Flex, Data Credits roll over up to twice the monthly allowance. Actions reset each cycle. Of the 250 distinct tools, 249 retain a `2026-12` audit date and only Clay carries `2027-01`).
- Billing commitment, card gates & references: **60.8%** (`152/250`) `monthly_available`, **14.0%** (`35/250`) `annual_or_sales_only`; **10.8%** (`27/250`) documented `no_card` (`223/250` `not_disclosed`); `free_access_gate` counts: `117` `freemium_open`, `44` `permanent_free`, `67` `not_disclosed`, `15` `time_limited_trial`, `7` `paid_only`; **79 of 250 tools (31.6%) have an official reference** (up from 57, covering pricing pages, FAQs, and official tool homepages).

### 3. Marketplace Seller Fees, Visual TCO & Listing Compliance Boundaries
- **Marketplace seller fees (`datasets/marketplace-seller-fees.{csv,json}`):** 21 seller-fee records across seven sales channels (10 fixed, 9 tiered and 2 variable schedules with nulls for unknown fee fields) covering Amazon US, Walmart US, Shopify US, TikTok Shop US, eBay US, Temu, and Shopee SEA. Unknown fee fields on contract- or site-variable channels (`Temu`, `Shopee SEA`) are `null` in JSON and blank in CSV (fixed zero fields such as `monthly_usd` remain `0`, and a `0` referral fee on Shopify US does not imply zero total selling cost). Seven boundary caveats were refined and seven Walmart source links also changed (one row had both edits, bringing the total to 13 changed records).
- **AI Visual TCO (`datasets/ai-visual-tco.json`):** Separates fixed seat base fees from unpriced monthly quota overages (`active_months`, `monthly_images`, `flair_base_usd`, `flair_monthly_quota`, `flair_monthly_shortfall`, `flair_overage_usd`). Scenario A (`300` img/yr) reports `312 / 0 / 312` USD; Scenarios B (`3,000` img/yr, shortfall `220`/mo) and C (`18,000` img/yr, shortfall `1,340`/mo) set `flair_overage_usd` and total `flair_usd` to explicit `null`.
- **Listing compliance (`datasets/listing-compliance.json`):** Separates universal platform caps from compression examples and upload-path limits (`example_mb`, `target_mb`, `cap_range_mb`, `direct_max_mb`, `some_bulk_max_mb`), including Amazon's `500 px` longest-side upload floor vs. `>= 1,000 px` longest-side zoom recommendation, Shopee `example_mb: 2`, and TikTok Shop `direct_max_mb: 10` vs. `some_bulk_max_mb: 5`.

## Repository Contents (`datasets/`, 16 Data Files = 1,093,355 Bytes)

| Suite | Files | Scope |
|---|---|---|
| Master Catalog | `datasets/ecomflow-250-catalog.{csv,json}` | 250 audited tools across 5 stages (14 CSV columns; 249 `2026-12`, Clay `2027-01`) |
| Billing Transparency | `datasets/billing-transparency.{csv,json}` | 250-tool entry pricing, free-access gate, card gate, expiry & source audit (17 columns) |
| Marketplace Seller Fees | `datasets/marketplace-seller-fees.{csv,json}` | 21 seller-fee records across seven sales channels (16 columns) |
| Product Research | `datasets/product-research.{csv,json}` | 50 product research & keyword tools (14 columns) |
| AI Visuals & TCO | `datasets/ai-visual-tco.{csv,json}` | 50 AI visual tools + bounded 300 / 3,000 / 18,000 img/yr TCO model (14 columns) |
| Listing Compliance | `datasets/listing-compliance.{csv,json}` | 50 preflight utilities + 7-marketplace main-image specs (14 columns) |
| Multi-Channel ERP | `datasets/erp-listing-stack.{csv,json}` | 50 ERP, inventory & order sync platforms (14 columns) |
| Lifecycle Growth | `datasets/social-acquisition.{csv,json}` | 50 retention & acquisition tools (14 columns) |

*Row-count note:* The 8 CSV files contain 771 cross-table rows in aggregate (multiple views of the 250 distinct tools plus 21 seller-fee records, not 771 distinct tools). The machine-readable SHA-256 and record-level diff manifest is published separately at [`https://ecomflowhub.com/data/open-data-release.json`](https://ecomflowhub.com/data/open-data-release.json) and is not a 17th dataset file.

## Archives, Distribution Pages & Companion Site

- **Series Concept DOI (all versions) & Release Manifest:** https://doi.org/10.5281/zenodo.25823390 | https://ecomflowhub.com/data/open-data-release.json *(a version DOI for `2.2.1` is registered by Zenodo after this GitHub release is published)*
- **Immutable Previous Archive (`2.2.0` / `v2026.12.31.1`, preserved unchanged):** https://zenodo.org/records/25823391 (`10.5281/zenodo.25823391`)
- **Additional Distribution Pages (updated separately after Zenodo archival):** [Hugging Face](https://huggingface.co/datasets/EcomFlowHub/ecommerce-software-benchmark-2026) | [Kaggle](https://www.kaggle.com/datasets/ecomflowhub/ecomflow-hub-2026-e-commerce-saas-and-fee-benchmark)
- **Live Benchmarks & Methodology (694 bilingual URLs):** https://ecomflowhub.com/en/benchmarks | https://ecomflowhub.com/en/methodology
- **60 Blueprints & Operational Guides (incl. 4 bilingual 2027 recovery guides):** https://ecomflowhub.com/en/solutions
  - [FBA Cubiscan Errors and Fee Corrections](https://ecomflowhub.com/en/blueprints/amazon-fba-cubiscan-wrong-dimensions-90-day-reimbursement-2027)
  - [Visa VAMP & Shopify Payments Chargeback Guide](https://ecomflowhub.com/en/blueprints/visa-vamp-shopify-payments-chargeback-tc40-rdr-reserve-guide-2027)
  - [Shopify DDP Baked Pricing Formula (B2C vs. 3PL)](https://ecomflowhub.com/en/blueprints/shopify-ddp-baked-pricing-formula-b2c-vs-3pl-customs-valuation-2027)
  - [n8n Docker Restart & Durable Webhook Queue](https://ecomflowhub.com/en/blueprints/n8n-docker-restart-shopify-stripe-webhook-loss-durable-queue-2027)
- **43 Pricing Audits & 22 Seller Tool Stacks (6 general and 16 vertical):** https://ecomflowhub.com/en
- **Six Login-Free Seller Utilities (one specification checker and five calculators, incl. Ecommerce SaaS vs. Open-Source & FDE Payback Calculator):** https://ecomflowhub.com/en/utilities | https://ecomflowhub.com/en/utilities/saas-vs-fde-payback-calculator
- **Public Pricing & Fee Changelog RSS 2.0 (20 entries):** https://ecomflowhub.com/en/changelog | https://ecomflowhub.com/feed.xml

## License & Citation

- **License:** Creative Commons Attribution 4.0 International (**CC-BY-4.0**) — see [`LICENSE`](./LICENSE).
- **Citation / DOI:** `EcomFlow Hub Research (2027). EcomFlow Hub Cross-Border E-Commerce Software, Marketplace Fees & Workflow Automation Benchmark Dataset (Dataset 2.2.1 / v2027.01.02). Zenodo. https://doi.org/10.5281/zenodo.25823390` — Cite the concept DOI for the series. For this release, use its version DOI once Zenodo registers it. For the immutable December 2026 snapshot (`2.2.0`), cite `https://doi.org/10.5281/zenodo.25823391`.
- **Pricing Corrections & Architecture Inquiries:** `ecomflowhub@ecomflowhub.com`
