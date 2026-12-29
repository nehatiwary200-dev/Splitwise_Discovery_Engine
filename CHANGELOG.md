# Change log

## Cost and performance revision

- Added a no-AI pre-run estimate and explicit start action.
- Reuse exact duplicate text and compatible saved labels, keyed by prompt hash and requested model.
- Stop on quota errors instead of automatically retrying. Resume from saved results.
- Reduce dashboard refresh frequency during runs and skip hidden explorer rendering.
- Combine Redis rate counters into one REST request. Redis command charges may still apply.


## Git-ready packaging

- Combined browser scripts into index.html and server helpers into api/classify.js.
- Combined date metadata into data/research-meta.json. Runtime behavior and classifier prompt are retained.
- Development tests and the Excel import utility remain in the full V3 source archive.

## v3 — Research review controls

- Added editable researcher judgments alongside first-hand reason counts, sources and verified source quotes.
- Added a five-step journey graphic using manual, quote-backed evidence notes. Unchecked stages remain Unknown.
- Flagged normalized repeated text and added an optional count-once analysis switch. Original data and full exports are preserved.
- Joined review dates by exact ID from the supplied review workbook. No IDs matched, so dates remain unavailable. Added a repeatable local join script and audit.
- Changed validation to public batches of five with pacing. The owner code remains for full dataset runs.
- Clarified missing-key, missing-Upstash and quota messages. Improved narrow-screen layouts and added a plain-language limits section.
- Removed the sample comment button. The classifier prompt is unchanged from v2. No blind-test items were used to develop examples.
- Added local tests for research helpers and public validation. Gemini responses are mocked. No live results or accuracy scores were generated.


## v2 — Research dashboard and classifier revision

- Restored the evidence funnel, comparisons by source/group/payment method, rating comparisons and source-verified quotes by delay reason.
- Expanded the explorer to show topic, reason, evidence type and settlement status.
- Added an explicit "Other or new reason" label with a short description. The prompt requires an explicitly stated reason and uses "None stated" otherwise.
- Added server-side request limits, a shared Redis REST counter option required on Vercel, and an owner code for batches larger than five.
- Paced batch requests by at least 10 seconds, added bounded quota retries and downloadable failed IDs.
- Added prompt version, prompt SHA-256, requested model, provider-reported model version (when available), and processing timestamp to each result.
- Kept missing source URLs, dates and geography visible. The source data was not changed.

## v1 — Initial classifier

Original fixed-label classifier and dashboard. No verified evaluation results were supplied in the archive.

## Evaluation record

No live Gemini run or human-label agreement score has been recorded for v2. Local automated tests use mocked provider responses. Record actual failures, human corrections and before/after scores after running the model.
