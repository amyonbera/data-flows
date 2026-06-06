# Amy Data Flows

Amy operates structured data flows that snapshot product activity, curate user-level and platform-level metrics, track growth signals and generate reports for operational review.

This repository documents the public-safe architecture of those systems.

## What this system covers

Amy's data flows operate across three domains.

### 1. Product and userbase snapshots

Daily snapshots of product data preserve historical product state. Raw data is separated from curated reporting outputs. Schema changes are detected and handled carefully rather than breaking downstream processes silently.

This helps Amy answer questions like "what did the product look like on a specific date?" without relying only on the live production view.

### 2. Attention and engagement snapshots

Leaderboard outputs and community participation data are archived daily. This supports trend analysis, top-contributor tracking, engagement monitoring and week-over-week comparisons.

See [engagement-automation](https://github.com/amyonbera/engagement-automation) for the live system that produces these outputs.

### 3. Growth and footprint metrics

Website analytics, social signals, community invite data and profile metrics are ingested regularly, normalised into structured metrics and turned into curated reports.

This gives the team a joined-up view of Amy's broader footprint beyond the product itself.

## Core reporting outputs

Data from these domains feeds into:

- **Curated user snapshots** — structured, validated user-level views built from product data and used for reporting and downstream scoring.
- **Curated daily metrics** — normalised growth and footprint data across website, social and community channels.
- **Executive reports** — daily and weekly summaries with baseline comparisons for operational review.
- **Scoring and eligibility pipelines** — structured participation signals that feed into Amy's user status and eligibility layers. See [rewards-framework](https://github.com/amyonbera/rewards-framework).

## How this connects to the Amy platform

- [**platform-overview**](https://github.com/amyonbera/platform-overview) explains why Amy needs product and growth intelligence.
- [**rewards-framework**](https://github.com/amyonbera/rewards-framework) explains how scoring and eligibility signals are used.
- [**engagement-automation**](https://github.com/amyonbera/engagement-automation) covers the live system that produces the leaderboard data archived here.
- [**platform-technology**](https://github.com/amyonbera/platform-technology) covers the integration and data-boundary principles behind systems like this one.

## Design choices

### Raw vs curated separation

Raw data snapshots are kept distinct from curated reporting views. Curation happens deliberately, so reporting is based on validated outputs rather than ad hoc database reads.

### Historical preservation

Daily snapshots preserve product state over time. This supports trend analysis, baseline comparisons and auditability without requiring the live database to answer every historical question.

### Schema drift tolerance

When product data structures change, the snapshot system is designed to detect new or missing fields, log the change and continue safely. It should not fail silently or produce misleading outputs.

### Single-writer discipline

Where a score or status field is used by multiple downstream stages, one stage produces it and later stages read from the curated output. This reduces inconsistent recomputation.

### Scheduled refreshes and incremental updates

Some flows support both full scheduled refreshes and incremental updates for newly eligible data. This keeps outputs current without unnecessary reprocessing.

### Graceful handling of incomplete data

Where enrichment data may be missing, the system continues with safe fallback behaviour rather than failing or producing incorrect outputs.

## What is not public

This repository documents system architecture and design patterns. It does not contain:

- private application code or credentials
- database connection details, provider names or schema layouts
- exact scoring formulae, thresholds or multiplier bands
- internal report destinations or admin channels
- wallet-level data or user-identifiable records
- language implying investment recommendations or financial profiling

## Repository purpose

This repository documents Amy's public-safe data flow architecture for product snapshots, growth metrics, reporting, scoring signals and operational review. It does not contain private application code, credentials, internal infrastructure details or sensitive user data.
