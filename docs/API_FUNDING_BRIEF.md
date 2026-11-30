# ZORET — API and Infrastructure Funding Brief

**Purpose:** Seek early support to fund dependable market-data access, AI usage and the engineering infrastructure required to validate ZORET's first useful release.

## The problem

Financial information is fragmented across exchanges, decentralized venues, derivatives platforms and macro/news sources. Research often requires switching between tools, reconciling timestamps and interpreting disconnected signals.

## The proposed solution

ZORET is being developed as an AI-powered financial intelligence workspace. Its intended workflow is:
1. Retrieve relevant market data from identified providers.
2. Normalize and timestamp the evidence.
3. Analyze the evidence with AI.
4. Present concise explanations, sources, freshness and uncertainty.
5. Expand coverage incrementally as data quality and economics are proven.

## What exists today — and what does not

- A Lovable development project and preview exist: https://lovable.dev/projects/f06a5ea1-0304-4722-b87f-d76bcd0fec8a
- Preview URL: https://id-preview--f06a5ea1-0304-4722-b87f-d76bcd0fec8a.lovable.app
- Product direction and staged roadmap are documented in this repository.
- **The connected GitHub repository currently contains documentation, not the application source code.**
- This brief does not claim verified production market-data coverage, production AI performance, paying customers, revenue, partnerships or measured traction.
- Provider costs, licensing and rate limits must be confirmed before a precise funding request is made.

## Proposed use of funds

Funding should be released against a defined delivery plan and actual provider quotes. Indicative categories—not vendor quotations or a final budget—are:

| Category | What it pays for | Control |
|---|---|---|
| Market-data APIs | Crypto spot, DEX/on-chain and later selected asset classes | Start with minimum viable tiers; review usage and licensing monthly |
| AI inference | Model usage for research, summaries and analysis | Token budgets, caching, model routing and per-user quotas |
| Backend and database | API services, storage, caching and scheduled jobs | Monitor utilization; scale only against measured demand |
| Hosting and observability | Deployment, logs, uptime and error monitoring | Alerts, spend limits and incident runbooks |
| Engineering and testing | Provider adapters, retrieval quality, security and release testing | Milestone-based scope and acceptance criteria |

A specific amount should be requested only after provider selection, rate-limit analysis, expected user volume and monthly usage assumptions are documented.

## First funded milestone

Deliver a demonstrable vertical slice:
- Verified crypto spot and DEX data for explicitly supported markets.
- Source, market timestamp, retrieval timestamp and freshness labels.
- Server-side provider integration with caching and failure handling.
- Existing ZORET chat connected to retrieval tools.
- AI answers that cite retrieved evidence and disclose unavailable/stale data.
- Test results, deployment instructions and a transparent monthly operating-cost estimate.

## Milestone evidence for supporters

| Deliverable | Evidence |
|---|---|
| Working application source | Repository tree, reproducible build and deployment |
| Data integrations | Provider list, endpoint coverage, tests and sample responses with secrets removed |
| Grounded AI | Test set, retrieval traces and source-attribution checks |
| Reliability | Freshness, uptime, latency and error-rate measurements |
| Cost discipline | API usage dashboard, AI spend controls and monthly budget |
| User validation | Clearly dated tester feedback and measured usage, once available |

## Business model hypothesis

Potential revenue streams include individual subscriptions, advanced research features and professional/team plans. Pricing, conversion and willingness to pay remain hypotheses until tested with customers.

## Funding ask

**Amount:** To be finalized after provider and infrastructure quotes.  
**Instrument:** Open to a suitable grant, API credits, accelerator support, angel investment or strategic partnership.  
**Founder/company status:** Confirm legal entity and fundraising structure directly with the founder before any formal investment process.

## Why support now

The immediate bottleneck is not adding more dashboard features. It is paying for and engineering the data and AI infrastructure that makes the product genuinely useful and verifiable. Support should unlock a measurable first release rather than fund unsupported claims.

## Contact and diligence

Before sending this brief externally, add the founder's preferred business email, legal entity details (if established), a dated product demo, actual provider quotations, a detailed budget and verified milestone evidence. Never publish API keys, private credentials or personal account information.
