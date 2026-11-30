# ZORET — Product Vision

## 1. Product thesis

ZORET is an AI-powered financial market intelligence platform. It aims to connect fragmented market information and turn it into clear, evidence-backed research for traders, investors and analysts.

The product is intended to be broader than a crypto dashboard or chatbot. Market data, research workflows and AI interpretation should work together across supported asset classes.

## 2. User value

A user should be able to investigate a market question, inspect the underlying data, understand the relevant context and receive an explanation that distinguishes verified facts from interpretation and uncertainty.

The product should save research time without pretending that incomplete data is complete or that an AI forecast is certain.

## 3. Product areas

- **Global market overview:** Market conditions, movers, unusual activity, events and concise briefings.
- **Crypto:** Spot markets, price performance, volume, volatility and market structure.
- **DEX and on-chain intelligence:** Token/pool discovery, liquidity, trading activity and wallet-flow signals where supported by reliable sources.
- **Perpetuals and derivatives:** Open interest, funding, liquidations and positioning, subject to provider access.
- **Equities and real-world assets:** Companies, sectors and tokenized assets when suitable data access is available.
- **Forex and macro:** Currency markets, relative strength, volatility, central-bank decisions and economic events.
- **AI research workspace:** Natural-language research, sourced explanations, comparisons, summaries, alerts and reports.

## 4. Experience principles

- Keep the existing ZORET brand and product experience; improve functionality without unnecessary redesign.
- AI is available as a research workspace and throughout relevant market workflows.
- Every time-sensitive market claim should identify its source and timestamp where possible.
- Label live, delayed, historical, sample/demo and unavailable data distinctly.
- Make core workflows usable on mobile and desktop.
- Never fabricate prices, news, volume, liquidity, wallet activity or research evidence.

## 5. Data and AI architecture requirements

1. Use server-side provider adapters; do not expose provider credentials in the browser.
2. Normalize instruments, venues, symbols, currencies, market timestamps and retrieval timestamps.
3. Retain provider attribution and freshness metadata through the AI retrieval path.
4. Add caching with explicit freshness rules, request timeouts, bounded retries and rate-limit handling.
5. Detect stale, missing, inconsistent and unavailable data.
6. Give the AI explicit retrieval tools and require retrieval before it makes current-market claims.
7. Separate retrieved facts, derived calculations and model interpretation.
8. Return a clear limitation when evidence is absent or stale; never fill gaps with invented data.
9. Log provider health and AI tool outcomes without logging secrets or unnecessary personal data.

## 6. Initial delivery sequence

### Milestone A — Foundation
Confirm the application source, framework, deployment, database, authentication, environment configuration and test commands. Establish maintainable provider interfaces and basic quality checks.

### Milestone B — Live crypto and DEX data
Prioritize supported spot and DEX markets. Integrate providers only after confirming endpoint availability, terms, rate limits and appropriate use. Validate quotes, pool data, timestamps and stale-data behavior.

### Milestone C — Grounded AI
Connect server-side market tools to the existing conversational interface. Test that current questions trigger retrieval, source/time context is preserved, and missing data is disclosed.

### Milestone D — Research workflows
Add useful watchlists, alerts, scheduled briefings, comparisons and shareable reports based on validated data.

### Milestone E — Cross-asset expansion
Add derivatives, equities, forex and macro data in separate increments. Each domain requires a provider, licensing/usage review, normalized schema and tests before it is presented as supported.

## 7. Non-goals and guardrails

- No fabricated real-time integrations or simulated values presented as live.
- No custody, wallet signing or automated trading claims.
- No financial outcome guarantees or claims of certain predictions.
- No claim that every asset class is supported before its data path is verified.
- No production-readiness claim based only on a successful preview or a successful build.

## 8. Definition of a credible first release

A user can open ZORET, navigate the implemented product areas, inspect provider-backed market information with clear source and freshness labels, and ask the AI questions that are answered using retrieved evidence. The experience handles loading, errors, stale data and provider outages honestly on mobile and desktop.

## 9. Current repository limitation

As of 30 November 2026, this GitHub repository contains product documentation and does not yet contain the ZORET application source. The source must be synchronized from the existing Lovable project before code-level architecture, tests or implementation claims can be verified.
