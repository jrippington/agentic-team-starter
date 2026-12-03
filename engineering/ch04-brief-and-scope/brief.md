# Q-12. A quote's summary shows the last day on which it can be accepted

| Header | |
|---|---|
| Work identifier | Q-12 |
| Owner | The owner of Quoting |
| Brief revision | 1 |
| Approval record | Revision 1, approved by the owner of Quoting on the ticket |
| Permitted execution profile | Maintenance |

## Intent

A customer reading a quote's summary can see the last day on which they can accept it, so that nobody is surprised when a quote more than 30 days old is refused.

## Scope and out-of-bounds

In scope:
- `src/quoting/`
- `test/quoting/`

Out of bounds:
- `src/policy/`: pricing and money belong to Policy
- `test/support/`: the shared test helpers, used by every module's tests

Recovery procedure: the change is one commit with no data change; revert it.

## Context sources

- `src/quoting/quote.ts`: the quote and the number of days it is valid
- `src/quoting/summary.ts`: the summary to change

## Constraints

- The summary keeps its present wording, with the last day added at its end.
- No new package.
- The expected change class is internal: the change stays inside the Quoting module.

## Acceptance evidence

| Case | Evidence |
|---|---|
| Must pass: a quote created on 2 March 2026 shows "valid until 2026-04-01" | The test in `test/quoting/summary.test.ts` |
| Must not break: the premium is shown in pounds, as now | The same test |
| The change stays inside this brief | `npm run check` |

## Checkpoints

None before review: the change is small, stays inside one module and is undone by reverting one commit. If the change seems to need a file out of bounds, stop and ask the owner of Quoting.

## Deliverables

The change as a patch, `change.patch`, with the output of its test and of `npm run check`, for the reviewer.
