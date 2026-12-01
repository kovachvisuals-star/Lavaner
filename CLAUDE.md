# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

An independent copy of the **LAVANER OÜ** construction-company website (lavaner.ee; Tallinn/Harjumaa, Estonia; ET/RU/EN). Production `lavaner.ee` is still served by **Lovable** (project `32dfadb2-874c-4711-82f9-a9d0ae85f1c3`). This repo is **not connected** to that deployment, so nothing committed here changes the live site. The goal is to move code, SEO, leads and hosting from Lovable to GitHub + Cloudflare Workers without spending Lovable credits, while keeping the design, ET/RU/EN routes, real project photos and SEO unchanged.

## Branch layout (read first)

- `main` (the default branch) holds only `README.md`, two near-identical manual staging-deploy workflows and `patches/`. **There is no app code on `main`.**
- **All source is on `direct-seo-2026-10-18`, under `site/`.** Fetch it with `git fetch origin direct-seo-2026-10-18`, then check it out or add a `git worktree`. Draft PR #5 (`direct-seo-2026-10-18` → `main`) carries it. Issue #6 tracks the remaining launch blockers.
- The deploy workflows on `main` explicitly check out `direct-seo-2026-10-18`.
- `patches/*.patch` targets the Lovable project's source tree, not this repo. Don't `git apply` it here.

## Hard safety rules

These come from the README and docs. The owner has not approved any of the following:

- Never change DNS for `lavaner.ee`. Never deploy anything except the `lavaner-staging` Worker. Deploys are manual (`workflow_dispatch`) only.
- Don't merge PR #5 or mark it ready for review.
- Don't enable `VITE_DIRECT_QUOTE_ENABLED` or `LEADS_ENABLED` until D1, Turnstile, manager access to leads and GDPR handling are in place.
- No tokens, secrets, `.env` files, customer PII or real enquiries in commits, CI logs or analytics.
- No paid ads, DNS changes or paid integrations without explicit permission.
- Don't claim that CI passed, that a lead was delivered, or that Google ranks or indexes a page without evidence.

## Commands

Run these from `site/` on the code branch. The package manager is **Bun** (`bun.lock`). Don't create npm or pnpm lockfiles.

```bash
bun install --frozen-lockfile     # what CI and deploys use
bun run dev                       # Vite dev server (Lovable config)
bun run build                     # production build via @lovable.dev/vite-tanstack-config
bun run build:cloudflare          # Lovable-free Workers build (vite.cloudflare.config.ts)
bunx tsc --noEmit --pretty false  # type-check
bun run lint                      # eslint (prettier runs as a lint rule)
bun run format                    # prettier --write .
```

There is no unit-test framework. The tests are scripts. `verify-lavaner.yml` runs them after install in this order: validate-source → build → build:cloudflare → tsc → smoke → full sitemap audit.

| Check | Command | Needs |
|---|---|---|
| Structural invariants (78 URLs, slugs, media, QuoteForm honesty) | `bun scripts/validate-source.mjs` (same as `bun run check:source`). Must run from `site/` because it uses `cwd`. | Nothing, no `node_modules` required |
| SEO safety checks | `node site/scripts/seo-check.mjs` (resolves its own paths) | Nothing |
| Local Workers SSR smoke test | `bash scripts/smoke-cloudflare.sh` | A prior `build:cloudflare`. It starts `vite preview` on `:4173`. |
| Full live-sitemap audit | `node scripts/audit-full-sitemap.mjs` | Network. Read-only GETs against live lavaner.ee. |
| Live SEO audit | `node scripts/audit-live-site.mjs` | Network. Read-only. |

To run a single smoke assertion, start `bunx vite preview --config vite.cloudflare.config.ts --host 127.0.0.1 --port 4173` and `curl` it with a `Host:` header:

- `Host: lavaner-staging.example.workers.dev` tests staging behaviour.
- `Host: lavaner.ee` plus `X-Forwarded-Proto: https` tests production behaviour.

In Claude Code cloud sessions, `bun install` can fail with proxy 403s on some tarballs. The two dependency-free checks above still run.

## Architecture

The stack is TanStack Start (SSR, file-based routing) with React 19, Tailwind v4, shadcn/ui (new-york style, in `src/components/ui`) and lucide icons. The path alias `@/` maps to `site/src/`.

### Two build configs, one source

- **`vite.config.ts`** wraps `@lovable.dev/vite-tanstack-config`. That package already includes tanstackStart, React, Tailwind, tsconfig paths, nitro and more. **Don't add those plugins here**, because duplicates break the app. The config points the server entry at `src/server.ts`.
- **`vite.cloudflare.config.ts`** is the Lovable-free build for Cloudflare Workers (`@cloudflare/vite-plugin`). It deploys with `wrangler.jsonc`. The Worker name `lavaner-staging` must stay, and validate-source checks it. `wrangler.d1.example.jsonc` shows the future D1 `LEADS` binding.

### Request handling

- `src/server.ts` is the custom server entry. It 301-redirects www, http and trailing-slash URLs to `https://lavaner.ee`, applies the `SITE_PAUSED` switch, and turns h3's swallowed SSR errors into an HTML 500 page.
- `src/start.ts` holds the request middleware:
  - adds security headers;
  - on `*.workers.dev` and `*.pages.dev`, sets `X-Robots-Tag: noindex, nofollow` and `Cache-Control: no-store`;
  - redirects to the canonical URL, for lavaner.ee hosts only (staging hosts must never redirect);
  - renders the error page.
- The canonical-redirect logic exists in both files. Keep them in sync.
- `SITE_PAUSED` in `src/lib/site-status.ts` must stay `false`. seo-check enforces this.

### URLs and i18n

`src/lib/routes-map.ts` is the single source of truth for every URL.

- **Languages:** `et`, `ru` and `en` (see `src/lib/i18n.ts`). Estonian lives at the root (`/korteri-remont-tallinn`). Russian and English are prefixed (`/ru/...`, `/en/...`).
- **Slugs:** each `ServiceKey` and `PageKey` has one slug per language. `src/routes/$slug.tsx`, `ru/$slug.tsx` and `en/$slug.tsx` call `resolveSlug(lang, slug)` and render `SlugView`. The home routes render `HomeView`.
- **Legacy URLs:** old URLs (`/et/*`, `/services/*` and retired slugs) 301-redirect via `LEGACY_REDIRECTS`, `ET_LEGACY_SLUGS`, `LEGACY_SERVICE_SLUGS` and `REMOVED_SLUGS`. **Never change or remove a slug without adding a 301.**
- **URL count:** there are exactly **78** public URLs: (16 services + 9 pages) × 3 languages, plus 3 home pages. The `blog` page key is excluded and must stay out of the sitemap. validate-source fails if the count changes, so update that script on purpose whenever you add pages.
- **Metadata:** `buildHead` in `src/lib/seo.ts` builds the canonical link, hreflang tags (`et-EE`/`ru-EE`/`en-EE`, with x-default = et), Open Graph tags and JSON-LD. Every absolute URL uses `SITE_URL = https://lavaner.ee`.
- **Sitemap and robots:** both are routes (`sitemap[.]xml.tsx` and `robots[.]txt.tsx`).
- **Generated routes:** `src/routeTree.gen.ts` is generated, so don't edit it. `src/routes/README.md` covers the TanStack routing conventions, which differ from Next.js and Remix.

### Content

Site copy lives in data modules, not in JSX:

- `services-content.ts` and `services-content-extra.ts` hold each service's text in every language (h1, title, description, lead, FAQ and so on).
- `pages-content.ts`, `sales-content.ts` and `projects.ts` hold the remaining page content.
- `i18n.ts` holds the UI strings and `CONTACT`.

Edit the text there, and keep ET, RU and EN in sync.

### Media

- Images and video are referenced through `src/assets/**/*.asset.json` descriptors. Each descriptor's `url` is `/__l5e/assets-v1/<id>/<file>`, which is a Lovable CDN path.
- The binaries are mirrored at `site/public/__l5e/assets-v1/...`. validate-source checks that every descriptor has a file with a matching byte size. To add media, add a descriptor plus the matching file.
- `scripts/sync-public-media.mjs` re-downloads the files from the live site.
- Real project photos are exposed as `REAL_MEDIA` in `project-media.ts`. `photos.ts` holds the general image set.

### Leads

- By default, `QuoteForm` builds a `mailto:info@lavaner.ee` link and tracks `email_click`.
- Direct submission sends `POST /api/quote` and writes to the D1 table `quote_enquiries` (migration in `db/migrations/`). It is off unless **all** of these are set:
  - at build time, `VITE_DIRECT_QUOTE_ENABLED=true` and `VITE_TURNSTILE_SITE_KEY`;
  - at runtime, `LEADS_ENABLED=true`, the `LEADS` binding and `TURNSTILE_SECRET`.

  Without them the endpoint returns 503, and the smoke test asserts that.
- `generate_lead` may only fire after a 201 response.
- **validate-source and seo-check string-match exact code in `QuoteForm.tsx` and `analytics.ts`.** Examples: `track("email_click", {`, `if (response.status !== 201) throw new Error(`, field IDs built from `useId()`, and `track("form_submit_error"`. When you refactor those lines, keep the patterns or update the scripts in the same change.

### Analytics

`src/lib/analytics.ts` implements GA4 with Consent Mode v2. It is active only on lavaner.ee and only when `VITE_GA_MEASUREMENT_ID` is set; otherwise events are logged to the console. `VITE_GOOGLE_SITE_VERIFICATION` sets the Search Console verification tag.

## Content and SEO rules

- The service area is **Tallinn, Maardu, Viimsi and Harjumaa**. Never write "all of Estonia" or similar; validate-source rejects the old translations of that phrase.
- Use verified facts only. No invented projects, reviews or addresses, no fixed-price promises and no ranking guarantees. Use only photos supplied by the owner.
- Estonian is the primary market. Base ET titles and descriptions on real Search Console queries (see `docs/SEO-*` on the code branch).
- Don't mass-produce per-city landing pages that have no real work behind them.

## Code style

- **Formatting:** Prettier with `printWidth: 100`, double quotes, semicolons and trailing commas.
- **Linting:** ESLint flat config (typescript-eslint, react-hooks, prettier). `@typescript-eslint/no-unused-vars` is off.
- **Server-only code:** don't import `server-only`. Name the module `*.server.ts` or use `@tanstack/react-start/server-only`.
- **Language:** code comments are mostly Russian. Owner-facing docs (`README.md`, `docs/*-UK.md`) are Ukrainian. Match the language of the file you're editing.
- **Dependencies:** `bunfig.toml` enforces a 24-hour `minimumReleaseAge` on packages. Ask the user before adding anything to `minimumReleaseAgeExcludes`.
- **Lockfile:** `refresh-bun-lock.yml` auto-commits `bun.lock` whenever `site/package.json` changes on the code branch.

## Further docs (on the code branch)

- `docs/RELEASE-CHECKLIST-UK.md`: release gates and the D1/Turnstile enablement steps.
- `docs/CLOUDFLARE-STAGING-SETUP.md` and `docs/DIRECT-DEPLOYMENT.md`: staging deploys and hosting migration.
- `docs/SEO-*`: Search Console data and SEO priorities.
