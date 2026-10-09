# The AI-Native SDLC Bible

Agents do the work, humans steer. Six stages, each ending in a committed artifact that triggers the next.

## The six stages

1. [Plan](Stage-1-Plan): Pain points are synthesized straight from the source and captured in `intent.md`, which humans can read and machines can execute. Commits `intent.md`.
2. [Design](Stage-2-Design): Requirements and design happen in one agent session, guided by standards encoded in required skills and versioned in git. Commits `spec.md`.
3. [Build](Stage-3-Build): AI writes the tests and code. Institutional knowledge is kept as versioned, machine-readable `CLAUDE.md` files and required skills. Commits `plan.md`.
4. [Test](Stage-4-Test): Evaluation runs continuously throughout implementation. Commits the diff and its tests.
5. [Deploy](Stage-5-Deploy): Several layers of agentic review run on every PR. Humans review regulated and critical code. Governance comes from required skills plus hooks at every gate. Commits the PR with its review findings.
6. [Maintain](Stage-6-Maintain): Agents monitor live deployments. A breached control is diagnosed and written back into the loop as `intent.md`. Commits the incident record.

## How Claude and the human engineer work together

### Loop

1. **Human** — Sets intent: Describes the problem, who is affected, what "better" means and what is out of scope, captured in `intent.md`.
2. **Claude** — Drafts the artifact: Turns the intent into a spec, a plan or a change, following the required skills and the context in `CLAUDE.md`.
3. **Human** — Approves at the gate: Reviews the artifact at the gates that matter: spec sign-off, plan approval and PR review before anything merges to main.
4. **Claude** — Executes and verifies: Implements within the hooks and permission settings, runs the tests and the build, and iterates until every check passes.
5. **Claude** — Escalates: Stops and hands over when a hook blocks, a check keeps failing, a critical issue appears or a production control is breached.
6. **Human** — Triages: Decides to fix now, schedule or dismiss, and feeds the decision back into a new intent, `CLAUDE.md`, a skill or a hook.

### Humans steer

- Define the intent.
- Encode standards in `CLAUDE.md`, required skills and hooks.
- Approve at the gates that matter.
- Review regulated and critical code.
- Triage what agents escalate.

### Agents do the work

- Turn ideas into intents and specs.
- Plan and implement changes.
- Write and run tests.
- Review PRs.
- Monitor production and diagnose anomalies.

## The core idea

In the traditional SDLC, humans can become the bottleneck: agents write code fast, but human gates, reviews and handoffs slow everything down.

In the AI-native SDLC, the process becomes a loop with AI built into it.

**Agents do the work.** They:

- turn ideas into intents and specs,
- plan and implement changes,
- write and run tests,
- review PRs,
- monitor production and diagnose anomalies.

**Humans steer.** They:

- define the intent,
- encode standards in `CLAUDE.md`, required skills and hooks,
- approve at the gates that matter,
- review regulated and critical code,
- triage what agents escalate.

Every stage ends in a committed artifact, so the git history serves as both the record of the work and the trigger for the next stage.

The relationship between human and agents follows the same pattern at every stage:

```
Human sets intent → Agent drafts artifact → Human approves at gate
       ↑                                              ↓
Human triages ← Agent escalates ← Agent executes within hooks & verifies its own work
```

The engineer's role shifts from writing code to orchestrating agents. They run parallel sessions, delegate recurring jobs to subagents, and build the feedback and monitoring loops that keep agents on track.

## Overview of Claude files

Each stage commits one artifact, and a set of supporting files feeds it. `CLAUDE.md` provides context to every session, and hooks enforce rules at every stage. Skills are required procedures: when a skill exists for a task, Claude must use it, and hooks verify that its output complies. The incident record from the last stage loops back into a new `intent.md`.

| Stage | Committed artifact | Supporting files |
| --- | --- | --- |
| 1. Plan | `intent.md` | `write-intent` skill |
| 2. Design | `spec.md` | `write-spec` skill and policy skills (brand, security, compliance, UX) |
| 3. Build | `plan.md` | `CLAUDE.md`, `write-plan` skill, subagents in `.claude/agents/` |
| 4. Test | the diff and its tests | `evals/` suite, test commands in `CLAUDE.md` |
| 5. Deploy | the PR with its review findings | `REVIEW.md`, hooks in `.claude/settings.json` |
| 6. Maintain | the incident record | `ops/bands.md`, detection scripts, runbooks |

## The stages

| Stage | AI-native SDLC |
| --- | --- |
| Plan | Pain points are synthesized straight from the source and captured in `intent.md`, which humans can read and machines can execute |
| Design | Requirements and design happen in one agent session, guided by standards encoded in required skills and versioned in git |
| Build | AI writes the tests and code. Institutional knowledge is kept as versioned, machine-readable `CLAUDE.md` files and skills |
| Test | Evaluation runs continuously throughout implementation |
| Deploy | Several layers of agentic review run on every PR. Humans review regulated and critical code. Governance comes from required skills plus hooks at every gate |
| Maintain | Agents monitor live deployments. A breached control is diagnosed and written back into the loop as `intent.md` |

After each stage, an artifact is committed to version control: `intent.md`, `spec.md`, `plan.md`, the diff and tests, the PR with its review findings, and the incident record. These artifacts trigger each other:

- `intent.md` starts the requirements and design pass.
- An approved `spec.md` starts plan mode.
- A merged PR starts the pipeline.
- A breached control writes the next `intent.md`, and the loop continues.
