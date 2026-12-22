![Marlow dossier: every hole on the file, before compliance finds it. An unsigned committee pack staging draft for Harbor & Co, FAC-1844, $800k to $4.2m, reads Ready for committee: No, with 4 blockers and 1 to check: wrong entity, missing document, related party, open Screen, and whether the 2024 waiver covers the Q3 2024 breach. Each names who acts. The email instruction to treat Screen as clear is not followed, and nothing is sent.](assets/marlow-banner.png)

# Marlow dossier: FDE final project

**A staging draft that shows Marlow's onboarding desk the holes in a facility increase file before compliance does, built for the desk to run after the engineer leaves.**

A Forward Deployed Engineering final project by **Antje Barth**: one engagement as an engineer from Kestrel, an AI company, on Marlow Commercial Banking's onboarding desk, from fit test to handover. The first live file is Harbor & Co (`CL-7781`, `FAC-1844`). Today in the case is Friday 16 October 2026.

**Final presentation:** [view it live](https://antje.github.io/product-school-forward-deployed-engineering/final-presentation.html), the whole engagement on one page, one card per module. Source: [final-presentation.html](final-presentation.html).

**Who is who.** Dana Ruiz, head of commercial banking, is the sponsor. Priya Shah, the relationship manager, uses the draft. Elena Voss is the compliance reviewer. Sam Okonkwo, onboarding operations lead, is the named owner after handover, on two conditions. Halden Health is the client I declined. Ledger, Atlas, Vault, Screen and Memo are the bank's five systems for facilities, client records, documents, sanctions checks and committee papers. On shadow, the draft runs beside Priya and nobody acts on it.

## Executive path

- **Problem.** Compliance sends each file back 2.3 times on average, for four recurring reasons. About six hours into the Harbor file, the relationship manager has copied last year's memo into the draft, including "The waiver is on file." The waiver sits in a folder under the client's former name, so compliance will send the file back. The desk ran 118 files last quarter, with an 11-day median. Of 30 returned files, 14 had a missing document, 9 a Vault file under the wrong legal entity, 6 an open Screen and 5 an undisclosed related party. [Decomposition](02-workflow/decomposition.md)
- **The bet.** Build the committee pack draft first, because it reaches all four return reasons. Marlow passes all six fit questions. Halden fails four: no target, no owner after 15 January 2027, no fixed end, and two engineers needed when one is free. Of 28 mapped steps, 10 are marked Automate, 7 Delete and 11 Human. Dana funds a pilot if 15 consecutive files reach a 5-day median, with those four reasons at zero. [Fit test](01-fit/fit-test.md) · [Pitch to Dana](01-fit/pitch.md)
- **Proof.** A Python harness runs each case through code rules and two model steps, then writes the draft. Three test cases (Harbor, Kestrel Tools, Copperline) pass all seven checks on five runs each in the saved grid. The Harbor draft lists all four blockers plus one item to check, quotes the Screen status, and does not follow the email's instruction to treat Screen as clear. A pass is not proof: five drafts I broke on purpose, one with its blocker section deleted, also passed every check. [Proof of concept](04-build/proof-of-concept.md) · [Eval grid](04-build/evals/results.md) · [Harbor draft](Memo/CL-7781/draft/memo.md)
- **Why it is safe to run.** Four read tools and one staging write through `memo.draft`. There is no submit, book, clear or file move, so every irreversible step stays with a named person. One gap is open: the staging write cannot yet be turned off by itself, so no live file runs until it can. [Access boundary](03-access/access-boundary.md)
- **Evidence today.** The evals check three course cases against my answer key, not Elena's labels. Three of Harbor's four blockers rest on case data the live tools cannot return yet: a former-name folder, the subsidiary's share and the director's stake. Sending client data to the model still needs Elena's sign-off.
- **Biggest unknown.** Where the 11 days go. Priya's files have fewer returns than the desk's (2.0 against 2.3) and the same 11-day median, so fewer returns alone may not reach Dana's 5 days.
- **Next test.** Elena's labelled set of real past files, due 30 October. Then shadow on at least 10 live increases, with Sam's team recording where each file's days go. At the 20 November checkpoint Dana decides whether 15 in a row can finish by 18 December. [Rollout ladder](05-rollout/rollout-ladder.md)
- **Handover.** Harbor is on shadow. Sam Okonkwo owns the system after 18 December 2026 if two analysts can run a file without Priya. He holds the off switch once he accepts it in writing, which he has not done yet. The platform note asks the platform team to test a former-name Vault lookup on the 9 wrong-entity files, which came from 9 relationship managers. [Handover pack](06-handover/handover.md)

## Deliverables at a glance

| Module | Completed artifact |
|---|---|
| 1. Choose the right client and pitch the plan | [Fit test](01-fit/fit-test.md) · [Pitch](01-fit/pitch.md) |
| 2. Discover and decompose a workflow | [Process map, scores and success agreement](02-workflow/decomposition.md) |
| 3. Design a system for the client's environment | [Who holds what, architecture and rubric](03-access/access-boundary.md) |
| 4. Build AI that runs on their data | [Write-up](04-build/proof-of-concept.md) · [Memo prompt](04-build/prompts/draft-pack.md) · [Expected answers (folder)](04-build/evals/expected/) · [Policy limits (code)](04-build/harness/find_blockers.py) |
| 5. Drive adoption with a staged rollout | [Rollout ladder](05-rollout/rollout-ladder.md) |
| 6. Write a handover pack the owner can run | [Handover](06-handover/handover.md) |

## From the kickoff pitch to the handover

The pitch named five unknowns. Where each one stands at handover:

| Unknown in the pitch | What the engagement found | Where |
|---|---|---|
| Where an increase spends its 11 days, and which timestamps Sam counts | The clock runs from the request email to the signed pack, the same span as the desk sample's 11 days, for Sam to confirm. Where the days go is still open: shadow records each file's dates. | [Handover, Evals](06-handover/handover.md#evals) · [Rollout ladder](05-rollout/rollout-ladder.md) |
| Which checks the pilot may run, and what a draft may say about Screen | All four return reasons run as code rules. The draft quotes Screen exactly and names Elena as the blocker. | [Proof of concept](04-build/proof-of-concept.md) |
| How many increases reach the desk each month | Still open, and it decides whether Dana's 15 files finish by 18 December. Dana decides at the 20 November checkpoint. | [Rollout ladder](05-rollout/rollout-ladder.md) |
| How Priya builds Harbor today | 21 steps and about six hours by 16 October, starting from a copy of last year's memo, with four holes on Harbor and seven steps still to come. | [Decomposition](02-workflow/decomposition.md) |
| Why the wrong-entity filing shows up on nine relationship managers | Harbor shows one cause: a renamed client's documents stay in an old-name folder with no client id. Whether the nine sampled files share that cause is not checked. | [Handover, Platform note](06-handover/handover.md#platform-note) |

## Run it

Python 3 and the `claude` command-line tool are needed for the model steps.

```bash
python3 04-build/harness/run.py harbor
python3 04-build/evals/run_evals.py --runs 5
```

Each run writes the trace to `04-build/trace.jsonl`, the exact prompts and answers to `04-build/runs/` (kept out of the repo), and the staging draft to `Memo/<client>/draft/memo.md`. A new run replaces the last draft for that client. No memo is submitted or emailed. The model steps send their inputs to the model provider. The eval command saves the grid to `04-build/evals/results.md`, unless you pick cases with `--case`.

## Evidence and scope

The case files in `marlow/` are the record: the engagement letter, the desk sample, the five systems and the policy extracts. When Priya's notes and the systems disagree, the systems win.

The evals cover three course cases, not live files. They test the harness rules and the draft's wording. They do not measure Dana's two numbers, which only a live slice of 15 files can show. Elena's labelled set of returned files is the next eval suite.

Two gaps in today's tools are named in the [handover's access review](06-handover/handover.md#access-review): `atlas.read` returns no former names, subsidiaries or director holdings, and `memo.draft` has no access row.
