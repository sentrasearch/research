# The Changing Domain Landscape: Common Crawl 2018–2026

## Overview

An analysis of changes in the reported annual top-level
domain (TLD) distribution in Common Crawl.

Published: December 30, 2026.

## Key findings

- .com share declined from 50.06% to 42.19%.
- .net share declined from 4.41% to 2.91%.
- Brazil’s .br gained approximately 73% in relative share.
- Several European country-code TLDs also gained share.

## Dataset

The processed dataset contains 144 observations:
16 top-level domains across 9 years (2018–2026).

- [Download CSV](SentraSearch-TLD-2018-2026.csv)
- [View chart](SentraSearch_Common_Crawl_TLD_2018-2026.png)

## Data fields

| Field | Description |
|---|---|
| year | Calendar year |
| tld | Top-level domain |
| reported_annual_share_pct | Reported annual TLD share (%) |
| change_vs_2018_pp | Percentage-point change compared with 2018 |
| source_url | Original data source |
| latest_crawl_at_retrieval | Latest crawl at data retrieval |

## Methodology

Annual TLD percentages were taken from Common Crawl's
published statistics through CC-MAIN-2026-51.

Percentage-point change = share in selected year
minus share in 2018.

Relative growth = (2026 share / 2018 share - 1) × 100.

## Limitations

Common Crawl is a web archive, not a domain registry.

The results reflect crawl coverage, rather than actual
registered-domain market share, website traffic,
or search engine rankings.

## Sources

- [Common Crawl annual TLD statistics](https://commoncrawl.github.io/cc-crawl-statistics/plots/tld/by-year-and-continent.html)
- [Original source CSV](https://commoncrawl.github.io/cc-crawl-statistics/plots/tld/selected-tlds-by-year.csv)

Source data remains subject to its applicable terms.

## Full article

[Read the SentraSearch research article](https://sentrasearch.wordpress.com/2026/12/30/common-crawl-domain-landscape-2018-2026/)
