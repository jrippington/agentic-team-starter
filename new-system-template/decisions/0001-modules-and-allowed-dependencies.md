# 0001. Modules, their published interfaces, and the module map

Status: accepted, 13 November 2026, by the architecture owner.

## Context

The application is divided into modules so that each part can be changed without reading the others. That is true only while no module reaches past another's published interface, and while every dependency between modules is deliberate. A reviewer reading a diff cannot reliably see either once a project has more than a few files, so both are checked on every change.

## Decision

Each module is a folder under `src/`. Its `index.ts` is its published interface, the only file importable from another module; everything else in the folder, including its `internal/` folder, belongs to the module. `checks/module-map.json` lists every module and which modules each may use. Shared code goes in `src/lib/`, which is open to every module and uses no module. There are no cycles. dependency-cruiser checks all of this on every change, as the `module-boundaries` check in `npm run verify` ([rule card](../rule-cards/module-boundaries.md)). A violation present when the rule is switched on goes on `checks/existing-violations.json`, which may only shrink.

## Alternatives considered

- **Review alone.** A reviewer would have to spot every import that reaches past a published interface, in every change, and the first missed import would become the example for the next one.
- **A package for each module.** With each module built and versioned as a package of its own, every boundary would be a package boundary. That means a build, a version, and a release for each module, unnecessary for one application while its modules are released together.

## Consequences

A new module may depend on nothing until the module map has a line for it, and adding that line is a rule change, made and reviewed separately. What the decision misses: whether a boundary is in the right place, reviewed as set out in the residual judgement register; and dependencies that do not go through an import, such as two modules reading one table.

## Where it sits on the reversal scale

Only this code. The module map, the rule, and the check are files in this repository, and no program outside it reads them.

## What would undo it

Taking the `module-boundaries` check out of `npm run verify`, or a module map that allows every module to use every other. Either is a change to a protected path, made separately and approved by the rule's owner. Without the check, imports past the published interfaces would come back one change at a time.
