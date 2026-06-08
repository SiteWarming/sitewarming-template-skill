# Settings file for build-custom-template

The skill reads its config from a per-machine settings file so nobody has to
re-type the worker URL, API key, or repo path on every run.

## Location

`.claude/sitewarming-template-tools.local.md` — relative to where the teammate
runs Claude Code (usually the astro repo root, or their home `.claude/`).

The `.local.md` suffix is gitignored by convention — this file holds a secret
and must never be committed.

## Format

YAML frontmatter holds the three values:

```markdown
---
astro_repo_path: /home/you/Desktop/sitewarming/astro-warming-template
worker_api_url: https://api.sitewarming.com
template_mcp_api_key: <same value as the worker's TEMPLATE_MCP_API_KEY secret>
---

# build-custom-template settings

Local config for the build-custom-template skill. Do not commit this file.
```

## Where the key comes from

`template_mcp_api_key` must match the worker's `TEMPLATE_MCP_API_KEY`:

- dev: it's in `sitewarming-worker/.dev.vars`
- staging / prod: it was set via `wrangler secret put TEMPLATE_MCP_API_KEY --env <env>`

Ask whoever set up the worker for the value. One technical person sets this once
per teammate (or shares it securely); after that the teammate just runs the skill.
