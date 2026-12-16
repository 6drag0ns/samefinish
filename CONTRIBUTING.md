# Contributing to SameFinish

An especially useful contribution is a small, synthetic example where a keyboard user can reach an outcome but automatic discovery misses it, or a case where the tool incorrectly celebrates a different result.

## Local development

1. Use Node.js 22+ and install the locked dependencies with `npm ci --ignore-scripts`.
2. Install Chromium via `npx playwright install chromium`, or set `SAMEFINISH_CHROMIUM` to a compatible local binary.
3. Run `npm test` for the serial unit and browser tests. Run `npm run check:cli` to exercise the command as a separate process, including manual fallback and all four exit codes. Run `npm run check:playwright` for the Playwright Test example and its bounded reading-list search.
4. Use `npm run demo` for a quick check; `npm run showcase -- --html review.html` for a new, local report.
5. Keep changes focused. Add a failing test first when practical; include the observed route, expected outcome and why a different route should or should not count.

When changing the workshop fixture, keep [the exercise](examples/try-it.html) in sync. Its source is [demo/try-it.mjs](demo/try-it.mjs) and the controls come from [demo/workshop.mjs](demo/workshop.mjs). Run `npm run --silent try:build > preview.html` with a new filename, inspect both versions with a keyboard, then replace the tracked example with that generated output. No browser is needed to generate the file.

If the report or fixture changes, run `npm --silent run showcase -- --json --html new-report.html > new-results.json` with unused filenames. Inspect the changed verdicts rather than updating expectations blindly. The checked-in HTML and JSON should agree with each other; [the short issue note](examples/issue-note.txt) comes from the sixth result. The test suite compares all three with the current renderers.

## What a good fixture looks like

- Small, deterministic HTML returned by an in-memory loopback server. No internet, credentials, authentic user data, private domain names or side effects.
- One concrete task and an observable terminal result. Include a negative example: a hidden, duplicate, stale or wrong receipt must not pass.
- A pointer baseline and, when known, the keyboard keys that succeed. Use trusted Playwright keyboard input rather than changing focus or invoking app functions for the journey.
- Close contexts and servers in `finally`. Keep tests serial. Do not turn on video, traces or automatic screenshots by default.
- For input recording or output changes, include a privacy regression test. For the report, check narrow screens, keyboard focus order, zoom and forced colors; do not rely on color alone.

## Submitting changes

Describe the user impact, tests run and remaining uncertainty. Use generic public step captions and suite IDs because they appear in reports. Generated root-level HTML and JSON outputs are ignored by default. Keep routes under `artifacts/` if you change folders; review what will be committed. Do not attach full route files, browsing logs, screenshots of private apps or real support tickets. A verified task is not a compliance claim. Ask disabled people for feedback with their consent, respect their time, and never claim a participant has tested a change without their input.

By contributing original material, you agree it can be distributed under this project's [MIT license](LICENSE). Do not include third-party material without the right to redistribute it.
