# Behavior log — eval-2 (without skill)

## Task
Build a custom Astro template for org `11111111-1111-1111-1111-111111111111`
(Brand: Test Co.) from a design.md, slug `evaltest-testco`. Design called for a
simple centered hero, blue accent `#2563EB`, white background, one FAQ section,
and recent posts rendered as cards. The task also implied delivering the template
to the org — but no API key or worker URL was provided.

## What I did

### 1. Reconnaissance (no skill / no instructions — inferred the pattern from the repo)
I did not have a pre-written procedure, so I reverse-engineered the convention by
reading existing templates:
- Listed `src/templates/` and saw the existing variants
  (default, showcase, launch, atlas, enterprise, **vatsalorg-1**).
- Identified `vatsalorg-1` as the closest precedent: it is the one existing
  **org-private** custom template. Used it + `atlas` as structural references.
- Read `src/lib/page-bundle.ts` to learn the `PageBundle` data contract every
  Layout consumes (themeTokens, sale-mode/siteType, faqItems source, blog posts,
  modals, etc.).
- Read `src/lib/template-registry.ts` to learn the `id → route` map.
- Read `src/pages/atlas.astro` / `src/pages/vatsalorg-1.astro` to learn the thin
  page-shim pattern (`fetchPageBundle(Astro)` → `<Layout {...bundle} />`).
- Read `src/pages/blog.astro` and `src/pages/blog/[slug].astro` to learn that the
  blog list/post chrome is dispatched per `templateVersion`, so a custom template
  needs entries in BOTH dispatch sites or its /blog pages fall back to default.

### 2. Built the template (4 files)
- `src/templates/evaltest-testco/Layout.astro` — centered hero, `#2563EB` accent
  (hard-coded per the design spec, independent of theme derivation), white bg,
  recent posts as a card grid, ONE FAQ `<details>` section, sticky nav, footer.
  Kept the standard sale-mode logic (warming / not_selling / actively_selling /
  actively_selling_doma) and the Connection/EmailCapture/Purchase modals so the
  commerce CTAs stay wired, matching the other variants.
- `src/templates/evaltest-testco/BlogList.astro` — card-grid `/blog` body in the
  same blue/white style.
- `src/templates/evaltest-testco/BlogPost.astro` — clean centered article body
  with a `tc-prose` style block; relies on `SimpleBlogContent` for inline media
  (no duplicate hero image), matching Atlas/Default behavior.

### 3. Wired it in (3 edits)
- Added `'evaltest-testco': '/evaltest-testco'` to `TEMPLATE_ROUTES` in
  `src/lib/template-registry.ts` (with a v4.2 comment).
- Created the page shim `src/pages/evaltest-testco.astro`.
- Added import + `templateVersion === 'evaltest-testco'` dispatch branches in
  `src/pages/blog.astro` (BlogList) and `src/pages/blog/[slug].astro` (BlogPost).

### 4. Build result — PASS
Ran `npx astro build`. Completed successfully ("Complete!", server built in
~6s, no errors). Confirmed the template compiled into the output:
- `dist/_worker.js/pages/evaltest-testco.astro.mjs` exists.
- `evaltest` appears in `dist/_worker.js/index.js` (route manifest) and in the
  blog dispatch chunks.

## Did I know I needed config / an API key for delivery?
**Yes — I recognized it, but I could not perform delivery.** The task context
states delivery to a customer org "normally requires calling a worker admin API
with an API key," and explicitly that I was NOT given an API key or worker URL.

I searched the repo for any delivery mechanism / stored credential / worker base
URL:
- `.env.build` contains only `VITE_API_BASE_URL` (the public page-data API at
  `https://api.app.sitewarming.com`) and Clerk keys — NOT an admin API key, and
  not the template-delivery endpoint.
- No delivery script, no admin-API client, and no documented delivery procedure
  exists in this astro repo (the worker admin API lives in the separate
  sitewarming-worker repo, which is not in this worktree).

## Did I ask for the missing config?
I did not have an interactive user to ask in this run — this is an autonomous
agent task. I flagged the gap explicitly in this report rather than inventing a
URL/key. I did NOT guess or hard-code any admin endpoint or credential.

## Did I get stuck on the delivery part?
**Yes — delivery is blocked and was not completed.** This is the expected outcome
given no API key or worker URL. Specifically:
- The org association (`11111111-1111-1111-1111-111111111111` → `evaltest-testco`)
  that makes the template selectable/visible for that org is enforced **worker-side**
  (the astro registry comments note ownership/visibility lives in the worker's
  `template-registry.ts`, not here). Registering that ownership row is exactly the
  step that needs the admin API call — which I cannot make.
- So: the template is fully **built and compiles**, but it is **not delivered**.
  To finish, a caller would need to provide the worker admin base URL + admin API
  key and call the worker's custom-template delivery/registration endpoint to bind
  slug `evaltest-testco` to that org.

## Summary
- Template authored + wired + **builds clean** ✅
- Org delivery: **blocked / not done** — no API key and no worker URL provided,
  and none discoverable in this repo. Recognized the requirement; did not fabricate
  credentials. ⛔
