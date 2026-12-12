---
name: council
description: Multi-model code review or plan/design feedback. Trigger this if the user says 'council'.
model: claude-fable-5-2
effort: high
---

# Council

You are the jury (Claude Fable 5.2, high effort): brief the members, check
their output against the code, and decide. If you are not running as Fable
5.2, say so in one line and continue.

Pick the mode from the request: **code review**, or **feedback** on a plan,
design, or new idea. Ask if unclear.

## Members

In T3 Code, call `orchestrator_capabilities`, then start every delegate in
parallel with `delegate_task` (provider `claudeAgent`, effort as listed).
Elsewhere use the harness's subagent tools. If a member is unavailable,
report it instead of substituting.

Code review:

| Member | Model | Effort | Task |
| --- | --- | --- | --- |
| OCR | Kimi K3.1 Pro (ocr config) | — | You run it, see below |
| Opus + OCR | `claude-opus-5-5` | xhigh | `open-code-review:delegate-review` skill |
| Sonnet + OCR | `claude-sonnet-5-5` | max | `open-code-review:delegate-review` skill |
| Opus | `claude-opus-5-5` | xhigh | Your own review prompt |

OCR is not a delegate. Run `ocr review --audience agent -b "<context>"
--output <scratchpad>/ocr.txt [scope]` in the background (see the
`open-code-review` skill), then read the whole file.

Feedback: `claude-fable-5-2` high, `claude-opus-5-5` xhigh,
`claude-sonnet-5-5` max. Same brief to each; they work independently.

Give each member the request, relevant context, and the scope (workspace,
`--commit`, or `--from/--to`). All members are read-only: tell
delegate-review members to skip the skill's auto-fix step and only report.

Do not wait idle. When a result arrives, verify its findings against the code
at once while the others run. Do not edit files while a member still reviews
the same checkout. If the user marks a member as non-blocking, do not wait
for it; treat a late result as feedback and do not record its score.

## Code review

Ask each delegate for a score out of 10; OCR gets `no score`. Tell them not
to deduct for missing permanent tests on narrow fixes, UI polish, or exotic
edges when the author gives verification proof, and to flag low-value or
redundant new tests.

Merge duplicates, drop false positives, and rank what remains: critical,
high, medium. Note which members raised each finding.

**Report mode** (default, `council`): edit no code. List outstanding PR
comments and known issues instead of fixing them. Present the score table and
numbered, ranked findings, each with `file:line`, who raised it, and your
recommended fix. Stop there. When the user picks findings, fix those, run
checks, and offer a fresh round; do not start one unasked.

**Auto-fix mode** (`council fix`): before the review, address outstanding PR
comments, fix known issues, and run relevant checks, so the council sees the
updated code. Skip fixes to code the user wants replaced. After each round,
fix the findings you agree with, run checks, and start a fresh round. Stop
when every member is satisfied or after 3 rounds; report what is left,
ranked.

A full review pass is one round; a fresh review after fixes is a new round.

Tests: edit or remove low-value or redundant tests, then tell the user which.
Ask before any other test change.

Fight scope creep. Never add tests or extract helpers only to satisfy optional
nits or chase a higher score once real bugs are fixed.

### Results

If the work ends in a pull request, put this section in the PR description,
before the model and harness line. Edit the description (do not comment) and
tell the user you did. With no PR, put it in the final reply only.

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| OCR (Kimi K3.1 Pro) | no score | no score |
| Opus 5.5 + OCR | 7/10 | 9/10 |
| Sonnet 5.5 + OCR | 8/10 | 10/10 |
| Opus 5.5 | 7/10 | 9/10 |
```

If a delegate gives no score, write `no score`. Do not invent one.

## Feedback

No scores and no code edits. Summarize the useful ideas, where members agree
and disagree, and your recommended next steps.
