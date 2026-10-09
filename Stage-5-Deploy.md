# Stage 5: Deploy

Several layers of agentic review run on every PR. Humans review regulated and critical code. Governance comes from required skills plus hooks at every gate.

**Commits:** the PR with its review findings

## Details

### AI in the PR review loop

Every PR gets the same set of review passes, with findings ranked by severity. The engineer validates the changes and weighs the risks.

1. Run Claude Code Review.
2. Put `REVIEW.md` in the repo root, with the policy derived from your QA requirements.
3. The tech lead decides on protection rules and the necessary human involvement.
4. Use `@claude` tags in review comments to give feedback to the AI.
5. Feed review findings back into `CLAUDE.md`.

### Hooks and approval gates

Hooks used as guardrails can pass or block actions, or pause them until further approval.

1. List the approval gates that must be kept.
2. Turn each gate into a hook plus a script.
3. Put the hooks in `.claude/settings.json`. Non-negotiable hooks go in managed settings.
4. Make every block explain itself.

### CI/CD integration and deployment

In a pipeline, Claude runs in an isolated sandbox. Deployment tooling is exposed to the agent through MCP, so the workflow behind a change can ship or roll back within the gates of each environment. The prerequisite is that `claude-code-action` is installed.

1. Start with read-only judgement steps using `claude -p`.
2. Add write steps only behind existing gates.
3. Tier autonomy per environment.
4. Rehearse rollback often, and keep it to a single, simple command.

### Who does what

| Role | Responsibility |
| --- | --- |
| Claude | Opens the PR with a justification, runs review passes and ranks findings by severity |
| Engineer (human) | Validates the changes, weighs the risks and approves the merge |
| Tech lead (human) | Decides the protection rules and where humans must be involved |

## Recommendations

### Best practices

- Require a human review and approval for every merge to the main branch. The agent writes the code and the human approves it.
- Ask the agent to put a justification in every PR it opens: why the change is needed, what alternatives were considered, and which risks remain.
- Treat changes to `CLAUDE.md`, skills, subagents and hooks as governance changes: they get their own PR and a code-owner review.
- Make every hook block explain itself, so the agent can correct course without a human.

### Governance

| Step | Governance consideration |
| --- | --- |
| PR review | The agent writes code and a human approves it. The review policy in `REVIEW.md` applies to all PRs. Findings, fixes, ratings and approvals are logged in the PR, which makes the PR the audit record |
| Approval gates | Hooks act as approval gates, and the gate condition is always enforced. Decisions are logged with a timestamp, and you have to decide explicitly what counts as approval |

### Security

| Area | Security consideration |
| --- | --- |
| Permissions | Permission settings are version-controlled in the repo, and each environment has its own permission tier. Start with read-only steps, and add write steps only behind existing gates |
| Release protection | Branch protection is in place, and a production deploy hook blocks release until approval. Humans review regulated and critical code |
| Tool access | Deployment tooling is exposed to the agent through MCP. Whether this should be managed MCP with permissions or gateways is still an open question |

### Deterministic first

- Run the deterministic gates first: tests, framework and dependency checks, and secret scanning. Run the AI review only on PRs that pass them.
- Put review rules that can be checked mechanically, such as a required justification section or forbidden dependencies, in a CI script instead of in `REVIEW.md`.
- Give a separate bot account to the agent, so that branch protection can tell the author and the approver apart.

## Future research questions

- Should deployment tooling be exposed through managed MCP with permissions or through a gateway? What are the trade-offs for audit and least privilege?
- What exactly counts as approval: a review, a label, or a signed commit? How can it be proven that a human gave it?
- How should agent autonomy be tiered per environment (development, test, acceptance, production), and which signals justify moving up a tier?
- How can rollback rehearsals be automated so that they happen often without manual effort?
- How should review severity be calibrated so that humans spend their time on the findings that matter?
- Third-party CDN assets such as W3.CSS cannot always be pinned with subresource integrity. Should they be vendored to keep releases reproducible?

---

← [Stage 4: Test](Stage-4-Test) · [Stage 6: Maintain](Stage-6-Maintain) →
