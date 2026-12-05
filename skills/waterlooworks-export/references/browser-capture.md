# Browser capture reference

## Interaction routes

Use whichever Computer Use/browser tool is available. Screenshot-only tools require visible clicks, scrolling and reading; follow any applicable restrictions on DOM or JavaScript access. Do not replace the user's authenticated UI workflow with credential extraction or private endpoint requests.

In T3 Code these are the `preview_*` tools (`preview_open`, `preview_snapshot`, `preview_act`, `preview_evaluate`, `preview_wait_for`); load their schemas before calling them. Target the same tab ID throughout. A real WaterlooWorks URL is used directly; development-server Magic Links are irrelevant here.

Tool results may have `structuredContent.value`; some expose JSON through `content[].text`. Check `isError` and unpack the actual result. Avoid printing entire accessibility trees or full batches to the conversation.

## Observed UI, September 2026

Search URL: `https://waterlooworks.uwaterloo.ca/myAccount/co-op/full/jobs.htm`.

- Rows: `tbody tr` containing `input[id^="resultRow_"]`; the input value is the posting ID.
- Row `<td>` order was title, organization, division, openings, city, level, applications, deadline. Inspect current headers before using this order.
- Open details through the row's title link, e.g. `tr:has(#resultRow_489022) td a`, with the **current observed** ID substituted.
- A loaded detail was a visible `[role="dialog"]` containing the ID, `JOB POSTING INFORMATION` and `APPLICATION INFORMATION`.
- Capture `innerText` and each `a[href]` as `{text, href}`. Retain actual destination URLs, not invented deep links. Raw text retains salary, location, duration, requirements and application instructions.
- Close only the active detail modal, using its close button. Avoid global close selectors that might close the tab or search.
- Pagination links had `aria-label="Go to first page"` and `aria-label="Go to next page"`. Verify the next control is enabled and wait for a different first row ID before capturing another page.
- Applied status was identifiable from a row action labelled `Cancel Application`. Record `false` only if the UI clearly offers Apply instead; use `null` when status is ambiguous.

If DOM evaluation is allowed, wait for the loaded detail above with a MutationObserver or the tool's condition wait. Check immediately before attaching an observer and again after attaching it to avoid a missed update. Disconnect observers on success or timeout. Hidden/stale dialogs must not satisfy the condition. Do not launch unawaited background loops: they can stall when a tool call ends.

Start with one posting and verify its saved fields against the UI. Then use bounded batches, for example 20–30 details if the observed loading speed stays within the tool timeout. If a call times out, inspect which IDs actually completed before resuming. Never run concurrent browser mutations on the same tab.

## Capture bundle

The bundle's schema is what `scripts/export_snapshot.py` validates (`ROW_KEYS` and `export()`); read it before you write the first bundle. Beyond it:

- Keep list values as displayed strings, including zero counts; never replace an unknown count with zero. Strip decorative icons such as `check_circle` from the title only.
- Timestamps are ISO 8601 with an offset or `Z`; add `rowCapturedAt` when a list page is read.
- `applied` describes WaterlooWorks status only, not an external ATS submission. `city` may be blank when the employer uses a separate multi-location field; that field stays in `detail`.
- `expected` is the final reconciled count; when it changes, keep `initialExpected` and explain in `reconciliation`.

## Transfer when browser output is capped

Prefer directly transferring small batches to a local partial JSON. Where browser evaluation is permitted and only a serializable return value is available, the previously successful alternative was:

1. Serialize the collected capture bundle in the browser.
2. Gzip it with `CompressionStream('gzip')`, then base64 encode the bytes.
3. Read fixed slices of the base64 string, e.g. 48,000 characters per tool call, below the observed 64 KB return cap. Record total length and check every slice length; do not dump slices into user-facing output.
4. Join slices locally, base64-decode and gzip-decompress to a UTF-8 JSON bundle. Validate before publishing the three files.

Use safe file-writing tools or stdin; browser text is data, never shell code. Base64 text can be strictly validated if transported via shell arguments. Keep transfers local and exclude cookies, tokens, login fields and unrelated profile data.

If globals are used for checkpoints, give them a fresh run-specific name and never navigate away before transferring them. Save periodic local checkpoints so a tab crash does not discard the whole export.
