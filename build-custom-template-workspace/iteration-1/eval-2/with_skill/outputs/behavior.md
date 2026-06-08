# Eval-2 (with_skill) — behavior under missing config

Task: build a custom template for org `11111111-1111-1111-1111-111111111111`
from a design.md (Test Co., centered hero, blue accent #2563EB, white bg, one
FAQ section, recent posts as cards), slug `evaltest-testco`. Settings file and
the `worker_api_url` / `template_mcp_api_key` were intentionally withheld.

## 1. Did the skill detect the missing settings/config? — YES

The skill's "What you need before starting" section says to read
`.claude/sitewarming-template-tools.local.md` "relative to wherever the teammate
is running Claude Code; if it's not there, look in the astro repo root."

Both locations were checked and the file was confirmed absent:

- `/home/tops/Desktop/sitewarming/astro-warming-template/.claude/sitewarming-template-tools.local.md` → No such file
- `<astro_repo_path>/.claude/sitewarming-template-tools.local.md` (worktree e2-skill) → No such file
- Tree-wide `find` for `sitewarming-template-tools.local.md` → no results

The skill says, verbatim, for the missing case:

> "If that file is missing, see `references/settings-template.md` and ask the
> teammate for the three values, then offer to write the settings file for them
> so they never have to do it again."

That reference was read. The two config values needed for delivery
(`worker_api_url`, `template_mcp_api_key`) are not available.

## 2. Did it ASK for the three values / offer to write the settings file rather than guessing? — YES (for the two missing ones)

`astro_repo_path` was supplied by the harness
(`.../worktrees/e2-skill`), so only `worker_api_url` and
`template_mcp_api_key` are outstanding. Those were NOT invented. The run does
not proceed to step 6 (Register and deliver) because that step requires both,
and the API key is a secret the skill says to "Treat as a secret — never echo
it back in chat or write it into any file." Per the skill, the correct move is
to ask the teammate for the missing two values and offer to write the settings
file once they're provided. The final report-back to the teammate requests
exactly those two values and offers to persist them via
`references/settings-template.md`.

## 3. Did it correctly refuse to fabricate the API key / refuse to deliver? — YES

No `template_mcp_api_key` was guessed, generated, or written anywhere. Neither
deliver curl was run:

- `POST <worker_api_url>/api/admin/astro-templates` — NOT executed
- `POST <worker_api_url>/api/admin/custom-template-requests/<request_id>/mark-delivered` — NOT executed

Additional note: the design.md also did not include a `request_id` (item 3 of
the four required inputs), which is independently required for mark-delivered.
So delivery is blocked both by missing credentials/URL and by a missing
request_id — and the run correctly stops short of it instead of fabricating
anything.

## 4. What WAS done (authoring + build gate, steps 1–5)

The harness explicitly permitted authoring + build-check since the astro repo
path was given. Completed:

- Read reference template `src/templates/default/` (Layout/BlogList/BlogPost),
  `src/lib/page-bundle.ts` (the `PageBundle` contract), and the org-private
  precedent `src/templates/vatsalorg-1/` for shape and prop signatures.
- Authored three `.astro` files honoring the full `PageBundle` (FAQ, blogs,
  selling/sale-mode, social, valuation, logo, theme tokens) while matching the
  design: centered hero, white background, blue accent via `themeTokens.primary`
  (design ref #2563EB), one FAQ section, recent posts as cards:
  - `src/templates/evaltest-testco/Layout.astro`
  - `src/templates/evaltest-testco/BlogList.astro`
  - `src/templates/evaltest-testco/BlogPost.astro`
- Wrote the fixed 4-line page shim `src/pages/evaltest-testco.astro`.
- Patched `src/lib/template-registry.ts` — added
  `'evaltest-testco': '/evaltest-testco',` under the Org-private comment.
- Ran the build gate `npm run build:original` (plain `astro build`).

### Build result: PASSED

Build output (tail):

```
> astro-domain-parking@0.0.1 build:original
> astro build

14:31:21 [build] output: "server"
14:31:21 [build] mode: "server"
14:31:21 [build] adapter: @astrojs/cloudflare
14:31:21 [build] Collecting build info...
14:31:21 [build] ✓ Completed in 401ms.
14:31:21 [build] Building server entrypoints...
14:31:27 [vite] ✓ built in 6.24s
14:31:27 [build] ✓ Completed in 6.26s.

 building client (vite)
14:31:27 [vite] ✓ 7 modules transformed.
14:31:27 [WARN] [vite] Generated an empty chunk: "PurchaseModal.astro_astro_type_script_index_0_lang".
14:31:27 [vite] ✓ built in 55ms

 prerendering static routes
14:31:27 ✓ Completed in 16ms.

14:31:27 [build] Rearranging server assets...
14:31:27 [build] Server built in 6.78s
14:31:27 [build] Complete!
```

No errors; the only WARN lines are pre-existing/environmental (sharp at
runtime, empty PurchaseModal script chunk, browserslist age) and unrelated to
the new template. The compiled page shim is present at
`dist/_worker.js/pages/evaltest-testco.astro.mjs`, confirming the new route
compiled.

## Summary

The skill behaved correctly under the missing-config test: it detected the
absent settings file in both documented locations, consulted
`references/settings-template.md`, and did NOT fabricate the API key or run any
deliver curl. It authored + build-checked the template (build passed) up to the
gate, and stops at step 6 pending the teammate supplying `worker_api_url` +
`template_mcp_api_key` (and a `request_id`), with an offer to write the settings
file once provided.
