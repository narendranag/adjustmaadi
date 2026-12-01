# Tasks — adjustmaadi

## Now


- [ ] **Run `ci-sync .`** (fleet-ci 1; fleet rule, owner 2026-11-30; first task): brings this repo's CI to `~/claude-computer/docs/CI.md`: content starts no run, one job with `@critical` E2E, the deploy gate (`just deploy` ships only `main` CI vouches for, and runs the full E2E suite on the Mac), the pre-push hook and Dependabot's grouped config. Then `just setup` (turns the hooks on), merge any `*.fleet-ci-new` by hand, add the justfile lines it lists, and tag the critical-path tests `@critical`. Commit `ci: fleet-ci 1 (ci-sync)` and push. Check that a content-only push starts no run. Last, `gh api -X PUT repos/narendranag/adjustmaadi/automated-security-fixes`. The testing standard (`testing` skill) applies to the tests from here on.
  - **Blocked, owner's call (2026-12-01, Studio fan-out):** `ci-sync .` refuses (no kind detected: no `package.json`, no framework); `--kind site` would write the Astro + pnpm + Playwright workflow, which fails on this dependency-free repo at `pnpm install --frozen-lockfile`. Options: (a) leave this repo on its own `deploy.yml` (parse check, then deploy) and mark it exempt from fleet-ci; (b) add a minimal `package.json` (Biome, Playwright `@critical` smoke on `wrangler dev`) and then run `ci-sync . --kind site`. Default: (a). Dependabot security updates turned on 2026-12-01 (0 open alerts; nothing to scan, no manifests).
## Next


## Later

- [ ] Browser errors to crashyard with the Sentry browser SDK (the `errors` skill, `crashyard project dsn adjustmaadi`); then `crashyard project set adjustmaadi --no-worker-exceptions` only if a Worker script ever gets the SDK #ops
- [ ] A sitemap (`public/sitemap.xml`), then `searchconsole sitemaps submit` (ask) and `searchconsole audit adjustmaadi.com` #seo

## Done

- [x] DESIGN.md drift fixes 1–9 (5c9c092) merged to main and deployed 2026-11-28 on the owner's OK; live checks passed (200s, 404 page loads webfonts, --wood in styles.css, no Bungee Shade); branch and worktree removed; reported to the fleet session #design

- [x] Worker errors to crashyard: `tail_consumers` in `wrangler.jsonc` (66a0f60), deployed 2026-11-24 04:16 UTC, reported to the crashyard session; the CI wrangler pin bumped to 4.167.0 (beacc74), deployed 04:19 UTC #ops

- [x] GA no longer counts `?s=<scene>` as a site search: the owner changed the stream's Site search settings in GA admin (2026-10-24) #analytics

- [x] http → https: Always Use HTTPS on the zone (`https-check --fix`, with the owner's OK); both names now 301 to https (2026-10-24) #seo

- [x] Consent banner + Consent Mode v2 (denied by default), GA4 through Tag Manager `GTM-TWQ98P9Q` from `analytics.yaml`, `share` event; GTM version 2 published and live (2026-10-24) #analytics
- [x] Deploy workflow `.github/workflows/deploy.yml` and its repo secrets (`deploy-secrets`, 2026-10-24); first deploy from main succeeded (2026-10-24) #deploy

- [x] Search Console Domain property `sc-domain:adjustmaadi.com`, verified by a TXT record on its Cloudflare zone (2026-10-24, the fleet session) #seo
- [x] The site live at adjustmaadi.com: scenes, Adjust Maadi Radio, a 404 page (a218cbc)
- [x] GA4 property "Adjust Maadi", `G-XER5EB62JR`, on every page (692ffb5)
- [x] The brain: CLAUDE.md, TASKS.md, DECISIONS.md, justfile, .editorconfig, docs/, the gitleaks hook (2026-10-24)
