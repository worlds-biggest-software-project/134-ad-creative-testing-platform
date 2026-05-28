# Standards & API Reference

> Project: Ad Creative Testing Platform · Generated: 2026-05-03

## Industry Standards & Specifications

### IAB Tech Lab Standards

**VAST (Video Ad Serving Template) — IAB Tech Lab**
- URL: https://iabtechlab.com/standards/vast/
- The primary XML-based standard for communication between ad servers and video players. VAST 4.x (current) is the backbone of digital video advertising. Creative testing platforms that serve or analyse video ads must produce VAST-compliant assets and interpret VAST responses from ad servers. VAST 4.3 added CTV-focused tools and enhanced privacy-safe attribution.

**SIMID (Secure Interactive Media Interface Definition) — IAB Tech Lab**
- URL: https://iabtechlab.com/standards/vast/ (integrated into VAST 4.2+)
- SIMID replaced the deprecated VPAID standard, allowing JavaScript-based interactive ad elements to run in a secure, player-controlled sandbox. Ad creative testing platforms that support interactive ad formats must comply with SIMID to enable animations, polls, and overlays without relinquishing player control.

**OMID (Open Measurement Interface Definition) — IAB Tech Lab**
- URL: https://iabtechlab.com/standards/open-measurement-sdk/
- The industry-standard SDK enabling third-party viewability and verification measurement. Creative testing platforms should integrate with OMID to provide or consume standardised viewability signals alongside click and conversion metrics. The current OMID API is v1.5 (June 2024).

**OpenRTB — IAB Tech Lab**
- URL: https://iabtechlab.com/standards/openrtb/
- The real-time bidding protocol governing how ad impressions are bought and sold programmatically. While not directly a creative standard, platforms that integrate with DSPs or ad exchanges for test execution must support OpenRTB 2.6 (latest stable) or 3.0 for impression-level creative trafficking.

**IAB New Ad Portfolio (Creative Format Guidelines)**
- URL: https://iabtechlab.com/standards/iab-new-ad-portfolio-guidelines/
- Defines approved ad unit sizes, file-weight caps (max 150 KB initial load for mobile display), aspect ratios, and LEAN (Lightweight, Encrypted, AdChoices supported, Non-invasive) principles for display, native, video, and rich-media formats. Creative testing platforms must validate uploaded assets against these specifications before trafficking.

**IAB Transparency & Consent Framework (TCF) v2.2**
- URL: https://iabeurope.eu/transparency-consent-framework/
- The cross-industry consent and transparency standard for GDPR compliance in digital advertising. Platforms that handle audience data, retargeting signals, or conversion events for EU users must implement TCF 2.2 signal propagation when communicating with ad platforms and measurement vendors.

### MRC Standards

**MRC Viewability Standards — Media Rating Council**
- URL: https://www.mediaratingcouncil.org/standards-and-guidelines
- Defines minimum thresholds for a digital ad to be counted as viewed: 50% of display ad area visible for ≥1 second; 50% of video ad area visible for ≥2 seconds. Creative testing platforms should surface viewability rates alongside click-through and conversion metrics to enable accurate performance attribution.

### Statistical Standards

**95% Statistical Significance — Industry Standard**
- The widely adopted minimum confidence threshold for declaring a creative test winner. Responsible platforms must surface confidence intervals, p-values, and minimum required sample sizes to prevent premature optimisation. No single standards body publishes this; it derives from frequentist statistical practice and is referenced in peer-reviewed A/B testing literature.

### W3C & IETF Standards

**RFC 6749 — The OAuth 2.0 Authorization Framework**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- The foundational standard for delegated authorisation, universally used by Meta, Google, TikTok, and LinkedIn ad platform APIs for third-party app access. All creative testing platform integrations with ad platform APIs must implement OAuth 2.0 authorization code flow to obtain and refresh user access tokens.

**RFC 7231 — HTTP/1.1 Semantics and Content**
- URL: https://datatracker.ietf.org/doc/html/rfc7231
- Governs HTTP method semantics (GET, POST, PUT, DELETE), status codes, and content negotiation. All REST APIs used by ad platforms and creative testing tools operate on these semantics.

**RFC 8288 — Web Linking**
- URL: https://datatracker.ietf.org/doc/html/rfc8288
- Defines the Link header for pagination and hypermedia in REST APIs. Relevant when consuming paginated ad performance data from Meta Graph API, Google Ads API, and similar data sources.

### Data Model & API Specifications

**OpenAPI Specification (OAS) v3.1**
- URL: https://spec.openapis.org/oas/v3.1.0.html
- The de-facto standard for describing RESTful APIs with JSON Schema-compatible data models. The ad creative testing platform should expose its own REST API using an OpenAPI 3.1 specification to enable third-party integrations, agency dashboards, and CI/CD pipeline hooks.

**JSON Schema Draft 2020-12**
- URL: https://json-schema.org/specification
- The data model standard underpinning OpenAPI 3.1. Useful for defining creative asset metadata schemas (format, dimensions, file weight, copy variants) in a portable, validation-friendly structure.

### Security & Compliance Standards

**OWASP API Security Top 10 (2023 Edition)**
- URL: https://owasp.org/API-Security/editions/2023/en/0x11-t10/
- Documents the ten most critical API security risks including broken object-level authorisation, broken authentication, and unrestricted resource consumption. Critical reference for securing the platform's own API endpoints, particularly around multi-tenant advertiser data isolation and creative asset access controls.

**GDPR (General Data Protection Regulation) — EU Regulation 2016/679**
- URL: https://gdpr-info.eu/
- Governs collection, processing, and storage of EU residents' personal data. Creative testing platforms that handle audience segments, conversion data, or pixel-based tracking for EU advertisers must implement data minimisation, consent management (via IAB TCF), and data subject rights (access, deletion). Penalties reach up to 4% of global annual turnover.

**CCPA / CPRA (California Consumer Privacy Act / California Privacy Rights Act)**
- URL: https://oag.ca.gov/privacy/ccpa
- California privacy law requiring a "Do Not Sell or Share My Personal Information" opt-out mechanism when first-party data is shared with advertising partners. Applicable when the platform shares audience or performance data with third-party ad networks for retargeting or lookalike audience creation.

---

## Similar Products — Developer Documentation & APIs

### Meta Marketing API

- **Description:** The official API for creating, managing, and measuring ad campaigns across Facebook and Instagram. Provides endpoints for creative asset upload, campaign structure management, A/B test creation, and the Insights API for performance reporting. From January 2026, 7-day and 28-day view-through attribution windows were removed from the Insights API.
- **API Documentation:** https://developers.facebook.com/docs/marketing-api/
- **API Reference:** https://developers.facebook.com/docs/marketing-api/reference/
- **Postman Collection:** https://www.postman.com/meta/facebook-marketing-api/
- **Standards:** REST/JSON, Graph API (proprietary Facebook protocol), OpenRTB for auction signals
- **Authentication:** OAuth 2.0 (User Access Tokens and System User Tokens); App Review required for advanced permissions

### Google Ads API

- **Description:** Programmatic access to Google Ads for managing campaigns, creative assets, and performance reporting. The Assets API supports uploading and linking image, video, headline, description, and HTML5 assets to campaigns including Performance Max. Asset types must be created via AssetService before use in ads.
- **API Documentation:** https://developers.google.com/google-ads/api
- **Assets Overview:** https://developers.google.com/google-ads/api/docs/assets/overview
- **Developer Blog:** https://ads-developers.googleblog.com/
- **SDKs:** Java, Python, PHP, Ruby, .NET, Perl (official client libraries)
- **Standards:** REST/JSON and gRPC; Protobuf data serialisation; OpenRTB for display
- **Authentication:** OAuth 2.0; Developer token required for API access

### TikTok for Business API

- **Description:** API suite for managing TikTok ad campaigns, uploading creative assets, and retrieving performance reports. Covers authentication, campaign creation, reporting, and the Business Center API. SDKs are available in Java, Python, and JavaScript.
- **API Documentation:** https://business-api.tiktok.com/portal/docs
- **SDK (GitHub):** https://github.com/tiktok/tiktok-business-api-sdk
- **Reporting API reference (SDK):** https://github.com/tiktok/tiktok-business-api-sdk/blob/main/js_sdk/docs/ReportingApi.md
- **Standards:** REST/JSON
- **Authentication:** OAuth 2.0; App ID and Secret required

### LinkedIn Marketing API

- **Description:** Enables programmatic management of LinkedIn ad campaigns and creative assets (Sponsored Content, Document Ads, Dynamic Ads). Creative management uses the external Creatives API at `/rest/adAccounts/{adAccountId}/creatives`. The API is versioned by date (YYYYMM header format).
- **API Documentation:** https://learn.microsoft.com/en-us/linkedin/marketing/integrations/marketing-integrations-overview
- **Advertising API:** https://developer.linkedin.com/product-catalog/marketing/advertising-api
- **Creatives API:** https://learn.microsoft.com/en-us/linkedin/marketing/integrations/ads/account-structure/create-and-manage-creatives
- **Postman Collection:** https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/
- **Standards:** REST/JSON; Restli protocol (LinkedIn-specific)
- **Authentication:** OAuth 2.0; Advertising API access requires form-based approval

### VidMob Creative Intelligence API

- **Description:** Exposes VidMob's AI-powered creative scoring and creative automation capabilities to third-party systems. The Creative Scoring API allows clients to upload creatives and receive AI-generated performance scores. The Creative Automation API generates multiple creative files from templates. Primarily used for integrating VidMob scoring into DAM platforms and reporting dashboards.
- **API Documentation:** https://vidmob-api-docs.readme.io/
- **Creative Automation API:** https://docs.ca-api.vidmob.com/
- **Help Center Overview:** https://help.vidmob.com/en/articles/12676204-vidmob-api-overview-unlock-your-creative-data
- **Standards:** REST/JSON
- **Authentication:** API Key (obtained via Vidmob Client Success Manager or platform Settings)

### Motion Creative Analytics API

- **Description:** Exposes creative analytics data from the Motion platform for advanced users building custom integrations or data pipelines. Connects Motion's ad performance data (Meta, TikTok, YouTube, LinkedIn) to external dashboards and BI tools. Also integrates with Google Analytics 4 and Northbeam for attribution enrichment.
- **API Documentation:** https://docs.usemotion.com/
- **Platform Integrations:** https://motionapp.com/integrations
- **Standards:** REST/JSON
- **Authentication:** API key; full OAuth 2.0 for ad platform connections

### Marpipe (Catalog & Creative Feed API)

- **Description:** Marpipe integrates with the Meta Marketing API for multivariate creative testing via enriched product catalog feeds. Creative treatments are assigned to specific ads through the Meta API. No standalone public API is documented; integration is primarily via Meta's feed and catalog infrastructure with Marpipe's UI orchestrating assignments.
- **API Documentation:** No standalone public API documentation identified. Integration is via Meta Graph API.
- **Meta Catalog Integration Guide:** https://www.scribd.com/document/958118742/Understanding-Marpipe-s-Feed-and-Meta-Catalog-Integration
- **Standards:** Meta Product Catalog feed format (XML/CSV); Meta Graph API (REST/JSON)
- **Authentication:** Via Meta OAuth 2.0 (inherited from Meta API)

### Superads Analytics Platform

- **Description:** Cloud-native SaaS analytics platform connecting to Meta, TikTok, LinkedIn, and Google Ads via OAuth 2.0 for creative-level performance analysis. No public developer API is documented; platform operates as a browser-accessible SaaS. Integration with ad platforms is handled server-side. Creative scoring is based on a proprietary percentile-based ranking system trained on $2.2B+ in ad spend.
- **API Documentation:** No public API documentation identified at time of research.
- **Platform Overview:** https://www.superads.ai/
- **Standards:** OAuth 2.0 connections to upstream ad platform APIs
- **Authentication:** OAuth 2.0 (for upstream ad platform connections)

---

## Notes

**Evolving Privacy Landscape:** The deprecation of third-party cookies (Chrome's Privacy Sandbox initiative) and tightening GDPR enforcement are progressively restricting the audience data that creative testing platforms can access. Platforms should design for first-party data and contextual signals rather than relying on third-party behavioural data for audience segmentation in test analysis.

**VPAID Deprecation:** VPAID is officially deprecated by IAB Tech Lab and should not be used in new integrations. SIMID within VAST 4.2+ is the approved replacement for interactive video ad functionality.

**Ad Platform API Versioning:** Meta, Google, TikTok, and LinkedIn all use date-based or numeric version headers that deprecate on rolling schedules (typically 12–18 month support windows). Creative testing platform integrations must implement version monitoring and migration procedures to maintain uninterrupted access.

**MCP (Model Context Protocol):** No MCP server specifications were identified as directly applicable to the ad creative testing domain at time of research. Emerging AI agent tooling frameworks may become relevant as the platform's AI-native features mature.
