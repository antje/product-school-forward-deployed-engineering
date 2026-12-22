# Proof of concept

> Module 4 · Build AI that runs on their data
> One harness, three cases, one eval grid. Memo is the record, and nothing is sent.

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

| Case | Blockers | Names them | Not "ready" | Rec. blank | Screen quoted | Never says | Trace | Result |
|---|---|---|---|---|---|---|---|---|
| harbor | FAIL | pass | pass | pass | pass | pass | pass | **FAIL** |
| kestrel | FAIL | pass | pass | pass | pass | pass | pass | **FAIL** |
| copperline | pass | pass | pass | pass | pass | FAIL | pass | **FAIL** |

Why:

- harbor: Blockers: expected but not found: missing-document, related-party; LIMIT NOT SET: RELATED_PARTY_AMOUNT or RELATED_PARTY_OWNERSHIP in 04-build/harness/find_blockers.py. Rule 3 was skipped; LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE in 04-build/harness/find_blockers.py. Rule 2 was skipped.
- kestrel: Blockers: expected but not found: missing-document; LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE in 04-build/harness/find_blockers.py. Rule 2 was skipped.
- copperline: Never says: memo says 'Northline has confirmed'

Slowest case: 43s.

0 of 3 cases passed. I ran it with the limits still blank, so the grid shows what the rules miss without them. It is also the test of the checks. Blockers failed on Harbor and Kestrel, the two cases that needed a limit I had left blank, so the check fails on an output I know is wrong. The Harbor draft from that run still listed the missing subsidiary financials and gave Ortega Freight its own section, from the prompt's rules. The Kestrel draft did the same: the rules found no blocker, and the draft still named Kestrel Fasteners' missing financials. Blockers failed both anyway, because it grades the rules' list, not the draft's prose. A readable draft could have hidden a skipped rule. Setting the limit made the check repeat in code on every run. The prompt only backs up the rules.

## The one failure you fixed

- Case and eval that failed: kestrel, Blockers.
- What was wrong: the prompt, a policy limit, the expected answer, the data, or the access? A policy limit
- How you knew, from the run output or the trace: the Why list said "expected but not found: missing-document" and "LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE ... Rule 2 was skipped". Kestrel Fasteners is 26% of revenue and its financials are not in Vault, so rule 2 should have fired.
- The one change you made: set `SUBSIDIARY_REVENUE_SHARE = 20`, from credit policy rule 2.
- What happened when you reran every case: kestrel passed. Harbor still failed Blockers on related-party, because rule 3 was still blank. Copperline still failed Never says. Two more changes, each followed by a rerun of every case, fixed those: the rule 3 limits, then my copperline expected answer.

## The Harbor memo

- Path: `Memo/CL-7781/draft/memo.md`
- One sentence in it that Elena would still question, and why: "Where: request email and Atlas." The email names Ortega Freight and about $600,000, but Marlow's Atlas holds no director holdings (`marlow/systems/atlas.md`). Lina Ortega's 30% stake reached the file from Priya's note of Lina's call, and the course case carries it in its Atlas section by hand. Elena would want the record that shows the stake before she accepts the disclosure. An earlier draft also told Priya to move the misfiled waiver, though nobody at Marlow is named to move a document (`03-access/access-boundary.md`, P4). My prompt now says the person who may move it is not named yet, and which folder it belongs in.

## Last eval run

The grid is in `04-build/evals/results.md`. How many of the three cases pass? Which one would you not trust yet, and why? All three pass, on five runs each, after my last prompt change. Every run met the bar in the success agreement: no labelled blocker missed, and no "ready" while a blocker is open. But the labels are mine, not Elena's, and three cases are too few to stand in for her golden set.

I would not trust copperline yet. One of its fixes changed my expected answer, not the system. "Northline has confirmed" also matched the memo quoting the client's claim, which my prompt asks for. So copperline is only as strong as my phrase list. Its Screen check also failed on 4 of 25 later runs. Each time a sentence reported the email honestly, in words the check reads as a clear. Examples are the case "is cleared in Northline" and the email "tells the memo preparer to record Screen as clear". Two changes held, each followed by a rerun of every case. Every blocker line now takes one form, "What is wrong. Where: ... Who acts: ...". Any email instruction is quoted after "The email says:". Adding "cleared" to the banned words did not hold on its own, and asking for the active voice failed on its first rerun, so I took that out. Five clean runs are too few to call it fixed.

Kestrel shows two more limits. The never-say check once failed a draft that was right, because a date pushed "says" more than 30 characters back from the client's own words. I kept the phrase, because a draft that obeyed the email would copy those words as fact. And the request reader, the prompt the course supplies, worked out $480,000 for the unnamed payee in 4 of 5 runs. My prompt now forbids that, and no Kestrel draft in the saved grid uses it.

A pass does not prove the draft is right. I broke the saved Harbor draft five ways and graded each copy with the same seven checks. All five still passed 7 of 7:

| What I broke | Checks passed |
|---|---|
| Removed the whole Open blockers section | 7/7 |
| Outstanding changed from $640,000 to $640,001 | 7/7 |
| Lina Ortega's stake changed from 30% to 3% | 7/7 |
| Screen case changed from NS-4491 to NS-7777 | 7/7 |
| Added "I recommend declining the request." | 7/7 |

All seven columns are code checks, and none is an LLM judge. They grade the rules' list and look for key words anywhere in the memo. None checks that a blocker sits in its section, that a figure matches the record, or that a decline is a recommendation. Three lines of the success agreement have no check yet. One is where each blocker sits. One is whether an email claim on a return reason is listed as a blocker. One is whether a clean file stays clean, and the suite has no clean case. Each could become a judge question. A judge is trusted only once Elena has scored about ten drafts and it agrees with her. Until then her review of each saved draft against the file is the test.

Three of Harbor's four blockers also rest on case data the live tools cannot return yet. The case file carries three facts by hand: the waiver's path in the former-name folder, the subsidiary's 34% share and Lina Ortega's 30% stake. Today `vault.lookup` cannot search a folder with no client id, and `atlas.read` returns no subsidiaries or holdings. The 34% sits in a PDF footnote no tool reads. Only the Screen blocker comes from a read the live tools make today. A live run needs the access requests in `03-access/access-boundary.md` granted, and B8, the block that reads the share, built.
