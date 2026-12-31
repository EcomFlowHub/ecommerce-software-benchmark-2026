# EcomFlow Hub 2026 Cross-Border E-Commerce Software, Marketplace Fees & Workflow Automation Benchmark (`v2026.12.31`)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Hugging Face Dataset](https://img.shields.io/badge/HuggingFace-Dataset-yellow.svg)](https://huggingface.co/datasets/EcomFlowHub/ecommerce-software-benchmark-2026)

**[EcomFlow Hub](https://ecomflowhub.com/en)** is an independent, neutral, data-driven cross-border e-commerce software benchmark and workflow research platform spanning **348 bilingual pages (`v2.7.0`)**—not a SaaS vendor storefront and not a pay-to-rank directory, with zero sponsored rankings and zero synthetic star ratings.

This repository mirrors the **Version `2026.12.31`** open empirical archive (**CC-BY-4.0**, verified December 2026): **8 paired datasets (16 UTF-8 CSV and JSON files)** in [`datasets/`](./datasets/) covering **250 real cross-border e-commerce tools** across 5 operational stages and **21 official seller fee rows across 7 marketplaces**, paired with **10 SaaS hidden-cost audits**, **10 vertical & seller tool stacks**, **11 end-to-end automation blueprints**, and **5 login-free online calculators**.

## Key Empirical Findings (`n = 250`, Verified `2026-12`)

### 1. Mutually Exclusive 5-Bucket Licensing & Price Disclosure

| Operational Stage (`n = 50` each) | Mandatory Subscription | Permanent Free | Open Pay-As-You-Go | Open Freemium | One-Time License | Public Entry Price Disclosed |
|---|---:|---:|---:|---:|---:|---:|
| Product Research (`research`) | 32 (64.0%) | 5 (10.0%) | 0 (0.0%) | 13 (26.0%) | 0 (0.0%) | 44 (88.0%) |
| AI Visuals (`visuals`) | 31 (62.0%) | 1 (2.0%) | 1 (2.0%) | 16 (32.0%) | 1 (2.0%) | 41 (82.0%) |
| Listing Preflight (`preflight`) | 0 (0.0%) | 34 (68.0%) | 0 (0.0%) | 16 (32.0%) | 0 (0.0%) | 45 (90.0%) |
| Multi-Channel ERP (`erp`) | 29 (58.0%) | 3 (6.0%) | 2 (4.0%) | 16 (32.0%) | 0 (0.0%) | 23 (46.0%) |
| Lifecycle Growth (`growth`) | 23 (46.0%) | 1 (2.0%) | 0 (0.0%) | 26 (52.0%) | 0 (0.0%) | 48 (96.0%) |
| **Total (`n = 250`)** | **115 (46.0%)** | **44 (17.6%)** | **3 (1.2%)** | **87 (34.8%)** | **1 (0.4%)** | **201 (80.4%)** |

### 2. Billing & Pricing Transparency (`datasets/billing-transparency.csv`)
- **80.4%** (`201/250`) disclose a public entry price vs. **19.6%** (`49/250`) sales-gated (peaking at **54.0%** hidden pricing in multi-channel ERP).
- **86.8%** (`217/250`) omit credit-expiry rules on public entry-tier pricing snapshots.
- **14.4%** (`36/250`) require annual commitments or sales calls to view full pricing.

### 3. 7-Marketplace Official Seller Fees (`datasets/marketplace-seller-fees.csv`)
- **21 verified rows** across Amazon US, Walmart US, Shopify US, TikTok Shop US, eBay US, Temu, and Shopee SEA classified by `fee_certainty_tier` (`10` `official_fixed`, `9` `official_tiered`, `2` `contract_or_site_variable`).
- **Explicit Null Boundary:** Contract- or country-variable channels (`Temu`, `Shopee SEA`) store `referral_fee_pct` as explicit `null`/empty rather than guessed averages.

## Repository Contents (`datasets/`, 16 Files)

| Suite | Files | Scope |
|---|---|---|
| Master Catalog | `datasets/ecomflow-250-catalog.{csv,json}` | 250 audited tools across 5 stages (14 CSV columns) |
| Billing Transparency | `datasets/billing-transparency.{csv,json}` | 250-tool entry pricing, free-tier, card-gate & expiry audit (17 columns) |
| Marketplace Seller Fees | `datasets/marketplace-seller-fees.{csv,json}` | 7-marketplace referral, payment & plan fee schedule (21 rows, 16 columns) |
| Product Research | `datasets/product-research.{csv,json}` | 50 product research & keyword tools |
| AI Visuals & TCO | `datasets/ai-visual-tco.{csv,json}` | 50 AI visual tools + reproducible 300 / 3,000 / 18,000 img/yr TCO model |
| Listing Compliance | `datasets/listing-compliance.{csv,json}` | 50 preflight utilities + 7-marketplace main-image specs |
| Multi-Channel ERP | `datasets/erp-listing-stack.{csv,json}` | 50 ERP, inventory & order sync platforms |
| Lifecycle Growth | `datasets/social-acquisition.{csv,json}` | 50 retention & acquisition tools |

## Companion Mirrors, Automation Blueprints & Live Tools

- **Hugging Face Dataset Mirror (Auto-Parquet & Viewer):** https://huggingface.co/datasets/EcomFlowHub/ecommerce-software-benchmark-2026
- **Live Benchmarks & Methodology (`v2.7.0`, 348 Pages):** https://ecomflowhub.com/en/benchmarks | https://ecomflowhub.com/en/methodology
- **11 End-to-End Automation Blueprints & Solutions Hub:** https://ecomflowhub.com/en/solutions
- **10 SaaS Hidden-Cost Audits & 10 Vertical Seller Stacks:** https://ecomflowhub.com/en
- **5 Login-Free Online Seller Calculators:** https://ecomflowhub.com/en/utilities
- **Public Pricing & Fee Changelog RSS 2.0:** https://ecomflowhub.com/en/changelog | https://ecomflowhub.com/feed.xml

## License & Contact

- **License:** Creative Commons Attribution 4.0 International (**CC-BY-4.0**) — see [`LICENSE`](./LICENSE).
- **Attribution:** `EcomFlow Hub Research (https://ecomflowhub.com/en/benchmarks), Version 2026.12.31`
- **Pricing Corrections & Architecture Inquiries:** `ecomflowhub@ecomflowhub.com`
