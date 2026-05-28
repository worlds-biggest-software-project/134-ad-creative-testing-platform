# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Ad Creative Testing Platform · Created: 2026-05-19

## Philosophy

This model uses a smaller set of relational tables for core entities with stable schemas (organizations, experiments, platforms) while pushing variable, platform-specific, and rapidly-evolving data into JSONB columns. The approach acknowledges that ad platforms differ significantly in their creative specifications, metric taxonomies, and API response structures — and trying to normalise all of this into fixed columns creates migration churn without proportional benefit.

The key insight is that an ad creative testing platform must speak to Meta, Google, TikTok, and LinkedIn, each of which defines its own creative asset structure, metric names, and targeting options. Rather than creating platform-specific columns or tables for each integration, JSONB columns absorb this variation. A Meta carousel ad and a Google Performance Max asset group have very different structures — but both are "variants in an experiment" from the platform's perspective. JSONB lets the platform model this cleanly without pretending these formats are identical.

This is the pragmatic choice for a startup or small team that wants to ship an MVP quickly, iterate on integrations without constant migrations, and still have relational integrity where it matters most (experiment state, user access, billing). It is the architecture most modern SaaS startups adopt — a middle ground between normalisation purity and document-store flexibility.

**Best for:** Rapid MVP development, teams adding new ad platform integrations frequently, and products where platform-specific creative specifications vary widely and evolve with each API version.

**Trade-offs:**
- PRO: Fewer tables (~15) means simpler migrations and faster development
- PRO: New ad platform integrations require no schema changes — just new JSONB structures
- PRO: Platform-specific fields (Meta's `ad_format_type`, Google's `asset_group_id`) coexist without column sprawl
- PRO: PostgreSQL JSONB operators and GIN indexes provide fast structured queries on flexible data
- PRO: Rapid iteration — changing what data is stored requires code changes only, not migrations
- CON: No database-level enforcement of JSONB field constraints — validation must happen in application code
- CON: JSONB queries are slower than indexed column queries for high-volume analytical workloads
- CON: Harder to understand the full data model by looking at the schema alone — documentation is essential
- CON: Risk of inconsistent JSONB structures if application validation is not rigorous

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IAB New Ad Portfolio | Creative spec requirements stored in `platform_specs` JSONB, validated at application layer |
| VAST 4.x / SIMID | Video compliance attributes stored in `creative_asset.platform_metadata` JSONB per platform |
| MRC Viewability | Viewability metrics captured in `metric_snapshot.metrics` JSONB alongside other platform-specific metrics |
| ISO 3166-1/2 | Geographic targeting in `experiment.targeting` JSONB uses ISO 3166 alpha-2 codes |
| OAuth 2.0 (RFC 6749) | Token data in `platform_connection.credentials` JSONB (encrypted at rest) |
| 95% Statistical Significance | Confidence threshold as a top-level column; statistical results in `experiment.results` JSONB |
| JSON Schema Draft 2020-12 | Application layer validates all JSONB columns against JSON Schema definitions |

---

## Core Tables

```sql
CREATE TABLE organization (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'free',
    settings        JSONB NOT NULL DEFAULT '{}',
    -- settings example:
    -- {
    --   "default_confidence_threshold": 0.95,
    --   "default_currency": "USD",
    --   "brand_colors": ["#FF6B35", "#004E89"],
    --   "notification_preferences": {"email": true, "slack_webhook": "https://..."}
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE "user" (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(320) NOT NULL UNIQUE,
    display_name    VARCHAR(255),
    password_hash   VARCHAR(255),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    preferences     JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE org_membership (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES "user"(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'member',
    permissions     JSONB NOT NULL DEFAULT '[]',
    -- permissions example: ["experiments.create", "experiments.deploy", "analytics.view"]
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, user_id)
);

CREATE INDEX idx_org_membership_org ON org_membership(organization_id);
```

## Platform Connections

```sql
CREATE TABLE platform_connection (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    platform_code       VARCHAR(50) NOT NULL,  -- meta, google, tiktok, linkedin
    external_account_id VARCHAR(255) NOT NULL,
    account_name        VARCHAR(255),
    status              VARCHAR(50) NOT NULL DEFAULT 'active',
    credentials         JSONB NOT NULL DEFAULT '{}',
    -- credentials example (encrypted at rest via pgcrypto or app-level):
    -- {
    --   "access_token": "EAABs...",
    --   "refresh_token": "AAQD...",
    --   "token_expires_at": "2026-06-01T00:00:00Z",
    --   "scopes": ["ads_read", "ads_management"],
    --   "api_version": "v21.0"
    -- }
    platform_metadata   JSONB NOT NULL DEFAULT '{}',
    -- platform_metadata example:
    -- {
    --   "business_id": "123456",
    --   "timezone": "America/New_York",
    --   "currency": "USD",
    --   "pixel_ids": ["987654"]
    -- }
    connected_by        UUID REFERENCES "user"(id),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, platform_code, external_account_id)
);

CREATE INDEX idx_platform_conn_org ON platform_connection(organization_id);
```

## Creative Assets

```sql
CREATE TABLE creative_asset (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    asset_type          VARCHAR(50) NOT NULL,  -- image, video, text, html5
    name                VARCHAR(255) NOT NULL,
    file_url            TEXT,
    thumbnail_url       TEXT,
    content_text        TEXT,                   -- for text-based assets (headlines, body copy, CTAs)
    properties          JSONB NOT NULL DEFAULT '{}',
    -- properties example (image):
    -- {
    --   "width": 1200, "height": 628, "file_size_bytes": 245000,
    --   "mime_type": "image/jpeg", "checksum_sha256": "abc123...",
    --   "iab_format": "medium_rectangle",
    --   "dominant_colors": ["#FF6B35", "#FFFFFF"]
    -- }
    -- properties example (video):
    -- {
    --   "width": 1920, "height": 1080, "duration_seconds": 15.0,
    --   "file_size_bytes": 12500000, "mime_type": "video/mp4",
    --   "vast_compliant": true, "codec": "h264",
    --   "aspect_ratio": "16:9"
    -- }
    platform_compliance JSONB NOT NULL DEFAULT '{}',
    -- platform_compliance example:
    -- {
    --   "meta": {"eligible_placements": ["feed", "stories", "reels"], "text_ratio_ok": true},
    --   "google": {"pmax_eligible": true, "display_eligible": true},
    --   "tiktok": {"eligible": true, "recommended_duration": "9-15s"}
    -- }
    tags                TEXT[] DEFAULT '{}',
    created_by          UUID REFERENCES "user"(id),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_creative_asset_org ON creative_asset(organization_id);
CREATE INDEX idx_creative_asset_type ON creative_asset(organization_id, asset_type);
CREATE INDEX idx_creative_asset_tags ON creative_asset USING GIN(tags);
CREATE INDEX idx_creative_asset_props ON creative_asset USING GIN(properties);
```

## Experiments

```sql
CREATE TABLE experiment (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id         UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    name                    VARCHAR(255) NOT NULL,
    description             TEXT,
    experiment_type         VARCHAR(50) NOT NULL DEFAULT 'multivariate',
    status                  VARCHAR(50) NOT NULL DEFAULT 'draft',
    confidence_threshold    NUMERIC(5,4) NOT NULL DEFAULT 0.9500,
    target_metric           VARCHAR(100) NOT NULL DEFAULT 'ctr',
    -- Variables: the creative elements being tested
    variables               JSONB NOT NULL DEFAULT '[]',
    -- variables example:
    -- [
    --   {
    --     "element_type": "headline",
    --     "values": [
    --       {"id": "uuid-1", "content": "Save 50% Today"},
    --       {"id": "uuid-2", "content": "Limited Time Offer"}
    --     ]
    --   },
    --   {
    --     "element_type": "image",
    --     "values": [
    --       {"id": "uuid-3", "asset_id": "asset-uuid-1"},
    --       {"id": "uuid-4", "asset_id": "asset-uuid-2"}
    --     ]
    --   }
    -- ]
    targeting               JSONB NOT NULL DEFAULT '{}',
    -- targeting example:
    -- {
    --   "geo": ["US", "CA", "GB"],
    --   "age_range": {"min": 25, "max": 54},
    --   "interests": ["online_shopping", "fashion"],
    --   "custom_audiences": ["lookalike-uuid-1"]
    -- }
    platform_config         JSONB NOT NULL DEFAULT '{}',
    -- platform_config example:
    -- {
    --   "meta": {"campaign_objective": "conversions", "optimization_goal": "offsite_conversions",
    --            "daily_budget_cents": 5000, "pixel_id": "987654"},
    --   "google": {"campaign_type": "PERFORMANCE_MAX", "daily_budget_cents": 5000}
    -- }
    schedule                JSONB DEFAULT NULL,
    -- schedule example:
    -- {"start_date": "2026-05-20", "end_date": "2026-06-03", "min_runtime_days": 7}
    results_summary         JSONB DEFAULT NULL,
    -- results_summary (populated when experiment completes):
    -- {
    --   "winner_variant_id": "uuid",
    --   "winning_metric_value": 0.0342,
    --   "lift_vs_control": 0.23,
    --   "total_spend_cents": 250000,
    --   "total_impressions": 1500000
    -- }
    created_by              UUID REFERENCES "user"(id),
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_experiment_org ON experiment(organization_id);
CREATE INDEX idx_experiment_status ON experiment(organization_id, status);
CREATE INDEX idx_experiment_variables ON experiment USING GIN(variables);
```

## Variants & Deployments

```sql
CREATE TABLE experiment_variant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    experiment_id   UUID NOT NULL REFERENCES experiment(id) ON DELETE CASCADE,
    variant_code    VARCHAR(50) NOT NULL,
    is_control      BOOLEAN NOT NULL DEFAULT false,
    status          VARCHAR(50) NOT NULL DEFAULT 'active',
    -- The specific combination of element values for this variant
    composition     JSONB NOT NULL,
    -- composition example:
    -- {
    --   "headline": {"id": "uuid-1", "content": "Save 50% Today"},
    --   "image": {"id": "uuid-3", "asset_id": "asset-uuid-1", "asset_url": "https://..."},
    --   "cta": {"id": "uuid-5", "content": "Shop Now"}
    -- }
    -- Deployment state per platform (denormalised for fast dashboard reads)
    deployments     JSONB NOT NULL DEFAULT '{}',
    -- deployments example:
    -- {
    --   "meta": {
    --     "ad_id": "23851234567890", "campaign_id": "23851234567891",
    --     "adset_id": "23851234567892", "status": "active", "deployed_at": "2026-05-20T10:00:00Z"
    --   },
    --   "google": {
    --     "ad_group_ad_id": "customers/123/adGroupAds/456~789",
    --     "asset_group_id": "customers/123/assetGroups/101", "status": "active"
    --   }
    -- }
    predicted_score NUMERIC(5,4),  -- AI-predicted performance 0-1
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_variant_experiment ON experiment_variant(experiment_id);
CREATE INDEX idx_variant_composition ON experiment_variant USING GIN(composition);
```

## Metrics

```sql
CREATE TABLE metric_snapshot (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    variant_id      UUID NOT NULL REFERENCES experiment_variant(id) ON DELETE CASCADE,
    platform_code   VARCHAR(50) NOT NULL,
    snapshot_date   DATE NOT NULL,
    -- Core metrics as columns (queried constantly, need fast aggregation)
    impressions     BIGINT NOT NULL DEFAULT 0,
    clicks          BIGINT NOT NULL DEFAULT 0,
    conversions     BIGINT NOT NULL DEFAULT 0,
    spend_cents     BIGINT NOT NULL DEFAULT 0,
    revenue_cents   BIGINT NOT NULL DEFAULT 0,
    -- Platform-specific and derived metrics in JSONB
    metrics         JSONB NOT NULL DEFAULT '{}',
    -- metrics example (Meta):
    -- {
    --   "ctr": 0.0342, "cpc_cents": 85, "cpm_cents": 2910, "cpa_cents": 1250,
    --   "roas": 3.2, "frequency": 1.8, "reach": 45000,
    --   "viewability_rate": 0.72,
    --   "video_p25": 12000, "video_p50": 8500, "video_p75": 5200, "video_p100": 3100,
    --   "thumb_stop_rate": 0.15,
    --   "meta_quality_score": 8
    -- }
    -- metrics example (Google):
    -- {
    --   "ctr": 0.0289, "cpc_cents": 112, "cpm_cents": 3240,
    --   "conversions_value": 45000, "cost_per_conversion_cents": 1580,
    --   "interaction_rate": 0.041, "view_through_conversions": 230,
    --   "quality_score": 7
    -- }
    segment_breakdowns JSONB DEFAULT NULL,
    -- segment_breakdowns example:
    -- {
    --   "age": {"25-34": {"impressions": 12000, "clicks": 450}, "35-44": {"impressions": 8500, "clicks": 280}},
    --   "gender": {"male": {"impressions": 10000, "clicks": 380}, "female": {"impressions": 10500, "clicks": 350}},
    --   "device": {"mobile": {"impressions": 15000, "clicks": 580}, "desktop": {"impressions": 5500, "clicks": 150}}
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_metric_unique ON metric_snapshot(variant_id, platform_code, snapshot_date);
CREATE INDEX idx_metric_date ON metric_snapshot(snapshot_date);
CREATE INDEX idx_metric_variant ON metric_snapshot(variant_id, snapshot_date);
CREATE INDEX idx_metric_metrics ON metric_snapshot USING GIN(metrics);
```

## Statistical Results

```sql
CREATE TABLE experiment_result (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    experiment_id           UUID NOT NULL REFERENCES experiment(id) ON DELETE CASCADE,
    calculated_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- Full statistical results for all variants in one JSONB document
    variant_results         JSONB NOT NULL,
    -- variant_results example:
    -- [
    --   {
    --     "variant_id": "uuid-1", "variant_code": "A", "is_control": true,
    --     "metrics": {
    --       "ctr": {"value": 0.0285, "sample_size": 50000},
    --       "cpa_cents": {"value": 1450, "sample_size": 50000}
    --     }
    --   },
    --   {
    --     "variant_id": "uuid-2", "variant_code": "B", "is_control": false,
    --     "metrics": {
    --       "ctr": {"value": 0.0342, "sample_size": 48000, "p_value": 0.0023,
    --               "ci_lo": 0.0318, "ci_hi": 0.0366, "lift_vs_control": 0.20,
    --               "is_significant": true, "is_winner": true},
    --       "cpa_cents": {"value": 1250, "sample_size": 48000, "p_value": 0.0156,
    --                     "is_significant": true}
    --     }
    --   }
    -- ]
    overall_status          VARCHAR(50) NOT NULL,  -- insufficient_data, trending, significant, conclusive
    recommended_action      TEXT
);

CREATE INDEX idx_result_experiment ON experiment_result(experiment_id, calculated_at);
```

## AI Generation

```sql
CREATE TABLE generation_brief (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    experiment_id       UUID REFERENCES experiment(id),
    status              VARCHAR(50) NOT NULL DEFAULT 'pending',
    brief               JSONB NOT NULL,
    -- brief example:
    -- {
    --   "prompt": "Create ad variations for summer sale campaign",
    --   "brand_guidelines": {"colors": ["#FF6B35"], "tone": "friendly, urgent"},
    --   "target_platforms": ["meta", "google"],
    --   "target_formats": ["image", "carousel"],
    --   "reference_assets": ["asset-uuid-1", "asset-uuid-2"],
    --   "constraints": {"max_headline_length": 40, "cta_options": ["Shop Now", "Learn More"]}
    -- }
    generated_assets    JSONB DEFAULT '[]',
    -- generated_assets example:
    -- [
    --   {"asset_id": "uuid", "element_type": "headline", "content": "Summer Sale: 50% Off",
    --    "model": "gpt-4o", "predicted_score": 0.78},
    --   {"asset_id": "uuid", "element_type": "image", "file_url": "https://...",
    --    "model": "dall-e-3", "predicted_score": 0.82}
    -- ]
    created_by          UUID REFERENCES "user"(id),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_gen_brief_org ON generation_brief(organization_id);
```

## Audit Log

```sql
CREATE TABLE audit_log (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id),
    user_id             UUID REFERENCES "user"(id),
    action              VARCHAR(100) NOT NULL,
    entity_type         VARCHAR(100) NOT NULL,
    entity_id           UUID NOT NULL,
    changes             JSONB DEFAULT '{}',
    ip_address          INET,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_org ON audit_log(organization_id, created_at);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
```

---

## Example Queries

### Find all experiments testing a specific headline
```sql
SELECT id, name, status
FROM experiment
WHERE organization_id = 'org-uuid'
  AND variables @> '[{"element_type": "headline", "values": [{"content": "Save 50% Today"}]}]';
```

### Get platform-specific metrics for a variant
```sql
SELECT
    snapshot_date,
    impressions,
    clicks,
    spend_cents,
    metrics->>'ctr' AS ctr,
    metrics->>'roas' AS roas,
    -- Meta-specific metric (only present for Meta snapshots)
    metrics->>'thumb_stop_rate' AS thumb_stop_rate
FROM metric_snapshot
WHERE variant_id = 'variant-uuid'
  AND platform_code = 'meta'
ORDER BY snapshot_date;
```

### Cross-platform performance comparison
```sql
SELECT
    platform_code,
    SUM(impressions) AS total_impressions,
    SUM(clicks) AS total_clicks,
    SUM(spend_cents) AS total_spend_cents,
    ROUND(SUM(clicks)::numeric / NULLIF(SUM(impressions), 0), 6) AS overall_ctr
FROM metric_snapshot
WHERE variant_id = 'variant-uuid'
GROUP BY platform_code;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Identity & Multi-Tenancy | 3 | organization, user, org_membership |
| Platform Connections | 1 | platform_connection (credentials and metadata in JSONB) |
| Creative Assets | 1 | creative_asset (properties and compliance in JSONB) |
| Experiments | 1 | experiment (variables, targeting, config all in JSONB) |
| Variants | 1 | experiment_variant (composition and deployments in JSONB) |
| Metrics | 1 | metric_snapshot (platform-specific metrics in JSONB) |
| Results | 1 | experiment_result (full statistical analysis in JSONB) |
| AI Generation | 1 | generation_brief (brief and generated assets in JSONB) |
| Audit | 1 | audit_log |
| **Total** | **11** | |

---

## Key Design Decisions

1. **Core metrics as columns, platform-specific metrics as JSONB.** The five metrics that every platform reports (impressions, clicks, conversions, spend, revenue) are top-level columns with proper types and indexing. Platform-specific metrics (Meta's thumb_stop_rate, Google's quality_score, TikTok's video completion quartiles) live in the `metrics` JSONB column. This gives fast aggregation on universal metrics while accommodating platform variation.

2. **Variant composition as JSONB instead of junction tables.** Each variant's element combination is stored as a single JSONB document in `experiment_variant.composition` rather than in a separate junction table. This eliminates the multi-JOIN query needed to reconstruct a variant for dashboard display, at the cost of not being able to enforce element references via foreign keys.

3. **Deployment state embedded in variant record.** Platform deployment details (external ad IDs, campaign IDs, status) are stored as a JSONB map keyed by platform code within the variant record. This avoids a separate deployment table and makes it trivial to render "deployed to: Meta (active), Google (pending)" in the UI with a single query.

4. **Segment breakdowns embedded in metric snapshots.** Rather than a separate breakdown table with potentially hundreds of rows per snapshot, demographic and device breakdowns are stored in `metric_snapshot.segment_breakdowns` JSONB. This keeps the metric table row count manageable while still supporting segment-level analysis.

5. **JSON Schema validation at application layer.** Every JSONB column has a documented expected structure (shown in comments). The application layer validates incoming data against JSON Schema Draft 2020-12 definitions before writing. This compensates for the lack of database-level schema enforcement on JSONB fields.

6. **GIN indexes on frequently queried JSONB columns.** PostgreSQL GIN indexes on `creative_asset.properties`, `experiment.variables`, and `experiment_variant.composition` enable containment queries (`@>`) for searching by element content, asset type, or platform metadata.

7. **Single table for all ad platforms.** Rather than separate `meta_connection`, `google_connection` tables, the `platform_connection` table uses `platform_code` as a discriminator and stores platform-specific details (pixel IDs, business IDs, timezone) in JSONB. Adding a new platform integration requires zero schema changes.

8. **Statistical results as complete documents.** Each `experiment_result` row contains the full statistical analysis for all variants at a point in time as a single JSONB document. This makes it easy to snapshot and compare results over time, and avoids the need to reconstruct cross-variant comparisons from individual rows.
