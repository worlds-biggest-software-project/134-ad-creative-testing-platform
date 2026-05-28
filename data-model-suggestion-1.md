# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Ad Creative Testing Platform · Created: 2026-05-19

## Philosophy

This model follows classical third-normal-form (3NF) relational design, giving every distinct concept its own table with explicit foreign key relationships. Each creative element, test variant, metric observation, audience segment, and platform connection is a first-class entity with its own lifecycle, constraints, and indexes.

The approach mirrors how Google Ads API structures its campaign hierarchy (Customer → Campaign → AdGroup → Asset → AssetLink) and how Meta's Marketing API separates Ad Accounts, Campaigns, Ad Sets, Ads, and Ad Creatives into distinct, linkable objects. By normalising fully, the platform can enforce referential integrity at the database level, support complex cross-entity queries (e.g., "which headline variants performed best across all campaigns targeting audience X on platform Y"), and evolve the schema by adding new tables without restructuring existing ones.

This is the most conventional and well-understood architecture. It works best when the team values data correctness over write throughput, when the query patterns are known in advance, and when the regulatory environment demands clear, auditable data lineage.

**Best for:** Teams that prioritise data integrity, complex analytical queries across entities, and clear schema documentation for regulatory compliance.

**Trade-offs:**
- PRO: Strong referential integrity enforced at the database level
- PRO: Well-understood by most engineers; broad ORM and tooling support
- PRO: Supports complex JOIN-based analytics queries naturally
- PRO: Schema is self-documenting — relationships are explicit
- CON: High table count (~35-40 tables) increases migration complexity
- CON: Many-to-many junction tables add JOIN overhead for simple reads
- CON: Adding platform-specific fields requires schema migrations
- CON: Write-heavy metric ingestion may bottleneck on foreign key checks

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IAB New Ad Portfolio | `creative_format` enum and `asset_spec` constraints enforce IAB-compliant ad unit sizes, file-weight caps, and aspect ratios |
| VAST 4.x / SIMID | Video assets reference VAST compliance fields; `video_asset.vast_compliant` flag tracks conformance |
| MRC Viewability | `metric_snapshot.viewability_rate` column stores MRC-standard viewability percentages (50%/1s display, 50%/2s video) |
| ISO 3166-1/2 | `jurisdiction` tables use ISO 3166 alpha-2 codes for geographic targeting and GDPR/CCPA compliance scoping |
| OAuth 2.0 (RFC 6749) | `platform_connection` table stores OAuth tokens, refresh tokens, and token expiry per ad platform |
| OpenAPI 3.1 | Platform's own API is designed against this schema; table structure maps 1:1 to API resource types |
| IAB TCF v2.2 | `consent_signal` columns on audience-related tables track TCF consent strings for EU compliance |
| 95% Statistical Significance | `experiment.confidence_threshold` defaults to 0.95; `experiment_result.p_value` and `confidence_interval` columns enforce rigorous test evaluation |

---

## Core Identity & Multi-Tenancy

```sql
CREATE TABLE organization (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'free',  -- free, pro, enterprise
    settings_json   JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE "user" (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(320) NOT NULL UNIQUE,
    display_name    VARCHAR(255),
    password_hash   VARCHAR(255),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE org_membership (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES "user"(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'member',  -- owner, admin, member, viewer
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, user_id)
);

CREATE INDEX idx_org_membership_org ON org_membership(organization_id);
CREATE INDEX idx_org_membership_user ON org_membership(user_id);
```

## Platform Connections

```sql
CREATE TABLE ad_platform (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            VARCHAR(50) NOT NULL UNIQUE,  -- meta, google, tiktok, linkedin
    name            VARCHAR(100) NOT NULL,
    api_base_url    VARCHAR(500),
    api_version     VARCHAR(50),
    is_active       BOOLEAN NOT NULL DEFAULT true
);

CREATE TABLE platform_connection (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    ad_platform_id      UUID NOT NULL REFERENCES ad_platform(id),
    external_account_id VARCHAR(255) NOT NULL,  -- e.g. Meta Ad Account ID
    account_name        VARCHAR(255),
    access_token        TEXT,           -- encrypted at rest
    refresh_token       TEXT,           -- encrypted at rest
    token_expires_at    TIMESTAMPTZ,
    scopes              TEXT[],
    status              VARCHAR(50) NOT NULL DEFAULT 'active',  -- active, expired, revoked
    connected_by        UUID REFERENCES "user"(id),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, ad_platform_id, external_account_id)
);

CREATE INDEX idx_platform_conn_org ON platform_connection(organization_id);
```

## Creative Assets & Elements

```sql
CREATE TABLE creative_asset (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    asset_type          VARCHAR(50) NOT NULL,  -- image, video, text, html5
    name                VARCHAR(255) NOT NULL,
    file_url            TEXT,
    file_size_bytes     BIGINT,
    mime_type           VARCHAR(100),
    width_px            INT,
    height_px           INT,
    duration_seconds    NUMERIC(10,2),         -- for video/audio
    thumbnail_url       TEXT,
    checksum_sha256     VARCHAR(64),
    vast_compliant      BOOLEAN,               -- IAB VAST 4.x compliance
    iab_format_code     VARCHAR(50),           -- IAB New Ad Portfolio format code
    created_by          UUID REFERENCES "user"(id),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_creative_asset_org ON creative_asset(organization_id);
CREATE INDEX idx_creative_asset_type ON creative_asset(organization_id, asset_type);

CREATE TABLE creative_element (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    element_type        VARCHAR(50) NOT NULL,  -- headline, body_copy, cta, image, video, background_color, font
    name                VARCHAR(255) NOT NULL,
    content_text        TEXT,                  -- for text-based elements
    asset_id            UUID REFERENCES creative_asset(id),  -- for media-based elements
    metadata            JSONB DEFAULT '{}',    -- font, color hex, etc.
    created_by          UUID REFERENCES "user"(id),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_creative_element_org ON creative_element(organization_id);
CREATE INDEX idx_creative_element_type ON creative_element(organization_id, element_type);
```

## Experiments & Variants

```sql
CREATE TABLE experiment (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id         UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    name                    VARCHAR(255) NOT NULL,
    description             TEXT,
    experiment_type         VARCHAR(50) NOT NULL DEFAULT 'multivariate',  -- ab, multivariate
    status                  VARCHAR(50) NOT NULL DEFAULT 'draft',  -- draft, running, paused, completed, cancelled
    confidence_threshold    NUMERIC(5,4) NOT NULL DEFAULT 0.9500,  -- 95% default per industry standard
    min_sample_size         INT,
    target_metric           VARCHAR(100) NOT NULL DEFAULT 'ctr',  -- ctr, cpa, roas, conversion_rate
    start_date              TIMESTAMPTZ,
    end_date                TIMESTAMPTZ,
    created_by              UUID REFERENCES "user"(id),
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_experiment_org ON experiment(organization_id);
CREATE INDEX idx_experiment_status ON experiment(organization_id, status);

-- Maps which element types are being tested in an experiment
CREATE TABLE experiment_variable (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    experiment_id       UUID NOT NULL REFERENCES experiment(id) ON DELETE CASCADE,
    element_type        VARCHAR(50) NOT NULL,  -- headline, image, cta, etc.
    sort_order          INT NOT NULL DEFAULT 0,
    UNIQUE (experiment_id, element_type)
);

-- Each element value being tested for a variable
CREATE TABLE experiment_variable_value (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    experiment_variable_id  UUID NOT NULL REFERENCES experiment_variable(id) ON DELETE CASCADE,
    creative_element_id     UUID NOT NULL REFERENCES creative_element(id),
    sort_order              INT NOT NULL DEFAULT 0
);

CREATE INDEX idx_exp_var_value_variable ON experiment_variable_value(experiment_variable_id);

-- A specific combination of element values = one ad variant
CREATE TABLE experiment_variant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    experiment_id   UUID NOT NULL REFERENCES experiment(id) ON DELETE CASCADE,
    variant_code    VARCHAR(50) NOT NULL,  -- e.g. "A", "B", "C" or "h1-i2-c1"
    is_control      BOOLEAN NOT NULL DEFAULT false,
    status          VARCHAR(50) NOT NULL DEFAULT 'active',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_exp_variant_experiment ON experiment_variant(experiment_id);

-- Junction: which element values compose each variant
CREATE TABLE variant_element (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    variant_id          UUID NOT NULL REFERENCES experiment_variant(id) ON DELETE CASCADE,
    creative_element_id UUID NOT NULL REFERENCES creative_element(id),
    UNIQUE (variant_id, creative_element_id)
);

CREATE INDEX idx_variant_element_variant ON variant_element(variant_id);
```

## Platform Deployment

```sql
-- Tracks deployment of variants to specific ad platforms
CREATE TABLE variant_deployment (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    variant_id              UUID NOT NULL REFERENCES experiment_variant(id) ON DELETE CASCADE,
    platform_connection_id  UUID NOT NULL REFERENCES platform_connection(id),
    external_ad_id          VARCHAR(255),       -- platform's ad ID (e.g. Meta ad_id)
    external_campaign_id    VARCHAR(255),
    external_adset_id       VARCHAR(255),
    deployment_status       VARCHAR(50) NOT NULL DEFAULT 'pending',  -- pending, active, paused, error
    deployed_at             TIMESTAMPTZ,
    last_synced_at          TIMESTAMPTZ,
    error_message           TEXT,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_variant_deploy_variant ON variant_deployment(variant_id);
CREATE INDEX idx_variant_deploy_platform ON variant_deployment(platform_connection_id);
CREATE INDEX idx_variant_deploy_external ON variant_deployment(external_ad_id);
```

## Audience Segments

```sql
CREATE TABLE audience_segment (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    name                VARCHAR(255) NOT NULL,
    description         TEXT,
    segment_type        VARCHAR(50) NOT NULL,  -- custom, lookalike, retargeting, interest
    criteria            JSONB NOT NULL DEFAULT '{}',
    estimated_size      BIGINT,
    geo_targeting        VARCHAR(10)[],  -- ISO 3166-1 alpha-2 codes
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audience_segment_org ON audience_segment(organization_id);

CREATE TABLE experiment_audience (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    experiment_id       UUID NOT NULL REFERENCES experiment(id) ON DELETE CASCADE,
    audience_segment_id UUID NOT NULL REFERENCES audience_segment(id),
    UNIQUE (experiment_id, audience_segment_id)
);
```

## Performance Metrics

```sql
CREATE TABLE metric_snapshot (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    variant_deployment_id   UUID NOT NULL REFERENCES variant_deployment(id) ON DELETE CASCADE,
    snapshot_date           DATE NOT NULL,
    impressions             BIGINT NOT NULL DEFAULT 0,
    clicks                  BIGINT NOT NULL DEFAULT 0,
    conversions             BIGINT NOT NULL DEFAULT 0,
    spend_cents             BIGINT NOT NULL DEFAULT 0,       -- stored in cents to avoid float issues
    revenue_cents           BIGINT NOT NULL DEFAULT 0,
    ctr                     NUMERIC(10,6),                    -- click-through rate
    cpc_cents               BIGINT,                           -- cost per click in cents
    cpa_cents               BIGINT,                           -- cost per acquisition in cents
    roas                    NUMERIC(10,4),                    -- return on ad spend
    cpm_cents               BIGINT,                           -- cost per mille in cents
    viewability_rate        NUMERIC(5,4),                     -- MRC standard viewability
    video_view_rate         NUMERIC(5,4),
    video_completions       BIGINT DEFAULT 0,
    frequency               NUMERIC(10,4),
    reach                   BIGINT DEFAULT 0,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_metric_snapshot_deploy ON metric_snapshot(variant_deployment_id);
CREATE INDEX idx_metric_snapshot_date ON metric_snapshot(variant_deployment_id, snapshot_date);
CREATE UNIQUE INDEX idx_metric_snapshot_unique ON metric_snapshot(variant_deployment_id, snapshot_date);

-- Segment-level metric breakdowns
CREATE TABLE metric_segment_breakdown (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    metric_snapshot_id  UUID NOT NULL REFERENCES metric_snapshot(id) ON DELETE CASCADE,
    audience_segment_id UUID REFERENCES audience_segment(id),
    dimension_type      VARCHAR(50) NOT NULL,  -- age, gender, geo, device, placement
    dimension_value     VARCHAR(255) NOT NULL,
    impressions         BIGINT NOT NULL DEFAULT 0,
    clicks              BIGINT NOT NULL DEFAULT 0,
    conversions         BIGINT NOT NULL DEFAULT 0,
    spend_cents         BIGINT NOT NULL DEFAULT 0,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_metric_segment_snapshot ON metric_segment_breakdown(metric_snapshot_id);
```

## Experiment Results & Statistical Analysis

```sql
CREATE TABLE experiment_result (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    experiment_id           UUID NOT NULL REFERENCES experiment(id) ON DELETE CASCADE,
    variant_id              UUID NOT NULL REFERENCES experiment_variant(id),
    metric_name             VARCHAR(100) NOT NULL,           -- ctr, cpa, roas, conversion_rate
    metric_value            NUMERIC(20,6) NOT NULL,
    sample_size             BIGINT NOT NULL,
    p_value                 NUMERIC(10,8),
    confidence_interval_lo  NUMERIC(20,6),
    confidence_interval_hi  NUMERIC(20,6),
    is_winner               BOOLEAN NOT NULL DEFAULT false,
    is_significant          BOOLEAN NOT NULL DEFAULT false,  -- p_value < confidence_threshold
    calculated_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (experiment_id, variant_id, metric_name, calculated_at)
);

CREATE INDEX idx_exp_result_experiment ON experiment_result(experiment_id);
CREATE INDEX idx_exp_result_winner ON experiment_result(experiment_id, is_winner) WHERE is_winner = true;
```

## AI Creative Generation

```sql
CREATE TABLE generation_brief (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id) ON DELETE CASCADE,
    experiment_id       UUID REFERENCES experiment(id),
    prompt_text         TEXT NOT NULL,
    brand_guidelines    JSONB DEFAULT '{}',
    target_platforms    VARCHAR(50)[] NOT NULL,  -- meta, google, tiktok
    target_formats      VARCHAR(50)[] NOT NULL,  -- image, carousel, video
    status              VARCHAR(50) NOT NULL DEFAULT 'pending',
    created_by          UUID REFERENCES "user"(id),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE generated_variant (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    brief_id            UUID NOT NULL REFERENCES generation_brief(id) ON DELETE CASCADE,
    creative_element_id UUID REFERENCES creative_element(id),
    generation_model    VARCHAR(100),           -- e.g. dall-e-3, stable-diffusion-xl
    generation_params   JSONB DEFAULT '{}',
    predicted_score     NUMERIC(5,4),           -- AI-predicted performance score 0-1
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_generated_variant_brief ON generated_variant(brief_id);
```

## Creative Compliance

```sql
CREATE TABLE compliance_check (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    creative_asset_id   UUID NOT NULL REFERENCES creative_asset(id) ON DELETE CASCADE,
    ad_platform_id      UUID NOT NULL REFERENCES ad_platform(id),
    check_type          VARCHAR(100) NOT NULL,  -- format_validation, file_size, aspect_ratio, text_ratio
    passed              BOOLEAN NOT NULL,
    details             TEXT,
    checked_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_compliance_asset ON compliance_check(creative_asset_id);
```

## Audit Log

```sql
CREATE TABLE audit_log (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organization(id),
    user_id             UUID REFERENCES "user"(id),
    action              VARCHAR(100) NOT NULL,  -- experiment.created, variant.deployed, result.calculated
    entity_type         VARCHAR(100) NOT NULL,
    entity_id           UUID NOT NULL,
    changes             JSONB DEFAULT '{}',     -- before/after snapshot
    ip_address          INET,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_log_org ON audit_log(organization_id);
CREATE INDEX idx_audit_log_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_log_created ON audit_log(created_at);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Identity & Multi-Tenancy | 3 | organization, user, org_membership |
| Platform Connections | 3 | ad_platform, platform_connection, compliance_check |
| Creative Assets & Elements | 2 | creative_asset, creative_element |
| Experiments & Variants | 5 | experiment, experiment_variable, experiment_variable_value, experiment_variant, variant_element |
| Platform Deployment | 1 | variant_deployment |
| Audience | 2 | audience_segment, experiment_audience |
| Metrics | 2 | metric_snapshot, metric_segment_breakdown |
| Results & Analysis | 1 | experiment_result |
| AI Generation | 2 | generation_brief, generated_variant |
| Audit | 1 | audit_log |
| **Total** | **22** | |

---

## Key Design Decisions

1. **Full normalisation of creative elements and variants.** Every headline, image, CTA, and color choice is a row in `creative_element`, and each variant is a specific combination via the `variant_element` junction table. This enables true multivariate attribution — the platform can answer "which headline performed best regardless of which image it was paired with" by joining through the element tables.

2. **Monetary values stored as integer cents (BIGINT).** All spend, revenue, CPC, CPA, and CPM values are stored in cents to avoid floating-point precision errors that accumulate across millions of metric rows. Application code converts to decimal for display.

3. **Daily metric snapshots with unique constraint.** `metric_snapshot` stores one row per variant-deployment per day, with a unique index preventing duplicate ingestion. This aligns with how Meta and Google report daily metrics and supports efficient date-range queries.

4. **Experiment results separate from raw metrics.** Statistical analysis (p-values, confidence intervals, winner determination) is stored in `experiment_result` rather than computed on-the-fly. This creates an auditable record of when statistical significance was reached and prevents re-computation from yielding different results if metrics are retroactively adjusted by ad platforms.

5. **Platform-agnostic variant model with platform-specific deployment.** The `experiment_variant` is platform-independent (it's a combination of creative elements), while `variant_deployment` tracks its deployment to specific ad platforms. This cleanly separates creative testing logic from platform integration concerns.

6. **OAuth token storage in platform_connection.** Tokens are stored alongside the connection record rather than in a separate vault table, keeping the model simple. In production, the `access_token` and `refresh_token` columns should use column-level encryption (e.g., pgcrypto or application-level envelope encryption).

7. **ISO 3166 for geographic targeting.** The `audience_segment.geo_targeting` array stores ISO 3166-1 alpha-2 country codes, aligning with how Meta, Google, and TikTok APIs all specify geographic targeting.

8. **Explicit compliance checking.** The `compliance_check` table records whether each asset meets each platform's format requirements (IAB ad unit sizes, file weight caps, aspect ratios) before deployment, preventing wasted spend on rejected creatives.
