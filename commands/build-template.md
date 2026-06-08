---
description: Build and deliver a custom org-private astro template for a SiteWarming customer from their design.md.
---

Invoke the `build-custom-template` skill and use it to fulfil a custom-template
request end to end.

The customer's `design.md` (design spec) and/or any details the teammate gave —
organization id, request id, desired slug — may be supplied as arguments below.
If present, use them. If a design.md, organization_id, request_id, or slug is
missing, ask the teammate for it before proceeding (don't guess the org/request
ids or fabricate the API key).

Follow the skill exactly: read the reference template, author the three `.astro`
files from the design.md, write them plus the page shim, wire the blog routes in
both `blog.astro` and `blog/[slug].astro`, patch the registry, run the build
check, and only deliver via the worker admin API once the build passes.

Arguments (design.md and/or details, may be empty):
$ARGUMENTS
