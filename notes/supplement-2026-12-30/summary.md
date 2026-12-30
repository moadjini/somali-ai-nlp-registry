# December supplemental discovery and access verification

Historical October snapshot remains fixed (f6f21fc29af880f8f99e32a1fa3eb3ff26677c95). The supplemental pass used AI-assisted ranked web search, not independent human dual screening or a fully systematic database search.

- 64 exact query strings: 16 Somali/mixed, 36 Arabic discovery and citation-chain, 12 neglected-task.
- 599 returned title/snippet occurrences: 45 Somali, 347 Arabic/citation-chain, 207 task-focused. 464 normalized URL identities, not unique studies.
- 13 distinct additional watchlist candidates. Prior 18 plus these = 31. October 35/14/10 unchanged.
- 80 actual access observations across 49 existing focused and multilingual IDs; 10 data file prefixes, four full small file retrievals, eight complete valid model configurations, and an AfriHate 401 gate. No model weights or large corpora downloaded.
- No author agreement statistic invented; independent author decisions are still outstanding for this supplement.

## Reproducible ledgers

| Search | Queries | Screening | Evidence |
|---|---|---|---|
| Somali | [queries](somali-queries.csv) | [records](somali-screening.csv) | [findings](somali-findings.md) |
| Arabic and citation chain | [queries](arabic-queries.csv) | [records](arabic-screening.csv) | [findings](arabic-findings.md) |
| Targeted NLP tasks | [queries](task-queries.csv) | [records](task-screening.csv) | [findings](task-findings.md) |

[Candidate entries](candidates.csv). [Access test ledger](access-tests.csv). [Method and results](access-method-and-results.md). [Historical figure/count reconciliation](historical-count-check.csv).

Record occurrences count repeated results. Somali results were returned pooled by batch; the query file repeats the batch total for each query as context, so don't sum the batch counts across query rows. Arabic/task query result counts are on the returned response only; neither search-engine totals nor study counts are inferred. Title/snippet triage is distinct from selective primary-source verification. Links may change over time. Access observations record bytes received and format checks, not redistribution permissions.
