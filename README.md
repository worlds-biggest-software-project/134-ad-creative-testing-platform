# Ad Creative Testing Platform

> Part of the [worlds-biggest-software-project](https://github.com/worlds-biggest-software-project) initiative.
>
> An AI-native, open-source platform for multivariate ad creative testing that connects creative production directly to performance analytics across channels.

Ad Creative Testing Platform helps performance marketers, creative strategists, and growth teams systematically test ad creative variations and attribute results to specific design elements. It addresses the core problem that creative quality drives 47--56% of a campaign's sales contribution (Nielsen, 2022), yet most teams lack rigorous tooling to test, measure, and iterate on creative at scale.

---

## Why Ad Creative Testing Platform?

- **Incumbent lock-in to single ad platforms.** Google Ads Creative Studio and Meta Creative Hub are free but confined to their own ecosystems, leaving marketers with no unified cross-channel view of creative performance.
- **High cost of creative intelligence.** Enterprise platforms like VidMob carry custom pricing in the $2,000--$10,000+/month range, putting serious creative analytics out of reach for most teams. Even mid-tier tools like Motion ($250/month) and Marpipe ($199/month) add up fast.
- **Analytics without action.** Most existing tools analyse creative performance but do not generate or iterate on creative. Motion, the market leader in creative analytics visualisation, explicitly does not produce creative -- teams must bridge the gap manually.
- **Limited multivariate rigour.** Many platforms offer simple A/B testing but lack true multivariate capability that isolates which specific combination of copy, colour, talent, and format drove the result. Statistical confidence is often an afterthought.
- **No open-source alternative exists.** Every tool in the space is proprietary SaaS. There is no self-hostable, auditable option for teams that need data sovereignty or want to extend the platform to fit their workflow.

---

## Key Features

### Multivariate Testing Engine

- Auto-generate all combinations of creative elements (copy, images, headlines, formats)
- Statistical significance tracking with configurable confidence thresholds
- Test winner identification and actionable recommendations
- Support for major ad formats: static image, carousel, and video

### Creative Performance Analytics

- Creative element-level attribution identifying which design/copy combinations drive results
- Audience segmentation and per-segment performance breakdown
- Historical performance data, trend analysis, and creative archival
- Cross-platform analytics view spanning Meta, Google, and TikTok

### AI-Powered Creative Generation

- Generate creative variants from a brief using generative AI
- Predictive creative scoring estimating performance before launch
- Automated creative refresh and iteration based on test results
- Multi-format generation from a single brief

### Cross-Platform Management

- Integration with Meta, Google, and TikTok ad platform APIs
- Automated cross-platform creative adaptation preserving performance-driving elements
- Creative compliance checking and format validation per platform spec
- Unified reporting across all connected channels

### Audience Intelligence

- Audience-creative affinity modelling matching creative to viewer segments
- Real-time creative rotation personalised by audience segment
- Budget and bid optimisation recommendations tied to creative performance

---

## AI-Native Advantage

The platform closes the loop between creative production and performance measurement. Generative AI produces dozens of creative variants from a single brief, launches them as a multivariate test, learns which specific elements drove results, and automatically generates the next round of variants -- without manual intervention between cycles. Predictive creative scoring uses learned patterns from the platform's full test history to estimate a new creative's likely performance before it spends a dollar of ad budget. Audience-creative affinity modelling identifies which creative attributes resonate with specific segments, enabling personalised rotation that replaces manual segmentation rules with data-driven matching.

---

## Tech Stack & Deployment

The platform integrates with ad networks via their official APIs (Meta Marketing API, Google Ads API, TikTok Marketing API). Creative assets must comply with IAB standards (VAST/VPAID/SIMID for video), Meta Advantage+ creative specifications, and Google Performance Max asset requirements. Statistical testing follows the industry-standard 95% confidence threshold and surfaces required sample sizes to prevent premature optimisation. Viewability data follows MRC (Media Rating Council) standards. Deployment modes and specific technology choices are to be determined during the specification phase.

---

## Market Context

The global ad creative testing platform market was valued at approximately USD 1.41 billion in 2024, projected to reach USD 4.89 billion by 2033 at a 14.8% CAGR (Dataintelo, 2024). Primary buyers are performance marketing managers at DTC and e-commerce brands, creative strategists at agencies justifying creative decisions with data, and growth marketing leads optimising user acquisition creative. Incumbent pricing ranges from free (platform-native tools with limited capability) through $44--$250/month (SMB-to-mid-market) to $2,000--$10,000+/month (enterprise), leaving a significant gap for a capable open-source alternative.

---

## Project Status

> This project is in the **research and specification phase**.
> Contributions, feedback, and domain expertise are welcome.

---

## Contributing

We welcome contributions from developers, domain experts, and potential users.
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

**Important:** All contributions must be your own original work or clearly attributed
open-source material with a compatible licence. Copyright infringement and licence
violations will not be tolerated and will result in immediate removal of the offending
contribution. If you are unsure whether a piece of code, text, or other material is
safe to contribute, open an issue and ask before submitting.

---

## Licence

Licence to be determined. See [discussion](#) for context.
