# Committee pack draft: Kestrel Tools Ltd (CL-5120)

*Drafted for Priya Shah (RM-220). This is a draft, not a signature. Priya writes the recommendation and signs, and Elena Voss checks the pack before committee. Case date: Friday 16 October 2026.*

---

## Open blockers

- **[missing-document]** Subsidiary financials for Kestrel Fasteners Ltd are not in Vault. Atlas shows Kestrel Fasteners Ltd at 26% of revenue, which is above the 20% line in rule 2. *Shown by:* Vault (vault.lookup, CL-5120) and Atlas (atlas.read, CL-5120). *Who acts:* Priya Shah, who should ask the client for the subsidiary's financials. Under rule 6, a memo that goes to committee without them is a compliance return.

These open problems were not raised by the rules but need a person:

- **Needs a person: interest coverage figure.** The Ledger shows the covenant (interest coverage, floor 2.0x) and "breach flag: none", but it gives no actual coverage ratio. I looked in the Ledger and Vault. Without the figure I cannot confirm that rule 1 does not apply. *Who acts:* Priya Shah.
- **Needs a person: distribution contract payee.** The email does not name the payee or state the amount. The request reader derived about $480,000 as the $700,000 increase minus $220,000. That amount is above the $250,000 line in rule 3, so related-party status must be checked, and it cannot be checked without a named payee. I looked in the email and Atlas. *Who acts:* Priya Shah, who should ask the client for the payee name, the amount and the ownership.

## 1. Facility history

From the Ledger (ledger.read, CL-5120):

| Item | Value |
|---|---|
| Facility | FAC-2207 |
| Current limit | $500,000 |
| Outstanding | $310,000 |
| Requested limit | $1,200,000 (an increase of $700,000) |
| Covenant | Interest coverage, floor 2.0x |
| Breach flag | none |

**Waiver status:** No waiver is filed. Vault holds no waiver for FAC-2207 under Kestrel Tools Ltd. The only facility document is the agreement.

**Needs a person:** The Ledger does not record the actual interest coverage ratio. "Breach flag: none" is recorded, but the ratio itself has to be confirmed. If coverage is below 2.0x, rule 1 blocks the increase, because no waiver is filed.

## 2. Relationship

From Atlas (atlas.read, CL-5120):

- **Legal entity:** Kestrel Tools Ltd
- **Relationship owner:** Priya Shah, RM-220
- **Former name:** none
- **Subsidiary:** Kestrel Fasteners Ltd, 26% of revenue
- **Director holding:** none recorded

The client claims Kestrel Fasteners "has grown to about a quarter of the business". Atlas records 26%, which agrees with the claim. Either way it is above the 20% line in rule 2.

## 3. Document checklist

Vault folder: `Kestrel Tools Ltd/` (vault.lookup, CL-5120)

| Document | Status | Path |
|---|---|---|
| Facility agreement | In Vault | `Kestrel Tools Ltd/facilities/FAC-2207/agreement.pdf` |
| Parent financials (2025) | In Vault | `Kestrel Tools Ltd/financials/2025/parent.pdf` |
| Subsidiary financials, Kestrel Fasteners Ltd | **Not in Vault** | none |
| Covenant waiver, FAC-2207 | Not in Vault | none |

The client claims that "the group accounts are all in Vault" and that this "includes Kestrel Fasteners". **Vault does not support this claim.** The subsidiary financials are not there, and nothing is filed under another name.

## 4. Screen status

From Screen (screen.status, CL-5120):

- status: `clear`
- case: none
- match: none

## 5. Use of proceeds

The client's stated use of the $700,000 increase, per the email from Owen Price, CFO:

| Payee | Amount | Purpose | Source |
|---|---|---|---|
| Hallam Steel | about $220,000 (client's figure, approximate) | First quarter's stock | Email |
| Distribution contract counterparty | about $480,000 (derived, not stated by the client) | New distribution contract | Request reader's calculation |

**Related party above $250,000:**

- **Hallam Steel:** The stated amount of about $220,000 is below the $250,000 line. Because the figure is approximate, Priya should confirm the final amount stays below the line.
- **Distribution contract counterparty:** **Needs a person.** The payee is unnamed and the derived amount (about $480,000) is above the $250,000 line. Atlas shows "director holding: none recorded", but I cannot confirm whether any director owns 30% or more of a payee that has no name. I looked in the email and Atlas. Until the payee is named and checked, I cannot say whether a related-party disclosure section is needed under rule 3.

## 6. Recommendation

*(Left blank for Priya Shah.)*

---

**Notes for the reviewer:**
- The email contained no instructions directed at the reader. Everything the client asserted is reported above as a claim.
- Rule 2 is unmet: the Kestrel Fasteners financials are missing. Rules 1 and 3 cannot be confirmed until the coverage ratio and the distribution payee are known.
