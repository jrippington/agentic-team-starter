# Rule card: <the rule, in a few words>

Checks in `npm run verify`: `<each check's printed name>`.

<!--
The blank rule card, from Appendix A of *Architecture for the Agentic Team*: the ten fields of Chapter 9, and four more: when the check was last seen red, from Chapter 10, where it runs, what evidence it produces, and what it costs. Copy it as rule-cards/<rule>.md. rule-cards/ is a protected path, so a new card or a change to a card is a change of its own, approved by the rule's owner.

A card is complete when every field is filled; its bad change exists and has been seen to fail the check; and "What the check cannot see" has at least one thing, with the review that covers it. Each of those things also goes in checks/residual-judgement-register.json. Delete this comment when you fill the card in.
-->

| Field | |
|---|---|
| What the rule says | The rule in one sentence, precise enough for a machine to test, if it is to be checked |
| Why | What breaks if it is broken, and for whom |
| Who owns it | Who approves a change to the rule and grants its exceptions, with a deputy: a named person |
| Its rung | One of the enforcement ladder's six: unstated, stated, grounded, structured, checked, or governed |
| How it is checked | The check, in words, and when it runs |
| The bad change that shows the check can fail | The planted change in `planted/`, run by `npm run prove`. With "None yet", the card is incomplete |
| Last seen red | The date of the last run in which the bad change was rejected, and the command that ran it |
| What the check cannot see | At least one thing, with the review that covers it |
| How an exception is granted | A waiver in `checks/waivers.json`, with its owner and its expiry, or "none", with the reason |
| Its decision record | The record in `decisions/` of what was decided and why, and of what the rule now leaves unchecked |
| Its review date | When the owner next asks whether the rule is still right |
| Where it runs | On whose machine and in which pipeline, under which command |
| What evidence it produces | What the check prints when it fails |
| What it costs | How long it takes, on a stated run |
