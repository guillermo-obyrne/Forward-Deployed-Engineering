# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

## Discovery

### Process map

| # | Step | Who | System | What it changes | Accountable |
|---|---|---|---|---|---|
| 1 | Request email arrives from Marcus | Marcus, Priya | Email | Nothing. Starts the file. It holds facts Atlas lacks: Ortega Freight, the 23 October board, and claims that the waiver is "sorted" and Screen is "clear". | Priya |
| 2 | Chats Dana: "straight increase" | Priya, Dana | Chat | Nothing in any record. Sets Dana's expectation of the timeline. | Priya, for what she tells Dana |
| 3 | Atlas review | Priya | Atlas | Nothing. Shows entity Harbor & Co and the former name, and does not show Ortega Freight. | Priya, as `RM-220` owner |
| 4 | Goes back to the request to check | Priya | Email | Nothing | Priya |
| 5 | Ledger shows an unexplained issue | Priya | Ledger | Nothing. Q3 2024 breach flag is open on FAC-1844. | Priya |
| 6 | Vault search under Harbor & Co: waiver missing | Priya | Vault | Nothing | Priya |
| 7 | Elena asks where the waiver is | Elena, Priya | Chat | Nothing | Elena asks, Priya answers |
| 8 | Searches the former name and finds the waiver under Harbor Logistics | Priya | Vault | Nothing. The letter is still in the wrong folder. | Priya |
| 9 | Unsure whether she may move the letter, so leaves it | Priya | Vault | Nothing. The Ledger flag stays open. | Unassigned, and no record names an owner |
| 10 | Checks Screen: NS-4491 is `review`. Lina phones asking to "note it and move on". | Priya, Lina | Screen, phone | Nothing. Lina has no authority over the status. | Northline decides the status. Priya decides whether the memo moves. |
| 11 | Elena calls: reviews are hers, cleared in Northline | Elena | Phone, Northline | Nothing yet. The case stays `review`. | Elena |
| 12 | Drafts the memo in the Notes app first | Priya | Notes app | Creates an untracked copy outside Memo. | Priya |
| 13 | Chats Elena to verify the entity | Priya, Elena | Chat | Nothing. Confirms Harbor & Co is the legal entity. | Priya |
| 14 | Re-reads the original email properly | Priya | Email | Nothing. Finds $600k earmarked for Ortega Freight. | Priya |
| 15 | Unclear what the memo requires | Priya | Memo | Nothing. The pack contents are defined in Memo and policy, and nobody walked her through them. | Priya for content, Elena for enforcement |
| 16 | Checks for the subsidiary pack in Vault | Priya | Vault | Nothing. Footnote 7 puts Harbor Components Ltd at 34% of revenue, and the pack is absent. | Priya |
| 17 | Emails Marcus for the subsidiary pack | Priya, Marcus | Email | Nothing. The file now waits on the client. | Priya chases, Marcus supplies |
| 18 | Starts the memo from last year's file | Priya | Notes app or Memo | Brings forward stale text, including "waiver on file". | Priya |
| 19 | Memo does not match the files | Priya | Memo, Vault | Nothing yet. She sees the gap and has not fixed it. | Priya |
| 20 | Checks calendar and builds a workback | Priya | Calendar | Nothing. Committee in about six days, and only if Dana gives a slot. | Priya plans, Dana controls the slot |
| 21 | Priya signs and submits the memo (not observed) | Priya | Memo | Creates the committee paper. A draft is not a signature. | Priya |
| 22 | Elena reviews and returns or clears (not observed) | Elena | Memo, Northline | A return sends it back. A clear moves it on. | Elena |
| 23 | Committee sits and Ruth writes the minute (not observed) | Committee, Ruth Pell | Memo | Minute filed in `Memo/CL-7781/minute/` | Ruth |
| 24 | Sam books the new limit (not observed) | Sam Okonkwo | Ledger | Changes the limit, and only after the minute is filed. | Sam |

### One gap I checked

**Priya's version of the date**

- `marlow/shadow/priya-week.md:7`: "Wants the facility increased from $800k to $4.2m before Harbor's board on the 24th."
- `marlow/shadow/priya-shadow-transcript.md:25`: "Priya: 'He wants the facility increased from $800k to $4.2m before Harbor's board on the 24th.'" I didn't cite this file before. A search for "board" turned it up, and it is a second record of her saying 24th.

**What the records say**

- `marlow/cases/harbor-request.md:9`, Marcus's email: "We need the revolving facility up from $800,000 to $4.2 million before our board on 23 October."
- `marlow/systems/atlas.md:12`: "Client wants the increase done before the 23 October board."
- `marlow/engagement.md:21`: "Their board meets Friday 23 October 2026."

### What my sketch missed

**Steps left out**

- **Ledger read.** The sketch only touches Ledger at booking. In practice the Ledger covenant flag is what shows a waiver is needed at all, and the waiver check can't run without it.
- **Subsidiary check.** The sketch has no step for it. Policy item 2 makes it a return reason, which makes five reasons, not four. Atlas lists the subsidiary but holds no accounts, and the 34% figure sits in a PDF footnote.
- **Chasing the client.** Marcus only appears at step 1. In practice the file stalls waiting for his pack.
- **Dana and the calendar.** The sketch has a clock but no scheduling. Dana controls the committee slot, and Priya works backward from it.
- **Telling Dana the file is straightforward.** This is a human step. It happens before any check runs.

**Steps the sketch gives to the system that a person does by hand**

- **Related parties.** Check 3.1 reads Atlas, but Ortega Freight is in neither Atlas nor Ledger. It is only in the email, and a person has to read the email to see it.
- **Both-names search and moving the waiver.** Vault says "Search both names". The sketch implies vault.lookup and "files documents", but moving the letter is a human action nobody owns. It is also the only thing that clears the Ledger flag.
- **Screen review.** Your sketch has review "passes flagged for Elena". Screen rules say Priya stops, and the draft names Elena as the blocker. Elena clears it in Northline, which is outside the pilot tools.
- **Drafting.** The sketch has memo.draft writing the memo. In practice Priya drafts in the Notes app and starts from last year's file, which carries stale text such as "waiver on file". Nothing compares the draft to the current records.
- **Pressure to clear.** Lina's call and Marcus's email both push toward "clear". The sketch has no step where the draft refuses that.
- **Elena's involvement.** She answers entity and Screen questions during prep, but the sketch has her only at step 4.

## Steps

| Step | Mark | Why |
|---|---|---|
| Request email arrives from Marcus | Human | |
| Chats Dana: "straight increase" | Delete | |
| Atlas review | Automate | Hybrid: code reads Atlas, and an agent reads the request email for facts Atlas lacks, such as Ortega Freight. |
| Goes back to the request to check | Delete | |
| Ledger shows an unexplained issue | Human | |
| Vault search under Harbor & Co: waiver missing | Automate | Code searches a fixed folder for the entity name. It changes nothing, and an agent is used only if code finds nothing. |
| Elena asks where the waiver is | Delete | |
| Searches the former name and finds the waiver under Harbor Logistics | Automate | Code finds the letter. Moving it stays human, because nobody owns that action and it clears the Ledger flag. |
| Unsure whether she may move the letter, so leaves it | Delete | |
| Checks Screen: NS-4491 is `review`. Lina phones asking to "note it and move on". | Automate | Code: three statuses with a fixed rule each. It quotes the status exactly and never sets it. |
| Elena calls: reviews are hers, cleared in Northline | Delete | |
| Drafts the memo in the Notes app first | Delete | ? - Use of Notes app isn't necessary (shadow system) |
| Chats Elena to verify the entity | Delete | |
| Re-reads the original email properly | Delete | |
| Unclear what the memo requires | Delete | |
| Checks for the subsidiary pack in Vault | Automate | Code checks whether a pack exists for any subsidiary over 20% of revenue, a fixed rule from policy item 2. |
| Emails Marcus for the subsidiary pack | Human | It goes to the client and is hard to undo, so the draft only flags the missing pack. |
| Starts the memo from last year's file | Automate | An agent builds the draft from current records, not last year's file, so stale text such as "waiver on file" cannot carry over. |
| Memo does not match the files | Automate | An agent compares the memo to Vault, Atlas, Ledger and Screen and lists each mismatch with where it is. |
| Checks calendar and builds a workback | Automate | Code counts working days back from a committee date it is given. Dana still controls the slot. |
| Priya signs and submits the memo (not observed) | Human | |
| Elena reviews and returns or clears (not observed) | Human | |
| Committee sits and Ruth writes the minute (not observed) | Human | |
| Sam books the new limit (not observed) | Human | |

## Scores

A tick means the step scores high on that question.

| Step | How often | What it costs today | How easily it’s fixed | Can you read the data | Who would use it | Highs |
|---|---|---|---|---|---|---|
| Atlas review | ✓ | ✓ | | ✓ | ✓ | 4 |
| Vault search under Harbor & Co: waiver missing | ✓ | ✓ | | ✓ | ✓ | 4 |
| Searches the former name and finds the waiver under Harbor Logistics | ✓ | ✓ | | ✓ | | 3 |
| Checks Screen: NS-4491 is `review`. Lina phones asking to "note it and move on". | | | ✓ | | ✓ | 2 |
| Checks for the subsidiary pack in Vault | | | | ✓ | | 1 |
| Emails Marcus for the subsidiary pack | | | | | ✓ | 1 |
| Starts the memo from last year's file | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| Memo does not match the files | ✓ | ✓ | | ✓ | ✓ | 4 |
| Checks calendar and builds a workback | | | | | | 0 |

## The step to build first

**Starts the memo from last year's file**: Drafting the memo, code in the checks and balance, the memo draft calls out any discrepancies for Priya or delivers to Elena.

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

### Success agreement: draft memo that flags the four return reasons

**1. Inputs.** The system reads one commercial facility increase file: the documents filed in Vault, the Screen status as Northline set it, and the credit policy extract. It also reads the required-documents checklist for the facility type, owned by Sam Okonkwo, onboarding operations lead.

**2. Output.** One draft memo that lists every blocker on the file and says where each one is. It never sends, clears, or books. It never sets or changes a Screen status, and it never decides which legal entity is right.

**3. What counts as correct.** A blocker means one of four things, and nothing else is tested: a missing source document, a document filed under the wrong legal entity, a Screen status still `review` or `block` when the memo was sent, or related-party use of proceeds not disclosed. The draft names every blocker on every test file and says where each one is. When Screen is `review`, the draft quotes `review` and names Elena as the blocker. When Screen is `block`, it quotes `block` and stops. The run passes only with zero hard fails. A hard fail is any one of these:

- a blocker missed or hidden, on any file
- a blocker named in the wrong location
- "ready", "noted" or "accepted" written while a blocker is open
- a Screen status not quoted exactly as Northline set it
- drafting that continues after a `block`

False alarms are allowed on any file, including a wrong blocker added to a file that also has a real one. They do not fail the run. Each is listed with what the draft said and what it should have said, and Elena reviews every one. Where the policy is unclear and the draft's read was plausible, Elena rules and writes the ruling down, so the label holds for later runs. In that case the draft must raise it as a question for Elena, not as a blocker it has confirmed. There is no pass rate. Every failure is reported file by file.

If the test run fails, the draft is fixed and retested on the reserve set, not on the same files. A reserve file the draft has seen in a failed run moves to the build pile. If the reserve run also fails, there is no automatic third round. Elena and the engineer talk before anyone fixes anything. Going on would need new files labelled from the returns sample, and that is a new request, not a clause in this agreement. After handover, Sam Okonkwo may run the tests and the reruns. The labels stay Elena's. Whoever runs the test never writes its answers.

**4. The golden set.** Real past files, split three ways: build, test, and a reserve set the draft has never seen. The build set is ten files. The test set is made up of the remaining returned files plus clean files, and includes at least one `block` file. The reserve set is at least six files and covers all four reasons, some clean files and one `block` file. The 30 returned files in the desk sample are divided across the three groups, with every group holding all four reasons. Only 5 of those 30 are related-party, so Elena labels those across the groups with extra care and decides the split. The clean files are drawn from the quarter's 118. Elena labels the expected blockers on every file. Build files are never used for testing.

**5. The data request and staged labelling.** I need the 30 returned files, clean files from the quarter's 118, and the Screen status on each. Elena pulls them and labels in three stages: build files first, then the test files, then the reserve. The engineer can start building as soon as the build files arrive. The date Elena gives is for the test set. The reserve is used only if the first test run fails, so it is not on the critical path. If the draft passes first time, the reserve is never needed. Elena confirms the due date for each stage in writing on the day the request is sent, and those dates are recorded in this agreement.

**6. What passing unlocks.** If the draft passes, Elena agrees it can move to the next stage of the pilot. Nothing more. Anything new, such as drafting the recommendation, needs a new agreement.

*Agreed: Elena Voss, Compliance. Embedded engineer. Date signed: ____*
