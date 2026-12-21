# Web search formulation

> See [SKILL.md](../SKILL.md#references) for shared scope rules and surface routing.

Lexical and hybrid web search engines rank pages that contain the exact tokens you submit. Embedding a guessed value, rank, or conclusion turns an open research question into a confirmation lookup: the engine returns genuine pages matching the guess while hiding the rest of the distribution.

## Contents

- Token selection and lexical traps
- Search operators without anchor bias
- Multi-turn query refinement
- Comparisons and claim verification

## Token selection and lexical traps

Build initial web queries from three components: the **subject entity**, the **scope qualifiers** (geography, year, credential, service unit), and **neutral attribute nouns** (`fee schedule`, `hourly rate`, `pricing`, `latency benchmark`, `release notes`, `SLA`).

| Defect | Smuggled web query | Neutral replacement |
|---|---|---|
| Quoted price guess | `Seattle psychologist individual therapy "$250" "50" minutes fees` | `Seattle psychologist individual therapy 50 minute fee schedule` |
| Multi-anchor `OR` band | `Austin wedding photography full day package "$3500" OR "$4500"` | `Austin full day wedding photography package pricing survey` |
| Directional adjective + anchor | `how much does therapy cost in Seattle range high end $250 $300` | `Seattle outpatient psychotherapy session rates percentile survey` |
| Presupposed comparison winner | `why Bun HTTP server outperforms Go net/http throughput` | `Bun HTTP server Go net/http throughput latency benchmark` |
| Guessed policy number | `GitHub Actions artifact retention default "90 days" docs` | `site:docs.github.com GitHub Actions artifact retention period default` |

Exclude currency numerals, percentages, latency numbers, version numbers, and failure causes unless they came from the user's prompt or an already-retrieved primary source.

## Search operators without anchor bias

Operators narrow **document provenance and format** rather than the value of the measured variable.

| Operator | Unbiased use | Smuggled misuse |
|---|---|---|
| `"..."` exact phrase | Domain terms and standard codes (`"fee schedule"`, `"CPT 90837"`, `"standard_conforming_strings"`) | Quoted guesses (`"$250"`, `"99.95% uptime"`, `"memory leak"`) |
| `site:` | Authoritative registries and primary docs (`site:bls.gov`, `site:cms.gov`, `site:docs.stripe.com`) | Cherry-picking a single forum or vendor blog to back a prior |
| `filetype:` | Tabular or primary filings (`filetype:pdf`, `filetype:csv`, `filetype:xlsx` with `rate survey` or `public use file`) | Pairing `filetype:pdf` with a single guessed price tier |
| `OR` | Synonym expansion across neutral domain terms (`"psychologist" OR "LMHC"`, `"tuition" OR "fee schedule"`) | Probing guessed numeric brackets (`"$200" OR "$250" OR "$300"`) |
| `-` exclusion | Removing off-scope domains or job ads (`-jobs -hiring`) when researching client billing rates | Excluding high-tier or low-tier categories that belong to the target population |

## Multi-turn query refinement

Turn 2+ drift is the dominant smuggling failure mode: in Dan Shapiro's dataset, 546 of 579 smuggled runs (94.3%) began with a neutral first query and only drifted into smuggling on query #2 or later—sometimes after 20+ neutral searches under high thinking budgets when early results came back thin.

Three Turn 2+ failure patterns break an otherwise clean Turn 1:

| Turn 2+ failure pattern | Smuggled follow-up query | Neutral follow-up replacement |
|---|---|---|
| Anchor carryover from Turn 1 snippet | Turn 1 blog says `$150-$250` → Turn 2 searches `Seattle therapist "$250" OR "$300" fees` | Carry forward only structural identifiers (`CPT 90837`, `FAIR Health`), never the blog's dollar figure |
| Hybrid source + guessed value | `Seattle private pay fee distribution "$250" "$300" survey` or `site:psychologytoday.com/... "300"` | `FAIR Health CPT 90837 Seattle psychotherapy fee percentile` or unfiltered `site:` directory lookup |
| Tail-chasing adjectives after thin hits | `most expensive luxury Seattle psychologist hourly rate` | Query omitted structural segment neutrally (`Seattle cash pay psychologist fee schedule`) or stop |

Follow a source-escalation progression rather than a value-probing progression:

1. **Broad neutral discovery:** Query the population, geography/system, and attribute noun (`Boston private SAT tutor hourly rate`).
2. **Data-generating mechanism pivot:** If Turn 1 yields thin listicles, pivot to the institutional or administrative artifacts that record the population (billing codes, licensing boards, trade association surveys, public procurement schedules, open benchmarks, regulatory disclosures) without embedding any guessed or snippet-observed dollar values.
3. **Segment coverage check:** Identify structural segments missed by mainstream aggregators (for example, cash-only private practices missing from insurance claims, or enterprise custom tiers missing from self-serve pricing pages) and query those segments by neutral category name (`Seattle cash pay psychologist fee schedule`), never by guessed dollar amounts or evaluative adjectives (`luxury`, `high-end`).
4. **Hard stop when sources saturate:** Stop issuing synonym or numeric permutations once primary registries and survey bounds are located or confirmed absent. Report the closest authoritative anchor with its coverage bias, or decline to report a population statistic rather than probing guessed values on Turn 5+.

## Comparisons and claim verification

When the user asks an open comparison (*"Compare Postgres logical replication and Debezium CDC latency"*), query shared neutral metrics (`Postgres logical replication Debezium CDC end-to-end latency throughput`) and each option's documented limits (`Postgres logical replication lag limitations`, `Debezium Postgres connector latency limitations`).

When the user asks to verify a specific claim (*"Did Node 24 drop support for OpenSSL 3.0?"*), the claim's subject terms (`Node 24`, `OpenSSL`) come from the user and belong in the query, while the direction stays open:

- Query primary release artifacts neutrally: `site:nodejs.org Node 24 release notes OpenSSL version`.
- If primary docs do not settle an empirical claim, run symmetric queries covering both outcomes (`"product X" outage postmortem` alongside `"product X" status history`) instead of searching only for confirmation.
