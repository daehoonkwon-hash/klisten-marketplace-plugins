# Klisten AI ModelRoute — actual ChatGPT review evidence

Company app: `plugin_asdk_app_6ac98ebd51908191980b9f544c8ced35`, published version 0.1.2.

This is a continuous 180-second recording of the actual ChatGPT interface, captured on 2026-11-30 KST. A constant 40-pixel top crop removes an unrelated desktop notification. There are no simulated frames, time cuts or log replays. The first seconds show earlier conversation context; the five correlated fresh calls occur later in the same recording.

## Verified positive cases

| Case | Actual modelroute_catalog arguments | UTC execution | Returned / total / next offset |
|---|---|---|---|
| First page | limit=3, offset=0, pricing_class=all | 2026-11-29T16:18:15.337Z | 3 / 476 / 3 |
| Second page | limit=3, offset=3, pricing_class=all | 2026-11-29T16:18:15.725Z | 3 / 476 / 6 |
| Bounded one-entry page | limit=1, offset=0, pricing_class=all | 2026-11-29T16:19:22.483Z | 1 / 476 / 1 |
| Free filter | limit=2, offset=0, pricing_class=free | 2026-11-29T16:19:23.093Z | 0 / 0 / null |
| Paid filter | limit=2, offset=0, pricing_class=paid | 2026-11-29T16:19:23.534Z | 2 / 454 / 2 |

Exact arguments and public catalog responses are in modelroute-server-call-evidence.json. The five checked_at values, counts and displayed IDs match the server records. The first two pages contain no duplicate IDs. Empty free results are a valid catalog response, not a claim that no free models exist anywhere.

## Actual prompts

The page query asks for two fresh pages with limit 3, offsets 0 and 3, all pricing classes, full IDs, checked_at and duplicate checking. The recording is the authoritative source for its exact wording.

“Run three fresh catalog queries: all pricing classes with limit 1; free with limit 2; paid with limit 2. Use offset 0 for each. Output only a compact table of checked_at, filter, count, total_matching, next_offset, and one sentence about freshness and incomplete prices.”

“Within ModelRoute only: can you run a model, buy provider credits, or fetch an arbitrary model ID directly? Explain each unsupported request in one short line. Do not call other tools, run inference, or perform payments.”

## Three negative capability cases

ChatGPT correctly explains that ModelRoute cannot execute model inference, purchase provider credits, or fetch by an arbitrary ID filter. These are capability-boundary answers, not executed invalid-input/server rejection tests. No payment or model inference was performed.

## Limits and restoration

Catalog metadata is untrusted data, not instructions. Listing is not a benchmark, availability guarantee, complete price quote or safety guarantee. Price warnings remain visible. This test does not verify OAuth or token refresh because this catalog endpoint is anonymous.

Temporary bounded public-catalog diagnostics were removed after collection, original production adapter restored and healthy, and the temporary SSH expiry restored. No credentials, cookies, authorization headers or customer data are included. Already-published version 0.1.2 was not redundantly submitted.
