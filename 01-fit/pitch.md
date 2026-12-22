# Kickoff pitch

> Module 1 · Choose the Right Client and Pitch the Plan

Marlow, commercial onboarding. Your first meeting with the sponsor.

## 1. The problem or the use case

A facility file takes a median of 11 days, and compliance sends it back 2.3 times on average (`marlow/desk-sample.md`). Thirty returned files show four reasons: a missing document (14), a document under the wrong legal entity (9), an open Screen status (6), and an undisclosed related-party payment (5).

The use case is a draft committee pack that shows those holes before compliance does. It never approves or prices credit. The slice is facility increases, which the credit policy covers (`marlow/policy/credit-policy.md`). Harbor & Co, board on 23 October, is the first file I shadow.

## 2. How the work is done today

Priya Shah, the relationship manager, builds each file by hand from five systems. Ledger holds facilities, Atlas the entity, Vault documents, Screen sanctions and Memo the committee paper. Elena Voss in compliance returns a memo that breaks policy. Ruth Pell minutes the committee, then Sam Okonkwo's team books the facility (`marlow/cast.md`).

## 3. A rough system sketch

Relationship manager names the client and facility → System reads Ledger, Atlas, Vault and Screen → System checks the four return reasons → System writes a staging draft listing every hole, and submits nothing → **Person decides:** relationship manager fixes each hole and signs → **Person decides:** compliance clears Screen and reviews the memo → **Person decides:** committee sits, secretary writes the minute → **Person decides:** operations books the facility.

```mermaid
flowchart TD
    classDef person fill:#f6d7ae,stroke:#a85a0a,stroke-width:2px,color:#1d2530
    classDef system fill:#cfe0f2,stroke:#2f6fad,color:#1d2530
    classDef source fill:#dcdcdc,stroke:#555555,color:#1d2530
    classDef start fill:#ffffff,stroke:#555555,color:#1d2530

    A["New increase file arrives"]:::start
    B["Relationship manager names client and facility"]:::start

    subgraph SRC["Read-only sources"]
        L[("Ledger")]:::source
        AT[("Atlas")]:::source
        V[("Vault")]:::source
        S[("Screen")]:::source
    end

    subgraph SYS["System, as a service account"]
        C["Read the four systems for that client"]:::system
        D["Check four return reasons: missing document, wrong entity, Screen not clear, related party"]:::system
        E["Write a staging draft that lists every hole and where it sits"]:::system
    end

    F["Relationship manager fixes holes, signs"]:::person
    G["Compliance clears Screen, reviews memo"]:::person
    H["Committee sits, secretary writes minute"]:::person
    I["Operations books the facility in Ledger"]:::person

    A --> B
    B -->|"client and facility"| C
    L & AT & V & S -.->|"read-only"| C
    C --> D
    D --> E
    E -->|"staging draft, nothing submitted"| F
    F -->|"memo signed"| G
    G --> H
    H -->|"minute exists"| I

    style SRC fill:#f3f3f3,stroke:#888888,color:#1d2530
    style SYS fill:#eef4fa,stroke:#2f6fad,color:#1d2530
```

Orange boxes are where a person decides. Blue boxes are the system.

## 4. How we will know it works

Dana's two numbers on 15 consecutive files, none skipped: a median of 5 days or under, and zero returns for the four reasons. On every file I also compare the draft's holes with Elena's. A hole she finds that the draft missed is a failure, even on a fast file.

## 5. What we don't know yet

1. Where an increase spends its 11 days, and which timestamps Sam counts.
2. Which checks the pilot may run, and what a draft may say about Screen.
3. How many increases arrive a month, which decides whether 15 in a row finish before 18 December.
4. Why wrong-entity filings span nine relationship managers. If Vault's folders cause it, it is a platform pattern.
5. How Priya builds Harbor today, step by step. Its board is seven days away.

## 6. The ask

- **Dana:** agree the slice, the checks the pilot may run, and where the 15 files start. Fifteen minutes each Friday.
- **Sam:** his cycle-time definition, last quarter's increases, and the two analysts for after handover.
- **Elena:** an hour on how she spots each return reason, and files I may build from, kept apart from her test files.
- **Priya:** I shadow her on Harbor this week.
