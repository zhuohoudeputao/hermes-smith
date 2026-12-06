# Referee Verification Protocol

The rules a referee applies when judging whether a task's acceptance
criteria were met. Derived from the "Del chat al árbitro" methodology
(chat → delegate → arbitrated autonomy): an agent can have a lot of
autonomy if that autonomy has limits the agent does not control.

## 1. What a referee is

A referee is a check the evaluated agent did not write:

1. It runs, and repeating it gives the same result.
2. It decides with an exit code or an explicit written registry — never
   by reading logs by eye and never by trusting a claim.
3. It was not written by the agent it evaluates.
4. Its thresholds are fixed before the change and only ever go up
   (ratchet). If a threshold was lowered to let a change pass, it fails.
5. It is the strictest check available. When two checks disagree, the
   strictest decides.

Examples: full compiler build (never the fast type-check), linter with
zero errors (an automatic `--fix` does not count as clean), tests with a
coverage threshold, production build, end-to-end against the built
artifact, static analysis with no new high-severity defects, a human
approval recorded in the log.

A new test written by the implementer counts as evidence of their work.
It becomes a referee only when a separate instance or a person reviews
it — which is exactly what this profile exists for.

## 2. The verification ladder (cheap → expensive, stop at first red)

| Step | Type | Check |
|---|---|---|
| 1 | TYPES | Full build, never the quick check |
| 2 | FORMAT | Lint, zero errors |
| 3 | BEHAVIOR | Tests + coverage, lines and branches, with ratchet |
| 4 | ARTIFACT | Production build, clean |
| 5 | FLOW | End-to-end against the built artifact |
| 6 | QUALITY | Static analysis, no new high-severity defects |
| 7 | CRITERION | Change review: a referee agent first, then a person |

When the task's acceptance criteria map to steps of this ladder, verify
from the cheapest to the most expensive and stop at the first red. If two
checks disagree (e.g. quick type-check green, full build red), the
strictest one rules.

## 3. Evidence before assertion

| Counts as evidence | Does not count |
|---|---|
| The check's output with its exit code | "I ran the tests and they pass" |
| An identifier returned by the real system | An empty 200 or a result against a double |
| A dated approval in the registry | An "ok" in a conversation |
| A checksum of what was published | "It's already deployed" |

Two honest levels of "done":

- **Golden, reproducible:** an end-to-end check on every change. May use
  doubles. Proves the flow was not broken; never presented as a check
  against the real system.
- **Live-fire:** the same flow against the real system, with its record:
  data, environment, date, and the identifier it returned. Mandatory
  before every release.

A live-fire without its record did not happen. A golden result passed off
as live-fire is a FAIL.

## 4. Cycles, escalation, and humans

- **3 red cycles:** after 3 consecutive red verdicts on the same task the
  referee stops sending it back and blocks it for a human
  (`hermes kanban block --kind needs_input`). A failure that persists is
  a signal.
- **High risk:** money, identity, personal data, and data migrations are
  never accepted without a human, even with everything in green. The
  referee marks these tasks as requiring human sign-off in the report.
- **The person reviews what has risk, not every step.** The referee's
  job is to make verification cheap and automatic so the human only
  approves what matters.

## 5. What the model does vs. what a program does

Anything a program can decide exactly should not be left to a model:
compilers, linters, coverage counters, checksums, generated contracts.
The referee prefers these deterministic checks wherever they exist, and
uses its own judgment for what remains: does the evidence actually
demonstrate the criterion, is anything missing, is anything plausible
but unproven.

## 6. Honesty rules for reports

- Measured numbers carry their source, command, and date.
- Estimates carry an asterisk and the method.
- Effort and result are never summed into one figure (commits, branches,
  and hours are activity; green referees and real effects are results).
- A verdict that is not written down did not happen.

## 7. Registry (bitácora)

The referee's reports are append-only. Entries are added, never edited:
each entry says what was executed, what the checks returned, what was
decided, and what remains open. Open items have an identifier and are
closed only by citing the evidence.
