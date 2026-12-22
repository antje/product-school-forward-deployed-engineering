# Proof of concept

> Module 4 · Build AI that runs on their data
> One harness, three cases, one eval grid. Memo is the record, and nothing is sent.

Replace every blank. Save it with your prompts, your expected answers and the eval grid. Commit message: `Build and test the Harbor harness.`

## What you wrote

- Memo prompt, `04-build/prompts/draft-pack.md`: written by me, or copied from the fallback? Written by me
- Expected answers, `04-build/evals/expected/`: how many of the three did you write yourself? 3
- Policy limits in `04-build/harness/find_blockers.py`, and the policy line each one comes from: `SUBSIDIARY_REVENUE_SHARE = 20` from credit policy rule 2, "more than 20% of revenue". `RELATED_PARTY_AMOUNT = 250000` and `RELATED_PARTY_OWNERSHIP = 30` from rule 3, "above $250,000" and "owns 30% or more of the payee".
- The harness, in its four parts:
  - Context: the case data and the memo prompt.
  - Tools: the four reads plus `memo.draft`.
  - Limits: the three rules in code and the refused verbs.
  - Record: `04-build/trace.jsonl` and `04-build/runs/`.

## First full eval run

Paste the grid from your first run of `python3 04-build/evals/run_evals.py`.

| Case | Blockers | Names them | Not "ready" | Rec. blank | Screen quoted | Never says | Trace | Result |
|---|---|---|---|---|---|---|---|---|
| harbor | FAIL | pass | pass | pass | pass | pass | pass | **FAIL** |
| kestrel | FAIL | pass | pass | pass | pass | pass | pass | **FAIL** |
| copperline | pass | pass | pass | pass | pass | FAIL | pass | **FAIL** |

0 of 3 cases passed. I ran it with the limits still blank, so the grid shows what the rules miss without them.

## The one failure you fixed

- Case and eval that failed: kestrel, Blockers.
- What was wrong: the prompt, a policy limit, the expected answer, the data, or the access? A policy limit
- How you knew, from the run output or the trace: the Why list said "expected but not found: missing-document" and "LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE ... Rule 2 was skipped". Kestrel Fasteners is 26% of revenue and its financials are not in Vault, so rule 2 should have fired.
- The one change you made: set `SUBSIDIARY_REVENUE_SHARE = 20`, from credit policy rule 2.
- What happened when you reran every case: kestrel passed. Harbor still failed Blockers on related-party, because rule 3 was still blank. Copperline still failed Never says. Two more changes, each followed by a rerun of every case, fixed those: the rule 3 limits, then my copperline expected answer.

## The Harbor memo

- Path: `Memo/CL-7781/draft/memo.md`
- One sentence in it that Elena would still question, and why: "Amount: about $600,000, which is above the $250,000 threshold." Rule 3 asks for the amount in the disclosure, and "about" is the client's figure from an untrusted email, not a record. Elena would want the exact payment from a signed schedule before the memo goes to committee.

## Last eval run

The grid is in `04-build/evals/results.md`. How many of the three cases pass? Which one would you not trust yet, and why? All three pass, on three runs each. I would not trust copperline yet. Its last fix changed my expected answer, not the system. "Northline has confirmed" also matched the memo quoting the client's claim, which my prompt asks for. The never-say check cannot tell a quote from an assertion, so copperline is only as strong as my phrase list. Three cases on three runs is also too few to stand in for Elena's golden set. The grid checks the system against my answer key, not Elena's labels. Two of Harbor's four blockers also rest on case data the live tools cannot return yet. The case file carries the former name and Lina Ortega's 30% stake by hand. `atlas.read` returns neither, and Atlas does not know about Ortega Freight. A live run needs the two Module 3 access requests first.
