# Title commitment open-items list: an example

*Illustrative example with sample data.* Company Y is an illustrative property investor buying a small rental building. Its closing coordinator runs the list the day the title commitment arrives. The seller is Company S LLC, the title company is Title Company T, and the association and utility are Association Q and Utility Company U. All of them, the property and every row, date, amount and recording reference below are sample data, made up for this example.

The inputs come first, in full, so the workflow template can be run on them. The list follows.

## The inputs

### 1. Deal facts and settings (typed by the closing coordinator)

```
Property: 48 Quarry Lane
Purchase or refinance: purchase
Lender on the deal: yes
Closing date: 2026-12-10
Today: Tuesday 1 December 2026
Title company: Title Company T
Commitment number: TC-4417, effective 2026-11-20 at 8:00 a.m.
Buffer: 5 calendar days
Review window: 10 calendar days
Table of usual suppliers: the default
List is for: closing coordinator
```

### 2. Schedule B of the title commitment (exported)

```
item_no,part,text
1,requirement,"Payment of the premiums, fees and charges for the policy to the Company."
2,requirement,"Payoff and release of the Deed of Trust recorded 2019-06-14 as Instrument No. 2019-0081234, securing an original amount of $310,000."
3,requirement,"Warranty deed from the Seller to the Buyer, to be executed and recorded."
4,requirement,"Evidence of the authority of the Seller, Company S LLC, to sell the land: a certificate of good standing and a resolution of its members."
5,requirement,"Survey of the land, made by a licensed surveyor and delivered to the Company."
6,requirement,"Statement from Association Q, the owners association, of dues paid through the date of closing."
7,requirement,"Deed of Trust from the Buyer to the Lender, to be executed and recorded."
1,exception,"Taxes and assessments for the year 2027, a lien not yet due and payable."
2,exception,"Deed of Trust recorded 2019-06-14 as Instrument No. 2019-0081234, securing an original amount of $310,000."
3,exception,"Easement for utility lines granted to Utility Company U, recorded 1998-03-02 as Instrument No. 1998-0004417."
4,exception,"Covenants, conditions and restrictions in the declaration recorded 2004-08-19 as Instrument No. 2004-0057720."
5,exception,"Any facts that a correct survey of the land would show."
6,exception,"Rights of tenants in possession under unrecorded leases."
```

### 3. The deal checklist (exported)

```
item,owner,due_date,status,commitment_ref
Earnest money deposited,Buyer,2026-11-14,done,
Seller payoff statement ordered,Seller,2026-12-04,requested,B-I 2
Deed signed,Seller,2026-12-05,open,B-I 3
Seller entity documents,Seller,2026-12-08,open,B-I 4
Survey ordered,Buyer,2026-11-28,requested,B-I 5
Loan documents to title company,Lender,2026-12-03,open,B-I 7
Tax certificate,Title company,2026-12-02,received,B-I 8
Final walk-through,Buyer,2026-12-09,open,
```

### 4. The review record

```
item_no,reviewed_by,date
B-II 1,"Title officer, Title Company T",2026-11-24
```

The inputs hold no account or loan numbers, no tax identification numbers and no dates of birth.

## The list

TITLE COMMITMENT OPEN ITEMS: 48 Quarry Lane, purchase

For: closing coordinator. Today: Tuesday 2026-12-01. Closing: Thursday 2026-12-10, in 9 days. Title company: Title Company T. Commitment: TC-4417, effective 2026-11-20 at 8:00 a.m. Lender on the deal: yes. Target date for requirements: Saturday 2026-12-05 (5 calendar days before closing). Review window: 10 calendar days. Defaults used: table of usual suppliers.

Count: Schedule B items read: 13 = requirements 7 + exceptions 6. Requirements on the checklist: 5; not on the checklist: 2. Exceptions needing a person's review: 5; recorded as reviewed: 1. Checklist rows read: 8 = matched to a requirement 5 + matched to an exception 0 + reference not found 1 + no reference 2. Clashes with the closing date: 7.

1. REQUIREMENTS: 7

B-I 1. Pay the premiums, fees and charges for the policy to the Company.
   Usual supplier, to confirm: Title company (collected at closing) (row 11). By: 2026-12-05 (default target). Status: not on the deal checklist. Checklist: none.
   Commitment text: "Payment of the premiums, fees and charges for the policy to the Company."

B-I 2. Pay off the deed of trust recorded as Instrument No. 2019-0081234 and supply its release.
   Usual supplier, to confirm: Seller (row 1). By: 2026-12-04 (checklist). Status: requested. Checklist: Seller payoff statement ordered. See also B-II 2, same recording reference Instrument No. 2019-0081234.
   Commitment text: "Payoff and release of the Deed of Trust recorded 2019-06-14 as Instrument No. 2019-0081234, securing an original amount of $310,000."

B-I 3. The seller signs a warranty deed to the buyer, and it is recorded.
   Usual supplier, to confirm: Seller (row 5). By: 2026-12-05 (checklist). Status: open. Checklist: Deed signed.
   Commitment text: "Warranty deed from the Seller to the Buyer, to be executed and recorded."

B-I 4. Give evidence of the seller's authority to sell: a certificate of good standing and a resolution of Company S LLC's members.
   Usual supplier, to confirm: Seller (row 3). By: 2026-12-08 (checklist). Status: open. Checklist: Seller entity documents.
   Commitment text: "Evidence of the authority of the Seller, Company S LLC, to sell the land: a certificate of good standing and a resolution of its members."

B-I 5. Deliver a survey of the land, made by a licensed surveyor, to the Company.
   Usual supplier, to confirm: Buyer (row 8). By: 2026-11-28 (checklist). Status: requested. Checklist: Survey ordered.
   Commitment text: "Survey of the land, made by a licensed surveyor and delivered to the Company."

B-I 6. Get a statement from Association Q of dues paid through the closing date.
   Usual supplier, to confirm: Seller (row 6). By: 2026-12-05 (default target). Status: not on the deal checklist. Checklist: none.
   Commitment text: "Statement from Association Q, the owners association, of dues paid through the date of closing."

B-I 7. The buyer signs a deed of trust to the lender, and it is recorded.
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

## Checking the figures (not part of the list)

- Days to closing: 1 December to 10 December 2026 = 9 calendar days. Target date: 10 December minus 5 = 5 December 2026, a Saturday, left as it is because dates are never moved for a weekend.
- Schedule B: 7 requirements + 6 exceptions = 13 items.
- Checklist: rows naming B-I 2, 3, 4, 5 and 7 match requirements (5); none names an exception (0); Tax certificate names B-I 8, which is not in the commitment (1); Earnest money deposited and Final walk-through have no reference (2). 5 + 0 + 1 + 2 = 8 rows.
- Requirements: on the checklist B-I 2, 3, 4, 5, 7 (5); not on it B-I 1 and 6 (2). 5 + 2 = 7.
- Exceptions: B-II 1 is in the review record, by the title officer (1); the other five are flagged (5). 1 + 5 = 6.
- Clashes: B-I 2 (4 December), B-I 3 (5 December) and B-I 7 (3 December) are on or before the target date and not before today, so they have none. B-I 4's 8 December is after the 5 December target and before the 10 December closing. B-I 5's 28 November is 3 days before 1 December and still requested. B-I 1 and B-I 6 use the 5 December target, which is not before today. Closing is in 9 days, within the 10-day review window, so each of the five unreviewed exceptions is a clash. 2 + 5 = 7.
- Suppliers: B-I 2 matches row 1 ("payoff") before row 2 ("deed of trust"); B-I 3 matches row 5 ("deed"), since "warranty deed" is not "deed of trust"; B-I 4 matches row 3 ("authority") and the text names the seller.
- Kinds: B-II 1 is "Taxes or assessments", because that kind is tested before "lien". B-II 2 is the only unreviewed mortgage, lien or judgment, so it alone carries "Ask first.", which tells the coordinator to put that exception's question to the title company or an attorney before doing anything else about it.
