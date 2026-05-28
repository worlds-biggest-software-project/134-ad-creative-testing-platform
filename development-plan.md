# Development Plan: Ad Creative Testing Platform

> Candidate #134 · Plan Created: 2026-05-25

---

## Technology Decisions

| Category | Decision | Rationale |
|----------|----------|-----------|
| **Language** | TypeScript (full-stack) | Type safety across API and UI; strong ecosystem for ad-tech integrations; shared types between client and server |
| **Backend Framework** | Node.js with Fastify | High-throughput HTTP for metric ingestion; native JSON support; excellent TypeScript integration; plugin architecture for ad platform connectors |
| **Frontend Framework** | React with Next.js 15 (App Router) | Server components for dashboard performance; streaming for real-time metric updates; established pattern for data-heavy SaaS |
| **Database** | PostgreSQL 16 | JSONB for platform-specific flexibility; generated columns for derived metrics; table partitioning for metric time-series; GIN indexes for creative element search |
| **Data Model** | Hybrid Relational + JSONB (Data Model Suggestion 3) | Fewest tables (~15), fastest MVP path; relational integrity for core entities; JSONB absorbs platform-specific variation without migrations; GIN-indexed containment queries |
| **Cache / Queue** | Redis (via BullMQ) | Job queue for metric ingestion, AI generation, and platform sync; caching for dashboard aggregations; pub/sub for real-time experiment status |
| **Object Storage** | S3-compatible (AWS S3 / MinIO for self-hosted) | Creative asset storage (images, video); CDN-friendly; presigned URLs for secure upload/download |
| **Authentication** | OAuth 2.0 via Lucia Auth | RFC 6749 compliant; session-based auth for UI; API key auth for programmatic access; supports ad platform OAuth flows |
| **Statistical Engine** | Custom TypeScript library (jStat foundation) | Frequentist A/B and multivariate testing; chi-squared, t-test, z-test; configurable confidence thresholds; sample size estimation |
| **AI Integration** | OpenAI API (GPT-4o, DALL-E 3) + Anthropic Claude | Text creative generation (headlines, copy); image generation; predictive scoring model training via fine-tuned embeddings |
| **API Specification** | OpenAPI 3.1 | Industry standard per IAB guidelines; auto-generated client SDKs; Swagger UI for developer portal |
| **Containerisation** | Docker + Docker Compose | Consistent dev/prod parity; self-hostable deployment; multi-service orchestration (API, worker, frontend, DB, Redis) |
| **CI/CD** | GitHub Actions | Automated testing, linting, type-checking; preview deployments; Docker image builds |
| **Monitoring** | OpenTelemetry + Grafana | Distributed tracing for ad platform API calls; metric ingestion pipeline observability; dashboard latency tracking |
| **Testing** | Vitest (unit), Playwright (E2E), k6 (load) | Fast unit tests; browser-based E2E for dashboard workflows; load testing for metric ingestion throughput |

---

## Project Directory Structure

```
ad-creative-testing-platform/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       ├── release.yml
│       └── preview.yml
├── apps/
│   ├── web/                          # Next.js frontend
│   │   ├── app/
│   │   │   ├── (auth)/               # Login, signup, OAuth callback
│   │   │   ├── (dashboard)/          # Authenticated dashboard routes
│   │   │   │   ├── experiments/
│   │   │   │   ├── analytics/
│   │   │   │   ├── assets/
│   │   │   │   ├── connections/
│   │   │   │   └── settings/
│   │   │   ├── api/                  # Next.js API routes (BFF proxy)
│   │   │   └── layout.tsx
│   │   ├── components/
│   │   │   ├── experiments/
│   │   │   ├── analytics/
│   │   │   ├── creative/
│   │   │   └── ui/                   # Shared UI primitives (shadcn/ui)
│   │   └── lib/
│   │       ├── hooks/
│   │       └── utils/
│   └── api/                          # Fastify API server
│       ├── src/
│       │   ├── routes/
│       │   │   ├── experiments/
│       │   │   ├── variants/
│       │   │   ├── assets/
│       │   │   ├── metrics/
│       │   │   ├── platforms/
│       │   │   ├── generation/
│       │   │   └── analytics/
│       │   ├── services/
│       │   ├── plugins/
│       │   │   ├── auth.ts
│       │   │   ├── database.ts
│       │   │   └── queue.ts
│       │   ├── workers/
│       │   │   ├── metric-ingestion.worker.ts
│       │   │   ├── platform-sync.worker.ts
│       │   │   ├── statistical-analysis.worker.ts
│       │   │   └── ai-generation.worker.ts
│       │   └── server.ts
│       └── openapi.yaml
├── packages/
│   ├── database/                     # Drizzle ORM schema + migrations
│   │   ├── src/
│   │   │   ├── schema/
│   │   │   │   ├── organization.ts
│   │   │   │   ├── user.ts
│   │   │   │   ├── platform-connection.ts
│   │   │   │   ├── creative-asset.ts
│   │   │   │   ├── experiment.ts
│   │   │   │   ├── experiment-variant.ts
│   │   │   │   ├── metric-snapshot.ts
│   │   │   │   ├── experiment-result.ts
│   │   │   │   ├── generation-brief.ts
│   │   │   │   └── audit-log.ts
│   │   │   └── index.ts
│   │   └── drizzle/
│   │       └── migrations/
│   ├── stats/                        # Statistical testing library
│   │   ├── src/
│   │   │   ├── chi-squared.ts
│   │   │   ├── t-test.ts
│   │   │   ├── z-test.ts
│   │   │   ├── sample-size.ts
│   │   │   ├── confidence.ts
│   │   │   └── index.ts
│   │   └── __tests__/
│   ├── platform-connectors/          # Ad platform API integrations
│   │   ├── src/
│   │   │   ├── meta/
│   │   │   ├── google/
│   │   │   ├── tiktok/
│   │   │   ├── types.ts              # Shared connector interface
│   │   │   └── index.ts
│   │   └── __tests__/
│   ├── ai/                           # AI creative generation
│   │   ├── src/
│   │   │   ├── text-generation.ts
│   │   │   ├── image-generation.ts
│   │   │   ├── predictive-scoring.ts
│   │   │   └── index.ts
│   │   └── __tests__/
│   └── shared/                       # Shared types, constants, utils
│       └── src/
│           ├── types/
│           ├── constants/
│           └── validation/
├── docker/
│   ├── Dockerfile.api
│   ├── Dockerfile.web
│   └── docker-compose.yml
├── docs/
│   ├── api-reference.md
│   ├── self-hosting.md
│   └── architecture.md
├── e2e/                              # Playwright E2E tests
│   ├── experiments.spec.ts
│   ├── analytics.spec.ts
│   └── platform-connection.spec.ts
├── turbo.json
├── package.json
├── tsconfig.base.json
└── README.md
```

---

## Phase 1: Foundation and Data Layer

**Goal:** Establish the monorepo, database schema, and core data access layer so all subsequent phases build on a stable foundation.

**Depends on:** Nothing (starting phase)

### Task 1.1: Monorepo and Tooling Setup

**What:** Initialize Turborepo monorepo with shared TypeScript configuration, ESLint, Prettier, and package structure. Set up CI pipeline with GitHub Actions for type-checking, linting, and testing across all packages.

**Design:**

```typescript
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "globalDependencies": ["**/.env.*local"],
  "pipeline": {
    "build": { "dependsOn": ["^build"], "outputs": ["dist/**", ".next/**"] },
    "test": { "dependsOn": ["^build"] },
    "lint": {},
    "typecheck": {},
    "db:migrate": { "cache": false },
    "dev": { "cache": false, "persistent": true }
  }
}

// tsconfig.base.json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  }
}
```

**Testing:**
- `monorepo-build-from-clean`: Clone repo, `pnpm install`, `turbo build` completes without errors
- `shared-types-cross-package`: Import a type from `@actp/shared` in both `@actp/api` and `@actp/web`, verify type-checking passes
- `ci-pipeline-green`: Push commit, verify GitHub Actions workflow completes all steps (lint, typecheck, test, build)
- `turbo-cache-hit`: Run build twice, verify second run uses cache for unchanged packages

### Task 1.2: Database Schema Implementation

**What:** Implement the Hybrid Relational + JSONB data model (Suggestion 3) using Drizzle ORM. Create all tables, indexes, and migration files. Include seed data for development.

**Design:**

```typescript
// packages/database/src/schema/experiment.ts
import { pgTable, uuid, varchar, text, numeric, jsonb, timestamp, index } from 'drizzle-orm/pg-core';
import { organization } from './organization';
import { user } from './user';

export const experiment = pgTable('experiment', {
  id: uuid('id').primaryKey().defaultRandom(),
  organizationId: uuid('organization_id').notNull().references(() => organization.id, { onDelete: 'cascade' }),
  name: varchar('name', { length: 255 }).notNull(),
  description: text('description'),
  experimentType: varchar('experiment_type', { length: 50 }).notNull().default('multivariate'),
  status: varchar('status', { length: 50 }).notNull().default('draft'),
  confidenceThreshold: numeric('confidence_threshold', { precision: 5, scale: 4 }).notNull().default('0.9500'),
  targetMetric: varchar('target_metric', { length: 100 }).notNull().default('ctr'),
  variables: jsonb('variables').notNull().default([]),
  targeting: jsonb('targeting').notNull().default({}),
  platformConfig: jsonb('platform_config').notNull().default({}),
  schedule: jsonb('schedule'),
  resultsSummary: jsonb('results_summary'),
  createdBy: uuid('created_by').references(() => user.id),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => ({
  orgIdx: index('idx_experiment_org').on(table.organizationId),
  statusIdx: index('idx_experiment_status').on(table.organizationId, table.status),
}));

// packages/database/src/schema/metric-snapshot.ts
export const metricSnapshot = pgTable('metric_snapshot', {
  id: uuid('id').primaryKey().defaultRandom(),
  variantId: uuid('variant_id').notNull().references(() => experimentVariant.id, { onDelete: 'cascade' }),
  platformCode: varchar('platform_code', { length: 50 }).notNull(),
  snapshotDate: date('snapshot_date').notNull(),
  impressions: bigint('impressions', { mode: 'number' }).notNull().default(0),
  clicks: bigint('clicks', { mode: 'number' }).notNull().default(0),
  conversions: bigint('conversions', { mode: 'number' }).notNull().default(0),
  spendCents: bigint('spend_cents', { mode: 'number' }).notNull().default(0),
  revenueCents: bigint('revenue_cents', { mode: 'number' }).notNull().default(0),
  metrics: jsonb('metrics').notNull().default({}),
  segmentBreakdowns: jsonb('segment_breakdowns'),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => ({
  uniqueMetric: uniqueIndex('idx_metric_unique').on(table.variantId, table.platformCode, table.snapshotDate),
  dateIdx: index('idx_metric_date').on(table.snapshotDate),
  variantIdx: index('idx_metric_variant').on(table.variantId, table.snapshotDate),
}));

// packages/shared/src/types/experiment.ts
export type ExperimentStatus = 'draft' | 'running' | 'paused' | 'completed' | 'cancelled';
export type ExperimentType = 'ab' | 'multivariate';
export type TargetMetric = 'ctr' | 'cpa' | 'roas' | 'conversion_rate';
export type PlatformCode = 'meta' | 'google' | 'tiktok' | 'linkedin';

export interface ExperimentVariable {
  elementType: string;
  values: Array<{
    id: string;
    content?: string;
    assetId?: string;
  }>;
}

export interface ExperimentTargeting {
  geo?: string[];           // ISO 3166-1 alpha-2
  ageRange?: { min: number; max: number };
  interests?: string[];
  customAudiences?: string[];
}

export interface PlatformConfig {
  meta?: {
    campaignObjective: string;
    optimizationGoal: string;
    dailyBudgetCents: number;
    pixelId?: string;
  };
  google?: {
    campaignType: string;
    dailyBudgetCents: number;
  };
  tiktok?: {
    campaignObjective: string;
    dailyBudgetCents: number;
  };
}
```

**Testing:**
- `migration-up-down`: Run `drizzle-kit push` then verify all 11 tables exist; run rollback, verify tables removed
- `seed-data-loads`: Run seed script, verify organizations, users, platform connections, and sample experiments populate correctly
- `jsonb-gin-index-query`: Insert 1,000 experiments with varied `variables` JSONB, run containment query `@>`, verify GIN index is used via `EXPLAIN ANALYZE`
- `unique-metric-constraint`: Attempt to insert duplicate metric_snapshot (same variant_id, platform_code, snapshot_date), verify unique constraint violation
- `cascade-delete-org`: Delete organization, verify all child records (experiments, variants, metrics, assets) are cascade-deleted
- `monetary-values-precision`: Insert spend_cents=199, verify no floating-point drift after read-back

### Task 1.3: Core API Server Setup

**What:** Set up Fastify server with plugin architecture, request validation (Zod), error handling, request logging, and health check endpoint. Configure CORS, rate limiting, and request ID propagation.

**Design:**

```typescript
// apps/api/src/server.ts
import Fastify from 'fastify';
import cors from '@fastify/cors';
import rateLimit from '@fastify/rate-limit';
import { databasePlugin } from './plugins/database';
import { authPlugin } from './plugins/auth';
import { queuePlugin } from './plugins/queue';

export async function buildServer() {
  const app = Fastify({
    logger: {
      level: process.env.LOG_LEVEL || 'info',
      transport: process.env.NODE_ENV === 'development'
        ? { target: 'pino-pretty' }
        : undefined,
    },
    genReqId: () => crypto.randomUUID(),
  });

  await app.register(cors, {
    origin: process.env.CORS_ORIGIN || 'http://localhost:3000',
    credentials: true,
  });

  await app.register(rateLimit, {
    max: 100,
    timeWindow: '1 minute',
  });

  // Core plugins
  await app.register(databasePlugin);
  await app.register(authPlugin);
  await app.register(queuePlugin);

  // Health check
  app.get('/health', async () => ({
    status: 'ok',
    timestamp: new Date().toISOString(),
    version: process.env.npm_package_version,
  }));

  return app;
}

// apps/api/src/plugins/database.ts
import fp from 'fastify-plugin';
import { drizzle } from 'drizzle-orm/node-postgres';
import { Pool } from 'pg';
import * as schema from '@actp/database';

export const databasePlugin = fp(async (app) => {
  const pool = new Pool({
    connectionString: process.env.DATABASE_URL,
    max: 20,
  });

  const db = drizzle(pool, { schema });
  app.decorate('db', db);

  app.addHook('onClose', async () => {
    await pool.end();
  });
});

// apps/api/src/routes/experiments/schema.ts
import { z } from 'zod';

export const CreateExperimentSchema = z.object({
  name: z.string().min(1).max(255),
  description: z.string().optional(),
  experimentType: z.enum(['ab', 'multivariate']).default('multivariate'),
  confidenceThreshold: z.number().min(0.5).max(0.9999).default(0.95),
  targetMetric: z.enum(['ctr', 'cpa', 'roas', 'conversion_rate']).default('ctr'),
  variables: z.array(z.object({
    elementType: z.string(),
    values: z.array(z.object({
      id: z.string().uuid().optional(),
      content: z.string().optional(),
      assetId: z.string().uuid().optional(),
    })).min(2, 'Each variable must have at least 2 values'),
  })).min(1, 'At least one variable is required'),
  targeting: z.object({
    geo: z.array(z.string().length(2)).optional(),
    ageRange: z.object({ min: z.number(), max: z.number() }).optional(),
    interests: z.array(z.string()).optional(),
  }).optional(),
});

export type CreateExperimentInput = z.infer<typeof CreateExperimentSchema>;
```

**Testing:**
- `health-check-responds`: GET `/health` returns 200 with `status: ok` and valid ISO timestamp
- `cors-blocks-unknown-origin`: Request from unlisted origin receives appropriate CORS rejection
- `rate-limit-enforced`: Send 101 requests in under 1 minute, verify 429 response on the 101st
- `request-id-propagated`: Make request, verify `x-request-id` header in response matches request ID in logs
- `invalid-body-rejected`: POST to experiment creation with missing required fields, verify 400 with Zod error details
- `database-connection-pool`: Verify pool opens on server start and closes cleanly on shutdown

---

## Phase 2: Authentication and Multi-Tenancy

**Goal:** Implement user authentication, organization management, and tenant-isolated data access so the platform is secure and multi-tenant from the start.

**Depends on:** Phase 1

### Task 2.1: User Authentication

**What:** Implement email/password authentication with Lucia Auth. Create signup, login, logout, and session management endpoints. Implement password hashing with Argon2, session tokens, and CSRF protection.

**Design:**

```typescript
// apps/api/src/services/auth.service.ts
import { Lucia } from 'lucia';
import { DrizzlePostgreSQLAdapter } from '@lucia-auth/adapter-drizzle';
import { Argon2id } from 'oslo/password';

export class AuthService {
  private lucia: Lucia;
  private hasher: Argon2id;

  constructor(db: Database) {
    const adapter = new DrizzlePostgreSQLAdapter(db, sessionTable, userTable);
    this.lucia = new Lucia(adapter, {
      sessionCookie: {
        attributes: {
          secure: process.env.NODE_ENV === 'production',
          sameSite: 'lax',
        },
      },
      getUserAttributes: (attributes) => ({
        email: attributes.email,
        displayName: attributes.displayName,
      }),
    });
    this.hasher = new Argon2id();
  }

  async signup(email: string, password: string, displayName: string): Promise<Session> { /* ... */ }
  async login(email: string, password: string): Promise<Session> { /* ... */ }
  async logout(sessionId: string): Promise<void> { /* ... */ }
  async validateSession(sessionId: string): Promise<{ user: User; session: Session } | null> { /* ... */ }
}

// apps/api/src/routes/auth/routes.ts
export async function authRoutes(app: FastifyInstance) {
  app.post('/auth/signup', {
    schema: {
      body: SignupSchema,
      response: { 201: SessionResponseSchema },
    },
  }, async (req, reply) => { /* ... */ });

  app.post('/auth/login', {
    schema: {
      body: LoginSchema,
      response: { 200: SessionResponseSchema },
    },
  }, async (req, reply) => { /* ... */ });

  app.post('/auth/logout', {
    preHandler: [requireAuth],
  }, async (req, reply) => { /* ... */ });
}
```

**Testing:**
- `signup-creates-user`: POST valid signup, verify 201 response, user exists in DB, password is hashed (not plaintext)
- `signup-duplicate-email-rejected`: Attempt signup with existing email, verify 409 Conflict
- `login-valid-credentials`: Login with correct credentials, verify session cookie set with correct attributes
- `login-invalid-password`: Login with wrong password, verify 401 and no session created
- `session-validates-on-protected-route`: Access protected route with valid session cookie, verify 200
- `expired-session-rejected`: Create session, manually expire it, verify protected route returns 401
- `logout-invalidates-session`: Logout, verify session cookie cleared and subsequent requests rejected
- `password-argon2-hash`: Verify stored password uses Argon2id format, not bcrypt or plaintext

### Task 2.2: Organization and Membership Management

**What:** Implement organization CRUD, member invitation, role management, and tenant isolation middleware. All data queries must be scoped to the authenticated user's organization.

**Design:**

```typescript
// apps/api/src/services/organization.service.ts
export class OrganizationService {
  constructor(private db: Database) {}

  async create(userId: string, input: CreateOrgInput): Promise<Organization> { /* ... */ }
  async getBySlug(slug: string): Promise<Organization | null> { /* ... */ }
  async addMember(orgId: string, email: string, role: OrgRole): Promise<OrgMembership> { /* ... */ }
  async updateMemberRole(orgId: string, userId: string, role: OrgRole): Promise<void> { /* ... */ }
  async removeMember(orgId: string, userId: string): Promise<void> { /* ... */ }
  async listMembers(orgId: string): Promise<OrgMembership[]> { /* ... */ }
}

// apps/api/src/plugins/tenant-isolation.ts
import fp from 'fastify-plugin';

export const tenantIsolation = fp(async (app) => {
  app.addHook('preHandler', async (request, reply) => {
    if (!request.user) return; // auth middleware handles unauthenticated
    const orgId = request.headers['x-organization-id'] as string;
    if (!orgId) {
      return reply.status(400).send({ error: 'x-organization-id header required' });
    }
    // Verify user is member of the requested organization
    const membership = await app.db.query.orgMembership.findFirst({
      where: and(
        eq(orgMembership.organizationId, orgId),
        eq(orgMembership.userId, request.user.id),
      ),
    });
    if (!membership) {
      return reply.status(403).send({ error: 'Not a member of this organization' });
    }
    request.orgId = orgId;
    request.orgRole = membership.role;
  });
});

// packages/shared/src/types/organization.ts
export type OrgRole = 'owner' | 'admin' | 'member' | 'viewer';

export interface Organization {
  id: string;
  name: string;
  slug: string;
  planTier: 'free' | 'pro' | 'enterprise';
  settings: Record<string, unknown>;
  createdAt: string;
  updatedAt: string;
}

export interface OrgMembership {
  id: string;
  organizationId: string;
  userId: string;
  role: OrgRole;
  permissions: string[];
  createdAt: string;
}
```

**Testing:**
- `create-org-sets-owner`: Create org, verify creator is added as `owner` role automatically
- `slug-uniqueness`: Attempt to create two orgs with same slug, verify constraint violation
- `tenant-isolation-blocks-cross-org`: User A in Org 1 attempts to access Org 2 experiment, verify 403
- `viewer-cannot-create-experiment`: User with `viewer` role attempts to create experiment, verify 403
- `admin-can-manage-members`: User with `admin` role adds and removes members successfully
- `owner-cannot-be-removed`: Attempt to remove last owner, verify rejection
- `missing-org-header-rejected`: Request without `x-organization-id` header, verify 400

### Task 2.3: API Key Authentication

**What:** Implement API key generation, hashing, and validation for programmatic access. API keys are scoped to an organization and carry a role. Keys are shown once on creation, stored as SHA-256 hashes.

**Design:**

```typescript
// packages/shared/src/types/api-key.ts
export interface ApiKey {
  id: string;
  organizationId: string;
  name: string;
  prefix: string;        // first 8 chars, for identification
  hashedKey: string;      // SHA-256 hash of full key
  role: OrgRole;
  lastUsedAt: string | null;
  expiresAt: string | null;
  createdBy: string;
  createdAt: string;
}

// apps/api/src/services/api-key.service.ts
export class ApiKeyService {
  async create(orgId: string, name: string, role: OrgRole, createdBy: string): Promise<{ key: string; apiKey: ApiKey }> {
    const rawKey = `actp_${crypto.randomBytes(32).toString('hex')}`;
    const prefix = rawKey.substring(0, 13); // "actp_" + 8 chars
    const hashedKey = createHash('sha256').update(rawKey).digest('hex');
    // Store hashed key; return raw key only once
    // ...
    return { key: rawKey, apiKey: record };
  }

  async validate(rawKey: string): Promise<{ orgId: string; role: OrgRole } | null> {
    const hashedKey = createHash('sha256').update(rawKey).digest('hex');
    // Lookup by hash, check expiry
    // ...
  }
}
```

**Testing:**
- `api-key-created-with-hash`: Create key, verify raw key returned, DB stores only SHA-256 hash
- `api-key-authenticates-request`: Use raw key in `Authorization: Bearer` header, verify access granted
- `expired-key-rejected`: Create key with past expiry, verify 401
- `revoked-key-rejected`: Delete/revoke key, verify subsequent requests return 401
- `api-key-scoped-to-org`: Use key from Org A to access Org B data, verify 403
- `last-used-at-updated`: Use key, verify `lastUsedAt` timestamp updates

---

## Phase 3: Creative Asset Management

**Goal:** Build the creative asset upload, storage, and element management system so experiments have creative materials to test.

**Depends on:** Phase 2

### Task 3.1: Asset Upload and Storage

**What:** Implement creative asset upload with presigned S3 URLs, file validation (type, size, dimensions), thumbnail generation, and SHA-256 checksum verification. Support image (JPEG, PNG, WebP), video (MP4, MOV), and HTML5 asset types.

**Design:**

```typescript
// apps/api/src/services/asset.service.ts
import { S3Client, PutObjectCommand, GetObjectCommand } from '@aws-sdk/client-s3';
import { getSignedUrl } from '@aws-sdk/s3-request-presigner';

export interface AssetUploadRequest {
  fileName: string;
  mimeType: string;
  fileSizeBytes: number;
}

export interface PresignedUploadResponse {
  uploadUrl: string;
  assetId: string;
  fields: Record<string, string>;
  expiresIn: number;
}

export class AssetService {
  private s3: S3Client;
  private bucket: string;

  async requestUpload(orgId: string, input: AssetUploadRequest): Promise<PresignedUploadResponse> { /* ... */ }
  async confirmUpload(assetId: string): Promise<CreativeAsset> { /* ... */ }
  async generateThumbnail(assetId: string): Promise<string> { /* ... */ }
  async getAsset(orgId: string, assetId: string): Promise<CreativeAsset> { /* ... */ }
  async listAssets(orgId: string, filters: AssetFilters): Promise<PaginatedResult<CreativeAsset>> { /* ... */ }
  async deleteAsset(orgId: string, assetId: string): Promise<void> { /* ... */ }
}

// packages/shared/src/types/creative-asset.ts
export type AssetType = 'image' | 'video' | 'text' | 'html5';

export interface CreativeAsset {
  id: string;
  organizationId: string;
  assetType: AssetType;
  name: string;
  fileUrl: string;
  thumbnailUrl: string | null;
  contentText: string | null;
  properties: AssetProperties;
  platformCompliance: Record<PlatformCode, PlatformComplianceResult>;
  tags: string[];
  createdBy: string;
  createdAt: string;
  updatedAt: string;
}

export interface AssetProperties {
  width?: number;
  height?: number;
  fileSizeBytes?: number;
  mimeType?: string;
  checksumSha256?: string;
  durationSeconds?: number;
  aspectRatio?: string;
  vastCompliant?: boolean;
  codec?: string;
  dominantColors?: string[];
}
```

**Testing:**
- `presigned-url-generated`: Request upload, verify presigned URL is valid and contains correct content-type
- `upload-confirmed-with-metadata`: Upload file via presigned URL, confirm upload, verify asset record has correct dimensions and file size
- `invalid-mime-type-rejected`: Request upload with `application/pdf`, verify 400 rejection
- `file-size-limit-enforced`: Request upload with size exceeding limit (50MB for images, 500MB for video), verify rejection
- `thumbnail-generated-for-image`: Upload JPEG, verify thumbnail URL is populated and points to resized image
- `sha256-checksum-matches`: Upload file, verify stored checksum matches actual file hash
- `asset-list-paginated`: Upload 25 assets, list with page_size=10, verify correct pagination metadata
- `asset-delete-removes-s3-object`: Delete asset, verify S3 object and DB record are both removed

### Task 3.2: Platform Compliance Checking

**What:** Validate creative assets against platform-specific requirements (IAB ad unit sizes, Meta text-to-image ratio, Google Performance Max specifications, TikTok format requirements). Store compliance results per platform in the asset's `platformCompliance` JSONB.

**Design:**

```typescript
// packages/platform-connectors/src/types.ts
export interface ComplianceRule {
  ruleId: string;
  platform: PlatformCode;
  assetType: AssetType;
  check: (asset: AssetProperties) => ComplianceCheckResult;
}

export interface ComplianceCheckResult {
  passed: boolean;
  ruleId: string;
  message: string;
  details?: Record<string, unknown>;
}

// packages/platform-connectors/src/compliance/meta-rules.ts
export const metaComplianceRules: ComplianceRule[] = [
  {
    ruleId: 'meta-image-min-width',
    platform: 'meta',
    assetType: 'image',
    check: (asset) => ({
      passed: (asset.width ?? 0) >= 600,
      ruleId: 'meta-image-min-width',
      message: asset.width && asset.width >= 600
        ? 'Image width meets Meta minimum (600px)'
        : `Image width ${asset.width}px is below Meta minimum of 600px`,
    }),
  },
  {
    ruleId: 'meta-image-max-size',
    platform: 'meta',
    assetType: 'image',
    check: (asset) => ({
      passed: (asset.fileSizeBytes ?? 0) <= 30 * 1024 * 1024,
      ruleId: 'meta-image-max-size',
      message: 'Image must be under 30MB for Meta',
    }),
  },
  {
    ruleId: 'meta-video-max-duration',
    platform: 'meta',
    assetType: 'video',
    check: (asset) => ({
      passed: (asset.durationSeconds ?? 0) <= 241,
      ruleId: 'meta-video-max-duration',
      message: 'Video must be under 241 seconds for Meta feed ads',
    }),
  },
  // ... additional rules for aspect ratios, format support, etc.
];

export function checkCompliance(asset: AssetProperties, platform: PlatformCode): ComplianceCheckResult[] {
  const rules = allRules.filter(r => r.platform === platform && r.assetType === asset.assetType);
  return rules.map(rule => rule.check(asset));
}
```

**Testing:**
- `meta-image-passes-valid`: 1200x628 JPEG under 30MB passes all Meta image checks
- `meta-image-fails-too-small`: 200x200 image fails `meta-image-min-width` check
- `google-pmax-image-ratios`: Verify Google Performance Max requires both 1.91:1 and 1:1 aspect ratios
- `tiktok-video-duration-limits`: 5-second video passes TikTok minimum; 65-second video fails maximum
- `compliance-stored-per-platform`: Upload asset, run compliance, verify `platformCompliance` JSONB contains results keyed by platform code
- `iab-file-weight-check`: Image over 150KB fails IAB initial-load weight cap for mobile display
- `compliance-rerun-on-rules-update`: Modify compliance rules, rerun check, verify results update

### Task 3.3: Creative Element Management

**What:** Implement the creative element (headline, body copy, CTA, image, video, background colour) CRUD API. Elements are reusable building blocks that compose experiment variants.

**Design:**

```typescript
// apps/api/src/routes/assets/elements.ts
export async function elementRoutes(app: FastifyInstance) {
  // Create element
  app.post('/elements', {
    schema: { body: CreateElementSchema },
    preHandler: [requireAuth, requireRole('member')],
  }, async (req, reply) => { /* ... */ });

  // List elements with filtering
  app.get('/elements', {
    schema: { querystring: ListElementsQuerySchema },
    preHandler: [requireAuth],
  }, async (req, reply) => { /* ... */ });

  // Bulk create elements (for multivariate setup)
  app.post('/elements/bulk', {
    schema: { body: BulkCreateElementSchema },
    preHandler: [requireAuth, requireRole('member')],
  }, async (req, reply) => { /* ... */ });
}

// packages/shared/src/types/creative-element.ts
export type ElementType = 'headline' | 'body_copy' | 'cta' | 'image' | 'video' | 'background_color' | 'font';

export interface CreativeElement {
  id: string;
  organizationId: string;
  elementType: ElementType;
  name: string;
  contentText: string | null;
  assetId: string | null;
  metadata: Record<string, unknown>;
  createdBy: string;
  createdAt: string;
  updatedAt: string;
}
```

**Testing:**
- `create-text-element`: Create headline element, verify stored with correct `elementType` and `contentText`
- `create-media-element`: Create image element referencing existing asset, verify `assetId` linkage
- `bulk-create-elements`: Create 5 headline variations in one request, verify all 5 created with correct org scope
- `list-elements-filter-by-type`: List only `headline` elements, verify no `image` elements returned
- `element-references-valid-asset`: Create element with non-existent assetId, verify 404 or foreign key error
- `element-tenant-isolation`: Org A element not visible to Org B queries

---

## Phase 4: Experiment Engine

**Goal:** Build the core experiment creation, variant generation, and lifecycle management system -- the central product capability.

**Depends on:** Phase 3

### Task 4.1: Experiment CRUD and Variant Generation

**What:** Implement experiment creation, multivariate variant generation (all combinations of element values), experiment lifecycle state machine (draft -> running -> paused -> completed/cancelled), and variant management.

**Design:**

```typescript
// apps/api/src/services/experiment.service.ts
export class ExperimentService {
  /**
   * Generate all multivariate combinations from experiment variables.
   * For N variables with [v1, v2, ...vN] values each,
   * generates v1 * v2 * ... * vN variants.
   */
  generateVariants(variables: ExperimentVariable[]): VariantComposition[] {
    const combinations: VariantComposition[] = [];
    const counts = variables.map(v => v.values.length);
    const totalCombinations = counts.reduce((a, b) => a * b, 1);

    for (let i = 0; i < totalCombinations; i++) {
      const composition: Record<string, ElementValue> = {};
      let remainder = i;
      for (let j = variables.length - 1; j >= 0; j--) {
        const valueIndex = remainder % counts[j];
        remainder = Math.floor(remainder / counts[j]);
        composition[variables[j].elementType] = variables[j].values[valueIndex];
      }
      combinations.push(composition);
    }
    return combinations;
  }

  async create(orgId: string, input: CreateExperimentInput): Promise<Experiment> {
    return this.db.transaction(async (tx) => {
      // 1. Create experiment record
      const [exp] = await tx.insert(experiment).values({ ... }).returning();
      // 2. Generate all variant combinations
      const compositions = this.generateVariants(input.variables);
      // 3. Create variant records with auto-generated codes
      const variants = compositions.map((comp, idx) => ({
        experimentId: exp.id,
        variantCode: this.generateVariantCode(idx, compositions.length),
        isControl: idx === 0,
        composition: comp,
        status: 'active',
      }));
      await tx.insert(experimentVariant).values(variants);
      return exp;
    });
  }

  async transition(experimentId: string, action: ExperimentAction): Promise<Experiment> {
    // State machine: validate transition is legal
    const validTransitions: Record<ExperimentStatus, ExperimentAction[]> = {
      draft: ['start'],
      running: ['pause', 'complete', 'cancel'],
      paused: ['resume', 'cancel'],
      completed: [],
      cancelled: [],
    };
    // ...
  }
}

// packages/shared/src/types/variant.ts
export interface VariantComposition {
  [elementType: string]: {
    id: string;
    content?: string;
    assetId?: string;
    assetUrl?: string;
  };
}

export interface ExperimentVariant {
  id: string;
  experimentId: string;
  variantCode: string;
  isControl: boolean;
  status: 'active' | 'paused' | 'stopped';
  composition: VariantComposition;
  deployments: Record<PlatformCode, DeploymentState>;
  predictedScore: number | null;
  createdAt: string;
  updatedAt: string;
}

export interface DeploymentState {
  adId: string;
  campaignId: string;
  adsetId?: string;
  status: 'pending' | 'active' | 'paused' | 'error';
  deployedAt: string;
  errorMessage?: string;
}
```

**Testing:**
- `multivariate-generates-all-combinations`: 2 headlines x 3 images x 2 CTAs = 12 variants generated
- `first-variant-is-control`: Verify variant at index 0 has `isControl: true`
- `variant-codes-sequential`: Verify variant codes follow pattern (A, B, C... or h0-i0-c0, h0-i0-c1...)
- `experiment-state-machine-valid`: draft->start->pause->resume->complete all succeed
- `experiment-state-machine-invalid`: Attempt draft->complete, verify rejection; attempt completed->start, verify rejection
- `experiment-max-variants-limit`: Test with variables producing >1000 variants, verify limit enforcement
- `transaction-rollback-on-variant-error`: Corrupt variant data mid-creation, verify experiment not partially created
- `experiment-composition-stored-as-jsonb`: Verify variant composition JSONB matches expected structure

### Task 4.2: Experiment Listing and Filtering

**What:** Implement experiment listing with filters (status, date range, target metric), sorting, pagination, and summary statistics (variant count, total spend, current leader).

**Design:**

```typescript
// apps/api/src/routes/experiments/list.ts
export const ListExperimentsQuerySchema = z.object({
  status: z.enum(['draft', 'running', 'paused', 'completed', 'cancelled']).optional(),
  targetMetric: z.enum(['ctr', 'cpa', 'roas', 'conversion_rate']).optional(),
  createdAfter: z.string().datetime().optional(),
  createdBefore: z.string().datetime().optional(),
  search: z.string().max(255).optional(),
  sortBy: z.enum(['created_at', 'name', 'status', 'updated_at']).default('created_at'),
  sortOrder: z.enum(['asc', 'desc']).default('desc'),
  page: z.coerce.number().int().min(1).default(1),
  pageSize: z.coerce.number().int().min(1).max(100).default(20),
});

export interface ExperimentListItem {
  id: string;
  name: string;
  status: ExperimentStatus;
  experimentType: ExperimentType;
  targetMetric: TargetMetric;
  variantCount: number;
  totalSpendCents: number;
  totalImpressions: number;
  currentLeader: { variantCode: string; metricValue: number } | null;
  createdAt: string;
  updatedAt: string;
}
```

**Testing:**
- `list-filters-by-status`: Create experiments in different statuses, filter by `running`, verify only running experiments returned
- `list-search-by-name`: Search for partial experiment name, verify matching results
- `list-pagination-correct`: Create 25 experiments, request page 2 with pageSize 10, verify items 11-20 returned with correct total count
- `list-sort-by-date`: Verify default sort is `created_at desc` (newest first)
- `list-includes-summary-stats`: Verify each list item includes `variantCount` and `totalSpendCents`
- `list-tenant-isolated`: User in Org A sees zero experiments from Org B

---

## Phase 5: Ad Platform Integration

**Goal:** Connect to Meta, Google, and TikTok ad platform APIs for deploying creative variants, syncing campaign status, and ingesting performance metrics.

**Depends on:** Phase 4

### Task 5.1: Platform Connector Interface and OAuth

**What:** Define the abstract platform connector interface that all ad platform integrations implement. Build the OAuth 2.0 connection flow for Meta, Google, and TikTok, including token storage (encrypted), refresh, and expiry monitoring.

**Design:**

```typescript
// packages/platform-connectors/src/types.ts
export interface PlatformConnector {
  readonly platformCode: PlatformCode;

  // OAuth lifecycle
  getAuthorizationUrl(state: string, scopes: string[]): string;
  exchangeCodeForTokens(code: string): Promise<OAuthTokens>;
  refreshAccessToken(refreshToken: string): Promise<OAuthTokens>;

  // Campaign operations
  createCampaign(connection: PlatformConnection, config: CampaignConfig): Promise<ExternalCampaign>;
  createAdSet(connection: PlatformConnection, campaignId: string, config: AdSetConfig): Promise<ExternalAdSet>;
  createAd(connection: PlatformConnection, adSetId: string, variant: ExperimentVariant): Promise<ExternalAd>;
  pauseAd(connection: PlatformConnection, externalAdId: string): Promise<void>;
  resumeAd(connection: PlatformConnection, externalAdId: string): Promise<void>;

  // Metrics
  fetchMetrics(connection: PlatformConnection, adIds: string[], dateRange: DateRange): Promise<PlatformMetrics[]>;

  // Asset upload
  uploadCreativeAsset(connection: PlatformConnection, asset: CreativeAsset): Promise<ExternalAssetId>;
}

export interface OAuthTokens {
  accessToken: string;
  refreshToken: string;
  expiresAt: Date;
  scopes: string[];
}

export interface PlatformMetrics {
  externalAdId: string;
  date: string;
  impressions: number;
  clicks: number;
  conversions: number;
  spendCents: number;
  revenueCents: number;
  platformSpecific: Record<string, unknown>;
}

// packages/platform-connectors/src/meta/meta-connector.ts
export class MetaConnector implements PlatformConnector {
  readonly platformCode = 'meta' as const;
  private graphApiVersion = 'v21.0';
  private baseUrl = 'https://graph.facebook.com';

  getAuthorizationUrl(state: string, scopes: string[]): string {
    const params = new URLSearchParams({
      client_id: process.env.META_APP_ID!,
      redirect_uri: `${process.env.API_URL}/platforms/meta/callback`,
      state,
      scope: scopes.join(','),
      response_type: 'code',
    });
    return `https://www.facebook.com/${this.graphApiVersion}/dialog/oauth?${params}`;
  }

  async exchangeCodeForTokens(code: string): Promise<OAuthTokens> { /* ... */ }
  async refreshAccessToken(refreshToken: string): Promise<OAuthTokens> { /* ... */ }
  // ... other methods
}
```

**Testing:**
- `meta-oauth-url-valid`: Verify generated Meta auth URL contains correct client_id, redirect_uri, and scopes
- `google-oauth-url-valid`: Verify Google auth URL uses accounts.google.com and includes ads scope
- `tiktok-oauth-url-valid`: Verify TikTok auth URL uses business-api endpoint
- `token-exchange-success`: Mock Meta API, exchange code for tokens, verify tokens stored encrypted
- `token-refresh-on-expiry`: Create connection with expired token, trigger refresh, verify new token stored
- `token-refresh-failure-marks-expired`: Mock refresh failure (revoked), verify connection status set to `expired`
- `encrypted-token-not-readable-in-db`: Query DB directly, verify `credentials` JSONB tokens are encrypted

### Task 5.2: Variant Deployment to Ad Platforms

**What:** Implement the deployment pipeline that takes experiment variants, creates corresponding ad objects on the target platform(s), and tracks deployment status. Handle creative asset upload, campaign/adset/ad creation, and error recovery.

**Design:**

```typescript
// apps/api/src/services/deployment.service.ts
export class DeploymentService {
  constructor(
    private db: Database,
    private connectors: Map<PlatformCode, PlatformConnector>,
    private queue: Queue,
  ) {}

  async deployExperiment(experimentId: string, platforms: PlatformCode[]): Promise<DeploymentResult> {
    const experiment = await this.getExperimentWithVariants(experimentId);
    const connections = await this.getActiveConnections(experiment.organizationId, platforms);

    const deploymentJobs = [];
    for (const variant of experiment.variants) {
      for (const connection of connections) {
        deploymentJobs.push(
          this.queue.add('deploy-variant', {
            variantId: variant.id,
            connectionId: connection.id,
            experimentId,
          })
        );
      }
    }
    return { jobCount: deploymentJobs.length, status: 'queued' };
  }
}

// apps/api/src/workers/platform-sync.worker.ts
export class PlatformSyncWorker {
  async processDeployVariant(job: Job<DeployVariantPayload>): Promise<void> {
    const { variantId, connectionId } = job.data;
    const connector = this.getConnector(connection.platformCode);

    try {
      // 1. Upload any creative assets not yet on platform
      // 2. Create campaign (if not exists for this experiment)
      // 3. Create ad set (if not exists)
      // 4. Create ad with variant composition
      const externalAd = await connector.createAd(connection, adSetId, variant);

      // 5. Update variant deployment state
      await this.updateDeploymentState(variantId, connection.platformCode, {
        adId: externalAd.id,
        campaignId: externalAd.campaignId,
        status: 'active',
        deployedAt: new Date().toISOString(),
      });
    } catch (error) {
      await this.updateDeploymentState(variantId, connection.platformCode, {
        status: 'error',
        errorMessage: error.message,
      });
      throw error; // BullMQ will retry
    }
  }
}
```

**Testing:**
- `deploy-creates-jobs-per-variant-per-platform`: 12 variants x 2 platforms = 24 deployment jobs queued
- `deployment-creates-campaign-on-platform`: Mock Meta API, verify campaign creation request with correct parameters
- `deployment-updates-variant-state`: After successful deployment, verify variant `deployments.meta.status` is `active`
- `deployment-error-marks-variant-error`: Mock platform API failure, verify variant deployment status set to `error`
- `deployment-retries-on-failure`: Verify BullMQ retries failed deployment jobs up to 3 times
- `deployment-idempotent`: Run deployment twice for same variant+platform, verify no duplicate ads created
- `deployment-uploads-assets-first`: Verify creative assets are uploaded to platform before ad creation

### Task 5.3: Metric Ingestion Pipeline

**What:** Build the scheduled metric ingestion worker that pulls daily performance data from connected ad platforms, normalises it to the platform-agnostic metric_snapshot schema, and stores it. Handle platform API rate limits, pagination, and data restatements.

**Design:**

```typescript
// apps/api/src/workers/metric-ingestion.worker.ts
export class MetricIngestionWorker {
  /**
   * Runs on schedule (e.g., every 6 hours).
   * For each active experiment with deployed variants:
   * 1. Fetch metrics from each platform for the last 3 days (handles restatements)
   * 2. Normalise to platform-agnostic schema
   * 3. Upsert into metric_snapshot (UPSERT on unique constraint)
   */
  async ingestMetrics(experimentId: string): Promise<IngestionResult> {
    const deployments = await this.getActiveDeployments(experimentId);
    const results: IngestionResult = { inserted: 0, updated: 0, errors: [] };

    for (const [platformCode, deployedVariants] of groupByPlatform(deployments)) {
      const connector = this.getConnector(platformCode);
      const connection = await this.getConnection(deployedVariants[0].connectionId);

      const externalAdIds = deployedVariants.map(d => d.externalAdId);
      const dateRange = { start: subDays(new Date(), 3), end: new Date() };

      try {
        const platformMetrics = await connector.fetchMetrics(connection, externalAdIds, dateRange);
        for (const metric of platformMetrics) {
          const snapshot = this.normaliseMetrics(metric, platformCode);
          await this.upsertMetricSnapshot(snapshot);
          results.inserted++;
        }
      } catch (error) {
        results.errors.push({ platformCode, error: error.message });
      }
    }
    return results;
  }

  private normaliseMetrics(raw: PlatformMetrics, platform: PlatformCode): MetricSnapshotInsert {
    return {
      variantId: this.resolveVariantId(raw.externalAdId),
      platformCode: platform,
      snapshotDate: raw.date,
      impressions: raw.impressions,
      clicks: raw.clicks,
      conversions: raw.conversions,
      spendCents: raw.spendCents,
      revenueCents: raw.revenueCents,
      metrics: raw.platformSpecific,   // Platform-specific metrics go to JSONB
      segmentBreakdowns: raw.segmentBreakdowns ?? null,
    };
  }
}
```

**Testing:**
- `ingest-creates-snapshots`: Mock Meta API returning 3 days of metrics for 5 ads, verify 15 metric_snapshot rows created
- `ingest-upserts-on-duplicate`: Ingest same date twice, verify row count unchanged (UPSERT, not duplicate)
- `ingest-handles-restatement`: Ingest day 1 with 100 clicks, re-ingest with 105 clicks, verify updated value
- `ingest-normalises-spend-to-cents`: Platform returns spend as $12.50 (float), verify stored as 1250 (cents)
- `ingest-stores-platform-specific-in-jsonb`: Meta thumb_stop_rate stored in `metrics` JSONB, not as a column
- `ingest-rate-limit-backoff`: Mock 429 from platform API, verify exponential backoff and retry
- `ingest-handles-pagination`: Mock paginated response (3 pages), verify all pages consumed
- `ingest-scheduled-every-6-hours`: Verify BullMQ repeatable job configured with 6-hour interval

---

## Phase 6: Statistical Analysis Engine

**Goal:** Build the statistical testing engine that calculates significance, identifies winners, and prevents premature optimisation.

**Depends on:** Phase 5

### Task 6.1: Statistical Testing Library

**What:** Implement the core statistical functions: z-test for proportions (CTR, conversion rate), t-test for means (CPA, ROAS), chi-squared test for independence, confidence interval calculation, and minimum sample size estimation. All functions follow the industry-standard 95% confidence default.

**Design:**

```typescript
// packages/stats/src/z-test.ts
export interface ProportionTestResult {
  zScore: number;
  pValue: number;
  confidenceInterval: { lower: number; upper: number };
  isSignificant: boolean;
  lift: number;                // relative lift vs control
  requiredSampleSize: number;  // samples needed for significance at current effect size
}

/**
 * Two-proportion z-test for comparing conversion/click rates.
 * Used for CTR and conversion_rate metrics.
 */
export function proportionZTest(
  controlSuccesses: number,
  controlTrials: number,
  variantSuccesses: number,
  variantTrials: number,
  confidenceLevel: number = 0.95,
): ProportionTestResult {
  const p1 = controlSuccesses / controlTrials;
  const p2 = variantSuccesses / variantTrials;
  const pPooled = (controlSuccesses + variantSuccesses) / (controlTrials + variantTrials);
  const se = Math.sqrt(pPooled * (1 - pPooled) * (1 / controlTrials + 1 / variantTrials));
  const zScore = (p2 - p1) / se;
  const pValue = 2 * (1 - normalCDF(Math.abs(zScore)));
  const alpha = 1 - confidenceLevel;
  const zCritical = normalQuantile(1 - alpha / 2);
  const marginOfError = zCritical * Math.sqrt(p2 * (1 - p2) / variantTrials);

  return {
    zScore,
    pValue,
    confidenceInterval: { lower: p2 - marginOfError, upper: p2 + marginOfError },
    isSignificant: pValue < alpha,
    lift: (p2 - p1) / p1,
    requiredSampleSize: estimateSampleSize(p1, p2, confidenceLevel, 0.80),
  };
}

// packages/stats/src/sample-size.ts
/**
 * Estimate minimum sample size per variant for a given effect size,
 * confidence level, and statistical power.
 */
export function estimateSampleSize(
  baselineRate: number,
  expectedRate: number,
  confidenceLevel: number = 0.95,
  power: number = 0.80,
): number {
  const alpha = 1 - confidenceLevel;
  const zAlpha = normalQuantile(1 - alpha / 2);
  const zBeta = normalQuantile(power);
  const delta = Math.abs(expectedRate - baselineRate);
  const pAvg = (baselineRate + expectedRate) / 2;
  const n = Math.ceil(
    (Math.pow(zAlpha + zBeta, 2) * 2 * pAvg * (1 - pAvg)) / Math.pow(delta, 2)
  );
  return n;
}

// packages/stats/src/t-test.ts
export interface MeanTestResult {
  tStatistic: number;
  pValue: number;
  confidenceInterval: { lower: number; upper: number };
  isSignificant: boolean;
  lift: number;
  degreesOfFreedom: number;
}

/**
 * Welch's t-test for comparing means (CPA, ROAS).
 * Does not assume equal variances.
 */
export function welchTTest(
  controlValues: number[],
  variantValues: number[],
  confidenceLevel: number = 0.95,
): MeanTestResult { /* ... */ }
```

**Testing:**
- `z-test-known-values`: Control CTR 2.0% (n=50,000), variant CTR 2.3% (n=48,000), verify p-value < 0.05 and isSignificant=true
- `z-test-insufficient-data`: Control CTR 2.0% (n=100), variant CTR 2.5% (n=100), verify isSignificant=false
- `z-test-no-difference`: Both groups CTR 2.0% with large n, verify p-value > 0.5 and isSignificant=false
- `t-test-significant-cpa-difference`: Control CPA $14.50, variant CPA $12.50 with sufficient samples, verify significance
- `sample-size-estimation-reasonable`: Baseline 2% CTR, 10% relative lift, verify estimated n ~ 15,000--20,000 per group
- `confidence-interval-contains-true-value`: Generate synthetic data with known rate, verify CI contains true rate in 95% of trials
- `custom-confidence-threshold`: Run test with 99% confidence, verify higher bar for significance
- `lift-calculation-correct`: Control 2.0%, variant 2.4%, verify lift = 0.20 (20%)

### Task 6.2: Experiment Analysis Worker

**What:** Build the background worker that periodically (after each metric ingestion) computes statistical results for all running experiments. Identifies winners, calculates lift, and stores results in `experiment_result`. Auto-completes experiments when significance is reached and minimum runtime has elapsed.

**Design:**

```typescript
// apps/api/src/workers/statistical-analysis.worker.ts
export class StatisticalAnalysisWorker {
  async analyseExperiment(experimentId: string): Promise<ExperimentAnalysisResult> {
    const experiment = await this.getExperimentWithMetrics(experimentId);
    const control = experiment.variants.find(v => v.isControl);
    if (!control) throw new Error('No control variant found');

    const controlMetrics = await this.aggregateMetrics(control.id);
    const variantResults: VariantAnalysisResult[] = [];

    for (const variant of experiment.variants.filter(v => !v.isControl)) {
      const variantMetrics = await this.aggregateMetrics(variant.id);
      const result = this.compareVariantToControl(
        controlMetrics,
        variantMetrics,
        experiment.targetMetric,
        parseFloat(experiment.confidenceThreshold),
      );
      variantResults.push({
        variantId: variant.id,
        variantCode: variant.variantCode,
        ...result,
      });
    }

    // Store results
    await this.storeResults(experimentId, variantResults);

    // Check for auto-completion
    const winner = variantResults.find(r => r.isSignificant && r.lift > 0);
    if (winner && this.hasMetMinimumRuntime(experiment)) {
      await this.autoCompleteExperiment(experimentId, winner.variantId);
    }

    return { experimentId, variantResults, status: winner ? 'significant' : 'running' };
  }

  private compareVariantToControl(
    control: AggregatedMetrics,
    variant: AggregatedMetrics,
    targetMetric: TargetMetric,
    confidenceThreshold: number,
  ): StatisticalResult {
    switch (targetMetric) {
      case 'ctr':
      case 'conversion_rate':
        return proportionZTest(
          control.clicks, control.impressions,
          variant.clicks, variant.impressions,
          confidenceThreshold,
        );
      case 'cpa':
      case 'roas':
        return welchTTest(control.values, variant.values, confidenceThreshold);
    }
  }
}
```

**Testing:**
- `analysis-computes-for-all-variants`: Experiment with 4 variants, verify results computed for all 3 non-control variants
- `analysis-stores-result-record`: After analysis, verify `experiment_result` row created with correct JSONB structure
- `analysis-identifies-winner`: Inject metrics where variant B clearly wins, verify `is_winner: true` on correct variant
- `analysis-no-premature-winner`: Inject insufficient data, verify no variant marked as winner
- `auto-complete-on-significance`: Inject significant result with minimum runtime elapsed, verify experiment status changes to `completed`
- `no-auto-complete-before-min-runtime`: Inject significant result before minimum runtime, verify experiment stays `running`
- `analysis-triggered-after-ingestion`: Verify analysis worker runs after metric ingestion job completes (BullMQ flow)
- `analysis-handles-zero-impressions`: Variant with 0 impressions does not cause division-by-zero

---

## Phase 7: Analytics Dashboard (Frontend)

**Goal:** Build the React/Next.js frontend with experiment management UI, real-time performance dashboards, and creative element attribution views.

**Depends on:** Phase 6

### Task 7.1: Dashboard Layout and Navigation

**What:** Set up the Next.js App Router with authenticated layout, sidebar navigation, organization switcher, and responsive design using shadcn/ui components. Implement client-side auth state management and protected route handling.

**Design:**

```typescript
// apps/web/app/(dashboard)/layout.tsx
import { Sidebar } from '@/components/layout/sidebar';
import { OrgSwitcher } from '@/components/layout/org-switcher';

export default async function DashboardLayout({ children }: { children: React.ReactNode }) {
  const session = await getServerSession();
  if (!session) redirect('/login');

  return (
    <div className="flex h-screen">
      <Sidebar>
        <OrgSwitcher currentOrg={session.organization} />
        <NavItem href="/experiments" icon={FlaskConical} label="Experiments" />
        <NavItem href="/analytics" icon={BarChart3} label="Analytics" />
        <NavItem href="/assets" icon={Image} label="Creative Assets" />
        <NavItem href="/connections" icon={Plug} label="Connections" />
        <NavItem href="/settings" icon={Settings} label="Settings" />
      </Sidebar>
      <main className="flex-1 overflow-y-auto p-6">
        {children}
      </main>
    </div>
  );
}

// apps/web/components/layout/sidebar.tsx
export interface NavItemProps {
  href: string;
  icon: LucideIcon;
  label: string;
  badge?: number;
}
```

**Testing:**
- `authenticated-user-sees-dashboard`: Login, verify sidebar with all nav items renders
- `unauthenticated-redirect-to-login`: Access `/experiments` without session, verify redirect to `/login`
- `org-switcher-shows-memberships`: User in 2 orgs, verify both appear in switcher dropdown
- `active-nav-item-highlighted`: Navigate to `/experiments`, verify Experiments nav item has active state
- `responsive-sidebar-collapses`: At mobile breakpoint, verify sidebar collapses to hamburger menu
- `org-switch-reloads-data`: Switch org, verify experiment list refreshes with new org's data

### Task 7.2: Experiment Management UI

**What:** Build the experiment list view, experiment creation wizard (multi-step form for defining variables, selecting elements, configuring targeting), experiment detail view with variant grid, and experiment lifecycle controls (start, pause, complete, cancel).

**Design:**

```typescript
// apps/web/app/(dashboard)/experiments/new/page.tsx
// Multi-step wizard: 1) Basics, 2) Variables, 3) Targeting, 4) Review & Create

// apps/web/components/experiments/experiment-wizard.tsx
export interface WizardStep {
  id: string;
  title: string;
  component: React.ComponentType<WizardStepProps>;
  validation: z.ZodSchema;
}

export const experimentWizardSteps: WizardStep[] = [
  { id: 'basics', title: 'Experiment Basics', component: BasicsStep, validation: BasicsSchema },
  { id: 'variables', title: 'Creative Variables', component: VariablesStep, validation: VariablesSchema },
  { id: 'targeting', title: 'Targeting & Budget', component: TargetingStep, validation: TargetingSchema },
  { id: 'review', title: 'Review & Create', component: ReviewStep, validation: z.object({}) },
];

// apps/web/components/experiments/variant-grid.tsx
export interface VariantGridProps {
  variants: ExperimentVariant[];
  metrics: MetricSnapshot[];
  targetMetric: TargetMetric;
  confidenceThreshold: number;
}

// Displays a grid of variant cards showing:
// - Variant code and composition preview (thumbnail, headline, CTA)
// - Key metrics (impressions, clicks, CTR, CPA, ROAS)
// - Statistical significance badge (not yet / trending / significant / winner)
// - Deployment status per platform
```

**Testing:**
- `wizard-validates-each-step`: Attempt to advance past step 1 without name, verify validation error shown
- `wizard-generates-variant-preview`: Configure 2 headlines x 2 images, verify step 4 shows "4 variants will be created"
- `wizard-creates-experiment`: Complete all steps and submit, verify experiment created via API
- `experiment-list-shows-status-badges`: Verify status badges render with correct colours (draft=grey, running=green, paused=yellow)
- `variant-grid-shows-metrics`: Experiment with metrics, verify CTR and spend display correctly in grid
- `lifecycle-buttons-match-state`: Running experiment shows Pause and Complete buttons; Completed experiment shows no action buttons
- `variant-winner-highlighted`: Variant marked as winner has visual distinction (gold border, trophy icon)

### Task 7.3: Performance Analytics Views

**What:** Build the analytics dashboard with time-series charts (daily metrics over experiment duration), cross-platform comparison views, element-level attribution tables, and audience segment performance breakdowns. Use Recharts for charting.

**Design:**

```typescript
// apps/web/components/analytics/metrics-chart.tsx
import { LineChart, Line, XAxis, YAxis, CartesianGrid, Tooltip, Legend, ResponsiveContainer } from 'recharts';

export interface MetricsChartProps {
  data: DailyMetricPoint[];
  variants: ExperimentVariant[];
  metric: TargetMetric;
}

export interface DailyMetricPoint {
  date: string;
  [variantCode: string]: number | string; // variantCode -> metric value
}

// apps/web/components/analytics/element-attribution-table.tsx
export interface ElementAttributionRow {
  elementId: string;
  elementType: ElementType;
  name: string;
  content: string;
  experimentCount: number;
  avgCtr: number;
  avgCpaCents: number;
  avgRoas: number;
  totalImpressions: number;
}

// apps/web/app/(dashboard)/analytics/page.tsx
// Dashboard sections:
// 1. Active Experiments Summary (cards with key metrics)
// 2. Performance Trend Chart (line chart, metric selector)
// 3. Cross-Platform Comparison (grouped bar chart by platform)
// 4. Top-Performing Elements (sortable table by element type)
// 5. Audience Segment Insights (heatmap or matrix view)
```

**Testing:**
- `time-series-chart-renders`: Provide 14 days of data for 3 variants, verify chart renders with 3 lines
- `metric-selector-updates-chart`: Switch from CTR to ROAS, verify y-axis and line values update
- `cross-platform-bar-chart`: Experiment on Meta + Google, verify grouped bars for each platform
- `element-attribution-table-sorts`: Click CTR column header, verify table sorts by CTR descending
- `empty-state-shows-message`: No experiments yet, verify "Create your first experiment" prompt
- `chart-handles-missing-data`: One variant has no data for day 3, verify chart handles gap gracefully
- `audience-segment-breakdown-renders`: Verify age/gender/device breakdown tables populate correctly

---

## Phase 8: AI Creative Generation

**Goal:** Integrate generative AI to produce creative variants from briefs, predict creative performance, and enable automated iteration loops.

**Depends on:** Phase 4

### Task 8.1: Text Creative Generation

**What:** Build the text creative generation service that produces headline, body copy, and CTA variations from a brand brief using LLM APIs. Include brand voice guidelines, character limits per platform, and diversity controls to ensure generated variations are meaningfully different.

**Design:**

```typescript
// packages/ai/src/text-generation.ts
export interface TextGenerationRequest {
  briefPrompt: string;
  elementType: 'headline' | 'body_copy' | 'cta';
  count: number;
  brandGuidelines: BrandGuidelines;
  targetPlatforms: PlatformCode[];
  constraints: TextConstraints;
}

export interface BrandGuidelines {
  tone: string[];             // e.g., ["friendly", "urgent", "professional"]
  avoidWords: string[];       // brand blacklist
  mandatoryElements: string[]; // e.g., ["brand name", "discount percentage"]
  exampleCopy: string[];      // reference examples
}

export interface TextConstraints {
  maxLength: number;          // platform-specific character limit
  minLength: number;
  language: string;
  includeEmoji: boolean;
}

export interface GeneratedText {
  content: string;
  rationale: string;          // Why this variant was generated
  diversityScore: number;     // 0-1, how different from other variants
  platformEligibility: Record<PlatformCode, boolean>;
}

export class TextGenerationService {
  async generate(request: TextGenerationRequest): Promise<GeneratedText[]> {
    const systemPrompt = this.buildSystemPrompt(request.brandGuidelines);
    const userPrompt = this.buildUserPrompt(request);

    const response = await this.client.chat.completions.create({
      model: 'gpt-4o',
      messages: [
        { role: 'system', content: systemPrompt },
        { role: 'user', content: userPrompt },
      ],
      response_format: { type: 'json_object' },
      temperature: 0.9, // High for creative diversity
    });

    const variants = this.parseResponse(response);
    return this.ensureDiversity(variants, request.count);
  }

  private ensureDiversity(variants: GeneratedText[], targetCount: number): GeneratedText[] {
    // Calculate pairwise similarity scores
    // Remove variants too similar to existing ones
    // Re-generate if insufficient diversity
    // ...
  }
}
```

**Testing:**
- `generates-requested-count`: Request 5 headline variants, verify exactly 5 returned
- `respects-max-length`: Set max length to 40 chars, verify all generated headlines <= 40 chars
- `brand-tone-reflected`: Set tone to "urgent", verify generated copy contains urgency-related language
- `avoid-words-excluded`: Add "cheap" to avoidWords, verify no generated variant contains "cheap"
- `diversity-score-above-threshold`: Verify pairwise diversity scores > 0.3 for all generated variants
- `platform-eligibility-checked`: Verify each variant flagged for Meta/Google eligibility based on length constraints
- `rationale-provided`: Verify each generated variant includes a non-empty rationale string
- `handles-api-rate-limit`: Mock OpenAI 429 response, verify retry with backoff

### Task 8.2: Predictive Creative Scoring

**What:** Build a scoring model that estimates a creative variant's likely performance before it is launched, based on patterns learned from historical test data. Uses embeddings of creative elements and historical metric outcomes.

**Design:**

```typescript
// packages/ai/src/predictive-scoring.ts
export interface ScoringInput {
  composition: VariantComposition;
  targetMetric: TargetMetric;
  targetPlatform: PlatformCode;
  audienceContext: AudienceContext;
}

export interface PredictedScore {
  score: number;            // 0-1, predicted relative performance
  confidence: number;       // 0-1, model confidence in prediction
  factors: ScoringFactor[]; // what drove the prediction
  historicalComparison: {
    percentile: number;     // where this variant ranks vs historical data
    similarVariants: number; // how many similar variants the model has seen
  };
}

export interface ScoringFactor {
  elementType: string;
  impact: number;           // -1 to 1, positive = positive impact
  explanation: string;
}

export class PredictiveScoringService {
  async scoreVariant(input: ScoringInput): Promise<PredictedScore> {
    // 1. Generate embeddings for each element in the composition
    const embeddings = await this.generateEmbeddings(input.composition);

    // 2. Find similar historical variants via cosine similarity
    const similarVariants = await this.findSimilarVariants(embeddings, input.targetPlatform);

    // 3. Compute predicted score from similar variants' actual performance
    const score = this.computeWeightedScore(similarVariants, input.targetMetric);

    // 4. Identify scoring factors (which elements contribute positively/negatively)
    const factors = this.attributeFactors(input.composition, similarVariants);

    return { score, confidence: this.computeConfidence(similarVariants), factors, historicalComparison: { ... } };
  }

  async scoreBatch(variants: ScoringInput[]): Promise<PredictedScore[]> {
    return Promise.all(variants.map(v => this.scoreVariant(v)));
  }
}
```

**Testing:**
- `score-returns-valid-range`: Verify predicted score is between 0 and 1
- `confidence-low-with-no-history`: New org with no historical data, verify confidence < 0.3
- `confidence-high-with-history`: Org with 50+ completed experiments, verify confidence > 0.7
- `scoring-factors-sum-coherent`: Verify factors impact values are consistent with overall score direction
- `similar-variants-found`: Verify `historicalComparison.similarVariants` > 0 when history exists
- `batch-scoring-performance`: Score 100 variants in batch, verify completion under 10 seconds
- `score-consistency`: Score same variant twice, verify scores are identical (deterministic with same embeddings)

### Task 8.3: Generation Brief and Workflow

**What:** Implement the generation brief submission API, the generation worker that produces creative elements from briefs, and the workflow that links generated elements to experiments. Support both standalone generation (asset library) and experiment-linked generation (auto-create variants).

**Design:**

```typescript
// apps/api/src/routes/generation/routes.ts
export async function generationRoutes(app: FastifyInstance) {
  app.post('/generation/briefs', {
    schema: { body: CreateBriefSchema },
    preHandler: [requireAuth, requireRole('member')],
  }, async (req, reply) => {
    const brief = await app.generationService.submitBrief(req.orgId, req.body);
    // Queues AI generation job
    return reply.status(202).send(brief);
  });

  app.get('/generation/briefs/:briefId', {
    preHandler: [requireAuth],
  }, async (req, reply) => {
    // Returns brief with generated assets (populated when generation completes)
    return app.generationService.getBrief(req.orgId, req.params.briefId);
  });
}

// apps/api/src/workers/ai-generation.worker.ts
export class AiGenerationWorker {
  async processBrief(job: Job<GenerationJob>): Promise<void> {
    const brief = await this.getBrief(job.data.briefId);

    // Generate text elements
    const textElements = await this.textGen.generate({
      briefPrompt: brief.brief.prompt,
      elementType: 'headline',
      count: brief.brief.constraints?.headlineCount ?? 5,
      brandGuidelines: brief.brief.brandGuidelines,
      targetPlatforms: brief.brief.targetPlatforms,
      constraints: { maxLength: 40, minLength: 5, language: 'en', includeEmoji: false },
    });

    // Create creative elements from generated text
    const elements = await this.createElements(brief.organizationId, textElements);

    // Score each generated element
    const scores = await this.scoring.scoreBatch(
      elements.map(el => ({ composition: { headline: el }, targetMetric: 'ctr', targetPlatform: 'meta', audienceContext: {} }))
    );

    // Update brief with generated assets
    await this.updateBrief(brief.id, elements, scores);
  }
}
```

**Testing:**
- `brief-submission-returns-202`: Submit brief, verify 202 Accepted with brief ID
- `brief-queues-generation-job`: Submit brief, verify BullMQ job created
- `generation-creates-elements`: After worker processes brief, verify creative elements exist in DB
- `generation-links-to-experiment`: Submit brief with experimentId, verify generated elements linked to experiment
- `generation-scores-all-variants`: Verify every generated element has a predicted score
- `brief-status-updates`: Verify brief status transitions: pending -> processing -> completed
- `generation-failure-marks-brief-failed`: Mock AI API failure, verify brief status set to `failed`

---

## Phase 9: Cross-Platform Creative Adaptation

**Goal:** Automatically reformat winning creatives for different ad platforms while preserving the elements that drove performance.

**Depends on:** Phase 5, Phase 8

### Task 9.1: Format Specification Registry

**What:** Build a registry of ad format specifications per platform (dimensions, file sizes, aspect ratios, text limits, supported media types). The registry drives both compliance checking and creative adaptation.

**Design:**

```typescript
// packages/platform-connectors/src/formats/registry.ts
export interface AdFormatSpec {
  formatId: string;
  platform: PlatformCode;
  formatName: string;
  placement: string;                    // feed, stories, reels, search, display
  mediaType: 'image' | 'video' | 'carousel';
  dimensions: {
    width: number;
    height: number;
    aspectRatio: string;                // "1:1", "16:9", "9:16", "4:5"
  };
  constraints: {
    maxFileSizeBytes: number;
    maxTextLength: { headline: number; body: number; cta: number };
    maxDurationSeconds?: number;
    minDurationSeconds?: number;
    supportedMimeTypes: string[];
  };
  iabFormatCode?: string;
}

export const FORMAT_REGISTRY: AdFormatSpec[] = [
  // Meta
  { formatId: 'meta-feed-image', platform: 'meta', formatName: 'Meta Feed Image', placement: 'feed',
    mediaType: 'image', dimensions: { width: 1080, height: 1080, aspectRatio: '1:1' },
    constraints: { maxFileSizeBytes: 30_000_000, maxTextLength: { headline: 40, body: 125, cta: 30 },
    supportedMimeTypes: ['image/jpeg', 'image/png', 'image/webp'] } },
  { formatId: 'meta-stories-video', platform: 'meta', formatName: 'Meta Stories Video', placement: 'stories',
    mediaType: 'video', dimensions: { width: 1080, height: 1920, aspectRatio: '9:16' },
    constraints: { maxFileSizeBytes: 250_000_000, maxTextLength: { headline: 40, body: 125, cta: 30 },
    maxDurationSeconds: 120, minDurationSeconds: 1, supportedMimeTypes: ['video/mp4', 'video/mov'] } },
  // Google
  { formatId: 'google-pmax-landscape', platform: 'google', formatName: 'Performance Max Landscape', placement: 'display',
    mediaType: 'image', dimensions: { width: 1200, height: 628, aspectRatio: '1.91:1' },
    constraints: { maxFileSizeBytes: 5_120_000, maxTextLength: { headline: 30, body: 90, cta: 15 },
    supportedMimeTypes: ['image/jpeg', 'image/png'] } },
  // TikTok
  { formatId: 'tiktok-infeed-video', platform: 'tiktok', formatName: 'TikTok In-Feed Video', placement: 'feed',
    mediaType: 'video', dimensions: { width: 1080, height: 1920, aspectRatio: '9:16' },
    constraints: { maxFileSizeBytes: 500_000_000, maxTextLength: { headline: 100, body: 100, cta: 20 },
    maxDurationSeconds: 60, minDurationSeconds: 5, supportedMimeTypes: ['video/mp4'] } },
  // ... additional formats
];

export function getFormatsForPlatform(platform: PlatformCode): AdFormatSpec[] {
  return FORMAT_REGISTRY.filter(f => f.platform === platform);
}

export function getCompatibleFormats(asset: AssetProperties): AdFormatSpec[] {
  return FORMAT_REGISTRY.filter(f => isAssetCompatible(asset, f));
}
```

**Testing:**
- `registry-contains-all-platforms`: Verify at least 2 format specs per platform (meta, google, tiktok)
- `meta-feed-image-correct-constraints`: Verify Meta feed image spec has 1080x1080, max 30MB
- `google-pmax-headline-limit`: Verify Google PMax headline max length is 30 chars
- `compatible-formats-filters-correctly`: 1080x1080 image matches meta-feed-image but not google-pmax-landscape
- `video-duration-checked`: 90-second video excluded from TikTok in-feed (max 60s)

### Task 9.2: Creative Adaptation Engine

**What:** Build the adaptation service that takes a winning creative variant and reformats it for other platforms. Handles image resizing/cropping, text truncation with semantic preservation, and video aspect ratio adjustment.

**Design:**

```typescript
// packages/ai/src/adaptation.ts
export interface AdaptationRequest {
  sourceVariant: ExperimentVariant;
  targetFormat: AdFormatSpec;
  preserveElements: string[];  // element types that drove performance (from attribution)
}

export interface AdaptedVariant {
  composition: VariantComposition;
  adaptationNotes: AdaptationNote[];
  qualityScore: number;
}

export interface AdaptationNote {
  elementType: string;
  action: 'preserved' | 'truncated' | 'resized' | 'regenerated';
  originalValue: string;
  adaptedValue: string;
  reason: string;
}

export class CreativeAdaptationService {
  async adapt(request: AdaptationRequest): Promise<AdaptedVariant> {
    const notes: AdaptationNote[] = [];
    const adapted: VariantComposition = {};

    for (const [elementType, element] of Object.entries(request.sourceVariant.composition)) {
      if (elementType === 'headline' || elementType === 'body_copy' || elementType === 'cta') {
        adapted[elementType] = await this.adaptText(element, elementType, request.targetFormat, notes);
      } else if (elementType === 'image') {
        adapted[elementType] = await this.adaptImage(element, request.targetFormat, notes);
      } else if (elementType === 'video') {
        adapted[elementType] = await this.adaptVideo(element, request.targetFormat, notes);
      }
    }

    return { composition: adapted, adaptationNotes: notes, qualityScore: this.assessQuality(notes) };
  }

  private async adaptText(
    element: ElementValue,
    type: string,
    format: AdFormatSpec,
    notes: AdaptationNote[],
  ): Promise<ElementValue> {
    const maxLen = format.constraints.maxTextLength[type as keyof typeof format.constraints.maxTextLength];
    if (element.content && element.content.length > maxLen) {
      // Use LLM to semantically shorten while preserving key message
      const shortened = await this.semanticTruncate(element.content, maxLen);
      notes.push({ elementType: type, action: 'truncated', originalValue: element.content, adaptedValue: shortened,
        reason: `${format.formatName} limits ${type} to ${maxLen} characters` });
      return { ...element, content: shortened };
    }
    notes.push({ elementType: type, action: 'preserved', originalValue: element.content!, adaptedValue: element.content!, reason: 'Within limits' });
    return element;
  }
}
```

**Testing:**
- `text-truncated-semantically`: 60-char headline adapted to Google PMax (30 chars), verify meaning preserved
- `image-resized-to-target-dimensions`: 1080x1080 image adapted to 1200x628, verify output dimensions correct
- `performance-elements-preserved`: Mark headline as performance driver, verify headline content unchanged when within limits
- `adaptation-notes-complete`: Verify every element in adapted variant has a corresponding adaptation note
- `quality-score-penalises-regeneration`: Variant requiring text regeneration scores lower than one only needing resize
- `adaptation-idempotent`: Adapt already-compatible variant, verify output matches input

---

## Phase 10: Real-Time Features and Notifications

**Goal:** Add real-time experiment status updates, metric streaming, and notification system for key experiment events (significance reached, budget depleted, deployment errors).

**Depends on:** Phase 7

### Task 10.1: WebSocket Event Streaming

**What:** Implement Server-Sent Events (SSE) for real-time experiment status and metric updates in the dashboard. Events include: metric ingestion complete, statistical analysis updated, significance reached, experiment auto-completed, deployment status changed.

**Design:**

```typescript
// apps/api/src/routes/events/sse.ts
export async function sseRoutes(app: FastifyInstance) {
  app.get('/events/experiments/:experimentId', {
    preHandler: [requireAuth],
  }, async (req, reply) => {
    reply.raw.writeHead(200, {
      'Content-Type': 'text/event-stream',
      'Cache-Control': 'no-cache',
      'Connection': 'keep-alive',
    });

    const subscriber = app.eventBus.subscribe(
      `experiment:${req.params.experimentId}`,
      (event: ExperimentEvent) => {
        reply.raw.write(`event: ${event.type}\ndata: ${JSON.stringify(event.data)}\n\n`);
      },
    );

    req.raw.on('close', () => subscriber.unsubscribe());
  });
}

// packages/shared/src/types/events.ts
export type ExperimentEventType =
  | 'metrics_updated'
  | 'analysis_computed'
  | 'significance_reached'
  | 'experiment_completed'
  | 'deployment_status_changed'
  | 'variant_paused'
  | 'budget_alert';

export interface ExperimentEvent {
  type: ExperimentEventType;
  experimentId: string;
  timestamp: string;
  data: Record<string, unknown>;
}
```

**Testing:**
- `sse-connection-established`: Connect to SSE endpoint, verify 200 with correct headers
- `sse-receives-metric-update`: Trigger metric ingestion, verify SSE client receives `metrics_updated` event
- `sse-receives-significance-event`: Trigger statistical significance, verify `significance_reached` event
- `sse-tenant-isolated`: User A cannot subscribe to User B's experiment events
- `sse-reconnection-receives-missed`: Disconnect and reconnect, verify missed events are caught up
- `sse-heartbeat-keeps-alive`: Verify keepalive pings prevent connection timeout

### Task 10.2: Notification System

**What:** Build a notification service that sends email and in-app notifications for key experiment events. Configurable per-user and per-org notification preferences. Supports email (via Resend or SendGrid), in-app notification drawer, and optional Slack webhook.

**Design:**

```typescript
// apps/api/src/services/notification.service.ts
export interface NotificationConfig {
  email: boolean;
  inApp: boolean;
  slack: boolean;
  slackWebhookUrl?: string;
}

export type NotificationTrigger =
  | 'experiment_significance_reached'
  | 'experiment_auto_completed'
  | 'deployment_error'
  | 'budget_threshold_reached'
  | 'token_expiring_soon';

export class NotificationService {
  async notify(orgId: string, trigger: NotificationTrigger, context: Record<string, unknown>): Promise<void> {
    const recipients = await this.getRecipients(orgId, trigger);
    for (const recipient of recipients) {
      if (recipient.config.email) await this.sendEmail(recipient, trigger, context);
      if (recipient.config.inApp) await this.createInAppNotification(recipient, trigger, context);
      if (recipient.config.slack && recipient.config.slackWebhookUrl) {
        await this.sendSlackNotification(recipient.config.slackWebhookUrl, trigger, context);
      }
    }
  }
}
```

**Testing:**
- `significance-triggers-email`: Experiment reaches significance, verify email queued with correct content
- `notification-respects-preferences`: User disables email, verify only in-app notification created
- `slack-webhook-called`: Configure Slack webhook, verify POST to webhook URL with formatted message
- `in-app-notifications-listed`: Create 5 notifications, verify GET `/notifications` returns all 5 ordered by date
- `notifications-marked-read`: Mark notification as read, verify `readAt` timestamp set
- `token-expiry-warning`: Platform token expiring in 3 days, verify warning notification sent

---

## Phase 11: Audit, Compliance, and Data Export

**Goal:** Implement audit logging, GDPR/CCPA compliance features, and data export capabilities for enterprise requirements.

**Depends on:** Phase 2

### Task 11.1: Audit Logging

**What:** Implement comprehensive audit logging for all state-changing operations. Every create, update, delete, deploy, and settings change is recorded with before/after snapshots, actor identity, IP address, and timestamp.

**Design:**

```typescript
// apps/api/src/services/audit.service.ts
export class AuditService {
  async log(entry: AuditLogEntry): Promise<void> {
    await this.db.insert(auditLog).values({
      organizationId: entry.orgId,
      userId: entry.userId,
      action: entry.action,
      entityType: entry.entityType,
      entityId: entry.entityId,
      changes: entry.changes,
      ipAddress: entry.ipAddress,
    });
  }

  async getAuditTrail(
    orgId: string,
    filters: AuditFilters,
  ): Promise<PaginatedResult<AuditLogRecord>> { /* ... */ }
}

export interface AuditLogEntry {
  orgId: string;
  userId: string;
  action: string;              // e.g., "experiment.created", "variant.deployed"
  entityType: string;          // e.g., "experiment", "creative_asset"
  entityId: string;
  changes: {
    before?: Record<string, unknown>;
    after?: Record<string, unknown>;
  };
  ipAddress: string;
}
```

**Testing:**
- `experiment-creation-logged`: Create experiment, verify audit log entry with `experiment.created` action
- `experiment-deletion-logged-with-before`: Delete experiment, verify audit log contains `before` snapshot
- `audit-trail-paginated`: Generate 50 audit entries, verify pagination works correctly
- `audit-trail-filterable-by-entity`: Filter audit log by `entityType=experiment`, verify only experiment entries returned
- `audit-log-immutable`: Attempt to UPDATE audit_log row, verify rejection (no update/delete permissions on table)
- `ip-address-captured`: Verify audit entry includes requesting IP address

### Task 11.2: GDPR and Data Privacy Compliance

**What:** Implement data subject rights (access, deletion), consent tracking via IAB TCF v2.2 signals, data retention policies, and personal data export. Ensure audience segment data respects privacy regulations.

**Design:**

```typescript
// apps/api/src/services/privacy.service.ts
export class PrivacyService {
  /**
   * GDPR Article 15: Right of access.
   * Export all personal data associated with an email address.
   */
  async exportPersonalData(email: string): Promise<PersonalDataExport> {
    const user = await this.findUserByEmail(email);
    if (!user) return { found: false };
    return {
      found: true,
      userData: await this.getUserData(user.id),
      organizationMemberships: await this.getMemberships(user.id),
      auditLogEntries: await this.getAuditEntries(user.id),
      exportedAt: new Date().toISOString(),
    };
  }

  /**
   * GDPR Article 17: Right to erasure.
   * Delete all personal data, anonymise audit logs.
   */
  async deletePersonalData(email: string): Promise<DeletionResult> {
    const user = await this.findUserByEmail(email);
    if (!user) return { found: false };

    return this.db.transaction(async (tx) => {
      // 1. Remove from all org memberships
      await tx.delete(orgMembership).where(eq(orgMembership.userId, user.id));
      // 2. Anonymise audit log entries (keep entries, remove PII)
      await tx.update(auditLog)
        .set({ userId: null })
        .where(eq(auditLog.userId, user.id));
      // 3. Delete user sessions
      await tx.delete(session).where(eq(session.userId, user.id));
      // 4. Delete user record
      await tx.delete(userTable).where(eq(userTable.id, user.id));
      return { found: true, deleted: true };
    });
  }
}
```

**Testing:**
- `personal-data-export-complete`: Export data for user, verify all expected categories included
- `right-to-erasure-removes-user`: Delete user data, verify user record gone, org memberships removed
- `audit-logs-anonymised-not-deleted`: After erasure, verify audit log entries exist but `userId` is null
- `sessions-cleared-on-deletion`: After erasure, verify all sessions for user are deleted
- `deletion-of-nonexistent-user`: Request deletion for unknown email, verify graceful `found: false` response
- `data-export-format-valid`: Verify export output is valid JSON matching documented schema

### Task 11.3: Data Export and Reporting

**What:** Implement CSV and JSON export of experiment results, metric data, and element attribution reports. Support scheduled export via email and API endpoint for programmatic export.

**Design:**

```typescript
// apps/api/src/services/export.service.ts
export class ExportService {
  async exportExperimentResults(
    orgId: string,
    experimentId: string,
    format: 'csv' | 'json',
  ): Promise<ExportResult> { /* ... */ }

  async exportMetricData(
    orgId: string,
    experimentId: string,
    dateRange: DateRange,
    format: 'csv' | 'json',
  ): Promise<ExportResult> { /* ... */ }

  async exportElementAttribution(
    orgId: string,
    filters: AttributionFilters,
    format: 'csv' | 'json',
  ): Promise<ExportResult> { /* ... */ }
}
```

**Testing:**
- `csv-export-valid-headers`: Export experiment results as CSV, verify column headers match expected schema
- `json-export-valid-schema`: Export as JSON, verify structure matches documented API response schema
- `export-respects-date-range`: Export metrics for specific date range, verify no out-of-range data
- `export-tenant-isolated`: Attempt to export another org's data, verify 403
- `large-export-streamed`: Export experiment with 10,000+ metric rows, verify response streamed (not buffered in memory)

---

## Phase 12: Deployment, Documentation, and Launch Preparation

**Goal:** Containerise the platform, write deployment documentation, create developer portal, and prepare for public launch.

**Depends on:** All previous phases

### Task 12.1: Docker Containerisation

**What:** Create production-ready Docker images for the API server, web frontend, and worker processes. Write Docker Compose configuration for single-command local development and self-hosted deployment.

**Design:**

```dockerfile
# docker/Dockerfile.api
FROM node:22-alpine AS base
RUN corepack enable && corepack prepare pnpm@latest --activate

FROM base AS deps
WORKDIR /app
COPY pnpm-lock.yaml pnpm-workspace.yaml ./
COPY packages/database/package.json packages/database/
COPY packages/shared/package.json packages/shared/
COPY packages/stats/package.json packages/stats/
COPY packages/platform-connectors/package.json packages/platform-connectors/
COPY packages/ai/package.json packages/ai/
COPY apps/api/package.json apps/api/
RUN pnpm install --frozen-lockfile --prod

FROM base AS build
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN pnpm turbo build --filter=@actp/api

FROM node:22-alpine AS runner
WORKDIR /app
RUN addgroup --system app && adduser --system --ingroup app app
COPY --from=build /app/apps/api/dist ./dist
COPY --from=build /app/node_modules ./node_modules
USER app
EXPOSE 3001
CMD ["node", "dist/server.js"]
```

```yaml
# docker/docker-compose.yml
version: '3.9'
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: actp
      POSTGRES_USER: actp
      POSTGRES_PASSWORD: ${DB_PASSWORD:-development}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports: ["5432:5432"]

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]

  minio:
    image: minio/minio:latest
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    ports: ["9000:9000", "9001:9001"]

  api:
    build: { context: .., dockerfile: docker/Dockerfile.api }
    depends_on: [postgres, redis, minio]
    ports: ["3001:3001"]
    environment:
      DATABASE_URL: postgres://actp:${DB_PASSWORD:-development}@postgres:5432/actp
      REDIS_URL: redis://redis:6379
      S3_ENDPOINT: http://minio:9000

  web:
    build: { context: .., dockerfile: docker/Dockerfile.web }
    depends_on: [api]
    ports: ["3000:3000"]
    environment:
      API_URL: http://api:3001

  worker:
    build: { context: .., dockerfile: docker/Dockerfile.api }
    command: ["node", "dist/worker.js"]
    depends_on: [postgres, redis]
    environment:
      DATABASE_URL: postgres://actp:${DB_PASSWORD:-development}@postgres:5432/actp
      REDIS_URL: redis://redis:6379

volumes:
  postgres_data:
```

**Testing:**
- `docker-compose-up-healthy`: `docker compose up -d`, verify all services reach healthy state within 60 seconds
- `api-health-check-via-docker`: curl `http://localhost:3001/health`, verify 200 OK
- `web-renders-via-docker`: Open `http://localhost:3000`, verify login page renders
- `database-migration-runs-in-container`: Verify migrations execute on first startup
- `docker-image-size-reasonable`: API image < 200MB, web image < 300MB
- `non-root-user-in-container`: Verify API runs as `app` user, not root

### Task 12.2: API Documentation and Developer Portal

**What:** Generate OpenAPI 3.1 specification from route schemas, create interactive API documentation (Swagger UI or Scalar), write getting-started guides, and publish SDK generation instructions.

**Design:**

```typescript
// apps/api/src/plugins/openapi.ts
import swagger from '@fastify/swagger';
import swaggerUi from '@fastify/swagger-ui';

export async function registerOpenApi(app: FastifyInstance) {
  await app.register(swagger, {
    openapi: {
      openapi: '3.1.0',
      info: {
        title: 'Ad Creative Testing Platform API',
        version: '1.0.0',
        description: 'API for multivariate ad creative testing and performance analytics',
        contact: { email: 'api@actp.dev' },
        license: { name: 'MIT' },
      },
      servers: [
        { url: 'http://localhost:3001', description: 'Local development' },
        { url: 'https://api.actp.dev', description: 'Production' },
      ],
      components: {
        securitySchemes: {
          sessionCookie: { type: 'apiKey', in: 'cookie', name: 'session' },
          apiKey: { type: 'http', scheme: 'bearer', bearerFormat: 'API Key' },
        },
      },
    },
  });

  await app.register(swaggerUi, { routePrefix: '/docs' });
}
```

**Testing:**
- `openapi-spec-valid`: Fetch `/docs/json`, validate against OpenAPI 3.1 spec
- `swagger-ui-renders`: Open `/docs` in browser, verify interactive API documentation renders
- `all-routes-documented`: Verify every registered route has an OpenAPI schema (no undocumented endpoints)
- `auth-schemes-documented`: Verify both session cookie and API key auth methods appear in spec
- `example-requests-valid`: Verify example request bodies pass their own Zod schemas

### Task 12.3: Self-Hosting Documentation and Release

**What:** Write self-hosting deployment guide covering Docker Compose, environment variables, SSL/TLS setup, database backup procedures, and monitoring setup. Create GitHub release workflow with semantic versioning and changelog generation.

**Design:**

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    tags: ['v*']
jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build Docker images
        run: |
          docker build -t ghcr.io/actp/api:${{ github.ref_name }} -f docker/Dockerfile.api .
          docker build -t ghcr.io/actp/web:${{ github.ref_name }} -f docker/Dockerfile.web .
      - name: Push to GHCR
        run: |
          echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u $ --password-stdin
          docker push ghcr.io/actp/api:${{ github.ref_name }}
          docker push ghcr.io/actp/web:${{ github.ref_name }}
      - name: Create GitHub Release
        uses: softprops/action-gh-release@v2
        with:
          generate_release_notes: true
```

**Testing:**
- `release-workflow-triggers-on-tag`: Push `v1.0.0` tag, verify workflow runs
- `docker-images-pushed-to-ghcr`: After release, verify images available at ghcr.io
- `env-var-documentation-complete`: Verify every `process.env.X` reference in codebase has a corresponding entry in documentation
- `backup-restore-procedure-works`: Follow documented backup steps, destroy DB, restore from backup, verify data intact

---

## Phase Dependency Graph

```
Phase 1: Foundation ─────────────┬──────────────────────────────────────────────────┐
                                 │                                                  │
Phase 2: Auth & Multi-Tenancy ───┼──────────────────────────────────────────────┐   │
                                 │                                              │   │
Phase 3: Creative Assets ────────┤                                              │   │
                                 │                                              │   │
Phase 4: Experiment Engine ──────┼───────────────────────┐                      │   │
                                 │                       │                      │   │
Phase 5: Platform Integration ───┤                       │                      │   │
                                 │                       │                      │   │
Phase 6: Statistical Analysis ───┤                       │                      │   │
                                 │                       │                      │   │
Phase 7: Analytics Dashboard ────┤                       │                      │   │
                                 │                       │                      │   │
                                 │          Phase 8: AI Generation ◄────────────┘   │
                                 │                       │                          │
                                 │          Phase 9: Cross-Platform Adaptation      │
                                 │                                                  │
                                 │          Phase 10: Real-Time Features ◄──────────┘
                                 │                                                  
                                 │          Phase 11: Audit & Compliance ◄── Phase 2
                                 │
                                 └──── Phase 12: Deployment & Launch (all phases)
```

**Critical path:** Phase 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 (MVP)

**Parallel tracks after Phase 4:**
- Track A (AI): Phase 8 -> 9 (can start after Phase 4, enhanced by Phase 5)
- Track B (Real-time): Phase 10 (can start after Phase 7)
- Track C (Compliance): Phase 11 (can start after Phase 2, but benefits from all phases)
- Track D (Launch): Phase 12 (starts after all other phases reach stable state)

---

## Definition of Done Checklist

### Per Task
- [ ] All specified test scenarios pass (unit, integration, E2E as applicable)
- [ ] TypeScript strict mode compiles without errors
- [ ] ESLint passes with zero warnings
- [ ] API endpoints have OpenAPI schema definitions
- [ ] JSONB columns have documented JSON Schema with inline comments
- [ ] Database queries use parameterised statements (no SQL injection)
- [ ] Sensitive data (tokens, passwords) encrypted at rest
- [ ] Multi-tenant isolation verified (no cross-org data leakage)
- [ ] Error responses follow consistent format with request ID
- [ ] Code reviewed by at least one other contributor

### Per Phase
- [ ] All tasks in the phase meet Per Task criteria
- [ ] Integration tests pass between all components in the phase
- [ ] Performance benchmarks meet targets (API < 200ms p95, dashboard < 1s load)
- [ ] Docker Compose deployment works end-to-end for the phase's features
- [ ] API documentation updated for all new endpoints
- [ ] No regressions in previously completed phases

### MVP (Phases 1-7)
- [ ] User can sign up, create org, connect Meta and Google ad accounts
- [ ] User can create multivariate experiment with 2+ variables
- [ ] Platform deploys variants to connected ad platforms
- [ ] Metrics ingest daily from connected platforms
- [ ] Statistical analysis runs automatically, identifies significant winners
- [ ] Dashboard displays experiment performance with time-series charts
- [ ] Element-level attribution shows which creative elements drive performance
- [ ] Self-hosted deployment works via Docker Compose
- [ ] API documentation complete and interactive at `/docs`
- [ ] Load test: 10 concurrent experiments with 100 variants each, metrics ingesting without error

### Full Product (Phases 1-12)
- [ ] All MVP criteria met
- [ ] AI generates creative variants from briefs
- [ ] Predictive scoring estimates variant performance before launch
- [ ] Cross-platform creative adaptation works for Meta, Google, TikTok
- [ ] Real-time SSE updates for experiment status changes
- [ ] Email and Slack notifications for key experiment events
- [ ] Audit logging captures all state-changing operations
- [ ] GDPR data export and deletion endpoints functional
- [ ] CSV/JSON export for all experiment data
- [ ] Production Docker images published to GitHub Container Registry
- [ ] Self-hosting documentation covers full deployment lifecycle
