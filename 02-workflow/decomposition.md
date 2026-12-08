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
| Mon 12: Reads Marcus's request, highlighting the increase | _____ |  |
| Mon 12: Tells Dana it is a straight increase | _____ |  |
| Mon 12: Checks the client record and her 3 September meeting note | _____ |  |
| Mon 12: Returns to the email, does not ask who the logistics company is | _____ |  |
| Tue 13: Finds the Q3 2024 breach, flag still open | _____ |  |
| Tue 13: Searches Harbor & Co for the waiver, not there | _____ |  |
| Tue 13: Gets Elena's message asking where the waiver is | _____ |  |
| Tue 13: Finds the signed waiver under Harbor Logistics | _____ |  |
| Tue 13: Goes to "Move to…" but does not move it | _____ |  |
| Wed 14: Reads case NS-4491 on Lina Ortega, status review | _____ |  |
| Wed 14: Takes Lina's call, she says it is a different Ortega | _____ |  |
| Wed 14: Drafts memo points, including Lina's 30% of Ortega Freight | _____ |  |
| Wed 14: Asks Elena to let her note the match, Elena says only she clears reviews | _____ |  |
| Wed 14: Returns to her points, the screening line is gone | _____ |  |
| Wed 14: Rereads the email, $600k goes to Ortega Freight | _____ |  |
| Thu 15: Reads parent financials, the subsidiary is 34% of revenue | _____ |  |
| Thu 15: Searches for the subsidiary accounts, none | _____ |  |
| Thu 15: Asks Marcus for them, no reply by 18:05 | _____ |  |
| Fri 16: Opens the draft copied from the 2025 review | _____ |  |
| Fri 16: Rechecks screening, still review | _____ |  |
| Fri 16: Searches again for the subsidiary accounts, still none | _____ |  |
| Fri 16: Checks the 22 October committee slot, not confirmed | _____ |  |
| Fri 16: Reopens the draft, recommendation still blank | _____ |  |

## Scores

A tick means the step scores high on that question.

_____

## The step to build first

**_____**

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

_____
