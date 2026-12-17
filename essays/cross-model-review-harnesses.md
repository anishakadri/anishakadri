# Why agents drift when reviewing their own work, and three harness patterns that catch it

*When an agent grades its own diff inside the same context window, what is it actually checking: the code, or its own rationale?*

Coding agents rarely fail on an isolated turn. Over long sessions, unexamined assumptions compound across turns and rewrite the goal. This essay outlines three lightweight harness patterns from my playbook across models (cold review by another model, gated autonomy, and deterministic state syncing) and the gaps they leave open.

Written December 2026 · Essay · Agentic Systems & Evaluation

## The failure mode

Ask a coding agent to review a patch it just wrote in the same conversation, and it usually agrees with itself. Every shortcut from ten turns earlier is still in its context window, paired with the reasoning that made it seem sensible. Verifying its own output asks the model to argue against its own prior reasoning.

Long sessions invite two quieter failures. Specification drift happens when small, unlogged implementation choices accumulate until the code satisfies a different contract from the one agreed at the start. Bookkeeping bloat happens when agents burn thousands of tokens rewriting trackers, toggling checkboxes, and editing metadata files by hand, risking corrupted prose or broken YAML frontmatter on every pass.

These are harness problems rather than capability limits, and simple structural constraints catch most of them.

## Three harness patterns that hold up

### 1. Cold review by another model (`/review`)

Review rigour should scale with blast radius. Routine small and medium tasks – fixes in a single file, helper scripts, minor refactors – run the test suite and a quick check against explicit 'Done when' criteria. Paying for a second model pass on a patch of ten lines adds latency without proportionate signal.

Large or risky changes (architectural shifts, security boundaries, data migrations, refactors across many files) go through a cold review by a different model family. A fresh session without write access inspects the diff, test results, and specification without seeing the author's reasoning trace: Gemini work is reviewed cold by Claude, and Claude work by Gemini.

Stripping the trajectory matters as much as switching model families. Because the reviewer sees only the contract and the artefact, it has no attachment to how the patch evolved. Mechanical defects it catches, such as missing tests for edge cases, lint errors, and clear bugs, are fixed silently and verified again before anything reaches me. Only architectural or product trade-offs escalate, paired with a structured report that puts uncertain claims first and flags irreversible downstream effects.

### 2. Gated autonomy

Unconstrained agents create expensive surprises, while constant check-ins reduce an agent to slow autocomplete. The useful boundary is rework cost.

My harness enforces one rule: never pause mid-execution for cheap, reversible choices. For naming, helper layout, or local refactors, the agent makes the call, logs it in the active specification, and keeps moving. It interrupts only at agreed gates where rework is expensive: goal and architecture selection, creative direction, and final acceptance.

Layered output keeps those gates scannable. Chat carries only a compact summary of what ran, what passed, and which decisions need approval, while exhaustive diffs and experiment logs stay in linked repository reports. On acceptance, shipped specifications are archived and living documentation is synced against recent commits so stale plans never poison later sessions.

### 3. Deterministic state sync

Models are poor databases. Asking an LLM to read a long project note, locate a roadmap item, flip a frontmatter field, and rewrite the whole file is slow, expensive, and fragile.

Structured state updates belong in deterministic code. At agreed gates, spike completion, or final acceptance, the agent calls a small stdlib Python CLI (`scribe.py`) to update YAML frontmatter, merge bounded state blocks (current state, pending decisions, active backlog), tick completed roadmap items, or append a linked spike note. A `--dry-run` flag guards note matching, and surrounding charter prose is never touched. This saves tokens and keeps stochastic reasoning in the model while leaving state mutation to a schema and parser.

## Limits & open questions

These patterns curb obvious drift, but three gaps remain.

Review by another model does not remove correlated blind spots. Frontier models trained on overlapping corpora and similar preference data still share biases; both can endorse an idiomatic abstraction that violates a domain invariant. Cold review is also bounded by specification clarity. When 'Done when' criteria are loose, a cold reviewer either invents stricter requirements or defaults to praise without checking substance. Deterministic scripts guarantee syntactic integrity, not truth: if an agent passes an overly optimistic summary to the CLI, the script faithfully persists a plausible falsehood.

The larger gap is quantitative evaluation. My evidence so far is observational across daily engineering and research sessions, not a controlled benchmark. Properly measuring harness effectiveness requires logged trajectories over a fixed task suite, tracking defect escape rate, human rework minutes, token overhead per caught bug, and unnecessary escalations across three setups: warm review by the same model, cold review by the same model, and cold review by another model. Isolating the effect of context reset from model diversity is the experiment I would run first.
