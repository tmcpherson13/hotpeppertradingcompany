# Session handoff — Hot Pepper Trading Company

**Written:** 2026-12-05 · **Prior session:** https://claude.ai/code/session_01BaFNLqJZ32e386NyDkUdyD

Paste this into a new session to pick up where we left off.

---

## Project shape

Vite + React + TypeScript SPA, prerendered via `scripts/prerender.mjs` after
`vite build` + `vite build --ssr`.

| Thing | Value |
|---|---|
| Repo | `tmcpherson13/hotpeppertradingcompany` |
| Supabase project | `naxtutjkdmxyvwctpsub` |
| Supabase org | `zwotlvhipbupfmsetsom` (**Pro** plan) |
| Vercel team | `team_ygOaGbOivziZ2pqLY4htz6f8` |
| Vercel project | `prj_ZyyJFBNNSIaSPmeaDKh1WvelgYR1` (`hot_pepper_trading_company`) |

## State as of 2026-12-05 — all verified live, nothing half-finished

- `main` at `0f6a710`, production `READY`. Live `/compendium` serves
  "The Compendium — 502 Chili Peppers."
- Catalogue = **502**: 185 static (`src/data/peppers.ts`) + 317 published DB
  rows, merged in `useAllPeppers` (static wins on id collision).
- 0 imageless, 0 awaiting enrichment, 0 unpromoted.
- Supabase Security Advisor: **0 errors**. 4 warnings remain, all deliberately
  accepted — `has_role` executable by anon/authenticated (required by the RLS
  policies themselves), `pg_net` in `public` (Supabase default), leaked-password
  protection (dashboard toggle, user's call).

## What the last session did

It opened after ~3½ months idle.

1. **Status audit.** Synced the stale local checkout (4 commits behind, on an old
   feature branch) to `main`. Found one intervening change: a Nov 3 session
   committed `e2bd899` "Replace Lovable favicon with site logo."
2. **Paused pg_cron job 1** (`enrichment-autorun`, `*/2 * * * *`) →
   `active = false`, schedule preserved. It had fired 80,837 times with an empty
   queue since August.
3. **Costed that out:** `$0` marginal. The edge function self-disables
   (`autorun_enabled = false`, status `complete`, stamped Aug 18 16:30), so every
   idle tick returned at the guard with no AI or scraping calls. ~78,000 no-ops
   ≈ 1.1% of the Pro plan's 2M/month invocation allowance. (An earlier claim in
   that session that it was wasting money was wrong — corrected.)
4. **Documented the runner** in
   `.memory/features/admin/pepper-enrichment-system.md`, including the trap that
   cron and `autorun_enabled` are two independent switches.

## To resume enrichment later

Seed `pepper_catalog` / `pepper_expansion_meta` **first**, then flip both
switches — otherwise the runner immediately marks itself `complete` again:

```sql
update enrichment_settings set autorun_enabled = true, autorun_status = 'running';
select cron.alter_job(job_id := 1, active := true);
```

Full procedure and verification queries:
`.memory/features/admin/pepper-enrichment-system.md`.

## Open items — both on the user's side

- **`hotpeppertradingcompany.com` is still not attached in Vercel.** The project
  has exactly one domain: `hotpeppertradingcompany.vercel.app`. The code is
  already fully canonicalized to `hotpeppertradingcompany.com`
  (`scripts/prerender.mjs` `SITE_URL`), so this is purely a Vercel + DNS step.
  A planned redirect of `hotpeppercompany.com` → canonical comes "when we are
  finished building the site."
- **Two merged remote branches could not be deleted:**
  `claude/pepper-site-review-9qw0tb` and `claude/replace-lovable-favicon`. Both
  are strict ancestors of `main` with zero unique commits. This environment's git
  proxy refuses ref deletions — `gh api -X DELETE .../git/refs/heads/...` returns
  `403 Write access to this GitHub API path is not permitted through this proxy`,
  and `git push --delete` fails with `RPC failed; HTTP 403` (then misleadingly
  prints "Everything up-to-date"). Needs the GitHub UI or a local clone.
  **Expect the same block in a new cloud session.**

## Standing conventions to carry over

- **Auto-deploy fixes as you finish them**: typecheck + build, then
  `git push origin HEAD:main` (fast-forward) triggers Vercel production.
- **Commit trailers**: `Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>`
  plus `Claude-Session: <url>`. Never put a model id in commits, PRs, or code.
- **Terminology** (settled by research + user decision): `cultivar` and
  `variety` for their precise botanical senses; **"Peppers"** for whole-catalogue
  umbrella labels, because the catalogue includes wild species and landraces that
  are not cultivars. "Varietal" is an adjective only — never a noun.
- **Catalogue scope**, per the user: expansive, but no obscure unsustainable
  hybrids and no duplicate varieties under different names. High-confidence
  grower varieties are kept — the user grows Tasmanian Habanero.
- **Proxy limits**: the sandbox proxy blocks the Supabase host, all pepper-vendor
  domains, *and* the live site, so `curl`/`WebFetch` fail with
  `403 CONNECT tunnel failed`. Use `mcp__Supabase__execute_sql` for the database
  and `mcp__Vercel__web_fetch_vercel_url` to read the live site.

## Caveat

Every figure above came from a live query on 2026-12-05, but the database and
deploy state can move, and a new session may run on a different model. Re-verify
anything load-bearing rather than trusting this file.
