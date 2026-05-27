# Daily Intelligence Brief (agent)

A write-up of an autonomous agent I built that produces a single, curated AI-intelligence brief every morning. It reads a lot of noisy sources, decides what actually matters, and writes a tight digest, on a schedule, unattended.

> Sanitized case study, not the running deployment. Source lists, prompts, endpoints, and credentials are intentionally omitted.

## Why

I was drowning in feeds. I wanted one trustworthy brief a day that reflected *my* interests, flagged when multiple credible sources converged on the same thing, and did not waste money re-reading what it had already seen. So I built an agent to do it.

## What it does

- **Multi-source ingest.** Pulls from video transcripts, social posts, newsletters, news feeds, and direct LLM passes into a normalized inbox.
- **Source tiering.** Each source carries a trust tier, and items are tagged with their tier so the reader can weight them.
- **Convergence detection.** When several independent, higher-tier sources land on the same signal inside a time window, the brief flags it as a convergence rather than repeating it five times.
- **Freshness gating.** Stale or already-covered items are filtered so the brief stays about what is new.
- **Reader-profile aware.** The output is shaped by a profile of what I care about, so it is a brief for me, not a generic newsletter.

## Design notes

- **Cost-routed across model tiers.** Cheap models do the bulk prep (dedup, triage, summarizing); a stronger model only does the final synthesis. This is where most of the cost discipline lives.
- **Cache-aware.** The expensive failure mode is re-processing the same context repeatedly, so the pipeline is built to reuse work and avoid reactive re-runs.
- **Separation of ingest and judgment.** Gathering is mechanical and parallel; interpretation is a distinct, smaller step. Keeping them apart made both easier to debug and cheaper to run.
- **Runs unattended on a schedule** and self-heals around common failures (a flaky source, a transient API error) instead of producing a broken brief.

## What I learned

- For an agent that runs daily, cost is dominated by how many model *turns* you take and how much context you re-read, not by output length. The lever is fewer, better-batched passes.
- Source tiering plus convergence detection is a simple, powerful way to turn volume into signal.
- A reader profile is what separates a useful brief from a generic feed reader.

## Stack

Python, scheduled execution, multiple ingest adapters, a tiered prompt and model-routing layer, and a structured knowledge base for output. Effectively a small one-person AI product.
