# Stage 1: Plan

Pain points are synthesized straight from the source and captured in `intent.md`, which humans can read and machines can execute.

**Commits:** intent.md

## Details

You brainstorm with Claude, the result is written to `intent.md`, and recurring processes are encoded as skills.

### Steps

1. **Describe the problem**: what can't be done, who is affected, what "better" means, and what is out of scope.
2. **Brainstorm until the idea is concrete.** Claude asks analyst-style questions about scope, users, constraints and the definition of success.
3. **Have Claude write the result to `intent.md`** with the required `write-intent` skill. The skill is signed off by the lead.
4. **Correct misunderstandings.** The originator reviews the draft and fixes what Claude got wrong.
5. **Commit `intent.md`.** The commit records the author and timestamp, and the product owner picks up the idea from there.

### Who does what

| Role | Responsibility |
| --- | --- |
| Originator (human) | Describes the problem and corrects the draft |
| Claude | Asks analyst-style questions and drafts `intent.md` with the `write-intent` skill |
| Lead (human) | Owns and signs off the `write-intent` skill |
| Product owner (human) | Picks up the committed intent and decides whether it moves into design |

### What it triggers

A committed `intent.md` starts the requirements and design pass in Stage 2.

## Recommendations

### Best practices

- Use the `write-intent` skill for every new idea. Skills are required procedures, not suggestions, so every intent has the same structure and can be compared.
- Keep an intent short and concrete: the problem, who is affected, what "better" means, what is out of scope, and the success criteria.
- Give each change its own `work/<ticket-id>-<slug>/` folder, so the git history of one folder tells the whole story from intent to merge.
- Let the originator correct the draft before it is committed. A misunderstanding is cheapest to fix here.

### Governance

The committed `intent.md` is evidence in the git history. The product owner's decision to move an intent into design is recorded as the merge or review.

### Deterministic first

- Let a hook or CI check verify that `intent.md` contains every heading the `write-intent` skill requires. A missing heading is a cheap, deterministic failure instead of an expensive review comment.
- Create the folder and the empty template with a script, not with a model. Spend model tokens on the questions, not on boilerplate.

### Measuring this stage

| Leading indicator | Lagging indicator |
| --- | --- |
| Time from capture to commit, based on timestamps | Share of intents that get accepted, and the number of changes after the first `spec.md` commit |

## Future research questions

- Which parts of synthesizing pain points, such as clustering support tickets or log messages, can deterministic tooling do before a model is involved?
- What is the minimum intent structure that lets Stage 2 run without any follow-up questions?
- How can the quality of an intent be scored before it reaches design, and does that score predict how many `spec.md` revisions follow?
- How should intents written by agents in Stage 6 be prioritized against intents from humans?
- Which analyst questions does Claude ask most often, and can they become a fixed checklist in the skill?

---

← [Stage 6: Maintain](Stage-6-Maintain) · [Stage 2: Design](Stage-2-Design) →
