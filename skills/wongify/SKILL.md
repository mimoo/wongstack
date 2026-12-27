---
name: wongify
description: Audit a codebase's git history, issues, benchmarks, and past agent conversations to find recurring manual tuning problems and convert them into unattended auto-research loops. Use when the user wants to find auto-research opportunities, replace repeated human-in-the-loop work with a valid environment, or scaffold a continuous optimization arena.
---

# wongify

**Wongifying** a problem means finding a place in a codebase where a human keeps acting as the sensor or evaluator across many small changes, and converting it into a valid, pass/no-pass environment where an agent can hill-climb unattended (inspired by the [Wong Test](https://cryptologie.net/posts/the-wong-test-how-to-get-agents-to-do-anything-almost-anything/) and Karpathy's auto-research).

Run Stage 1 by default. Only enter Stage 2 after the user picks a candidate to build.

---

## Stage 1: Audit and propose (read-only)

Do not write code in Stage 1.

### 1. Gather real evidence from the repo

Do not invent generic engineering chores ("increase test coverage", "optimize bundle size") unless the history proves they are active bottlenecks. Inspect what is available:

- **Git history (last 60-90 days):** highest-churn directories, files, prompts, heuristics, and recurring commit themes.
- **Existing checks and benchmarks:** test suites, evals, fixtures, performance scripts, or invariants.
- **Issues, PRs, and docs:** recurring pain points, TODOs, or design rules that keep getting revisited.
- **Past agent conversations / threads** (if accessible in your environment): long threads with heavy human back-and-forth or repeated manual inspection.

### 2. Filter for auto-researchable problems

- **Keep:** open-ended problems that humans keep manually tuning, grading, or debugging over time (prompts, ranking/routing heuristics, classifiers, compilers/verifiers, scheduling policies, reliability/fuzzing gaps, latency/token waste).
- **Skip:** one-off greenfield features, finished migrations, and pure aesthetic taste with no valid proxy.

### 3. Design the top 3 loops

Pick the top 3 opportunities and rank them from **easiest valid environment to hardest**. For each one, specify:

1. **Evidence:** exact files, commit counts or SHAs, issues, or past threads showing repeated manual effort.
2. **Mutable box:** the narrow surface (files, prompts, config, or isolated module) the optimizing agent is allowed to edit. Keep unrelated plumbing out of the box.
3. **Metric + Goodhart defense:**
   - The scalar or pass/no-pass target to optimize.
   - How a lazy or clever agent would game the naive metric.
   - The concrete counter-check that blocks gaming (e.g. locked holdout split, mutation testing, complexity/length penalty, invariant gate, or differential critic).
4. **Valid environment & attribution:**
   - How to measure one small hypothesis at a time with clear attribution from diff to score (avoid bundled multi-change waves and high-variance `n=1` poker runs).
   - What human or deployment bottleneck currently blocks many unattended repetitions, and how to remove it (e.g. offline replay fixtures, local harness, or bundle push).
5. **Deliberate practice ladder (Level 1 -> Level 3):**
   - **Level 1:** the smallest, cleanest valid gate to build first.
   - **Level 2 / Level 3:** how to raise difficulty once the Level 1 harness produces real, non-gamed wins.

End Stage 1 by asking which opportunity the user wants to scaffold at Level 1 (or whether to refine the metric / Wong Test first).

---

## Stage 2: Scaffold the Level 1 arena (only after user approval)

Once the user selects a candidate and agrees on its metric and Goodhart defense, build the minimal Level 1 harness before running any optimization:

1. **Isolate the evaluator from the mutable box.** The optimizing agent must not edit the scorer, holdout set, or guardrail checks.
2. **Create a single-command scorer** that runs cleanly without human input and prints structured output (`score`, `cost` or `latency`, `guardrails_passed`, per-case breakdown for dev only).
3. **Freeze the dev / holdout split** (or replay fixtures / mutants) so runs are comparable over time.
4. **Write a short `program.md`** in the arena directory specifying:
   - the mutable box and off-limits files,
   - the exact scoring command and acceptance rule,
   - one hypothesis per commit (keep on verified improvement, revert on failure or tie with added complexity),
   - anti-overfitting rules (never hardcode dev-case names or narrow workarounds; prefer deleting complexity at equal score).
5. **Create an append-only `results.tsv`** (`commit`, `hypothesis`, `dev_score`, `cost`, `guardrails`, `status`) and record the unmodified **baseline** run to prove the harness works end to end.
