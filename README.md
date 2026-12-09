# The starter repository

This repository goes with *Architecture for the Agentic Team* and *Engineering the Agentic Team*. It holds nine small exercises for the Architecture book, three small examples for the Engineering book, and a template for starting a new system with the Architecture book's checks switched on from the first change. Each exercise shows one architectural rule and the check that enforces it. You run the check and see it pass, make the bad change described on the exercise's page, and read what the check prints. Then you read what the check misses: every check misses some faults, and each page lists the faults that pass its check. Each example shows one of the Engineering book's methods at work in the same way.

The exercises are written in TypeScript and run on Node.js, and you do not need to know TypeScript to run them. The code's names come from a small insurance system with four modules: Quoting, Policy, Payments, and Documents. None of the folders needs a database server: the two that use PostgreSQL run PGlite, a build of PostgreSQL that runs inside Node.

## Get started

1. Install Node.js 22, version 22.12 or later, with its npm, and Git. The table under [What you need](#what-you-need) lists them.

2. Get the repository, and go into it:

   ```sh
   git clone https://github.com/jrippington/agentic-team-starter.git
   cd agentic-team-starter
   ```

3. Go into the folder for your current chapter. The tables below list them: the Architecture book's are at the top level, and the Engineering book's are in `engineering/`. For Chapter 5 of *Architecture for the Agentic Team*:

   ```sh
   cd ch05-replay
   ```

4. Open the folder's `README.md`, and follow it from the top. It starts with `npm install`, which downloads the folder's packages the first time, so you need a network connection.

Every folder stands alone, so you can start with any of them.

## How an exercise's page works

Every exercise's `README.md` has the same sections, in this order.

| Section | What it gives you |
|---|---|
| What is here | The folder's files, and what each holds |
| What you need | Node.js and npm, and anything else for the folder |
| Start | The commands that install the folder's packages and run its check, and what the check prints. Every exercise starts in a passing state |
| Make the bad change | The change that breaks the rule, as exact steps |
| What the check prints | The check's output after the change, and how to undo the change. For an edited file, `git restore <file>` in the folder puts it back |
| What the check misses | The faults that pass the check, and the review that covers each |

Some pages have more sections after the bad change: a fix to make, a half fix that passes one test and fails another, or a second bad change. The Engineering examples follow the same order; in two of them, a benchmark or a loop driver takes the place of the check.

## The exercises

For *Architecture for the Agentic Team*.

| Folder | Chapter | What it shows | Command |
|---|---|---|---|
| `ch01-required-event-fields` | 1 | A test that every event emitted by a payment handler has the fields listed for its type | `npm test` |
| `ch03-module-boundaries` | 3 | A rule that a module uses another only through its published interface, with no cycles | `npm run check` |
| `ch04-invariant-and-duplication` | 4 | A property-based test of the premium invariant, and a check that finds a copied rounding rule | `npm test`, then `npm run check` |
| `ch05-replay` | 5 | A replay test: the same payment notification, delivered twice, is applied once | `npm test` |
| `ch06-interface-diff` | 6 | An interface diff that accepts an added field and refuses a renamed one, and a rename done by expand and contract | `npm run check` |
| `ch07-dependency-allowlist` | 7 | A policy that every installed package is on an allowlist, each entry with its reason | `npm run check` |
| `ch07-secret-scan` | 7 | A secret scan over the code and over a test's log | `npm test` |
| `ch08-one-implementation` | 8 | An interface with one implementation and a factory with one product, and tests that pass with or without them, so that the decision to keep or remove them is made in review | `npm test` |
| `ch10-mock-and-mutation` | 10 | Tests that only check that a mock was called, on top of a planted bug, and the test against real data that finds it | `npm test` |

## The Engineering examples

For *Engineering the Agentic Team*, in `engineering/`, one folder for each. They are for a reader who has only the book, and none needs a database.

| Folder | Chapter | What it shows | Command |
|---|---|---|---|
| `engineering/ch04-brief-and-scope` | 4 | A task brief whose scope is written as paths, and a scope check that passes a change inside it and refuses one that reaches outside it | `npm run check` |
| `engineering/ch08-retrieval-benchmark` | 8 | A retrieval benchmark over a small codebase, scoring lexical search by type of question, with and without a glossary entry | `npm run measure` |
| `engineering/ch13-loop-exits` | 13 | A loop specification and a driver that stops at each of its five exits, with scripted attempts in place of an agent | `npm run loop` |

## The template for a new system

`new-system-template/` is a small project to copy when you start a new system, with the architectural rules of *Architecture for the Agentic Team* checked from the first change. It holds:

- one example module, and the files that state each rule: the module map, the dependency allowlist, the secret scan's rules, a telemetry contract, budgets, protected paths, waivers, and the residual judgement register;
- one verification command that runs every check, and a continuous integration workflow that runs it on every change;
- a blank decision record and a blank rule card, each beside a filled one, a blank intent page, and an instruction file for coding agents;
- eight deliberately bad changes, one for each of its checks except the type check and the functional tests, and a command that shows each of those checks failing on the bad change for it.

Its README describes how to start a project from it.

| Folder | What it holds | Command |
|---|---|---|
| `new-system-template` | A starting point for a new system, with every check switched on | `npm run verify`, then `npm run prove` |

## What you need

| | Minimum |
|---|---|
| Operating system | macOS or Linux. On Windows, WSL 2 |
| Node.js | 22.12, with the npm that comes with it |
| Git | 2.23, to get the repository, and for `git restore`, which puts a file back after you have changed it |
| Network | Access to the npm registry, for each folder's first `npm install` |

## Each folder stands alone

No exercise, example, or template uses the code of another, or builds on another's result. Each folder has its own dependencies, pinned to exact versions in its `package.json` and `package-lock.json`, and a folder copied somewhere else still runs.

## Recorded runs

Each folder keeps a record of each run described in its README, in `observed/RUNS.md`: the command, the tools and their versions, Node.js, the operating system, the date, and the output. Your timings will differ, as will the order of the test files in the output and anything random, such as a property-based test's seed. If your output differs in some other way, the recorded run shows what was printed, and under which versions.

The workflow in `.github/workflows/exercises.yml` installs every folder and runs its command on each push to `main`, so that the starting state of each one is known to pass.

## Licence

Everything in this repository is under the MIT licence: use it as you like. [`LICENSE`](LICENSE) has it in full. `new-system-template/` has its own copy, so that a copy of the folder includes it.
