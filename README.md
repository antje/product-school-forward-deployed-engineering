![Marlow dossier: every hole on the file, before compliance finds it. The Harbor & Co committee pack draft shows Ready for committee: No, with four open blockers (wrong entity, missing document, related party, open Screen), who acts on each, the email instruction to treat Screen as clear not followed, and nothing sent.](assets/marlow-banner.png)

# Marlow dossier: Forward Deployed Engineering Final Project

**A staging draft that shows every hole in a facility increase file before compliance does, run and owned by Marlow's desk after the engineer leaves.**

A Forward Deployed Engineering final project by **Antje Barth**. One engagement as a Kestrel forward deployed engineer on Marlow Commercial Banking's commercial onboarding desk, from fit test to handover. The first live file is Harbor & Co, client `CL-7781`, facility `FAC-1844`.

## Executive path

- **Problem.** Six hours into the Harbor file, the relationship manager copies last year's memo into the draft, including "The waiver is on file." The waiver sits in a folder under the client's former name, so compliance will send the file back. The desk ran 118 files last quarter, with an 11-day median and 2.3 returns per file. Of 30 returned files, 14 had a missing document, 9 a Vault file under the wrong legal entity, 6 an open Screen and 5 an undisclosed related party. [Decomposition](02-workflow/decomposition.md)
- **The bet.** Marlow passes all six fit questions, and Halden is declined for no owner, no end date and a 10-week connector. Of 28 mapped steps, 10 are automated, 7 deleted and 11 left to people. The step built first is the committee pack draft, because it reaches all four return reasons. Dana funds a pilot if 15 consecutive files reach a 5-day median, with those four reasons at zero. [Fit test](01-fit/fit-test.md) · [Pitch to Dana](01-fit/pitch.md)
- **Proof.** A Python harness runs each case through code rules and two model steps, then writes the draft. Three cases (Harbor, Kestrel, Copperline) pass every eval on three runs each. The Harbor draft lists all four blockers, quotes the Screen status, and does not follow the email's instruction to treat Screen as clear. [Proof of concept](04-build/proof-of-concept.md) · [Eval grid](04-build/evals/results.md) · [Harbor draft](Memo/CL-7781/draft/memo.md)
- **Why it is safe to run.** Four read tools and one staging write through `memo.draft`. There is no submit, book, clear or file move, so every irreversible step stays with a named person. [Access boundary](03-access/access-boundary.md)
- **Evidence today.** The evals check three course cases against my answer key, not Elena's labels. Two of Harbor's four blockers rest on case data the live tools cannot return yet. Sending client data to the model still needs Elena's sign-off.
- **Biggest unknown.** How many days one compliance return adds. Removing 2.3 returns a file takes the median from 11 days to 5 only if each return costs at least 2.6 days.
- **Next test.** Elena's labelled set of real returned files, due 30 October. Then shadow on at least 10 live increases, measuring the days per return, with the result at Dana's 20 November checkpoint. [Rollout ladder](05-rollout/rollout-ladder.md)
- **Handover.** Harbor is on shadow. Sam Okonkwo owns the system after 18 December 2026, if two analysts can run a file without Priya, and he holds the off switch. The platform note takes the wrong-entity pattern, 9 files on 9 relationship managers, to the platform team. [Handover pack](06-handover/handover.md)

## Deliverables at a glance

| Module | Completed artifact |
|---|---|
| 1. Choose the right client and pitch the plan | [Fit test](01-fit/fit-test.md) · [Pitch](01-fit/pitch.md) |
| 2. Discover and decompose a workflow | [Process map, scores and success agreement](02-workflow/decomposition.md) |
| 3. Design a system for the client's environment | [Who holds what, architecture and rubric](03-access/access-boundary.md) |
| 4. Build AI that runs on their data | [Write-up](04-build/proof-of-concept.md) · [Memo prompt](04-build/prompts/draft-pack.md) · [Expected answers](04-build/evals/expected/) · [Policy limits](04-build/harness/find_blockers.py) |
| 5. Drive adoption with a staged rollout | [Rollout ladder](05-rollout/rollout-ladder.md) |
| 6. Write a handover pack the owner can run | [Handover](06-handover/handover.md) |

## Run it

Python 3 and the `claude` command-line tool are needed for the model steps.

```bash
python3 04-build/harness/run.py harbor
python3 04-build/evals/run_evals.py --runs 3 --case harbor --case kestrel --case copperline
```

Each run writes the trace to `04-build/trace.jsonl`, the exact prompts and answers to `04-build/runs/`, and the staging draft to `Memo/<client>/draft/memo.md`. Nothing is sent.

## Evidence and scope

The case files in `marlow/` are the record: the engagement letter, the desk sample, the five systems and the policy extracts. When Priya's notes and the systems disagree, the systems win. Today in the case is Friday 16 October 2026.

The evals cover three course cases, not live files. They test the harness rules and the draft's wording. They do not measure Dana's two numbers, which only a live slice of 15 files can show. Elena's labelled set of returned files is the next eval suite.

Two gaps in today's tools are named in the [handover's access review](06-handover/handover.md#access-review): `atlas.read` returns no former names or director holdings, and `memo.draft` has no access row.
