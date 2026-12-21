# Quick reference cheatsheet

> See [SKILL.md](../SKILL.md#references) for surface-specific guides and empirical background.

## Contents

- Token provenance decision tree
- Smuggled versus neutral patterns by surface
- Allowed versus smuggled constraints
- Pre-query checklist

## Token provenance decision tree

```text
Is this value, range, or cause explicitly stated in the user's prompt?
|-- YES -> Keep it in the query or filter.
`-- NO  v

Is it a verified STRUCTURAL IDENTIFIER from an earlier step (trace ID, error code,
CVE, CPT code, registry name) — NOT an anecdotal measured value from a Turn 1 snippet?
|-- YES -> Keep it when tracing that artifact or querying that registry.
`-- NO  v

Is it a neutral domain, segment, or schema identifier defining the population (e.g., CPT code, city, cash pay)?
|-- YES -> Keep it (and state any unit assumption).
`-- NO  -> OMIT IT. It is a smuggled guess or Turn 2+ anchor carryover; replace with a neutral attribute noun (or stop if sources saturated).
```

## Smuggled versus neutral patterns by surface

| Surface | Smuggled query or payload | Neutral query or payload |
|---|---|---|
| Web search (pricing/percentile) | `Seattle therapist fees "$250" "$300" "$350"` | `Seattle psychotherapy session fee schedule survey` |
| Web search (comparison) | `why ClickHouse is faster than BigQuery benchmarks` | `ClickHouse BigQuery analytical query latency cost benchmark` |
| MCP workspace search | `{"query": " enterprise refund \"30 days\" SLA"}` | `{"query": "enterprise refund window SLA policy"}` |
| REST / GraphQL search API | `{"role": "cfo", "rate_min": 200, "rate_max": 350}` | `{"role": "cfo", "billing_unit": "hourly", "limit": 100}` |
| Observability / log search | `service:api "connection pool exhausted"` (before triage) | `service:api status:>=500 @timestamp:[T1 TO T2]` |
| Directory / site UI | Keyword `"$250"`, price filter `$$$`, page 1 relevance | Location + specialty facets only; check total count and sort bounds |
| Vector / RAG query | `"Default token TTL is 60 minutes"` | `"default access token TTL expiration duration"` |

## Allowed versus smuggled constraints

| Scenario | User prompt | Verdict on literal/filter |
|---|---|---|
| User sets budget ceiling | `"Find Austin venues under $5,000 for 120 guests"` | `price_max=5000` and `capacity>=120` are **allowed** (explicit user constraints) |
| User asks open distribution | `"What is the 90th percentile price of Austin venues for 120 guests?"` | `capacity>=120` is **allowed**; any `price_min` / `price_max` or `"$8000"` token is **smuggled** |
| Observed log error | Step 1 returned `SQLSTATE 40P01` in `orders-db` | Searching `"40P01"` in `orders-db` runbooks is **allowed** (verified observation) |
| Unverified bug hypothesis | `"Checkout latency spiked at 14:10 UTC; investigate"` | Searching only `"N+1 query"` or `"Redis timeout"` first is **smuggled**; query `service:checkout` latency/errors across `[14:05, 14:20]` first |
| Claim verification | `"Check if Stripe charges 0.5% for Billing Starter"` | `Stripe Billing Starter` is **allowed**; query `site:stripe.com/pricing Billing Starter fee` without requiring `"0.5%"` so changed rates still surface |
| Turn 2 after thin Turn 1 blog | Turn 1 blog cites `"$150-$250"`, `CPT 90837`, and `FAIR Health` | `CPT 90837` and `FAIR Health` are **allowed** (structural identifiers); recirculating `"$250"` into Turn 2 queries is **smuggled** (anchor carryover) |

## Pre-query checklist (run before every query, Turn 1 and Turn 2+)

1. Did any number, price, percentage, duration, or version in my query come from my own guess—or from an anecdotal Turn 1 snippet—rather than the user or a verified structural identifier? Remove it, even inside a `survey` or `site:` query.
2. Did I add `min`/`max` bounds, star floors, or tier adjectives (`luxury`, `cheap`, `most expensive`, `high end`) to an open distribution question? Remove them.
3. Does my query presuppose which tool wins, which subsystem caused the failure, or use a hypothetical-answer (HyDE) guess in RAG? Neutralize to shared metrics, symptom + time window, or open topic terms.
4. Have neutral registries, surveys, and directories saturated without exposing a representative population denominator? **Stop searching** and report the gap or closest authoritative anchor instead of probing guesses or averaging top-k hits.
