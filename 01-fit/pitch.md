# Kickoff pitch

> Module 1 · Choose the Right Client and Pitch the Plan

Marlow, commercial onboarding. Your first meeting with the sponsor.

## 1. The problem or the use case

Files on the commercial onboarding desk take a median of 11 days, and compliance sends each one back 2.3 times (`marlow/engagement.md`, `marlow/desk-sample.md`). A sample of 30 returned files shows four reasons:

- a missing source document (14 files)
- a Vault document under the wrong legal entity (9)
- a Screen status still `review` or `block` when the memo went (6)
- an undisclosed related-party use of proceeds (5)

The use case is a check that finds those four holes before the file reaches compliance. It writes a staging draft of the committee pack that lists every hole and where it sits, instead of writing over it. It never approves, declines or prices credit, so it is not "AI for credit".

The slice I propose is facility increases, starting with Harbor & Co (`CL-7781`, `FAC-1844`) as file one. Its board meets Friday 23 October 2026.

## 2. How the work is done today

A relationship manager builds each file by hand from five systems (`marlow/README.md`). On Harbor that is Priya Shah. Ledger holds facilities and covenants, Atlas the legal entity and owner, and Vault the documents, often in the wrong folder. Screen holds the sanctions status and is run by the vendor Northline. Memo is the paper the committee reads. Elena Voss in compliance reviews the memo and returns it if it breaks policy. After the committee sits, Ruth Pell writes the minute, and only then does Sam Okonkwo's team book the facility (`marlow/cast.md`).

## 3. A rough system sketch

A new file in the slice arrives on the desk → The relationship manager opens it and names the client and facility → The system reads Ledger, Atlas, Vault and Screen for that client, read-only, as a service account → The system checks the file for the four return reasons → The system writes a staging draft of the committee pack that lists every hole and where it sits, and sends nothing → **Person decides:** the relationship manager fixes the holes, or chases the owner of each one, and signs the memo → **Person decides:** compliance clears or escalates Screen in Northline and reviews the memo → **Person decides:** the committee sits and the secretary writes the minute → **Person decides:** operations books the facility in Ledger.

```mermaid
flowchart TD
    classDef person fill:#fde7c8,stroke:#b8620b,stroke-width:3px,color:#000
    classDef system fill:#dbe9f7,stroke:#2f6fad,color:#000
    classDef source fill:#eeeeee,stroke:#666666,color:#000

    A["A new file in the slice arrives on the desk"]
    B["Relationship manager opens the file and names the client and facility"]

    L[("Ledger")]:::source
    AT[("Atlas")]:::source
    V[("Vault")]:::source
    S[("Screen")]:::source

    subgraph SYS["System: service account, read-only, sends nothing"]
        C["Read Ledger, Atlas, Vault and Screen for that client"]:::system
        D["Check the file for the four return reasons"]:::system
        R1["Missing source document"]:::system
        R2["Document filed under the wrong legal entity"]:::system
        R3["Screen status is not clear"]:::system
        R4["Related-party use of proceeds"]:::system
        E["Write a staging draft of the committee pack that lists every hole and where it sits"]:::system
    end

    F["PERSON DECIDES: Relationship manager fixes the holes or chases the owner of each one, then signs the memo"]:::person
    G["PERSON DECIDES: Compliance clears or escalates Screen in Northline and reviews the memo"]:::person
    H["PERSON DECIDES: Committee sits and the committee secretary writes the minute"]:::person
    I["PERSON DECIDES: Operations books the facility in Ledger"]:::person

    A --> B
    B -->|"client and facility named"| C
    L -.->|"read-only"| C
    AT -.->|"read-only"| C
    V -.->|"read-only"| C
    S -.->|"read-only"| C
    C --> D
    D --> R1 & R2 & R3 & R4
    R1 & R2 & R3 & R4 --> E
    E -->|"draft only, nothing sent"| F
    F -->|"memo signed"| G
    G --> H
    H -->|"minute exists"| I
    I -->|"booking written"| L
```

## 4. How we will know it works

Dana's two numbers, on the next 15 consecutive files in the slice, with none skipped:

- Median cycle time of 5 days or under, against 11 today. The clock is Sam's definition, written down before file one and kept for all 15.
- Zero compliance returns for the four reasons, on the checks the pilot is allowed to run.

On each file I also compare the holes the draft listed with the holes Elena finds. A hole Elena finds that the draft missed is a failure, even if the cycle time was fine.

## 5. What we don't know yet

1. Where Sam's clock starts and stops, and how many days one compliance return adds. Until I know that, I cannot say whether zero returns gets the median from 11 days to 5.
2. Which of the four checks the pilot is allowed to run, and what a draft may say about a Screen status it cannot change.
3. How many increases reach the desk each month. The desk does about 40 files a month in total, but I need 15 in a row inside the slice before 18 December.
4. How Priya builds Harbor today, step by step, and what is wrong with it. Dana does not know. Harbor has seven days to its board.
5. Why the wrong-entity filing shows up on nine different relationship managers. If the cause is how Vault folders are set up, it is a pattern for the platform team, not a desk habit.

## 6. The ask

- **Dana:** agree the slice in writing, increases with Harbor as file one, and agree the list of checks the pilot may run. A 15-minute check-in each Friday until the 20 November checkpoint.
- **Sam:** the cycle-time definition, who signs each step on his desk today, last quarter's list of increases, and the names of the two analysts who will run files after handover.
- **Compliance (Elena):** an hour to walk me through how she spots each of the four return reasons. Access to the 30 returned files in the sample. Agreement on how a draft quotes a Screen status.
- **Priya:** I shadow her on the Harbor file this week, starting today.
