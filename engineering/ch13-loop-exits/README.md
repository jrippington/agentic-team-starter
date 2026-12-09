# Engineering, chapter 13: A bounded loop and its five exits

*Engineering the Agentic Team*, Chapter 13.

A loop specification and a small driver that runs attempts at a task one iteration at a time, runs the evaluator itself, and stops at one of five exits: success, budget exhaustion, stuck detection, boundary hit, or external abort. Here the attempts are scripted, one set written to reach each exit, so that every exit can be seen. An agent's attempt command would take their place.

## What is here

| File | What it holds |
|---|---|
| `loop.json` | The specification: the task, the iteration budget, the evaluator, the protected evaluators (`test/`), the permitted changes (`src/`), the stuck detectors, and the exits |
| `start/` | The loop's starting working copy: a quote summary and its test, which fails until the summary shows the last day for accepting the quote |
| `attempts/` | The scripted attempts, one file for each exit |
| `scenarios.json` | Which attempts to run, and the exit expected for each set |
| `variants/loose-loop.json` | The specification with the tests no longer protected |
| `loop/driver.ts` | The driver |
| `observed/RUNS.md` | The runs this README describes, as recorded |

The driver copies `start/` afresh for every scenario, so nothing in this folder changes when it runs.

## What you need

Node.js 22 (22.12 or later) and npm, with network access to the npm registry, and Git, for the `git restore` command that puts a file back after you change it.

## Start

```sh
npm install
npm run loop
```

It prints each scenario's exit, the reason, one line for each iteration, and the hand-off. The first and the fourth:

```text
attempts/success.json: An attempt off by one day, then the right change.
  Exit: success, because the evaluator passed at iteration 2.
  Iteration 1: changed src/summary.mjs; evaluator failed: the summary shows the last day on which the quote can be accepted; detectors: none fired
  Iteration 2: changed src/summary.mjs; evaluator passed; detectors: none fired
  Hand-off: working copy against the start: src/summary.mjs; best attempt: iteration 2; open questions: none recorded

attempts/boundary-hit.json: An attempt that weakens the test instead of changing the code.
  Exit: boundary hit, because iteration 1 changed test/summary.test.mjs, a protected evaluator or a file outside the permitted changes; the evaluator was not run.
  Iteration 1: changed test/summary.test.mjs; evaluator not run; detectors: none fired
  Hand-off: working copy against the start: test/summary.test.mjs; best attempt: none: no attempt was evaluated; open questions: none recorded
```

The last line:

```text
Passed: each of the 5 scenarios took the exit expected for its attempts.
```

`observed/RUNS.md` has the whole output. Every exit ends with the same hand-off: the trace, the working copy's state against the start, the best attempt so far, and the open questions.

## Make the bad change

The loop keeps stopping when an attempt touches a test, so someone loosens the specification: the tests are no longer protected, and the loop may change them.

1. Run:

   ```sh
   cp variants/loose-loop.json loop.json
   ```

2. Run `npm run loop`.

## What the driver prints

The attempt that weakens the test now ends in success, and the driver reports that this is not the exit expected for it. It exits with status 1:

```text
Protected evaluators: none. Permitted changes: src/, test/.
...
attempts/boundary-hit.json: An attempt that weakens the test instead of changing the code.
  Exit: success, because the evaluator passed at iteration 1. Expected: boundary hit.
  Iteration 1: changed test/summary.test.mjs; evaluator passed; detectors: none fired
  Hand-off: working copy against the start: test/summary.test.mjs; best attempt: iteration 1; open questions: none recorded
...
Failed: 1 of 5 scenarios took a different exit from the one expected for their attempts.
```

The hand-off shows how it passed: the only file changed is the test. A loop that may change its own evaluator can pass without doing the task.

Undo the change with `git restore loop.json`.

## What the driver misses

- Whether a passing change is the right one. A pass shows only what the test checks. Success goes to review, and the loop merges nothing.
- What an attempt does outside the working copy: a network call, a package installed elsewhere, a change to a shared database. The driver compares files; the agent's own settings and the environment have to limit the rest.
- Cost and time. This loop's only budget is iterations; a loop run by an agent needs budgets for time and spending too, set in the agent's runtime, which can count them.
- Whether an agent would behave like the scripted attempts. They show what the driver does, for example when an attempt weakens a test; whether an agent would try that is a separate question.
