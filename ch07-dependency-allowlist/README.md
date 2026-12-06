# Architecture, chapter 7: Dependency allowlist

*Architecture for the Agentic Team*, Chapter 7.

A small package, with an allowlist of its permitted packages and the reason for each. A short program checks every package named in `package.json`, and every package in `package-lock.json`, against the list. The rule: every dependency is on the allowlist.

## What is here

| File | What it holds |
|---|---|
| `src/renewal-date.ts` | The package's code. It formats the renewal date on a policy notice with Node's built-in `Intl.DateTimeFormat` |
| `allowlist.json` | The allowlist. Each entry has a package's name, or a whole scope when it ends in `/*`, and the reason for allowing it |
| `checks/dependency-policy.ts` | The check |
| `observed/RUNS.md` | The runs this README describes, as recorded |

The lockfile lists 32 packages, more than npm installs on any one machine. esbuild, a package used by tsx, publishes its program as a separate package for each platform; the lockfile lists them all, and npm installs only the one for yours. The single entry `@esbuild/*` allows them.

## What you need

Node.js 22 (22.12 or later) and npm, with network access to the npm registry.

## Start

```sh
npm install
npm run check
```

The check passes:

```text
Dependency policy: 32 packages in package-lock.json checked against allowlist.json

Passed: every package is on the allowlist, and every entry gives its reason.
```

## Make the bad change

A date-formatting package would be convenient, so someone adds one.

1. Run:

   ```sh
   npm install --save-exact date-fns@4.4.0
   ```

   npm adds `date-fns` to `package.json` and to `package-lock.json`.

2. Run `npm run check`.

## What the check prints

The check prints the package and its version, and exits with status 1:

```text
Dependency policy: 33 packages in package-lock.json checked against allowlist.json
  date-fns 4.4.0, named in package.json, is not on the allowlist

Failed: One problem. Remove the package, or add it to allowlist.json with the reason
it is needed, so that the addition is reviewed as a change of its own.
```

`date-fns` brings in no packages of its own. Any package that did would have each of those printed too, with the package that requires it.

Undo the change with `npm uninstall date-fns`. That puts `package.json` and `package-lock.json` back to exactly their earlier state, and the check passes again.

## What the check misses

- Whether an allowed package is safe. The allowlist has names only, and a new version of an allowed package passes the check regardless of its behaviour. The lockfile pins each version and its integrity hash, so a new version arrives only through a change to the lockfile, and a reviewer must look at that change.
- Code that arrives without a package: copied into the source, fetched by a script, or run with `npx` without being installed.
- Whether a reason is a good one. The check requires a reason, and a reviewer judges whether it is good enough.
- A change to the allowlist itself. Adding a package and its allowlist entry in one change passes the check, so a reviewer should look for that change.
