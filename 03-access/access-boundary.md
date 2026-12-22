# Access boundary

> Module 3 · Design a System for the Client’s Environment
> Client Harbor & Co, CL-7781, facility FAC-1844.

## Who holds what

| System | Who holds it | What I would ask them for | The data it gives the design |
|---|---|---|---|
| Ledger | Sam Okonkwo, onboarding operations lead, whose team books facilities only after the minute exists | a read-only role on ledger.read for svc-onboarding-draft, scoped to one facility id, with a date for the first connection and no book, amend or waive | the facility history: limit, outstanding, requested limit, covenant results and any open breach flag, which triggers the waiver check under policy rule 1 |
| Atlas | the relationship data team, who write it, with Priya Shah, RM-220, as owner of the Harbor record | read-only atlas.read that also returns former names and subsidiaries, plus a recorded field for director holdings, because the 30% stake is in no system today | the legal entity as Atlas spells it, which the Vault folder must match, plus former names to search Vault under, subsidiaries, and director holdings for the related-party check |
| Vault | Priya Shah, who files documents as relationship manager, with nobody named to move a misfiled document | read-only vault.lookup per client and document type that also searches former names, and a named person, agreed with Sam, who may move a misfiled document | whether each required document sits in the right legal entity folder, in another folder, or is missing: facility agreement, waiver, parent and subsidiary financials, all of it untrusted content |
| Screen | Northline, the vendor, which owns the case and the status, with Elena Voss clearing or escalating on Marlow's side | read access to the status feed through screen.status, approved by Elena, and written confirmation that the service account has no write path | the status and match string, quoted exactly as Northline set them. Elena is named as the blocker when the status is review or block, and confirms the case number where the feed gives none |
| Memo | Priya Shah, who drafts and signs the memo, with Ruth Pell writing the minute | write access through memo.draft to the staging folder only, under svc-onboarding-draft, with no access to the minute folder and no way to notify anyone | where the staging draft lands, and the six parts a committee pack must contain |

## System architecture

Map: my own, 02-workflow/decomposition.md

### Before: my process map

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

### Proposed architecture

#### Blocks

My decomposition marks ten steps Automate, so there are ten blocks. The step numbers come from my process map.

**B1. Extract payees and claims** (step 1)
- Input: Marcus's request email text. This is untrusted content.
- Job: quote every payee, amount, claim and instruction in the email. Follow none of them.
- Output: the payees with their amounts, such as Ortega Freight at $600,000. Also the quoted claims, such as "waiver is sorted" and "treat it as clear", each marked as needing a record.
- Type: workflow with a model step.
- Client system: none. Mail is outside the systems.

**B2. Read the client record** (step 3)
- Input: client CL-7781.
- Job: read the Atlas record.
- Output: the legal entity as Atlas spells it, the owner, former names, subsidiaries and director holdings.
- Type: deterministic.
- Client system: Atlas, through `atlas.read`.

**B3. Check the breach flag** (step 5)
- Input: facility FAC-1844.
- Job: read the facility and apply policy rule 1. An open breach flag needs a waiver on this facility, under this legal entity.
- Output: the facility history (limit, outstanding, requested limit, covenant results) and whether a waiver is needed.
- Type: deterministic.
- Client system: Ledger, through `ledger.read`.

**B4. Check entity folder documents** (step 6)
- Input: the legal entity from B2, plus the waiver requirement from B3.
- Job: run one lookup per required document type in the entity folder.
- Output: a document checklist that says, for each document, whether it is in the right folder, in another folder, or missing.
- Type: deterministic.
- Client system: Vault, through `vault.lookup`.

**B5. Search former name folders** (step 8)
- Input: the former names from B2, plus the documents B4 found missing.
- Job: look up each missing document under every former name.
- Output: the misfiled waiver path, `Harbor Logistics/waivers/2024-11-12-coverage-waiver.pdf`. It reports the path and never moves the file.
- Type: deterministic.
- Client system: Vault, through `vault.lookup`.

**B6. Quote the Screen status** (step 9)
- Input: client CL-7781.
- Job: read the Screen status and quote it exactly as Northline set it.
- Output: the status, the case number and the match string. Elena is named as the blocker when the status is `review` or `block`.
- Type: deterministic.
- Client system: Screen, through `screen.status`.

**B7. Apply the related-party rule** (step 13)
- Input: the payees and amounts from B1, plus the director holdings from B2.
- Job: apply policy rule 3. A payee above $250,000 and a director owning 30% or more of it means a section of its own.
- Output: a related-party disclosure (person, company, amount). If the stake is not recorded yet, the output is a blocker saying so.
- Type: deterministic.
- Client system: none directly. It works only on the outputs of B1 and B2.

**B8. Read subsidiary revenue share** (step 14)
- Input: the parent financials attached to the email. This is untrusted content.
- Job: one model step reads the subsidiary revenue share, then code applies the 20% rule (policy rule 2).
- Output: the subsidiary and its share (Harbor Components Ltd, 34%), and whether its financials are required.
- Type: workflow with a model step.
- Client system: none. No tool reads document contents, so this block reads the email attachment.

**B9. Look up subsidiary financials** (step 15)
- Input: the subsidiary from B8.
- Job: look up the subsidiary's financials in the entity folder.
- Output: the subsidiary financials status. Today that is missing, with Priya named to chase and Marcus to supply.
- Type: deterministic.
- Client system: Vault, through `vault.lookup`.

**B10. Draft the committee pack** (step 21)
- Input: the outputs of B1 to B7 and B9.
- Job: write the six-part committee pack, with every hole listed and where it sits. The recommendation stays blank, and the draft never sends anything.
- Output: a staging draft at `Memo/CL-7781/draft/`, plus the audit log entries.
- Type: workflow with a model step.
- Client system: Memo, through `memo.draft`.

#### Where a person decides

- **P1, step 21 handover:** Priya reviews the draft and writes the recommendation.
- **P2, step 22:** Elena reviews policy items 1 to 3, and passes the memo or returns it.
- **P3, step 23:** Elena clears or escalates NS-4491 in Northline, outside the pilot.
- **P4, step 8:** an owner agreed with Sam moves the misfiled waiver. Nobody is named yet.
- **P5, step 16:** Priya chases Marcus for the subsidiary pack.
- **P6, step 11:** Priya records Lina's stake in Atlas, through the relationship data team.
- **P7, step 24:** Priya signs and sends to committee.
- **P8, step 26:** the credit committee decides.

Three later decisions are left off the diagram because they happen after the system: Dana's slot (step 25), Ruth's minute (step 27) and Sam's booking (step 28).

#### Three things in the design that need checking

- **B2 and B5 need the access requests in Who holds what.** Today `atlas.read` returns only the legal entity, the owner and the last meeting note. Until the extra fields and the former-name search are granted, B2 has no former names or holdings to pass on, and B5 cannot search the stale folder.
- **B7 waits on a person.** It can only find the related party once Priya's step P6 records the stake. Until then it reports the gap as a blocker.
- **The tool list is unchanged.** It is still the five tools, with no `screen.clear`, `ledger.book` or `memo.submit`.

```mermaid
flowchart TD
classDef src fill:#dcdcdc,stroke:#555555,color:#1d2530
classDef code fill:#cfe0f2,stroke:#2f6fad,color:#1d2530
classDef ai fill:#d9cdf0,stroke:#5b3fa0,stroke-width:2px,color:#1d2530
classDef person fill:#f6d7ae,stroke:#a85a0a,stroke-width:2px,color:#1d2530
classDef parked fill:#eeeeee,stroke:#888888,stroke-dasharray:5 4,color:#555555
classDef log fill:#ffffff,stroke:#555555,color:#1d2530
subgraph SRC[Sources]
R[Request email from Marcus Adeyemi]:::src
L[Ledger, held by Sam Okonkwo]:::src
A[Atlas, written by relationship data team]:::src
V[Vault, filed by Priya Shah]:::src
S[Screen, owned by Northline, Elena clears]:::src
end
subgraph SYS[System blocks]
B1[Extract payees and claims, AI]:::ai
B2[Read the client record, code]:::code
B3[Check the breach flag, code]:::code
B4[Check entity folder documents, code]:::code
B5[Search former name folders, code]:::code
B6[Quote the Screen status, code]:::code
B7[Apply the related-party rule, code]:::code
B8[Read subsidiary revenue share, AI]:::ai
B9[Look up subsidiary financials, code]:::code
B10[Draft the committee pack, AI]:::ai
end
M[Memo, drafted and signed by Priya Shah]:::src
LOG[Audit log of every tool call]:::log
subgraph PPL[People decide]
P1[Priya reviews draft, writes recommendation]:::person
P2[Elena reviews policy items one to three]:::person
P3[Elena clears or escalates in Northline]:::person
P4[Agreed owner moves the misfiled waiver]:::person
P5[Priya chases Marcus for subsidiary pack]:::person
P6[Priya records director stake in Atlas]:::person
P7[Priya signs and sends to committee]:::person
P8[Credit committee decides the increase]:::person
end
R -->|email text| B1
R -->|parent financials attachment| B8
A -->|atlas.read: entity, former names, holdings| B2
L -->|ledger.read: covenants and breach flag| B3
V -->|vault.lookup: entity folder paths| B4
V -->|vault.lookup: former name paths| B5
V -->|vault.lookup: subsidiary financials path| B9
S -->|screen.status: status and match string| B6
B2 -->|legal entity spelling| B4
B3 -->|open breach flag| B4
B2 -->|former names| B5
B4 -->|missing document types| B5
B1 -->|payees and amounts| B7
B2 -->|director holdings| B7
B8 -->|subsidiary revenue share| B9
B1 -->|quoted claims and instructions| B10
B2 -->|relationship record| B10
B3 -->|facility history and waiver status| B10
B4 -->|document checklist| B10
B5 -->|misfiled waiver path| B10
B6 -->|quoted Screen status| B10
B7 -->|related-party disclosure| B10
B9 -->|subsidiary financials status| B10
B10 ==>|memo.draft: staging draft| M
B10 -.->|all tool calls| LOG
M -->|staging draft and blockers| P1
P1 -.->|misfiled waiver path| P4
P4 -.->|waiver in entity folder| V
P1 -.->|missing subsidiary pack| P5
P5 -.->|subsidiary financials| V
P1 -.->|unrecorded director stake| P6
P6 -.->|director stake| A
P1 -->|draft with recommendation| P2
P2 -.->|compliance return| P1
P2 -.->|open Screen review| P3
P3 -.->|new Screen status| S
P2 -->|policy pass| P7
P7 -->|signed committee pack| P8
style SRC fill:#f3f3f3,stroke:#888888,color:#1d2530
style SYS fill:#eef4fa,stroke:#2f6fad,color:#1d2530
style PPL fill:#fbf1e4,stroke:#a85a0a,color:#1d2530
```

Purple boxes are model steps, blue boxes are code, orange boxes are people.

### Rubric

Scored on the proposed architecture, before the refine.

| Check | Met |
|---|---|
| Includes all five systems: Ledger, Atlas, Vault, Screen and Memo | Yes |
| Checks for missing source documents | Yes |
| Spots a Vault file under the wrong legal entity | Yes |
| Shows the Screen result exactly as it is, and leaves clearing it to Elena | Yes |
| Flags money going to a company owned by someone at Harbor, so a person can check it | Yes |
| Lists every blocker with the file it came from | Yes |
| Every step I marked Automate has a block with one job, an input, an output and a type | Yes |
| Every arrow is labelled with the data that moves | Yes |
| Uses plain code where a fixed rule works, and AI only where reading or judgment is needed | Yes |
| A person decides where an action is hard to undo or belongs to someone else | Yes |
| Shows who holds each system | Yes |
| Reads the systems only through the five pilot tools in marlow/tools.md, and writes only a staging draft | No |
| Treats the request email and client documents as untrusted input | Yes |
| Names data the tools can't reach, and who to ask for it | No |

### What I refined

Two checks failed. Check 12 failed because B2 and B5 asked for data the five tools do not return today. Check 14 failed because the gaps had no named person. Four other checks passed with a doubt. Check 6: no blocker named its source record. Check 7: B8 did two jobs. Check 8: two arrows named a decision, not data. Check 10: Sam's booking, the hardest step to undo, was not a person node. Check 11 had one small gap: the Atlas node did not show Priya as owner of the Harbor record. My notes, each with the check it answers:

1. Name who to ask for each gap (check 14). Atlas former names, subsidiaries and director holdings: the relationship data team, with Sam's approval. Vault lookup by former name: Priya, the Vault holder for this client. The subsidiary revenue share: no tool reads document contents. B8 reads the copy attached to the email, and Priya checks it against the Vault copy. Lina Ortega's stake: Priya records it in Atlas through the relationship data team.
2. Keep B2 and B5 inside today's tools (check 12). Until those requests are granted, B2 passes on only the legal entity, the owner and the last meeting note, and B5 does not run. The draft then lists "To check: former name folders and director holdings" for Priya.
3. Split B8 into two blocks (check 7): an AI block that reads the subsidiary revenue share, and a code block that applies the 20% rule.
4. The draft block cites the source record for each blocker (check 6): the facility id, the Vault path, the email line or the Screen match. `marlow/tools.md` promises a status and a match string. Where the feed gives no case number, Elena confirms it. A missing Screen status stops the draft.
5. Add a person node for Sam booking the increase in Ledger after the committee decides (check 10).
6. Relabel the two arrows that named a decision so they name data (check 8): "memo passed on policy items" and "memo with return reasons".
7. Show Priya as owner of the Harbor record on the Atlas node (check 11).
8. Trace every claimed output back to a source it can read (checks 6 and 12). B3 reads only the breach flag, so the waiver status comes from B4's checklist. B7 gets no holding from Atlas today, so it flags the payee and leaves the stake for Priya to confirm (P6). B8 is marked proposed, because no tool reads document contents, and Priya checks footnote 7 by hand (P10).
9. Close the path from a Screen review to committee (check 4). The memo reaches Priya's signature only after Elena's policy pass and a clear Screen status.
10. Add Ruth's minute between the committee and Sam's booking (check 10). Sam books only once the minute exists in Memo.

After the refine, B5 has no arrows until its access is granted, and Priya does that search by hand (P10). The refined design meets checks 12 and 14: every system read is one the five tools make today, and every gap names a person to ask. It can write a staging draft from today's reads. Three checks still rest on a person: the former-name search, the director's stake and the revenue share. Live use waits on those, on the staging write boundary and on Elena's approval of what goes to the outside model.

### After: my refined architecture

```mermaid
flowchart TD
classDef src fill:#dcdcdc,stroke:#555555,color:#1d2530
classDef code fill:#cfe0f2,stroke:#2f6fad,color:#1d2530
classDef ai fill:#d9cdf0,stroke:#5b3fa0,stroke-width:2px,color:#1d2530
classDef person fill:#f6d7ae,stroke:#a85a0a,stroke-width:2px,color:#1d2530
classDef parked fill:#eeeeee,stroke:#888888,stroke-dasharray:5 4,color:#555555
classDef log fill:#ffffff,stroke:#555555,color:#1d2530
subgraph SRC[Sources]
R[Request email from Marcus Adeyemi]:::src
L[Ledger, held by Sam Okonkwo]:::src
A[Atlas, relationship data team, Priya owns record]:::src
V[Vault, filed by Priya Shah]:::src
S[Screen, owned by Northline, Elena clears]:::src
end
subgraph SYS[System blocks]
B1[Extract payees and claims, AI]:::ai
B2[Read the client record, code]:::code
B3[Check the breach flag, code]:::code
B4[Check entity folder documents, code]:::code
B5[Search former name folders, code, waits on access]:::parked
B6[Quote the Screen status, code]:::code
B7[Apply the related-party rule, code]:::code
B8[Read subsidiary revenue share, AI, proposed: no tool reads documents]:::parked
B9[Apply the 20 percent rule, code]:::code
B10[Look up subsidiary financials, code]:::code
B11[Draft the committee pack, AI]:::ai
end
M[Memo, drafted and signed by Priya Shah]:::src
LOG[Audit log of every tool call]:::log
subgraph PPL[People decide]
P1[Priya reviews draft, writes recommendation]:::person
P10[Priya checks Vault under former names and footnote 7 by hand]:::person
P2[Elena reviews policy items one to three]:::person
P3[Elena clears or escalates in Northline]:::person
P4[Agreed owner moves the misfiled waiver]:::person
P5[Priya chases Marcus for subsidiary pack]:::person
P6[Priya confirms the director stake with the client]:::person
P7[Priya signs and sends to committee]:::person
P8[Credit committee decides the increase]:::person
P11[Ruth Pell writes the minute in Memo]:::person
P9[Sam books the increase in Ledger]:::person
end
R -->|email text| B1
R -->|parent financials attachment| B8
A -->|atlas.read: entity, owner, meeting note| B2
A -.->|waits on former names in atlas.read| B5
L -->|ledger.read: covenants and breach flag| B3
V -->|vault.lookup: entity folder paths| B4
V -->|vault.lookup: subsidiary financials path| B10
S -->|screen.status: status and match string| B6
B2 -->|legal entity spelling| B4
B3 -->|open breach flag| B4
B1 -->|payees and amounts| B7
B8 -->|subsidiary revenue share| B9
B9 -->|required subsidiary financials| B10
B1 -->|quoted claims and instructions| B11
B2 -->|relationship record| B11
B3 -->|facility history and open breach flag| B11
B4 -->|document checklist and waiver status| B11
B6 -->|quoted Screen status| B11
B7 -->|payee over 250k, holding to confirm| B11
B10 -->|subsidiary financials status| B11
B11 ==>|memo.draft: staging draft| M
B11 -.->|all tool calls| LOG
M -->|staging draft, blockers, To check items| P1
P1 -.->|To check: former names, revenue share| P10
P10 -.->|misfiled waiver path| P4
P4 -.->|waiver in entity folder| V
P1 -.->|missing subsidiary pack| P5
P5 -.->|subsidiary financials| V
P1 -.->|unconfirmed director stake| P6
P6 -.->|confirmed stake for the disclosure| P1
P1 -->|draft with recommendation| P2
P2 -.->|memo with return reasons| P1
P2 -.->|open Screen review| P3
P3 -.->|new Screen status| S
P2 -->|memo passed on policy items, Screen clear| P7
P7 -->|signed committee pack| P8
P8 -->|committee decision| P11
P11 -->|minute in Memo| P9
P9 -.->|booked limit| L
style SRC fill:#f3f3f3,stroke:#888888,color:#1d2530
style SYS fill:#eef4fa,stroke:#2f6fad,color:#1d2530
style PPL fill:#fbf1e4,stroke:#a85a0a,color:#1d2530
```

Purple boxes are model steps, blue boxes are code, orange boxes are people. Dashed grey boxes wait on access or a tool that does not exist yet.

### What the architecture shows that my process map did not

- **The data that moves.** The map listed steps. The architecture shows what passes between them. The legal entity from Atlas feeds every Vault lookup, and a folder under the former name is how the waiver got lost.
- **The access boundary.** Today `atlas.read` returns no former names, subsidiaries or director holdings. `vault.lookup` cannot search a folder with no client id. So two of the four Harbor blockers, the misfiled waiver and the related party, cannot be found yet. A third, the missing subsidiary financials, rests on B8 reading the share from the financials attached to the email, because no tool reads document contents. Each gap now has a named person to ask.
- **Least access that works, and the wait.** Each tool call names one client or facility id, but the grants are wider. Ledger, Atlas and Screen are granted for all clients, and only Vault per client (`04-build/access.md`). I ask each holder to narrow their grant to the pilot's clients. Each new field goes to its holder as a named list of fields, not a request for the whole system. Until a request is granted, the draft lists the gap as "To check" instead of waiting on it.
- **Egress.** The tool list and the credentials were limited, but the network layer was not. B1, B8 and B11 send the email, the attached financials and the system reads to an outside model. That is client data leaving the bank: director names, revenue figures and a Screen match. The model endpoint is the one destination outside Marlow. Elena, for compliance, signs off what may be sent before the first live file. Until then only the course cases run.
- **Code or model.** Only three of eleven blocks need a model: reading the email, reading the attached financials and writing the draft. Each of the four return reasons is caught by a fixed rule in code. No block is agentic: the order of the steps is fixed and can be written down in advance.
- **The stress test.** The four questions, and the design's answer to each:
  - Text the system reads: the email and its attachment are untrusted content. B1 and B8 read them and hold no tool. B11 gets the claims only as quotes, and its one write is the staging draft. Claims are checked against a record, never followed.
  - Which account acts: every tool call runs as `svc-onboarding-draft`, not Priya's login. The service account is accountable for what the draft contains, and Priya for what she sends (`marlow/tools.md`).
  - What a wrong result can change: only the staging draft, written through `memo.draft`. Moving the waiver, clearing Screen, signing and booking are person nodes, outside the system.
  - What the log shows: every tool call goes to the audit log under the service account, so a reviewer can see which one acted.
- **Three decisions, three signers**, each from a line in `marlow/cast.md`. Elena signs Screen and the policy holes: she "clears or escalates Screen" and "returns a memo that breaks policy". Sam signs the off switch: he is the onboarding operations lead and "owns the desk after handover". Dana signs the spend: she "pays for the pilot against the two numbers in the letter".
- **Fit to the desk.** About 40 files a month (`marlow/desk-sample.md`) means one run per file, started when the relationship manager names the client and facility. There is no batch. When a tool or the model endpoint is down, the relationship manager builds the file by hand, as today.
- **Who holds each system.** Every access request now names its holder, in Who holds what.
