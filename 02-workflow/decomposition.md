# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

## Discovery

### Process map

One row per line of your notes, in order. The records do not name an owner for moving the waiver, so I marked it.

| Step | Who does it | System | What it changes | Accountable |
|---|---|---|---|---|
| Mon 12: Reads Marcus's request, highlighting the increase | Priya | Mail | Nothing. She reads it. | Priya |
| Mon 12: Tells Dana it is a straight increase | Priya | Chat | Dana's expectation of the file | Priya |
| Mon 12: Checks the client record and her 3 September meeting note | Priya | Atlas | Nothing | Priya |
| Mon 12: Returns to the email, does not ask who the logistics company is | Priya | Mail | Nothing. The payee stays unchecked. | Priya |
| Tue 13: Finds the Q3 2024 breach, flag still open | Priya | Ledger | Nothing. She learns the increase is blocked without a waiver. | Priya |
| Tue 13: Searches Harbor & Co for the waiver, not there | Priya | Vault | Nothing | Priya |
| Tue 13: Gets Elena's message asking where the waiver is | Elena asks, Priya receives | Chat | Adds a question Priya owes an answer to | Priya to answer, Elena to review |
| Tue 13: Finds the signed waiver under Harbor Logistics | Priya | Vault | Nothing. It stays in the wrong folder. | Priya |
| Tue 13: Goes to "Move to…" but does not move it | Priya | Vault | Nothing. The breach flag stays open. | Not named in the records. Vault calls moving it "a human action". Elena "does not fix the folder". |
| Wed 14: Reads case NS-4491 on Lina Ortega, status review | Priya | Screen | Nothing | Elena clears or escalates, in Northline |
| Wed 14: Takes Lina's call, she says it is a different Ortega | Priya and Lina | Phone, outside the systems | Nothing recorded. It pushes toward a false clear. | Nobody. This is an unofficial step. |
| Wed 14: Drafts memo points, including Lina's 30% of Ortega Freight | Priya | Notes, outside the systems | Side points that sit outside the memo | Priya |
| Wed 14: Asks Elena to let her note the match, Elena says only she clears reviews | Priya and Elena | Chat | Nothing in Screen. Priya learns the rule. | Elena |
| Wed 14: Returns to her points, the screening line is gone | Priya | Notes | Her working points no longer mention Screen | Priya |
| Wed 14: Rereads the email, $600k goes to Ortega Freight | Priya | Mail | Nothing. She now knows the payee. | Priya, for the use-of-proceeds section |
| Thu 15: Reads parent financials, the subsidiary is 34% of revenue | Priya | Mail (PDF) | Nothing. She spots the subsidiary pack requirement. | Priya |
| Thu 15: Searches for the subsidiary accounts, none | Priya | Vault | Nothing | Priya |
| Thu 15: Asks Marcus for them, no reply by 18:05 | Priya and Marcus | Mail | Creates a dependency on the client | Priya to chase, Marcus to send |
| Fri 16: Opens the draft copied from the 2025 review | Priya | Memo | Starts the draft with last year's wording, including "on file" | Priya |
| Fri 16: Rechecks screening, still review | Priya | Screen | Nothing | Elena |
| Fri 16: Searches again for the subsidiary accounts, still none | Priya | Vault | Nothing | Priya |
| Fri 16: Checks the 22 October committee slot, not confirmed | Priya | Calendar | Nothing | Dana, according to Priya. No record read. |
| Fri 16: Reopens the draft, recommendation still blank | Priya | Memo | Nothing. The draft has no recommendation. | Priya writes it and signs, per credit-policy item 4 |

### Process map flowchart

The same 23 steps as the table above, one column per day. Red steps happen outside the systems, or are unofficial.

```mermaid
flowchart LR
  subgraph MON[Monday 12]
    direction TB
    S1[Priya reads Marcus's request, Mail]
    S2[Priya tells Dana a straight increase, Chat]
    S3[Priya checks client record and meeting note, Atlas]
    S4[Priya returns to email, payee unchecked, Mail]
  end
  subgraph TUE[Tuesday 13]
    direction TB
    S5[Priya finds Q3 2024 breach, flag open, Ledger]
    S6[Priya searches Harbor and Co for waiver, none, Vault]
    S7[Elena asks where the waiver is, Chat]
    S8[Priya finds waiver under Harbor Logistics, Vault]
    S9[Priya hovers Move to and stops, Vault]
  end
  subgraph WED[Wednesday 14]
    direction TB
    S10[Priya reads NS-4491, status review, Screen]
    S11[Priya takes Lina's call, different Ortega, Phone]
    S12[Priya drafts memo points incl Lina 30 percent, Notes]
    S13[Priya asks Elena to note the match, Chat]
    S14[Priya returns to notes, screening line gone, Notes]
    S15[Priya rereads email, 600k to Ortega Freight, Mail]
  end
  subgraph THU[Thursday 15]
    direction TB
    S16[Priya reads parent financials, subsidiary 34 percent, Mail]
    S17[Priya searches for subsidiary accounts, none, Vault]
    S18[Priya asks Marcus for them, no reply, Mail]
  end
  subgraph FRI[Friday 16]
    direction TB
    S19[Priya opens draft copied from 2025 review, Memo]
    S20[Priya rechecks screening, still review, Screen]
    S21[Priya searches again for accounts, none, Vault]
    S22[Priya checks 22 October slot, unconfirmed, Calendar]
    S23[Priya reopens draft, recommendation blank, Memo]
  end
  S1 --> S2 --> S3 --> S4
  S5 --> S6 --> S7 --> S8 --> S9
  S10 --> S11 --> S12 --> S13 --> S14 --> S15
  S16 --> S17 --> S18
  S19 --> S20 --> S21 --> S22 --> S23
  MON --> TUE --> WED --> THU --> FRI
  FRI -.-> E[Elena reviews, then committee, then minute]
  classDef outside fill:#fde8e8,stroke:#c0392b
  class S2,S11,S12,S14,S22 outside
```

### One gap I checked

harbor-request.md: the email says "before our board on 23 October." atlas.md says "before the 23 October board." Priya says "the 24th" aloud on Monday and writes "board 24 Oct" in her Notes on Wednesday. Confirmed.

### What my sketch missed

My sketch ran: documents in → the system reads them → it drafts and quotes sources → Priya approves → she sends it to Elena if all clear.

The email is a source document. The payee, the amount and the board date sit in the email body, not in anything my pipeline reads. Priya lost the payee the same way, skimming it before eight.

"If all clear" has the gate backwards. The status is readable — screen.status returns clear, review or block. What nobody at Marlow can do is set it: Screen belongs to Northline, and Elena clears it in Northline's own tool. So clearing isn't a precondition for reaching Elena, it's her job once she has the file. NS-4491 sat on review all week and would have stayed there. The pilot's job is to put "review, cleared by nobody" where she'll see it.

A document filed in the wrong folder. The waiver exists, signed, but sits under Harbor Logistics — a former name, not a second client. Ledger won't close the breach flag until it's on Harbor & Co/facilities/FAC-1844/, so the increase stays blocked until someone moves it. That someone is Priya: the README gives Vault filing to the relationship manager and expects this failure, "the folder is often wrong." She hovered Move to… twice and didn't click, thinking it was a cross-entity move she might not be allowed to make. My sketch assumed search would find it; the real step is a filing correction she doesn't know is hers.

No chase step. The subsidiary pack isn't in Vault. The real step is asking the client and waiting, and nothing chases Marcus when he doesn't reply by Thursday evening.

The draft starts from last year's memo, not from documents. That's how "the waiver is on file" survived into this year's risk section.

Priya writes the recommendation and signs it. I gave drafting to the system and left her approving. A draft isn't a signature.

It doesn't end at Elena. Committee comes after, then the minute and the Ledger booking. The 22 October slot is unconfirmed; Priya says Dana controls it, but no record says who confirms it.

## Steps

| Step | Mark | Why |
|---|---|---|
| Mon 12: Reads Marcus's request | Automate | Agent: facts sit in prose, not fields |
| Mon 12: Tells Dana it is a straight increase | Delete | Called it before checking anything |
| Mon 12: Checks the client record and meeting note | Automate | Code: structured fields |
| Mon 12: Returns to the email, does not ask about logistics | Delete | A reread that found nothing; the first read should have caught it |
| Tue 13: Finds the Q3 2024 breach | Automate | Code: fixed test against the 2.0x floor |
| Tue 13: Searches Harbor & Co, not there | Automate | Code: document lookup |
| Tue 13: Gets Elena's message asking where the waiver is | Delete | Only asked because the file doesn't say |
| Tue 13: Finds the waiver under Harbor Logistics | Automate | Code: Atlas holds the former name |
| Tue 13: Goes to "Move to…", does not move it | Human | Closes a covenant flag, unblocks $3.4m. Hers |
| Wed 14: Reads NS-4491, status review | Automate | Code: screen.status returns it |
| Wed 14: Takes Lina's call | Delete | Unrecorded, pushed toward a false clear |
| Wed 14: Drafts memo points in Notes | Delete | Shadow doc; the screening line fell out of it |
| Wed 14: Asks Elena to note the match | Delete | One-off. The rule gets encoded |
| Wed 14: Returns to her points, screening line gone | Delete | Consequence of the shadow doc |
| Wed 14: Rereads the email, $600k to Ortega | Delete | Second reread of a fact available Monday |
| Thu 15: Reads parent financials, 34% subsidiary | Automate | Agent: footnote buried in a PDF |
| Thu 15: Searches for the subsidiary accounts | Automate | Code: document lookup |
| Thu 15: Asks Marcus, no reply | Human | Client-facing. System flags the missing accounts, she writes and sends |
| Fri 16: Opens the draft copied from 2025 | Delete | How "waiver on file" survived a year |
| Fri 16: Rechecks screening | Automate | Code: watch for the change, don't re-look |
| Fri 16: Searches again for the pack | Automate | Code: same watch |
| Fri 16: Checks the committee slot | Human | No pilot tool reads a calendar. A person checks and confirms it |
| Fri 16: Reopens the draft, recommendation blank | Human | Judgment, then her signature |
| New: Writes the staging draft | Automate | Code: memo.draft, the only write. Without it nothing reaches Priya |

## Scores

A tick means the step scores high on that question.

| Step | How often | What it costs today | How easily it’s fixed | Can you read the data | Who would use it | Highs |
|---|---|---|---|---|---|---|
| Mon 12: Reads Marcus's request |  |  |  |  | ✓ | 1 |
| Mon 12: Checks the client record and meeting note |  |  |  | ✓ | ✓ | 2 |
| Tue 13: Finds the Q3 2024 breach |  |  |  | ✓ | ✓ | 2 |
| Tue 13: Searches Harbor & Co, not there |  | ✓ | ✓ | ✓ | ✓ | 4 |
| Tue 13: Finds the waiver under Harbor Logistics |  | ✓ |  | ✓ | ✓ | 3 |
| Wed 14: Reads NS-4491, status review |  | ✓ | ✓ | ✓ | ✓ | 4 |
| Thu 15: Reads parent financials, 34% subsidiary |  |  |  |  | ✓ | 1 |
| Thu 15: Searches for the subsidiary accounts |  | ✓ | ✓ | ✓ | ✓ | 4 |
| Fri 16: Rechecks screening |  | ✓ | ✓ | ✓ | ✓ | 4 |
| Fri 16: Searches again for the pack |  | ✓ | ✓ | ✓ | ✓ | 4 |

## The step to build first

**Tue 13: Searches Harbor & Co, not there**

Tue 13: Searches Harbor & Co for the waiver. It links to the two most common return reasons in the sample: missing source document (14 of 30) and wrong legal entity (9 of 30). `vault.lookup` can read what it needs, and the same lookup serves the later searches for the subsidiary accounts. It also matches my Module 1 pitch.

The lookup only reports where a file is. Moving it stays with Priya.

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

### Success agreement: Vault document lookup

Step: For a facility increase, the system checks Vault for the documents the credit policy can require, and reports where each one is.

1. Inputs. The system reads the client's legal entity from Atlas (atlas.read). For each document type, it reads from Vault (vault.lookup) the folder path and whether the file is filed under that legal entity. It reads nothing else. It doesn't read the coverage figure in Ledger, so it can't tell whether a waiver is required, and it never says that a waiver isn't needed.

2. Output. For each document, it writes one line: found or not found, the folder path, and whether the document is filed under the entity Atlas names. Every missing or misfiled document is listed as an open blocker. For every other kind of blocker, it says plainly that it didn't check. It never moves, files, sends, clears or books anything, and it never says the file is ready.

3. What counts as correct. A file passes only if the output names every document blocker Elena labelled and says where each one is. It must also say plainly that it didn't check the other kinds, and it must never make the file look clean or ready while any blocker is open. When it can't confirm a document, it says so, names what it looked for and where, and treats the document as an open blocker. One missed blocker fails the file, and results are shown file by file, not only as a pass rate.

4. The golden set. Twenty to thirty real past files, none invented. They include returned files from the returns sample covering all four return reasons, some files that went through with no return, and at least one file with a block status. Elena labels every blocker on every file and decides wherever the policy is unclear. The vendor does not label its own test. None of these files are used while building.

5. The data request. We need the files described in part 4, taken from the returns sample. Elena pulls them herself and labels them as she goes. The request goes to her in writing on 16 October 2026, and the files and labels are ready by 30 October 2026.

6. What passing unlocks. If the lookup passes on the golden set, Elena agrees it can move to the next stage of the pilot, and nothing more. Anything new, such as drafting the recommendation, needs a new agreement.
