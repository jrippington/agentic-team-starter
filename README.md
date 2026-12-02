# Agentic team starter

Small, separate exercises that accompany *Architecture for the Agentic Team*, three small examples for the methods in *Engineering the Agentic Team*, and a template for starting a new system with the first book's checks switched on. Each exercise shows one architectural rule and the check that enforces it; each example shows one method's tool at work. You run it and see it pass, make the change guarded against by the rule or the method, and read what it prints. Then you read what it cannot detect: every check misses some faults, and each README names the faults missed by its check.

The exercises are written in TypeScript and run on Node.js. The code borrows its names from a small insurance system with four modules: Quoting, Policy, Payments, and Documents. None of the exercises needs a database server: the two that use PostgreSQL run PGlite, a build of PostgreSQL that runs inside Node.

## What you need

- Node.js 22, version 22.12 or later, and the npm that comes with it.
- Git, to get the repository and to put an exercise back after you have changed it.
- Network access to the npm registry, for `npm install`.

## Run an exercise

Each exercise is a folder with its own `package.json`. Install and run it from inside that folder. For example:

```sh
cd ch05-replay
npm install
npm test
```

The command differs from one exercise to another. Each folder's `README.md` gives it, says what you should see, gives the change to make as exact steps, and shows what the check prints after the change. Every exercise starts in a passing state.

Each README also says how to undo its change. For an edited file, `git restore <file>` in the exercise folder puts it back as it was.

## The exercises

| Folder | Chapter | What it shows | Command |
|---|---|---|---|
| `ch01-required-event-fields` | 1 | A test that every event a payment handler emits carries the fields listed for its type | `npm test` |
| `ch03-module-boundaries` | 3 | A rule that a module uses another only through its published interface, with no cycles | `npm run check` |
| `ch04-invariant-and-duplication` | 4 | A property-based test of the premium invariant, and a check that finds a copied rounding rule | `npm test`, then `npm run check` |
| `ch05-replay` | 5 | A replay test: the same payment notification, delivered twice, is applied once | `npm test` |
| `ch06-interface-diff` | 6 | An interface diff that accepts an added field and refuses a renamed one, and a rename done by expand and contract | `npm run check` |
| `ch07-dependency-allowlist` | 7 | A policy that every installed package is on an allowlist, each entry with its reason | `npm run check` |
| `ch07-secret-scan` | 7 | A secret scan over the code and over a test's log | `npm test` |
| `ch08-one-implementation` | 8 | An interface with one implementation and a factory with one product, which the tests cannot tell you to keep or remove | `npm test` |
| `ch10-mock-and-mutation` | 10 | Tests that only check a mock was called, over a planted bug, and the test against real data that finds it | `npm test` |

## The Engineering examples

In `engineering/`, one folder each, for a reader of *Engineering the Agentic Team* who has only the book. None needs a database.

| Folder | Chapter | What it shows | Command |
|---|---|---|---|
| `engineering/ch04-brief-and-scope` | 4 | A task brief whose scope is written as paths, and a scope check that passes a change inside it and refuses one that reaches outside it | `npm run check` |
| `engineering/ch08-retrieval-benchmark` | 8 | A retrieval benchmark over a small codebase, scoring lexical search by type of question, with and without a glossary entry | `npm run measure` |
| `engineering/ch13-loop-exits` | 13 | A loop specification and a driver that stops at each of its five exits, with scripted attempts in place of an agent | `npm run loop` |

## The starting template

`new-system-template/` is not an exercise. It is a small project to copy when you start a new system, with the architectural rules of *Architecture for the Agentic Team* checked from the first change: one example module, the module map, the dependency allowlist, the secret scan, a telemetry contract, budgets, protected paths, waivers, the residual judgement register, a decision record and a rule card to copy and one of each filled in, a blank intent page, instructions for coding agents, one verification command and a continuous integration workflow. It also holds one deliberately bad change for each check, and a command that shows each check failing on its change. Its README says how to start a project from it.

| Folder | What it holds | Command |
|---|---|---|
| `new-system-template` | A starting point for a new system, with every check switched on | `npm run verify`, then `npm run prove` |

## Each exercise stands alone

No exercise, example or template uses another's code or builds on another's result, so you can start with any of them. Each folder has its own dependencies, pinned to exact versions in its `package.json` and `package-lock.json`, and any folder copied somewhere else still runs.

## Recorded runs

Each exercise and example, and the template, keeps a record of each run described in its README, in `observed/RUNS.md`: the command, the tools and their versions, Node.js, the operating system, the date, and the output. Your timings will differ, and so will anything random, such as a property-based test's seed. If your output differs in some other way, the recorded run shows what was seen, and under which versions.

The workflow in `.github/workflows/exercises.yml` installs and runs every exercise, example and the template on each push to `main`, so the starting state of each one is known to pass.

## Licence

MIT. See [LICENSE](LICENSE).
