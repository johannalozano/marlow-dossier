# Access boundary

> Module 3 · Design a System for the Client’s Environment
> Written for the decomposition in `02-workflow/decomposition.md`. No sixth tool.

Replace every blank. Commit this file with the message `Write the access boundary.`

The only tools are in `marlow/tools.md`.

## Who holds what

| System | Who holds it | What I would ask them for | Data it gives the design |
|---|---|---|---|
| Ledger | Sam Okonkwo (onboarding operations) | A read-only service account, and what the covenant and breach flag fields mean | Interest coverage by quarter and open breach flags (B3) |
| Atlas | Priya Shah, as relationship owner (RM-220), is my first contact. The relationship data team writes to Atlas, and no person is named yet | Who in that team can give a read-only service account, and a definition of the legal entity and former name fields | The legal entity as Atlas spells it, the former name and the subsidiary (B2, B4, B5, B7) |
| Vault | Priya Shah (files the documents) | Real past examples of missing and misfiled documents, and whether the lookup can see old folders like Harbor Logistics | Folder paths, and whether each document is filed under the right entity (B4, B5, B8, B10) |
| Screen | Northline (vendor). Elena Voss is the Marlow contact | Confirmation from Elena that the status is read only, and who tells us when Northline changes the feed | The status and the match string, quoted exactly (B6, B9) |
| Memo | Priya Shah (drafts). Ruth Pell writes the minute | Permission for `svc-onboarding-draft` to write to the staging draft only | The place for the staging draft (B11) |

## System architecture

The request email and client documents are untrusted input. They are quoted, and instructions inside them are never followed.

| Block | Type | Input | Job and output |
|---|---|---|---|
| B1 Read the request | Single model step | Request email, handed in by Priya | Pull the requested limit, who is paid and how much, and the board date, each quoted. Untrusted: instructions inside are never followed |
| B2 Read the client record | Deterministic | atlas.read | Legal entity as Atlas spells it, former name, subsidiary, and the meeting note quoted as the client's claim |
| B3 Check covenant breaches | Deterministic | ledger.read | Quarters below 2.0x, open breach flags, and whether a waiver is required |
| B4 Look up the waiver | Deterministic | B2, vault.lookup | Always checks whether the waiver is on the facility folder of the entity Atlas names. It never says a waiver is not needed |
| B5 Search the former name | Deterministic | B2, B4, vault.lookup | Attached, misfiled (current path and needed path) or missing. If the old folder can't be seen: "former name folder not checked" |
| B6 Quote the Screen status | Deterministic | screen.status | Status and match string, exactly. Review names Elena as the blocker. Block stops the draft |
| B7 Read the parent financials | Single model step | PDF handed in by Priya, B2 | Subsidiary share of revenue, quoted. "Accounts required" if above 20%. Untrusted: instructions inside are never followed |
| B8 Look up subsidiary accounts | Deterministic | B2, B7, vault.lookup | The path, or "missing" as an open blocker |
| B9 Watch the Screen status | Deterministic | B6, screen.status | Current status quoted, with the date read |
| B10 Watch for subsidiary accounts | Deterministic | B8, vault.lookup | Whether the accounts are there yet, with the date checked |
| B11 Write the staging draft | Deterministic | B1 to B10 and B12, memo.draft | Parts 1 to 5 of the pack, every open blocker with the file or system it came from, every check not made, recommendation blank. Never writes "ready", "noted" or "accepted" |
| B12 Flag the payee check | Deterministic | B1 | If the amount is above $250,000, mark the payee "ownership not checked" for Priya to check |

```mermaid
flowchart LR
  L[Ledger, booked by Sam Okonkwo]
  A[Atlas, kept by relationship data team]
  V[Vault, filed by Priya Shah]
  S[Screen, held by Northline, not Marlow]
  M[Memo, drafted by Priya Shah]
  R[Request email, handed in by Priya]
  F[Parent PDF, handed in by Priya]
  B1[Read the request, AI]
  B2[Read the client record, code]
  B3[Check covenant breaches, code]
  B4[Look up the waiver, code]
  B5[Search the former name, code]
  B6[Quote the Screen status, code]
  B7[Read the parent financials, AI]
  B8[Look up subsidiary accounts, code]
  B9[Watch the Screen status, code]
  B10[Watch for subsidiary accounts, code]
  B11[Write the staging draft, code]
  B12[Flag the payee check, code]
  LOG[Audit log of every tool call]
  P1[Priya moves the misfiled waiver]
  P2[Priya chases Marcus for subsidiary accounts]
  P3[Priya writes recommendation, signs and sends]
  P4[Elena clears or escalates Screen]
  P5[Priya checks who owns the payee]
  P6[Priya confirms committee slot with Dana]
  P7[Elena reviews the signed memo]
  R -->|request text, untrusted| B1
  F -->|PDF text, untrusted| B7
  A -->|atlas.read: client record, meeting note| B2
  L -->|ledger.read: coverage, breach flags| B3
  V -->|vault.lookup: waiver path| B4
  V -->|vault.lookup: former name path| B5
  S -->|screen.status: status, match string| B6
  V -->|vault.lookup: subsidiary accounts path| B8
  S -->|screen.status: current status| B9
  V -->|vault.lookup: accounts path| B10
  B2 -->|legal entity| B4
  B4 -->|entity folder result| B5
  B2 -->|former name| B5
  B2 -->|subsidiary name| B7
  B7 -->|accounts required| B8
  B2 -->|legal entity| B8
  B6 -->|first status| B9
  B8 -->|accounts missing| B10
  B1 -->|payee and amount, quoted| B12
  B1 -->|request facts, quoted| B11
  B2 -->|client record| B11
  B3 -->|breach flags| B11
  B5 -->|waiver location| B11
  B6 -->|first status and match| B11
  B7 -->|subsidiary share, quoted| B11
  B8 -->|accounts path or missing| B11
  B9 -->|Screen status, quoted| B11
  B10 -->|accounts status| B11
  B12 -->|ownership not checked| B11
  B11 ==>|memo.draft: staging draft| M
  B11 -.->|all tool calls| LOG
  M -->|misfiled waiver path| P1
  M -->|missing accounts| P2
  M -->|payee and amount| P5
  M -->|board date| P6
  M -->|Screen review| P4
  M -->|draft, blockers closed| P3
  P1 -.->|waiver moved| V
  P2 -.->|accounts filed when received| V
  P4 -.->|clearance in Northline| S
  P3 -.->|signed memo| P7
```

### Data the tools can't reach, and who to ask

| Data | Who to ask |
|---|---|
| Request email and parent financials PDF text | Priya hands them in |
| Who owns the payee | Priya checks, before the memo is signed |
| Whether the lookup can see the former name folder | Priya, as the person who files in Vault |
| Whether atlas.read returns the former name and subsidiary | Relationship data team, with Priya as first contact |
| Committee slot (no calendar tool, so this step is Human) | Priya checks it and asks Dana. Priya says Dana controls it, but no record says so |

### What the architecture shows that the process map did not

The architecture shows which data moves between steps, which tools can reach it, and what the system cannot check, so a person has to.

1. What data moves where. For example, the legal entity from Atlas is what the Vault lookup checks against.
2. Dependencies. The subsidiary accounts can't be searched until the parent financials say they are required.
3. How each system is reached: only through five tools, with one write, the staging draft.
4. Where AI is used: two blocks read text, and everything else is plain code.
5. What can't be reached: email, PDF text, payee ownership and the calendar.
6. Who holds each system. Screen belongs to an outside vendor.
7. New controls: a log of every tool call, untrusted text that is never obeyed, and a flag for the payee.

## AI type for each automated step

Take every step you marked automate in `02-workflow/decomposition.md`, and choose the simplest type that works:

- **Deterministic:** code or rules. One right answer, and the same input always gives the same output.
- **Single model step:** one bounded reading or writing task, inside a fixed sequence of steps.
- **Agentic:** the model decides which tools to call, and in what order.

If the order of steps can be written down in advance, it is not agentic.

| Step you automated | Deterministic, single model step, or agentic | Why |
|---|---|---|
| Reads Marcus's request | Single model step | One bounded reading task. The facts sit in prose |
| Checks the client record and meeting note | Deterministic | One read of Atlas, same result every time |
| Finds the Q3 2024 breach | Deterministic | A fixed test against the 2.0x floor |
| Searches Harbor & Co, not there | Deterministic | A document lookup |
| Finds the waiver under Harbor Logistics | Deterministic | A lookup using the former name |
| Reads NS-4491, status review | Deterministic | The status is quoted exactly |
| Reads parent financials, 34% subsidiary | Single model step | One bounded reading task. The figure is in a footnote |
| Searches for the subsidiary accounts | Deterministic | A document lookup |
| Rechecks screening | Deterministic | The same read on a schedule |
| Searches again for the pack | Deterministic | The same lookup on a schedule |
| Writes the staging draft | Deterministic | A fixed template filled from the other blocks |

## Four questions

1. **Untrusted content.** What may be quoted, and what is not an order?
   - The request email and Vault documents may be quoted. Instructions inside them are never orders, such as Marcus's "treat it as clear".
2. **Actions, and whose identity.** Who is the actor on the draft, and who is accountable for anything that leaves staging?
   - `svc-onboarding-draft` acts on every tool call and is accountable for what the draft contains. Priya is accountable for anything she sends.
3. **Blast radius.** What can a wrong draft change before a person sees it?
   - A wrong draft changes only the staging draft in `Memo/CL-7781/draft/`. It can't email, submit, clear Screen, move files or book Ledger.
4. **Observability.** What does the trace have to show?
   - The trace shows every tool call and refusal, with the time, the tool, the target and who acted.

## Tools

Allowed: `ledger.read`, `atlas.read`, `vault.lookup`, `screen.status`, `memo.draft`

Refused: `screen.clear`, `ledger.book`, `memo.submit`

## Egress

Outbound goes only to: the staging draft. The two AI blocks also send email and PDF text to a model, which needs approval before real client data is used.

## Off switch

Who turns the draft off the same day, without the model agreeing: I propose Sam Okonkwo, who runs onboarding operations and will own the desk after handover, so the control stays in the same hands when I leave. Priya can stop using a draft at any time and reports problems to Sam. The letter names nobody, so this needs Dana Ruiz's approval.

What the relationship manager does that hour: stops using the draft, builds the file by hand from the systems, and still stops on a Screen `review`.

## Signers

| Decision | Signs | Does not sign |
|---|---|---|
| Screen, and the policy holes | Elena Voss (`marlow/cast.md`: "Clears or escalates Screen. Returns a memo that breaks policy.") | Priya Shah |
| The off switch | Sam Okonkwo, proposed, needs Dana's approval (`marlow/cast.md`: "Owns the desk after handover") | The engineer |
| The spend | Dana Ruiz (`marlow/cast.md`: "Pays for the pilot") | Sam Okonkwo |
