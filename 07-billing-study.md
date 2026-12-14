# Medical Billing Study Notes

Coding decides what the claim says. Billing makes sure the claim goes out clean, gets paid, and gets fixed when it does not. These notes follow the claim from the front desk to the final posting.

## The claim lifecycle, step by step

1. **Patient registration and insurance capture.** Demographics and insurance details are collected and checked for accuracy. A wrong policy number here becomes a denial later.
2. **Eligibility verification.** Coverage is confirmed before or at the visit: is the policy active, what is covered, what are the copay, deductible, and authorization rules?
3. **Prior authorization.** Services that require approval are authorized in advance and the authorization number is recorded for the claim.
4. **Charge entry.** The services from the visit are entered as charges, matched with the codes the documentation supports.
5. **Claim scrubbing and submission.** The claim passes edits in the billing software or clearinghouse, then goes to the payer on the CMS-1500 form or the electronic 837P.
6. **Payer processing.** The payer adjudicates each line: pay, reduce, or deny.
7. **Payment posting.** The remittance advice (the ERA or paper EOB) is posted line by line: payments, contractual adjustments, and patient responsibility.
8. **Denial management and appeals.** Denied lines are corrected and resubmitted, or appealed with documentation, inside the payer's deadline.
9. **Patient billing and follow up.** Remaining patient balances are billed, and unpaid accounts are worked until resolved.

## The CMS-1500: key boxes

- **Box 21**: the diagnosis list, ICD-10-CM codes labeled A through L. This is the why of the claim.
- **Box 24**: the service lines, one row per service, with dates, the CPT or HCPCS code, charges, and units.
- **Box 24E**: the diagnosis pointer on each service line, the letter from Box 21 that makes that service medically necessary.
- **Box 24D**: the procedure code and any modifiers for that line.
- **Box 33**: the billing provider information, who is sending the claim and being paid.

## Charge entry

Charge entry is the data entry heart of billing: turning the visit's services into clean, coded charges. Accuracy here decides whether the claim pays the first time. The charge entry specialist checks that codes, units, modifiers, and pointers all line up before the claim is built.

## Eligibility verification

Verifying eligibility means confirming active coverage and the plan's rules before the service, or as close to it as possible. It prevents the most avoidable denial of all: the patient was never covered on that date.

## Prior authorization basics

Some services pay only with advance approval. The biller or authorization specialist confirms which services need it, submits the request with the diagnosis and procedure codes, tracks the approval, and puts the authorization number on the claim. A missing authorization is one of the most common denial reasons, and one of the hardest to appeal after the fact.

## Payment posting

Payment posting applies the payer's decision to the account, line by line. The poster matches each payment and adjustment to its service line, moves deductibles and coinsurance to patient responsibility, and flags any line that paid wrong or denied so it can be worked. Clean posting is what makes the accounts receivable numbers trustworthy.

## Denials and appeals

A denial is the payer saying no, with a reason. The workflow: read the reason code, find the root cause (a coding error, a missing authorization, a registration error, a timely filing problem), fix what can be fixed, and resubmit or appeal with documentation before the deadline. Appeals need evidence: the note, the authorization, proof of timely filing.

## Common CARC codes

Claim Adjustment Reason Codes (CARCs) appear on the remittance advice and explain every adjustment. The ones seen most:

| CARC | Meaning |
| --- | --- |
| CO-45 | Charge exceeds the contracted fee schedule amount. The standard contractual adjustment. |
| CO-97 | The benefit for this service is included in the payment for another service already adjudicated. A bundling denial. |
| CO-16 | Claim lacks information or has submission errors. Usually paired with a remark code saying what is missing. |
| CO-197 | Precertification or authorization absent. The service needed approval that was not obtained. |
| CO-29 | The time limit for filing has expired. A timely filing denial. |
| PR-1 | Deductible amount. Patient responsibility, moved to the patient. |
| PR-2 | Coinsurance amount. Patient responsibility, moved to the patient. |
| PR-3 | Copayment amount. Patient responsibility, moved to the patient. |

The group code in front matters too: CO means the provider absorbs it under contract, PR means the patient owes it, and OA means another payer or adjustment applies.

## How these notes map to the jobs

- **Medical Billing Specialist**: owns the whole lifecycle above, from claim build to follow up.
- **Charge Entry Specialist**: lives at step 4, entering clean charges with correct codes, units, and pointers.
- **Payment Posting Specialist**: lives at step 7, posting remittances line by line and flagging problem lines.
- **Denials and Appeals Specialist**: lives at step 8, working CARC reasons, fixing root causes, and filing appeals on deadline.

Each title is one slice of the same cycle, which is why billing experience in any of them counts as coding related experience.
