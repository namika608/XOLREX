# ZORET — Delivery Roadmap

**Planning baseline:** 30 November 2026  
**Status:** Proposed sequence; milestones are not represented as completed unless evidence is linked.

## Phase 0 — Establish the source of truth
- [ ] Confirm GitHub repository identity and access controls.
- [ ] Synchronize the actual application source from the existing Lovable project.
- [ ] Record framework, build commands, deployment target, database and authentication architecture.
- [ ] Add safe environment-variable documentation and a non-secret `.env.example`.
- [ ] Establish lint, type-check, test and build workflows.

**Exit evidence:** Reproducible build from the repository, source tree, documented architecture and passing baseline checks.

## Phase 1 — Reliable market-data foundation
- [ ] Select providers by coverage, licensing, latency, reliability and cost.
- [ ] Implement server-side adapters for the first supported crypto spot and DEX sources.
- [ ] Normalize assets, venues, pairs, prices, volume, liquidity and timestamps.
- [ ] Add caching, bounded retries, timeouts, rate-limit handling and provider-health status.
- [ ] Label live, delayed, historical, sample and unavailable records.
- [ ] Test stale, missing, conflicting and failed-provider scenarios.

**Exit evidence:** Reproducible provider-backed data tests, source attribution and freshness behavior.

## Phase 2 — Evidence-grounded AI analyst
- [ ] Connect server-side market retrieval tools to the existing ZORET chat.
- [ ] Require retrieval before current-market claims.
- [ ] Preserve source and timestamp metadata in AI context and responses.
- [ ] Separate observations, calculations and model interpretation.
- [ ] Add regression tests for unsupported questions, stale data and provider failures.

**Exit evidence:** Repeatable tests showing the AI uses real retrieved data and reports uncertainty.

## Phase 3 — Research workflows
- [ ] Watchlists and saved market views.
- [ ] User-configurable alerts with clear trigger logic.
- [ ] Daily/weekly market briefings.
- [ ] Asset and market comparisons.
- [ ] Exportable research reports with citations and timestamps.

**Exit evidence:** End-to-end workflows tested with real users and observable reliability metrics.

## Phase 4 — Expand asset coverage
- [ ] Perpetuals and derivatives.
- [ ] Equities and tokenized real-world assets.
- [ ] Forex and macroeconomic events.
- [ ] News and event intelligence.

Each domain proceeds only after provider coverage, usage rights, data quality and operating costs are validated.

## Phase 5 — Commercial and operational readiness
- [ ] Subscription plans and entitlements.
- [ ] Usage metering and per-user cost controls.
- [ ] Observability, incident alerts and operational runbooks.
- [ ] Privacy, security and compliance review appropriate to launch markets.
- [ ] Support process, onboarding and customer feedback loop.

## Success measures to establish
Do not invent baselines. Instrument and report:
- Data freshness and provider availability by source.
- Successful retrieval rate and AI tool error rate.
- Evidence/source coverage for time-sensitive answers.
- Median and tail response latency.
- Cost per active user and per research session.
- Retention, activation and conversion once measured.
