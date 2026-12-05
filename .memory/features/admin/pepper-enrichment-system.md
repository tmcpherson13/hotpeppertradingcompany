# Memory: features/admin/pepper-enrichment-system
Updated: 2026-12-05

A comprehensive Pepper Content Enrichment System is integrated into the Admin panel (/admin). The system uses Firecrawl and Perplexity to gather global web data (descriptions, historical notes, culinary uses) for cultivars, which is then synthesized by Lovable AI (google/gemini-2.5-flash) into an archival, merchant-house editorial voice.

## Components
- **PepperEnrichment.tsx**: Main container with stats, pepper list, and research panel
- **EnrichmentPepperList.tsx**: Searchable catalog showing enrichment status (none/researched/pending/enriched)
- **ResearchPanel.tsx**: Triggers Firecrawl/Perplexity research and AI synthesis
- **EnrichmentReviewModal.tsx**: Side-by-side diff view for admin approval with edit capability
- **EnrichmentStats.tsx**: Dashboard metrics for enrichment progress

## Hooks
- **usePepperResearch.ts**: Manages research data fetching and triggering
- **usePepperEnrichment.ts**: Manages enrichment queue, synthesis, approval/rejection

## Edge Functions
- **pepper-research**: Calls Firecrawl search + Perplexity AI for web research
- **pepper-synthesize**: Uses Lovable AI to synthesize research into merchant-house voice content
- **pepper-apply-enrichment**: Applies approved content to pepper_overrides table

## Database Schema
- **pepper_research**: Stores raw Firecrawl/Perplexity results
- **pepper_enrichment_queue**: Holds AI proposals pending admin review
- **pepper_overrides** (extended): Added flavor_notes, aroma_notes, culinary_uses, source_citations, enrichment_version

## Workflow
1. Admin selects pepper from catalog
2. Clicks "Research Web" to trigger Firecrawl + Perplexity gathering
3. Clicks "Synthesize with AI" to generate enriched content
4. Reviews side-by-side comparison in modal
5. Approves (with optional edits) or rejects proposal
6. Approved content is committed to pepper_overrides

## Autonomous Runner (autorun)

Beyond the manual workflow above, enrichment can run unattended over the whole
`pepper_catalog`. A pg_cron job ticks every 2 minutes and POSTs
`{ "autorun": true }` to **pepper-scheduled-enrichment**, which processes a small
batch per tick (research if needed → synthesize with autoRewrite + autoPublish).
It is idempotent and self-healing: already-enriched and pending peppers are
skipped, a stale lock older than 15 min is treated as dead, and a pepper that
fails 3 times is dead-lettered so it can never retry forever.

State lives in the single `enrichment_settings` row:
`autorun_enabled`, `autorun_status`, `autorun_locked_at`, `autorun_last_tick`.

### IMPORTANT: two independent switches

The runner is gated by **both** the cron job and the `autorun_enabled` flag.
Either one being off stops work, and they are turned off by different things:

- **cron job 1** (`enrichment-autorun`, `*/2 * * * *`) — toggled manually.
- **`enrichment_settings.autorun_enabled`** — **the function turns this off by
  itself.** When the work-list empties it sets `autorun_enabled = false` and
  `autorun_status = 'complete'`. This is deliberate (it stops AI spend the moment
  the catalogue is populated), but it means the flag is almost always `false`
  when you come back to it.

Consequence: **re-enabling the cron job alone does nothing.** The first tick hits
the `!settings.autorun_enabled` guard, logs `autorun: disabled, nothing to do`,
and returns. The job will fire 720×/day looking alive while doing no work.

### Pause

```sql
select cron.alter_job(job_id := 1, active := false);
```

Preserves the schedule; the job just goes dormant. Safe to leave paused
indefinitely — the manual "Run Now" path in the admin panel does not use cron.

### Resume (after seeding a new expansion batch)

Seed `pepper_catalog` / `pepper_expansion_meta` **first**, then flip both
switches, or the runner will immediately mark itself `complete` again:

```sql
update enrichment_settings set autorun_enabled = true, autorun_status = 'running';
select cron.alter_job(job_id := 1, active := true);
```

Verify it is actually working rather than idling:

```sql
-- should be > 0 before you resume, and fall as the runner chews through it
select count(*) from pepper_catalog c
where not exists (
  select 1 from pepper_overrides o
  where o.pepper_id = c.id and o.enrichment_version > 0
);

-- autorun_last_tick should advance; status should read 'running', not 'complete'
select autorun_enabled, autorun_status, autorun_last_tick, last_run_count
from enrichment_settings;
```

`autorun_status = 'blocked_credits'` means synthesis returned 402 (AI credits
exhausted). That is transient and does not penalize the pepper — the loop stays
enabled and resumes on its own once credits return.

### Cost note

An idle tick is cheap but not free of noise: one pg_net POST, one edge function
invocation, one single-row select, then return. No AI or scraping calls are made
past the `autorun_enabled` guard. Left running from Aug–Dec 2026 it logged
~78,000 no-op invocations (~1.1% of the Pro plan's 2M/month allowance, $0
marginal) and ~78,000 junk rows in `cron.job_run_details`. Pause it when the
queue drains — the cost is obscured signal, not dollars.
