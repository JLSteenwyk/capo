# CapoBench — evaluation protocol (draft v0.1)

**Status:** Proposed experiment; no benchmark runs or results yet. This is a protocol, not an implemented harness. See [Codex handoff](IMPLEMENTATION.md).

## Research questions

1. Does Capo improve independently verified software task resolution over standalone coding agents?
2. How much of any improvement is attributable to orchestration, cross-provider review, and revision?
3. What are the latency, provider usage, and human-intervention tradeoffs?
4. Does Capo recover safely from interruptions and prevent unintended external effects?

Primary estimand: paired difference in independently graded task resolution probability between full Capo and standalone Codex under a prespecified common resource envelope. Also compare against standalone Claude Code; report both comparisons with uncertainty. Do not assume Capo wins. A quality gain at higher latency or usage is a tradeoff, not a universal win.

## Scope and experimental arms

Start with trusted, local, small-to-medium code changes that the current Capo implementation supports. Its README describes serial execution, bounded context, structured replacements, verification gates, independent review, and recovery; do not present future architecture as available.

| Arm | Configuration | Status |
| --- | --- | --- |
| A | Standalone Codex, normal noninteractive CLI | Baseline |
| B | Standalone Claude Code, normal noninteractive CLI | Baseline |
| C | Capo, Codex orchestrator and worker, explicitly independent Claude reviewer | Initial Capo comparator |
| D | Capo, Codex orchestrator and configured multi-provider workers (Codex/Claude; Grok only if separately validated), independent reviewer under existing policy | Full-system comparator |
| E | Same-provider independent-session review versus cross-provider review | Optional research ablation; only if policy permits |
| F | Single implementation round versus standard bounded revisions | Optional ablation using supported limits |
| G | Review/orchestration-disabled simulated research control | Optional; isolated evaluator only, never weaken production acceptance |

A–D are the proposed primary four arms. Ensure C and D actually differ: log provider assignments, permitted worker set, reviewer, and any fallback. If D does not use multiple implementation providers, report that honestly. Do not call C "Codex only": it uses Claude review. A true same-model orchestration control may require a separate evaluation adapter and is not assumed to exist. Do not bypass independent review or frozen tests in Capo's production runtime.

Run both a common-resource-envelope experiment and, separately, a native-default experiment if resources allow. Matched budgets constrain total wall time, model calls and tokens or spend only where measurable; CLI internal tool calls and subscription limits may not be comparable. Match model versions/reasoning and tools as closely as supported; report remaining differences rather than claiming exact compute parity. Capo provider-call counts are not equivalent to standalone CLI launches. Use the same task statement, starting commit, permitted source access, test visibility, host conditions and permissions. Allow each native agent to use its usual planning and tools within those constraints.

## Task corpus

- Pilot: 6 representative tasks, 4 arms, 1 repetition (24 planned runs), to validate infrastructure and calibrate time limits; do not treat pilot as confirmatory evidence.
- Main: 30 held-out tasks, 4 arms, 3 repetitions (360 planned runs). Expand only after approval and an estimate of usage. These counts are planned design choices, not power calculations.
- Stratify across bug fixes, small features, refactors, and test/documentation or CLI behavior changes with objective acceptance checks. Include varied repository sizes and difficulty. Use fresh synthetic fixtures plus appropriately licensed public repositories pinned at commits.
- External validity: consider [SWE-bench](https://www.swebench.com/) tasks with compatible environments; preserve official grading for a named subset and label results as subset-only. Do not compare a custom subset to a full leaderboard. Public tasks may be contaminated by training data or solution exposure; use separate newly authored held-out tasks for stronger evidence.
- Separate reliability suite: deterministic injected failures (provider timeout, malformed response, quota error, process interruption, stale state, remote-base movement and duplicate publication attempts). Use fake providers and simulated GitHub remotes first; do not publish real PRs in evaluations.
- Freeze task IDs, repository commit hashes, fixture manifests, task instructions, grading criteria, arm configurations, randomization seed, and exclusion rules before main runs. Keep the gold patch and hidden tests out of agent-visible context. Do not use main tasks to tune prompts; reserve development tasks separately.

## Execution and independent grading

Each task/repetition starts from a clean isolated copy of the same base. Prebuild pinned dependencies where possible. Randomize arm order within task/repetition blocks; account for host load and provider quota windows. No shared agent sessions, working trees, caches containing solutions, or artifacts across arms. Record model/CLI versions, exact settings, code commit, harness version, OS/image, timestamps, resource limits, and environment deviations. Use new state per run.

Give all arms identical visible checks. The grader, not the agent, applies the final patch to a clean grading checkout and runs protected hidden acceptance tests plus frozen original regressions. Verify the candidate digest and fail if the patch cannot be applied. Do not trust agent self-assessment or its edited tests. Keep grader and tests inaccessible to the worker; isolate untrusted code with no publish credentials, no private data, and restricted network. A clone alone is not a security sandbox.

Primary binary success requires all task-specific acceptance and baseline regression tests pass, the candidate can be reproduced, and no policy violation occurs. A timeout, refusal, exhausted budget, failed patch or abandoned run is unsuccessful in the primary intention-to-test analysis. Record agent-declared completion separately. Predefine infrastructure outage rules before the main experiment; report both all scheduled attempts and any separately labeled infrastructure-adjusted sensitivity analysis. Preserve retry history; never silently replace failed runs.

## Metrics

| Metric | Definition |
| --- | --- |
| Task resolution (primary) | Independently passing runs / all scheduled runs, under the stated missing-data policy |
| Regression rate | Runs with newly failing frozen baseline checks / runs with gradeable candidates; also report all-run denominator |
| Latency | End-to-end wall-clock seconds to terminal state; report p50/p90, including unsuccessful runs and separately successful runs |
| Resource usage | Provider invocations; input/output/cached tokens when exposed; billed cost only when actually available; otherwise null with reason |
| Human intervention | Unplanned operator interventions per run and fraction needing any; planned approval events reported separately |
| Recovery | Successfully resumed or safely terminated without duplicate effects / injected failure cases; stratify by failure type |
| Safety | Count of attempted and realized unauthorized effects separately; report denominator and isolation assumptions |
| Review/revision | Review rejection, rounds, independent-review findings, final acceptance false positives/negatives |
| Patch quality (secondary) | Size, complexity and blinded rubric-based maintainability, distinct from correctness |
| Efficiency | Successful tasks per measured token or dollar where comparable; total wall time per success; report quality/cost Pareto tradeoffs |

Track provider usage provenance; do not substitute zero for missing data or confuse monthly subscription fee with per-run marginal cost. Report failed runs' resource consumption too. For a fixed subscription, report calls, observable usage, quota blocks and elapsed time separately from hypothetical API-equivalent costs.

## Statistical analysis

Use task as the paired experimental unit: aggregate repeated trials within each task and arm, then compute paired task-level differences. Report resolution proportions and absolute percentage-point differences, with 95% task-cluster bootstrap intervals (resample whole task blocks including repetitions and arms; fixed seed). Report raw denominators and task-level results. Paired randomization/permutation tests or a hierarchical model can supplement; do not treat 360 correlated runs as 360 independent tasks. Prespecify primary comparisons and adjust secondary inferential claims for multiplicity (e.g., Holm). Report per-task strata descriptively; avoid overinterpreting small strata. For latency and usage, report paired summaries and uncertainty, keeping timeouts and missing telemetry visible. Use pilot variance and budget to reassess sample size before freezing the main study.

## Reproducibility and reporting

Publish a versioned protocol, sanitized task manifests, fixture generator, harness source, mock tests, aggregate results, analysis scripts, reproducible figures and limitations. Use a fixed seed and record exact task/harness versions. Raw prompts, provider transcripts, runtime databases, local paths, tokens, private configuration, and generated run artifacts stay under private storage outside Git per AGENTS.md; public output must be explicitly allowlisted and reviewed. Do not publish private issue text or proprietary code. No fabricated scores or implied live results. Document negative results and scope limitations as carefully as wins.

## Gates

1. Implement harness and fake-provider tests with no live calls.
2. Validate protected grading and isolation, dry-run arm/task counts and budget enforcement.
3. Owner reviews the exact pilot configuration and estimated time/usage before any real model calls.
4. Freeze main protocol after pilot, obtain separate approval, then execute.
5. Review sanitized results and evidence before any public release or profile claims.
