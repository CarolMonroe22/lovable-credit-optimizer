# Lovable Credit Optimizer

A Claude Code skill that audits and reduces credit usage on any Lovable project.

**What it does:**
- Scans your Supabase backend (missing indexes, slow queries, bloat)
- Pulls your traffic baseline from Lovable analytics
- Reads your Usage details dashboard (best-effort via browser)
- Reads your AI Activity breakdown (model costs, call frequency)
- Produces a ranked report with your biggest levers and a custom diagnostic prompt

**How to use:**

1. Install the skill in your Claude Code session:
```bash
claude install-skill CarolMonroe22/lovable-credit-optimizer
```

2. Run it:
```
/lovable-credit-optimizer
```

Or just say "optimize my credits" or "credit health check" in any session with the skill installed.

**Requirements:**
- Claude Code with Lovable MCP connected
- Supabase MCP connected (optional, for database health scan)
- Chrome extension (optional, for dashboard and AI Activity reads)

The skill degrades gracefully: Supabase + traffic data alone produce a useful report even without browser access.

**Full guide:** [The Lovable Credits Survival Guide](https://carolmonroe.com/blog/lovable-credits-survival-guide)

**By Carol Monroe** — [carolmonroe.com](https://carolmonroe.com)
