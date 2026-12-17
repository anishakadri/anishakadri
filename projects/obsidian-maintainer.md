# Vault maintainer

*A daily maintenance pipeline for a flat Markdown knowledge vault that separates probabilistic LLM proposals from deterministic validation and writes. One bounded model call suggests structure; Python scripts enforce every schema invariant, path rule, and state transition.*

2026 · Tool · Agentic Systems · Python, Claude, Obsidian, Todoist · Private repository

## What it is

A personal knowledge vault accumulates raw captures faster than anyone organises them. `obsidian-maintainer` is a scheduled Python pipeline that keeps a flat Markdown vault consistent across desktop and mobile sync without handing write authority to a language model. The central rule is simple: 'the LLM suggests, deterministic scripts decide'. The system handles bidirectional task sync, metadata hygiene, backlink suggestions, schema linting, and dashboard generation while leaving editorial judgement and file ownership with the human.

## Architecture & control plane

```mermaid
flowchart TD
    subgraph Daily["Daily run (daily.py)"]
        T1["1. todo: push #todo lines to outbound Todoist"] --> T2["2. pull: import inbound Todoist captures"]
        T2 --> T3["3. stamp & queue: backfill dates + SHA-1 dedupe -> queue.json"]
        T3 --> LLM["4. agent: 1-turn toolless Claude call -> triage.json"]
        LLM --> T5["5. apply: validate links, write Related lines, Wiki stubs"]
        T5 --> T6["6. lint: check schema + retired props -> report.md"]
    end

    subgraph Sync["Every 2 hours (run_sync.ps1)"]
        S1["pull_todoist.py"] --> S2["quota_reader.py"]
        S2 --> S3["dashboard_sync.py -> daily report note"]
    end

    subgraph Scribe["On-demand (zero-token CLI)"]
        SC["scribe.py: validated frontmatter, state & roadmap writes"]
    end

    T6 --> Vault[("Markdown Vault")]
    S3 --> Vault
    SC --> Vault
```

The daily pipeline (`daily.py`) runs a single sandboxed LLM call between deterministic preparation and write stages:

- **Sync (`todo`, `pull`):** Scans active project notes for `#todo` lines outside fenced code blocks, pushes them to a dedicated outbound Todoist project, logs each transfer, and strips the tag. A separate inbound script (`pull_todoist.py`) reads from a distinct Todoist project so outbound and inbound tasks cannot loop, guarded against stale locks, with optional routing into active projects or new spark notes.
- **Stamp & queue (`stamp`, `queue`):** Backfills missing `created` frontmatter dates from file modification times (since OS creation timestamps reset across syncs) and selects unprocessed notes (`spark`, `reference`, `journal`). Each note's SHA-1 body hash is tracked in local state so unchanged notes (or notes whose suggested links were deliberately deleted) are not queued again.
- **Bounded proposal (`agent`):** Invokes Claude (`claude -p`, Sonnet) with `--max-turns 1`, `--output-format json`, `--tools ""`, and an empty strict MCP config. With zero tools and a single turn, the model cannot read arbitrary files or mutate the vault; it receives a bounded JSON queue and returns a structured JSON proposal (`triage.json`).
- **Deterministic apply & lint (`apply`, `lint`):** Validates every proposed link ignoring case against a canonical title and alias index (avoiding Windows case collisions), deduplicates against existing body links, caps additions, and writes `Related: [[...]]` lines before updating the stored hashes. Unknown concepts that recur across two or more notes trigger a verified Wikipedia reference stub. `lint` checks every note against the vault schema (allowed `type` values, `status` restricted to projects, required `priority` on active work, and banned retired properties) and emits a dated run report with a structural baseline.

Two deterministic utilities handle structured state outside the daily run. `scribe.py` is a local CLI writer with no model calls for programmatic updates (`set-props`, `update-state`, `tick-roadmap`, `append-backlog`, `record-spike`) that validates enum domains, quotes YAML safely, and parses Markdown H2 spans while ignoring fenced code blocks. `dashboard_sync.py` runs every two hours to refresh a fenced marker block (`<!-- TODAY:START -->` … `<!-- TODAY:END -->`) inside a dedicated daily report note, leaving the home note untouched for manual edits. Every script supports `--dry-run`, atomic JSON state writes, OS keyring credential lookup, and environment variable overrides (`OBSIDIAN_VAULT`, `MAINTAINER_DATA`) for isolated test runs on a mock vault.

## Why this pattern matters for agentic systems

Agents given direct write access to a vault introduce silent schema drift, partial writes, repeated passes over notes already handled, and wasted tokens on routine bookkeeping. Restricting the model to a toolless proposal step inside a deterministic control plane keeps failures contained and easy to trace. State transitions become verifiable and idempotent; dry runs and unit tests exercise the exact write path without calling an LLM; and local writers like `scribe.py` remove model latency and hallucination risk on routine state changes. Human decisions stay where judgement matters – choosing active projects, editing prose, or deleting unwanted links – while the scripts enforce the schema and file rules.

## Limits & trade-offs

Deterministic rules are brittle whenever note conventions evolve: migrating from an earlier taxonomy with more stages to a leaner core schema required dedicated batch migration scripts, backups, and explicit checks for retired properties in the linter. Filesystem sync introduces a concurrency hazard, so large scripted migrations still require closing the desktop and mobile clients beforehand. Semantic triage is also limited: the pipeline does not judge whether a raw note is worth keeping, merge overlapping drafts, or prioritise competing projects. Those choices stay manual so the vault remains predictable and auditable.
