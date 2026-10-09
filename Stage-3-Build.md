# Stage 3: Build

AI writes the tests and code. Institutional knowledge is kept as versioned, machine-readable `CLAUDE.md` files and required skills.

**Commits:** plan.md

## Details

### Plan mode as the default starting point

Work starts with a generated plan. In plan mode, Claude reads the codebase without changing anything. The engineer lets Claude Code interview them about the approved spec, corrects the plan before any coding, and commits the approved plan as `plan.md`. The prerequisites are the intent or spec artifact and `CLAUDE.md`.

1. Start a plan-mode session.
2. Give Claude the intent and spec, and ask for an implementation plan that names the files to change, the order of work, and the tests that prove it works.
3. Question the plan: look for breaking changes, risky steps, and options Claude left out.
4. Iterate until another engineer could follow the plan.
5. Commit the approved plan. It joins the audit trail, and the eventual diff is checked against it later.
6. Let Claude implement.
7. Consider a hook that keeps the implementation in sync with the plan.

### Auto mode

The engineer iterates on and approves the plan, and Claude applies the changes immediately. This becomes viable once the setup has matured: a tuned `CLAUDE.md`, skills, hooks that reduce risk, and a good test suite.

### Legacy systems

Decide which system is the source of truth. One option is to treat the markdown files as working copies. Otherwise Claude enforces a markdown-first approach. Record the lineage to make the transition easier.

### CLAUDE.md

This file gives Claude the context a new engineer would need: architecture, conventions, commands, known mistakes and descriptions.

1. Run `/init`.
2. Revise the file until it would be enough for a new employee.
3. Check it into the repo root so the whole team shares it.
4. Follow a working rule: if a mistake happens twice, add a correction to the file.
5. Keep it under a page.

### Skills: institutional knowledge as a required procedure

Skills are how an organization makes its institutional knowledge operational. A skill is not advice: when a skill exists for a task, Claude must use it. Each skill needs a policy with an owner and a source of truth.

1. Pick a piece of knowledge that is applied inconsistently.
2. Write a `SKILL.md`. The frontmatter is the trigger and the body is the executor. Declare the required output structure in the body, so it can be checked.
3. Commit it to `.claude/skills/<name>/`.
4. Test whether it triggers across different relevant tasks.
5. Update the skill when the policy changes.
6. Make sure everyone picks up the newest version.

### Hooks: the deterministic layer behind skills

A skill defines the procedure Claude must follow. A hook is the deterministic layer that verifies the procedure was followed and blocks the action when it wasn't. Build-phase hooks can block edits to protected files, run formatters and linters, keep credentials out of the diff, and check that an artifact has the structure its skill requires. Hooks run on every matching action, so they must be small, concrete and specific. Hooks that ask for approval belong with the gates in Stage 5.

### Parallel sessions and subagents

A parallel session is another full Claude Code instance working on a separate task in its own git worktree, and the sessions know nothing about each other. A subagent is a scoped helper inside one session, with its own context, tool limits and single job. With this setup, recurring jobs become subagents, and the engineer becomes an orchestrator who builds monitoring loops.

1. Split tasks where the plan shows the work is independent. Tasks that share a single file are joined into one session.
2. Give each parallel session its own worktree.
3. Keep to the practical ceiling of what one engineer can actually oversee.
4. Turn repeated jobs into markdown files under `.claude/agents/`.

## Recommendations

### Best practices

- Start every change in plan mode, and commit the approved `plan.md` before Claude writes code.
- Keep `CLAUDE.md` under a page. Move module-specific context into `CLAUDE.md` files in subdirectories.
- Escalate a repeated mistake one step at a time. The first time, fix it. The second time, add a correction to `CLAUDE.md`. If it keeps happening, turn the correction into a hook.
- Treat skills as required procedures with an owner. Back every skill that produces an artifact with a hook or CI check that verifies its structure.
- Change `CLAUDE.md`, skills, subagents and hooks only through a pull request that a human engineer reviews and approves.

### Governance

| Step | Governance consideration |
| --- | --- |
| Plan mode | Plan mode enforces that design review happens before coding, so Claude can't start coding before approval. Plans and their revisions are logged as commits |
| `CLAUDE.md` | Changes to the file are logged and audited, and team discussions feed into it |
| Skills | Skills are required and reduce mistakes. Skill invocations can be logged, and hooks verify that the skill's output complies |
| Parallel sessions | More sessions means more output, so the controls must come from configuration in the repo, namely hooks and permission settings |

### Security

- **Deterministic guardrails:** hooks block edits to protected files and keep credentials out of the diff.
- **Isolation:** each parallel session works in its own worktree.

### Deterministic first

- Prefer a hook, a linter or a script whenever a rule can be stated precisely. They are free to run, give the same answer every time and never forget.
- Use the model only where judgement is needed: interpreting a spec, choosing a design, or writing code nobody has written before.
- Give recurring jobs to a subagent with a narrow tool list. A smaller context costs fewer tokens and gives more predictable results.

### Measuring this stage

| Step | Leading indicator | Lagging indicator |
| --- | --- | --- |
| Plan mode | Share of changes that merge from the first implementation pass, and time between approval and merged PR | Number of rework cycles, and how often the merged diff matches the committed `plan.md` |
| `CLAUDE.md` | Mistakes that get caught | Caught mistakes that are not repeated |

## Future research questions

- Can a deterministic hook check that a diff only touches the files named in `plan.md`? How should legitimate deviations be approved?
- What is the practical ceiling of parallel sessions one engineer can oversee, and does it depend on the type of task?
- Which current NLP integrations can be replaced by a deterministic flow or algorithm, and what does that save in compute cost?
- How reliably do skills trigger across different phrasings of the same task, and how should trigger reliability be measured?
- For legacy systems, what is the best way to record lineage while moving to markdown as the source of truth?
- When is a setup mature enough for auto mode, and which measurable signals show it?

---

← [Stage 2: Design](Stage-2-Design) · [Stage 4: Test](Stage-4-Test) →
