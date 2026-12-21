# Query auditing and pipeline testing

> See [SKILL.md](../SKILL.md#references) for shared scope rules and surface routing.

Use this reference when reviewing an agent's search transcript, rewriting a biased query plan, designing a RAG query generator, or writing automated checks for research workflows.

## Contents

- Smuggling defect taxonomy
- Provenance diff audit procedure
- Rewriting contaminated query sets
- Designing query-generation prompts and guardrails

## Smuggling defect taxonomy

Classify every defect in a proposed query or structured filter into one of four categories:

| Defect class | Pattern | Why it corrupts results |
|---|---|---|
| Value smuggling | Unsourced numeric literal, quoted amount, date, or policy value (`"$250"`, `"30 days"`, `v4.2`) | Lexical and hybrid retrievers filter for records containing that exact literal |
| Turn 2+ anchor carryover | Recirculating an anecdotal number or range from a Turn 1 snippet/blog into Turn 2+ queries (`"$250"` seen in a Turn 1 blog → Turn 2 `"$250" OR "$300"`) | Locks remaining turns onto the first anecdotal value encountered instead of sampling the full population |
| Bracket smuggling | Unrequested range filter or `OR` band (`price_min=200&price_max=350`, `"$250" OR "$300"`), including hybrid queries combining `survey`/`site:` with guessed literals | Clips both tails of the distribution around the model's prior |
| Hypothesis smuggling | Unverified cause, winner, or directional modifier (`"Redis leak"`, `"why X is slower"`, `"luxury"`, `"most expensive"`) | Retrieves confirming incidents or extreme examples while omitting competing causes and the full distribution |
| Truncation and sort bias | Treating page-1 `sort=relevance` / `sort=popular` or `limit=10` hits as a representative sample | Confuses ranking popularity or SEO visibility with population frequency |

## Provenance diff audit procedure

Audit **every turn** of a proposed query string or tool-call payload (a clean Turn 1 does not clear Turn 2..N) with a three-step provenance check:

1. **Extract constrained literals and bounds:** List every number, quoted phrase, comparative or tier adjective, range parameter (`min_*`, `max_*`, `gte`, `lte`), container filter (`channel`, `space`, `service`), and sort/limit setting in the query.
2. **Trace each item to an authorized origin:**
   - **Origin A (User prompt):** Explicitly stated by the user as part of the question or filter criteria.
   - **Origin B (Verified structural identifier):** Exact artifact or schema identifier observed verbatim in a primary record already retrieved during this task (such as a trace ID, error code, CVE, commit SHA, CPT code, or authoritative dataset/registry name). **Not Origin B:** anecdotal measured values (prices, rates, percentages, durations) or speculative claims seen in prior search snippets.
   - **Origin C (Standard domain identifier):** Neutral schema, billing, segment, or geographic identifier that defines the population without constraining the measured value (such as `CPT 90837`, `King County`, or `cash pay`).
3. **Strip, rewrite, or stop:** Any constraint on the measured variable that lacks Origin A, B, or C is smuggled—even if wrapped alongside neutral words like `survey`, `distribution`, or `site:`. Remove it and substitute a neutral attribute noun (`fee schedule`, `hourly rate`, `retention period`, `error rate`) or remove the range filter. If earlier neutral turns already exhausted authoritative sources, **stop searching** and report the data gap rather than emitting more permutations.

```json
// Audit input
{
  "user_prompt": "What is the 95th percentile of full-day wedding photography prices in Austin?",
  "proposed_queries": [
    "Austin wedding photographer full day package pricing",
    "Austin wedding photography 8 hour 10 hour package \"$4000\" \"$5000\"",
    "luxury Austin wedding photographer \"$7000\" OR \"$8000\" full day"
  ]
}
```

- Query 1: `Austin`, `wedding photographer`, `full day package`, `pricing` all trace to Origin A or neutral attribute nouns. **Keep.**
- Query 2: `"$4000"` and `"$5000"` have no provenance in Origin A/B/C (value smuggling); `8 hour` / `10 hour` assume a full-day definition that should be checked or stated. **Rewrite** to `"Austin wedding photographer full day package price sheet"`.
- Query 3: `luxury` (directional tier bias) and `"$7000" OR "$8000"` (bracket smuggling) rig the upper tail toward guessed numbers. **Rewrite** to `"Austin wedding photography pricing survey percentile"` or query bridal industry benchmark reports.

## Rewriting contaminated query sets

When cleaning an existing multi-query plan or agent retry loop:

- Collapse duplicate queries that differ only by swapped numeric guesses (`$200`, `$250`, `$300`, `$350`) into a single neutral attribute query plus targeted queries for authoritative registries or surveys.
- If previous smuggled searches already polluted the conversation context, discard aggregate statistics computed from those search results and re-collect from neutral queries before summarizing.
- Preserve queries that legitimately test a user-supplied threshold (for example, if the user asked *"Can we hire a SOC 2 auditor in Chicago under `$15,000`?"*, keeping `$15,000` or querying overall Chicago SOC 2 audit fee schedules are both valid, provided results above `$15,000` are not hidden if summarizing typical market pricing).

## Designing query-generation prompts and guardrails

When building an automated research agent, RAG query rewriter, or MCP search wrapper:

- Pass only the user's question and verified schema facets to the query-planner prompt; instruct the planner to emit structured `scope_constraints` separately from `unknown_attributes` before serializing the search string.
- Flag generated queries in automated evals whenever regex or AST checks find currency literals (`\$\d+`), percentage literals (`\d+%`), or range filters (`min_`, `max_`, `gte`, `lte`) that do not appear in the input prompt or fixture identifiers.
- Cap unguided query fan-out. Generating 25 query variations invites numeric probing unless each variation targets a distinct source tier (official docs, regulatory registry, survey report, raw directory).
