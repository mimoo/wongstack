# wongstack

Agent skills for turning manual engineering loops into unattended, verifiable workflows, and keeping agent communication readable.

## Install

Using the `skills` CLI (works across Claude Code, Codex, Cursor, and other Agent Skills harnesses):

```bash
npx skills add mimoo/wongstack
```

Or in Claude Code as a plugin marketplace:

```bash
claude plugin marketplace add mimoo/wongstack
claude plugin install wongstack@wongstack
```

Or copy a skill directory from `skills/` directly into your agent's skills folder (`.agents/skills/` or `.claude/skills/`).

## Skills

### [`wongify`](skills/wongify/SKILL.md)

Find the problems in your codebase where a human keeps acting as the sensor or evaluator, and convert them into Karpathy-style auto-research loops that agents can hill-climb unattended.

- **Stage 1 (default, read-only):** Audits recent git churn, issues, benchmarks, and past agent threads to surface the top 3 recurring tuning problems, ranked from easiest valid environment to hardest. Designs the mutable box, metric, Goodhart defense, attribution setup, and Level 1 starting gate for each.
- **Stage 2 (on approval):** Scaffolds the Level 1 arena: a frozen single-command scorer, dev/holdout fixtures, `program.md`, and an append-only `results.tsv` initialized with a baseline run.

### [`one-by-one`](skills/one-by-one/SKILL.md)

Fight AI text fatigue. Presents findings, plans, or audits one item at a time in short, plain, example-driven friend-to-friend prose instead of walls of text, and tracks open items in `~/.wongstack/short-term-memory/` so nothing gets forgotten.

Background reading:
- [The Wong Test: how to get agents to do anything (almost anything)](https://cryptologie.net/posts/the-wong-test-how-to-get-agents-to-do-anything-almost-anything/)
- [Dealing with the unknown](https://cryptologie.net/posts/dealing-with-the-unknown/)
