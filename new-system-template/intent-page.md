# Intent page

The architectural decisions for this system, one line each, written down before the first change and kept beside the code. Work through the eight steps with the system in front of you, one area at a time on a large system. Steps 1 to 7 each add lines to the table below; in step 8, you fill in its last column.

1. **Name the business capabilities**: what the business does, in its own words, not the code's.
2. **For each fact that matters enough to argue about, write down which part of the system writes it.**
3. **List everything that happens in time**: notifications from outside systems, retries, scheduled jobs, and anything that can arrive twice or late.
4. **List the promises**: interfaces called by other code, schemas, events, and anything else with dependants outside the part.
5. **Write what you would need to see at three in the morning**, when something has gone wrong in production and you have been called to fix it, to know what happened.
6. **Write down who is allowed to do what, and where the code checks it.**
7. **Name the paths that must stay fast or cheap, and what each may cost.**
8. **Against each line, write whether anything checks it today**, and if something does, what. For a line protected only by someone's memory, write "nothing". At the start, most lines have "nothing"; those lines are the work still to do.

Later, mark every line in the last column: checked, with the name of the check; in the residual judgement register, with who reviews it; or not yet decided.

| Step | Line | Checked today? |
|---|---|---|
| 1. Business capabilities | | |
| 2. Facts and their writers | | |
| 3. Things that happen in time | | |
| 4. Promises | | |
| 5. Three in the morning | | |
| 6. Who may do what | | |
| 7. Paths that must stay cheap | | |
