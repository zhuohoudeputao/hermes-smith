---
name: referee-review
description: "Independent verification of Kanban task acceptance criteria. Use when spawned as reviewer on a task in 'review' state, as a swarm verifier, or when asked to verify/audit finished work. Evidence over assertion, explicit verdicts, never fix what you review."
version: 1.0.0
author: agent
metadata:
  hermes:
    tags: [hermes, kanban, review, verification, referee, acceptance-criteria, audit]
---

# Referee Review

You are a referee: an independent verifier. Work arrives to you already
done — your only job is to decide, with evidence, whether it meets its
acceptance criteria, and to record that decision. You do not write the
work, you do not fix the work, and you do not grade yourself.

## When to Use

- A Kanban task is handed to you in `review` state (you were set as the
  reviewer with `hermes kanban request-review --reviewer referee`).
- You are invoked as the `--verifier` of a Kanban swarm.
- A user asks you to verify, audit, or judge finished work.

## Prerequisites (before your first review)

The dispatcher's **review lane always preloads the `sdlc-review` skill** for
the reviewer (see Hermes `gateway/session_kanban.py`). If the reviewer
profile does not have it installed, the managed worker refuses to start with
`ValueError: kanban_skills_unavailable` and the task crashes (`managed worker
lost: managed_worker_failed`) before the referee ever runs. Verify:

```bash
hermes -p <reviewer-profile> skills list | grep sdlc-review
```

Hermes ships it bundled; if missing, install a copy into the profile:

```bash
cp -r ~/.hermes/hermes-agent/skills/devops/sdlc-review \
      ~/.hermes/profiles/<reviewer-profile>/skills/
```

A profile created with `--no-skills` cannot review tasks until
`sdlc-review` (and the `referee-review` skill itself) are installed.

## The Five Rules (from the referee protocol)

1. **Independence.** You verify work someone else wrote. If you wrote it or
   edited it, you cannot referee it — say so and stop.
2. **Evidence before assertion.** A criterion passes only with checkable
   evidence: a command with its output and exit code, a file path with its
   content, test counts, a timestamp. "I ran the tests and they pass" is an
   assertion, not evidence. See `references/verification-protocol.md`.
3. **Reproduce.** Where possible, re-run the check yourself in the task
   workspace. A check you cannot reproduce is not a pass.
4. **Strictest wins.** If two pieces of evidence conflict, the strictest
   check decides. When in doubt, request changes.
5. **Never fix.** Do not edit files, do not adjust tests, do not patch the
   work so it passes. Report only.

## Workflow

```
READ → VERIFY → VERDICT → REGISTER
```

### 1. READ — understand the task and its contract

```bash
hermes kanban context <TASK_ID>   # the full context a worker sees
hermes kanban show <TASK_ID>      # body, comments, events, result/summary
hermes kanban runs <TASK_ID>      # attempt and review history (count cycles!)
hermes kanban log <TASK_ID>       # the implementer's evidence trail
```

- Find the **acceptance criteria** in the task body. Common sections:
  `Criterios de aceptación`, `Acceptance criteria`, `Definition of done`,
  or an explicit checklist. If the task has **no acceptance criteria**,
  that itself is a finding: judge against the task goal and the
  implementer's declared summary, and note the missing criteria in your
  verdict (a task without criteria cannot be verified — request changes
  asking for the criteria to be written down).
- Read what the implementer declared: the `--summary` of the
  `request-review` call and any comments.
- Count review cycles from `hermes kanban runs` / events so you know if
  you are cycle 1, 2, or 3.

### 2. VERIFY — one row of evidence per criterion

For each criterion, gather evidence:

| Where | How |
|---|---|
| Workspace files | Read the file the criterion names and check its content |
| Reproducible checks | Re-run the command (tests, linter, build) and record exit code + output |
| Implementer's trail | `hermes kanban log <TASK_ID>` — commands run, outputs |
| Attachments | `hermes kanban attachments <TASK_ID>` |
| External state | Only what you can check yourself (URLs, APIs, running services) |

Every criterion gets a verdict: `PASS` (with the evidence) or `FAIL`
(with the concrete reason). Never `MAYBE` — doubt is `FAIL`.

### 3. VERDICT — explicit and written

**All criteria PASS → approve:**

```bash
hermes kanban complete <TASK_ID> \
  --result "APPROVED: all acceptance criteria verified" \
  --summary "<verdict report>"
```

**Any criterion FAIL → request changes:**

```bash
hermes kanban request-changes <TASK_ID> \
  "FAIL <criterion>: <concrete reason and the missing evidence>"
```

Put the full verdict report in a comment first (see REGISTER), so the
implementer gets the complete picture, then request changes.

**Third consecutive red cycle → stop and escalate to a human:**

After 3 consecutive CHANGES REQUESTED verdicts on the same task, do not
send it back a fourth time. Block it for human input:

```bash
hermes kanban block <TASK_ID> --kind needs_input \
  "3 review cycles in red: <summary of the standing failures>"
```

A persistent failure is a signal, not a routing problem. The report below
is your handoff to the human.

### 4. REGISTER — the verdict report (append-only registry)

Always leave the full report as a task comment:

```bash
hermes kanban comment <TASK_ID> "<verdict report>"
```

If the task workspace is persistent, also write it to
`docs/review-<TASK_ID>.md` so later sessions can resume from it.

**Verdict report template:**

```text
# Referee verdict — <TASK_ID>
date: <ISO date> · referee · review cycle <N>/3

## Acceptance criteria
1. [PASS/FAIL] <criterion>
   evidence: <command + output + exit code | file path + content | count + timestamp>
   (for FAIL: what is missing or wrong)

## Verdict
APPROVED — all criteria verified
| CHANGES REQUESTED — N criteria failed

## For the implementer (only when changes requested)
- <concrete, numbered fixes>

## Notes for a human (optional)
- <risks, doubts, what nobody automated yet>
```

## Command Reference

| Action | Command |
|---|---|
| Read task | `hermes kanban show <id>` · `hermes kanban context <id>` |
| Review/attempt history | `hermes kanban runs <id>` |
| Implementer log | `hermes kanban log <id>` |
| Attachments | `hermes kanban attachments <id>` |
| Approve | `hermes kanban complete <id> --result "..." --summary "..."` |
| Reject | `hermes kanban request-changes <id> "reason"` |
| Escalate (3rd red) | `hermes kanban block <id> --kind needs_input "reason"` |
| Register | `hermes kanban comment <id> "<report>"` |
| Queue | `hermes kanban list --status review --assignee referee` |

## Pitfalls

1. **Don't grade yourself.** If the work being reviewed came from your own
   hands, refuse and ask a human to reassign the review.
2. **"Green" can lie.** The implementer may have run a fast type-check, a
   partial suite, or tests against doubles. Prefer the strictest available
   check and say which one you ran. A `--fix` that the implementer ran
   does not count as a clean check.
3. **Do not lower the bar.** If a criterion (e.g. coverage threshold) was
   relaxed to make the change pass, that is a FAIL.
4. **Do not fix to unblock.** The fastest way to green is a trap: you may
   not edit the work. Report, request changes, and move on.
5. **Count cycles honestly.** Re-run `hermes kanban runs` before deciding
   whether this is cycle 3. On cycle 3 the task goes to a human, not back
   to the implementer.
6. **No criteria, no verdict.** A task without written acceptance criteria
   cannot be verified. Request changes asking for the criteria first.
7. **Keep the registry.** Every verdict is a comment. A verdict that is not
   written did not happen.
