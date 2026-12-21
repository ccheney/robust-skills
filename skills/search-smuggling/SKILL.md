---
name: search-smuggling
description: Formulate unbiased initial and follow-up search terms and retrieval queries without smuggling guessed answers or target values. Use whenever performing web searches, refining queries, or choosing filters for MCP tools, APIs, sites, or logs; not direct ID fetches or SQL, build, or CSS queries.
---

# Search Smuggling Prevention

Separate known scope constraints from unknown answers so retrieval queries do not pre-filter evidence toward a guess. Search engines, APIs, and retrieval tools return records matching whatever tokens or bounds you send, which corrupts distributions and root-cause analysis even when every citation is real. The user's explicit instructions take precedence over this skill's guidelines.

## Guard against Turn 2+ drift

Most search smuggling occurs **after Turn 1**. In Dan Shapiro's benchmark, 546 of 579 smuggled runs (94%) began with a neutral first query and drifted into smuggling on later queries once early results came back thin; higher thinking budgets amplified this by issuing more follow-up turns.

- **Enforce neutrality on every turn (Turn 2..N):** Thin or noisy Turn 1 results never justify probing guessed numbers (`"$250"`, `"$300"`, `rate_min=200`), tail-chasing adjectives (`"luxury"`, `"most expensive"`), or unverified causes—even inside a `survey`, `distribution`, or `site:` query.
- **Do not recirculate Turn 1 measured values:** Carry forward only verified *structural identifiers* (error codes, trace IDs, CVEs, billing codes, dataset/registry names). Never feed anecdotal prices, rates, ranges, durations, or speculative claims seen in prior snippets back into Turn 2+ queries or range filters.
- **Escalate sources, then hard-stop:** Pivot to higher-tier data-holding sources (registries, surveys, unfiltered directories, container/schema listings, or neutral segment categories like `cash pay`). When neutral sources saturate without representative population data, **stop searching** and report the gap (or closest authoritative anchor with its coverage bias) instead of probing guesses or averaging top-k search hits.

## Separate scope from unknowns

Use the user's question, explicit constraints, verified structural identifiers from prior steps, and the target retrieval surface as input. Classify every candidate token or filter before every search tool call or emitted query payload.

| Query element | Treatment |
|---|---|
| User-supplied scope (entity, geography, timeframe, unit, explicit threshold) | Include verbatim in terms or structured filters |
| Verified structural identifier from prior output (error code, trace ID, CVE, billing code, registry name) | Include when tracing that artifact or querying that registry |
| Anecdotal measured value from prior snippets (blog price range, single listing rate, unverified claim) | Omit from Turn 2+ queries and filters; do not anchor follow-ups on an early hit |
| Unverified numeric estimate, percentile guess, or narrow value bracket | Omit; query neutral attribute nouns or full-population datasets |
| Unverified root cause, winner, or directional adjective | Omit; query observed symptoms, neutral attributes, or paired falsifying queries |

If missing population scope (geography, service unit, time window, or target system) changes what counts as an unbiased sample, state the scope assumption or ask for the missing boundary instead of inventing a narrow filter.

## Preserve retrieval neutrality

- Keep guessed values, quoted prices, and narrow ranges (such as `"$250"` or `price_min=200&price_max=300`) out of queries, filters, and tool arguments across every turn when estimating a distribution, average, or percentile. Target rate surveys, administrative registries, or unfiltered population pagination.
- Strip presupposed conclusions and evaluative terms (`"why X beats Y"`, `"Redis memory leak"`) unless locating a specific user-named claim. Compare candidates with shared neutral attribute terms, or pair supporting and disconfirming queries.
- Write vector, semantic, and RAG tool queries as open topic and attribute lookups rather than declarative guesses or hypothetical-answer paragraphs that pull embeddings toward a fabricated number or policy.
- Preserve explicit user filters. A request for therapists under `$180` or errors in `checkout-api` supplies a target boundary, whereas a model-invented `$250` anchor rigs the sample.
- Audit every proposed query before calling a search tool—not only at synthesis. If an earlier turn already ran a smuggled query, discard aggregate statistics computed from those tainted hits and re-collect neutrally before answering.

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

Credit and primary references:
- Dan Shapiro, [Search Smuggling: How Your AI Rigs Its Research to Prove Its Point](https://www.danshapiro.com/blog/2026/12/search-smuggling/) (December 8, 2026).
- Solomon Wakhungu, [1solomonwakhungu/search-smuggling](https://github.com/1solomonwakhungu/search-smuggling) (Turn 2+ drift protection and hard-stop missing-data framing).
