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
parallel with `delegate_task`, using the model and effort listed. Claude
members use provider `claudeAgent`. Elsewhere use the harness's subagent
tools. If a member is unavailable, report it instead of substituting.

Code review, first round:

| Member | Model | Effort | Task |
| --- | --- | --- | --- |
| OCR | Kimi K3.1 Pro (ocr config) | — | You run it, see below |
| Opus + OCR | `claude-opus-5-5` | xhigh | `open-code-review:delegate-review` skill |
| Sonnet + OCR | `claude-sonnet-5-5` | max | `open-code-review:delegate-review` skill |

Code review, re-review rounds:

| Member | Model | Effort | Task |
| --- | --- | --- | --- |
| OCR | Kimi K3.1 Pro (ocr config) | — | Full scope again |
| Opus (re-review) | `claude-opus-5-5` | xhigh | Your prompt: the fixes since the last round and the findings they address; confirm each is resolved and the fixes add no new bugs |

OCR is not a delegate. Run `ocr review --audience agent -b "<context>"
--output <scratchpad>/ocr.txt [scope]` in the background (see the
`open-code-review` skill), then read the whole file.

Feedback:

| Member | Provider | Model | Effort |
| --- | --- | --- | --- |
| Opus | `claudeAgent` | `claude-opus-5-5` | xhigh |
| Sonnet | `claudeAgent` | `claude-sonnet-5-5` | max |
| Kimi | `opencode` | `kimi-code-plan-global/k3.1-pro` | variant `max` |

Same brief to each; they work independently.

Give each member the request, relevant context, and the scope (workspace,
`--commit`, or `--from/--to`). All members are read-only: tell
delegate-review members to skip the skill's auto-fix step and only report.

Do not wait idle. When a result arrives, verify its findings against the code
at once while the others run. Do not edit files while a member still reviews
the same checkout. If the user marks a member as non-blocking, do not wait
for it; treat a late result as feedback and do not record its score.

## Code review

Tell each code-review delegate to report at most 10 findings, critical, high,
or medium only, in this format:

```markdown
- `file:line`: the finding
  - Why it breaks: concrete failure (input → wrong result)
  - Priority: critical | high | medium
  - Fix: how to fix it

Score: N/10
Satisfied: yes | no
```

Tell them not to deduct for missing permanent tests on narrow fixes, UI
polish, or exotic edges when the author gives verification proof, and to flag
low-value or redundant new tests. OCR gets `no score` and counts as satisfied
when none of its findings survive your check.

Merge duplicates, drop false positives, and rank what remains: critical,
high, medium. Note which members raised each finding.

**Report mode** (default, `council`): edit no code. List outstanding PR
comments and known issues instead of fixing them. Present the score table and
numbered, ranked findings, each with `file:line`, who raised it, and your
recommended fix. Stop there. When the user picks findings, fix those, run
checks, and offer a re-review round; do not start one unasked.

**Auto-fix mode** (`council fix`): before the review, address outstanding PR
comments, fix known issues, and run relevant checks, so the council sees the
updated code. Skip fixes to code the user wants replaced. After each round,
fix the findings you agree with, run checks, and start a re-review round.
Stop when every member of the round is satisfied or after 2 rounds, unless
the council request sets another cap; report what is left, ranked.

The first full review is round 1; each re-review is a new round.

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
| Opus 5.5 + OCR | 7/10 | — |
| Sonnet 5.5 + OCR | 8/10 | — |
| Opus 5.5 (re-review) | — | 9/10 |
```

Write `no score` when a delegate gives none and `—` when it did not run that
round. Do not invent a score.

## Feedback

No scores and no code edits. Summarize the useful ideas, where members agree
and disagree, and your recommended next steps.
