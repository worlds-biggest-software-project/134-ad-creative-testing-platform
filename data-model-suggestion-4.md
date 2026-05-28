# Data Model Suggestion 4: Analytics-First Star Schema

> Project: Ad Creative Testing Platform · Created: 2026-05-19

## Philosophy

This model applies dimensional modeling (star schema) principles from data warehousing to the core data structure. The central insight is that an ad creative testing platform is, at its heart, an analytics product — the primary user action is running experiments and then querying, slicing, and visualising performance data across multiple dimensions. The schema should be optimised for these analytical queries, not for transactional CRUD.

The star schema places a central fact table (`fact_metric`) at the core, surrounded by dimension tables that describe the context of each measurement: which experiment, which variant, which creative elements, which platform, which audience, and when. This mirrors how tools like Looker, Tableau, and dbt model analytical data, and aligns with how Google's Search Ads 360 Reporting API and Meta's Insights API structure their response data — as metric facts with dimensional breakdowns.

This approach is used by companies like Airbnb (for experiment analysis), Netflix (for content performance), and Spotify (for ad analytics). The star schema pattern works especially well when combined with PostgreSQL partitioning (by date) and columnar extensions (like Citus or pg_analytics) for sub-second analytical queries over millions of metric rows.

**Best for:** Teams where analytics and reporting are the primary product value, where metric queries must be fast at scale, and where the platform will serve as the BI layer for creative performance rather than relying on external BI tools.

**Trade-offs:**
- PRO: Analytical queries (aggregations, GROUP BY, filtering by dimension) are extremely fast
- PRO: Adding new dimensions is straightforward — add a dimension table and a foreign key to the fact table
- PRO: Natural fit for time-series partitioning — partition fact tables by month for efficient date-range queries
- PRO: Familiar pattern for data engineers; easy to connect to dbt, Looker, Metabase, or Superset
- PRO: Pre-aggregated summary tables can serve dashboards with sub-100ms response times
- CON: Denormalisation means some data is duplicated across dimensions and operational tables
- CON: Requires both operational tables (for CRUD) and analytical tables (for queries) — two data paths
- CON: Dimensional modeling requires upfront design discipline; ad hoc schema changes are harder
- CON: Not ideal for transactional integrity — better paired with a separate operational data store

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IAB New Ad Portfolio | `dim_creative_format` dimension captures IAB-standard format codes and specifications |
| VAST 4.x / SIMID | Video-specific dimensions and metrics (completion quartiles) modeled as fact columns |
| MRC Viewability | `viewability_rate` as a first-class metric column in the fact table, following MRC thresholds |
| ISO 3166-1/2 | `dim_geography` dimension uses ISO 3166 codes for geographic performance analysis |
| 95% Statistical Significance | `fact_experiment_result` stores p-values and significance flags per variant per metric |
| Kimball Methodology | Dimensional modeling follows Ralph Kimball's star schema best practices |

---

## Dimension Tables

```sql
-- Slowly Changing Dimension Type 1 (overwrite on change)
CREATE TABLE dim_organization (
    org_key             SERIAL PRIMARY KEY,
    org_id              UUID NOT NULL UNIQUE,         -- natural key
    name                VARCHAR(255) NOT NULL,
    slug                VARCHAR(100) NOT NULL,
    plan_tier           VARCHAR(50) NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE dim_user (
    user_key            SERIAL PRIMARY KEY,
    user_id             UUID NOT NULL UNIQUE,
    email               VARCHAR(320) NOT NULL,
    display_name        VARCHAR(255),
    org_key             INT NOT NULL REFERENCES dim_organization(org_key),
    role                VARCHAR(50) NOT NULL,
    is_active           BOOLEAN NOT NULL DEFAULT true,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE dim_platform (
    platform_key        SERIAL PRIMARY KEY,
    platform_code       VARCHAR(50) NOT NULL UNIQUE,  -- meta, google, tiktok, linkedin
    platform_name       VARCHAR(100) NOT NULL,
    api_version         VARCHAR(50),
    is_active           BOOLEAN NOT NULL DEFAULT true
);

CREATE TABLE dim_platform_account (
    account_key             SERIAL PRIMARY KEY,
    platform_connection_id  UUID NOT NULL UNIQUE,
    org_key                 INT NOT NULL REFERENCES dim_organization(org_key),
    platform_key            INT NOT NULL REFERENCES dim_platform(platform_key),
    external_account_id     VARCHAR(255) NOT NULL,
    account_name            VARCHAR(255),
    status                  VARCHAR(50) NOT NULL,
    -- OAuth credentials stored in operational layer, NOT in dimension table
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE dim_date (
    date_key            INT PRIMARY KEY,              -- YYYYMMDD format
    full_date           DATE NOT NULL UNIQUE,
    year                SMALLINT NOT NULL,
    quarter             SMALLINT NOT NULL,
    month               SMALLINT NOT NULL,
    week_of_year        SMALLINT NOT NULL,
    day_of_week         SMALLINT NOT NULL,
    day_name            VARCHAR(10) NOT NULL,
    month_name          VARCHAR(10) NOT NULL,
    is_weekend          BOOLEAN NOT NULL,
    fiscal_quarter      SMALLINT,
    fiscal_year         SMALLINT
);

-- Pre-populate for 10 years
-- INSERT INTO dim_date SELECT ... FROM generate_series('2024-01-01', '2034-12-31', '1 day');

CREATE TABLE dim_experiment (
    experiment_key          SERIAL PRIMARY KEY,
    experiment_id           UUID NOT NULL UNIQUE,
    org_key                 INT NOT NULL REFERENCES dim_organization(org_key),
    name                    VARCHAR(255) NOT NULL,
    experiment_type         VARCHAR(50) NOT NULL,       -- ab, multivariate
    status                  VARCHAR(50) NOT NULL,
    confidence_threshold    NUMERIC(5,4) NOT NULL,
    target_metric           VARCHAR(100) NOT NULL,
    variable_count          INT NOT NULL DEFAULT 0,      -- number of element types being tested
    variant_count           INT NOT NULL DEFAULT 0,
    start_date_key          INT REFERENCES dim_date(date_key),
    end_date_key            INT REFERENCES dim_date(date_key),
    created_by_key          INT REFERENCES dim_user(user_key),
    created_at              TIMESTAMPTZ NOT NULL,
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_dim_exp_org ON dim_experiment(org_key);
CREATE INDEX idx_dim_exp_status ON dim_experiment(status);

CREATE TABLE dim_variant (
    variant_key         SERIAL PRIMARY KEY,
    variant_id          UUID NOT NULL UNIQUE,
    experiment_key      INT NOT NULL REFERENCES dim_experiment(experiment_key),
    variant_code        VARCHAR(50) NOT NULL,
    is_control          BOOLEAN NOT NULL DEFAULT false,
    status              VARCHAR(50) NOT NULL,
    element_summary     TEXT,                           -- human-readable: "headline: Save 50% | image: summer-sale.jpg"
    created_at          TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_dim_variant_exp ON dim_variant(experiment_key);

CREATE TABLE dim_creative_element (
    element_key         SERIAL PRIMARY KEY,
    element_id          UUID NOT NULL UNIQUE,
    org_key             INT NOT NULL REFERENCES dim_organization(org_key),
    element_type        VARCHAR(50) NOT NULL,           -- headline, body_copy, cta, image, video
    name                VARCHAR(255) NOT NULL,
    content_text        TEXT,
    asset_url           TEXT,
    asset_type          VARCHAR(50),                    -- image, video (for media elements)
    width_px            INT,
    height_px           INT,
    duration_seconds    NUMERIC(10,2),
    created_at          TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_dim_element_org ON dim_creative_element(org_key);
CREATE INDEX idx_dim_element_type ON dim_creative_element(element_type);

-- Bridge table: many-to-many between variants and elements
CREATE TABLE bridge_variant_element (
    variant_key         INT NOT NULL REFERENCES dim_variant(variant_key),
    element_key         INT NOT NULL REFERENCES dim_creative_element(element_key),
    PRIMARY KEY (variant_key, element_key)
);

CREATE TABLE dim_creative_format (
    format_key          SERIAL PRIMARY KEY,
    format_code         VARCHAR(50) NOT NULL UNIQUE,    -- static_image, carousel, video_feed, video_stories
    format_name         VARCHAR(100) NOT NULL,
    iab_format_code     VARCHAR(50),                    -- IAB New Ad Portfolio code
    max_file_size_kb    INT,
    aspect_ratios       TEXT[],
    platform_support    TEXT[] NOT NULL                  -- which platforms support this format
);

CREATE TABLE dim_audience_segment (
    segment_key         SERIAL PRIMARY KEY,
    segment_id          UUID NOT NULL UNIQUE,
    org_key             INT NOT NULL REFERENCES dim_organization(org_key),
    name                VARCHAR(255) NOT NULL,
    segment_type        VARCHAR(50) NOT NULL,
    estimated_size      BIGINT,
    geo_codes           VARCHAR(10)[],                  -- ISO 3166-1 alpha-2
    created_at          TIMESTAMPTZ NOT NULL
);

CREATE TABLE dim_geography (
    geo_key             SERIAL PRIMARY KEY,
    country_code        VARCHAR(2) NOT NULL,            -- ISO 3166-1 alpha-2
    country_name        VARCHAR(100) NOT NULL,
    region_code         VARCHAR(6),                     -- ISO 3166-2
    region_name         VARCHAR(100),
    continent           VARCHAR(50),
    gdpr_applicable     BOOLEAN NOT NULL DEFAULT false,
    ccpa_applicable     BOOLEAN NOT NULL DEFAULT false
);

CREATE TABLE dim_device (
    device_key          SERIAL PRIMARY KEY,
    device_type         VARCHAR(50) NOT NULL UNIQUE,    -- mobile, desktop, tablet, ctv
    display_name        VARCHAR(100) NOT NULL
);

CREATE TABLE dim_placement (
    placement_key       SERIAL PRIMARY KEY,
    platform_key        INT NOT NULL REFERENCES dim_platform(platform_key),
    placement_code      VARCHAR(100) NOT NULL,          -- feed, stories, reels, search, display, youtube_instream
    placement_name      VARCHAR(200) NOT NULL,
    UNIQUE (platform_key, placement_code)
);
```

## Fact Tables

```sql
-- Central fact table: one row per variant per platform per date
-- This is the primary analytical workhorse
CREATE TABLE fact_metric (
    metric_id           BIGSERIAL PRIMARY KEY,
    -- Dimension keys (foreign keys to dimension tables)
    date_key            INT NOT NULL REFERENCES dim_date(date_key),
    experiment_key      INT NOT NULL REFERENCES dim_experiment(experiment_key),
    variant_key         INT NOT NULL REFERENCES dim_variant(variant_key),
    platform_key        INT NOT NULL REFERENCES dim_platform(platform_key),
    account_key         INT NOT NULL REFERENCES dim_platform_account(account_key),
    org_key             INT NOT NULL REFERENCES dim_organization(org_key),
    -- Additive measures (can be summed across any dimension)
    impressions         BIGINT NOT NULL DEFAULT 0,
    clicks              BIGINT NOT NULL DEFAULT 0,
    conversions         BIGINT NOT NULL DEFAULT 0,
    spend_cents         BIGINT NOT NULL DEFAULT 0,
    revenue_cents       BIGINT NOT NULL DEFAULT 0,
    reach               BIGINT NOT NULL DEFAULT 0,
    video_views         BIGINT NOT NULL DEFAULT 0,
    video_completions   BIGINT NOT NULL DEFAULT 0,
    -- Semi-additive measures (can be summed across some dimensions, averaged across others)
    viewability_rate    NUMERIC(5,4),                   -- MRC standard
    frequency           NUMERIC(10,4),
    -- Non-additive measures (must be recalculated from additive measures)
    -- These are stored for convenience but should be recalculated for aggregations
    ctr                 NUMERIC(10,6) GENERATED ALWAYS AS (
                            CASE WHEN impressions > 0 THEN clicks::numeric / impressions ELSE NULL END
                        ) STORED,
    cpc_cents           NUMERIC(12,2) GENERATED ALWAYS AS (
                            CASE WHEN clicks > 0 THEN spend_cents::numeric / clicks ELSE NULL END
                        ) STORED,
    cpm_cents           NUMERIC(12,2) GENERATED ALWAYS AS (
                            CASE WHEN impressions > 0 THEN (spend_cents::numeric / impressions) * 1000 ELSE NULL END
                        ) STORED,
    roas                NUMERIC(10,4) GENERATED ALWAYS AS (
                            CASE WHEN spend_cents > 0 THEN revenue_cents::numeric / spend_cents ELSE NULL END
                        ) STORED,
    -- Ingestion metadata
    ingested_at         TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (date_key);

-- Create monthly partitions
CREATE TABLE fact_metric_202605 PARTITION OF fact_metric FOR VALUES FROM (20260501) TO (20260601);
CREATE TABLE fact_metric_202606 PARTITION OF fact_metric FOR VALUES FROM (20260601) TO (20260701);
CREATE TABLE fact_metric_202607 PARTITION OF fact_metric FOR VALUES FROM (20260701) TO (20260801);
-- Continue for future months...

CREATE UNIQUE INDEX idx_fact_metric_unique ON fact_metric(variant_key, platform_key, date_key);
CREATE INDEX idx_fact_metric_exp ON fact_metric(experiment_key, date_key);
CREATE INDEX idx_fact_metric_org ON fact_metric(org_key, date_key);
CREATE INDEX idx_fact_metric_platform ON fact_metric(platform_key, date_key);

-- Granular fact table: segment-level breakdowns
CREATE TABLE fact_metric_segment (
    segment_metric_id   BIGSERIAL PRIMARY KEY,
    -- Dimension keys
    date_key            INT NOT NULL REFERENCES dim_date(date_key),
    variant_key         INT NOT NULL REFERENCES dim_variant(variant_key),
    platform_key        INT NOT NULL REFERENCES dim_platform(platform_key),
    org_key             INT NOT NULL REFERENCES dim_organization(org_key),
    -- Segment dimensions (nullable — each row breaks down by one dimension)
    geo_key             INT REFERENCES dim_geography(geo_key),
    device_key          INT REFERENCES dim_device(device_key),
    placement_key       INT REFERENCES dim_placement(placement_key),
    audience_key        INT REFERENCES dim_audience_segment(segment_key),
    age_range           VARCHAR(20),                    -- 18-24, 25-34, 35-44, etc.
    gender              VARCHAR(20),                    -- male, female, unknown
    -- Measures
    impressions         BIGINT NOT NULL DEFAULT 0,
    clicks              BIGINT NOT NULL DEFAULT 0,
    conversions         BIGINT NOT NULL DEFAULT 0,
    spend_cents         BIGINT NOT NULL DEFAULT 0,
    revenue_cents       BIGINT NOT NULL DEFAULT 0,
    ingested_at         TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (date_key);

CREATE TABLE fact_metric_segment_202605 PARTITION OF fact_metric_segment FOR VALUES FROM (20260501) TO (20260601);
CREATE TABLE fact_metric_segment_202606 PARTITION OF fact_metric_segment FOR VALUES FROM (20260601) TO (20260701);

CREATE INDEX idx_fact_seg_variant ON fact_metric_segment(variant_key, date_key);
CREATE INDEX idx_fact_seg_geo ON fact_metric_segment(geo_key, date_key) WHERE geo_key IS NOT NULL;
CREATE INDEX idx_fact_seg_device ON fact_metric_segment(device_key, date_key) WHERE device_key IS NOT NULL;

-- Experiment results fact: statistical analysis snapshots
CREATE TABLE fact_experiment_result (
    result_id           BIGSERIAL PRIMARY KEY,
    date_key            INT NOT NULL REFERENCES dim_date(date_key),
    experiment_key      INT NOT NULL REFERENCES dim_experiment(experiment_key),
    variant_key         INT NOT NULL REFERENCES dim_variant(variant_key),
    org_key             INT NOT NULL REFERENCES dim_organization(org_key),
    metric_name         VARCHAR(100) NOT NULL,
    metric_value        NUMERIC(20,6) NOT NULL,
    sample_size         BIGINT NOT NULL,
    p_value             NUMERIC(10,8),
    confidence_interval_lo NUMERIC(20,6),
    confidence_interval_hi NUMERIC(20,6),
    lift_vs_control     NUMERIC(10,4),
    is_significant      BOOLEAN NOT NULL DEFAULT false,
    is_winner           BOOLEAN NOT NULL DEFAULT false,
    calculated_at       TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_fact_result_exp ON fact_experiment_result(experiment_key, date_key);
CREATE INDEX idx_fact_result_winner ON fact_experiment_result(experiment_key) WHERE is_winner = true;
```

## Pre-Aggregated Summary Tables

```sql
-- Element-level attribution: how does each creative element perform across all experiments?
CREATE MATERIALIZED VIEW mv_element_performance AS
SELECT
    bve.element_key,
    de.element_type,
    de.name AS element_name,
    de.content_text,
    do2.org_key,
    COUNT(DISTINCT dv.experiment_key) AS experiment_count,
    COUNT(DISTINCT bve.variant_key) AS variant_count,
    SUM(fm.impressions) AS total_impressions,
    SUM(fm.clicks) AS total_clicks,
    SUM(fm.conversions) AS total_conversions,
    SUM(fm.spend_cents) AS total_spend_cents,
    SUM(fm.revenue_cents) AS total_revenue_cents,
    CASE WHEN SUM(fm.impressions) > 0
         THEN SUM(fm.clicks)::numeric / SUM(fm.impressions)
         ELSE NULL END AS overall_ctr,
    CASE WHEN SUM(fm.clicks) > 0
         THEN SUM(fm.spend_cents)::numeric / SUM(fm.clicks)
         ELSE NULL END AS overall_cpc_cents,
    CASE WHEN SUM(fm.spend_cents) > 0
         THEN SUM(fm.revenue_cents)::numeric / SUM(fm.spend_cents)
         ELSE NULL END AS overall_roas
FROM bridge_variant_element bve
JOIN dim_variant dv ON dv.variant_key = bve.variant_key
JOIN dim_creative_element de ON de.element_key = bve.element_key
JOIN dim_experiment dex ON dex.experiment_key = dv.experiment_key
JOIN dim_organization do2 ON do2.org_key = dex.org_key
LEFT JOIN fact_metric fm ON fm.variant_key = bve.variant_key
GROUP BY bve.element_key, de.element_type, de.name, de.content_text, do2.org_key;

CREATE UNIQUE INDEX idx_mv_element_perf ON mv_element_performance(element_key);

-- Cross-platform comparison: how does each experiment perform on each platform?
CREATE MATERIALIZED VIEW mv_platform_comparison AS
SELECT
    fm.experiment_key,
    fm.platform_key,
    dp.platform_name,
    fm.org_key,
    COUNT(DISTINCT fm.variant_key) AS variant_count,
    SUM(fm.impressions) AS total_impressions,
    SUM(fm.clicks) AS total_clicks,
    SUM(fm.conversions) AS total_conversions,
    SUM(fm.spend_cents) AS total_spend_cents,
    SUM(fm.revenue_cents) AS total_revenue_cents,
    CASE WHEN SUM(fm.impressions) > 0
         THEN SUM(fm.clicks)::numeric / SUM(fm.impressions)
         ELSE NULL END AS overall_ctr,
    CASE WHEN SUM(fm.spend_cents) > 0
         THEN SUM(fm.revenue_cents)::numeric / SUM(fm.spend_cents)
         ELSE NULL END AS overall_roas
FROM fact_metric fm
JOIN dim_platform dp ON dp.platform_key = fm.platform_key
GROUP BY fm.experiment_key, fm.platform_key, dp.platform_name, fm.org_key;

CREATE UNIQUE INDEX idx_mv_platform_comp ON mv_platform_comparison(experiment_key, platform_key);

-- Refresh materialized views periodically (e.g., after each metric ingestion cycle)
-- REFRESH MATERIALIZED VIEW CONCURRENTLY mv_element_performance;
-- REFRESH MATERIALIZED VIEW CONCURRENTLY mv_platform_comparison;
```

## Operational Tables (Separate from Analytics)

```sql
-- These tables handle transactional CRUD operations that don't fit the star schema.
-- They feed data into dimension and fact tables via ETL/ELT processes.

CREATE TABLE ops_platform_connection (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL,
    platform_code       VARCHAR(50) NOT NULL,
    external_account_id VARCHAR(255) NOT NULL,
    account_name        VARCHAR(255),
    access_token        TEXT,                           -- encrypted
    refresh_token       TEXT,                           -- encrypted
    token_expires_at    TIMESTAMPTZ,
    status              VARCHAR(50) NOT NULL DEFAULT 'active',
    connected_by        UUID,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ops_generation_brief (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL,
    experiment_id       UUID,
    prompt_text         TEXT NOT NULL,
    brand_guidelines    JSONB DEFAULT '{}',
    target_platforms    VARCHAR(50)[],
    target_formats      VARCHAR(50)[],
    status              VARCHAR(50) NOT NULL DEFAULT 'pending',
    created_by          UUID,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ops_audit_log (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL,
    user_id             UUID,
    action              VARCHAR(100) NOT NULL,
    entity_type         VARCHAR(100) NOT NULL,
    entity_id           UUID NOT NULL,
    changes             JSONB DEFAULT '{}',
    ip_address          INET,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ops_audit_org ON ops_audit_log(organization_id, created_at);
```

---

## Example Analytical Queries

### Top-performing headlines across all experiments
```sql
SELECT
    de.name,
    de.content_text,
    ep.experiment_count,
    ep.total_impressions,
    ep.overall_ctr,
    ep.overall_roas
FROM mv_element_performance ep
JOIN dim_creative_element de ON de.element_key = ep.element_key
WHERE ep.org_key = 1
  AND de.element_type = 'headline'
  AND ep.total_impressions > 10000
ORDER BY ep.overall_ctr DESC
LIMIT 20;
```

### Weekly performance trend for an experiment
```sql
SELECT
    dd.year,
    dd.week_of_year,
    SUM(fm.impressions) AS weekly_impressions,
    SUM(fm.clicks) AS weekly_clicks,
    SUM(fm.spend_cents) AS weekly_spend,
    ROUND(SUM(fm.clicks)::numeric / NULLIF(SUM(fm.impressions), 0), 6) AS weekly_ctr
FROM fact_metric fm
JOIN dim_date dd ON dd.date_key = fm.date_key
WHERE fm.experiment_key = 42
GROUP BY dd.year, dd.week_of_year
ORDER BY dd.year, dd.week_of_year;
```

### Geographic performance breakdown
```sql
SELECT
    dg.country_code,
    dg.country_name,
    SUM(fs.impressions) AS impressions,
    SUM(fs.clicks) AS clicks,
    SUM(fs.conversions) AS conversions,
    ROUND(SUM(fs.clicks)::numeric / NULLIF(SUM(fs.impressions), 0), 6) AS ctr
FROM fact_metric_segment fs
JOIN dim_geography dg ON dg.geo_key = fs.geo_key
JOIN dim_variant dv ON dv.variant_key = fs.variant_key
WHERE dv.experiment_key = 42
  AND fs.geo_key IS NOT NULL
GROUP BY dg.country_code, dg.country_name
ORDER BY SUM(fs.impressions) DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Dimension Tables | 12 | org, user, platform, account, date, experiment, variant, element, format, audience, geography, device, placement |
| Bridge Tables | 1 | bridge_variant_element |
| Fact Tables | 3 | fact_metric, fact_metric_segment, fact_experiment_result |
| Materialized Views | 2 | mv_element_performance, mv_platform_comparison |
| Operational Tables | 3 | ops_platform_connection, ops_generation_brief, ops_audit_log |
| **Total** | **21** | (19 tables + 2 materialized views) |

---

## Key Design Decisions

1. **Surrogate integer keys on all dimension tables.** Dimension tables use auto-incrementing `SERIAL` keys rather than UUIDs as primary keys. This reduces fact table row width significantly (4 bytes per FK instead of 16), which matters when `fact_metric` grows to millions of rows. Natural UUID keys are retained as unique columns for lookups.

2. **Generated columns for derived metrics.** CTR, CPC, CPM, and ROAS in `fact_metric` are PostgreSQL `GENERATED ALWAYS AS ... STORED` columns computed from additive base measures. This avoids storing potentially stale calculated values while still allowing direct column access. For cross-dimension aggregations, these ratios must be recalculated from the underlying additive measures.

3. **Date-based partitioning on fact tables.** `fact_metric` and `fact_metric_segment` are partitioned by `date_key` (monthly ranges). This enables partition pruning for date-range queries (the most common filter pattern), makes old data easy to archive, and allows parallel query execution across partitions.

4. **Separate fact table for segment breakdowns.** Rather than embedding segment data in the main fact table (which would explode row count) or using JSONB (which would prevent efficient aggregation), segment-level metrics have their own fact table with nullable dimension keys. A row with `geo_key` populated and `device_key` NULL represents a geographic breakdown.

5. **Materialized views for common aggregations.** Element-level attribution and cross-platform comparison are pre-computed as materialized views. These are refreshed after each metric ingestion cycle (typically daily) and serve dashboard queries with sub-100ms latency. `CONCURRENTLY` refresh prevents read blocking.

6. **Operational tables separate from analytical tables.** OAuth tokens, AI generation briefs, and audit logs live in `ops_*` tables that follow standard OLTP patterns. Dimension and fact tables are populated via ETL processes from these operational tables. This separation prevents analytical query patterns from interfering with transactional operations.

7. **dim_geography includes compliance flags.** The geography dimension includes `gdpr_applicable` and `ccpa_applicable` boolean columns, enabling the platform to quickly filter or flag metrics from privacy-regulated regions without application-level lookups.

8. **Bridge table for variant-element many-to-many.** The `bridge_variant_element` table connects variants to their constituent creative elements, enabling the element-level attribution materialized view. This is a standard dimensional modeling technique for resolving many-to-many relationships in star schemas.
