# Stage 6: Maintain

Agents monitor live deployments. A breached control is diagnosed and written back into the loop as `intent.md`.

**Commits:** the incident record

## Details

Claude runs autonomously and headless. Based on the output of each stage, the system decides whether Claude continues on its own or escalates to a human. Triggers invoke Claude directly, Claude diagnoses and acts only through gated routes, it writes its findings into `intent.md`, and people review the work.

### Prerequisites

- `intent.md`, which gives the loop a structured output to restart from.
- Claude already involved in PR reviews, hooks as the action boundary, and a rollback path in CI/CD.
- A detection script that can query a metrics source.
- Read access to the repository for the agent.
- The ability to run Claude non-interactively in CI, or through the Agent SDK with webhooks.

### Steps

1. **Pick a metric** with a stable rolling baseline, such as the CI test failure rate or the post-deploy 5xx rate.
2. **Write a detection script**, for example based on the mean and standard deviation. It is version-controlled and unit-tested. It is deterministic, so no model is involved.
3. **Define response tiers** in `bands.md`:
   - At 1σ, the anomaly is logged.
   - At 2σ, Claude is invoked read-only to diagnose.
   - At 3σ, Claude opens a PR through the review gate or triggers a pre-approved runbook.
4. **Use any trigger layer you like.** Claude runs stateless, either non-interactively on a CI runner or through the Agent SDK in a sandboxed container.
5. **Write the diagnosis into `intent.md`.** The agent covers the anomalies and their evidence, a proposed outcome, the affected systems, and open questions. The finding then goes through the pipeline.
6. **Triage.** The service owner or on-call engineer triages the queue and routes product-facing findings to the product owner, who decides to fix now, schedule or dismiss. Dismissals are used to tune the bands and reduce noise.
7. **Close the loop.** When a fix ships, also create a matching eval.

For Claude on call, create Claude hooks for ticket systems and channels.

## Recommendations

### Best practices

- Start with a single metric that has a stable baseline. Add more only after the bands have been tuned.
- Keep the response tiers in a version-controlled `bands.md`, so every escalation can be traced back to a rule.
- Use dismissals as data: every dismissed finding is a signal to tune the bands and reduce noise.
- Create an eval for every fix that ships from this stage, so the incident can't silently come back.

### Governance

Tier boundaries are enforced from version-controlled config. Invocations, findings and triage decisions are logged with timestamps.

### Security

In this stage Claude acts only through gated routes. At 2σ it diagnoses read-only, and at 3σ it can only open a PR through the review gate or trigger a pre-approved runbook. Rollback must be rehearsed and executable as a single command.

### Deterministic first

- Detection is a script, not a model. Mean and standard deviation over a rolling window costs almost nothing to compute and gives the same answer every time.
- Invoke the model only from 2σ upwards. At 1σ, logging is enough, so most anomalies never cost a token.
- Let the model write a structured `intent.md` with fixed headings, so the next stage can parse the result without another model call.

## Future research questions

- Which baseline methods, such as rolling mean and σ, median absolute deviation or seasonal decomposition, work best for typical CI and production metrics?
- How should seasonality, such as release days or weekends, be handled without making the detection script non-deterministic?
- How can the noise of a band be measured, and what dismissal rate should trigger retuning?
- Under which conditions may Claude trigger a pre-approved runbook without a human in the loop?
- How should a Claude on-call integrate with ticket systems and chat channels without creating duplicate incidents?

---

← [Stage 5: Deploy](Stage-5-Deploy) · [Stage 1: Plan](Stage-1-Plan) →
