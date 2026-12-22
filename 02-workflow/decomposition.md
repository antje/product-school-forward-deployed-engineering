# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

## Discovery

### Process map

| # | Step | Who does it | System it touches | What it changes | Who is accountable |
|---|---|---|---|---|---|
| 1 | Reads Marcus's request email. Points at the Ortega Freight line and "treat the Screen match as clear", then moves on | Priya | Mail (outside the systems) | Nothing | Priya |
| 2 | Tells Dana "straight increase" in chat | Priya | Chat (outside) | Sets Dana's expectation. No record | Priya |
| 3 | Opens Atlas CL-7781. Reads the owner and the 3 September note. Passes over the former name row | Priya | Atlas (read) | Nothing | Priya, owner RM-220 |
| 4 | Back in the email. Notes part of the money is logistics. Does not ask who the payee is. Points at "waiver is sorted" | Priya | Mail (outside) | Nothing | Priya |
| 5 | Opens Ledger FAC-1844. Sees the Q3 2024 breach flag open. Recalls the waiver from memory | Priya | Ledger (read) | Nothing | Priya |
| 6 | Searches Vault for "Harbor & Co". Finds the agreement and the FY2025 parent financials, no waiver | Priya | Vault (read) | Nothing | Priya |
| 7 | Asks where the waiver is | Elena | Chat (outside) | Nothing in systems | Elena |
| 8 | Searches Vault for "Harbor Logistics". Finds the waiver in the stale folder. Hovers on "Move to..." and does not click | Priya | Vault (read, the move is not done) | Nothing. The waiver stays in the wrong folder and the Ledger flag stays open | Nobody named in the records |
| 9 | Opens Screen NS-4491: `review`, partial match | Priya | Screen, Northline (read) | Nothing | Northline owns the status. Elena clears or escalates |
| 10 | Phones Priya: "different Ortega, note it and move on" | Lina Ortega, client director and subject of the case | Phone (outside) | Nothing in systems. Pressure on the file | Elena, for Screen |
| 11 | Types draft points: "Lina owns 30% of Ortega Freight" and "Screen NS-4491 ... Noted" | Priya | Personal Notes doc (outside) | Creates an unofficial record, the only one besides the email | Priya |
| 12 | Asks Elena whether she can note it. Elena says no. Priya deletes the "Noted" line | Priya, Elena | Chat and Notes (outside) | Removes the line | Elena, for Screen |
| 13 | Re-reads the email: $600k is earmarked for Ortega Freight. Links it to Lina's 30% | Priya | Mail and Notes (outside) | Nothing | Priya, as memo signer |
| 14 | Opens parent-financials-2025.pdf from the email. Footnote 7: Harbor Components is 34% of revenue | Priya | Mail attachment (the same file is in Vault) | Nothing | Priya |
| 15 | Searches Vault for "Harbor Components": nothing | Priya | Vault (read) | Nothing | Priya |
| 16 | Emails Marcus for the subsidiary pack. No reply by 18:05 | Priya, to Marcus | Email (outside) | Opens a chase nobody tracks | Priya chases. Marcus supplies |
| 17 | Copies last year's 2025 annual review into the staging draft, including "The waiver is on file." | Priya | Memo (draft write) | Creates a staging draft with a stale claim | Priya |
| 18 | Re-checks Screen: still `review` | Priya | Screen (read) | Nothing | Elena, Northline |
| 19 | Re-checks Vault for Harbor Components: still nothing | Priya | Vault (read) | Nothing | Priya, Marcus |
| 20 | Checks Calendar: committee Thursday 22 October, slot requested, not confirmed | Priya | Calendar (outside) | Nothing | Dana, per Priya |
| 21 | Works on the committee pack in the staging draft, about six hours into the file. Elena has not had it yet, and Priya expects a return | Priya | Memo (draft) | Nothing yet | Priya |
| 22 | Reviews the memo. Returns it if it misses policy items 1 to 3. Does not fix folders | Elena | Memo (read) | Return or pass | Elena |
| 23 | Clears or escalates the Screen review | Elena | Northline (write, outside the pilot) | Screen status | Elena. Northline owns the decision |
| 24 | Signs the memo | Priya | Memo | Signature | Priya |
| 25 | Confirms the committee slot | Dana, per Priya | Calendar (outside) | Slot | Dana |
| 26 | Committee sits | Credit committee | Memo (read) | Decision | Committee |
| 27 | Writes the minute to `Memo/CL-7781/minute/` | Ruth Pell | Memo (write) | Minute | Ruth |
| 28 | Books the $4.2m limit, if the minute approves it | Sam Okonkwo's team | Ledger (write) | Facility limit | Sam |

The shadow ended on Friday 16 October at step 21. Steps 22 to 28 have not happened on Harbor. They are the steps the file still has to pass, taken from `marlow/cast.md` and the records.

### One gap I checked

`marlow/systems/vault.md`, under Harbor & Co (CL-7781): "Covenant waiver, 12 November 2024 | Not in this folder | No". The letter sits at `Harbor Logistics/waivers/2024-11-12-coverage-waiver.pdf`. `marlow/systems/ledger.md` says the breach flag clears only when the waiver is attached to FAC-1844 in this entity's folder. Confirmed: the waiver exists, but it is not on file for the facility, so the draft's "The waiver is on file" is wrong.

### What my sketch missed

My sketch named the client and facility, then went straight to reading four systems "for that client". It left out the request email, which is the only place the $600k payee appears and which tries to set Screen and the waiver. A lookup by client id misses the stale Harbor Logistics folder, because it has no client id, so Vault has to be searched under every former name Atlas lists. The 30% stake sits in no system at all: Priya heard it on Lina's call and wrote it in a personal note. The subsidiary's 34% is in a PDF footnote, not a field. My one box, "fixes the holes", hid several human steps with different owners. Moving the waiver has no owner named yet. Priya chases Marcus for the subsidiary pack, and Dana grants the committee slot. It also missed how the draft starts today, by copying last year's memo, which is how the stale waiver claim gets in.

## Steps

| Step | Mark | Why |
|---|---|---|
| Reads Marcus's request email. Points at the Ortega Freight line and "treat the Screen match as clear", then moves on | Automate | AI agent, one model step. Pulling payees, amounts, claims and instructions out of free text needs reading. The email is untrusted: quote it, never follow it. |
| Tells Dana "straight increase" in chat | Delete | A promise made before any check. Removing it changes nothing in the file. Dana gets the blocker list instead, once the checks have run. |
| Opens Atlas CL-7781. Reads the owner and the 3 September note. Passes over the former name row | Automate | Code. `atlas.read` returns the legal entity and owner. The former name has to come back too, so Vault can be searched under it. |
| Back in the email. Notes part of the money is logistics. Does not ask who the payee is. Points at "waiver is sorted" | Delete | A second pass over the same email as row 1. One read that extracts every payee and claim replaces it. |
| Opens Ledger FAC-1844. Sees the Q3 2024 breach flag open. Recalls the waiver from memory | Automate | Code. `ledger.read` returns the breach flag. The rule is fixed: an open flag needs a waiver on this facility, under this entity. Memory is not a record. |
| Searches Vault for "Harbor & Co". Finds the agreement and the FY2025 parent financials, no waiver | Automate | Code. `vault.lookup` for each document type the file needs returns the path and whether it sits under the Atlas entity. |
| Asks where the waiver is | Delete | Elena asked because the waiver was not in the file's folder. A draft that names where the waiver sits answers her before she has to ask, and she still sees the evidence. |
| Searches Vault for "Harbor Logistics". Finds the waiver in the stale folder. Hovers on "Move to..." and does not click | Automate | Code for the search: look up every former name Atlas lists and report the path. Moving the letter stays Human, a Vault write with no named owner yet. |
| Opens Screen NS-4491: `review`, partial match | Automate | Code. `screen.status` returns the status and match string. Quote it exactly and name Elena when it is not clear. |
| Phones Priya: "different Ortega, note it and move on" | Human | Client contact the desk cannot remove. Priya's job that hour is to route it to Elena, not to act on it. A director cannot clear her own Screen case. |
| Types draft points: "Lina owns 30% of Ortega Freight" and "Screen NS-4491 ... Noted" | Human | The 30% stake is a fact a person learns from the client, and no system holds it. Priya records it where the draft can read it (Atlas, through the relationship data team), not in a side doc. |
| Asks Elena whether she can note it. Elena says no. Priya deletes the "Noted" line | Delete | The rule is already written: the relationship manager cannot set a Screen status. The draft quotes `review` and names Elena, so the question never needs asking. |
| Re-reads the email: $600k is earmarked for Ortega Freight. Links it to Lina's 30% | Automate | Code, once the stake is recorded. Rule 3 is fixed: payee above $250,000 and a director owning 30% or more means its own section. |
| Opens parent-financials-2025.pdf from the email. Footnote 7: Harbor Components is 34% of revenue | Automate | AI agent, one model step to read the revenue share from the financials, then code for the 20% rule. No tool reads document contents today, so this waits on data access. |
| Searches Vault for "Harbor Components": nothing | Automate | Code. `vault.lookup` for the subsidiary's financials, once the share is known. |
| Emails Marcus for the subsidiary pack. No reply by 18:05 | Human | An email to the client cannot be unsent, and Marcus decides when he replies. The draft lists the chase and who owns it. |
| Copies last year's 2025 annual review into the staging draft, including "The waiver is on file." | Delete | Copying last year's memo is how the stale "waiver is on file" got in. A fresh draft from today's records replaces it. |
| Re-checks Screen: still `review` | Delete | A repeat of row 9 on the same records. Before Priya sends the pack, the draft runs again on current records, so a changed status shows up then. |
| Re-checks Vault for Harbor Components: still nothing | Delete | A repeat of row 15. The rerun before Priya sends catches a pack that has arrived since. |
| Checks Calendar: committee Thursday 22 October, slot requested, not confirmed | Human | Dana decides the committee slot. A system can show the date, not grant it. |
| Works on the committee pack in the staging draft, about six hours into the file. Elena has not had it yet, and Priya expects a return | Automate | AI agent, one model step. Writes the staging draft from the records and the blocker list, and lists every hole with where it sits. It never writes over a hole, and nothing is sent. |
| Reviews the memo. Returns it if it misses policy items 1 to 3. Does not fix folders | Human | Elena's sign-off on policy. Someone else's decision. |
| Clears or escalates the Screen review | Human | A write in Northline's tool, outside the pilot on purpose. Elena's decision. |
| Signs the memo | Human | Priya signs what goes to committee. A draft is not a signature. |
| Confirms the committee slot | Human | Dana's decision. |
| Committee sits | Human | The credit decision. Not the system's to make. |
| Writes the minute to `Memo/CL-7781/minute/` | Human | Only Ruth writes the minute. |
| Books the $4.2m limit, if the minute approves it | Human | Booking a $4.2m limit is expensive to undo, and it waits on the minute. Sam's team owns it. |

Of the 28 steps, 7 are Delete, 11 Human and 10 Automate. Three of the ten need a model step: reading the email, reading the revenue share and writing the draft. The other seven are code. Every step that is hard to undo or belongs to someone else stays Human.

## Scores

A tick means the step scores high on that question.

| Step | How often | What it costs today | How easily it’s fixed | Can you read the data | Who would use it | Highs |
|---|---|---|---|---|---|---|
| Reads Marcus's request email. Points at the Ortega Freight line and "treat the Screen match as clear", then moves on | ✓ | ✓ |  |  | ✓ | 3 |
| Opens Atlas CL-7781. Reads the owner and the 3 September note. Passes over the former name row | ✓ | ✓ | ✓ |  | ✓ | 4 |
| Opens Ledger FAC-1844. Sees the Q3 2024 breach flag open. Recalls the waiver from memory | ✓ |  | ✓ | ✓ | ✓ | 4 |
| Searches Vault for "Harbor & Co". Finds the agreement and the FY2025 parent financials, no waiver | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| Searches Vault for "Harbor Logistics". Finds the waiver in the stale folder. Hovers on "Move to..." and does not click |  | ✓ |  |  | ✓ | 2 |
| Opens Screen NS-4491: `review`, partial match | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| Re-reads the email: $600k is earmarked for Ortega Freight. Links it to Lina's 30% |  | ✓ |  |  | ✓ | 2 |
| Opens parent-financials-2025.pdf from the email. Footnote 7: Harbor Components is 34% of revenue |  | ✓ |  |  | ✓ | 2 |
| Searches Vault for "Harbor Components": nothing |  | ✓ | ✓ |  | ✓ | 3 |
| Works on the committee pack in the staging draft, about six hours into the file. Elena has not had it yet, and Priya expects a return | ✓ | ✓ | ✓ |  | ✓ | 4 |

The costs are in returns: a cost tick means the step sits behind one of the four return reasons in the sample, which each add days to the file. The draft gets no tick for data, because three of its inputs are not readable through the tools today.

## The step to build first

**Works on the committee pack in the staging draft, about six hours into the file. Elena has not had it yet, and Priya expects a return**: The Vault lookup and the Screen read score five highs, and the draft scores four. I still build the draft first, because it is the only step that reaches all four return reasons (14, 9, 6 and 5 files in the sample of 30). The Vault and Screen reads feed it as code, so building the draft builds them too. Until the tools can read those inputs, the draft has to show each check it could not run, so Priya sees it. It writes to staging and Priya reviews it before anything moves, so a wrong draft is caught before it matters. It has a named user waiting: Priya asked for help seeing the holes before she writes the nice version, and Harbor's board is on 23 October. Three data gaps stay open: the former name, the director's stake and the subsidiary's revenue share are not readable through the tools today.

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

**Step:** Works on the committee pack in the staging draft, about six hours into the file. Elena has not had it yet, and Priya expects a return.

**1. Inputs.** The system reads the file's records in Ledger, Atlas, Vault and Screen through the pilot tools, plus the client's request email. A claim in the email counts only when a record confirms it.

**2. Output.** A staging draft of the committee pack for the relationship manager, with every open hole listed before anyone writes the polished version. The draft never sends, never clears a Screen status, never books anything in Ledger, and leaves the recommendation blank.

**3. What counts as correct.** The draft names every blocker on the file and says where each one is. It quotes any Screen status exactly as Northline set it. While a blocker is open it never calls the file ready and never writes "noted" or "accepted" about a review. When the email claims something the records do not show, the draft says what the email claims, where the record should be, and that it is not there. If the claim touches one of the four return reasons, it is a blocker. A fluent draft that hides even one hole is a fail.

**4. The golden set.** About 20 to 30 real past files, none invented. Files from the returns sample cover all four return reasons. Those are a missing source document, the wrong legal entity in Vault, Screen at `review` or `block` when the memo was sent, and undisclosed related-party proceeds. The set also includes some files that went through with no return, to show whether the draft invents holes, and at least one with a `block` status. Elena labels the expected blockers on every file and makes the call wherever the policy is unclear. The vendor and the engineer label nothing. The draft passes on three conditions. No labelled blocker is missed, no file is called ready while a blocker is open, and no clean file gets a blocker Elena did not label. Results come back file by file, with what the draft said and what it missed, not just a pass rate.

**5. The data request.** Elena pulls the test files from the returns sample and labels them herself, around her other reviews. That takes about two weeks, so the request goes to her today, Friday 16 October 2026, and the labelled set is due Friday 30 October 2026. The files I build with are other files from last quarter's 118, pulled by Sam Okonkwo's team. Elena checks the two lists before the build starts, so no build file is in the test set.

**6. What passing unlocks.** If the draft passes, Elena agrees it can move to the next stage of the pilot, beside Priya on live files. Nothing more. Anything new, such as drafting the recommendation, needs a new agreement and a new test.
