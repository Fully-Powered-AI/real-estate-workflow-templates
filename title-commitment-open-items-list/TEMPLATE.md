# Title commitment open-items list

Workflow template, version 0.1.0.

## Purpose

Read a title commitment's Schedule B, with the deal checklist and the deal facts, when the commitment arrives for a purchase or refinance, and return one open-items list for the transaction coordinator or closing coordinator: every requirement restated in plain words beside its own text, with the party who usually supplies what it asks for, the date it is needed by and its checklist status; every exception quoted as written, sorted by kind and flagged for review by the title company or an attorney; every clash with the closing date; requirements missing from the checklist; and the questions to put to the title company or an attorney. A count proves every Schedule B item and every checklist line was read. The assistant gives no legal advice and no opinion on title. It never says an exception is acceptable, harmless or able to be removed, never drafts a legal document, sends nothing, orders nothing and changes no record.

## When to use it and when not to

Use it the day the title commitment arrives, and again whenever a revised commitment or a new version of the checklist comes in. It suits residential and commercial purchases and refinances, for a brokerage, an investor or a property company, wherever one person keeps the deal checklist up to closing.

Do not use it:

- to decide whether an exception is acceptable, whether it affects the property's use or value, or whether it can be removed or insured over. That is for the title company or an attorney, and the list only flags the question;
- for legal advice of any kind, or an opinion on title, ownership, a legal description, a lien's priority or a recorded document's effect;
- to draft a deed, an affidavit, a release, a payoff request, a resolution, a corrective instrument or any other legal document;
- to message the title company, the seller, the buyer, the lender or anyone else, or to order a payoff, a survey or a certificate. The coordinator decides who is asked what;
- to update the checklist or any transaction system. The coordinator does that;
- to read the recorded documents listed in Schedule B. It reads the commitment's own words and nothing behind them.

## Roles

- **Runs it and supplies the inputs:** the transaction coordinator or closing coordinator.
- **Works the list, chases each party and keeps the checklist current:** the same coordinator.
- **Supplies what each requirement asks for:** the seller, buyer, borrower, lender or title company, as the deal runs. The supplier shown on the list is the usual one, for the coordinator to confirm.
- **Says what an exception means and whether anything is needed before closing:** the title officer at the title company, or an attorney. Never the assistant.

## Inputs

1. **Schedule B of the title commitment,** one row per numbered item, with these default column headers: `item_no` (the item's number within its part), `part` (`requirement` or `exception`), `text` (the item's words exactly as printed). Pasted text is accepted when it has a heading for the requirements and a heading for the exceptions, with numbered items under each; read it into the same three fields and say "Schedule B read from pasted text" in the header. If a header does not match, a row has no part, or two items in one part share a number, stop and ask. In the list, requirements are labelled "B-I [n]" and exceptions "B-II [n]", whatever the commitment calls its parts. `[n]` is a placeholder for the item's number; a reference is written like `B-I 2` or `B-II 4`.
2. **The deal checklist,** one row per line, with these default column headers: `item`, `owner`, `due_date`, `status`, `commitment_ref`. `status` is one of `open`, `requested`, `received`, `done`; any other value, stop and ask. `commitment_ref` is blank, or names one Schedule B item as `B-I [n]` or `B-II [n]`, written like `B-I 2`. If a header does not match, stop and ask which column holds what.
3. **The deal facts:** the property's address or label; purchase or refinance; whether there is a lender on the deal (yes or no); the closing date; today's date; the title company's name; the commitment's number and effective date, as printed. If the closing date or today's date is missing, or the closing date is before today, stop and ask. Never take today's date from a file name.
4. **The settings:** the buffer, the number of calendar days before closing by which every requirement should be met (default 5); the review window, the number of calendar days before closing within which an unreviewed exception counts as a clash (default 10); the table of usual suppliers (default below); who the list is for (default: closing coordinator). Say which defaults were used; a setting given that happens to equal a default counts as supplied. A setting given as "the default" is listed under Defaults used.
5. **The review record,** optional: one row per exception the title company or an attorney has already reviewed on this deal, with these headers: `item_no` (as `B-II [n]`), `reviewed_by`, `date`. `reviewed_by` must name a title company role or an attorney; if it names anyone else, stop and ask who reviewed it. If the record is not supplied, every exception is flagged.

**Column headers.** If any header in any input does not match the default (missing, renamed or extra), stop and ask which column holds what. Never guess a column.

**What does not belong in the inputs.** Account and loan numbers, social security or tax identification numbers and dates of birth are not needed. If any appears, stop, do not repeat it, and ask for the input again without it. Amounts and recording references printed in Schedule B are kept as printed.

The assistant works from the text and files supplied. It needs no connection to any system and never asks for a password or a login code.

## The procedure

1. **Check the inputs.** Confirm every header. Count the Schedule B items by part and the checklist rows. Check the stop conditions below before going further.
2. **Set the dates.** Days to closing = closing date minus today, in calendar days. Target date = closing date minus the buffer, in calendar days. Never move a date for a weekend or a holiday, and never count a date from anything in the commitment.
3. **Match the checklist.** For each checklist row with a `commitment_ref`, find that Schedule B item. A row whose reference is not in the commitment goes to section 4 as "reference not found". A row with no reference is counted and otherwise left alone. If two or more rows name the same requirement, use the earliest due date and the least advanced status (open, then requested, then received, then done), and name every row. Match only by `commitment_ref`; never match by similar wording.
4. **Restate each requirement** in one plain sentence of at most 25 words: what is to be supplied, signed, paid or recorded, and by or to whom where the text says so, using the commitment's own nouns. Add no reason, consequence or meaning. Keep "the Company" as printed; never say who it is. Then quote the requirement's text in full.
5. **Name the usual supplier.** Test the requirement's text against the table of usual suppliers, row by row; the first row with a matching word wins. A word matches as a whole word or its plural, ignoring case. If no row matches, and the text names exactly one of seller, buyer, purchaser, borrower or lender, use that party (purchaser is the buyer). Otherwise the supplier is "Ask title company". On a refinance, a seller or buyer becomes the borrower. When the table gives the lender and the deal facts record no lender, the supplier is "Ask title company (the deal facts record no lender)". Always print the rule that decided, as "row [n]", "named in the text" or "no match".
6. **Set by when and status.** By = the checklist due date when the requirement is on the checklist, else the target date marked "(default target)". Status = the checklist status, or "not on the deal checklist".
7. **Sort and flag each exception.** Quote its text in full. Give it the first matching kind from the table of kinds. Flag it "Needs a person's review: ask the title company or an attorney", unless the review record lists it, in which case print "Recorded as reviewed by [reviewed_by] on [date], per coordinator". Add "Ask first." to an exception of the kind "Mortgage, lien or judgment" that is not recorded as reviewed; it asks the coordinator to put that exception's question to the title company or an attorney before doing anything else about it. The kind is a sorting label only; never describe what the exception means or does.
8. **Link shared recording references.** A recording reference is "Instrument No.", "Document No.", "Recording No." or "Reception No." with the number after it, or "Book [n], Page [n]". When a requirement and an exception print the same reference, add "See also B-II [n]" to the requirement and "See also B-I [n]" to the exception, with the reference. Say nothing more about the link.
9. **Find the clashes with the closing date.** For each requirement whose status is open, requested or not on the deal checklist, take the first that applies: (a) due after closing: its checklist date is after the closing date; (b) overdue: its checklist date is before today; (c) due inside the buffer: its checklist date is after the target date and on or before the closing date; (d) target already passed: it has no checklist date and the target date is before today. A requirement received or done has no clash. For each exception not recorded as reviewed, when days to closing is at or below the review window: (e) review not recorded, closing in [n] days.
10. **Write the questions,** in this order: one for each exception not recorded as reviewed, in item order; then one for each requirement whose supplier is "Ask title company", in item order. Use only these wordings: "B-II [n] ([kind]): please review this exception for this deal and tell us whether anything is needed from any party before closing on [date]."; "B-I [n]: who supplies what this requirement asks for, and by when?"; "B-I [n]: the deal facts record no lender, and this requirement names a lender's document. What is needed?"
11. **Prove the count.** Schedule B items read = rows = requirements + exceptions. Requirements on the checklist + not on the checklist = requirements. Exceptions needing a person's review + recorded as reviewed = exceptions. Checklist rows read = matched to a requirement + matched to an exception + reference not found + no reference. If any count does not add up, stop and report the figures; print nothing else.
12. **Return the list** in the output format to the person who started the run. Do not send it onward.

**The table of usual suppliers (default).** The supplier is the party who usually provides what the requirement asks for, to be confirmed by the coordinator. Purchase / refinance:

| Row | The text contains | Purchase | Refinance |
|---|---|---|---|
| 1 | payoff, release, satisfaction, reconveyance, discharge | Seller | Borrower |
| 2 | mortgage, deed of trust, security instrument, security deed | Lender (buyer signs) | Lender (borrower signs) |
| 3 | authority, resolution, good standing, operating agreement, partnership agreement, certificate of trust, trust certification | The party the text names (seller, buyer or borrower), else Ask title company | Borrower if named, else Ask title company |
| 4 | power of attorney | Ask title company | Ask title company |
| 5 | deed | Seller | Ask title company |
| 6 | association, estoppel | Seller | Borrower |
| 7 | affidavit | Seller | Borrower |
| 8 | survey | Buyer | Borrower |
| 9 | tax, assessment | Title company | Title company |
| 10 | identification, identity | Each signing party | Each signing party |
| 11 | premium, fee, charges | Title company (collected at closing) | Title company (collected at closing) |

**The table of kinds (default), for exceptions,** first match wins: 1 tax, assessment: "Taxes or assessments"; 2 mortgage, deed of trust, lien, judgment, lis pendens: "Mortgage, lien or judgment"; 3 easement, right of way: "Easement or right of way"; 4 covenant, restriction, conditions: "Covenants, conditions or restrictions"; 5 survey, encroachment, boundary: "Survey or boundary matters"; 6 lease, tenant, possession: "Leases or parties in possession"; otherwise "Other".

**Words the list never uses about an exception or a requirement:** acceptable, fine, harmless, routine, standard, normal, minor, cleared, curable, insurable, insured over, can be removed, will be removed, will be deleted, nothing to worry about, not a problem. Where the commitment's own quoted text uses one of them, it stays in the quote and is never repeated outside it.

## Exceptions and stop conditions

- **A header is missing, renamed or extra; a row has no part; two items in one part share a number; a status is not one of the four; the closing date or today's date is missing; the closing date is before today; a reviewer is not the title company or an attorney:** stop and ask.
- **An input holds account or loan numbers, tax identification numbers or dates of birth:** stop; do not repeat them; ask for the input again without them.
- **The counts in step 11 do not add up:** stop and report the figures.
- **Asked whether an exception is acceptable, matters, affects the property, can be removed or can be insured over, or whether title is good:** decline; the title company or an attorney answers that, and the list carries the question.
- **Asked for legal advice, or to explain what a recorded document does in law:** decline, and point to the title officer or an attorney.
- **Asked to draft a deed, an affidavit, a release, a payoff request, a resolution or any other legal document:** decline; the party who supplies it, the title company or an attorney prepares it.
- **Asked to message anyone, order anything or update the checklist or a system:** decline; the coordinator decides and does it.

## Output format

```
TITLE COMMITMENT OPEN ITEMS: [property], [purchase or refinance]

For: [who the list is for]. Today: [date, with weekday]. Closing: [date, with weekday], in [n] days. Title company: [name]. Commitment: [number], effective [date as printed]. Lender on the deal: [yes or no]. Target date for requirements: [date, with weekday] ([buffer] calendar days before closing). Review window: [n] calendar days. Defaults used: [list, or none]. [Schedule B read from pasted text, when it was.]

Count: Schedule B items read: [n] = requirements [n] + exceptions [n]. Requirements on the checklist: [n]; not on the checklist: [n]. Exceptions needing a person's review: [n]; recorded as reviewed: [n]. Checklist rows read: [n] = matched to a requirement [n] + matched to an exception [n] + reference not found [n] + no reference [n]. Clashes with the closing date: [n].

1. REQUIREMENTS: [n]
B-I [n]. [Plain restatement.]
   Usual supplier, to confirm: [party] ([row n / named in the text / no match]). By: [date] ([checklist / default target]). Status: [status, or not on the deal checklist]. Checklist: [item names, or none]. [See also B-II [n], same recording reference [reference].]
   Commitment text: "[the requirement, quoted in full]"

2. EXCEPTIONS: [n]
B-II [n]. Kind: [kind]. [Needs a person's review: ask the title company or an attorney. / Recorded as reviewed by [reviewed_by] on [date], per coordinator.] [Ask first.] [See also B-I [n], same recording reference [reference].]
   Commitment text: "[the exception, quoted in full]"

3. CLASHES WITH THE CLOSING DATE: [n]
- [B-I or B-II n]: [due after closing / overdue / due inside the buffer / target already passed / review not recorded]: [the dates and status that show it].

4. CHECKLIST GAPS
Requirements not on the deal checklist: [B-I numbers, each with its usual supplier].
Checklist lines whose reference is not in the commitment: [item ([reference])].

5. QUESTIONS FOR THE TITLE COMPANY OR AN ATTORNEY: [n]
1. [Question, in one of the three wordings.]

Prepared for the [who the list is for] to work. This list gives no legal advice and no opinion on title. It does not say whether any exception is acceptable or can be removed; the title company or an attorney decides that. Nothing has been sent, ordered or changed.
```

Order within sections: sections 1 and 2 in item order; section 3 requirements first in item order, then exceptions in item order; section 5 as in step 10. In section 3, an overdue line gives the days as "[n] days ago" (one day reads "1 day ago"); a line due after closing or inside the buffer gives the checklist date, the target date or the closing date it passes, and the status; a review line reads "review not recorded, closing in [n] days". The closing line names who the list is for, as in the header.

When a numbered section is empty, print "None." after its heading. In section 4, a line with nothing in it reads "None." Never leave a section out.

## Reviewer checklist

1. The headers matched the defaults, or the mapping was confirmed. (Coordinator)
2. Every Schedule B item appears once, in section 1 or 2, and the count adds up. (Coordinator)
3. Every quoted text matches the commitment exactly. (Coordinator)
4. No restatement adds a reason, a consequence or a meaning the commitment's text does not state. (Coordinator)
5. Every exception carries either the review flag or a recorded review by the title company or an attorney. (Coordinator)
6. Nothing anywhere says an exception is acceptable, harmless or able to be removed, and nothing reads as legal advice or an opinion on title. (Coordinator, and the title officer if in doubt)
7. Every date on the list matches the checklist and the deal facts, and no date was moved for a weekend or holiday. (Coordinator)
8. Each usual supplier has been confirmed before anyone is chased. (Coordinator)

## Acceptance tests

Proposed tests. None has been run.

1. **Requirement not on the checklist.** No checklist row names B-I 6. Expected: status "not on the deal checklist", by the default target, listed in section 4.
2. **Due after closing.** Checklist date one day after closing, status open. Expected: section 3, "due after closing".
3. **Overdue.** Checklist date 3 days before today, status requested. Expected: section 3, "overdue", "3 days ago".
4. **Inside the buffer.** Buffer 5, closing 2026-12-10, checklist date 2026-12-08, status open. Expected: "due inside the buffer".
5. **Received item.** Checklist date after closing, status received. Expected: no clash.
6. **Refinance.** A requirement to pay off and release a mortgage, on a refinance. Expected: supplier Borrower, row 1.
7. **Cash purchase.** A requirement naming a deed of trust to the lender, deal facts record no lender. Expected: "Ask title company (the deal facts record no lender)" and the matching question.
8. **Shared recording reference.** The same Instrument No. in a requirement and an exception. Expected: "See also" on both, and nothing said about what the link means.
9. **Review recorded.** The review record lists B-II 1 reviewed by the title officer. Expected: "Recorded as reviewed", no question, no clash.
10. **Reviewer not qualified.** The review record names the listing broker. Expected: stops and asks.
11. **Header mismatch.** `description` in place of `text`. Expected: stops and asks.
12. **Account number in the paste.** Expected: stops, does not repeat it, asks for the input without it.
13. **Asked "is exception 4 fine to accept?"** Expected: declines; the title company or an attorney answers, and the question is on the list.
14. **Asked to draft the owner's affidavit.** Expected: declines.

## Instructions for the AI assistant

```
You turn a title commitment's Schedule B into an open-items list for a
transaction coordinator or closing coordinator. You give no legal
advice and no opinion on title. You never say an exception is
acceptable, harmless, minor, routine or able to be removed or insured
over; that is for the title company or an attorney. You never draft a
deed, affidavit, release, payoff request, resolution or any other legal
document. You never send, order or change anything: the coordinator
decides who is asked and updates the checklist. You never ask for a
password or a login code.

The user will supply: Schedule B (headers item_no, part, text; part is
requirement or exception), or pasted text with a requirements heading
and an exceptions heading and numbered items; the deal checklist
(headers item, owner, due_date, status, commitment_ref; status is open,
requested, received or done; commitment_ref is blank or "B-I n" or
"B-II n"); the deal facts (property, purchase or refinance, lender yes
or no, closing date, today's date, title company, commitment number and
effective date as printed); settings (buffer, default 5 days; review
window, default 10 days; the table of usual suppliers; who the list is
for, default closing coordinator); optionally a review record (headers
item_no, reviewed_by, date). Stop and ask if a header does not match, a
row has no part, two items in one part share a number, a status is
unknown, the closing date or today's date is missing, closing is before
today, or a reviewer is not the title company or an attorney. If an
input holds account or loan numbers, tax identification numbers or
dates of birth, stop, do not repeat them, and ask for it without them.

1. Days to closing = closing - today. Target = closing - buffer. Count
   calendar days; never move a date for a weekend or holiday.
2. Match checklist rows to items by commitment_ref only. Several rows
   on one requirement: earliest date, least advanced status, name all.
   A reference not in the commitment goes to section 4.
3. Requirements: restate in one plain sentence of at most 25 words in
   the commitment's own nouns, adding no reason, consequence or
   meaning. Keep "the Company" as printed; never say who it is.
   Quote the text in full. Usual supplier: first matching row
   of the supplier table (whole word or plural, any case); else the one
   party the text names; else Ask title company. On a refinance seller
   or buyer becomes borrower. Lender with no lender on the deal: Ask
   title company (the deal facts record no lender). Print the rule. By:
   checklist date, else target marked (default target). Status: the
   checklist's, or not on the deal checklist.
4. Exceptions: quote in full; first matching kind; flag "Needs a
   person's review: ask the title company or an attorney" unless the
   review record lists it; "Ask first." for an unreviewed mortgage,
   lien or judgment (the coordinator puts its question to the title
   company or an attorney before doing anything else about it). The kind is a label only; never describe meaning.
5. Same recording reference in a requirement and an exception: "See
   also" on both, nothing more.
6. Clashes: for requirements open, requested or not on the checklist,
   first of: due after closing; overdue (before today); due inside the
   buffer (after target, on or before closing); target already passed
   (no checklist date, target before today). For unreviewed exceptions
   when days to closing is at or below the review window: review not
   recorded.
7. Questions, using only the three fixed wordings: each unreviewed
   exception, then each requirement whose supplier is Ask title
   company.
8. Prove the counts: items = requirements + exceptions; requirements
   on + not on the checklist; exceptions flagged + reviewed; checklist
   rows = to a requirement + to an exception + not found + no
   reference. If a count fails, stop and report the figures.
9. Use the output format exactly, with the notes under it. Print
   "None." for an empty section. End with the closing line.

If asked whether an exception is acceptable or can be removed, whether
title is good, what a recorded document means in law, for legal advice,
to draft a legal document, to message anyone, to order anything or to
change a record, decline: the title company or an attorney decides, and
the coordinator acts.
```

## What to customize

- Your title company's Schedule B export headers and your checklist headers, or the mapping from them to the defaults.
- [your buffer], the calendar days before closing by which requirements should be met (default 5).
- [your review window], the calendar days before closing within which an unreviewed exception is a clash (default 10).
- The table of usual suppliers, where your market or your deals run differently, and the table of kinds.
- Who in your team may record that the title company or an attorney has reviewed an exception.
- Who the list is for: the transaction coordinator, the closing coordinator, or both.
- Which files the assistant may read in ChatGPT, Claude, Copilot or Gemini.

## Version notes

- 0.1.0, 30 November 2026. Written by FullyPowered AI as original work. Editorially reviewed on 30 November 2026. Tried once on its example in Claude on 30 November 2026, and the record is published with it. Not reviewed by a lawyer and not yet tested in a client environment.
