# ZORET

**AI-powered financial market intelligence.**

ZORET is being developed to help traders, investors and analysts make sense of fragmented financial-market information through a unified workspace that combines market data, research and AI-assisted analysis.

> **Current stage (30 November 2026):** Product foundation and live-data integration work are in progress. The connected GitHub repository currently contains product documentation, not the ZORET application source code. Do not interpret this repository as a completed or production-ready application. Live provider coverage, operating performance, user traction and revenue are not claimed here unless separately verified.

## What we are building

ZORET's long-term direction is a cross-market intelligence platform—not simply a chatbot or a collection of charts. The AI layer should retrieve relevant market evidence, explain what it means, cite data sources and timestamps, and communicate uncertainty.

### Product domains
- **Market overview:** A consolidated view of market conditions, notable movers and developing events.
- **Crypto markets:** Spot prices, volume, volatility and market structure.
- **DEX and on-chain:** Token and pool discovery, liquidity, trading activity and on-chain signals.
- **Perpetuals and derivatives:** Funding, open interest, liquidations and positioning, subject to provider coverage.
- **Equities and tokenized assets:** Company, sector and real-world-asset intelligence as reliable data access is established.
- **Forex and macro:** Currency markets, central-bank decisions and economic events as reliable data access is established.
- **AI research workspace:** Conversational investigation, sourced explanations, comparisons, summaries and reports.

## Product principles
1. **Evidence before claims:** Market statements should be grounded in retrieved data or cited sources.
2. **Honest freshness labels:** Distinguish live, delayed, historical, demo and unavailable information.
3. **Useful analysis:** Explain drivers, context and uncertainty rather than merely restating prices.
4. **Build in stages:** Prove data quality and core workflows before expanding asset coverage.
5. **Security by default:** Never commit API keys, credentials, private user data or production secrets.
6. **No implied execution:** ZORET is an intelligence and research product; no custody or automated trading capability is claimed.

## Roadmap

| Stage | Focus | Evidence required to call it complete |
|---|---|---|
| 1. Foundation | Product architecture, responsive experience, data contracts, auth and deployment baseline | Running build, documented architecture, tests and security review |
| 2. Reliable crypto data | Verified spot and DEX providers, normalized records, caching and freshness monitoring | Provider-backed quotes and pools with source/time labels and failure handling |
| 3. Grounded AI analyst | Connect retrieval tools to chat; source-aware analysis and citations | Repeatable tests showing answers use retrieved data and disclose missing/stale inputs |
| 4. Intelligence workflows | Watchlists, alerts, market briefings, comparisons and reports | End-to-end user workflows with measurable reliability |
| 5. Expand coverage | Derivatives, equities, forex, macro and other domains | Licensed/appropriate data access, validated coverage and domain-specific tests |
| 6. Commercial readiness | Plans, usage controls, observability, support and compliance review | Tested billing/entitlements, cost controls and operational runbooks |

See [Product Vision](docs/PRODUCT_VISION.md), [Delivery Roadmap](docs/ROADMAP.md), and [API & Infrastructure Funding Brief](docs/API_FUNDING_BRIEF.md).

## Demonstration and project status

- **Product preview:** https://id-preview--f06a5ea1-0304-4722-b87f-d76bcd0fec8a.lovable.app
- **Lovable project:** https://lovable.dev/projects/f06a5ea1-0304-4722-b87f-d76bcd0fec8a
- **Repository:** https://github.com/namika608/XOLREX

The preview is a development environment, not proof that every planned capability is production-ready. The repository is currently documentation-first; the application source must be synchronized/exported from the Lovable project before this repository can serve as the complete codebase.

## What funding would enable

The immediate funding case is to establish dependable market-data access and the infrastructure needed to connect those feeds to a grounded AI research experience. See the funding brief for proposed budget categories and the evidence needed before requesting a specific amount.

## Development and security

- Record provider name, market timestamp, retrieval timestamp, currency and freshness where available.
- Handle rate limits, timeouts, stale responses, provider outages and conflicting values.
- Keep secrets in deployment environment variables; provide only placeholder names in `.env.example`.
- Add tests for provider adapters, normalization, stale-data handling and AI retrieval.
- Do not claim unsupported asset coverage, production reliability, paying customers, revenue or partnerships.

---

**ZORET — Financial intelligence grounded in evidence.**
