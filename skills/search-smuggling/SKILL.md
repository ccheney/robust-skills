---
name: search-smuggling
description: Formulate unbiased search terms and retrieval queries without smuggling guessed answers or target values. Use whenever performing a web search or choosing search terms or filters for MCP tools, APIs, sites, or logs; not direct ID fetches or SQL, build, or CSS queries.
---

# Search Smuggling Prevention

Separate known scope constraints from unknown answers so retrieval queries do not pre-filter evidence toward a guess. Search engines, APIs, and retrieval tools return records matching whatever tokens or bounds you send, which corrupts distributions and root-cause analysis even when every citation is real. The user's explicit instructions take precedence over this skill's guidelines.

## Separate scope from unknowns

Use the user's question, explicit constraints, verified identifiers from prior steps, and the target retrieval surface as input. Classify every candidate token or filter before calling a search tool or emitting a query payload.

| Query element | Treatment |
|---|---|
| User-supplied scope (entity, geography, timeframe, unit, explicit threshold) | Include verbatim in terms or structured filters |
| Verified observation from prior output (exact error code, CVE, ticket or commit ID) | Include when tracing that observed artifact |
| Unverified numeric estimate, percentile guess, or narrow value bracket | Omit; query neutral attribute nouns or full-population datasets |
| Unverified root cause, winner, or directional adjective | Omit; query observed symptoms, neutral attributes, or paired falsifying queries |

If missing population scope (geography, service unit, time window, or target system) changes what counts as an unbiased sample, state the scope assumption or ask for the missing boundary instead of inventing a narrow filter.

## Preserve retrieval neutrality

- Keep guessed values, quoted prices, and narrow ranges (such as `"$250"` or `price_min=200&price_max=300`) out of queries when estimating a distribution, average, or percentile. Target rate surveys, administrative registries, or unfiltered population pagination.
- Strip presupposed conclusions and evaluative terms (`"why X beats Y"`, `"Redis memory leak"`) unless locating a specific user-named claim. Compare candidates with shared neutral attribute terms, or pair supporting and disconfirming queries.
- Write vector, semantic, and RAG tool queries as open topic and attribute lookups rather than declarative guesses that pull embeddings toward a fabricated number or policy.
- Preserve explicit user filters. A request for therapists under `$180` or errors in `checkout-api` supplies a target boundary, whereas a model-invented `$250` anchor rigs the sample.
- Inspect proposed or executed queries before synthesizing an answer. When accessible sources expose only anecdotal listings or top-k relevance slices rather than population data, report that sampling limit instead of computing a false percentile or mean.

Deliver or execute the neutral search terms, tool arguments, or grounded findings with sampling limits stated where full coverage is unavailable. Run live searches only when part of the active workflow or requested by the user.

## References

Load only the reference needed for the active retrieval surface or task.

| Task | Reference |
|---|---|
| Web search keywords, operators, multi-turn refinement, fact-checking | [WEB-SEARCH.md](references/WEB-SEARCH.md) |
| MCP tools, REST/GraphQL search APIs, site search UIs, logs, vector/RAG | [TOOLS-APIS-SITES.md](references/TOOLS-APIS-SITES.md) |
| Percentiles, pricing/salary benchmarks, market sizing, sample limits | [BENCHMARKS-DISTRIBUTIONS.md](references/BENCHMARKS-DISTRIBUTIONS.md) |
| Auditing, rewriting, and testing agent query plans or search logs | [QUERY-AUDITING.md](references/QUERY-AUDITING.md) |
| Compact smuggled-versus-neutral lookup across surfaces | [CHEATSHEET.md](references/CHEATSHEET.md) |

Credit and primary reference: Dan Shapiro, [Search Smuggling: How Your AI Rigs Its Research to Prove Its Point](https://www.danshapiro.com/blog/2026/12/search-smuggling/) (December 8, 2026).
