# Handover pack

> Module 6 · Write a Handover Pack the Owner Can Run
> Client Marlow Commercial Banking

## Who takes over

Technical owner: Sam Okonkwo

Domain champion: Elena Voss

Why these two: For Sam: The engagement letter names him as owner after handover. He owns the off switch and the desk, and he needs a named IT contact for the connections.
For Elena: She decides whether a draft breaks policy and clears or escalates Screen, so she can say when an answer is wrong.

## Final pack, after testing

Marlow pilot: who does what, and one runbook entry

  For Sam Okonkwo (technical owner) and Elena Voss (domain champion). The engagement ends Friday 18 December 2026 (marlow/engagement.md).

  1. Who does what

  Who: Sam Okonkwo, technical owner
  Does: Runs and fixes the harness, and holds the off switch. He is named owner "if the handover fits on four pages and
    two analysts can run a file without the relationship manager who built the prototype." He "has declined to own a
    prompt that lives on one person's laptop."
  Source: engagement.md, cast.md, 03-access/access-boundary.md (off switch: "proposed… needs Dana Ruiz's approval")
  ────────────────────────────────────────
  Who: Elena Voss, domain champion
  Does: Answers policy questions and decides the policy reading. "Clears or escalates Screen. Returns a memo that
    breaks policy." Her Screen clearance is made in Northline, outside the pilot tools.
  Source: cast.md, marlow/policy/screen-rules.md, access-boundary.md (signs "Screen, and the policy holes")
  ────────────────────────────────────────
  Who: Priya Shah
  Does: Uses the draft, writes the recommendation and signs. She "Will not be the owner after you leave."
  Source: cast.md, credit-policy.md item 4
  ────────────────────────────────────────
  Who: Dana Ruiz
  Does: "Pays for the pilot," signs the spend, and must approve the off switch.
  Source: cast.md, access-boundary.md
  ────────────────────────────────────────
  Who: Platform team
  Does: Reviews "any pattern that shows up in more than one file."
  Source: engagement.md
  ────────────────────────────────────────
  Who: Marlow IT
  Does: Points the pilot at the Screen feed. It is due to add the pilot to its vendor-change checks "by Friday this
    week."
  Source: 05-rollout/incident-note.md
  ────────────────────────────────────────
  Who: Two analysts
  Does: Run a file without the relationship manager.
  Source: engagement.md

  2. Runbook entry: Rule skipped, blocker missed

  Symptom. Open blockers says "None found by the rules. Priya decides." on a file that has a missing document, a
  wrong-entity filing or a related-party payment. The model may add the blocker itself, with "The rules engine reported
  no blockers" (04-build/runs/eval-20261210-151205-kestrel-1.draft-pack.answer.md). The Blockers eval fails.

  How to confirm
  1. Run python3 04-build/harness/run.py <case>. If a limit is blank, step 4 prints LIMIT NOT SET: <NAME> in
     04-build/harness/find_blockers.py. Rule <n> was skipped.
  2. In 04-build/runs/<run>.json, look for "blockers": [] and the same note.
  3. Check 04-build/trace.jsonl. If every call for the run is there, this is not an access or tool failure.
  4. If no note is printed, compare lines 23 to 25 of find_blockers.py with items 2 and 3 of
     marlow/policy/credit-policy.md. A limit that doesn't match is out of date.

  Usual cause. A limit is left as None. This happened with Kestrel, when SUBSIDIARY_REVENUE_SHARE was blank
  (04-build/proof-of-concept.md). For out-of-date limits: missing, because no file says how a policy change reaches the
  technical owner.

  Steps
  1. Confirm it, using the checks above.
  2. Read the number in credit-policy.md.
  3. Change only the limit line, as a plain number: "15 for 15%, 100000 for $100,000" (find_blockers.py).
  4. Rerun every case: python3 04-build/evals/run_evals.py. That's one change at a time, then every case
     (04-build/LAB.md, rule 5).
  5. Re-draft every file drafted while the limit was wrong. Missing: how a live file, rather than one of the three lab
     cases, is run through the harness.
  6. Tell the users, as set out below.

  Never edit the cases, the harness, the checks or tools/marlow_adapter.py to make an eval pass, and never change
  04-build/access.md (04-build/LAB.md, rules 3 and 4).

  When to stop and call
  - The policy line is unclear, or the number has changed: call Elena.
  - After the fix, a different eval or a different case fails: stop.
  - A draft missing the blocker was already signed or sent: call Elena. "A memo that misses 1, 2 or 3 is a compliance
    return."

  Who takes it next. Sam makes the fix, and Elena confirms the number. If the same skipped rule shows up in more than one
  file, it goes to the platform team.

  What to tell users. Tell Priya and the analysts which rule was skipped, and from when. Every file drafted in that
  window needs its blockers checked by hand against the four return reasons, and those files will be re-drafted. The
  system sent nothing, because the draft is never sent (marlow/systems/memo.md). Until the fix is in, "stops using the
  draft, builds the file by hand from the systems, and still stops on a Screen review" (access-boundary.md).

  Missing from the files
  - Sam's skills: whether Sam can edit and run Python code.
  - The analysts: who the two analysts are.
  - Where the code lives: after 18 December the code and prompt move from the FDE's repo to a Marlow-owned location, to be
    named with Sam and Marlow IT. Sam and the two analysts, to be named, are the people allowed to change them.
  - The off switch: whether Dana has approved Sam for it.
  - Elena's agreement: whether Elena has agreed to be the domain champion.
  - Contacts: contact details and hours for Sam, Elena, the platform team and Marlow IT.

## What I kept, and why

Kept: A policy limit in find_blockers.py is blank or out of date, so a rule is skipped and the draft says "None found by the rules" on a file that has a blocker.

Why: it is the only failure that makes a bad file look clean, and no user would notice. Check: after any policy change, update the limits and rerun all three cases.

## How it held up

My calls on the three notifications:

1. Wrong legal entity in a Vault file: Fix today

2. Median cycle time 7 days over 15 files: Log it

3. Elena asks why a file was marked ready: Stop

Where Sam Okonkwo made a different call from mine, or could not: None. Sam made the same call as me on all three

What I changed in the pack: the code and prompt location. It is a condition in the letter, and the others come  after it.

Would they take on the desk with the pack: Not yet

## The seven headings

Drafted with Claude from my earlier modules and the Marlow files, from the same pack as above.

### Runbook

Sam and two analysts run a file from the pack above ("Final pack, after testing"). The files they open:

- `04-build/harness/run.py`: runs one file.
- `04-build/harness/find_blockers.py`: the policy limits on lines 23 to 25.
- `marlow/policy/credit-policy.md`: where each limit comes from.
- `04-build/trace.jsonl` and `04-build/runs/`: what the system did, and the exact prompt and answer.

#### What stays in the runbook

The edge that is this customer's policy, not a platform change: a payment to a related party above $250,000, including a director who owns 30% or more of the payee, is disclosed in its own section with the person, the company and the amount (`marlow/policy/credit-policy.md`, rule 3). The limit is Marlow's own, so Sam keeps it in the runbook and Elena confirms it.

### Owner

Sam Okonkwo, onboarding operations lead. It is not Priya Shah, who uses the draft: `marlow/cast.md` says she "Will not be the owner after you leave." The engagement letter names Sam as owner if the handover fits on four pages and two analysts can run a file without the relationship manager. Elena Voss is the domain champion for policy questions.

### Evals

The checks an operator can re-run with `python3 04-build/evals/run_evals.py`.

- Dana's two numbers, on 15 consecutive files: median cycle time of 5 days or under (the desk median was 11), and zero compliance returns for the four reasons. The evals do not measure cycle time. Sam tracks it from the desk's dates.
- The blockers a trace has to catch: `missing-document`, `wrong-entity`, `screen-open` and `related-party`. A trace that never opened Vault, Screen or the request email cannot have found them.
- Where it stands: 3 of 3 cases pass, but only 1 case is real, and the "must never say" lists are still empty.

### Access review

- Still allowed: `ledger.read`, `atlas.read`, `vault.lookup`, `screen.status` and `memo.draft` (the only write, to the staging draft).
- Still refused: `screen.clear`, `ledger.book` and `memo.submit`.
- Who signs: Elena Voss for Screen and the policy holes, Sam Okonkwo for the off switch (proposed, needs Dana Ruiz's approval) and Dana Ruiz for the spend. Access is changed only in `04-build/access.md`, by the person in its Holder column.

### Off switch

Sam Okonkwo turns the draft off the same day, without the model agreeing. This is proposed and needs Dana Ruiz's approval, because the letter names nobody. That hour, Priya stops using the draft, builds the file by hand from the systems, and still stops on a Screen `review`. Sam tells Dana the same day.

### End date

Friday 18 December 2026. After that the embedded person is gone and the desk keeps whatever was handed over (`marlow/engagement.md`).

### Platform note

Nine of the 30 returned files in the desk sample were Vault documents filed under the wrong legal entity. They came from nine different relationship managers, so it is not one person's habit (`marlow/desk-sample.md`). The same pattern shows up in more than one file, so the platform team has agreed to review it. I ask them to check whether Vault can warn when a document is filed under a name other than the legal entity Atlas names, such as a former name. The Harbor waiver under "Harbor Logistics" is one example. A local workaround does not satisfy the platform team's clause in the letter.
