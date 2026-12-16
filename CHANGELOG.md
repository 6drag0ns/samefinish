# Changes

## 0.12.0 — Find the result that needs attention

- Multi-task reports show a numbered list with a written outcome for each task. See missed goals, inconclusive searches and focus concerns before opening a trace. No scripts or external assets are required.
- Return from a result to its own entry. The next Tab moves to the following task, even in the single-column view.

## 0.11.0 — Walk a group of choices

- A bounded search can now enter a native radio group, choose a requested edition with real arrow keys, then continue to the next control. The report links the relevant arrow to the selected option. The trail-guide example succeeds in five transitions, where the same budget used to be inconclusive.
- A route opening the wrong edition still fails even if the confirmation message is identical.
- The manual recorder now waits for the announced recording window, ignores keys during setup and declines a pre-existing outcome.

## 0.10.0 — Notes you can use in an issue

- Use `--brief`, `renderBrief` or the keyboard-selectable text in the offline report for a short note without captions, titles, suite IDs or DOM paths. Nothing is submitted.
- The booklet pair shows why the same outcome is only part of the story. One version drops focus onto the document midway, while the second takes the user straight to the next step. Both complete successfully.
- The report now includes fourteen fixture outcomes, including the two booklet versions.

## 0.9.0 — Find the unresolved step

- In a three-transition budget, the library fixture now finds Escape → Tab → Enter to dismiss an in-page notice and open its hours. A reachable button inside the dialog still takes priority. The planner only tries keys on the allowed list.
- When a control does not respond to Enter but responds to Space, the evidence keeps both events without pointing to the first Enter as the blocker. The reading-room example highlights the unresolved key alongside its matching mouse action.
- Selectors pointing at a nested icon or form label can be matched to the enclosing native control or associated field without inventing a different mouse click. The trace identifies the kind of match.
- Added local tasks for both examples and a twelve-journey comparison. No additional dependencies.

## 0.8.0 — An example you can try yourself

- Added [One key short](examples/try-it.html), a no-install keyboard exercise using the same before/after workshop controls as the automated test. Twelve keys demonstrate why focus alone is not enough.
- The example is local and self-contained. Its source and event handlers are in `demo/`. The test suite checks that the exported file matches its generator and the original six-key journey fails only on the intended control. The comparison report remains script-free.

## 0.7.0 — Show where the task stalls

- A failed activation with a single structural match now points back to the corresponding mouse click. Optional public step captions can turn “click 3” into “Confirm place” without collecting control labels from the page.
- Added a conservative prompt to inspect possible focus overlap. On the transit map a notice covers the keyboard control even though Enter succeeds. This is an advisory, not a claim about visibility or compliance.

## 0.6.0 — Wait for the task, not the clock

- Added an optional bounded `ready` signal for fixtures with asynchronous UI updates. A missing signal is reported separately from a failed keyboard action. The catalogue example refreshes a delayed list.
- Keyboard discovery can distinguish repeated adjustments while focus stays on a native or ARIA slider. The report pairs arrow-key changes with the pointer target without exporting positions.
- Exercised the interactive recorder lifecycle using a simulated terminal, real key presses in headless Chromium and a fresh replay.

## 0.5.0 — A working route can still hide focus

- Added keyboard focus observations for offscreen, transparent and zero-area controls. These appear separately from the outcome verdict in text, HTML and JSON. A focus observation is a prompt for human review, not a compliance result.
- An optional `viewport` is preserved in saved routes and used consistently from mouse baseline through verification. A responsive museum fixture shows the same task passing at desktop size and failing at a narrow width.
- Added a park guide fixture where a keyboard-only journey succeeds but the first focused control sits outside the viewport.

## 0.4.0 — Local task suites and keyboard review

- `samefinish suite` and `checkSuite()` run bounded local checks in order, then return one JSON, text or offline HTML report. A failure takes precedence over an inconclusive search, even when another route is known.
- Each mouse click is paired with the first observed focus and Enter/Space attempts on that keyboard trace. New workshop examples show a stalled third control and a repaired version.
- Report headings name each task, direct links move focus, and keyboard users can review a replacement route and return to the index. The report is now tested as a fixture itself.
- More precise diagnostics for a marker on the wrong page, a missing attribute, a text mismatch and duplicate visible markers. A repeated state on an unrelated branch is no longer treated as a keyboard loop.
- Unknown task and goal option names now fail validation rather than silently narrowing a comparison. Zero-area receipt markers no longer count as visible.

## 0.3.0 — Find another way without hiding a regression

- A failed replay can request `--suggest NEW_ROUTE.json`. The original still fails. The report shows the first changed effect and the key sequence difference if an independently replayed alternative works.
- Discovery can prioritize tabbing to the pointer control instead of trying to activate every intervening button. The hint only changes the order of real key presses; a different route can still win.
- Added a standalone Playwright Test example for a 14-button reading list and an executable saved-route regression fixture.
- The API takes `findAlternative: true` in replay mode. The optional `alternative` field is additive; existing result codes and schema 2 fields are unchanged.

## 0.2.0 — Evidence for the first changed step

- Bounded, control-aware discovery with clean-context branching and independent replay. Tracks document loads instead of trusting a single fixed delay.
- Compare unique visible markers, normalized rendered text and optional outcome attributes. Identical generic confirmations no longer need to count as identical editions.
- Record with a visible window or supply a hand-written navigation sequence. Verify before saving. Saved checkpoints identify the first changed focus or action while old key-only routes remain usable.
- Report both sides, focus before/after, mismatches, search limits and pointer targets not visited on a verified keyboard route. Standalone, script-free HTML and terminal summaries complement the JSON output.
- More local fixtures: pointer-only controls, inert buttons, changed tab order, ARIA active descendants, open shadow roots, delayed markers and unstable state. Local CLI checks cover all exit codes.
- Changed behavior: invalid or out-of-range configuration is rejected rather than clamped, and text parity defaults to on. Use a deliberate comparator for dynamic content. Recording now saves **only after verification**.

## 0.1.2

Private source baseline with local automatic search, keyboard recording, replay and the library hold example.
