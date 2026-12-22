# Rollout rung

> Module 5 · Drive adoption with a staged rollout
> Harbor today. The rungs change who uses the draft. They do not add a tool.

## Today

- Rung (shadow, assisted, or supervised): Shadow.
- Evidence: The draft has run only in staging. The harness in `04-build/` ran three course cases, Harbor, Kestrel and Copperline, and each passed on five runs. That is a test, not use, and the checks also pass drafts with a wrong figure or no blocker section (`04-build/proof-of-concept.md`). Priya has not pasted anything from a draft into a committee pack. Elena has not compared any draft's blockers with her returns: her labelled set of returned files was requested on 16 October and is due 30 October. Dana's slice of 15 consecutive files has not started. The desk is still at the baseline in the sample: 11-day median and 2.3 returns per file.

## Gate to the next rung

- Next rung: Assisted.
- Gate: Two parts, both marked by Elena.
  - Her labelled set: 20 to 30 real returned files, plus files that went through with no return, plus one Screen block file. On that set the draft misses no blocker she labelled, calls no file ready while a blocker is open, and adds no blocker to a clean file. One miss on any of the four return reasons keeps Harbor on shadow.
  - Live shadow files: each draft is saved before Priya changes anything. For every pilot file Elena returns, each reason she returns it for was already listed in that saved draft. She also marks any blocker the draft invented. This part counts only after Elena has reviewed at least 10 live facility increase files with the draft beside Priya, whether she returns them or not. Ten is a review point I chose, not a measured floor. If those files bring few returns, Elena writes down which of the four checks still has no live miss to compare, and she decides whether that is enough.
  - Elena confirms both. I do not, and Priya's sense that the draft is faster does not count.
  - Before the first live shadow file: Elena signs off what may be sent to the outside model (`03-access/access-boundary.md`, Egress).
- What shadow also measures: where the 11 days go. For each live file, Sam's team records the request, each submission to Elena, each return, each resubmission and the signed pack. That splits each file's days into time waiting on compliance and time waiting on the client or anyone else, with overlapping waits counted once. The sample already warns against assuming fewer returns means a shorter cycle. Priya's files average 2.0 returns against the desk's 2.3, with the same 11-day median (`marlow/desk-sample.md`). Shadow shows how much of the 6-day gap to Dana's target sits in compliance waits before anyone promises the 5.
- Dates against the engagement:
  - 30 October: Elena's labelled set is due, and the draft is scored on it.
  - 20 November, Dana's checkpoint: the labelled-set result, the shadow files so far, and the days per return measured on them.
  - 18 December, handover: Harbor is on shadow or assisted, whichever Elena's mark supports.
- Dana's 15 files: my pitch aimed for 15 in a row before 18 December. That no longer fits. The 15 are Dana's funding test, separate from the ten-file gate to assisted, and they start only once that gate opens. The labelled set lands on 30 October. Ten shadow files plus 15 in a row is 25 eligible increases in the seven weeks to handover, about 3.6 a week. Nobody knows yet how many of the desk's 40 files a month are increases. So at the 20 November checkpoint Dana decides, with the increases so far, Elena's results and the earliest date 15 in a row could finish. The count starts at the next eligible increase once the gate opens, with no file skipped. The test is direct: sort the 15 cycle times, and the eighth must be 5 days or under, with zero returns for the four reasons. On 18 December I report both numbers, or how many files are still missing. Fewer than 15 leaves the funding decision open, and Sam counts the rest only if he has accepted ownership.
- Still refused:
  - Tools: `memo.submit`, `screen.clear` and `ledger.book` stay off. The draft never moves or refiles a Vault document. The service account reads through the four read tools and writes only the staging draft through `memo.draft`.
  - People: Priya still signs and sends. Elena still clears or escalates Screen in Northline. Sam's team still books after the minute. The recommendation stays blank for Priya.
  - Scope: facility increases only, on the clients granted in `04-build/access.md`. No other file type, and no automatic send to committee. Supervised waits on Dana's 15 files.

## Incident path

Sam Okonkwo runs the onboarding desk today, so stopping a tool on his desk is already his call. Ownership of the system waits on the handover conditions. The off switch does not. I do not hold the switch, because I leave on 18 December and the switch has to stay with the desk. Sam accepts the switch in writing before the first live shadow file. He has not accepted it yet.

| When | Who | Does |
|---|---|---|
| The draft is wrong | Sam Okonkwo, onboarding operations lead | Turns the draft off the same day. He stops the harness on the desk machine and turns off the staging write, then checks the trace shows no new `memo.draft`. The same day he asks each holder in `04-build/access.md` to suspend their own grant: himself for Ledger, the relationship data team for Atlas, Elena for Screen and Priya for Vault. Each signs and dates the change, and the refused reads show in the trace. The model gets no vote, and he does not wait for a fix first. |
| That hour | Priya Shah, relationship manager | Returns to the manual file. She works the file from the systems herself, as before the pilot: Ledger, Atlas, Vault and Screen, with her own checklist. Any pack that already used draft text, she rechecks against those records before it goes anywhere. |
| A wrong figure left the building | Sam Okonkwo | Tells Dana Ruiz, the sponsor, that day. Dana is told only then, not for a draft that stayed inside the desk. |
| The miss was a policy hole | Elena Voss, compliance | Sees the file the same day. |

No row in this path waits on the draft to stop itself. A person acts in each one. One gap stays open: the course adapter checks the access table before each read but not before `memo.draft`, so suspended grants alone do not stop a write. Until Marlow can turn off the staging write by itself, the draft does not run on a live file.
