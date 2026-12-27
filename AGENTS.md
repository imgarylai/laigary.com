# Project guide for agents

TanStack Start (SSR) blog on Cloudflare Workers. Live at laigary.com — the
production D1 holds real content; never mutate remote data without the owner's
explicit approval (local D1 via `wrangler d1 ... --local` is fair game).

## Commands

```bash
pnpm dev              # vite dev on :3000 (miniflare provides local D1 binding)
pnpm test             # vitest; pnpm lint (oxlint); pnpm format:check (oxfmt)
pnpm build            # vite build (client + workers bundle)
pnpm generate-routes  # tsr generate — run after adding/renaming route files
pnpm typecheck        # tsc --noEmit; gated by CI's Typecheck leg and currently
                      # clean — a new error fails the build, so run it yourself
```

Local D1 schema: `npx wrangler d1 migrations apply laigary-db --local`.

Schema changes: edit `src/db/schema/*` then `pnpm exec drizzle-kit generate
--name <change>` — never hand-write schema migrations (migrations before the
`_baseline` file predate the drizzle-kit snapshot in `migrations/meta/` and
are hand-written history; the baseline itself is a deliberate no-op). Data
backfills go inside the generated file or via `drizzle-kit generate --custom`.

## Workflow

- Branch from `main` (`feat/…`, `fix/…`, `chore/…`); never commit to `main`.
- Conventional Commits enforced by commitlint — subject lowercase, imperative,
  ≤72 chars. PRs rebase-merge; CI (Lint/Format/Test/Build) gates the deploy.
- Merging to `main` auto-deploys to production via Alchemy. The deploy job only
  runs on the `main` ref; `workflow_dispatch` on another branch runs checks
  only (safe way to re-trigger CI when GitHub drops a `pull_request` event).
  PRs get `Deploy (dry run)` — `alchemy run --stage prod`, Alchemy's read-only
  phase — so credential, entrypoint and state-store breakage surfaces before
  merge instead of on `main`. A PR that ADDS an Alchemy resource fails that leg
  ("not found and running in 'read' phase") because prod state has nothing for
  it yet; that one is expected, and the deploy leg creates it on merge.
- Deploy-time dependency trap: alchemy's `safeFetch` does a bare
  `import("undici")` for its fetch dispatcher, but declares undici only as a
  devDependency — so at runtime it resolves through pnpm's hoisted store, and a
  bump elsewhere (jsdom v30 → undici 8) silently handed it a major whose
  dispatcher Node's built-in fetch cannot drive: every Cloudflare API call died
  with `invalid onRequestStart method`. `packageExtensions` in
  pnpm-workspace.yaml pins undici inside alchemy's own `node_modules`; the guard
  is `src/__tests__/infra/alchemy-undici.test.ts`, which fails if resolution
  drifts off the major alchemy develops against.
- lint-staged quirk: a commit whose only staged file is `src/routeTree.gen.ts`
  fails the pre-commit hook (oxlint "no files to lint") — use `--no-verify`.

## Architecture pointers

- Routes: `src/routes/` — `_site/` (public blog, pathless layout), `interview/`
  (notes archive, sharing the public shell), `admin/` (CMS, Cloudflare Access-protected in
  prod only), `api/` (OG image server routes). Server routes use
  `createFileRoute` with `server.handlers`; there is no `createServerFileRoute`.
- Admin RPC authorization: every `createServerFn` in `src/server/admin/`
  must attach `.middleware([requireAdmin])` from `auth.ts`, including reads and
  uploads. `/admin` Access protection alone does not cover `/_serverFn`.
  The middleware verifies the Access assertion header or `CF_Authorization`
  cookie using `jose`; issuer is the configured team domain and audience comes
  from Alchemy's `adminAccess.aud`. Only `import.meta.env.DEV` bypasses auth;
  missing production configuration fails closed. Public RPCs remain public,
  and MCP keeps its separate bearer-token authorization. workers.dev and
  preview URLs are disabled in both Alchemy and Wrangler. Tests in
  `server/admin/rpc-guards.test.ts` guard every admin RPC against omitted auth.
- Data flow: route `loader` → `createServerFn` (`src/server/public.ts`, admin
  mutations in `src/server/admin/`) → query layer (`src/db/queries/`, Drizzle on
  `env.DB` from `cloudflare:workers`).
- Posts and interview notes are near-equivalent content types — same
  title/slug/status/tags/markdown model, same editor (Tiptap), same admin CRUD
  shape. They differ mainly in where they live: posts are standalone at
  `/posts/<slug>` (editor `PostForm`, `src/server/admin/posts.ts`), notes are
  grouped under a section at `/interview/<section>/<slug>` (editor `NoteForm`,
  `src/server/admin/interview.ts`; a note also carries its `sectionId`). When
  you add or change a feature on one (an admin action, a form field, a list
  column), mirror it on the other unless there's a reason not to.
- Publishing is a DATE, not a flag. `published_at` (posts and interview notes)
  is author-set and may be in the future; a row is live only when
  `status = 'published' AND published_at <= now`. That predicate is
  `livePosts()` / `liveNotes()` in `db/queries/_visibility.ts` — every public
  read must use it, including the ones that look incidental (tag counts, the
  sitemap, the ⌘K search, `getAdjacentPosts`' forward link). Miss one and a
  scheduled post leaks through it. `published_at` is non-null for anything
  published (the `publish_date_ordering` migration backfilled it from
  `created_at`, and `resolvePublishedAt` stamps every publish), which is what
  makes a bare `<=` safe. Every listing — public and admin — orders by it, never
  by `updated_at`: a typo fix is not a republish.
- The one publish with no write behind it is a schedule coming due, so nothing
  bumps the content version to retire the edge cache. `getNextScheduledPublishAt`
  caps `s-maxage` at that moment (`edgeCacheControl`, wired in `src/start.ts`).
  A new cache layer over public content has to respect the same bound.
- Caching, two layers, both keyed off ONE call: every content mutation ends
  with `await revalidateContent()` (`src/db/queries/_revalidate.ts`). Miss it
  in a new mutation and the write is invisible for up to a day.
  1. `src/db/queries/_cache.ts` — an isolate-local read-through cache for the
     three queries every request re-ran: `getSiteSettings` (read twice a page,
     by the layout shell and by `pageChrome`) and the two tag aggregates, which
     SQLite answers by scanning the content table and walking the junction. No
     index fixes those — `status = 'published'` matches nearly every row — so
     not recomputing them per request is the only lever. 60s TTL bounds how
     stale another isolate can get. The admin notes pager's total is in here
     too (`adminNoteCount`) — the one admin entry, and a count only, because a
     COUNT examines every row however small the page is. Admin list ROWS still
     read straight through.
  2. `src/start.ts` — a request middleware storing public documents in
     `caches.default`. Cloudflare does not cache a Worker's own responses on
     `Cache-Control` alone. The policy (what may be cached, and the key —
     path, resolved locale, content version, build ID, and an ALLOWLIST of search params)
     is in `src/lib/http-cache.ts`, pure and tested there because the middleware
     itself only runs inside a Worker. Give a public route a new search param
     and you must add it to `CACHE_KEY_PARAMS`, or the edge answers that param
     with the document rendered without it. Verify with
     `curl -s -D - -o /dev/null` twice on a public page; the second should say
     `x-edge-cache: HIT`. Not `curl -I` — that sends HEAD, which is answered
     from the cache but never stores, so it reports MISS forever.

  Every Vite build embeds a fresh `__BUILD_ID__` into the Worker. Document and
  OG cache keys include it so code/style deploys retire old entries even when
  D1's content version stays unchanged. `x-site-build` on public documents
  exposes the serving build for verification; never generate this ID per request.

  Public list pages paginate SERVER-side (`sectionDataImpl`, page size in
  `SECTION_PAGE_SIZE`), and so does the admin notes table
  (`getAdminInterviewNotes`, `ADMIN_NOTES_PAGE_SIZE`) — its search and sort run
  in SQL, keyed off the route's search params via `loaderDeps`. Do not
  reintroduce a `limit: 500` and slice in the browser: that is what made the
  section listing the site's costliest query, and then the notes list after it.
  A LIMIT alone is not the fix — without an index for the ORDER BY, SQLite
  still reads every row to find the newest page. Check `EXPLAIN QUERY PLAN`
  says `USING INDEX` and not `USE TEMP B-TREE FOR ORDER BY`.

  Three lists still load in full and page in the browser (posts, tags,
  sections). That is fine while they are small; the notes table is the one that
  outgrew it. `DataTable` supports both — pass `rowCount` to get the
  server-driven mode.

  Not everything expensive is a query. Admin routes are not edge-cached and
  `defaultPreload: "intent"` runs a loader on every hover, so a cheap loader
  still multiplies: the notes list ran 14k times in 12 hours across the sidebar.
  `defaultPreloadStaleTime` (`src/router.tsx`) is what bounds that, and it is
  safe to keep non-zero because every mutation form calls `router.invalidate()`.

- MCP endpoint (`/mcp`, `src/server/mcp/` + `src/routes/mcp.ts`): stateless
  Streamable HTTP JSON-RPC for AI clients. Read tools are public; write tools
  need `Authorization: Bearer <MCP_ADMIN_TOKEN>` (wrangler secret; unset =
  read-only). New tools go in `src/server/mcp/tools.ts` with a zod validator +
  JSON Schema pair.
- Markdown twin (`<any content page>.md`): appending `.md` to a post, work,
  page or interview-note URL returns that document's stored `content_md` under
  a YAML front matter header. Which paths map to which document is
  `lib/md-path.ts` (pure); the DB reads and the body live in `server/md.ts`.
  It is a REQUEST MIDDLEWARE in `src/start.ts`, not a file route — `/posts/$slug`
  matches `/posts/hello.md` (a param takes the whole segment), so a route would
  never see it, and the router refuses a request whose `Accept` excludes
  `text/html` anyway. Ordered after `edgeCache` so it runs inside it and a
  markdown response is cached exactly like its HTML twin. Every lookup goes
  through the same getters the HTML routes use, so `livePosts()`/`liveNotes()`
  keep drafts and scheduled items out of it — never add a direct select here.
  LIST pages have no markdown source on purpose (`/llms.txt` is the index, and
  it advertises the convention); the HTML pages point at their twin with
  `markdownAlternateLink` in `lib/og-meta.ts`.
- Markdown rendering (`src/lib/markdown.ts`): unified with remark-math → temml
  (MathML, no KaTeX client JS) and rehype-highlight (auto-detect within a
  language subset; ```text marks blocks that must stay uncolored — the corpus
  convention for example output / ASCII diagrams).
- Editor: Tiptap 3 with the OFFICIAL `@tiptap/markdown` bridge. Custom nodes
  need a markdown mapping (`markdownTokenName` / `parseMarkdown` /
  `renderMarkdown` — see `editor/inline-math.ts`) or they serialize as raw HTML
  and pollute stored content.
- OG images (`src/lib/og/`, `src/routes/api/og*`): satori **standalone** entry +
  `init(yoga.wasm)` — the main satori entry runtime-compiles wasm, which workerd
  forbids. Satori is pinned below 0.33 (also in Renovate): its new HarfBuzz
  loader assumes browser globals and dynamically compiles callback Wasm, both
  incompatible with workerd. Run `pnpm build && pnpm test:og` before changing
  this pin; CI renders real PNGs in workerd using an isolated local D1.
  Fonts: bundled Lato TTFs in `src/lib/og/fonts/`; CJK glyphs fetched
  per request from Google Fonts css2 with a Safari 5 UA (forces TTF).
- Public shell: `src/features/public-site/` owns the Gary Lai header, footer,
  three-link navigation and shared search across posts and interview notes.
  `navigation.ts` centralizes Writing → `/posts` until Phase 2 adds `/writing`.
  Public-only `--site-*` tokens in `public-site.css` also scope the legacy
  `--tm-*` aliases; do not move those overrides to `:root` (the admin editor
  still uses the original terminal code/prose theme). Portal content must opt
  into `.public-overlay`. Public defaults to light; admin retains system.
- Styling: Tailwind 4 + `src/features/terminal/terminal.css` (legacy editor/code
  theme) + `src/features/public-site/public-site.css` (public typography).
  Tailwind Typography's decorative `code::before/after` backticks are disabled
  globally in `styles.css` — don't re-enable them.
- i18n: every user-facing string goes through `t()`; add keys to BOTH
  `src/i18n/locales/en.json` and `zh-TW.json`. Enforced by
  `__tests__/i18n/locale-parity.test.ts` — key sets, leaf types and `{placeholder}`
  names must match, and the failure names the offending keys. `getTranslation`
  has no `en` fallback, so a key present in only one file renders as its raw
  dotted path to the reader, not as English.

## Testing conventions

- Tests live in `src/__tests__/`, named `should <behavior> when <condition>`.
- Default vitest environment is node; component tests opt into jsdom with a
  `// @vitest-environment jsdom` first-line directive.
- Query-layer tests run against a real better-sqlite3 DB: call `setupTestDb()`
  from `helpers/test-db` at file top level — it redirects `drizzle-orm/d1` at
  the in-memory DB and wires truncate/close. `cloudflare:workers` is stubbed
  via vitest alias. Mock server functions in component tests — no network, no
  real D1.
- The harness and D1 diverge on transactions, and the harness papers over it.
  D1 has no interactive transactions (`db.transaction()` throws there), so any
  mutation touching more than one table must batch its writes through
  `runBatch` in `db/queries/_db.ts` — its atomic unit is `db.batch()`, which
  D1 runs as one transaction. drizzle's better-sqlite3 driver is the mirror
  image: it has `transaction()` but no `batch()` at all, so `createTestDb()`
  attaches an equivalent that wraps the statements in BEGIN/COMMIT. Without
  that, the harness would run batched writes as separate autocommits and every
  partial-write test would pass for the wrong reason. When you touch this,
  prove the rollback test fails against the unfixed source first.
- Server functions are tested through their exported `*Impl` functions
  (`server/public/*`, `server/admin/*`), never by calling the `createServerFn`
  wrapper: without the Start vite plugin's compile step the wrapper's server
  handler isn't wired and the return value is lost. New server fns follow the
  same split — logic in an exported Impl, wrapper as the one-line validated
  boundary. Those Impl tests run against `setupTestDb()` too, NOT a wholesale
  `vi.mock("@/db/queries")`: a conflict or a not-found is something the query
  layer produces for real, and with it stubbed the assertions decay into
  restating the call you just configured — which is how posts and notes ended
  up testing opposite branches of the same four verbs without either file
  looking incomplete.
- Seed rows through `src/__tests__/factories.ts` (`seedPost`, `seedTag`,
  `seedSection`, `seedNote`, `seedPage`, `seedUpload`) instead of hand-written
  literals; spell out only the fields the test asserts on.
- Structure per describe block: happy-path setup and test first, then the
  error/throw paths (mock one dependency at a time), then isolated helper-fn
  tests for remaining branches.
- Assertion depth: assert the outcome that matters (status, message, `ok`,
  row count, the computed field) — not deep-equals of whole payloads, unless
  computing that value is the function's job.
- Mock hygiene is global, so do NOT hand-roll it per file. `mockReset` and
  `restoreMocks` are on in vitest.config.ts: `vi.fn(impl)` goes back to its
  factory implementation and every `vi.spyOn` is undone between tests. A local
  `vi.clearAllMocks()` is not equivalent — it clears recorded calls but leaves
  implementations installed, which is how a one-off `mockRejectedValue` leaked
  into the next test in #192. Stub a global with `vi.stubGlobal`/`vi.spyOn`
  rather than replacing a built-in wholesale: `{ ...URL }` copies no own
  enumerable properties off a class, so the replacement loses its constructor,
  and `navigator` has none either.
- Test order is shuffled (files and tests both), so a test that leans on a
  sibling running first fails immediately rather than on some future reorder.
  Every run prints its seed; replay one with `--sequence.seed=<n>`. This means
  a test must never depend on declaration order — including "the guard test
  runs after the test that installs the stub".
- `TZ=UTC` is pinned in vitest.config.ts, so assert one exact date. A regex
  spanning two days (`/^2025年7月(19|20)日$/`) hides a real timezone bug rather
  than pinning the behaviour — `toLocaleDateString` reads the system zone.
- Write the fixture so it VIOLATES the property under test. Input that already
  satisfies it makes the assertion unfailable: a year list seeded newest-first
  cannot tell `.sort().reverse()` from no sorting, and `expect(typeof html)` on
  a renderer cannot tell a class rename from anything else. Prove a new test
  fails against the mutation it is meant to catch before trusting it.
- Transient errors (disk I/O, lost connection, disk full — environmental
  failures the public API cannot produce) are the one sanctioned reason to
  mock inside the real-DB harness: `vi.spyOn(harness.db, …)` with
  `mockImplementationOnce` that throws, then `mockRestore()` — one call fails,
  every other test in the file stays on the real database. Never mock to
  fabricate errors the public API can already produce (NOT NULL, UNIQUE —
  trigger those for real).
- Coverage: `pnpm test:coverage` (v8, lcov → Codecov in CI's Test leg; every
  PR gets a diff-coverage comment). `coverage.include` in vitest.config.ts is
  pinned to `src/**/*.{ts,tsx}` and MUST stay pinned: without it v8 measures
  only the modules a run happened to import, so the denominator moves with the
  import graph and a PR that adds one test drops project coverage on files it
  never opened. That was the Codecov drift. Excluded as not-our-unit-to-test:
  `components/ui/**` (vendored), `db/schema/**` (declarative),
  `routeTree.gen.ts` (generated), `src/__tests__/**` (test infra),
  `i18n/I18nProvider.tsx` (context glue, deliberately untested), `router.tsx`
  (Start entry only), `lib/og/render.ts` (its `.wasm` imports resolve in the
  worker build only, so the module cannot load under vitest at all) and
  `routes/design-system.tsx` (noindex styleguide page). Keep that list and the
  `ignore:` list in codecov.yml in sync.
- Routes are NOT excluded. Server handlers need no harness at all — reach them
  at `Route.options.server.handlers` and feed a real `Request`
  (`__tests__/routes/`, `__tests__/server/mcp/route.test.ts`); a UI route's
  `validateSearch` / `head` / `loader` are likewise plain functions on
  `Route.options`.
- Route _components_ need a router, and `__tests__/helpers/router.tsx` is it:
  `renderRoute("/posts?tag=go")` mounts the app over the GENERATED route tree
  with a memory history. It has to be the generated tree — the component's
  `Route.useLoaderData()` / `useSearch()` resolve by route id, and only the
  generated tree carries the real ids. A render therefore also exercises
  `__root` and the pathless layout on the way down. Read the header comment
  before writing one: six `vi.mock` calls are load-bearing (they cannot live
  in the helper — factories are hoisted per file), and `beforeAll(warmRouteTree,
  60_000)` keeps the tree import out of the first test's 5s timeout.
- The two layouts' palette closures ARE covered now
  (`__tests__/routes/layout-palettes.test.tsx`); the note here used to say the
  fake-timer flow deadlocked against the palette's async open. It does — if the
  clock is faked before the dialog mounts. Open the palette on the real clock,
  wait for the shell, and only then fake the clock for the 180ms debounce. Every
  row's `onSelect` is the sole definition of where that row goes, so each is
  asserted against `router.state.location.pathname` after a click.
- The admin route wrappers ARE covered (`__tests__/routes/admin-routes.test.tsx`).
  Two earlier versions of this file excused them: first as "what they render is
  already tested" (false), then as a loader-plus-a-render not worth a router
  (also false — they are where `/admin` declares `noindex`, where the three edit
  routes turn a missing row into `notFound()`, and where `/admin/interview`
  redirects instead of rendering). Loaders and `head` are plain functions off
  `Route.options`; the components go through `renderRoute` like any other.
- `mod+k` under jsdom is CTRL+k, not META+k: react-hotkeys-hook resolves `mod`
  per platform and jsdom's user agent is not an Apple one. A `metaKey` event
  matches nothing, so a toggle test written with it passes for the wrong reason
  in one direction and fails in the other.
- Genuinely not covered, so nobody re-litigates it: `DataTable`'s react-table
  filter callback is unreachable by construction. That is the whole list — the
  dialog cancel buttons and the `PagesListClient` / `SectionsListClient` rows
  used to be on it and were simply untested, cancel included. If you exclude
  something new, say why here in terms that are checkable, and check it first.
- No wall-clock waits around a debounce, in either direction. Install fake
  timers, `await act(() => vi.advanceTimersByTimeAsync(PAST_DEBOUNCE))`, then
  assert with a SYNCHRONOUS `getBy` — `advanceTimersByTimeAsync` flushes the
  pending microtasks, so the search has already settled. See the `typeAndSettle`
  helpers in the link-dialog, command-palette and link-suggestion tests. Never
  mix `findBy`/`waitFor` with fake timers: their polling deadlocks against the
  fake clock. This matters twice over — a real sleep makes the assertion depend
  on runner load, and for a "did NOT fire" assertion two input events inside one
  real debounce window collapse into a single trailing call whether or not the
  gate under test works. It is also what keeps the lcov byte-stable between
  runs: real waits let a varying number of renders land inside the window.
- Hooks ARE tested (jsdom `renderHook` + stubbed rAF/matchMedia — see
  `__tests__/hooks/`); their listener math and cleanup regress like any code.
  Don't chase the last percent: a branch only reachable by mocking what the
  public API can't produce is left uncovered (or, for transient errors, tested
  per the rule above).
- The `createServerFn` wrapper arrows carry
  `/* v8 ignore start -- RPC boundary … */` rather than sitting permanently red.
  Verified, not assumed: calling the fn throws "No Start context found in
  AsyncLocalStorage", and so does its private `__executeServer` — reaching them
  needs both that underscore-prefixed property AND a `Symbol.for(...)` global
  the Start runtime installs, two private contracts of a dependency Renovate
  bumps weekly. Types already catch the realistic slip (a validator's output
  type has to match its Impl's input), and every wrapper is one line over a
  tested Impl. Marking them keeps ~54 permanently unreachable functions out of
  the denominator instead of training everyone to ignore a red number.
- That marker is for the RPC boundary only. Anything else living inside a
  handler should move OUT to an exported `*Impl` instead of being ignored —
  `server/posts.ts` and `server/locale.ts` were both inline, and their paging
  defaults (`limit ?? 100`) and request-key names (`locale`,
  `accept-language`) are real behaviour that fails silently.
- console.error / console.warn FAIL the test that emitted them
  (`__tests__/helpers/console-guard.ts`, installed from `setup.ts`). Vitest 4
  only prints console output for failing tests, so a green run is no evidence of
  a quiet one — the suite was emitting 46 warnings a run and showing none of
  them. No product code writes to those channels, so anything appearing there is
  React, jsdom or a component library reporting a real defect. If a warning IS
  what a test asserts, declare it with `allowConsole(/…/)` and spell the message
  out; do not widen the pattern to shut a class of them up.
- `*.css?url` resolves to `__tests__/stubs/css-url.ts` under vitest
  (`cssUrlStub` in vitest.config.ts). Vite only mints the hashed asset URL in a
  real build, so `styles.css?url` is `""` otherwise and __root renders
  `<link rel="stylesheet" href="">` — an empty `href` React warns about on every
  render. The stub exports `undefined`, NOT a plausible URL: React 19 treats a
  stylesheet link with an href as a suspensey resource and holds the commit
  until it loads, which under jsdom never happens, and every route test then
  renders an empty container.

## TanStack reference (tool-managed)

The block below is generated by TanStack Intent. Before editing TanStack-
related code, run the matching `pnpm dlx @tanstack/intent … load` command to
pull the official guidance for that topic (e.g. `start-core/server-routes`
documents the `server.handlers` route API). Do not hand-edit the block.

<!-- intent-skills:start -->

# TanStack Intent - before editing files, run the matching guidance command.

tanstackIntent:

- id: "@tanstack/devtools#devtools-app-setup"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/devtools#devtools-app-setup"
  for: "Install TanStack Devtools, pick framework adapter (React/Vue/Solid/Preact), register plugins via plugins prop, configure shell (position, hotkeys, theme, hideUntilHover, requireUrlFlag, eventBusConfig). TanStackDevtools component, defaultOpen, localStorage persistence."
- id: "@tanstack/devtools#devtools-marketplace"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/devtools#devtools-marketplace"
  for: "Publish plugin to npm and submit to TanStack Devtools Marketplace. PluginMetadata registry format, plugin-registry.ts, pluginImport (importName, type), requires (packageName, minVersion), framework tagging, multi-framework submissions, featured plugins."
- id: "@tanstack/devtools#devtools-plugin-panel"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/devtools#devtools-plugin-panel"
  for: "Build devtools panel components that display emitted event data. Listen via EventClient.on(), handle theme (light/dark), use @tanstack/devtools-ui components. Plugin registration (name, render, id, defaultOpen), lifecycle (mount, activate, destroy), max 3 active plugins. Two paths: Solid.js core with devtools-ui for multi-framework support, or framework-specific panels."
- id: "@tanstack/devtools#devtools-production"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/devtools#devtools-production"
  for: "Handle devtools in production vs development. removeDevtoolsOnBuild, devDependency vs regular dependency, conditional imports, NoOp plugin variants for tree-shaking, non-Vite production exclusion patterns."
- id: "@tanstack/devtools-event-client#devtools-bidirectional"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/devtools-event-client#devtools-bidirectional"
  for: "Two-way event patterns between devtools panel and application. App-to-devtools observation, devtools-to-app commands, time-travel debugging with snapshots and revert. structuredClone for snapshot safety, distinct event suffixes for observation vs commands, serializable payloads only."
- id: "@tanstack/devtools-event-client#devtools-event-client"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/devtools-event-client#devtools-event-client"
  for: "Create typed EventClient for a library. Define event maps with typed payloads, pluginId auto-prepend namespacing, emit()/on()/onAll()/onAllPluginEvents() API. Connection lifecycle (5 retries, 300ms), event queuing, enabled/disabled state, SSR fallbacks, singleton pattern. Unique pluginId requirement to avoid event collisions."
- id: "@tanstack/devtools-event-client#devtools-instrumentation"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/devtools-event-client#devtools-instrumentation"
  for: "Analyze library codebase for critical architecture and debugging points, add strategic event emissions. Identify middleware boundaries, state transitions, lifecycle hooks. Consolidate events (1 not 15), debounce high-frequency updates, DRY shared payload fields, guard emit() for production. Transparent server/client event bridging."
- id: "@tanstack/devtools-vite#devtools-vite-plugin"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/devtools-vite#devtools-vite-plugin"
  for: "Configure @tanstack/devtools-vite for source inspection (data-tsd-source, inspectHotkey, ignore patterns), console piping (client-to-server, server-to-client, levels), enhanced logging, server event bus (port, host, HTTPS), production stripping (removeDevtoolsOnBuild), editor integration (launch-editor, custom editor.open). Must be FIRST plugin in Vite config. Vite ^6 || ^7 only."
- id: "@tanstack/react-start#lifecycle/migrate-from-nextjs"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/react-start#lifecycle/migrate-from-nextjs"
  for: "Step-by-step migration from Next.js App Router to TanStack Start: route definition conversion, API mapping, server function conversion from Server Actions, middleware conversion, data fetching pattern changes."
- id: "@tanstack/react-start#react-start"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/react-start#react-start"
  for: "React bindings for TanStack Start: createStart, StartClient, StartServer, React-specific imports, re-exports from @tanstack/react-router, full project setup with React, useServerFn hook."
- id: "@tanstack/react-start#react-start/server-components"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/react-start#react-start/server-components"
  for: "Implement, review, debug, and refactor TanStack Start React Server Components in React 19 apps. Use when tasks mention @tanstack/react-start/rsc, renderServerComponent, createCompositeComponent, CompositeComponent, renderToReadableStream, createFromReadableStream, createFromFetch, Composite Components, React Flight streams, loader or query owned RSC caching, router.invalidate, structuralSharing: false, selective SSR, stale names like renderRsc or .validator, or migration from Next App Router RSC patterns. Do not use for generic SSR or non-TanStack RSC frameworks except brief comparison."
- id: "@tanstack/router-core#router-core"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/router-core#router-core"
  for: "Framework-agnostic core concepts for TanStack Router: route trees, createRouter, createRoute, createRootRoute, createRootRouteWithContext, addChildren, Register type declaration, route matching, route sorting, file naming conventions. Entry point for all router skills."
- id: "@tanstack/router-core#router-core/auth-and-guards"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/router-core#router-core/auth-and-guards"
  for: "Route protection with beforeLoad, redirect()/throw redirect(), isRedirect helper, authenticated layout routes (\_authenticated), non-redirect auth (inline login), RBAC with roles and permissions, auth provider integration (Auth0, Clerk, Supabase), router context for auth state."
- id: "@tanstack/router-core#router-core/code-splitting"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/router-core#router-core/code-splitting"
  for: "Automatic code splitting (autoCodeSplitting), .lazy.tsx convention, createLazyFileRoute, createLazyRoute, lazyRouteComponent, getRouteApi for typed hooks in split files, codeSplitGroupings per-route override, splitBehavior programmatic config, critical vs non-critical properties."
- id: "@tanstack/router-core#router-core/data-loading"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/router-core#router-core/data-loading"
  for: "Route loader option, loaderDeps for cache keys, staleTime/gcTime/ defaultPreloadStaleTime SWR caching, pendingComponent/pendingMs/ pendingMinMs, errorComponent/onError/onCatch, beforeLoad, router context and createRootRouteWithContext DI pattern, router.invalidate, Await component, deferred data loading with unawaited promises."
- id: "@tanstack/router-core#router-core/navigation"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/router-core#router-core/navigation"
  for: "Link component, useNavigate, Navigate component, router.navigate, ToOptions/NavigateOptions/LinkOptions, from/to relative navigation, activeOptions/activeProps, preloading (intent/viewport/render), preloadDelay, navigation blocking (useBlocker, Block), createLink, linkOptions helper, scroll restoration, MatchRoute."
- id: "@tanstack/router-core#router-core/not-found-and-errors"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/router-core#router-core/not-found-and-errors"
  for: "notFound() function, notFoundComponent, defaultNotFoundComponent, notFoundMode (fuzzy/root), errorComponent, CatchBoundary, CatchNotFound, isNotFound, NotFoundRoute (deprecated), route masking (mask option, createRouteMask, unmaskOnReload)."
- id: "@tanstack/router-core#router-core/path-params"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/router-core#router-core/path-params"
  for: "Dynamic path segments ($paramName), splat routes ($ / \_splat), optional params ({-$paramName}), prefix/suffix patterns ({$param}.ext), useParams, params.parse/stringify, pathParamsAllowedCharacters, i18n locale patterns."
- id: "@tanstack/router-core#router-core/search-params"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/router-core#router-core/search-params"
  for: "validateSearch, search param validation with Zod/Valibot/ArkType adapters, fallback(), search middlewares (retainSearchParams, stripSearchParams), custom serialization (parseSearch, stringifySearch), search param inheritance, loaderDeps for cache keys, reading and writing search params."
- id: "@tanstack/router-core#router-core/ssr"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/router-core#router-core/ssr"
  for: "Non-streaming and streaming SSR, RouterClient/RouterServer, renderRouterToString/renderRouterToStream, createRequestHandler, defaultRenderHandler/defaultStreamHandler, HeadContent/Scripts components, head route option (meta/links/styles/scripts), ScriptOnce, automatic loader dehydration/hydration, memory history on server, data serialization, document head management."
- id: "@tanstack/router-core#router-core/type-safety"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/router-core#router-core/type-safety"
  for: "Full type inference philosophy (never cast, never annotate inferred values), Register module declaration, from narrowing on hooks and Link, strict:false for shared components, getRouteApi for code-split typed access, addChildren with object syntax for TS perf, LinkProps and ValidateLinkOptions type utilities, as const satisfies pattern."
- id: "@tanstack/router-plugin#router-plugin"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/router-plugin#router-plugin"
  for: "TanStack Router bundler plugin for route generation and automatic code splitting. Supports Vite, Webpack, Rspack, and esbuild. Configures autoCodeSplitting, routesDirectory, target framework, and code split groupings."
- id: "@tanstack/start-client-core#start-core"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/start-client-core#start-core"
  for: "Core overview for TanStack Start: tanstackStart() Vite plugin, getRouter() factory, root route document shell (HeadContent, Scripts, Outlet), client/server entry points, routeTree.gen.ts, tsconfig configuration. Entry point for all Start skills."
- id: "@tanstack/start-client-core#start-core/auth-server-primitives"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/start-client-core#start-core/auth-server-primitives"
  for: "Server-side authentication primitives for TanStack Start: session cookies (HttpOnly, Secure, SameSite, \_\_Host- prefix), session read/issue/destroy via createServerFn and middleware, OAuth authorization-code flow with state and PKCE, password-reset enumeration defense, CSRF for non-GET RPCs, rate limiting auth endpoints, session rotation on privilege change. Pairs with router-core/auth-and-guards for the routing side."
- id: "@tanstack/start-client-core#start-core/deployment"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/start-client-core#start-core/deployment"
  for: "Deploy to Cloudflare Workers, Netlify, Vercel, Node.js/Docker, Bun, Railway. Selective SSR (ssr option per route), SPA mode, static prerendering, ISR with Cache-Control headers, SEO and head management."
- id: "@tanstack/start-client-core#start-core/execution-model"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/start-client-core#start-core/execution-model"
  for: "Isomorphic-by-default principle, environment boundary functions (createServerFn, createServerOnlyFn, createClientOnlyFn, createIsomorphicFn), ClientOnly component, useHydrated hook, import protection, dead code elimination, environment variable safety (VITE\_ prefix, process.env)."
- id: "@tanstack/start-client-core#start-core/middleware"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/start-client-core#start-core/middleware"
  for: "createMiddleware, request middleware (.server only), server function middleware (.client + .server), context passing via next({ context }), sendContext for client-server transfer, global middleware via createStart in src/start.ts, middleware factories, method order enforcement, fetch override precedence."
- id: "@tanstack/start-client-core#start-core/server-functions"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/start-client-core#start-core/server-functions"
  for: "createServerFn (GET/POST), validator (Zod or function), useServerFn hook, server context utilities (getRequest, getRequestHeader, setResponseHeader, setResponseStatus), error handling (throw errors, redirect, notFound), streaming, FormData handling, file organization (.functions.ts, .server.ts)."
- id: "@tanstack/start-client-core#start-core/server-routes"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/start-client-core#start-core/server-routes"
  for: "Server-side API endpoints using the server property on createFileRoute, HTTP method handlers (GET, POST, PUT, DELETE), createHandlers for per-handler middleware, handler context (request, params, context), request body parsing, response helpers, file naming for API routes."
- id: "@tanstack/start-server-core#start-server-core"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/start-server-core#start-server-core"
  for: "Server-side runtime for TanStack Start: createStartHandler, request/response utilities (getRequest, setResponseHeader, setCookie, getCookie, useSession), three-phase request handling, AsyncLocalStorage context."
- id: "@tanstack/virtual-file-routes#virtual-file-routes"
  run: "pnpm dlx @tanstack/intent@latest load @tanstack/virtual-file-routes#virtual-file-routes"
  for: "Programmatic route tree building as an alternative to filesystem conventions: rootRoute, index, route, layout, physical, defineVirtualSubtreeConfig. Use with TanStack Router plugin's virtualRouteConfig option."

<!-- intent-skills:end -->
