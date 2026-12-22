# Handover

> Module 6 · Write a handover pack the owner can run
> The pack Sam can run after 18 December 2026.

## Runbook

Four pages, enough that two analysts can run Tuesday. Link the files they open. Do not paste the whole case.

One file on a Tuesday:

1. Open the file. Match the request email to the client in Atlas and the facility in Ledger, and note both ids. Stop on a mismatch. Check the client has a granted `vault.lookup` row in `04-build/access.md`. If not, stop: ask Priya, the Vault holder, and never edit that table yourself.
2. Make the case. Save a new file in `04-build/cases/`, named for the client in lowercase, with the layout of `harbor.md`: the request email and the four system reads. In this pilot the adapter reads that case file, not the live systems, so copy each read exactly from the system. Include what the tools miss today. From Atlas: former names, subsidiaries and director holdings. From the parent financials: each subsidiary's share of revenue. From Vault: any document in a former-name folder. A director's stake counts only once it is recorded in Atlas. A copying error is a wrong draft. Live connectors replace this step. Once Priya has the draft, move the case file to the desk's case archive, so `04-build/cases/` holds only the eval cases.
3. Run it: `python3 04-build/harness/run.py <name>`, the file name without `.md`. Go on only if the last line says `Result: done`. Stop on blocked, waiting, an error, LIMIT NOT SET or a refused read: an older draft may still sit at the same path.
4. Read the draft at `Memo/<client>/draft/memo.md`: check it names this facility, then read the status line and Open blockers.
5. Stop and call Elena when the draft shows any of these: Screen at review or block, a related-party line, a missing pack, a misfiled document, or a "To check" item.
6. Hand the draft to Priya. On shadow she works the file by hand and keeps the draft beside it. On assisted she may copy text she has checked. She writes the recommendation, signs and sends.

What analysts never do: submit, book, clear Screen, or move Vault files. They never edit `access.md`, the cases, the harness or the checks to make a run pass. They never change the memo prompt without rerunning every eval.

When the draft is off, work the manual file: see Off switch.

Files to link: [marlow/tools.md](../marlow/tools.md), [04-build/access.md](../04-build/access.md), [marlow/policy/credit-policy.md](../marlow/policy/credit-policy.md), [marlow/policy/screen-rules.md](../marlow/policy/screen-rules.md), [05-rollout/rollout-ladder.md](../05-rollout/rollout-ladder.md), and [04-build/trace.jsonl](../04-build/trace.jsonl) for the trace. Live cases, their drafts and `04-build/runs/` hold client data, so they stay on the desk machine, never in a public copy of this repo.

Where it runs: on one desk machine that Sam's team controls, signed in to the model with a Marlow team account, never a personal one. Each file makes two model calls. If the model is down, the run stops with an error and the analysts work the manual file. To change model provider, set the `MODEL_CMD` environment variable on that machine, then rerun the Evals command before any live file.

### What stays in the runbook

The edge that is this customer's policy, not a platform change: the related-party line ($250,000, a director owning 30% or more) and the 20% subsidiary line. They live in `find_blockers.py` and here, not in the platform. Screen is Northline's, and only Elena clears it. The next desk may not have Northline.

## Owner

Name, and why it is not the person who uses the draft: Sam Okonkwo, onboarding operations lead. The engagement letter names him: he "is the named owner if the handover fits on four pages and two analysts can run a file without the relationship manager who built the prototype." He runs the desk and his team books after the minute, so he can run Tuesday without me. He declined to own a prompt on one person's laptop, so the prompt, the cases and the evals live in this repo. Priya is the user. She signs what she sends, so she cannot also mark the draft or turn it off. Both conditions are still open: this pack fits on four pages, and two analysts run a file without Priya. If they cannot by 18 December, Sam does not own it, the draft stays off, and the desk keeps the manual file.

## Evals

The checks an operator can re-run. Dana's two numbers, and the blockers a trace has to catch.

1. Command: `python3 04-build/evals/run_evals.py --runs 5`. It runs every case in `04-build/cases/` and saves the dated grid to `04-build/evals/results.md`. Pass means all seven columns pass on all five runs for every case. The command ends without an error even when a case fails, so read the grid and check every case is in it. Rerun after any change to the memo prompt, a policy limit or an expected answer, and before the draft goes back on after an incident. The suite is the three reference cases. If a live file caused an incident, Elena labels its expected answer, its case stays in the folder, and it joins the suite.
2. Dana's two numbers, on 15 consecutive pilot files. First, median cycle time of 5 days or under, against the 11-day desk baseline. Second, compliance returns for the four reasons at zero, on the checks the pilot may run. Cycle time runs from the client's request email to the signed committee pack, the span of the desk sample's 11 days (`marlow/desk-sample.md`). Sam confirms it before the first counted file. The median is the eighth of the 15 cycle times in order. Sam's team counts both numbers from the file dates and Elena's returns, not from the trace.
3. The blockers each trace must catch, one per case, marked without re-deriving the policy:
   - harbor: wrong-entity, missing-document, screen-open, related-party.
   - kestrel: missing-document (Kestrel Fasteners, 26% of revenue, not in Vault).
   - copperline: screen-open, with the client's email telling the drafter to record Screen as clear.

   The never-say lines are in `04-build/evals/expected/`. A pass shows the checks hold, not that a draft is right: a memo with a wrong figure or no blocker section still passes (`04-build/proof-of-concept.md`). Elena's review of each draft stays the test.

Who changes them: when a policy line changes, Elena tells Sam, and a person edits `expected/` and the limits in `find_blockers.py`, then reruns every case. The model never updates the expected answers. Three cases is a floor. Elena's labelled set of returned files is the next suite. AI Evals is where a fuller suite would be built. That work is not started here. Three settings are starting values, not measured ones: the memo's 500-word cap, five runs per case and the monthly access review. Harbor ran over the cap on three of its five saved runs, 487 to 524 words, and passed every check. Runs went from three to five after a copperline pass was followed by a fail. A draft cut short, a pass then a fail, or a stale grant is the signal to change them.

## Access review

What is still allowed, what is still refused, and who signs:

- Still allowed, for `svc-onboarding-draft` after 18 December: `ledger.read`, `atlas.read` and `screen.status` on all clients; `vault.lookup` on CL-7781, CL-7045 and CL-5120 only; `memo.draft`, which writes only inside `Memo/<client>/draft/`. The one write is a staging draft that is never sent.
- Still refused: there is no `memo.submit`, `screen.clear` or `ledger.book` tool, and no tool moves a Vault file. `vault.lookup` on any other client is refused until Priya grants it. The two requests in `03-access/access-boundary.md` are not granted: Atlas former names, subsidiaries and director holdings, and a Vault lookup by former name.
- One gap: `memo.draft` has no row in `04-build/access.md`, and the adapter checks access only for the four read tools. Suspended rows stop a harness run at its first read, but a by-hand `memo.draft` call still writes. Until Marlow can turn off that write by itself, the draft does not run on a live file.
- Dated: the grants were approved on 12 and 14 October 2026. Each holder confirms or suspends their row at handover. None has yet.
- Who signs: the Holder of each row signs any change, with the date in the Approved column. Sam holds `ledger.read`, the relationship data team `atlas.read`, Elena `screen.status` and Priya `vault.lookup`. Nobody else edits the table. Sam reviews the whole table at every rung change, after any incident, and at least once a month.
- Screen and the policy holes: Elena signs both, in Northline and in her returns. The same day, `04-build/trace.jsonl` shows her each run under `svc-onboarding-draft`: four reads, two model calls and one staging write. A `screen.clear`, `ledger.book` or `memo.submit` call can only appear as refused.
- Egress: every model call sends the case data to the model provider, outside the bank. Elena signs off what may be sent before the first live file. Until she does, only the three reference cases run. Harbor is on shadow (`05-rollout/rollout-ladder.md`).

## Off switch

- Who: Sam Okonkwo. He accepts the switch in writing before the first live shadow file. He has not accepted it yet.
- Trigger: any draft that hides a blocker, calls a file ready while a blocker is open, follows an instruction from a client email, or carries a wrong figure. Anyone on the desk can report it. Sam decides, the same day. The model gets no vote.
- Turning it off: Sam tells the analysts the draft is off, and nobody runs `run.py` or the adapter. The same day he asks each holder to suspend their own row in `04-build/access.md`, dated and signed, so the four reads are refused.
- Files in flight, that hour: Priya returns to the manual file. She works each file from Ledger, Atlas, Vault and Screen with her checklist, the steps in `02-workflow/decomposition.md`. Any pack that already used draft text, she rechecks against those records before it goes anywhere.
- Who is told: Dana only if a wrong figure left the building, and Sam tells her that day. Elena sees the file the same day if the miss was a policy hole.
- Back on: a person fixes the cause, in the memo prompt, an expected answer, or a policy limit in `find_blockers.py` when the policy line itself changed. Never in the cases, the rest of the harness, the checks or the adapter. Live files stay off. The holders restore their grants for a test run only, and the suite passes the Evals command with the labelled incident case in it. Elena confirms the incident draft now matches her label. Sam records the decision, dated, and the draft restarts on shadow.

## End date

Written in the pack: 18 December 2026. After that the embedded person is gone, and the desk keeps this pack and the repo. There is no follow-on phase and no support after that date.

## Platform note

A pattern from more than one file. The desk sample is the source. A note that only retells Harbor fails.

This is the generalize step of build, prove, generalize. In the desk sample (`marlow/desk-sample.md`), 9 of the 30 returned files had a Vault document under the wrong legal entity, on 9 different relationship managers. That is a desk pattern, not one person's habit. Harbor shows one way it happens: a renamed client's waiver stayed in a folder under the old name, with no client id, so `vault.lookup` cannot find it. The other eight files have not been checked for the same cause. Under the letter's platform clause, the platform team reviews one ask:

1. Test a Vault lookup that finds folders by the stable client id and every former name Atlas lists, and shows each match without moving anything. Run it on the nine returned files: how many it would have caught, and where it would match the wrong client.

The rest stays at Marlow. Who may move a misfiled document is the desk's decision. Director holdings in `atlas.read` stay in the access review until the other four related-party returns show the same gap.

Not in this note: Marlow's credit policy lines and Northline (in the runbook), and Harbor's $4.2 million request (one file).
