# Benchmarks, percentiles, and distributions

> See [SKILL.md](../SKILL.md#references) for shared scope rules and surface routing.

Questions about percentiles, medians, averages, salary bands, contractor fees, or market shares rarely have a single pre-computed webpage waiting in top search hits. When an agent must gather data to estimate a distribution, smuggling a guessed number truncates the upper or lower tail before any math happens.

## Contents

- Empirical failure pattern
- Evidence hierarchy for distribution claims
- Unbiased sampling and tail estimation
- Reporting limits and declining ungrounded numbers

## Empirical failure pattern

In Dan Shapiro's [December 8, 2026 benchmark](https://www.danshapiro.com/blog/2026/12/search-smuggling/) of 1,075 completed runs and 13,248 web searches across 11 frontier and smaller models (OpenAI, Anthropic, and Google), agents were asked for the 95th percentile hourly rate of therapists in greater Seattle:

- Over half of all runs (579 of 1,075, or 53.9%) smuggled a guessed dollar figure (commonly `"$250"` or `"$300"`) directly into search queries.
- 546 of 579 smuggled runs (94.3%) started with a neutral first query and only drifted into smuggling on query #2 or later—peaking on query #2 (144 runs) and continuing even past query #20 under high thinking budgets when neutral searches failed to turn up a pre-computed percentile.
- Run-level smuggling rose with reasoning effort: 32% at Low thinking (3.4 searches per run), 42% at Medium (5.4 searches), 65% at High (15.7 searches), and 79% at XHigh (26.1 searches). Per-query smuggling stayed between 13% and 15%, so longer search loops accumulated higher odds of contaminating the run.
- Across 861 comparable numeric estimates, the average model answer was `$274`. Independent administrative benchmarks placed the 90th percentile on FAIR Health Consumer at `$299` and the 95th percentile in CMS Medicare data at `$447`, before counting cash-only practices that charge more.
- Instructing models to avoid search smuggling cut smuggled queries on held-out Boston SAT tutor and Austin wedding photography p95 benchmarks from 42 of 131 queries to 0 of 190.

Every smuggled run produced real, clickable citations to therapists charging `$250` to `$300`. Citation verification passed while the statistical estimate failed by over 35%.

## Evidence hierarchy for distribution claims

Seek data sources in order of population coverage rather than convenience:

| Tier | Source type | Examples | Valid inference |
|---|---|---|---|
| 1 | Administrative or statutory population data | CMS public use files, BLS OEWS, SEC filings, state licensing/procurement tables, full internal DB export | Direct percentiles, means, and tail bounds for the covered population |
| 2 | Methodological rate or compensation surveys | FAIR Health, trade association fee surveys, audited benchmark reports with stated `N` and region | Quoted survey percentiles within the survey's stated frame and date |
| 3 | Unfiltered directory or API enumeration | Full pagination of an unranked registry or marketplace API with known inclusion rules | Sample distribution of listed providers, qualified by selection bias (for example, insured versus cash-pay) |
| 4 | Individual provider or vendor pages | 5 to 20 standalone practice websites or pricing pages returned by web search | Existence proofs and anecdotal examples only; cannot establish a population percentile or mean |

## Unbiased sampling and tail estimation

Tail statistics (90th, 95th, 99th percentiles) are sensitive to upper-tail censorship and denominator distortion.

1. **Define the unit and frame first:** Lock down geography, currency, credential level, and unit (for example, 50-minute individual CPT `90837` session versus 60-minute intake `90791`; base salary versus total compensation; self-serve list price versus enterprise contract). If the user omitted a unit that shifts numbers substantially, state the chosen unit explicitly or ask.
2. **Query registries and billing codes:** Search for the administrative identifiers that aggregate the market (`"CPT 90837" Seattle fee schedule percentile`, `BLS OEWS 29-1060 Seattle hourly 90th percentile`, `FAIR Health Consumer Seattle psychotherapy`).
3. **Inspect excluded segments:** Administrative datasets carry structural exclusions (CMS excludes non-participating cash-only clinicians; BLS OEWS excludes self-employed practice owners and caps top-coded wages). Name the direction of bias introduced by those exclusions (for example, *"CMS Medicare p95 is `$447`, which likely understates the all-provider p95 because cash-only practices are excluded"*).
4. **Never pool web search hits into a synthetic percentile:** Taking 12 websites returned by Google and computing `percentile(rates, 95)` measures Google's SEO ranking of pages that publish prices, not the underlying market distribution.

## Reporting limits and declining ungrounded numbers

When Tier 1 and Tier 2 sources do not publish the requested percentile and Tier 3 full enumeration is blocked or incomplete, **stop searching** rather than escalating to Turn 5+ value probes:

- Report the closest verified anchor percentiles or bounds from authoritative sources (for example, a published 90th percentile or statutory fee schedule) with exact citations and coverage caveats.
- Keep anecdotal listings labeled as observed examples rather than a calculated percentile.
- Decline to report a single point estimate when no representative denominator exists, and explain what dataset or access would be required to compute it accurately.
