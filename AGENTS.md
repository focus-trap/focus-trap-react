# AGENTS.md

Guidance for coding agents working in this repo. [README.md](README.md) documents the public API.

## Project overview

`focus-trap-react` is one React class component, `<FocusTrap>`, that wraps the [focus-trap](https://github.com/focus-trap/focus-trap) library. Trapping, tab order, and event handling live in `focus-trap` and [tabbable](https://github.com/focus-trap/tabbable). This repo only maps React props and lifecycle onto a trap, and takes over returning focus on deactivation. A bug in how focus moves _within_ a trap usually belongs upstream.

| Path | What it is |
| --- | --- |
| [`src/focus-trap-react.js`](src/focus-trap-react.js) | The entire implementation (CommonJS, no JSX) |
| [`index.d.ts`](index.d.ts) | Hand-written public types |
| [`test/`](test/focus-trap-react.test.js) | Jest tests, run against `src/` |
| [`demo/`](demo/index.html) | Demo site, built from `dist/`; also the Cypress test surface |
| [`cypress/e2e/`](cypress/e2e/focus-trap-demo.cy.js) | E2E tests, run against the demo |
| `dist/`, `demo/demo-bundle.js` | Generated and git-ignored; never edit or commit |

## Commands

Use npm; `package-lock.json` is the lockfile. CI's lint and unit test job and the release workflow run on the latest stable Node; don't pin a version.

```bash
npm ci                    # install; also builds dist/ via the `prepare` script
npm run format            # Prettier, write (format:check to verify)
npm run lint              # ESLint; existing warnings are OK, errors are not
npm run test:unit         # Jest (test:coverage adds a coverage report)
npx jest -t 'Escape key'  # only the Jest tests whose name matches
npm run test:types        # tsc, checks index.d.ts only
npm run build             # Babel: src/ -> dist/
npm start                 # build, then serve the demo at http://localhost:9966
npm run test:e2e:chrome   # start the demo server and run Cypress headless in Chrome
CYPRESS_BROWSER=firefox npm run test:e2e
npm test                  # format:check, lint, coverage, types, then E2E in Chrome
```

Run `npm test` before finishing a source change. Without a browser, run everything but the E2E step and say that you skipped it. [CI](.github/workflows/ci.yml) runs the same checks plus a build, with E2E in both Chrome and Firefox.

## Preparing a change

[CONTRIBUTING.md](CONTRIBUTING.md) and the checklist in the [PR template](.github/pull_request_template.md) apply to agents too:

1. **Before you start,** read both.
2. **While you work,** cover every checklist item that applies to the change.
3. **Before you open the PR,** confirm that each applicable item is met. In the PR, say which ones aren't and why. Use the template, and leave its checklist in place.

> 🔺 The source is JavaScript only, and its typings are maintained separately, by hand, in [`index.d.ts`](index.d.ts). ALWAYS update them if your change affects them, and keep the APIs described in the [README](README.md) in sync too. No check catches a mismatch: `npm run test:types` only validates `index.d.ts` itself.

What the checklist doesn't tell you:

- **Changeset:** the command is `npx changeset`; there is no `npm run changeset` script. See [Changesets and releases](#changesets-and-releases) for when one is needed.
- **Prop-types:** the component no longer has any; its typings replace them.
- **Browser compatibility:** Babel compiles the published source but adds no polyfills, so a newer Web API must already be in every supported browser.
- **React compatibility:** only React 19 is installed, locally and in CI. To test React 18, run `npm install --no-save react@18 react-dom@18 && npm run test:unit`, then `npm ci` to restore React 19.
- **SSR:** no test covers it. After `npm run build`, render the component from `dist/` with `renderToString()` from `react-dom/server` in plain Node, where `document` doesn't exist.

## Architecture

**Lifecycle.** The trap is created lazily in `setupFocusTrap()`, the first time the component is `active` _and_ has at least one container element. After that, `componentDidUpdate()` translates changes to `active`, `paused`, and `containerElements` into calls on the same trap instance. Unmounting deactivates it.

**`focusTrapOptions` is read once, in the constructor.** Later changes to the prop don't reach the trap. The one live read is `document`, in `getDocument()`, which the component uses to find the element to return focus to. Reading options once is documented behavior, not a bug to fix in passing.

**Five options are intercepted.** React can move focus (e.g. `autoFocus`) before the trap activates, so the component records the previously focused element and returns focus itself. It always tells `focus-trap` not to. That is why `returnFocusOnDeactivate`, `checkCanReturnFocus`, `onDeactivate`, `onPostDeactivate`, and `clickOutsideDeactivates` go into `this.originalOptions`, with internal handlers standing in for them in `this.internalOptions`. All other options pass straight through.

- A new `focus-trap` option normally needs no code here, and its type comes from `focus-trap`'s `Options`. The exception is anything that affects deactivation or returning focus: check that it still works when `focus-trap` is never the one returning focus.
- To intercept another option, update `internalOptions`, `originalOptions`, _and_ the name check in the constructor's loop.
- Deactivation has two paths: the component calls `deactivateTrap()` (prop change or unmount), or `focus-trap` deactivates itself (Escape or outside click) and calls `handleDeactivate()`. Test both; both end in `handlePostDeactivate()`.

**Child ref.** `render()` clones its single child with a callback ref to get the container element, and must forward to the child's own ref. React 19 keeps that ref in `child.props.ref`, React 18 in `child.ref`; `reactVerMajor` picks one. When `containerElements` is set, the child still renders but isn't the container.

**Strict Mode.** In development, React unmounts and remounts the component right after mounting, reusing the instance. The trap therefore activates, deactivates, and activates again, and consumer callbacks fire each time. `setupFocusTrap()` handles this by reactivating an existing trap; keep that branch working.

**Supported environments.** React 18 and 19, desktop browsers, and server rendering: the constructor and `render()` must not assume `document` exists (see `getDocument()`).

## Testing

- **Jest** (jsdom, React Testing Library) covers props, options, callbacks, refs, and errors. jsdom has no layout, so every trap needs `tabbableOptions.displayCheck: 'none'`. Use the `getTestFocusTrapOptions()` helper, or `tabbable` finds no tabbable nodes and the trap throws.
- **Cypress** covers what needs a real browser: Tab order, clicks outside the trap, and focus return, all through the demo pages. To add a scenario, create `demo/js/demo-<name>.js`, import it in [`demo/js/index.js`](demo/js/index.js), add its `#demo-<name>` container to [`demo/index.html`](demo/index.html), then write the test.
- Strict Mode is only exercised by the `special-element` demo, not by Jest.

### Manually tested demos

Some demos have no automated tests, mainly because Cypress lacks proper tabbing support. They are the ones marked `TEST MANUALLY` in [`demo/js/index.js`](demo/js/index.js), currently the Shadow DOM demo, plus the iframe demo, which isn't marked.

> 🔺 If you change code, ALWAYS test **all** of these demos in a real browser, even if your change seems unrelated to them.

1. Use whatever browser automation MCP you have, such as one for Chrome. If you have none, ask the user to install one so that the demos can be checked.
2. Serve the demos with `npm start`, which builds `dist/` first, and open http://localhost:9966. If you edit the source after that, run `npm run build` and reload the page.
3. In each demo, activate the trap, then go all the way around it in both directions, checking which element has focus after each key. Send real Tab and Shift+Tab key presses through the MCP: events dispatched by page script don't move focus. For focus inside an open shadow root, follow `shadowRoot.activeElement`; a closed one only shows its host. For the iframe, follow `contentDocument.activeElement`.
4. Deactivate the trap and check that focus returns to the button that activated it. The iframe demo is the exception: it removes the iframe on deactivation, so focus ends up on the page's `<body>`.
5. Stop the server.

If the demos still can't be tested, say so in bold in the PR description: `**🔺 The manually tested demos could not be tested.**` The only exception is if the user tells you that they tested the demos themselves. Never claim that they were tested otherwise.

## Code conventions

- `src/` and `test/` are CommonJS; `demo/js/` is ESM.
- Keep both exports, the named `FocusTrap` and the deprecated default, in `src/` and `index.d.ts`.
- ESLint rejects comments that start with `DEBUG`, `FIXME`, or `HACK`.
- Prettier's scripts skip Markdown. Don't reformat `README.md` or `CONTRIBUTING.md` wholesale; neither is Prettier-formatted.

## Changesets and releases

- Changes that affect the published package (source, types, or the `focus-trap` / `tabbable` versions) need a changeset: run `npx changeset`, or add a `.changeset/<name>.md` in the same format. Docs, demo, test, and tooling changes don't.
- Don't edit `CHANGELOG.md` or bump `version` by hand. On `master`, the [release workflow](.github/workflows/release.yml) opens a "Version Packages" PR, and merging that publishes to npm.
- Publishing and updating the hosted demo (the `gh-pages` branch) are maintainer tasks; don't do either unless asked.

## Gotchas

- **The demo uses `dist/`, not `src/`.** With `npm start` running, source edits don't show up until you run `npm run build` in another terminal; the demo then rebundles.
- **Port 9966 is shared with the `focus-trap` repo's demo.** If that server is already running, the E2E scripts will test the wrong site, and fail confusingly. Check that the port is free first.
- **Replacing the child's DOM element while the trap is active** (e.g. with a new `key`) doesn't update the trap. Only a new `containerElements` array does.
