# Codex implementation handoff — CapoBench

Read [the protocol](README.md), root AGENTS.md, README.md and relevant architecture, recovery and operations docs. Inspect current implementation and tests before choosing interfaces. This is authorized planning documentation only; do not execute live provider calls, consume subscription quota, or publish benchmark results until the owner explicitly authorizes the run.

## Objective
Build a reproducible, standalone benchmark harness for Capo and baseline coding agents that can run in authenticated local environments later. Keep evaluation instrumentation separate from production policy. Reuse the existing provider adapters, receipts, artifacts and fake-provider fixtures where sensible. Do not introduce runtime dependencies into Capo unnecessarily.

## Proposed layout (adapt after inspection)
- benchmarks/tasks/: public synthetic fixture manifests and task descriptions; hidden grader material is separately mounted and not exposed to agents.
- benchmarks/config/: example configurations with synthetic values and explicit version/limit settings.
- benchmarks/harness/: task preparation, adapter interface, runner, independent grader, telemetry and sanitized reporting.
- benchmarks/tests/: deterministic fake-provider and local git fixture tests.
- benchmarks/analysis/: statistical summaries and reproducible plots.
- Private runtime directories outside Git for working copies, transcripts, logs, database, results and hidden tests.

## Implementation milestones
1. Inventory actual Capo command interfaces, state/events and artifact formats. Confirm flags and model/CLI versions locally without invoking paid or subscription model calls. Record which protocol arms are currently implementable; do not weaken existing review/acceptance policy for ablations.
2. Define versioned task and run schemas. Each task has stable ID, repo/fixture source, immutable base SHA or fixture hash, category/difficulty, public prompt, visible checks, independent grader reference, timeout and allowed paths/actions. Each run has task ID, arm ID, repetition, randomization block, configuration hash, harness and Capo revision, provider and CLI metadata, host/image fingerprint, limits, start/end/elapsed, terminal status and failure reason, candidate digest, independent test counts/outcomes, policy events, planned/unplanned human interventions, recovery outcomes, provider calls, usage fields and provenance. Missing counters are null with reason, not zero. Use monotonic time for elapsed durations.
3. Build a deterministic fixture generator and plan/dry-run command. Produce a randomized run manifest from a seed, reject duplicate IDs and invalid configs, estimate maximum wall time and provider calls when bounded. No model calls during plan or default CI. Provide six pilot tasks across bug fixes, features, refactors and CLI/test behavior, with independently protected acceptance and frozen regression tests. Include deliberate wrong-patch and test-tampering cases for grader validation.
4. Build adapter interface: prepare, run, cancel, collect candidate/telemetry and reconcile. Start with fake adapters; then implement standalone Codex and Claude CLI adapters using verified local flags and the Capo adapter using supported CLI/state. No remote writes; use disposable local repos, isolated state and sanitized environment. Disable Slack, schedules, external publication and uncontrolled integration effects for evaluations. For untrusted fixtures, use OS/container isolation with no publishing credentials and controlled network/tool permissions. Provider authentication must not be copied or logged. No silent paid API fallback.
5. Implement independent grading of final patch in a fresh checkout, with tests outside worker write/read access as appropriate and protected test hashes. Grade without relying on agent-reported completion. Record failed application, timeout, safety violation, and regression reasons. No gold solution exposure; no test weakening or retry erasure. Fail closed on uncertain process ownership; prevent duplicate work/effects on resume.
6. Add separate deterministic reliability cases: timeout, invalid schema, quota block, interrupted supervisor, uncertain process, stale state, base movement, duplicate publication and unauthorized action proposal. Use fake providers and local/mock remotes; no real external writes. Explicitly verify cleanup, receipts and safe recovery.
7. Add reporting: run table, task-level paired results, 95% task-cluster bootstrap, success denominators, failure categories, p50/p90 latency, resource provenance and missingness, intervention counts, recovery by failure type, efficiency/quality tradeoffs. Do not pool correlated repetitions as independent tasks. Add illustrative plots using synthetic data only, labeled as such. Public export is allowlisted aggregates and sanitized metadata only; never commit raw traces or hidden/private data.
8. Add operator instructions, versioned configuration, dry-run examples, test commands and expected output. Run existing Capo unit tests for any meaningful runtime changes, plus new mock tests. Ensure no live integration is called by default. Inspect staged files for sensitive material under AGENTS.md.
9. Stop at pilot-ready milestone. Present exact task/arm list, model versions, time and quota caps, isolation conditions, expected consumption and unresolved constraints for owner approval. Do not launch pilot or main runs automatically. After an approved pilot, freeze main protocol and seek a separate execution approval.

## Proposed CLI contract (not implemented)
- plan: validate config and emit run manifest only.
- run: requires explicit live authorization for real adapters; mock is safe default. Enforce per-run and experiment-wide budgets; stop on quota or auth ambiguity.
- grade: independently reproduce and score candidates.
- resume: reconcile prior state, do not blindly rerun uncertain jobs.
- report: private detailed outputs plus explicit sanitized public export.
Use existing project conventions and choose command spelling after inspecting the code.

## Acceptance criteria for the infrastructure milestone
- All four proposed primary arms represented in config or marked blocked with concrete reasons.
- Identical immutable task inputs and grading for every arm; dry-run generates 24 pilot and 360 main run slots from the protocol defaults.
- Mock end-to-end run yields reproducible records and correctly distinguishes correct, wrong, regression, timeout, missing telemetry, and unsafe candidates.
- Unit tests demonstrate protected grading, budget stop, cancellation, resume idempotence, and secret-free allowlisted export.
- Tests and dry-run execute without any live provider call or external publication.
- Clear status distinguishes implemented, mocked, and live-verified behavior. No measured Capo performance claims before real evaluation.

## First task prompt
Implement milestones 1–3 only, inspect the repository before modifying it, keep the existing Capo acceptance rules unchanged, and report what remains blocked. Work in reviewable commits according to AGENTS.md. Do not run live benchmarks.
