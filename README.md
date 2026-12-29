# Splitwise Research Studio

A compact Git-ready version of V3. Browser code and styles are in index.html. The classifier, prompt and rate limiter are in api/classify.js.

## Deploy

1. Push the contents of this folder to a Git repository and import the repository into Vercel.
2. Set server environment variables GEMINI_KEY, RUN_CODE, UPSTASH_REDIS_REST_URL and UPSTASH_REDIS_REST_TOKEN. GEMINI_MODEL is optional.
3. Deploy. Never commit credentials. The included .gitignore excludes local environment files.

Upstash is required for shared rate limiting on Vercel. Without it, API requests return a configuration error. Local development uses in-memory limits.

## Use

The dashboard loads public comments from data/items.json and published classifications from data/results.json. Run the dataset with the owner code, export results.json, replace the file in Git and redeploy. Validation accepts a labelled CSV in batches of five without a run code.

Research judgments and manually checked journey notes are saved in the current browser. Export them from the dashboard to retain a copy. The dashboard cannot measure the population seven-day settlement rate.

## Cost controls

Estimate a full run before starting it. The estimate counts unique pending comments and batches of 15. It does not estimate a bill. Matching saved labels are reused only for the same exact text, prompt hash and requested model. Reused items are marked with reused_from. Model aliases can change upstream, so use a pinned model if reproducibility matters.

Quota errors stop the run without automatic AI retries. Saved results remain in the browser. Download results.json and publish it to data/results.json to reuse them on another browser. Validation and the lab still make live requests when you click their buttons.

Check Gemini, Upstash and Vercel usage dashboards and set provider spending limits where available. No billing dashboard was accessed during this optimization.

## Dates and limitations

data/research-meta.json contains exact-ID review dates and the join audit. The supplied review workbook matched zero dataset IDs. Unmatched dates show Not available. No dates, locations or links were inferred.

The classifier prompt is in api/classify.js. No live Gemini or Upstash result is included in this package. Test both services after configuring Vercel.

The original full V3 source archive contains development tests and the Excel import utility. Those tools are omitted from this deployment package.
