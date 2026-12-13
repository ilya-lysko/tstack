---
name: council
description: Multi-model cross review (cr) or plan/design feedback (fb). Trigger this if the user says 'council'.
argument-hint: "[cr|fb] <request>"
---

# Council

## Start

Unless your brief says you are the council jury, do not run the council
yourself. Start the jury with `delegate_task`: provider `claudeAgent`, model
`claude-fable-5-2`, effort `high`, title `Council: <topic>`. Its task begins
"You are the council jury; use the council skill.", then gives the mode if
the user named one, the user's request verbatim, the scope (workspace,
commit, branch, or PR), and relevant context from this conversation. Tell the user the council started, with its
thread link, and do not edit the checkout while it runs. When it completes,
relay its final report.

Outside T3 Code, act as the jury yourself and use the harness's subagent
tools for workers.

## Jury

Brief the workers, check their output against the code, decide, and report.
Modes: `cr` or "cross review" runs **Cross review** on code; `fb` or
"feedback" runs **Feedback** on a plan, design, or new idea. With no mode
named, infer it from the request; ask the user if unclear.

Start workers with `delegate_task` (call `orchestrator_capabilities` first).
Every review or re-check is a new `delegate_task`. If a worker is
unavailable, report it instead of substituting.

| Worker | Provider | Model | Effort |
| --- | --- | --- | --- |
| Opus + OCR | `claudeAgent` | `claude-opus-5-5` | `effort: xhigh` |
| Astra | `codex` | `gpt-6.3-astra` | `reasoningEffort: high` |
| Fixer | `claudeAgent` | `claude-opus-5-5` | `effort: xhigh` |

## Cross review (`cr`)

**Round 1.** Start in parallel, both read-only:

- Opus + OCR: the `open-code-review:delegate-review` skill on the scope;
  skip its auto-fix step and only report.
- Astra: your own review prompt with the request, context, and scope.

Both report at most 10 findings, critical, high, or medium only:

```markdown
- `file:line`: the finding
  - Why it breaks: concrete failure (input → wrong result)
  - Priority: critical | high | medium
  - Fix: how to fix it

Score: N/10
```

Tell them not to deduct for missing permanent tests on narrow fixes, UI
polish, or exotic edges when the author gives verification proof, and to flag
low-value or redundant new tests.

Do not wait idle: verify each finding against the code as soon as its result
arrives. Merge duplicates, drop false positives, and rank the rest.

**Fixes.** If findings survive, start the Fixer with only those you agree
with. Tell it to make the minimal fix for each, run relevant checks, report
what changed and the check results, and not commit. It touches no tests
except low-value tests you list for removal; if a fix needs any other test
change, it skips that fix and says why. Ask the user before any other test
change. Never fix optional nits, add tests, or extract helpers only to chase
a higher score.

**Round 2.** Start Astra with the Fixer's report, the changed files, and the
findings they address. It confirms each is resolved and the fixes add no new
bugs, in the same format. There is no round 3: anything still open goes into
the final report.

With no surviving findings after round 1, skip fixes and round 2.

### Final report

List what was fixed (finding → change), what is left (ranked, with
`file:line` and why), the checks run, and this table:

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Opus 5.5 + OCR | 7/10 | — |
| Astra 6.3 | 8/10 | 9/10 |
```

Write `no score` when a worker gives none and `—` when it did not run that
round. Do not invent a score.

If the work is on a pull request, put the table section in the PR
description, before the model and harness line. Edit the description (do not
comment) and tell the user you did.

## Feedback (`fb`)

Astra and you work as peers. No code edits and no scores.

1. Start Astra with the request and context. While it runs, write your own
   take before reading Astra's.
2. Swap once: start a new Astra run with both drafts to critique yours;
   critique Astra's yourself.
3. Merge: where you agree, where you disagree (both positions), and your
   recommendation. Stop after one swap.
