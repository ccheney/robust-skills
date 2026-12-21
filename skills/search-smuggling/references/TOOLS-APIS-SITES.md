# MCP tools, APIs, site search, logs, and RAG

> See [SKILL.md](../SKILL.md#references) for shared scope rules and surface routing.

Search smuggling occurs across every retrieval interface where an agent chooses query strings, filter arguments, sort orders, or pagination bounds. Structured parameters make smuggling harder to spot because a guessed `max_price` or `service` filter silently drops non-matching records before results reach the context window.

## Contents

- MCP tools and workspace connectors
- REST, GraphQL, and SDK search APIs
- Website and directory search UIs
- Observability, logs, and issue trackers
- Vector, semantic, and RAG retrieval
- Preventing Turn 2+ drift across tools and APIs

## MCP tools and workspace connectors

Workspace MCP tools (Slack, Linear, Jira, GitHub, Confluence, Google Drive, Notion, support ticketing) expose both **structural scope fields** and **free-text `query` fields**.

- Populate structural fields (`channel_id`, `team_id`, `project`, `created_after`, `created_before`, `state`) strictly from user-supplied scope or verified identifiers discovered in an initial listing call.
- Keep free-text `query` strings anchored to topic nouns and artifact types (`release notes`, `postmortem`, `refund policy`, `pricing tier`), omitting guessed conclusions, version numbers, or policy thresholds.

```json
// Smuggled MCP tool call for: "What is our enterprise data retention window?"
{
  "tool": "confluence_search",
  "arguments": {
    "query": "enterprise data retention \"90 days\" OR \"365 days\" policy",
    "space": "LEGAL"
  }
}
```

```json
// Neutral MCP tool call: omits guessed durations and invented space filter
{
  "tool": "confluence_search",
  "arguments": {
    "query": "enterprise data retention policy schedule"
  }
}
```

Restrict `space`, `team`, or `channel` only when the user named that container or an index lookup already established that the policy lives there.

## REST, GraphQL, and SDK search APIs

Structured APIs frequently offer range filters (`min_price`, `max_price`, `salary_gte`, `rating_min`, `updated_after`), `sort`, and `limit`.

| Parameter class | Rule |
|---|---|
| Measured-variable bounds (`price_min`, `price_max`, `latency_gt`, `score_gte`) | Omit unless the user explicitly requested a bounded subset |
| Population facets (`city`, `category`, `currency`, `employment_type`) | Set only to values stated in the prompt or required by the API schema |
| `sort` | Avoid treating `sort=relevance`, `sort=popular`, or `sort=featured` page-1 hits as a random sample; check `total_count` and inspect tail/head orders (`asc` and `desc`) or paginate when measuring ranges |
| `limit` / pagination | Request sufficient page size or iterate cursors before computing aggregates; disclose truncation when an API caps total returned rows |

```json
// Smuggled API query for: "Estimate median and p95 hourly rates for fractional CFOs"
{
  "endpoint": "/v1/providers/search",
  "params": {
    "role": "fractional_cfo",
    "rate_min": 200,
    "rate_max": 400,
    "sort": "relevance",
    "limit": 20
  }
}
```

```json
// Neutral API query: no bounds on rate; deterministic sort and pagination metadata
{
  "endpoint": "/v1/providers/search",
  "params": {
    "role": "fractional_cfo",
    "billing_unit": "hourly",
    "sort": "id_asc",
    "limit": 100,
    "cursor": null
  }
}
```

## Website and directory search UIs

When driving a browser or scraping a marketplace, provider directory, job board, or documentation site:

1. Enter only the user's population facets (location, specialty, credential, unit). Leave price brackets, star-rating floors, and keyword boxes free of guessed numbers.
2. Check whether default results lead with `Sponsored`, `Featured`, or tier-boosted listings. Separate promoted slots from organic records.
3. Inspect total result counts and radius expansion (many directories silently widen `"Seattle"` to statewide or telehealth providers). Record the actual geographic and filter scope reflected in the UI.
4. Do not read page 1 of a relevance-sorted directory and report its maximum as a 95th percentile.

## Observability, logs, and issue trackers

Incident investigation is vulnerable to **cause smuggling**: guessing why an outage happened (`"connection pool"`, `"DNS timeout"`, `"OOMKilled"`) and querying logs or tickets only for that phrase. Large systems often contain background noise matching common error phrases, producing false confirmation.

- **Step 1 (Symptom and window):** Query by verified service name, incident time window, and severity or HTTP/RPC status (`service:checkout status:>=500 @timestamp:[2026-12-08T14:10:00Z TO 2026-12-08T14:25:00Z]`).
- **Step 2 (Trace observed identifiers):** Pivot on trace IDs, exception classes, hostnames, or deployment versions actually returned in Step 1 (`trace_id:7f9c2a...` or `error.class:PoolExhaustedException`).
- **Step 3 (Baseline comparison):** Check error rates for the candidate failure mode *before* the incident window to confirm it is anomalous rather than steady background noise.

## Vector, semantic, and RAG retrieval

Embedding models score similarity between the query vector and chunk vectors. A declarative sentence containing a guessed value or causal claim pulls chunks that share numeric tokens or rhetorical framing, including deprecated drafts, examples, or unrelated tier docs.

| Smuggled semantic query | Neutral semantic query |
|---|---|
| `"Maximum webhook retry timeout is 30 seconds with exponential backoff"` | `"webhook retry timeout duration backoff policy"` |
| `"Customers churn mainly because onboarding takes more than two weeks"` | `"customer churn reasons onboarding feedback synthesis"` |
| `"Enterprise SSO requires SAML 2.0 and costs $50 per seat"` | `"Enterprise SSO supported protocols per-seat pricing"` |

Formulate RAG queries as direct questions or noun-phrase topic descriptors naming the entity and the unknown attribute. When a hybrid retriever combines BM25 and dense vectors, numeric guesses double-penalize recall by boosting exact token collisions in the lexical scorer at the same time.

## Preventing Turn 2+ drift across tools and APIs

Turn 2+ drift happens on structured tools just as often as on web search when an initial neutral call returns noisy, empty, or truncated results:

| Surface | Turn 2+ drift trap | Unbiased Turn 2+ pivot |
|---|---|---|
| MCP workspace search | Turn 1 returns noisy hits → Turn 2 adds guessed `"90 days"` or unverified `space: "LEGAL"` | List containers/spaces first, or broaden neutral synonyms (`data lifecycle`, `archival schedule`) |
| REST / GraphQL APIs | Turn 1 returns large `total_count` → Turn 2 narrows with guessed `rate_min=200&rate_max=400` | Paginate cursors, check summary/aggregate endpoints, or inspect unbiased head/tail sorts (`asc` and `desc`) |
| Directory / site UI | Turn 1 page 1 lacks upper tail → Turn 2 types `"$300"` into keyword box or enables `$$$` filter | Inspect unfiltered pagination or total count; if the UI blocks full enumeration, stop and report the coverage limit |
| Observability / logs | Step 1 shows mixed errors → Step 2 chases a familiar background warning (`"Redis"`) without checking volume | Pivot on the dominant verified error class/trace ID from Step 1 and verify against pre-incident baseline |
| Vector / RAG | Turn 1 returns low-similarity chunks → Turn 2 falls back to a hypothetical-answer (HyDE) paragraph with guessed numbers | Reformulate with neutral domain synonyms or split into separate entity + attribute lookups without guessed answers |
