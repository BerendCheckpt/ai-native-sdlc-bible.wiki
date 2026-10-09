# Stage 2: Design

Requirements and design happen in one agent session, guided by standards encoded in required skills and versioned in git.

**Commits:** spec.md

## Details

Claude produces a requirements-and-design spec from `intent.md`. The organization's skills for brand, security, compliance and UX constrain the spec, and Claude flags areas of concern. The product owner reviews the spec, and engineers then plan against it.

### Steps

1. **Open a session** with the skills and `intent.md`.
2. **Point Claude to the intent** and its constraints, and ask it to flag concerns using the required `write-spec` skill. Accepting the intent is a merge, and the spec is committed as a PR.
3. **Review the spec** against the original idea.
4. **Resolve the flagged concerns.** The product owner and the policy owner do this together.
5. **Commit the spec and the intent.**
6. **Approve the spec.** Humans approve it, and planning starts.

### Who does what

| Role | Responsibility |
| --- | --- |
| Claude | Drafts `spec.md` within the policy skills and flags concerns |
| Product owner (human) | Reviews the spec against the idea and signs it off |
| Policy owner (human) | Resolves the concerns flagged on brand, security, compliance or UX |
| Engineers (human) | Plan against the approved spec |

### What it triggers

An approved `spec.md` starts plan mode in Stage 3.

## Recommendations

### Best practices

- Encode brand, security, compliance and UX standards as skills, each with an owner and a source of truth. They are required inputs for every spec.
- Make Claude list its concerns explicitly in a fixed section of the spec, so reviewers never have to dig for them.
- Merge the spec through a PR. The approval is then recorded with a name and a timestamp.

### Governance

Policy is applied while the spec is written, and skills act as constraints. Everything is logged in version control. The product owner signs off, and flagged concerns go to the policy owner or owners.

### Deterministic first

- Check the required spec headings, such as requirements, design, constraints and flagged concerns, with a script in CI.
- Keep policy rules that can be expressed as data, such as approved colours, licence lists or data classifications, in machine-readable files that a script checks. Leave only the judgement calls to the model.

### Measuring this stage

| Leading indicator | Lagging indicator |
| --- | --- |
| Git timestamps of intent and spec compared with the old requirements/design cycle | Number of `spec.md` commits dated after the first plan commit |

## Future research questions

- How should policy skills be versioned, so that a spec records which version of each policy it was checked against?
- What happens when two required skills conflict, for example UX against security? Should a priority order be encoded?
- Can traceability from intent to spec be checked automatically, so that every requirement points back to the problem it solves?
- Which flagged concerns are raised most often, and could a deterministic rule replace them?
- How much of the policy owner's review time is saved when the policy is encoded as a skill instead of a document?

---

← [Stage 1: Plan](Stage-1-Plan) · [Stage 3: Build](Stage-3-Build) →
