# TrueMargin — Shopify Profit & Audit Engine

> **Deterministic, 100% client-side Shopify profit forensics & store truth audit.**  
> Built to solve what Shopify Sidekick and native Shopify Analytics still miss in late 2026—with zero backend, zero API tokens, and zero customer PII leaving your browser.

**Live App (GitHub Pages):** https://haroldjpcastro.github.io/truemargin-shopify-audit/  
**Live App (Google Apps Script Mirror):** https://script.google.com/macros/s/AKfycbyjNY33jSha-AC87jCEfj1p3zKi_Jxr_fYKBTqBmib8h6mM5T1otrQar89HPWuTr1g_/exec  
**Canonical Guide & Example:** https://haroldjpcastro.github.io/tools/truemargin/  
**Portfolio:** https://haroldjpcastro.github.io/

---

## Why This Exists (Beyond Native Sidekick & Shopify Analytics)

Shopify's 2026 Editions made native Q&A and basic ShopifyQL charts table stakes, yet four structural blind spots remain for operators and agencies:

1. **Multi-Line Order Double-Counting & Messy CSVs** — Native exports repeat shipping, taxes, and order totals across every line-item row. TrueMargin deduplicates multi-line orders deterministically (15,000+ rows supported) and strips 15 customer PII columns (`Email`, `Billing/Shipping` names, streets, addresses, phones, `Receipt Number`) in-memory before parsing.
2. **"Shopify Only Sees Shopify" + Static COGS** — Native profit reports are blind to external Meta, Google, and TikTok ad spend, and static cost-per-item fields silently rewrite history when supplier prices change. TrueMargin reconciles external ad spend, pick/pack + shipping, payment fees, and **dated SKU COGS overrides** into a true contribution margin waterfall.
3. **Zero-COGS & Gift SKU Traps** — Unmapped or `$0` gift SKUs silently inflate gross margin to 100% in naive reports. TrueMargin isolates and flags zero-COGS SKUs explicitly.
4. **September 21, 2026 Bot-Filter Session Discontinuity** — Shopify's bot-filtering update reduced recorded sessions without changing order counts, artificially inflating paper conversion rates. TrueMargin includes a toggleable session normalizer alongside a **Pre-Ship vs. Post-Ship Refund Split** (separating zero-shipping-loss cancellations from post-delivery returns).

---

## Features

- **One-Click Sample Data (`Reset Sample Data`)**: Pre-loads 1,250 anonymized DTC skincare orders (2,491 CSV rows, 10 SKUs) for instant exploration.
- **Drag-and-Drop `orders_export.csv` Ingestion**: Fast RFC-4180 client-side parser with in-memory PII stripping.
- **Deterministic Contribution Waterfall**: Gross Sales → Discounts → Pre-Ship Cancels → Post-Ship Returns → Net Sales → Landed COGS → Shipping & Fees → External Ad Spend → True Contribution Profit.
- **Forensic Ledgers & Morning Brief**: Filter by channel or order state, inspect SKU unit economics and discount code erosion, copy a Slack/executive **Morning Brief**, and export a clean PII-stripped CSV.
- **Dark & Light Mode**: Responsive across Desktop, Mobile Portrait, and Mobile Landscape.

---

## Limitations & Notes
- GitHub Pages is the preferred canonical discovery URL; the Apps Script URL above is an optional mirror.
- External ad spend, fulfillment, payment fees, and dated SKU COGS overrides are supplied by the operator rather than pulled via live API tokens.
- Compare against [Shopify's native profit reports](https://help.shopify.com/en/manual/reports-and-analytics/shopify-reports/report-types/default-reports/profit-reports) for store-native reporting; TrueMargin focuses on browser-local contribution margin reconciliation from CSV exports.