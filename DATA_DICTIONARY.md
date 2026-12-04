# Data Dictionary

## 01_site_summary.csv

| Column | Description |
|---|---|
| `site` | Site name |
| `url` | Site URL |
| `what` | One-line description of the site |
| `age_at_window_start` | How old the domain was when the measurement window began |
| `citations` | Total AI citations in the window (Bing's own rounded display value) |
| `pages_earning_citations` | Distinct pages that earned at least one citation. Where the underlying table in this package is a selected sample (see LIMITATIONS.md), this is expressed as a lower bound (e.g. `6+`) rather than an exact count |
| `avg_cited_pages_per_day` | Bing's "Avg. Cited Pages" metric |
| `peak_citations_per_day` | Highest single-day citation count observed in the window |
| `curve_shape` | Plain-language description of the citation trend over the window |
| `window_start` / `window_end` | Measurement window boundaries |
| `source` | Data source |

## 02_homecalc_most_cited_pages.csv

| Column | Description |
|---|---|
| `rank` | Rank by citation count (1 = most cited) |
| `label` | Page title |
| `type` | `Tool` (a calculator) or `Guide` (a how-to article) |
| `path` | URL path relative to https://homecalc.ca/ |
| `citations_display` | Citation count as displayed by Bing (rounded, e.g. `1.7K`) |

## 03_homecalc_top_queries.csv

| Column | Description |
|---|---|
| `query` | Bing's own "grounding query" label. This is an aggregated grouping of related prompt activity that Bing's AI Performance report classifies together — not a verbatim end-user prompt or search query — per Bing's own documentation |
| `citations` | Citations HomeCalc received for this grounding query |
| `citation_share_pct` | HomeCalc's citations as a percentage of *all* citations any source received for this grounding query |

## 04_hamitahm_most_cited_pages.csv

| Column | Description |
|---|---|
| `label` | Page title |
| `citations` | Citation count |
| `note` | Context — e.g. what share of the domain this represents, or whether the page is off-topic relative to the business |

## 05_commercial_reality.csv

| Column | Description |
|---|---|
| `metric` | Metric name |
| `value` | Value for that metric, all drawn from the same 3-month window as the citation study above (April 25 – July 25, 2026) — this is the study's rolling window, not a calendar quarter, hence `_same_window` rather than `_per_quarter` in the metric names |

Metrics included: the most-cited page on HamiTahm.com, its AI citation count,
the Google clicks that same page generated in the window, the citation count
and impressions for the actual commercial "money page," and site-wide clicks
and average Google position for the whole domain.

Note: an earlier draft of this file included a `leads_generated` metric. It
was removed before publication — there was no traceable method behind that
number (no CRM record, no analytics goal), and this dataset's standard is
that every figure must be sourced to a specific report. The clicks figure
alone (24 clicks from 6,500 citations) already demonstrates the point this
file exists to make.
