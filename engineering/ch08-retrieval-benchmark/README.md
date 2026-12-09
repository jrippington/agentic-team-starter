# Engineering, chapter 8: A retrieval benchmark

*Engineering the Agentic Team*, Chapter 8.

A small question set, each question with its verified source, put to lexical search over a small codebase, and scored by type of question, with and without a glossary entry. Lexical search finds text by matching terms, like `grep`; this one gives more weight to a term found in fewer files, like search engines. It cannot match a word used by neither the question nor the code.

## What is here

| File | What it holds |
|---|---|
| `codebase/` | A small quoting system. The business's word is "expires"; the code's is "stale" |
| `questions.json` | Eight questions in five types, in the words of someone asking, and how many results a person would inspect (3), fixed before any run |
| `answers.json` | The verified source for each question, kept apart from the questions so that nobody tuning a search can change what counts as the right answer |
| `glossary.json` | One entry, mapping the business's "expiry" to the code's "stale" and "fresh" |
| `variants/glossary-without-expiry.json` | The glossary with that entry removed |
| `measure/benchmark.ts` | The benchmark |
| `observed/RUNS.md` | The runs this README describes, as recorded |

## What you need

Node.js 22 (22.12 or later) and npm, with network access to the npm registry, and Git, for the `git restore` command that puts a file back after you change it.

## Start

```sh
npm install
npm run measure
```

It prints:

```text
Retrieval benchmark: 8 questions, lexical search over 9 files in codebase/,
a hit when a verified source is among the first 3 results

ID   Type                        Without glossary              With glossary
Q01  Where is X defined          miss: at 5                    hit at 3
Q02  Where is X defined          hit at 3                      hit at 3
Q03  Where is X defined          hit at 1                      hit at 1
Q04  What calls or uses Y        hit at 1                      hit at 1
Q05  What calls or uses Y        hit at 1                      hit at 1
Q06  How do we do Z              hit at 1                      hit at 1
Q07  Why was W decided           hit at 1                      hit at 1
Q08  What changed recently in V  miss: its source is history   miss: its source is history

By type                          Without glossary              With glossary
Where is X defined               2 of 3                        3 of 3
What calls or uses Y             2 of 2                        2 of 2
How do we do Z                   1 of 1                        1 of 1
Why was W decided                1 of 1                        1 of 1
What changed recently in V       0 of 1                        0 of 1
All questions                    6 of 8                        7 of 8
```

Read it by type, not by the total. Q01, "Where is a quote's expiry worked out?", misses as worded: no file has the word "expiry", and the files with "quote" most often are not the one with the rule. With the glossary's code terms added, the file with the rule, `src/quoting/freshness.ts`, comes third, behind `src/quoting/accept.ts`, which imports from it, and the decision record that states the rule. Q08 misses either way, and should: what changed recently is answered by the repository's history, and the search covers only the files. The benchmark keeps the question so that the gap stays visible.

## Make the bad change

Someone tidies the glossary and removes the entry, since no file in the code has the word "expiry".

1. Run:

   ```sh
   cp variants/glossary-without-expiry.json glossary.json
   ```

2. Run `npm run measure`.

## What the benchmark prints

Q01 misses in both columns again, and the totals fall back:

```text
Q01  Where is X defined          miss: at 5                    miss: at 5
...
Where is X defined               2 of 3                        2 of 3
...
All questions                    6 of 8                        6 of 8
```

The benchmark is a measurement, so it exits with status 0 either way. Only a comparison with the earlier run shows the regression, so keep the output of each run.

Undo the change with `git restore glossary.json`.

## What the benchmark misses

- Whether the file found answers the question. A hit means the verified source was among the first three results; a person still has to read it, and an answer generated from it can still miss the question.
- Questions about what calls what, beyond names. Q04 and Q05 succeed because the names appear in the callers; a use through a string or a template would not be found.
- Anything outside the eight questions. Eight questions are enough to show the method, and too few to measure a search over your code; build your own set from real questions asked in your team's work.
- A glossary that has gone stale. When the code's words change, the entry stops helping, and only running the benchmark again shows it.
