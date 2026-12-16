# SameFinish

**Download the complete MIT-licensed [v0.12.0 source package](./SameFinish-v0.12.0-Source.zip).** Unzip it and run the commands below from the extracted `SameFinish` directory. The archive includes the source tree, examples, automated tests, and CI configuration.


**Can a keyboard user finish the same task as a mouse user, even by a different route?**

On a local library page, a pointer can reserve a paperback in one click. A keyboard user may need to browse the editions first. SameFinish presses real navigation keys in Chromium, checks the resulting receipt, then verifies the route in a fresh browser context. If a change breaks that saved journey, it identifies the first key whose observable effect changed.

**Try it without installing anything.** Download the source, open [One key short](examples/try-it.html) in a browser, and press **Tab → Enter → Tab → Space → Tab → Enter** twice. The final Enter stalls in the first example and completes the second. This standalone exercise uses the actual workshop controls, does not record input, and runs offline. It demonstrates the defect, not the search algorithm.

[Open a sample report](examples/report.html) by downloading the source and opening the HTML file locally. It has no JavaScript, remote fonts or external requests. The examples include intentional failures. In the results list, choose **06 · Workshop: the third control stalls** and compare it with **07 · Workshop: a native button works**.

New to keyboard testing? [Walk through a broken button and its repair](docs/first-pilot.md). Already using Playwright? [Start with a runnable test](examples/reading-list.spec.mjs).

## Try a disposable example

Use Node.js 22+ with npm. From this directory:

```sh
npm ci --ignore-scripts
npx playwright install chromium
npm run demo
```

If a compatible Chromium is already installed, set `SAMEFINISH_CHROMIUM` to its executable instead of downloading another browser. On a fresh Linux CI runner, use `npx playwright install --with-deps chromium`. The Playwright-managed browser is preferred; compatibility with other builds varies.

Expected: **Same outcome**. The pointer takes one click; the keyboard takes **Tab → Enter → Tab → Enter**. A repeated confirmation on the wrong page is not enough. The demo starts and stops a temporary loopback server.

Generate a [fifteen-case comparison](docs/guide.md#try-a-disposable-example) with `npm run showcase -- --html comparison.html`. Open the generated file locally.

## Discover, record, replay

In one terminal start the built-in read-only fixture:

```sh
npm run fixture
```

In another terminal:

```sh
node src/cli.mjs scan examples/reserve.json route.json --text --html first.html
node src/cli.mjs replay route.json --text
```

The second command re-runs the mouse baseline and checks the recorded keys in a separate clean context. The test compares **outcomes**, not matching click counts. Files are created exclusively; move or rename old outputs before reusing a name.

**Try the fallback.** The following intentionally limits discovery to one key. Exit 3 means “inconclusive”, not that a task is inaccessible.

```sh
node src/cli.mjs scan examples/limited.json --text
node src/cli.mjs record examples/limited.json manual.json --keys "Tab Enter Tab Enter" --text
node src/cli.mjs replay manual.json --html manual-report.html --text
```

For hands-on recording instead of supplying key names:

```sh
node src/cli.mjs record examples/reserve.json my.route.json --text
```

Use a visible Chromium window. Wait for **Recording now** in the terminal before you start. Press navigation keys to reach the result; press Enter **in the terminal** or close the tab to stop. Use only the keyboard: mouse clicks, typed text and waiting intervals are not replayed. A fresh check must verify the route before it is saved. A headless environment can use `--keys` instead.

## What does a regression look like?

With the fixture running, enter `node src/cli.mjs replay examples/workshop-failure.json --brief`. The example is intentionally broken. It exits 1 and prints:

```text
SameFinish · Replay missed the outcome · 1280 × 720
Mouse: Reached (3 clicks). Keyboard: Not reached (6 keys).
Keys: Tab → Enter → Tab → Space → Tab → Enter
Key 6 (Enter): No change observed on activation.
Focus matched mouse click 3.
Next: Check native control semantics and keyboard handling. Invisible state changes may require manual replay.
Local Chromium fixture. This result concerns one sequence, not every possible route.
```

The same [short note](examples/issue-note.txt) is available in the HTML report as selectable text. It omits page text, addresses, selectors, task names and even public step captions. Nothing is submitted.
 
### Read a result

The CLI writes JSON to stdout by default. Choose `--text` for a full trace or `--brief` for a short note. Add `--html FILE` for an offline comparison. A non-verified trace is an **observed attempt**, not a successful route.

| Exit | Meaning |
| --- | --- |
| 0 | A keyboard route reached the same checked outcome |
| 1 | Invalid or unsuccessful mouse baseline, or saved replay did not reach the goal |
| 2 | Invalid configuration, file or runtime error |
| 3 | Inconclusive discovery: no reproducible route within the limits |

## Next steps

- [Investigate a broken route](docs/guide.md#a-broken-route-is-not-the-end-of-the-story) without silently replacing your regression test.
- [Look for dropped focus even when a test passes](docs/guide.md#a-successful-route-can-still-be-difficult-to-use).
- [Define your own local task](docs/guide.md#test-your-own-synthetic-fixture), [check a batch](docs/guide.md#check-several-tasks-at-once) or [use the JavaScript API](docs/guide.md#use-from-javascript).
- [How it works](docs/how-it-works.md) and [how to reproduce the checks](VERIFICATION.md).

## Scope and limitations

This checks a specific task on a trusted **loopback** Chromium fixture, not a live site, accessibility compliance, screen readers, focus-indicator contrast, cognitive effort or every possible route. Keep mouse controls keyboard-operable even if an alternative path works. Test actual products with disabled people, too.

Only documented task and goal fields are accepted. Keep unrelated metadata outside the task: misspelling a comparison option is an error, not a weaker check.

Use only synthetic data, same-origin read-only resources and a single document at a time. No real payments, uploads, credentials, external assets, browser dialogs, nested frames or network writes. Requests are restricted to the fixture origin and GET/HEAD; redirects, service workers and WebSockets are blocked. This is **not a security sandbox**. Even a GET can change an unsafe server, and fresh browser contexts do not reset server state.

**Reports and route files are different.** Reports contain structural traces, not fixture URLs, page text, form values or selectors. Public step captions, suite IDs and your custom titles appear as supplied, so keep them generic. Route files include your original task URL and configuration; keep them private and never put secrets in a task. See [security and privacy](SECURITY.md).

## Contributing

Run `npm test`, `npm run check:cli` and `npm run check:playwright`. See [CONTRIBUTING.md](CONTRIBUTING.md) and [the change log](CHANGELOG.md). MIT licensed. No publication or hosted service is required.

Related work includes [Unmouse](https://devpost.com/software/unmouse) and [Tactual](https://github.com/tactual-dev/tactual). SameFinish focuses on finding an alternate keyboard route to a specified outcome, capturing it if discovery is inconclusive, and replaying it to detect regressions.
