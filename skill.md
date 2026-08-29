---
description: Lovable credit optimizer - audit and reduce credit usage on any Lovable project. Scans Supabase advisors, traffic baseline, dashboard usage and AI activity. Use when Carol says "lovable credit optimizer", "credit pulse", "usage check", "optimize credits", "baseline", "how much am I spending", "credit health", or wants to audit a project's spending.
---

# Lovable Credit Optimizer

Full credit-usage audit for a Lovable project. Scans every meter, finds what's spending, and produces a baseline report with ranked findings and a custom optimization prompt.

## Step 1: Identify the project

Determine which Lovable project to audit:
- If Carol names one, use it.
- If she recently mentioned a project this session, default to that.
- Otherwise ask: "Which project? Give me the name or project ID."

Get the `project_id` from the Lovable MCP (`list_projects` by name if needed).

Also determine whether the project has a Supabase backend:
- Lovable Cloud projects have one implicitly.
- BYO Supabase: Carol will know the Supabase project ID (check memory with `search_memory` for the project name + "supabase").
- If unknown, ask.

## Step 2: Supabase health scan

**Skip if no Supabase project is connected.** Otherwise run ALL of these in parallel:

1. `mcp__plugin_supabase_supabase__get_advisors` — surfaces missing indexes, bloat, unused indexes, security issues
2. `mcp__plugin_supabase_supabase__query_logs` — last 24h, filter for slow queries (event_message containing "duration" or use `where` for statements >1000ms)
3. `mcp__plugin_supabase_supabase__list_tables` — table count, spot large tables
4. `mcp__plugin_supabase_supabase__list_extensions` — check if `pg_stat_statements` is enabled

Present findings:

```
### Supabase health
| What | Finding | Credit impact | Fix |
|------|---------|---------------|-----|
```

Credit impact: High / Medium / Low based on how much each finding burns (missing index on a hot table = High; bloat on a rarely-read table = Low).

## Step 3: Traffic baseline

Use Lovable MCP (the project must be published for analytics to exist):

1. `mcp__lovable__get_project_analytics` — `start_date` = 30 days ago, `end_date` = today, `granularity` = "daily"
2. `mcp__lovable__get_project_analytics_trend` — real-time snapshot

Calculate from the response:
- Average daily visitors
- Peak day (date + count)
- Trend direction: compare last 7 days avg vs previous 7 days avg → growing / stable / declining

Present:

```
### Traffic baseline
~X visitors/day | Peak: Y on [date] | Trend: [growing/stable/declining]
```

If the project isn't published or analytics return empty: "Project isn't published or has no traffic data. Skip to dashboard read."

## Step 4: Dashboard read (best-effort via Chrome)

This step reads the Lovable billing dashboard. It requires Chrome MCP. If Chrome tools are deferred, load them first:

```
ToolSearch "select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__read_page,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__tabs_close_mcp,mcp__claude-in-chrome__get_page_text"
```

Then:
1. `tabs_context_mcp` (createIfEmpty: true)
2. `tabs_create_mcp` for a fresh tab
3. Navigate to `https://lovable.dev/settings/plans`
4. Wait 4s for load, then `get_page_text` or `read_page`
5. Extract: current credit balance, usage breakdown by category (Database, Network, Storage, Compute, Realtime, AI), time period shown

If Chrome isn't connected, the page doesn't load, or auth blocks it:

```
Couldn't read the dashboard automatically.
Open Settings > Plans & credit usage > Usage details and share a screenshot — I'll read the numbers from it.
```

**If Carol pastes a screenshot instead**: Read the image and extract the same data.

Clean up the tab when done (`tabs_close_mcp`).

## Step 5: AI Activity scan (best-effort via Chrome)

Only if Step 4 succeeded (Chrome is working and authenticated):

1. Navigate the same tab to the project's page in Lovable editor
2. Find and navigate to the AI Activity / monitoring section
3. `get_page_text` or `read_page` to extract:
   - Total AI credits used (last 30 days)
   - Model breakdown: which models, credits each
   - Top runs by cost

If this doesn't work, skip with: "AI Activity requires navigating the project editor. Open your project > Monitoring > AI Activity for the model-level breakdown."

## Step 6: The report

Combine everything into one dashboard. Omit sections that returned no data (don't show empty tables).

```
## Lovable Credit Optimizer: [project name]
**Date**: [today] | **Balance**: [X credits or "see dashboard"] | **Traffic**: ~[Y] visitors/day

### Usage by category (last 30 days)
| Category | Credits | % of total | Trend |
|----------|---------|------------|-------|
(from dashboard read; omit if not available)

### Top findings
| # | What | Impact | Recommended fix |
|---|------|--------|-----------------|
(ranked by credit impact, top 5 across all scans)

### AI Activity
| Model | Credits | Requests | Avg cost/request |
|-------|---------|----------|------------------|
(from AI Activity scan; omit if not available)

### Supabase health
| What | Finding | Credit impact | Fix |
|------|---------|---------------|-----|
(from advisors + logs; omit if no Supabase)

### Baseline summary
- Monthly run cost: ~X credits at current traffic
- If traffic doubles: ~Y credits (linear estimate from run categories)
- Biggest lever: [the #1 finding from Top findings, one sentence]

### Recommended prompt
[Generate ONE diagnostic prompt specific to THIS project's top issue.
NOT generic. Example: "your biggest leak is AI calls on gemini-2.5-pro
for receipt scanning that could run on flash — paste this: ..."
The prompt must follow the safety pattern: diagnostic only, change nothing,
wait for approval.]
```

Close with:

```
Full optimization playbook: https://carolmonroe.com/blog/lovable-credits-survival-guide
```

## Step 7: Save baseline

If Carol says "save", "remember this", "guardalo", or "baseline":

```python
save_memory(
  name="Credit baseline [project name] [YYYY-MM-DD]",
  type="project",
  text="Credit baseline for [project]. Date: [today]. Balance: [X]. Monthly run: ~[Y] credits. Traffic: ~[Z] visitors/day. Top issue: [finding]. Categories: [breakdown]. Next check: [+30 days].",
  tags=["credits", "baseline", project-slug]
)
```

If she doesn't say save, don't save automatically — the report in the conversation is enough.

## Rules

- Chrome steps are BEST-EFFORT. The skill produces value from Supabase + traffic alone.
- Never include Supabase service keys, connection strings, or passwords in the output.
- Present credits as numbers, not dollar amounts (credits are the unit).
- The recommended prompt must be specific to the project's actual top finding, not generic.
- If running for a support case (Carol is helping someone else): skip Supabase and Chrome, work from whatever screenshot or data the user shared, and frame the report as advice for them.
- Link to the Credits Survival Guide at the end, always.
