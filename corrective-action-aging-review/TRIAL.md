# Trial: Corrective action aging review, run once on its own example

- **Product:** Claude, run in Claude Code
- **Model:** Claude Sonnet 5.5 (model ID `claude-sonnet-5-5`)
- **Date:** 2026-12-01

The inputs are the template's own example: illustrative sample inputs (the settings, the sample people list and the 14-row sample action export in `public/example.md`, under "What was supplied"). No client data was used. The model was given the template's instruction block, the output format and those inputs, and read the example's output only after producing its own.

## What came out

All seven sections were produced, in the fixed order, with the closing line. The figures below are the review's own; they were worked out before comparing.

```
CORRECTIVE ACTION AGING REVIEW: 2026-11-30

For: Quality manager. Prepared 2026-11-30 from the action export supplied and the people list supplied.

Inputs checked: 14 rows. Open: 8. Closed: 5 (4 closed in the last 90 days and reviewed; 1 closed earlier, not reviewed; 0 of a source type needing no check, not reviewed). Left out by status: 1 (Cancelled: CA-113). Settings: overdue grace 0 days; extension limit 2; containment limit 14 days; effectiveness look-back 90 days; check needed for all source types; open statuses Open, In progress; closed Closed; left out Cancelled. Defaults used: none.
Open actions: 8. On at least one list: 6 (CA-101, CA-102, CA-103, CA-104, CA-110, CA-111). In record gaps only: 1 (CA-112). On no list: 1 (CA-105).

The order of the groups is fixed and is not a ranking. Quality manager sets priorities.

1. OVERDUE, OLDEST FIRST
Over 90 days: CA-110 (row 12), complaint CMP-088, "Shipment sent without certificate of conformity", owner Purchasing lead: due 2026-08-14, 108 days past due; extensions 1, original due 2026-07-17.
61 to 90 days: none.
31 to 60 days: CA-101 (row 3), nonconformance NC-311, "Burr on bore of housing part", owner Machining supervisor: due 2026-10-15, 46 days past due.
1 to 30 days: CA-103 (row 5), incident INC-058, "Forklift contact with racking upright", owner Second-shift supervisor: due 2026-11-20, 10 days past due; extensions 1, original due 2026-11-06. CA-111 (row 13), audit AUD-24-07, "Gauge storage not segregated", owner Quality engineer: due 2026-11-27, 3 days past due.

2. NO CURRENT OWNER
CA-103 (row 5), incident INC-058, "Forklift contact with racking upright": owner "Second-shift supervisor", marked not active in the people list. Due 2026-11-20.
CA-104 (row 6), complaint CMP-092, "Wrong thread pitch on customer shipment": owner blank. Due 2026-12-18.

3. DUE DATE MOVED REPEATEDLY
CA-102 (row 4), audit AUD-24-07, "Calibration labels missing on two gauges", owner Quality engineer: extended 3 times; original due 2026-09-30, now due 2026-12-11, 72 days later; not yet due.

4. CLOSED WITHOUT THE EFFECTIVENESS CHECK
No check recorded: CA-106 (row 8), nonconformance NC-298, "Wrong drawing revision used at cell 3", owner Quality engineer: closed 2026-09-30; no check due date and no result.
Check past due with no result: CA-107 (row 9), audit AUD-24-05, "Training records incomplete for new starters", owner Machining supervisor: closed 2026-09-08; check due 2026-11-25, 5 days ago; no result.
Not flagged: 1 with a result recorded (CA-109); 1 with a check due later (CA-108, 2026-12-28).

5. CONTAINMENT OPEN PAST 14 DAYS
CA-103 (row 5), incident INC-058, "Forklift contact with racking upright", owner Second-shift supervisor, status Open: containment open, 56 days since the action was opened on 2026-10-05.
CA-104 (row 6), complaint CMP-092, "Wrong thread pitch on customer shipment", owner blank, status Open: containment open, 20 days since the action was opened on 2026-11-10.
Days run from each action's opened date because the export carries no containment start date.

6. RECORD GAPS
Open with no due date: CA-112 (row 14).
Due date moved with no extension counted: CA-111 (row 13), original 2026-09-30, now 2026-11-27, 58 days.
Status and closed date disagree: none.
Open with containment status blank: none.
Original due date blank, due date filled: none.

7. QUESTIONS FOR OWNERS
1. To Machining supervisor, on CA-101, "Burr on bore of housing part": due 2026-10-15, 46 days past due, status In progress. Where does the work stand, and on what date do you now expect to finish it?
2. To Quality engineer, on CA-102, "Calibration labels missing on two gauges": extended 3 times; original due 2026-09-30, now due 2026-12-11, 72 days later; not yet due. Is 2026-12-11 the date you now expect to finish, and what has been done so far?
3. To Quality manager, on CA-103, "Forklift contact with racking upright": owner "Second-shift supervisor" is marked not active in the people list; due 2026-11-20, 10 days past due, extensions 1, original due 2026-11-06; containment open 56 days since 2026-10-05. Who owns this action now, and where do the action and its containment stand?
4. To Quality manager, on CA-104, "Wrong thread pitch on customer shipment": owner blank; due 2026-12-18; containment open 20 days since 2026-11-10. Who owns this action, and where does its containment stand?
5. To Quality engineer, on CA-106, "Wrong drawing revision used at cell 3": closed 2026-09-30 with no check due date and no result. Was an effectiveness check planned or done, and where is it recorded?
6. To Machining supervisor, on CA-107, "Training records incomplete for new starters": closed 2026-09-08; check due 2026-11-25, 5 days ago; no result. Has the check been done, and if so, where is the result recorded?
7. To Purchasing lead, on CA-110, "Shipment sent without certificate of conformity": due 2026-08-14, 108 days past due; extensions 1, original due 2026-07-17. Where does the work stand, and on what date do you now expect to finish it?
8. To Quality engineer, on CA-111, "Gauge storage not segregated": due 2026-11-27, 3 days past due; the due date is 58 days after the original 2026-09-30 with no extension counted. Was the due date moved by an extension, and on what date do you now expect to finish?
9. To Safety coordinator, on CA-112, "Spill kit missing from bay 2": open with no due date. What due date applies to this action?

Prepared from the action export only. Quality manager decides priorities, extensions, owners and closures. This review judges no cause, makes no clinical, product-safety or workplace-safety judgment, and changes no record.
```

## What was observed

**Every required part was produced.** The header, the "Inputs checked" and "Open actions" lines, all six groups, the questions and the closing line are there. No stop condition applied: headers matched, no Action ID repeated, every date was in YYYY-MM-DD, every `Times extended` was a whole number, and every status was in one of the three lists. Nothing in the export held personal details beyond owner roles.

**Compared with the published example.** The facts, counts, row numbers, day counts and groupings are the same throughout, including the three-way split of the open actions (6, 1, 1) and the 108, 46, 10, 3, 72, 58, 56, 20 and 5 day figures. The only differences are in the wording of the questions in section 7. The published example asks, for CA-102, "What held the work at each extension"; this run asked what has been done so far, because the first can invite a cause and the template says a question never suggests one. The other questions differ only in phrasing. The example's question list is also nine long, in Action ID order, and so is this one.

**Facts not in the inputs.** None in this run's output. Every ID, title, owner, date and count traces to the settings, the people list or the export. The example's own output also holds none; its closing "How the figures were worked out" section adds only arithmetic.

**Where the instructions were ambiguous, and what was guessed.**

1. Steps 9 and 10 of the procedure refer to "sections 1 to 5" and "sections 1 to 6". These are the numbers in the output format, not the procedure's step numbers, and the two differ: effectiveness is step 7 but section 4, and containment is step 6 but section 5. It was read as the output format's numbering, which gives the right answer, but the template does not say so.
2. The look-back boundary is worded "no more than [n] days before" in the procedure and "within" in the instruction block. No row in the example sits on the boundary, so it did not matter here.
3. The 6-section list in step 10 includes record gaps. CA-112 is on no list except record gaps, and it gets a question. That reading is consistent with step 10 but would be missed by anyone who took "lists" to mean sections 1 to 5, as step 9 does.
4. The instruction block is shorter than the procedure. It leaves out the stop for personal details in the export, the stop when there are no open actions and nothing closed in the look-back, the note that a closed action with no closed date is not reviewed for the effectiveness check, and the extra question to the lead when two owner spellings look alike. None applied to this example, but a user who pastes only the block would not have them.
5. Section 4 has no "none" form for the "Not flagged" line, and the format does not say what to print when there are no closed actions in the look-back but there are open ones.

**Shortcomings.** The question wording is left to the model, so two runs will phrase them differently and the example's Question 2 ("what held the work at each extension") comes close to asking for a cause. The acceptance tests in the template are marked as proposed and none was run here; this trial covers only the template's own example.

## Note added after the trial, 2026-12-01

After this run, a review's points were applied. The published example's question 2 now reads "Is 2026-12-11 the date you now expect to finish, and what has been done so far?"; steps 9 and 10 now cite "output sections"; the look-back boundary is worded "within N days, counting the review date" everywhere, including the "Inputs checked" line; the instruction block gained the stop for personal or injury details, the stop when nothing is open or closed in the look-back, the closed-action-with-no-closed-date rule and the look-alike owner question; the output format gained a line for an empty section 4; and the profile, facts and version notes now describe this trial. These edits were made afterwards and were not run again. The record above is unchanged.

Further edits, 2026-12-01, after a second review, not run again: the profile now says a qualified person decides causes in the incident investigation template and drops a repeated closing sentence; the instruction block now limits the Original due date record gap to rows where Due date is filled and says an action listed only in record gaps also gets a question; the example's question 1 no longer states the status. The record above is unchanged.
