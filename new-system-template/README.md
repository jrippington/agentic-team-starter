# A template for a new system

*Architecture for the Agentic Team*, Chapter 13, and Chapter 10 for showing that a check can fail.

A small TypeScript project to copy when you start a new system, with its architectural rules checked from the first change. It has one example module, the files that state each rule, a check for each rule, one verification command that runs them all, a continuous integration workflow, and eight deliberately bad changes, one for each check except the type check and the functional tests, to show that each of those checks can fail.

Unlike the exercises in this repository, this folder is not about one rule. Copy it, replace the example module with your own, and write your system in it.

## What is here

| Path | What it holds |
|---|---|
| `src/contacts/` | The example module: a list of contacts. `index.ts` is its published interface, the only file in the module open to other modules; `internal/contact-store.ts` keeps the contacts |
| `src/lib/` | Shared code, which every module may use and which uses no module: the structured-event helper (`events.ts`) and the call counter read by the budgets check (`metrics.ts`) |
| `test/` | The functional tests; `test/checks/` holds the tests that are checks, each reported by its file name |
| `checks/module-map.json` | The modules, and which modules each may use |
| `checks/dependency-rules.cjs` | The module-boundaries rule, built from the module map |
| `checks/existing-violations.json` | Violations of the module-boundaries rule present when it was switched on: none |
| `checks/dependency-allowlist.json` | The packages allowed in the project, each with its reason |
| `.secretlintrc.json` | The secret scan's rules |
| `checks/telemetry-contract.json` | Each event type, its permitted fields, which fields identify a person, and how long its events are kept: one event type |
| `checks/budgets.json` | How many counted calls each path may make: empty |
| `checks/protected-paths.json` | The files used to judge whether a change passes, and the scripts in `package.json` that run the checks |
| `checks/waivers.json` | Recorded, expiring exceptions to a rule: none |
| `checks/residual-judgement-register.json` | What no check covers, who reviews it, and when |
| `checks/verify.ts` | The verification command |
| `checks/dependency-policy.ts`, `checks/protected-paths.ts`, `checks/waivers.ts`, `checks/register.ts` | The code of the dependency-allowlist, protected-paths, waivers-expire, and residual-judgement-register checks, run by `verify.ts` |
| `checks/root.ts` | The path of the project's folder, used by the other check files |
| `checks/prove.ts` | Applies each planted change to a copy and shows which check it fails |
| `planted/` | Eight planted bad changes, each with the check that should fail it |
| `decisions/` | Decision records: `blank.md` to copy, and `0001-modules-and-allowed-dependencies.md`, filled |
| `rule-cards/` | Rule cards: `blank.md` to copy, and `module-boundaries.md`, filled |
| `intent-page.md` | A blank intent page, with the eight steps |
| `package.json` | The list of the project's packages, and its scripts: `verify`, `prove`, and `test`, which runs the functional tests |
| `tsconfig.json` | TypeScript's strict settings |
| `vitest.config.ts` | The test runner's settings, which define two sets of tests: the functional tests, and the tests that are checks |
| `AGENTS.md` | Instructions for coding agents working in the project |
| `.github/workflows/verify.yml` | Continuous integration: every check on every change |
| `observed/RUNS.md` | The runs this README describes, as recorded |

## What you need

Node.js 22 (22.12 or later), npm, and Git.

## Start

```sh
npm install
npm run verify
```

Every check passes, each reported by the name of its rule:

```text
PASS  typecheck
PASS  tests
PASS  module-boundaries
PASS  dependency-allowlist
PASS  no-secrets
PASS  performance-budgets
PASS  telemetry-contract
PASS  protected-paths
PASS  waivers-expire
PASS  residual-judgement-register

All 10 checks passed.
```

A check that fails prints `FAIL`, its name, and what it found, and `npm run verify` exits with status 1.

## The checks

| Check | The rule | Where the rule is stated |
|---|---|---|
| `typecheck` | The code compiles under TypeScript's strict settings | `tsconfig.json` |
| `tests` | The functional tests pass | `test/*.test.ts` |
| `module-boundaries` | A module is used only through its `index.ts`, and only by the modules allowed in the map; `src/lib/` uses no module; there are no cycles | `checks/module-map.json`, `checks/dependency-rules.cjs` |
| `dependency-allowlist` | Every package that ships with the application, and every development tool, is on the allowlist with its reason | `checks/dependency-allowlist.json` |
| `no-secrets` | No credential in the code, the tests, the checks, or the records | `.secretlintrc.json` |
| `performance-budgets` | Each path makes no more counted calls than its budget | `checks/budgets.json` |
| `telemetry-contract` | Every event is of a listed type and has its required fields and no field outside its list; every type states how long its events are kept, and every field whether it identifies a person | `checks/telemetry-contract.json` |
| `protected-paths` | Any change to a protected path, or to a protected script in `package.json`, is not in the same change as code under `src/` | `checks/protected-paths.json` |
| `waivers-expire` | Every waiver has its rule, exception, owner, and expiry, and none has expired | `checks/waivers.json` |
| `residual-judgement-register` | Every entry states what is not checked, why, who reviews it, in which review, and when | `checks/residual-judgement-register.json` |

The protected-paths check compares the change with its base: the commit in the environment variable `VERIFY_BASE`, or the last commit if that is not set. Before the first commit there is nothing to compare with, and it passes.

## See each check fail

A check may be written so that it never fails. To find out whether it can fail, apply a bad change and see whether the check rejects it. `planted/` holds one bad change for each check except `typecheck` and `tests`. Each passes those two checks, and should fail its own check and no other.

```sh
npm run prove
```

For each planted change, `npm run prove` copies the project to a temporary folder, makes the copy a Git repository, applies the change there, runs the verification command, and prints what failed. It never changes your project. `npm run prove -- reach-in` does the same for one planted change. If a planted change no longer applies to the project, `npm run prove` prints `Not as planted.` and the folder to update.

| Planted change | The change | The check it fails |
|---|---|---|
| `reach-in` | A new module, invitations, imports the contacts module's internal `tidyName` instead of using `index.ts`, and is not in the module map | `module-boundaries` |
| `unlisted-package` | A package that is not on the allowlist, and brings in a second one, is added to the application's dependencies | `dependency-allowlist` |
| `credential-in-code` | A key for a mail service is written into the code | `no-secrets` |
| `over-budget` | With a budget of one save for adding a contact, set first in `rule.patch`, adding a contact saves it twice | `performance-budgets` |
| `name-in-event` | The `contact.added` event has the contact's name | `telemetry-contract` |
| `rule-and-code-together` | The same field is added to the event and to the telemetry contract in one change | `protected-paths` |
| `expired-waiver` | A waiver that expired on 30 June 2026 is still listed | `waivers-expire` |
| `register-entry-without-reviewer` | A register entry has no reviewer | `residual-judgement-register` |

Each prints, for example:

```text
name-in-event: The contact.added event carries the contact's name as well as its identifier.
  Planted to fail: telemetry-contract. Failed: telemetry-contract. As planted.
  FAIL  telemetry-contract
        every event carries the fields listed for its type, and no others
          AssertionError: contact.added carries name, a field not listed for it in checks/telemetry-contract.json: expected [ Array(1) ] to deeply equal []
```

`observed/RUNS.md` has the output for all eight. The key in `planted/credential-in-code/change.patch` is a stand-in, `FAKE` six times, in the format described by the scan's own pattern; the scan does not read `planted/`.

## Start a project from it

1. Copy this folder to a new folder beside the repository, and make the copy a Git repository. From this folder, run:

   ```sh
   cd ..
   cp -R new-system-template ../my-system
   cd ../my-system
   git init
   ```

2. Run `npm install`, then `npm run verify` and `npm run prove`. Every check passes, and every planted change fails its check.
3. Write the intent page, `intent-page.md`, for the system to be built.
4. Replace the example module, `contacts`, with your first one, and give its new name in each of these places:
   - its folder, `src/contacts/`, and its test, `test/contacts.test.ts`;
   - its line in `checks/module-map.json`, so that the module-boundaries check allows the new module;
   - its event type, `contact.added`, in `checks/telemetry-contract.json`, so that the telemetry-contract check accepts the new module's events;
   - `test/checks/telemetry-contract.test.ts` and `test/checks/performance-budgets.test.ts`, which import the module and call it;
   - the planted changes that change the module's files, six of the eight, in their `change.patch`, `rule.patch`, and `planted.json` files, so that each still applies to the project.
5. Replace the secret scan's example pattern in `.secretlintrc.json` with patterns for the formats of your own credentials. Then, in `planted/credential-in-code/change.patch`, replace the stand-in key with a made-up key in one of your formats, so that the planted change still fails the scan.
6. Change the package name in `package.json`, and run `npm install`, which writes the name into `package-lock.json` too. The template's own files are under the MIT licence in `LICENSE`: keep that notice with them, and add your own licence for your own code.
7. Run `npm run verify` and `npm run prove` again: every check passes, and every planted change still fails its check. Then commit. In steps 4 to 6 you change rules and code together. After the first commit, the protected-paths check compares each change with the last commit and refuses such a change; before it, there is nothing to compare with, so the checks pass. From this commit on, make each rule change in a change of its own.

From then on, for each new rule: state it in a file under `checks/`, write a check that runs in `npm run verify`, add a planted change to `planted/` that fails the check, write its rule card, with its "Last seen red" date, and its decision record, and add to the register what the check cannot see. A test in `test/checks/` is reported by `npm run verify` under its file name, with no other change.

If the code already breaks the module-boundaries rule when you switch it on, list the violations in `checks/existing-violations.json` with `npx depcruise src --config checks/dependency-rules.cjs --output-type baseline --output-to checks/existing-violations.json`, and remove each entry in the change that fixes its violation. The list may only shrink.

## What the checks miss

Each rule card lists what its check cannot see, and the register in `checks/residual-judgement-register.json` lists who reviews it. Three are listed to start with: whether a module boundary is in the right place; whether each event field is marked correctly as identifying a person, and kept no longer than the organisation's permitted period; and whether a package on the allowlist is safe. More generally:

- A check reads only the code and the files given to it. A dependency through a shared database table, a credential in a format not described by any pattern, or an event written on an untested path passes every check.
- A budget is a count of calls. It does not measure time, and the calls of a path with no budget are not counted.
- The checks run on every change only if continuous integration runs them and the repository refuses to merge a change without them. Set that up in the repository host's settings.

## Licence

The template is under the MIT licence, as is the rest of this repository. This folder has its own copy, [`LICENSE`](LICENSE), so that a copy of the folder includes it.
