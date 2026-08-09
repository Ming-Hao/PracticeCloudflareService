# CLAUDE.md

Guidance for Claude Code (claude.ai/code) when working in this repository.

## Project overview

URL shortener practice project on Cloudflare Pages: a Vue 3 SPA (`src/`) plus Pages Functions (`functions/`) backed by a D1 (SQLite) database. One frontend route; link history is stored client-side in IndexedDB, encrypted.

## Commands

```bash
npm install
npm run dev         # Vite dev server :5173, proxies /api/* to :8788
npm run build       # vue-tsc --build + production build to dist/
npm run type-check  # vue-tsc --build only
npm run preview
npm test            # bare `node --test` — no glob, so Node's own discovery picks up every *.test.{ts,js}
npm run wrangler:types        # regenerate worker-configuration.d.ts from wrangler.toml
npm run wrangler:types:check  # fail if that file is out of date

node scripts/preview-error-pages.ts --help   # render GET /:code's two error pages to mockups/
```

No lint script is configured.

`worker-configuration.d.ts` is a generated file that is checked in, so type-checking needs no
generation step first. It supplies the Workers globals (`Env`, `EventContext`, `D1Database`,
`Response`) that `functions/` is checked against. Rerun `npm run wrangler:types` after changing a
binding in `wrangler.toml` — nothing does it automatically, and `npm run wrangler:types:check` is
the only thing that notices a stale file. That check compares the hash in the file's header
against what `wrangler.toml` would generate now; it reads none of the declarations below it, and
none of `functions/`. CI runs it on every pull request, ahead of the type check, so forgetting it
locally fails there rather than after deploying. It also covers the less obvious trigger:
upgrading `wrangler` changes the bundled workerd version and makes the file stale on its own.

Running the full stack locally needs **two processes at once**:

```bash
npx wrangler pages dev dist   # functions/ + D1 binding on :8788
npm run dev                   # SPA on :5173
```

The Vite proxy only forwards `/api/*` — `GET /:code` and `DELETE /:code` have to be exercised against `http://localhost:8788` directly.

First-time setup: apply `schema.sql` to the D1 database bound as `DB` in `wrangler.toml`:
`npx wrangler d1 execute shortlink-db --file=schema.sql`.

## Architecture

- **Frontend** — Vite + Vue 3 + vue-router, single route → `src/views/HomeView.vue`, which POSTs to `/api/shorten` and mounts the history UI (`src/components/history/`).
- **Backend** — Pages Functions, file-based routing: `functions/api/shorten.ts` (create), `functions/[code].ts` (`GET` → 302 redirect + click counter, `HEAD` → 200/404 stale-link probe that does not count, `DELETE` → soft-delete via `deleted_at`).
- **Database** — one `links` table (`schema.sql`), accessed through the `env.DB` binding. Always use `.prepare().bind()`; never string-interpolate SQL.
- **Client-side history** — `src/utils/crypto.ts` (PBKDF2 → AES-GCM; `decrypt` returns `null` on wrong password, doesn't throw), `src/utils/historyDb.ts` (IndexedDB, stores encrypted blobs only, `id` is a caller-generated UUID independent of `short_code`), `src/composables/useHistory.ts` (singleton reactive state, memory-only, resets on reload; `useHistory()` resolves through `inject(historyStoreKey, …)` so a test can provide its own store — see Gotchas).
- **Clipboard** — `src/composables/useClipboard.ts` owns the copy state (`copied`, `error`, `copy`), with `writeText` as a parameter so tests can supply a rejecting stub instead of faking `navigator`. It lives outside the component because the project has no component runner and the failure path is the one worth guarding. `src/components/CopyButton.vue` is the labelled `.btn-primary` wrapper around it, used twice in `HomeView.vue`; it emits `error` rather than rendering it, because the two call sites need the message in different places.
- Pages build output dir is `dist` — the same output as the Vite build.

## Authorization model

The server never records who created a link. `delete_token` is returned **only** in the `POST /api/shorten` response and there is no other way to look it up, so the frontend must capture it immediately; possession of that token is the sole authorization check for delete.

Ownership therefore lives entirely client-side: encrypted under a user-chosen password (random salt/IV per record), never persisted, no recovery. The same link can be saved under more than one password, so one local copy can go stale after another deletes the server-side row — the frontend only discovers this reactively, on click (404) or re-delete (idempotent 200). See `removeStaleLocalOnly` / `onLinkClick` in `HistoryItem.vue`.

## Gotchas

Non-obvious constraints. Most of these fail silently when broken.

- **Both timestamp columns are written by hand**, never by SQLite's `CURRENT_TIMESTAMP` — the reason is at both write sites. `schema.sql` still carries `DEFAULT CURRENT_TIMESTAMP` on `created_at`, and rows soft-deleted before this rule keep the old format; neither is migrated, and nothing parses them.
- **`functions/[code].ts` response contract** is deliberate, not incidental. `GET` 404s on an unknown code and drops soft-deleted rows via `deleted_at IS NULL` — a lookup without that filter resurrects deleted links. `DELETE` 404s on an unknown code, 403s on a token mismatch, and answers an already soft-deleted link with an idempotent **200**; the frontend reads that 200 as "this local copy is stale".
- **Click counting** is handed to `context.waitUntil`, not awaited. Tests hitting that route must `await ctx._settle()` before the test DB is disposed, or the background write fails with `ERR_DISPOSED`.
- **`GET` and `HEAD` on `/:code` run the same `short_code` + `deleted_at IS NULL` lookup independently** — changing one without the other makes them disagree on whether a link exists. `HEAD` answering **200** rather than mirroring GET's 302 is what `resolveLinkClick` (`src/utils/linkClick.ts`) depends on: the probe uses fetch's default `redirect: 'follow'`, so a 302 would be followed cross-origin, fail CORS, and reject. RFC 9110 says HEAD should mirror GET, so this reads like a bug worth "fixing". Only the server side is guarded — `code.test.ts` asserts 200 with no `Location`, while `linkClick.test.ts`'s fake fetch never follows a redirect. Changing HEAD to 302 means restoring `redirect: 'manual'` in the same change.
- **Every handler catches its own database faults, and answers in the shape its caller already expects.** Errors a script reads are `Response.json({ error })` — `POST /api/shorten` and `DELETE /:code` — so the frontend can always `await res.json()`. `GET /:code` answers a person with an HTML page — the deliberate exception, so don't "fix" it back to JSON for consistency. `HEAD` carries no body at all, so the rule never reaches it. Uncaught, the rejection reaches the visitor as the platform's own error page — which is what shipped until the catches were added. A new handler owes both halves.
- **`HEAD /:code` answers a database fault with 500, never 404.** A 404 makes `removeStaleLocalOnly` delete the user's local copy of a link that still exists — unrecoverable, since its `delete_token` was returned once.
- **`target_url` stores the raw request string, not `parsedUrl.href`**, so validation and storage look at different strings. Any new check has to run on the raw input, before `new URL()` normalizes away what it was looking for. Normalizing on write would close the gap in one line but rewrites what the user typed — deliberately not done.
- **A file under `functions/` becomes a route by exporting `onRequest*`**, not by where it sits. Wrangler scans every `.ts`/`.js` under `functions/` and matches export names against `onRequest(Get|Post|Put|Patch|Delete|Options|Head)?`; `__tests__/` is not special-cased, it simply exports none. That scan runs with `bundle: false`, so the `miniflare` and `node:fs` imports in the tests are never resolved and never reach the deployment — but a test file that exported an `onRequest*` name would publish a route. The scan does parse every file, so a `.ts` file it cannot parse fails the build.
- **In `functions/__tests__/` and `scripts/`, Workers objects must not be passed straight into `node:` APIs.** Both directories sit in `tsconfig.functions-test.json`, so `worker-configuration.d.ts` and `@types/node` are in scope together, and `URL` is declared by both — the Workers one wins, and it is not assignable to node:fs's `PathLike` (their `searchParams.entries()` iterators differ). `helpers.ts` reads `schema.sql` through `fileURLToPath(new URL(...).href)` for exactly this reason, and `scripts/preview-error-pages.ts` takes `.pathname` off its output `URL` before `mkdirSync` sees it: only a string crosses the boundary. Anything else shared between the two global sets will fail the same way.
- **Raising `PBKDF2_ITERATIONS` is safe; the test suite will not tell you when it stops being safe.** Every fixture builds its identity from the current constant, so a change that derives an existing identity's key from the constant instead of `identity.iterations` passes green and reaches users as "wrong password".
- **Native `<dialog>`** can't rely on the browser's default modal centering — the global `* { margin: 0 }` reset in `src/assets/base.css` overrides it. Center explicitly: `position: fixed; top/left: 50%; transform: translate(-50%, -50%); margin: 0`. `HomeView.vue`'s `.result-dialog` uses `top: 40%` for a deliberate lift above centre — the rest of the recipe still applies.
- **`public/_routes.json`** is hand-written and overrides Wrangler's generated version, which would be `{"include":["/*"],"exclude":[]}` because `functions/[code].ts` is a root-level catch-all — waking a Function once per static asset. Any new path that must reach a Function has to stay out of `exclude`; getting it wrong fails silently, so exercise the route after adding one. The reverse also holds: any static asset path has to stay *in* `exclude`, or it's treated as a `short_code` lookup and 404s instead of serving the file — this is why both `/` and `/index.html` are listed even though they resolve to the same file.
- **`public/_headers`' CSP omits `'unsafe-inline'`**, which only holds because nothing emits inline script or style — no `:style` bindings, no `v-show`, no `<Transition>`, no external fonts or CDNs. Introducing any of those must widen the CSP in the same change. It applies to static responses only; Function responses set their headers in code.
- **Tests** run on Node's built-in runner with type-stripping (no ts-node/vitest). Non-erasable TS syntax — e.g. `constructor(public x: number)` — breaks; keep test-covered classes plain-JS-shaped. The same limit applies to `functions/`, which Node type-strips too — both function tsconfigs set `erasableSyntaxOnly` so the compiler reports it rather than the test run. There is no component runner either, so `.vue` files are untested — but Vue code that only needs an app context still is, without adding one: `createApp({})` works in a DOM-less Node process and `app.runWithContext()` makes `inject` resolvable. That is how `useHistoryInjection.test.ts` runs.
- **IndexedDB tests** run against `fake-indexeddb`. Call `resetIndexedDb()` (`src/utils/__tests__/indexedDbHelpers.ts`) from `beforeEach`, not per test — it's global state a new test can silently forget.
- **`HistoryDbDeps` has exactly two implementations** — the real `historyDb.ts` and `createFakeDb` (`src/utils/__tests__/fakeHistoryDb.ts`). Reuse the fake rather than hand-rolling a third: only these two are under `historyDb.contract.test.ts`. Fix whichever one is wrong — never relax the contract.
- **`useHistory()` only receives a provided store when called at `<script setup>` top level.** Calling it from an event handler silently falls back to the module singleton, so a test's assertions run against the wrong store. All four call sites are top-level; keep it that way.

## Conventions

- Everything is TypeScript, but `functions/` and `src/` are checked as separate projects with different globals: `tsconfig.functions.json` / `tsconfig.functions-test.json` give `functions/` the Workers globals from `worker-configuration.d.ts` and no DOM lib, while `tsconfig.app.json` / `tsconfig.test.json` give `src/` the DOM. Backend code must never be moved under a `src/` project or vice versa — `Response` and `Request` mean different things on each side. `tsconfig.functions-test.json` also covers `scripts/`, the one place that imports `functions/` from Node rather than from workerd; `tsconfig.functions.json` cannot host it, because its `types: []` exists precisely to keep `process` out of deployed code.
- Pages Functions handlers annotate the context parameter (`context: EventContext<Env, 'code', unknown>`) instead of using `PagesFunction`. `PagesFunction` is a function type, so it can only be applied to a `const`, and adopting it would mean rewriting every `export async function onRequest*` as an arrow function. `onRequestPost` in `shorten.ts` could not use it at all — it takes a second parameter as a test seam.
- All code, comments, and user-facing strings in English — do not introduce Traditional Chinese.
- The two marks in `AppFooter.vue` are the **only** icons exempt from the outline convention below: they are the official GitHub and Cloudflare logos (solid, single-path, `fill` rather than `stroke`), so redrawing them as 2px outlines would make them wrong rather than consistent. The Cloudflare cloud also keeps its brand `#f6821f` instead of `currentColor`.
- Reuse `.btn-primary` / `.btn-secondary` / `.btn-icon` / `.btn-reveal` (with `.btn-reveal-label`, the icon-only button that grows a label on hover — both close buttons use it) from `src/assets/buttons.css` (imported globally via `main.css`) instead of redefining button styles in `<style scoped>`. Icons follow the shape used in `HomeView.vue`: 24×24 viewBox, `stroke="currentColor"`, `stroke-width="2"`, `class="btn-icon"`.
- Copy-to-clipboard goes through `useClipboard()`, never re-implemented in a component — the reject-on-denied-permission branch and the 1500 ms reset are easy to get subtly different, and only the composable is tested. `HistoryItem.vue`'s `copyShortUrl` is a known outstanding violation: it hand-copies the whole body, including `COPY_FAILED_MESSAGE` as a string literal. Its button is icon-only so `CopyButton.vue` does not fit, but the composable does; fold it in rather than adding a third copy.
- Before adding a dialog under `src/components/history/`, check whether an existing one can be parameterized. `ConfirmDialog.vue` already doubles as the binary "use current identity vs. save with a new password" prompt, deliberately avoiding a sixth component.
- Destructive/dismissive actions add `.btn-danger` on top of `.btn-secondary`, switching the green hover to a red wash. Reuse it rather than inventing a new red variant.
- Bumping `version` in `package.json` also means adding a matching `## [x.y.z]` entry (with compare link) to `CHANGELOG.md` and creating a `vX.Y.Z` git tag on that commit. The version the UI shows comes from `__APP_VERSION__`, injected by `define` in `vite.config.ts` — never hard-code it in a component.
- **Colours live in `base.css`; `<style scoped>` blocks reference them.** Every colour is measured at 4.5:1 against `--color-background-mute` — the reasoning, the foreground/surface pairs, and the values that failed are documented on the variables themselves. `opacity` is only for transitions, never for a shade. What stays literal is what belongs to one element in one place: `App.vue`'s `#e67e22` heading, `AppFooter.vue`'s Cloudflare `#f6821f`, `HomeView.vue`'s `#3a3a3a` input, the saved-section `#3498db`.
- **This project is dark-only.** `base.css` declares `color-scheme: dark` and has no `prefers-color-scheme` branch, deliberately; `index.html` carries a matching `<meta name="color-scheme">` so the first paint is dark too. There is no palette tier above the semantic variables either — the Vue starter's `--vt-c-*` set existed to be chosen between, and with one theme it only renamed values. Reintroducing a light branch is a whole-project change, not a two-line addition: every value in `base.css` needs a second form, and the literals listed above need auditing (`#2ecc71` sits at 2.08:1 on white, and `#3a3a3a` behind `--color-text` is what made the typed URL invisible before). `errorPage()` in `functions/[code].ts` holds its own copy of these colors and has to change in the same commit — nothing imports across that boundary, and no test compares them. `node scripts/preview-error-pages.ts` renders both pages so the result can be looked at.

## Workflow

- For UI with no visual precedent in the repo (a brand-new drawer, dialog, or page layout), produce a local HTML mockup via the mockup skill and get it approved before editing `src/`. Layout/spacing/color tweaks to existing components don't need this.
- When one change touches styles across two or more `.vue` files, run `/simplify` before wrapping up to consolidate duplicated styles into shared files like `src/assets/buttons.css`.
