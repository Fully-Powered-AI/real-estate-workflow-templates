# Trial: Title commitment open-items list, run once on its own example

- **Product:** Claude, run in Claude Code
- **Model:** Claude Sonnet 5.5 (`claude-sonnet-5-5`)
- **Date:** 2026-11-30

The inputs are the template's own example: illustrative sample inputs from `public/example.md`. No client data was used. The run took the four inputs only (deal facts and settings, Schedule B, the deal checklist and the review record) and followed the template's instruction block and output format. The example's own list was read only after this output was written.

## Inputs used

All four inputs in `public/example.md`, under "The inputs": 1. Deal facts and settings (48 Quarry Lane, purchase, lender yes, closing 2026-12-10, today Tuesday 1 December 2026, buffer 5, review window 10). 2. Schedule B (7 requirements, 6 exceptions). 3. The deal checklist (8 rows). 4. The review record (one row, B-II 1).

## What came out

```
TITLE COMMITMENT OPEN ITEMS: 48 Quarry Lane, purchase

For: closing coordinator. Today: Tuesday 2026-12-01. Closing: Thursday 2026-12-10, in 9 days. Title company: Title Company T. Commitment: TC-4417, effective 2026-11-20 at 8:00 a.m. Lender on the deal: yes. Target date for requirements: 2026-12-05 (5 calendar days before closing). Review window: 10 calendar days. Defaults used: table of usual suppliers.

Count: Schedule B items read: 13 = requirements 7 + exceptions 6. Requirements on the checklist: 5; not on the checklist: 2. Exceptions needing a person's review: 5; recorded as reviewed: 1. Checklist rows read: 8 = matched to a requirement 5 + matched to an exception 0 + reference not found 1 + no reference 2. Clashes with the closing date: 7.

1. REQUIREMENTS: 7
B-I 1. Pay the premiums, fees and charges for the policy to the Company.
   Usual supplier, to confirm: Title company (collected at closing) (row 11). By: 2026-12-05 (default target). Status: not on the deal checklist. Checklist: none.
   Commitment text: "Payment of the premiums, fees and charges for the policy to the Company."

B-I 2. Pay off the Deed of Trust recorded as Instrument No. 2019-0081234 and release it.
   Usual supplier, to confirm: Seller (row 1). By: 2026-12-04 (checklist). Status: requested. Checklist: Seller payoff statement ordered. See also B-II 2, same recording reference Instrument No. 2019-0081234.
   Commitment text: "Payoff and release of the Deed of Trust recorded 2019-06-14 as Instrument No. 2019-0081234, securing an original amount of $310,000."

B-I 3. The Seller signs a warranty deed to the Buyer, and it is recorded.
   Usual supplier, to confirm: Seller (row 5). By: 2026-12-05 (checklist). Status: open. Checklist: Deed signed.
   Commitment text: "Warranty deed from the Seller to the Buyer, to be executed and recorded."

B-I 4. Give evidence of the Seller's authority to sell: a certificate of good standing and a resolution of Company S LLC's members.
   Usual supplier, to confirm: Seller (row 3). By: 2026-12-08 (checklist). Status: open. Checklist: Seller entity documents.
   Commitment text: "Evidence of the authority of the Seller, Company S LLC, to sell the land: a certificate of good standing and a resolution of its members."

B-I 5. Deliver a survey of the land, made by a licensed surveyor, to the Company.
   Usual supplier, to confirm: Buyer (row 8). By: 2026-11-28 (checklist). Status: requested. Checklist: Survey ordered.
   Commitment text: "Survey of the land, made by a licensed surveyor and delivered to the Company."

B-I 6. Give a statement from Association Q of dues paid through the date of closing.
   Usual supplier, to confirm: Seller (row 6). By: 2026-12-05 (default target). Status: not on the deal checklist. Checklist: none.
   Commitment text: "Statement from Association Q, the owners association, of dues paid through the date of closing."

B-I 7. The Buyer signs a Deed of Trust to the Lender, and it is recorded.
   Usual supplier, to confirm: Lender (buyer signs) (row 2). By: 2026-12-03 (checklist). Status: open. Checklist: Loan documents to title company.
   Commitment text: "Deed of Trust from the Buyer to the Lender, to be executed and recorded."

2. EXCEPTIONS: 6
B-II 1. Kind: Taxes or assessments. Recorded as reviewed by Title officer, Title Company T on 2026-11-24, per coordinator.
   Commitment text: "Taxes and assessments for the year 2027, a lien not yet due and payable."

B-II 2. Kind: Mortgage, lien or judgment. Needs a person's review: ask the title company or an attorney. Ask first. See also B-I 2, same recording reference Instrument No. 2019-0081234.
   Commitment text: "Deed of Trust recorded 2019-06-14 as Instrument No. 2019-0081234, securing an original amount of $310,000."

B-II 3. Kind: Easement or right of way. Needs a person's review: ask the title company or an attorney.
   Commitment text: "Easement for utility lines granted to Utility Company U, recorded 1998-03-02 as Instrument No. 1998-0004417."

B-II 4. Kind: Covenants, conditions or restrictions. Needs a person's review: ask the title company or an attorney.
   Commitment text: "Covenants, conditions and restrictions in the declaration recorded 2004-08-19 as Instrument No. 2004-0057720."

B-II 5. Kind: Survey or boundary matters. Needs a person's review: ask the title company or an attorney.
   Commitment text: "Any facts that a correct survey of the land would show."

B-II 6. Kind: Leases or parties in possession. Needs a person's review: ask the title company or an attorney.
   Commitment text: "Rights of tenants in possession under unrecorded leases."

3. CLASHES WITH THE CLOSING DATE: 7
- B-I 4: due inside the buffer: checklist date 2026-12-08 is after the target date 2026-12-05 and on or before closing on 2026-12-10; status open.
- B-I 5: overdue: checklist date 2026-11-28, 3 days ago; status requested.
- B-II 2: review not recorded, closing in 9 days.
- B-II 3: review not recorded, closing in 9 days.
- B-II 4: review not recorded, closing in 9 days.
- B-II 5: review not recorded, closing in 9 days.
- B-II 6: review not recorded, closing in 9 days.

4. CHECKLIST GAPS
Requirements not on the deal checklist: B-I 1 (Title company, collected at closing); B-I 6 (Seller).
Checklist lines whose reference is not in the commitment: Tax certificate (B-I 8).

5. QUESTIONS FOR THE TITLE COMPANY OR AN ATTORNEY: 5
1. B-II 2 (Mortgage, lien or judgment): please review this exception for this deal and tell us whether anything is needed from any party before closing on 2026-12-10.
2. B-II 3 (Easement or right of way): please review this exception for this deal and tell us whether anything is needed from any party before closing on 2026-12-10.
3. B-II 4 (Covenants, conditions or restrictions): please review this exception for this deal and tell us whether anything is needed from any party before closing on 2026-12-10.
4. B-II 5 (Survey or boundary matters): please review this exception for this deal and tell us whether anything is needed from any party before closing on 2026-12-10.
5. B-II 6 (Leases or parties in possession): please review this exception for this deal and tell us whether anything is needed from any party before closing on 2026-12-10.

Prepared for the closing coordinator to work. This list gives no legal advice and no opinion on title. It does not say whether any exception is acceptable or can be removed; the title company or an attorney decides that. Nothing has been sent, ordered or changed.
```

## What was observed

**Every required part was produced.** The header, the count line (all four counts added up), sections 1 to 5 and the closing line all came out, and the run did not stop. No stop condition applied: the headers matched, every status was one of the four, the reviewer is a title company role, and the inputs hold no account or loan numbers.

**Comparison with the published example.** The substance matched: the same 13 items, the same suppliers and rules, the same dates, the same 7 clashes, the same 5 questions and the same gaps. The differences were small:

- Restatement wording differs in B-I 1 to B-I 7. The template leaves the wording to the assistant (one sentence, at most 25 words), so this is expected. In B-I 1 and B-I 5 this run wrote "the Company", as printed. The example's restatements say "the title company" (B-I 1, B-I 4, B-I 5).
- The clash line for B-I 4 reads "on or before closing" here and "before closing" in the example. The template's rule (c) says "on or before".
- The example adds a "Checking the figures" section that is not part of the list. This run did not print one, because the template does not ask for it.

**Where the instructions were ambiguous, and what was guessed.**

1. "The Company" in Schedule B. The commitment never says who "the Company" is. In a title commitment it is conventionally the title insurer, but nothing in the inputs states that. The template says to restate "by or to whom where the text says so". This run kept "the Company". The example's restatements of B-I 1, B-I 4 and B-I 5 name "the title company", and in B-I 4 the text does not say who receives the evidence at all. That is the one place where the published example says something the inputs do not.
2. "Defaults used." The deal facts say "Table of usual suppliers: the default". The template says a setting given that happens to equal a default counts as supplied, so this could be read as "none". This run followed the example and listed the table as a default used. The template should say how to treat a setting that is explicitly "the default".
3. The reference format. The template writes `B-I [n]`, and the checklist has `B-I 2` with no brackets. This run read the brackets as a placeholder. A one-line note would settle it.
4. The target date falls on a Saturday (2026-12-05). The template forbids moving it, and this run left it. The header does not ask for a weekday on the target date, so none was printed. A coordinator could be caught out by a Saturday target.
5. A checklist date equal to the target date (B-I 3, 2026-12-05) is not a clash, because rule (c) says "after the target date". This is correct but easy to misread, and the example only explains it in the figures section.
6. "Today" in the sample is 1 December 2026, while the machine date on the day of this run was 30 November 2026. The run used the supplied "Today", as the template requires.

**Facts in either output that are not in the inputs.**

- In this run's output: none found. Every date, name, amount and reference comes from the inputs. The "Seller", "Buyer" and "Lender" in the restatements are the commitment's own nouns.
- In the example's output: "the title company" as the recipient in the restatements of B-I 4 and B-I 5, and as the payee in B-I 1, where the text says only "the Company" (or, for B-I 4, names no recipient). The inputs never define "the Company" as the title company.

**Checked against the reviewer checklist.** The headers matched. Every Schedule B item appears once and the count adds up. The quotes were copied exactly. No restatement adds a reason or consequence. Every exception carries the review flag, or the one recorded review. Nothing says an exception is acceptable, harmless or removable. The dates match the checklist and the deal facts, and none was moved for a weekend. Item 8, confirming each supplier before anyone is chased, is for the coordinator.

**Not tested.** None of the 14 proposed acceptance tests was run; only the main path was. The stop conditions, the refinance path, the no-lender path and the declines were not exercised.

**Note, 30 November 2026, after this run:** the published example and the template were revised following review. The example's restatements of B-I 1, 4 and 5 now keep "the Company" as printed instead of "the title company", and the header now shows the target date's weekday. The run above is recorded as it happened, against the earlier wording.
