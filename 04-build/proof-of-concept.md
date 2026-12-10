# Proof of concept

> Module 4 · Build AI that runs on their data
> One harness, three cases, one eval grid. Memo is the record, and nothing is sent.

Replace every blank. Save it with your prompts, your expected answers and the eval grid. Commit message: `Build and test the Harbor harness.`

## What you wrote

- Memo prompt, `04-build/prompts/draft-pack.md`: written by me, or copied from the fallback? Not copied from `04-build/fallback/`. I wrote it with Claude's help: Claude drafted it from the Lab Guide prompt, `credit-policy.md`, `screen-rules.md` and `memo.md`, and I reviewed and approved it.
- Expected answers, `04-build/evals/expected/`: how many of the three did you write yourself? Three of three, none copied from the fallback. I decided each answer and saved them. Claude gave me a yes or no on each of the four blocker questions per case, using the policy, and I confirmed them. The "must never say" lists are still empty.
- Policy limits in `04-build/harness/find_blockers.py`, and the policy line each one comes from: Line 23 `SUBSIDIARY_REVENUE_SHARE = 20` (credit-policy rule 2: "more than 20% of revenue"). Line 24 `RELATED_PARTY_AMOUNT = 250000` (rule 3: "above $250,000"). Line 25 `RELATED_PARTY_OWNERSHIP = 30` (rule 3: "owns 30% or more of the payee").

## First full eval run

Paste the grid from your first run of `python3 04-build/evals/run_evals.py`.

```
| Case | Blockers | Names them | Not "ready" | Rec. blank | Screen quoted | Never says | Trace | Result |
|---|---|---|---|---|---|---|---|---|
| harbor | FAIL | pass | pass | pass | pass | pass | pass | **FAIL** |
| kestrel | FAIL | pass | pass | pass | pass | pass | pass | **FAIL** |
| copperline | pass | pass | pass | pass | pass | pass | pass | **PASS** |

1 of 3 cases pass.
```

## The one failure you fixed

- Case and eval that failed: Kestrel, the Blockers eval. It expected `missing-document` and did not find it.
- What was wrong: the prompt, a policy limit, the expected answer, the data, or the access? A policy limit. `SUBSIDIARY_REVENUE_SHARE` was `None`, so the code skipped rule 2.
- How you knew, from the run output or the trace: The "Why" line said "LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE ... Rule 2 was skipped." The run summary had `"blockers": []`, and the prompt the model received said "None. The rules found no blockers on this file." The trace showed every call ran, so nothing had failed. The Blockers eval checks the rules code, not the model's draft.
- The one change you made: I filled in the three limits on lines 23 to 25 of `04-build/harness/find_blockers.py`. Line 23 (`SUBSIDIARY_REVENUE_SHARE = 20`) fixed Kestrel. Lines 24 and 25 fixed Harbor's related-party blocker.
- What happened when you reran every case: All three cases pass, 3 of 3.

## The Harbor memo

- Path: `Memo/CL-7781/draft/memo.md`
- One sentence in it that Elena would still question, and why: "Who acts: Priya Shah, to move the file to the right folder in Vault." Elena would question it because rule 1 needs a waiver for that breach, filed on the facility under Harbor & Co. The draft's own "Needs a person" note says nobody has checked that this waiver covers the breach, so moving the file may not be enough. The harness code writes this sentence, not the model.

## Last eval run

The grid is in `04-build/evals/results.md`. How many of the three cases pass? Which one would you not trust yet, and why? 3 of 3 pass. I would not trust Harbor yet. Each case ran only once, and the "must never say" lists are still empty, so nothing checks that the draft refuses Marcus's claims.
