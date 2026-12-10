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

Was this exact identifier observed in a verified artifact from an earlier step?
|-- YES -> Keep it when tracing that specific artifact.
`-- NO  v

Is it a neutral domain or schema identifier defining the population (e.g., CPT code, city, service name)?
|-- YES -> Keep it (and state any unit assumption).
`-- NO  -> OMIT IT. It is a smuggled guess; replace with a neutral attribute noun.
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

## Pre-query checklist

1. Did any number, price, percentage, duration, or version in my query come from my own guess rather than the user or a retrieved record? Remove it.
2. Did I add `min`/`max` bounds, star floors, or tier adjectives (`luxury`, `cheap`, `high end`) to an open distribution question? Remove them.
3. Does my query presuppose which tool wins or which subsystem caused the failure? Neutralize to shared metrics or symptom + time window.
4. Am I about to compute an average or percentile from top-10 web or relevance-sorted API hits? Stop; seek Tier 1/2 population data or report the sampling limitation.
