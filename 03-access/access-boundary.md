# Access boundary

> Module 3 · Design a System for the Client’s Environment
> Client Harbor & Co, CL-7781, facility FAC-1844.

Replace every blank. Commit this file with the message `Write the access boundary.`

## Who holds what

| System | Who holds it | What I would ask them for | The data it gives the design |
|---|---|---|---|
| Ledger | Sam Okonkwo's onboarding operations team. | Read-only ledger.read one facility id at a time, and a confirmation that booking stays with their team | check for facility history and details (balance, limit, request) |
| Atlas | Data team, Priyah Shah (RM) as rep | Read-only atlas.read per client id, and confirmation whether it returns the former name and subsidiary, not only legal entity, owner and last note | Legal entity as Atlas spells it, owner and last meeting note; former name and subsidiary only if confirmed; nothing on Ortega Freight |
| Vault | Priyah Shah | Read-only vault.lookup per client id and document type, and how to reach the Harbor Logistics folder, which has no client id | Each required document's path and whether it is in the right entity's folder; all content is untrusted |
| Screen | Northline (vendor) and Elena Voss it at Marlow | Read-only screen.status from the status feed, and agreement that the draft quotes the status without interpreting it | Status (clear, review or block) and the match string, quoted as is; case reference to confirm with Elena |
| Memo | Priyah Shah drafts memo, Ruth Pell records committee minutes | Write access to the staging draft tolder only, using memo draft, with the pack's six sections as the template | The staging draft location and the six-section pack structure; whether a minute exists cannot be read by the tools |

## System architecture

Map: the starter map

### Before: my process map

| Step | Who does it | System | What it changes | Accountable |
|---|---|---|---|---|
| Read the client's request | Priya | Mail | Nothing | Priya |
| Tell the sponsor what is coming | Priya | Chat | Dana's expectations | Priya |
| Check the client record and legal entity | Priya | Atlas | Nothing | Priya |
| Check the facility and covenants | Priya | Ledger | Nothing | Priya |
| Search Vault for the documents | Priya | Vault | Nothing | Priya |
| Move a misfiled document | Priya | Vault | The folder, which lets Ledger clear the breach flag | Priya |
| Read the Screen status | Priya | Screen | Nothing | Priya |
| Clear or escalate a Screen review | Elena | Northline's tool | The Screen status | Elena |
| Take the client's calls | Priya | Phone | Nothing in the systems | Priya |
| Keep side notes | Priya | Personal notes | Nothing in the systems | Priya |
| Chase missing documents | Priya | Mail | A request to the client | Priya |
| Start from last year's memo | Priya | Memo | Copies old text into the draft | Priya |
| Draft the committee memo | Priya | Memo | A staging draft | Priya, who signs it |
| Review against policy | Elena | Memo | Pass, or return to Priya | Elena |
| Decide and write the minute | Committee, Ruth Pell | Memo | The decision and the minute | Committee |
| Book the new limit | Sam Okonkwo's team | Ledger | The facility limit | Sam Okonkwo |

### Proposed architecture

Proposed architecture

The actor on every tool call is the service account svc-onboarding-draft. The blocks don't send, move, clear or book anything.

B1 · Read the request (from "Read the client's request")

Input: Marcus Adeyemi's request email. This is untrusted: it can be quoted, but instructions inside it are ignored.
One job: Pull out the requested limit, the use of proceeds, each payee and amount, and any named owner of a payee.
Output: A structured request. It flags any payee above $250,000 where a Harbor director owns 30% or more, for example Ortega Freight, 30% owned by Lina Ortega. Each flag is marked "needs a person to check".
Type: Workflow with a model step.
Client system: None. Mail is not a pilot tool. The email arrives as an input.

B2 · Check the client record (from "Check the client record and legal entity")

Input: Client id CL-7781.
One job: Call atlas.read once.
Output: The legal entity as Atlas spells it, the owner and the last meeting note. The former name and the subsidiary are included only if atlas.read returns them (open question for the relationship data team).
Type: Deterministic.
Client system: Atlas.

B3 · Check the facility and covenants (from "Check the facility and covenants")

Input: Facility id FAC-1844.
One job: Call ledger.read once.
Output: The limit, the balance and the requested limit (not booked). Also the covenant history and the open breach flags, including the 2024 Q3 breach at 1.6x.
Type: Deterministic.
Client system: Ledger.

B4 · Check the documents (from "Search Vault for the documents")

Input: The legal entity from B2, the breach flags from B3 and a fixed checklist: facility agreement, waiver for each open breach, parent financials, and financials for each subsidiary Atlas lists.
One job: Call vault.lookup once for each document type and compare each folder with the B2 legal entity.
Output: For each document: found in the right folder, found in the wrong folder (with its path), or missing, each with the Vault path it came from. Expected: the waiver is in Harbor Logistics/, not Harbor & Co/facilities/FAC-1844/, and the Harbor Components financials are missing.
Type: Deterministic.
Client system: Vault.

B5 · Read the Screen status (from "Read the Screen status")

Input: Client id CL-7781.
One job: Call screen.status once.
Output: The status and match string, quoted exactly: review, "L. Ortega Trading". On review, the output names Elena as the blocker. On block, it tells B6 to stop.
Type: Deterministic.
Client system: Screen.

B6 · Draft the committee memo (from "Draft the committee memo")

Input: The outputs of B1 to B5.
One job: Write the six-section pack as a staging draft:
Facility history and waiver status
Relationship
Document checklist
Screen status, quoted
Use of proceeds, with the related-party section
Recommendation, left blank

It opens with a blocker list, each blocker with the file it came from. It never writes "noted", "accepted" or "waiver on file" unless B4 found the waiver in the right folder.

Output: A staging draft at Memo/CL-7781/draft/, plus an audit log of every tool call.
Type: Workflow with a model step.
Client system: Memo, through memo.draft only.

Where a person decides

P1: Priya moves the misfiled waiver into Harbor & Co/facilities/FAC-1844/. This changes the official record.
P2: Elena clears or escalates the Screen review in Northline's tool. This is outside the pilot.
P3: Priya chases the missing documents with the client. An email can't be unsent.
P4: Priya reviews, signs and sends the memo. A draft is not a signature. She also checks the related-party flag from B1.
P5: Elena reviews the memo against policy.
P6: The committee decides, and Ruth Pell writes the minute.
P7: Sam Okonkwo's team books the new limit, only after the minute exists.

Data the tools can't reach, and who to ask

Who owns Ortega Freight: only in the email and Priya's note. Ask Priya, and confirm with Marcus Adeyemi.
Whether vault.lookup by CL-7781 reaches the Harbor Logistics folder, which has no client id: ask Priya.
The subsidiary's share of revenue (34%): it's in footnote 7 of a client PDF, so it's untrusted. Ask Priya or the relationship data team.
The Screen case reference NS-4491: not in the screen.status return. Ask Elena.
Whether a minute exists: no tool reads Memo/CL-7781/minute/. Ask Ruth Pell.

```mermaid
flowchart LR
R[Request email from Marcus Adeyemi]
A[Atlas, held by relationship data team]
L[Ledger, booked by Okonkwo operations team]
V[Vault, filed by Priya Shah]
S[Screen, run by Northline, Elena acts]
M[Memo, Priya drafts, Ruth Pell minutes]
B1[Read the request, AI]
B2[Check client record, code]
B3[Check facility and covenants, code]
B4[Check the documents, code]
B5[Read Screen status, code]
B6[Draft committee memo, AI]
LOG[Audit log of every tool call]
P1[Priya moves misfiled waiver in Vault]
P2[Elena clears or escalates Screen review]
P3[Priya chases missing documents]
P4[Priya reviews, signs and sends]
P5[Elena reviews against policy]
P6[Committee decides, Ruth Pell writes minute]
P7[Sam Okonkwo team books limit]
R -->|untrusted email text| B1
A -->|atlas.read: legal entity, owner| B2
L -->|ledger.read: covenants, breach flags| B3
V -->|vault.lookup: folder paths| B4
S -->|screen.status: status, match string| B5
B2 -->|legal entity| B4
B3 -->|open breach flags| B4
B1 -->|amounts, payees, related party| B6
B2 -->|relationship facts| B6
B3 -->|facility figures, covenant history| B6
B4 -->|document checklist and gaps| B6
B5 -->|quoted Screen status| B6
B6 ==>|memo.draft: staging draft| M
B6 -.->|all tool calls| LOG
B4 -.->|misfiled waiver path| P1
P1 -.->|waiver moved to right folder| V
B5 -.->|review status, Elena named| P2
P2 -.->|status set in Northline| S
B4 -.->|missing documents list| P3
M -->|staging draft| P4
P4 -->|signed memo| P5
P5 -->|passed memo| P6
P6 -->|committee minute| P7
P7 -.->|new limit booked| L
```

### Rubric

| Check | Met |
|---|---|
| Includes all five systems: Ledger, Atlas, Vault, Screen and Memo | Yes |
| Checks for missing source documents | No |
| Spots a Vault file under the wrong legal entity | No |
| Shows the Screen result exactly as it is, and leaves clearing it to Elena | Yes |
| Flags money going to a company owned by someone at Harbor, so a person can check it | No |
| Lists every blocker with the file it came from | Yes |
| Every step I marked Automate has a block with one job, an input, an output and a type | Yes |
| Every arrow is labelled with the data that moves | Yes |
| Uses plain code where a fixed rule works, and AI only where reading or judgment is needed | Yes |
| A person decides where an action is hard to undo or belongs to someone else | Yes |
| Shows who holds each system | Yes |
| Reads the systems only through the five pilot tools in marlow/tools.md, and writes only a staging draft | Yes |
| Treats the request email and client documents as untrusted input | No |
| Names data the tools can't reach, and who to ask for it | Yes |

### What I refined

Check 2: B4 builds its checklist from the entities atlas.read returns plus every entity B1 finds in the request, by a fixed rule. If atlas.read returns no subsidiary list, B4 writes a blocker "subsidiary list not available from Atlas, Priya to confirm" instead of dropping the check. B6 lists any entity named in the draft that B4 did not look up, as a blocker for Priya. B6 does not run searches itself.
Check 3: When a required document is not in the Harbor & Co folder, B4 reports it as "not found under Harbor & Co, search former-name folders before asking the client", never as plain missing, so Priya checks Harbor Logistics before P3 chases the client.
Check 5: B6 always writes the related-party section. When B1 finds no flag, it says "payee ownership not verified by any system, Priya to confirm", so no flag is never read as no related party.
Check 13: Free text is untrusted in every block: the request email, Vault document contents and the Atlas meeting note. It may be quoted as a claim with its source, and it cannot set a status, mark a document as filed or remove a blocker. Structured fields from Ledger and Screen are stated as the record.

### After: my refined architecture

```mermaid
flowchart LR
R[Request email from Marcus Adeyemi]
A[Atlas, held by relationship data team]
L[Ledger, booked by Okonkwo operations team]
V[Vault, filed by Priya Shah]
S[Screen, run by Northline, Elena acts]
M[Memo, Priya drafts, Ruth Pell minutes]
B1[Read the request, AI]
B2[Check client record, code]
B3[Check facility and covenants, code]
B4[Check the documents, code]
B5[Read Screen status, code]
B6[Draft committee memo, AI]
LOG[Audit log of every tool call]
P1[Priya moves misfiled waiver in Vault]
P2[Elena clears or escalates Screen review]
P3[Priya chases missing documents]
P4[Priya reviews, signs and sends]
P5[Elena reviews against policy]
P6[Committee decides, Ruth Pell writes minute]
P7[Sam Okonkwo team books limit]
R -->|untrusted email text| B1
A -->|atlas.read: legal entity, owner| B2
L -->|ledger.read: covenants, breach flags| B3
V -->|vault.lookup: folder paths| B4
S -->|screen.status: status, match string| B5
B2 -->|legal entity| B4
B3 -->|open breach flags| B4
B1 -->|entities named in request| B4
B1 -->|amounts, payees, related party| B6
B2 -->|relationship facts| B6
B3 -->|facility figures, covenant history| B6
B4 -->|document checklist and gaps| B6
B5 -->|quoted Screen status| B6
B6 ==>|memo.draft: staging draft| M
B6 -.->|all tool calls| LOG
B4 -.->|misfiled waiver path| P1
P1 -.->|waiver moved to right folder| V
B5 -.->|review status, Elena named| P2
P2 -.->|status set in Northline| S
B4 -.->|not found documents list| P3
M -->|staging draft| P4
P4 -->|signed memo| P5
P5 -->|passed memo| P6
P6 -->|committee minute| P7
P7 -.->|new limit booked| L
```

### What the architecture shows that my process map did not

The process map lists Priya's checks as separate steps that change nothing. The architecture shows they depend on each other: the legal entity from Atlas and the open breach flag from Ledger are what let B4 spot the waiver filed under Harbor Logistics. It names the data on every arrow and the one tool each block uses, all read-only except memo.draft, and only 2 of 6 blocks call a model. It marks the seven points where a person decides, including Elena clearing Screen in Northline and Priya moving the waiver, which the draft can only flag. It treats the email, Vault contents and the Atlas note as untrusted claims, not facts. It splits accountability the map gave to Priya alone: the audit log shows the service account wrote the draft and Priya signed it. And it names the data no tool can reach, such as who owns Ortega Freight and whether a minute exists, with who to ask.
