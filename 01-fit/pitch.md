# Day-one pitch

> Module 1 · Choose the Right Client and Pitch the Plan

Marlow, commercial onboarding. Your first meeting with the sponsor.

## 1. The problem or the use case

The commercial banking onboarding desk's cycle time is broken (median is 11 days). Specifically, 4 identified patterns (missing document, wrong entity, Screen not clear, related party issues) result in files being returned 2.3 times on average. The problems occur across relationship managers, making it a desk-wide problem.

The use case is checking a file for the four return reasons and drafting the memo before it reaches Elena.

The first live project is Harbor & Co., board to meet by October 23.

## 2. How the work is done today

1. Priya receives the client request from Marcus Adeyemi (Harbor & Co).
2. Priya prepares the package: reads Atlas, files documents in Vault, reads Screen from Northline and drafts the memo in Memo.
3. Elena Voss reviews it. If anything breaks policy, the file goes back to Priya.
4. Committee meets, Ruth Pell writes the minute in Memo.
5. Sam Okonkwo books the facility in Ledger.

Systems: Atlas (relationship data), Vault (documents), Screen (sanctions and KYC, run by Northline), Memo (the committee paper and minute), Ledger (booking). Dana's 5-day window covers steps 1 to 3.

## 3. A rough system sketch

```mermaid
flowchart TD
    subgraph PILOT["PILOT SCOPE: request to committee pack, target median 5 days"]
        A["1. Marcus Adeyemi sends the client request"] --> B["2. Priya, or an analyst, prepares the package"]
        AT[("Atlas")] -.read.-> B
        S[("Screen, run by Northline")] -.read.-> B
        B -.files documents.-> V[("Vault")]
        B --> C["3. Automated check"]
        C --> C1["3.1 Related parties<br/>atlas.read, source still unknown"]
        C --> C2["3.2 No missing documents<br/>vault.lookup"]
        C --> C3["3.3 Right legal entity<br/>atlas.read and vault.lookup"]
        C --> C4["3.4 Sanctions and KYC<br/>screen.status: clear passes,<br/>review passes flagged for Elena,<br/>block fails"]
        C1 & C2 & C3 & C4 --> D{"All checks pass?"}
        D -- "No: deficiency list" --> B
        D -- "Yes" --> E["3.5 Draft memo with all check results<br/>memo.draft, staging only"]
        E --> P{"Priya approves and submits"}
        P -- "Changes needed" --> B
        P -- "Approved" --> F{"4. Elena Voss reviews memo,<br/>check results and Screen flag"}
        F -- "Returned" --> B
        F -- "Cleared" --> K["Priya signs, committee pack ready<br/>PILOT CLOCK STOPS"]
    end
    K --> G["5. Committee meets, unchanged"]
    G --> H["6. Ruth Pell writes the minute in Memo, unchanged"]
    H --> I["7. Sam Okonkwo books the facility in Ledger, unchanged"]
```

## 4. How we will know it works

The project will have been a success if
- The median cycle time is 5 days or under (compared to 11 today) on 15 consecutive files
- the four return reasons fall to zero, on the checks the pilot is allowed to perform
- Sam can run the process on a 4 page document with 2 analysts.

## 5. What we don't know yet

1. Where are related-party interests recorded (for example, Lina Ortega's 30% stake in Ortega Freight)?
2. Who defines the required documents for each facility type?
3. How should a Screen `block` be handled?
4. Do analysts or the relationship manager sign each file?
5. How much of the 11 days comes from returns, and how much from building and drafting the file?
6. How many relationship managers are on the desk, and how many files does each handle?
7. Does one return reset the count of 15 consecutive files?

## 6. The ask

Dana (sponsor): confirm which slice of the desk the pilot covers and which 15 files count toward the result.
Sam (owner): Confirm the two analysts and their exact role in the process i.e. confirming signature stays with RM. Access to other RMs files to ensure volume.
Elena (compliance): the 30 returned files with their return reasons, the required-document list for each facility type, her agreement on how check results and Screen flags reach her and how long a typical return takes to come back to her.
Priya (relationship manager): a few hours to shadow
Related parties: someone who knows where interests like Lina Ortega's stake are recorded.
Requesting access to all systems
