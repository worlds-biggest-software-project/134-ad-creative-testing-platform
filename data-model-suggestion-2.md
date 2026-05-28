# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Ad Creative Testing Platform · Created: 2026-05-19

## Philosophy

This model treats every state change as an immutable event appended to a central event store. The event store is the single source of truth; all queryable state is derived by replaying or projecting events into read-optimised materialised views. This follows the Command Query Responsibility Segregation (CQRS) pattern — writes go to the event store, reads come from projections.

For an ad creative testing platform, this approach is compelling because the domain is inherently temporal: experiments start, variants are deployed, metrics arrive daily, statistical significance is reached, winners are declared, and budgets shift. Every one of these transitions is a meaningful business event. An event-sourced model captures the full history natively — not as an afterthought audit log, but as the fundamental data structure. This means the platform can answer temporal questions like "what was the CTR of variant B on day 3 before we paused it?" or "replay the experiment as if we had used a 90% confidence threshold instead of 95%" without special-case code.

Netflix handles 15,000+ events per second with this architecture for recommendation analytics. The pattern is well-proven for analytics-heavy platforms where understanding change over time is as important as knowing current state.

**Best for:** Teams building a platform where full audit trails, temporal queries, and the ability to replay or reprocess experiment data are core requirements — especially if AI analytics will mine historical patterns.

**Trade-offs:**
- PRO: Complete, immutable audit trail by design — no separate audit log needed
- PRO: Temporal queries are first-class ("what was true at time T?")
- PRO: Can replay events to rebuild projections or apply new analytics retroactively
- PRO: Natural fit for AI training — event streams are rich training data
- PRO: Write path is simple (append-only), scales horizontally
- CON: Higher complexity — requires projection infrastructure and eventual consistency understanding
- CON: Read models are eventually consistent (typically sub-second, but not immediate)
- CON: Schema evolution requires event versioning strategy
- CON: More infrastructure to operate (event store + projection workers + read databases)
- CON: Debugging requires event replay tooling; harder to "just look at the database"

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IAB New Ad Portfolio | Compliance state tracked as events (`AssetComplianceChecked`); projections flag non-compliant assets |
| VAST 4.x / SIMID | Video asset upload events carry VAST compliance metadata |
| MRC Viewability | Viewability data arrives as `MetricsIngested` events with MRC-standard fields |
| ISO 3166-1/2 | Geographic targeting encoded in `AudienceSegmentDefined` events |
| OAuth 2.0 (RFC 6749) | Token lifecycle tracked via `PlatformConnected`, `TokenRefreshed`, `TokenExpired` events |
| 95% Statistical Significance | `StatisticalSignificanceReached` event fires when p-value crosses threshold |
| OCSF (Open Cybersecurity Schema Framework) | Event schema structure draws from OCSF patterns for structured event logging |

---

## Event Store (Write Side)

```sql
-- The single source of truth: an append-only event log
CREATE TABLE event_store (
    event_id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id           UUID NOT NULL,              -- aggregate ID (experiment, org, asset, etc.)
    stream_type         VARCHAR(100) NOT NULL,       -- Experiment, Creative, Organization, etc.
    event_type          VARCHAR(200) NOT NULL,        -- ExperimentCreated, VariantDeployed, etc.
    event_version       INT NOT NULL,                 -- schema version for this event type
    sequence_number     BIGINT NOT NULL,              -- ordering within the stream
    correlation_id      UUID,                         -- links related events across streams
    causation_id        UUID,                         -- the event that caused this event
    organization_id     UUID NOT NULL,                -- tenant isolation
    actor_id            UUID,                         -- user or system that caused the event
    payload             JSONB NOT NULL,               -- event-specific data
    metadata            JSONB DEFAULT '{}',           -- ip_address, user_agent, etc.
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_id, sequence_number)
);

-- Optimised for stream replay (most common read pattern on write side)
CREATE INDEX idx_event_store_stream ON event_store(stream_id, sequence_number);

-- Optimised for projection rebuilds by event type
CREATE INDEX idx_event_store_type ON event_store(event_type, created_at);

-- Tenant isolation
CREATE INDEX idx_event_store_org ON event_store(organization_id, created_at);

-- Correlation tracking
CREATE INDEX idx_event_store_correlation ON event_store(correlation_id) WHERE correlation_id IS NOT NULL;

-- Projection checkpointing: tracks where each projection has read up to
CREATE TABLE projection_checkpoint (
    projection_name     VARCHAR(200) PRIMARY KEY,
    last_event_id       UUID NOT NULL REFERENCES event_store(event_id),
    last_sequence        BIGINT NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Event Type Catalog

The following event types define the domain language. Each event's `payload` JSONB follows a documented schema.

```
-- Organization Lifecycle
OrganizationCreated          { name, slug, plan_tier }
OrganizationUpdated          { changed_fields }
MemberInvited                { user_id, role }
MemberRoleChanged            { user_id, old_role, new_role }
MemberRemoved                { user_id }

-- Platform Connections
PlatformConnected            { platform_code, external_account_id, account_name }
TokenRefreshed               { platform_connection_id, expires_at }
TokenExpired                 { platform_connection_id }
PlatformDisconnected         { platform_connection_id, reason }

-- Creative Assets
AssetUploaded                { asset_type, file_url, mime_type, width, height, duration, file_size }
AssetComplianceChecked       { asset_id, platform_code, checks: [{type, passed, details}] }
AssetArchived                { asset_id, reason }

-- Creative Elements
ElementCreated               { element_type, name, content_text, asset_id, metadata }
ElementUpdated               { element_id, changed_fields }

-- Experiments
ExperimentCreated            { name, type, confidence_threshold, target_metric }
ExperimentVariablesSet       { variables: [{element_type, values: [element_ids]}] }
VariantGenerated             { variant_code, element_ids, is_control }
ExperimentStarted            { start_date }
ExperimentPaused             { reason }
ExperimentResumed            {}
ExperimentCompleted          { end_date, winner_variant_id }
ExperimentCancelled          { reason }

-- Deployments
VariantDeploymentRequested   { variant_id, platform_connection_id }
VariantDeployed              { variant_id, platform_connection_id, external_ad_id, external_campaign_id }
VariantDeploymentFailed      { variant_id, error_message }
VariantPausedOnPlatform      { deployment_id, reason }

-- Metrics
MetricsIngested              { deployment_id, date, impressions, clicks, conversions, spend_cents,
                               revenue_cents, viewability_rate, video_completions, reach, frequency }
SegmentMetricsIngested       { deployment_id, date, dimension_type, dimension_value,
                               impressions, clicks, conversions, spend_cents }

-- Statistical Analysis
AnalysisComputed             { experiment_id, variant_results: [{variant_id, metric, value,
                               sample_size, p_value, ci_lo, ci_hi}] }
StatisticalSignificanceReached { experiment_id, variant_id, metric, p_value }
WinnerDeclared               { experiment_id, variant_id, metric, lift_percent }

-- AI Generation
GenerationBriefSubmitted     { prompt, brand_guidelines, target_platforms, target_formats }
VariantsGenerated            { brief_id, variants: [{element_id, model, predicted_score}] }
PredictiveScoreComputed      { element_id, score, model_version }
```

## Read Models (Projections)

Projections are rebuilt by replaying events. Each is a denormalised, query-optimised view.

### Projection: Current Experiment State

```sql
-- Materialised from: ExperimentCreated, ExperimentStarted, ExperimentPaused,
-- ExperimentResumed, ExperimentCompleted, ExperimentCancelled events
CREATE TABLE read_experiment (
    experiment_id           UUID PRIMARY KEY,
    organization_id         UUID NOT NULL,
    name                    VARCHAR(255) NOT NULL,
    experiment_type         VARCHAR(50) NOT NULL,
    status                  VARCHAR(50) NOT NULL,
    confidence_threshold    NUMERIC(5,4) NOT NULL,
    target_metric           VARCHAR(100) NOT NULL,
    start_date              TIMESTAMPTZ,
    end_date                TIMESTAMPTZ,
    variant_count           INT NOT NULL DEFAULT 0,
    winner_variant_id       UUID,
    created_by              UUID,
    created_at              TIMESTAMPTZ NOT NULL,
    updated_at              TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_read_exp_org ON read_experiment(organization_id);
CREATE INDEX idx_read_exp_status ON read_experiment(organization_id, status);
```

### Projection: Variant Performance Dashboard

```sql
-- Materialised from: VariantGenerated, VariantDeployed, MetricsIngested,
-- AnalysisComputed events. Continuously updated as new metrics arrive.
CREATE TABLE read_variant_performance (
    variant_id              UUID NOT NULL,
    experiment_id           UUID NOT NULL,
    organization_id         UUID NOT NULL,
    variant_code            VARCHAR(50) NOT NULL,
    is_control              BOOLEAN NOT NULL,
    -- Aggregated totals across all platforms
    total_impressions       BIGINT NOT NULL DEFAULT 0,
    total_clicks            BIGINT NOT NULL DEFAULT 0,
    total_conversions       BIGINT NOT NULL DEFAULT 0,
    total_spend_cents       BIGINT NOT NULL DEFAULT 0,
    total_revenue_cents     BIGINT NOT NULL DEFAULT 0,
    current_ctr             NUMERIC(10,6),
    current_cpa_cents       BIGINT,
    current_roas            NUMERIC(10,4),
    avg_viewability_rate    NUMERIC(5,4),
    -- Statistical results
    p_value                 NUMERIC(10,8),
    is_significant          BOOLEAN DEFAULT false,
    is_winner               BOOLEAN DEFAULT false,
    lift_vs_control         NUMERIC(10,4),
    -- Element composition (denormalised for display)
    elements                JSONB NOT NULL DEFAULT '[]',
    -- e.g. [{"type": "headline", "content": "Save 50%"}, {"type": "image", "asset_url": "..."}]
    last_metric_date        DATE,
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (variant_id)
);

CREATE INDEX idx_read_variant_perf_exp ON read_variant_performance(experiment_id);
CREATE INDEX idx_read_variant_perf_org ON read_variant_performance(organization_id);
```

### Projection: Element-Level Attribution

```sql
-- Materialised from: VariantGenerated + MetricsIngested events
-- Aggregates performance by individual creative element across all variants
CREATE TABLE read_element_attribution (
    element_id              UUID NOT NULL,
    organization_id         UUID NOT NULL,
    element_type            VARCHAR(50) NOT NULL,
    element_name            VARCHAR(255) NOT NULL,
    experiment_count        INT NOT NULL DEFAULT 0,
    variant_count           INT NOT NULL DEFAULT 0,
    avg_ctr                 NUMERIC(10,6),
    avg_cpa_cents           BIGINT,
    avg_roas                NUMERIC(10,4),
    total_impressions       BIGINT NOT NULL DEFAULT 0,
    best_experiment_id      UUID,
    worst_experiment_id     UUID,
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (element_id)
);

CREATE INDEX idx_read_element_attr_org ON read_element_attribution(organization_id);
CREATE INDEX idx_read_element_attr_type ON read_element_attribution(organization_id, element_type);
```

### Projection: Daily Metrics Time Series

```sql
-- Materialised from: MetricsIngested events
-- Optimised for time-series charts and trend analysis
CREATE TABLE read_daily_metrics (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    experiment_id           UUID NOT NULL,
    variant_id              UUID NOT NULL,
    platform_code           VARCHAR(50) NOT NULL,
    metric_date             DATE NOT NULL,
    impressions             BIGINT NOT NULL DEFAULT 0,
    clicks                  BIGINT NOT NULL DEFAULT 0,
    conversions             BIGINT NOT NULL DEFAULT 0,
    spend_cents             BIGINT NOT NULL DEFAULT 0,
    revenue_cents           BIGINT NOT NULL DEFAULT 0,
    viewability_rate        NUMERIC(5,4),
    UNIQUE (variant_id, platform_code, metric_date)
);

CREATE INDEX idx_read_daily_exp ON read_daily_metrics(experiment_id, metric_date);
```

### Projection: Organization Dashboard

```sql
-- Materialised from: ExperimentCreated, ExperimentCompleted, MetricsIngested events
CREATE TABLE read_org_dashboard (
    organization_id         UUID PRIMARY KEY,
    total_experiments       INT NOT NULL DEFAULT 0,
    active_experiments      INT NOT NULL DEFAULT 0,
    completed_experiments   INT NOT NULL DEFAULT 0,
    total_variants_tested   INT NOT NULL DEFAULT 0,
    total_spend_cents       BIGINT NOT NULL DEFAULT 0,
    total_impressions       BIGINT NOT NULL DEFAULT 0,
    avg_winning_lift        NUMERIC(10,4),
    connected_platforms     VARCHAR(50)[] DEFAULT '{}',
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Projection: Platform Connection State

```sql
CREATE TABLE read_platform_connection (
    connection_id           UUID PRIMARY KEY,
    organization_id         UUID NOT NULL,
    platform_code           VARCHAR(50) NOT NULL,
    external_account_id     VARCHAR(255) NOT NULL,
    account_name            VARCHAR(255),
    status                  VARCHAR(50) NOT NULL,
    token_expires_at        TIMESTAMPTZ,
    connected_by            UUID,
    connected_at            TIMESTAMPTZ NOT NULL,
    updated_at              TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_read_platform_org ON read_platform_connection(organization_id);
```

## Example: Replaying an Experiment

```sql
-- Replay all events for a specific experiment to understand its full lifecycle
SELECT
    event_type,
    payload,
    actor_id,
    created_at
FROM event_store
WHERE stream_id = '550e8400-e29b-41d4-a716-446655440000'
  AND stream_type = 'Experiment'
ORDER BY sequence_number ASC;

-- "What if" analysis: what if we used 90% confidence instead of 95%?
-- Application code replays AnalysisComputed events and re-evaluates
-- with the alternate threshold — no data modification needed.
```

## Example: Temporal Query

```sql
-- What was the cumulative CTR of variant B on day 3 of the experiment?
-- (Replay MetricsIngested events up to that date)
SELECT
    (payload->>'clicks')::bigint AS clicks,
    (payload->>'impressions')::bigint AS impressions,
    created_at
FROM event_store
WHERE stream_type = 'Experiment'
  AND event_type = 'MetricsIngested'
  AND payload->>'variant_id' = 'variant-uuid-here'
  AND created_at <= '2026-05-05T00:00:00Z'
ORDER BY created_at;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store (Write) | 2 | event_store, projection_checkpoint |
| Projection: Experiments | 1 | read_experiment |
| Projection: Performance | 2 | read_variant_performance, read_daily_metrics |
| Projection: Attribution | 1 | read_element_attribution |
| Projection: Dashboard | 1 | read_org_dashboard |
| Projection: Platform | 1 | read_platform_connection |
| **Total** | **8** | Plus application-level event type schemas |

---

## Key Design Decisions

1. **Single event_store table as source of truth.** All state changes across all aggregates (organizations, experiments, creatives, metrics) are stored in one append-only table. The `stream_type` and `stream_id` columns partition events by aggregate. This dramatically simplifies the write path and guarantees nothing is lost.

2. **Correlation and causation IDs for event tracing.** Every event carries optional `correlation_id` (links events in the same business transaction) and `causation_id` (the event that triggered this event). This enables the platform to trace a full causal chain: "GenerationBriefSubmitted → VariantsGenerated → VariantDeployed → MetricsIngested → StatisticalSignificanceReached → WinnerDeclared."

3. **Event versioning built in from day one.** The `event_version` column allows the platform to evolve event schemas without breaking existing data. Projection code can handle multiple versions of the same event type using upcasting logic.

4. **Projections are disposable and rebuildable.** All `read_*` tables can be dropped and reconstructed by replaying events from the event store. This means new analytics features can be added by defining a new projection and backfilling from historical events — a powerful advantage for AI-driven analytics.

5. **Metrics arrive as events, not direct inserts.** When the platform ingests daily performance data from Meta/Google/TikTok APIs, it emits `MetricsIngested` events rather than inserting directly into a metrics table. This means metric corrections (platform API restatements) are naturally handled by appending corrective events rather than mutating historical data.

6. **Statistical significance as a domain event.** `StatisticalSignificanceReached` is an explicit event rather than a computed flag. This captures the exact moment significance was reached, which variant triggered it, and what the p-value was — creating an immutable record that cannot be retroactively altered.

7. **Denormalised read models for dashboard performance.** The `read_variant_performance` projection includes denormalised element composition as JSONB, eliminating the need for JOINs when rendering the experiment dashboard. This trades storage for read performance — the right trade-off for a dashboard-heavy application.

8. **Natural fit for AI training pipelines.** The event stream is a natural source for training predictive creative scoring models. Events like `WinnerDeclared` with their associated element compositions and performance metrics form labelled training data without any ETL transformation.
