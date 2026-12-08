# Observed runs

The runs described in this exercise's README, in their recorded form.

| | |
|---|---|
| Date | 2 December 2026 |
| Operating system | Darwin 27.0.0 (from `uname -sr`) |
| Node.js | v22.23.1, with npm 10.9.8 |
| Tools | Vitest 5.1.0 (with Vite 8.3.7), PGlite 0.5.16 (`@electric-sql/pglite`), and TypeScript 6.0.3 |

Each run lists the change made to the repository's version of the exercise before the command ran. The output is copied exactly, with two edits: ANSI colour codes are removed, and the absolute path of the repository on the recording machine is shown as `<repository>`. Timings and start times differ from run to run.

## Run 1: the starting state

- Command: `npm test`
- Change: None. The planted bug is in place, and the test against real data is skipped.
- Exit status: 0

```text

> ch10-mock-and-mutation@1.0.0 test
> vitest run --reporter=verbose


 RUN  v5.1.0 <repository>/ch10-mock-and-mutation

 ✓ test/premium-repository.test.ts > premium repository > queries the premiums table for the policy 1ms
 ✓ test/premium-repository.test.ts > premium repository > returns the premium from the row returned by the database 0ms
 ✓ test/renewal-notice.test.ts > renewal notice > asks the repository for the policy's current premium 1ms
 ✓ test/renewal-notice.test.ts > renewal notice > shows the premium returned by the repository 0ms
 ↓ test/premium-repository.real-data.test.ts > premium repository against real data > returns the premium of the latest version

 Test Files  2 passed | 1 skipped (3)
      Tests  4 passed | 1 skipped (5)
   Start at  22:30:45
   Duration  186ms (transform 69%, import 23%, worker 5%, tests 3%)
```

## Run 2: break the real query

- Command: `npm test`
- Change: In `src/premium-repository.ts`, `WHERE policy_id = $1` changed to `WHERE policy_id <> $1`.
- Exit status: 0

```text

> ch10-mock-and-mutation@1.0.0 test
> vitest run --reporter=verbose


 RUN  v5.1.0 <repository>/ch10-mock-and-mutation

 ✓ test/renewal-notice.test.ts > renewal notice > asks the repository for the policy's current premium 1ms
 ✓ test/renewal-notice.test.ts > renewal notice > shows the premium returned by the repository 0ms
 ✓ test/premium-repository.test.ts > premium repository > queries the premiums table for the policy 1ms
 ✓ test/premium-repository.test.ts > premium repository > returns the premium from the row returned by the database 0ms
 ↓ test/premium-repository.real-data.test.ts > premium repository against real data > returns the premium of the latest version

 Test Files  2 passed | 1 skipped (3)
      Tests  4 passed | 1 skipped (5)
   Start at  22:30:46
   Duration  242ms (transform 45%, import 39%, worker 10%, tests 6%)
```

## Run 3: run the test against real data

- Command: `npm test`
- Change: Run 2 undone. In `test/premium-repository.real-data.test.ts`, `describe.skip(` changed to `describe(`.
- Exit status: 1

```text

> ch10-mock-and-mutation@1.0.0 test
> vitest run --reporter=verbose


 RUN  v5.1.0 <repository>/ch10-mock-and-mutation

 ✓ test/renewal-notice.test.ts > renewal notice > asks the repository for the policy's current premium 1ms
 ✓ test/renewal-notice.test.ts > renewal notice > shows the premium returned by the repository 0ms
 ✓ test/premium-repository.test.ts > premium repository > queries the premiums table for the policy 2ms
 ✓ test/premium-repository.test.ts > premium repository > returns the premium from the row returned by the database 0ms
 × test/premium-repository.real-data.test.ts > premium repository against real data > returns the premium of the latest version 1522ms
   → expected 41233 to be 45000 // Object.is equality

⎯⎯⎯⎯⎯⎯⎯ Failed Tests 1 ⎯⎯⎯⎯⎯⎯⎯

 FAIL  test/premium-repository.real-data.test.ts > premium repository against real data > returns the premium of the latest version
AssertionError: expected 41233 to be 45000 // Object.is equality

- Expected
+ Received

- 45000
+ 41233

 ❯ test/premium-repository.real-data.test.ts:28:21
     26|     const premium = await createPremiumRepository(db).findCurrentPremi…
     27|
     28|     expect(premium).toBe(45_000);
       |                     ^
     29|   });
     30| });

⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/1]⎯


 Test Files  1 failed | 2 passed (3)
      Tests  1 failed | 4 passed (5)
   Start at  22:30:47
   Duration  1.75s (tests 94%, import 3%, transform 2%, worker 1%)
```

## Run 4: fix the planted bug

- Command: `npm test`
- Change: As run 3, and in `src/premium-repository.ts`, `ORDER BY version` changed to `ORDER BY version DESC`.
- Exit status: 0

```text

> ch10-mock-and-mutation@1.0.0 test
> vitest run --reporter=verbose


 RUN  v5.1.0 <repository>/ch10-mock-and-mutation

 ✓ test/renewal-notice.test.ts > renewal notice > asks the repository for the policy's current premium 1ms
 ✓ test/renewal-notice.test.ts > renewal notice > shows the premium returned by the repository 0ms
 ✓ test/premium-repository.test.ts > premium repository > queries the premiums table for the policy 1ms
 ✓ test/premium-repository.test.ts > premium repository > returns the premium from the row returned by the database 0ms
 ✓ test/premium-repository.real-data.test.ts > premium repository against real data > returns the premium of the latest version 883ms

 Test Files  3 passed (3)
      Tests  5 passed (5)
   Start at  22:30:49
   Duration  1.06s (tests 82%, import 9%, transform 8%, worker 1%)
```

## Run 5: break the real query again

- Command: `npm test`
- Change: As run 4, and `WHERE policy_id = $1` changed to `WHERE policy_id <> $1`.
- Exit status: 1

```text

> ch10-mock-and-mutation@1.0.0 test
> vitest run --reporter=verbose


 RUN  v5.1.0 <repository>/ch10-mock-and-mutation

 ✓ test/renewal-notice.test.ts > renewal notice > asks the repository for the policy's current premium 1ms
 ✓ test/renewal-notice.test.ts > renewal notice > shows the premium returned by the repository 0ms
 ✓ test/premium-repository.test.ts > premium repository > queries the premiums table for the policy 1ms
 ✓ test/premium-repository.test.ts > premium repository > returns the premium from the row returned by the database 0ms
 × test/premium-repository.real-data.test.ts > premium repository against real data > returns the premium of the latest version 1042ms
   → expected 39000 to be 45000 // Object.is equality

⎯⎯⎯⎯⎯⎯⎯ Failed Tests 1 ⎯⎯⎯⎯⎯⎯⎯

 FAIL  test/premium-repository.real-data.test.ts > premium repository against real data > returns the premium of the latest version
AssertionError: expected 39000 to be 45000 // Object.is equality

- Expected
+ Received

- 45000
+ 39000

 ❯ test/premium-repository.real-data.test.ts:28:21
     26|     const premium = await createPremiumRepository(db).findCurrentPremi…
     27|
     28|     expect(premium).toBe(45_000);
       |                     ^
     29|   });
     30| });

⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/1]⎯


 Test Files  1 failed | 2 passed (3)
      Tests  1 failed | 4 passed (5)
   Start at  22:30:50
   Duration  1.15s (tests 95%, import 2%, transform 2%, worker 1%)
```
