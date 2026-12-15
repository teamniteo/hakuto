# Scaffold Migration Registry

One entry per plugin version that shipped a scaffold change existing sites may need to apply
by hand. Read only the entries **newer than the site's `last_synced_plugin_version`** — this
file grows with every release and reading it end to end is wasted context.

Entries are listed oldest first.

Every **Detect:** block answers one question: *has this migration been applied?* It exits 0
(all markers present) only when the site is in the post-migration state. Guard every negated
grep with `test -f` — `! grep -q … missing-file` succeeds, which would report a migration as
applied on a site that never had the file.

## Contents

- [0.1.2 — Unpic/WebP image service](#012-unpicwebp-image-service)
- [0.1.10 — Agent annotate dev toolbar](#0110-agent-annotate-dev-toolbar)
- [0.4.0 — Drop Unpic, return to Astro's sharp service](#040-drop-unpic-return-to-astros-sharp-service)
- [0.7.0 — SEO/agent-surface fixes (three live defects)](#070-seoagent-surface-fixes-three-live-defects)
- [0.10.0 — WebMCP on by default, backed by Pagefind](#0100-webmcp-on-by-default-backed-by-pagefind)
- [0.16.0 — Worker passes `env` to handlers; CLAUDE.md restructure](#0160-worker-passes-env-to-handlers-claudemd-restructure)
- [0.17.0 — AGENTS.md is the instruction file](#0170-agentsmd-is-the-instruction-file)
- [0.18.0 — No CLAUDE.md](#0180-no-claudemd)
- [0.21.0 — Favicon tags on Astro 7, sitemap lastmod, AI-crawler policy](#0210-favicon-tags-on-astro-7-sitemap-lastmod-ai-crawler-policy)
- [0.24.0 — Content dates from frontmatter, not git](#0240-content-dates-from-frontmatter-not-git)
- [0.26.0 — Permanent trailing-slash redirects](#0260-permanent-trailing-slash-redirects)
- [0.27.0 — Trailing-slash rules before wildcard rules](#0270-trailing-slash-rules-before-wildcard-rules)
- [0.28.0 — Prerendering, page transitions, text wrapping, WebMCP return values](#0280-prerendering-page-transitions-text-wrapping-webmcp-return-values)
- [0.30.0 — Version control follows the project](#0300-version-control-follows-the-project)
- [0.33.0 — GitHub Actions lockfile](#0330-github-actions-lockfile)
- [0.34.0 — WebP photos](#0340-webp-photos)

---

### 0.1.2 — Unpic/WebP image service

**Detect:** superseded by 0.4.0, which removed Unpic. Only reachable if 0.4.0's markers fail.
```sh
grep -q '"@unpic/astro"' package.json          # present ⇒ site is at 0.1.2, not 0.4.0
```

Apply from scaffold when not heavily customized:
- `astro.config.mjs`
- `package.json`
- `bun.lock`
- `CLAUDE.md`
- any scaffold page examples that still show `formats={['avif', 'webp']}`

> ⚠️ **Superseded by 0.4.0** — Unpic was removed. Only `formats={['webp']}` and
> the native-`<img>` SVG rule still stand.

Manual edits for customized sites:
- set Cloudflare adapter image service to `imageService: "custom"`
- change local raster `<Picture>` usage to `formats={['webp']}`. `fallbackFormat` is **per-source-format**: **set `fallbackFormat="webp"` on `.webp`/`.avif` sources** — neither is in Astro's `specialFormatsFallback`, so omitting it ships a PNG fallback — and omit it on `.jpg`/`.jpeg`/`.gif`/`.svg`, which already fall back to themselves. On `.png` it is optional (setting it halves the emitted files; the old `ENOENT` failure is fixed in Astro >= 6.4)
- render imported SVG assets with native `<img src={asset.src} width={asset.width} height={asset.height}>`

After applying:
- run `bun install` if `package.json` or `bun.lock` changed
- run `bun run build`
- verify optimized Astro image assets are real WebP files and no AVIF files are emitted


### 0.1.10 — Agent annotate dev toolbar

**Detect:**
```sh
grep -q '"astro-agent-annotate"' package.json &&
  ! grep -q '"astro-grab"' package.json
```

Apply from scaffold when not heavily customized:
- `astro.config.mjs`
- `package.json`
- `bun.lock`
- `src/layouts/Layout.astro`

Manual edits for customized sites:
- remove `astro-grab`
- add `astro-agent-annotate`
- enable `devToolbar` only in development
- register `astroAgentAnnotate()` only when the dev toolbar is enabled

After applying:
- run `bun install` if `package.json` or `bun.lock` changed
- clear stale Vite/Astro caches with `rm -rf .astro/vite node_modules/.vite` if dev reports missing `virtual:astro:*` modules
- run `bun run build`
- run `bun run dev` and verify the toolbar shows `Agent Annotate`

---


### 0.4.0 — Drop Unpic, return to Astro's sharp service

Unpic ignored the `widths` prop, turned `width`/`height` into inline styles that
overrode Tailwind classes, and emitted `style="[object Object]"` on content-collection
images. Sites carrying it should expect broken markup and oversized ladders until
this migration is applied.

**Detect:**
```sh
test -f package.json &&
  ! grep -q '"@unpic/astro"' package.json &&
  grep -q 'imageService: *"custom"' astro.config.mjs
```

Apply from scaffold when not heavily customized:
- `astro.config.mjs`
- `package.json`
- `bun.lock`
- `CLAUDE.md`
- `src/index.css`

Manual edits for customized sites:
- remove `@unpic/astro` from `package.json`, then `bun install`
- remove the `import { imageService } from "@unpic/astro/service"` line
- **delete the `image: { service: … }` key entirely** — Astro's schema default is
  already `astro/assets/services/sharp`
- keep `imageService: "custom"` on the Cloudflare adapter. Do **not** switch to
  `"compile"`: on adapter v13 that returns the workerd service unconditionally,
  and on v14 `hasUserImageService()` explicitly excludes sharp, so sharp is
  replaced either way
- delete any `.img-uncap` (or other `max-width: none !important`) image utility
  from `src/index.css` **and every class list that uses it**
- add `w-full` to images that were relying on unpic's inline `width:100%` to fill
  their container — otherwise they shrink to their `width` prop
- add `widths={[W, W * 2]}` to every `<Image>`/`<Picture>` that has a `sizes` but
  no `widths`; without it Astro emits no `srcset` at all and `sizes` is inert
- drop `height` where it disagrees with the source's aspect ratio and CSS already
  crops (`object-cover`) — sharp resizes with `fit: cover`, so a mismatch crops
- if a rehype plugin right-sizes markdown images, give it a `widths` ladder too

`wrangler.toml` defaults changed in the same release (commit `cdc738b`) — review by hand, since
`wrangler.toml` is always customized (`name`, routes):
- `compatibility_flags = ["nodejs_compat"]` was **removed**. Nothing in the scaffold worker
  imports Node built-ins. Drop the flag unless the site's own worker code (or a dependency it
  bundles) needs `node:*` modules — removing it there breaks the worker at runtime.
- `compatibility_date` bumped to `2026-06-24`, and `workers_dev = true` added explicitly.

After applying:
- run `bun run build`, then grep `dist/` for `style="[object Object]"`, `url=` and
  `format=` on `<img>` — all three should be gone
- watch for images that visually shrank (the missing `w-full` case) and for any
  `<img>`/`<source>` that now ships a single candidate (the missing `widths` case)


### 0.7.0 — SEO/agent-surface fixes (three live defects)

Every site built before 0.7.0 carries all three. They are silent — no build error, no
deploy error — so nothing surfaces them except an audit.

**Detect:** all four must hold — each corresponds to one of the defects.
```sh
test -f worker/problem.js &&                    # typed worker errors
  test -f src/pages/robots.txt.ts &&            # Sitemap line from context.site
  test -f package.json &&
  ! grep -q '"astro-seo-schema"' package.json &&  # JSON-LD not entity-escaped
  test -f public/_headers &&
  ! grep -qE '^/$' public/_headers              # no rule scoped to the bare `/`
```

Apply from scaffold when not heavily customized:
- `public/_headers`
- `src/pages/robots.txt.ts` (new)
- `src/components/Schema.astro` (new)
- `src/layouts/Layout.astro`
- `astro.config.mjs`
- `package.json`

Manual edits for customized sites:

1. **`_headers`: move every site-wide rule under `/*`.** A rule scoped to the literal `/`
   is an exact path match, so the headers reach the homepage and nothing else. Fold the
   `Link` and `Content-Signal` lines into the `/*` block and delete the `/` stanza. Add
   `Strict-Transport-Security` and `X-Frame-Options` while there.
2. **Delete `public/robots.txt`, add `src/pages/robots.txt.ts`.** The static file has no
   `Sitemap:` line and `@astrojs/sitemap` does not write one, so the site ships without it.
   The endpoint reads `context.site` and always names the real host. Deleting the `public/`
   file is required — it would otherwise collide with the route.
3. **Replace `astro-seo-schema` with `src/components/Schema.astro`.** Its
   `safeJsonLdReplacer` HTML-escapes `& < > " '` inside JSON string values, and
   `<script type="application/ld+json">` is a raw-text element that is never entity-decoded
   — so every apostrophe in the site's own copy reaches consumers as a literal `&apos;`.
   Update the `Layout.astro` import and drop the dependency. The `schema` prop API is
   unchanged, so no page code changes.
4. **Set `build.inlineStylesheets: "auto"`** if it was forced to `"always"`.
5. Optional: pass `feedUrl` from blog routes for RSS autodiscovery (new `Layout` prop).

Agent-readiness surfaces added in the same release (apply if the site is graded by an
agent-readiness scanner, or just to bring it level with the scaffold):

6. **`worker/problem.js`** (new) — RFC 9457 `application/problem+json` errors. `worker/index.js`
   now returns typed errors through it instead of plain-text `'Not Found'` / `'Internal Server
   Error'`. Point existing route handlers at `problem()` too so the shape is consistent.
7. **`src/lib/site.ts` + `src/lib/schema.ts`** (new) — `SITE_NAME` / `SITE_DESCRIPTION` moved
   out of `Layout.astro`, joined by `SITE_CONTACT`, feeding `Organization` + `WebSite` JSON-LD
   on the homepage. Sites with their own schema module should merge rather than adopt this
   wholesale; sites with none get an identity type they were missing.
8. **`src/pages/404.astro`** — adds a "Where to look next" list pointing at `/`,
   `/sitemap-index.xml` and `/llms.txt`. Adapt the list to the site's real sections.
9. **`public/llms.txt`** — adds a `## When to use this` section, and drops the `/docs/` Key
   Pages line that 404s on sites without a docs section. If the site's `llms.txt` is already
   written, add the section by hand rather than overwriting the file.

After applying:
- run `bun install` (`package.json` changed)
- run `bun run build`, then confirm `dist/client/robots.txt` has a `Sitemap:` line with the
  production host, and that no built page contains `&apos;` inside a JSON-LD block
- **Redeploy.** The JSON-LD and header fixes only take effect on the live site after a deploy.
- Verify headers with `curl -sI <origin>/some/inner/page/` — **not** `curl -sI <origin>/`.
  The homepage passes even with the bug present.

### 0.10.0 — WebMCP on by default, backed by Pagefind

Sites built before 0.10.0 ship `ENABLE_WEBMCP = false` in `src/layouts/Layout.astro`, so the
`search-site` / `get-page-content` / `navigate` tools never register. The old comment said the
search tool needed a search integration first — that was wrong: `pagefind()` is in every
site's `astro.config.mjs`, so `astro build` always writes `dist/client/pagefind/`, search page
or not. The tools also returned bare objects instead of MCP `CallToolResult`s, and only looked
at `navigator.modelContext` — the spec has since moved to `document.modelContext`.

**Detect:** either marker means the migration is applied — the flag is on, or the block was
updated to the new registry lookup (sites that deliberately keep tools off still get the
`document.modelContext` code).
```sh
grep -q 'ENABLE_WEBMCP = true' src/layouts/Layout.astro ||
  grep -q 'document.modelContext' src/layouts/Layout.astro
```

Apply from scaffold when not heavily customized:
- `src/layouts/Layout.astro`

Manual edits for customized sites — in the `ENABLE_WEBMCP` block of `Layout.astro`:

1. **Flip `ENABLE_WEBMCP` to `true`.** No other wiring is needed; the Pagefind index already
   exists in every production build.
2. **Resolve the registry from either global**:
   `document.modelContext || navigator.modelContext`, and bail unless `registerTool` is a
   function. Shipping implementations are split across the two spellings.
3. **Return MCP `CallToolResult` objects** — `{ content: [{ type: "text", text }] }`, not the
   raw result object. Agents that follow the spec discard anything else. The scaffold does
   this through a small `reply()` helper.
4. **Make `search-site` useful**: cache the `pagefind.js` import (but not a failed one), take
   an optional `limit` (1–20, default 5), absolutize `r.url` against
   `window.location.origin`, and strip Pagefind's `<mark>` tags out of the excerpt.
5. **Constrain `navigate` to the same origin.** The old version assigned
   `window.location.href` from the raw argument, which let an agent be steered off-site.

Sites that deliberately do not want to expose tools to agents keep `ENABLE_WEBMCP = false` —
that is now the only reason to leave it off.

After applying:
- run `bun run build`, then `grep -c search-site dist/client/index.html` (expect a hit)
- the tools are inert on `astro dev` — `/pagefind/` only exists in a build, so verify on a
  deploy preview

---

### 0.16.0 — Worker passes `env` to handlers; CLAUDE.md restructure

Before 0.16.0, `worker/index.js` called route handlers as `handler(request, ctx)`, so no
handler could reach `wrangler.toml` `[vars]`, secrets or bindings. It now calls
`handler(request, env, ctx)`. The shipped `worker/README.md` and `CLAUDE.md` also claimed
`bun run dev` runs the worker "1:1 with production" — it doesn't: dev is plain `astro dev`
with the Cloudflare adapter disabled, so `/~/*` routes 404 there. Worker routes run under
`bun run preview` (build + `wrangler dev` on `127.0.0.1:8787`) and in production.

**Detect:** the entry point passes `env` through.
```sh
test -f worker/index.js &&
  grep -q 'handler(request, env, ctx)' worker/index.js
```

Apply from scaffold when not heavily customized:
- `worker/index.js` — only if `ROUTES` is still empty; otherwise edit by hand (below)
- `worker/README.md`
- `CLAUDE.md`

Manual edits for customized sites:

1. **Update the call in `worker/index.js`** to `return await handler(request, env, ctx);`.
2. **Update every registered handler's signature** in the same change — `(request, ctx)` →
   `(request, env, ctx)`. A handler left on the old signature receives `env` in its `ctx`
   parameter, so `ctx.waitUntil(…)` throws `TypeError: ctx.waitUntil is not a function` and
   the route returns a 500. Grep for them:
   `grep -rnE 'export (async )?function \w+\(request, ctx\)' worker/`. Handlers declared as
   `(request)` alone need no change.
3. **`worker/README.md`** — replace with the scaffold copy unless the site documented its own
   routes there; at minimum, correct any "`bun run dev` runs the worker" / "don't use
   `wrangler dev`" text to point at `bun run preview`.
4. **`CLAUDE.md`** was restructured and roughly halved — image internals, the agent-readiness
   table, unshallow deploy steps and adapter internals moved into the `hakuto-review`,
   `seo-audit` and `prelaunch-checklist` skill references. An uncustomized copy fast-forwards
   cleanly. If the site's copy is customized, port at least these corrections:
   - `bun run dev` has no worker or adapter; test `/~/` routes with `bun run preview`.
   - `.tsx` is correct for interactive islands (compound components, forms); pages, layouts
     and static sections stay `.astro`. Static shadcn use needs no client directive.
   - `AGENTS.md` is regenerated by every build — never hand-edit it. (Superseded by 0.17.0:
     `AGENTS.md` now holds the rules, and only its `page_summary` block is regenerated.)
   - Prerendered constants live in `src/lib/site.ts`, not `src/config.ts`.
5. **Project Plan** — if `CLAUDE.md` still ends with a `## Project Plan` section, move it to
   `site-specification.md` under `## Project Plan` before taking the new `CLAUDE.md`, or the
   replace deletes it.

After applying:
- run `bun run preview` and request each `/~/` route — expect the handler's response, not a
  `route_not_found` problem body or a 500
- for a handler that uses `ctx.waitUntil`, check the `bun run preview` terminal for
  `ctx.waitUntil is not a function`

---

### 0.17.0 — AGENTS.md is the instruction file

Before 0.17.0 the site's agent rules lived in `CLAUDE.md`, and `AGENTS.md` held nothing but
the page index `@nuasite/agent-summary` writes on every build. Codex and other agents read
`AGENTS.md`, so they never saw the rules. Now `AGENTS.md` carries the full rules, followed by a
`## Page index` heading and the generated `page_summary` block at the very end, and
`CLAUDE.md` is a stub whose first line is `@AGENTS.md`.

The build only rewrites the block — it replaces from the first occurrence of the opening tag
to the closing tag and preserves everything else, appending a block if none exists. So never
write the opening tag in angle brackets anywhere above the block: the next build would replace
everything from that mention down.

Claude Code v2.1.277+ reads `AGENTS.md` natively, but by default only when no `CLAUDE.md` or
`CLAUDE.local.md` exists, and older or restricted sessions read `CLAUDE.md` only. The
`@AGENTS.md` import covers every case and never loads the file twice. A symlink is not used:
Claude Code's Edit/Write refuse to write through one, and Windows checkouts break it.

**Detect:** `CLAUDE.md` is the stub and `AGENTS.md` carries the rules and the block. Superseded
by 0.18.0, which deletes the stub — if 0.18.0's markers pass, treat this one as applied too.
```sh
test -f CLAUDE.md && grep -qx '@AGENTS.md' CLAUDE.md &&
  test -f AGENTS.md && grep -q '^<page_summary>' AGENTS.md &&
  grep -q '^## Mandatory Workflow' AGENTS.md
```

Apply from scaffold when not heavily customized:
- `AGENTS.md` — the rules from the scaffold, but keep the site's own `page_summary` block at
  the end (never copy the scaffold's, which indexes the demo pages)
- `CLAUDE.md`

Manual edits for customized sites — do these in order, before replacing `CLAUDE.md`:

1. **Move the rules.** Insert the site's current `CLAUDE.md` content — customizations included
   — into `AGENTS.md` above the existing `page_summary` block. If the site's `CLAUDE.md` is an
   uncustomized older scaffold copy, use the current scaffold `AGENTS.md` rules instead and
   port only the site's own additions. Add a `## Page index` heading directly above the block.
2. **Project Plan** — if the content still has a `## Project Plan` section, move it to
   `site-specification.md` under `## Project Plan` instead of into `AGENTS.md`.
3. **Fix self-references** in the moved text: "this CLAUDE.md" → "this AGENTS.md", and any
   "`AGENTS.md` is regenerated, never hand-edit it" → only its `page_summary` block is
   regenerated. Make sure no line above the block contains the opening tag in angle brackets.
4. **Replace `CLAUDE.md`** with the scaffold stub. Claude-Code-only notes, if the site has any,
   go below the `@AGENTS.md` line. (From 0.18.0 the scaffold has no stub: delete `CLAUDE.md`
   instead and put those notes in `AGENTS.md` — see the 0.18.0 entry.)
5. A `CLAUDE.local.md` needs no change — Claude Code loads it alongside `CLAUDE.md`, and the
   stub's import still brings in `AGENTS.md`.

After applying:
- `grep -c '<page_summary>' AGENTS.md` — expect exactly `1`
- run `bun run build`, then `git diff AGENTS.md` — only lines inside the block may change

---

### 0.18.0 — No CLAUDE.md

The scaffold no longer ships the `CLAUDE.md` import stub. Claude Code reads `AGENTS.md`
natively when no `CLAUDE.md` exists, so the stub only added a second file to keep in step.
Apply the 0.17.0 migration first if the site's rules still live in `CLAUDE.md`.

**Detect:** no `CLAUDE.md`, and `AGENTS.md` carries the rules and the block.
```sh
test ! -e CLAUDE.md &&
  test -f AGENTS.md && grep -q '^<page_summary>' AGENTS.md &&
  grep -q '^## Mandatory Workflow' AGENTS.md
```

Manual edits:

1. **Claude-Code-only notes.** If the site's `CLAUDE.md` has anything below the `@AGENTS.md`
   line besides the scaffold comment, move it into `AGENTS.md` above the `page_summary` block.
2. **Delete `CLAUDE.md`** (`git rm CLAUDE.md`). A `CLAUDE.local.md` would again stop Claude Code
   reading `AGENTS.md` by default, so fold any such file into `AGENTS.md` too.
3. Fix any remaining mention of `CLAUDE.md` in the site's `README.md` or comments.

After applying:
- start a fresh Claude Code session in the site and ask what the Mandatory Workflow is — it
  should answer from `AGENTS.md`

---

### 0.21.0 — Favicon tags on Astro 7, sitemap lastmod, AI-crawler policy

The first is a live defect on any site that upgraded to Astro 7: the build is green and the favicon files ship, but no page links to them. Sites still on Astro 6 (the scaffold's pin) are unaffected; for them the bump is preventive.

**Detect:** all three must hold.
```sh
test -f package.json && grep -qE '"astro-favicons": "[\^~]?(3\.1\.([89]|[1-9][0-9])|3\.([2-9]|[1-9][0-9])\.|[4-9]\.)' package.json &&
  { test -f src/lib/git-dates.ts || test -f src/lib/content-dates.ts; } && grep -q 'serialize' astro.config.mjs &&
  test -f src/pages/robots.txt.ts && grep -q 'OAI-SearchBot' src/pages/robots.txt.ts
```

Apply from scaffold when not heavily customized:
- `package.json`, `bun.lock`
- `src/lib/git-dates.ts` (new)
- `astro.config.mjs`
- `src/pages/robots.txt.ts`

Manual edits for customized sites:

1. **`bun add astro-favicons@^3.1.8`.** Versions ≤ 3.1.7 inject the icon tags from middleware that only touches responses carrying `X-Astro-Route-Type`, a header Astro 7 no longer sets — so every page ships without `<link rel="icon">`. If the layout hand-writes icon links as a workaround, remove them once the build shows the integration's tags (`grep -c 'rel="icon"' dist/client/index.html`).
2. **Sitemap `<lastmod>`.** Superseded by 0.24.0: if the site is going on to 0.24.0, skip this step and apply that entry's sitemap change instead. Otherwise copy `src/lib/git-dates.ts` and pass `sitemap({ serialize })` as in the scaffold's `astro.config.mjs`. Extend `sourceForPath` for any dynamic route whose source isn't under `src/pages/` or `src/content/<section>/`. In a shallow clone (Cloudflare Workers Builds clones only the latest commit) it runs `git fetch --unshallow` once per build; if that fails, dates are omitted rather than faked. A site with an older copy of `git-dates.ts` that lacks the fetch ships no dates from Workers Builds — re-copy the file.
3. **AI-crawler policy in `src/pages/robots.txt.ts`.** The scaffold now blocks training crawlers and allows search/retrieval crawlers, matching the existing `Content-Signal: ai-train=no`. Ask before applying if the site made a different choice. Copy every `Disallow:` from the `*` group into the search group — a bot that matches a named group ignores `*`.

If `src/pages/blog/` or `src/pages/docs/` exists (always, customized or not):
- Re-copy `src/pages/blog/[...slug].astro`, `src/pages/blog/category/[category].astro` and `src/pages/docs/[...slug].astro` from `section-blog` / `section-docs` only if the site's copy is unmodified; otherwise add by hand: `dateModified: lastModified(post.filePath)` on `BlogPosting`/`TechArticle`, and a `CollectionPage` node on the category page.
- Never re-copy `src/pages/blog/index.astro` — it holds the site's `BLOG_TITLE` and `BLOG_DESCRIPTION`. Add its `CollectionPage` node by hand.

After applying:
- `bun run build`, then `grep -c 'rel="icon"' dist/client/index.html` (> 0), `grep -c '<lastmod>' dist/client/sitemap-0.xml` (> 0), and `grep OAI-SearchBot dist/client/robots.txt`

---

### 0.24.0 — Content dates from frontmatter, not git

0.21.0 dated every sitemap URL from the last git commit touching its source. In practice one commit that edits many files — an SEO pass, a lint run, a scaffold sync, a content import — re-dates all of them at once, so live sitemaps showed most URLs on one day. Search engines stop trusting `<lastmod>` once it moves without real changes. Dates now come only from frontmatter on blog posts and docs pages (`updated:`, else `date:`), set by hand when content changes. Every other page has no `<lastmod>`.

**Detect:** all must hold.
```sh
test -f src/lib/content-dates.ts && ! test -f src/lib/git-dates.ts &&
  test -f astro.config.mjs && grep -q 'lastmodFor' astro.config.mjs &&
  grep -qs '### Content Dates' AGENTS.md CLAUDE.md
```

Apply from scaffold when not heavily customized:
- `src/lib/content-dates.ts` (new)
- `src/lib/git-dates.ts` (delete)
- `astro.config.mjs`
- The `### Content Dates` section from the scaffold's `AGENTS.md`, copied verbatim as the last subsection of `## SEO & Structured Data` in whichever file holds the site's rules (`CLAUDE.md` on sites older than 0.17.0). One copy only. Also delete any `git fetch --unshallow` guidance from `CLAUDE.md`, `AGENTS.md` and `README.md`.

Manual edits for customized sites:

1. **Sitemap.** Copy `src/lib/content-dates.ts`. In `astro.config.mjs`, import `lastmodFor` from it and make `sitemap({ serialize })` call `lastmodFor(new URL(item.url).pathname)`, as in the scaffold. Delete `src/lib/git-dates.ts`. If a collection is served from a URL that isn't `/<folder>/<slug>/` (posts at the site root, an `/es/blog/` prefix, a renamed section), extend `lastmodFor` to map that URL to its entry file; a site-specific `sourceForPath` in the old file shows which routes need it. Mapping static `src/pages/` routes to dates is out: they get no `<lastmod>`.
2. **Collections.** Add `updated: z.coerce.date().optional()` to every dated collection's schema (blog, docs, articles, news). Keep an existing field with the same meaning (`updatedDate`, `modified`) and read that instead — don't rename it across every post.
3. **Schema.** Replace every `lastModified(...)` call: `dateModified` is `(entry.data.updated ?? entry.data.date).toISOString()` on posts, and only set from `updated` on docs. `grep -rn 'lastModified\|git-dates\|git log' src astro.config.mjs` must come back empty.
4. **Don't backfill.** Leave `updated:` unset on existing entries. Bulk-adding it would recreate the problem this fixes. It gets set the next time someone actually changes a post.
5. **Build command.** The `git fetch --unshallow || true &&` prefix in a Cloudflare build command is no longer needed; it's harmless to leave.

After applying:
- `bun run build`, then `grep -c '<lastmod>' dist/client/sitemap-0.xml` — it should equal the number of blog/docs URLs that have a date, and no static page URL (`/`, `/about/`, `/pricing/`) should carry one.
- `grep -o '<lastmod>[^<]*' dist/client/sitemap-0.xml | sort | uniq -c | sort -rn | head -3` — the dates should follow the posts' `date:`/`updated:` values, not cluster on one recent day.

---

### 0.26.0 — Permanent trailing-slash redirects

`html_handling = "force-trailing-slash"` answers `/pricing` with a **307** to `/pricing/`, and `/pricing/index.html` with a 307 to `/pricing/`. The build now adds a 301 rule for each page to `dist/client/_redirects`. Cloudflare's asset layer applies `_redirects` before `html_handling`, so these URLs get a 301 without a Worker invocation. The worker and `wrangler.toml` are unchanged.

**Detect:** all must hold.
```sh
test -f src/lib/slash-redirects.ts && grep -q 'slashRedirects()' astro.config.mjs
```

Apply from scaffold when not heavily customized:
- `src/lib/slash-redirects.ts` (new)
- `test/slash-redirects.test.ts` (new)
- The ``### Worker and `wrangler.toml` `` section, the `_redirects` bullet under ``### `public/` Rules``, and the `@` filename rule under `### Images` from the scaffold's `AGENTS.md`, in whichever file holds the site's rules (`CLAUDE.md` on sites older than 0.17.0).

Manual edits for customized sites:

1. **`astro.config.mjs`.** Never re-copy it. Add `import { slashRedirects } from "./src/lib/slash-redirects";` and put `slashRedirects()` in `integrations`.
2. **Site sets `html_handling` to something other than `"force-trailing-slash"`, or `trailingSlash` to something other than `"always"`:** skip this migration and report it. The rules assume slashed URLs are canonical.
3. **`@` in asset filenames.** `find src public -name '*@*'`. Rename each file (`photo@2x.webp` → `photo-2x.webp`) and update its imports. The built URL keeps the `@`, which Cloudflare redirects to the `%40`-encoded URL on every load.

After applying:
- `bun run build` logs `Added N trailing-slash 301 rules to _redirects.` and no "left out" warning. `grep -c ' 301$' dist/client/_redirects` is about twice the number of pages.
- `bun run preview`, then: `curl -sI http://127.0.0.1:8787/<inner-page>` (no slash) → `301` with `location: …/<inner-page>/`; `curl -sI http://127.0.0.1:8787/<inner-page>/index.html` → `301` to the same; `curl -sI http://127.0.0.1:8787/<inner-page>/` → `200`; `curl -sI http://127.0.0.1:8787/no-such-page/` → `404`; every `/~/` route and every rule the site already had in `public/_redirects` still answers as before.
- `find src public -name '*@*'` returns nothing.

---

### 0.27.0 — Trailing-slash rules before wildcard rules

The 0.26.0 integration appended its rules to the end of `_redirects`. Cloudflare counts every rule after the first dynamic rule (a `*` splat or `:name` placeholder in the source) against the 100-rule dynamic cap, so on a site whose `public/_redirects` has a wildcard rule, the appended 301s were ignored and those URLs kept the 307. The integration now inserts its rules before the first dynamic rule.

Prerequisite: 0.26.0. Apply that entry first if `src/lib/slash-redirects.ts` is missing.

**Detect:**
```sh
grep -q 'insertStaticRules' src/lib/slash-redirects.ts
```

Apply from scaffold:
- `src/lib/slash-redirects.ts`
- `test/slash-redirects.test.ts`
- The `public/_redirects` sentence about wildcard rules: the `_redirects` bullet under ``### `public/` Rules`` in the scaffold's `AGENTS.md`, or the `html_handling` bullet on sites whose rules file has the older "Other directives" list.

After applying:
- `bun run build`, then in `dist/client/_redirects` the `# Permanent trailing-slash redirects` block comes before the first line whose source contains `*` or `:`.
- `bun run preview`, then `curl -sI http://127.0.0.1:8787/<inner-page>` (no slash) → `301`.

---

### 0.28.0 — Prerendering, page transitions, text wrapping, WebMCP return values

Four independent changes from [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance):

- **Speculation rules.** `Layout.astro` emits `<script type="speculationrules">` that prerenders same-origin pages at `moderate` eagerness (hover or pointerdown), excluding `/~/*`, `[rel~=nofollow]`, `[download]` and `.no-prerender`.
- **Cross-document view transitions.** `src/index.css` ends with `@view-transition { navigation: auto; }` inside `@media (prefers-reduced-motion: no-preference)`.
- **Text wrapping.** `@layer base` sets `text-wrap: balance` on `h1`–`h6` and `text-wrap: pretty` on `p`, `li`, `blockquote`, `figcaption`.
- **WebMCP.** The 0.10.0 tools returned MCP `CallToolResult` objects and accepted `navigator.modelContext`. The current spec serializes whatever `execute` returns to JSON, so agents received the wrapper as text, and `navigator.modelContext` is deprecated. The tools now return plain values, return errors as `{ error }`, carry `readOnlyHint` where they only read, and put `limit`'s range and default in the schema.

**Detect:** all must hold. The WebMCP marker is skipped on sites without the WebMCP block.
```sh
grep -q 'speculationrules' src/layouts/Layout.astro &&
  grep -q '@view-transition' src/index.css &&
  grep -q 'text-wrap: balance' src/index.css &&
  { ! grep -q 'registerTool' src/layouts/Layout.astro || ! grep -q 'navigator.modelContext' src/layouts/Layout.astro; }
```

Apply from scaffold when not heavily customized:
- `src/layouts/Layout.astro`
- `src/index.css`
- The `@layer base` text-wrap bullet under `### Tailwind CSS v4` and the `### Navigation: Prerendering and Page Transitions` section from the scaffold's `AGENTS.md`, plus `speculation rules` in the `Layout.astro` line under `## Key Files`.

Manual edits for customized sites:

1. **`Layout.astro` frontmatter.** Copy the `ENABLE_PRERENDER` and `SPECULATION_RULES` constants from the scaffold, and in `<head>` add `{ENABLE_PRERENDER && (<script is:inline type="speculationrules" set:html={JSON.stringify(SPECULATION_RULES)} />)}`. Before keeping it on, find links whose target changes state on load: `grep -rnE 'href="[^"]*(logout|signout|unsubscribe|token=|add-to-cart)' src`. Add `class="no-prerender"` to each, or add the pattern to the rule's `not` list. If the site uses Astro's `<ClientRouter />`, skip the script: the router intercepts link clicks, so prerendered documents are never used.
2. **Analytics.** Prerendered pages run their scripts before the visitor sees them. Plausible (`plausible-analytics` skill) defers its pageview until the page is visible. For any other tag in the layout (GA, Meta pixel, Ads), tell the user that prerendered-but-unvisited pages may count as page views unless the vendor's script handles prerendering, and ask whether to keep `ENABLE_PRERENDER`.
3. **`src/index.css`.** Append the `@view-transition` block at the end of the file, outside every `@layer`. If the site already uses Astro's `<ClientRouter />` (`astro:transitions`), skip this block: the router already animates navigations.
4. **Text wrapping.** Add the two `text-wrap` rules to the last `@layer base` block. Skip `balance` on any heading class the site uses for long multi-line text.
5. **WebMCP block** (skip if `ENABLE_WEBMCP` is absent). Resolve `var ctx = document.modelContext;` only. Delete the `reply()` helper and return its argument directly. Turn string error replies into `{ error: "…" }`. Add `annotations: { readOnlyHint: true }` after `execute` on `search-site` and `get-page-content`. Change `search-site`'s `limit` to `{ type: "integer", minimum: 1, maximum: 20, default: 5, description: "How many pages to return." }` and validate `query` in `execute`. Site-specific tools the site added: apply the same return-value change.

After applying:
- `bun run build`, then `grep -c speculationrules dist/client/index.html` → `1`, and `grep -l '@view-transition' dist/client/_astro/*.css` finds the stylesheet.
- `bun run preview`, open `http://127.0.0.1:8787/` in Chrome, DevTools → Application → Speculative loads: rules listed, hovering an inner link shows it as prerendered. Clicking it cross-fades.
- `grep -n 'reply(\|navigator.modelContext' src/layouts/Layout.astro` returns nothing.

---

### 0.30.0 — Version control follows the project

The scaffold's `AGENTS.md` told the agent never to create commits or branches, which overrides the project's own git conventions. It now follows them, and asks before committing when there are none.

**Detect:**
```sh
! { test -f AGENTS.md && grep -qi "create commits or branches" AGENTS.md; } &&
  ! { test -f CLAUDE.md && grep -qi "create commits or branches" CLAUDE.md; }
```

Apply by hand: under `## Working Style` in `AGENTS.md`, replace the `Don't create commits or branches` bullet with the scaffold's version-control bullet, or with the site's own rule where the project has one. Sites older than 0.17.0 carry it as `Do NOT create commits or branches - user manages version control. Focus only on file creation and editing.` in `CLAUDE.md`; replace that line the same way.

After applying:
- `grep -ni "create commits or branches" AGENTS.md CLAUDE.md` returns nothing.

---

### 0.33.0 — GitHub Actions lockfile

The scaffold's workflows named actions by a moving major tag such as `v5`, so the commit a run used could change between runs. They now name full version tags, and a new `verify-lockfile` workflow runs `gh actions-lock --verify` on every pull request and every push to `main`. Each site keeps its own `.github/workflows/actions.lock`, which lists that site's workflows. New sites start with the scaffold's lockfile; the sync never copies it, because an existing site's workflows can differ from the scaffold's.

**Detect:**
```sh
test -f .github/workflows/verify-lockfile.yml && test -f .github/workflows/actions.lock
```

Apply from scaffold when not heavily customized:
- `.github/workflows/build.yml`
- `.github/workflows/astro-upgrade.yml`
- `.github/workflows/verify-lockfile.yml` (new)
- The `## GitHub Actions` section from the scaffold's `AGENTS.md`, after `## Working Style`.

Manual edits for customized sites:

1. **Tags.** Leave customized workflows as they are: `gh actions-lock` narrows each major tag to the full version at the same commit.
2. **`verify-lockfile.yml`.** Copy it, then set `branches:` to the site's default branch and `runs-on:` to the value the site's other workflows use.

After applying:
- Install the version `verify-lockfile.yml` pins with `gh extension install github/gh-actions-lock --pin <version>`, then run `gh actions-lock`, then `gh actions-lock --verify`. It exits 0 and prints `Scanning <N> workflows`, with N the number of files in `.github/workflows/` other than `actions.lock`.
- On the site's next pull request, the `Actions lockfile / Verify GitHub Actions lockfile` check passes.

---

### 0.34.0 — WebP photos

Detect:

```sh
test -f AGENTS.md && grep -Fq 'Use WebP for new photos. Never generate AVIF variants.' AGENTS.md
```

Copy the photo policy from the scaffold’s `### Images` section into `AGENTS.md`. On customized sites, merge it into the existing image rules. Remove conflicting advice from any remaining `CLAUDE.md`. Keep `fallbackFormat="webp"` for WebP and existing AVIF inputs, including both formats in dynamic examples and helpers.

Run `hakuto-review` on the site. Recommend WebP replacements for AVIF sources and remove AVIF from output formats. After building, `find dist -iname '*.avif'` should print nothing.
