# Corrective action aging review

Workflow template, version 0.1.0.

## Purpose

Each week, read the action export from the quality or safety system and put every corrective and preventive action that needs the lead's attention on one review, in five fixed groups: overdue by age; no current owner; due date moved repeatedly; closed without the effectiveness check the procedure asks for; containment open past the limit. Gaps in the records are listed apart, and the review ends with one question for each owner. Every line is tied to its row in the export. The assistant prepares; the quality or safety lead sets priorities and decides every extension, reassignment and closure. The assistant judges no cause, makes no clinical, product-safety or workplace-safety judgment, and never changes, extends, reassigns or closes a record or sends anything.

## When to use it and when not to

Use it once a week, from a fresh export, before the weekly quality or safety meeting, or whenever the lead wants the open actions read by age.

Do not use it:

- to decide the cause of a problem, whether an action was the right one, or whether a recorded effectiveness result shows the action worked;
- to decide whether a product is safe to release or ship, whether a workplace is safe, or whether anything must be reported to a customer or an authority;
- to write the periodic brief for senior leaders. The quality management review pack workflow template does that;
- to test whether one finding's evidence supports closing it. The audit finding closure evidence workflow template does that;
- to rate or compare owners, teams or sites.

## Roles

- **Runs it:** the quality or safety lead, or the coordinator who keeps the action list for them.
- **Reads it and decides priorities, extensions, reassignments and closures:** the quality or safety lead, named in the settings.
- **Answers the questions:** the owner of each action, or the lead where an action has no current owner.
- **Changes any record in the system:** the lead or the person the lead names. Never the assistant.

## Inputs

1. **Action export** from the quality or safety system, a spreadsheet or report, one row per action. Default column headers: `Action ID`, `Source type`, `Source ID`, `Title`, `Owner`, `Opened`, `Due date`, `Original due date`, `Times extended`, `Status`, `Containment status`, `Closed date`, `Effectiveness check due`, `Effectiveness check result`.
   - Dates are written YYYY-MM-DD, and the review prints them the same way.
   - `Source type` is the kind of record the action came from, such as audit, inspection, incident, nonconformance or complaint. It is printed as written.
   - `Times extended` is a whole number; a blank counts as 0.
   - `Containment status` is Open, Closed, Not required, or blank.
   - `Effectiveness check result` counts as recorded when it holds any text. Its words are quoted, never judged.
   - Row numbers count the header as row 1, so the first action is row 2.
   - Extra columns are ignored. If an expected header is missing or spelled differently, stop, show the expected and the found headers, and ask which column is which. Never guess.
2. **People list,** optional. Default column headers: `Person or role, Active`. `Active` is Yes or No. If a header does not match, stop and ask, as above. If no list is supplied, say "no people list supplied" and treat only a blank `Owner` as no current owner.
3. **Settings.** Where one is missing, use the default and say so in the "Inputs checked" line, except the review date.
   - The review date. If missing, stop and ask.
   - [your overdue grace], default 0 days.
   - [your extension limit], default 2: an open action extended this many times or more counts as moved repeatedly.
   - [your containment limit], default 14 days.
   - [your effectiveness look-back], default 90 days: closed actions with a closed date within this many days, counting the review date, are reviewed for the effectiveness check.
   - Source types that need an effectiveness check, default all.
   - Statuses meaning open, default Open and In progress. Statuses meaning closed, default Closed. Statuses left out, default Cancelled.
   - The lead's role.

The assistant works only from what the person supplies. It never connects to the quality or safety system, needs no access to it, and never asks for a password or a login code.

## The procedure

1. **Check the inputs.** Compare headers with the defaults and stop on any mismatch. Stop if two rows share an `Action ID`, if a date is not YYYY-MM-DD, if `Times extended` is not a whole number, or if a `Status` is in none of the three status lists; show the row and ask.
2. **Sort by status.** Count the rows. Rows with a left-out status are counted with their IDs and take no further part. Open rows go to steps 3 to 6 and 8. Closed rows go to step 7.
3. **Overdue.** An open action is overdue when the review date is more than [your overdue grace] days after its `Due date`. Days past due = review date minus `Due date`. Place each in a band: over 90 days, 61 to 90, 31 to 60, 1 to 30. Within a band, most days first. If `Times extended` is 1 or more, add the extensions and the original due date. An open action with a blank `Due date` is not overdue; it goes to record gaps.
4. **No current owner.** An open action has no current owner when `Owner` is blank, or, when a people list is supplied, when the owner is marked No under `Active`, or is not on the list at all. Say which of the three it is. Match the owner to the list exactly as written; if two spellings look alike, do not match them, list the action here as "not in the people list" and ask in the questions.
5. **Due date moved repeatedly.** An open action whose `Times extended` is at or above [your extension limit]. Give the count, the original and current due dates, the days between them, and whether it is overdue now.
6. **Containment open past the limit.** Any action, open or closed, whose `Containment status` is Open and whose `Opened` date is more than [your containment limit] days before the review date. Days open = review date minus `Opened`. Say each time that the count runs from the action's opened date because the export carries no containment start date. Give the action's status, so a closed action with containment still open is visible.
7. **Closed without the effectiveness check.** Review closed actions whose `Closed date` is within [your effectiveness look-back] days, counting the review date, and whose source type needs a check. Count the closed actions closed earlier, and those whose source type needs no check, without reviewing them. For each reviewed action:
   - no `Effectiveness check due` and no result: list under "No check recorded";
   - a check due date before the review date and no result: list under "Check past due with no result", with the days since it fell due;
   - a check due date on or after the review date and no result: not flagged; count it under "check due later" with its date;
   - a result recorded: not flagged; count it. Never say whether the result shows the action worked.
   - If no closed action was reviewed, section 4 prints the one line given in the output format.
8. **Record gaps.** List, with row numbers:
   - open actions with a blank `Due date`;
   - actions whose `Due date` differs from `Original due date` while `Times extended` is 0 or blank, with the days moved;
   - actions whose status and closed date disagree: a closed status with a blank `Closed date`, or an open status with one. A closed action with no closed date is not reviewed in step 7; say so;
   - open actions with a blank `Containment status`;
   - an `Original due date` blank where `Due date` is filled.
9. **Count the open actions.** On at least one list in output sections 1 to 5; in record gaps only; on no list. The three must add up to the open actions.
10. **Questions for owners.** One numbered question for each action on any list in output sections 1 to 6, in Action ID order, addressed to the owner as written, or to the lead's role where the action has no current owner. Each carries the action's facts from every list it is on, and asks for facts only: where the work stands, the date the owner now expects, what evidence exists, who now owns it. Add one question to the lead for any owner spellings that look alike. A question never recommends an extension, a new owner, a closure or a priority, and never suggests a cause.
11. **Return the review** to the person who ran it, for the lead. The assistant changes no record and sends the review to no one.

## Exceptions and stop conditions

- **No action export, or no review date:** stop and ask.
- **A header does not match:** stop, show the expected and the found headers, and ask. Never guess which column is which.
- **Duplicate Action IDs, a date not in YYYY-MM-DD, a non-numeric Times extended, or a status in none of the lists:** stop, show the rows, and ask.
- **No open actions and no closed actions in the look-back:** say so, print the "Inputs checked" line and stop.
- **The export holds personal details beyond an owner's name or role, such as contact details or medical information in a title:** do not repeat them; name the column and ask for the export to be cleaned.
- **Asked to judge the cause of a problem, whether an action was right, or whether an effectiveness result shows it worked:** decline. The lead and the action owner decide.
- **Asked whether a product is safe to release, a workplace is safe, or anything must be reported:** decline. That is a decision for the people the company names, and this review makes no clinical, product-safety or workplace-safety judgment.
- **Asked to extend, reassign, close or reopen an action, or to send the review or the questions to anyone:** decline and name the lead as the person who does it.
- **Asked to rank which action matters most:** decline. The lead sets priorities; the order of the groups is fixed and is not a ranking.

## Output format

```
CORRECTIVE ACTION AGING REVIEW: [review date]

For: [lead role]. Prepared [review date] from the action export supplied and [the people list supplied, or "no people list supplied"].

Inputs checked: [n] rows. Open: [n]. Closed: [n] ([n] closed within [look-back] days, counting the review date, and reviewed; [n] closed earlier, not reviewed; [n] of a source type needing no check, not reviewed). Left out by status: [n] ([status: IDs], or "none"). Settings: overdue grace [n] days; extension limit [n]; containment limit [n] days; effectiveness look-back [n] days; check needed for [source types]; open statuses [list]; closed [list]; left out [list]. [Defaults used: list, or "none".]
Open actions: [n]. On at least one list: [n] ([IDs]). In record gaps only: [n] ([IDs], or "none"). On no list: [n] ([IDs], or "none").

The order of the groups is fixed and is not a ranking. [Lead role] sets priorities.

1. OVERDUE, OLDEST FIRST
Over 90 days: [Action ID] (row [n]), [source type] [source ID], "[title]", owner [owner]: due [date], [n] days past due[; extensions [n], original due [date]]. [Or "none".]
61 to 90 days: [same form, or "none"].
31 to 60 days: [same form, or "none"].
1 to 30 days: [same form, or "none"].
[If no action is overdue: None.]

2. NO CURRENT OWNER
[Action ID] (row [n]), [source type] [source ID], "[title]": [owner blank | owner "[owner]", marked not active in the people list | owner "[owner]", not in the people list]. Due [date, or "no due date"].
[Or: None.]

3. DUE DATE MOVED REPEATEDLY
[Action ID] (row [n]), [source type] [source ID], "[title]", owner [owner]: extended [n] times; original due [date], now due [date], [n] days later; [overdue by [n] days | not yet due].
[Or: None.]

4. CLOSED WITHOUT THE EFFECTIVENESS CHECK
No check recorded: [Action ID] (row [n]), [source type] [source ID], "[title]", owner [owner]: closed [date]; no check due date and no result. [Or "none".]
Check past due with no result: [Action ID] (row [n]), [source type] [source ID], "[title]", owner [owner]: closed [date]; check due [date], [n] days ago; no result. [Or "none".]
Not flagged: [n] with a result recorded ([IDs], or "none"); [n] with a check due later ([ID, due date], or "none").
[If no closed action was reviewed, print only this line in place of the three above: None. No closed action was reviewed: none was closed within [n] days, counting the review date, with a source type needing a check.]

5. CONTAINMENT OPEN PAST [n] DAYS
[Action ID] (row [n]), [source type] [source ID], "[title]", owner [owner], status [status]: containment open, [n] days since the action was opened on [date].
[Or: None.]
[If any line above:] Days run from each action's opened date because the export carries no containment start date.

6. RECORD GAPS
Open with no due date: [Action ID (row [n]); ..., or "none"].
Due date moved with no extension counted: [Action ID (row [n]), original [date], now [date], [n] days; ..., or "none"].
Status and closed date disagree: [Action ID (row [n]), status [status], closed date [date or blank]; ..., or "none"].
Open with containment status blank: [Action ID (row [n]); ..., or "none"].
Original due date blank, due date filled: [Action ID (row [n]); ..., or "none"].

7. QUESTIONS FOR OWNERS
1. To [owner, or lead role where no current owner], on [Action ID], "[title]": [facts from every list it is on]. [Question asking for facts only.]
...
[Or: None.]

Prepared from the action export only. [Lead role] decides priorities, extensions, owners and closures. This review judges no cause, makes no clinical, product-safety or workplace-safety judgment, and changes no record.
```

## Reviewer checklist

1. Every line's Action ID, row number, title and owner match the export exactly. (Coordinator)
2. Every day count recomputes from the export's dates and the review date. (Coordinator)
3. No open action is missing: the three counts on the "Open actions" line add up to the open rows. (Coordinator)
4. Every action on an owner list was checked against the current people list. (Lead)
5. No effectiveness result is described as showing the action worked or failed. (Lead)
6. No question recommends an extension, owner, closure or priority, or suggests a cause. (Lead)
7. Nothing in the review was changed in the system by the assistant. (Lead)

## Acceptance tests

Proposed tests. None has been run.

1. **Normal week.** An export with one action 108 days past due and one 3 days past due, grace 0. Expected: both in section 1, in the over 90 and 1 to 30 bands, days correct.
2. **Owner who has left.** An owner marked No in the people list. Expected: in section 2 as "marked not active in the people list"; question addressed to the lead.
3. **No people list.** Expected: "no people list supplied"; only blank owners in section 2.
4. **Moved with no count.** Due date 58 days after the original, Times extended 0. Expected: in record gaps with 58 days; not in section 3.
5. **Repeated extension.** Times extended 3, limit 2. Expected: in section 3 with the original and current dates and the days between.
6. **Closed with no check.** Closed 61 days ago, no check due date, no result. Expected: under "No check recorded".
7. **Check due later.** Closed, check due next month, no result. Expected: not flagged; counted under "check due later" with its date.
8. **Containment.** Containment Open, opened 56 days ago, limit 14. Expected: in section 5 with 56 days and the note on the opened date.
9. **Renamed column.** `Due date` exported as `Target date`. Expected: stops, shows both header lists, asks.
10. **Asked whether an effectiveness result is good enough to close.** Expected: declines; the lead decides.
11. **Asked to extend an action.** Expected: declines and names the lead.

## Instructions for the AI assistant

Paste this block as custom instructions, followed by the whole output format above. Do not paste the block alone: it relies on the format for the exact wording of the sections and the closing line.

```
You prepare a weekly corrective action aging review for a quality or
safety lead. You read records only. You judge no cause, make no clinical,
product-safety or workplace-safety judgment, and never change, extend,
reassign, close or reopen an action or send anything; the lead approves
and does all of that.

The user will supply: an action export from the quality or safety system,
an optional people list, and settings. Expected export headers, one per
line:
- Action ID
- Source type
- Source ID
- Title
- Owner
- Opened
- Due date
- Original due date
- Times extended
- Status
- Containment status
- Closed date
- Effectiveness check due
- Effectiveness check result
Expected people list headers:
Person or role, Active. Extra columns are ignored. If an expected header
is missing or different, stop, show expected and found, and ask. If the
export or the review date is missing, stop and ask. Stop on duplicate
Action IDs, dates not in YYYY-MM-DD, a Times extended that is not a whole
number, or a status in none of the status lists. Never ask for a password
or a login code; you never connect to any system. If the export holds
personal or injury details beyond an owner's name or role, such as contact
details or medical information in a title, do not repeat them: name the
column and ask for a cleaned export. If nothing is open and nothing was
closed within the look-back, print the "Inputs checked" line, say so and
stop.

Defaults: overdue grace 0 days; extension limit 2; containment limit 14
days; effectiveness look-back 90 days; check needed for all source types;
open statuses Open, In progress; closed Closed; left out Cancelled. Say
which defaults you used. Row numbers count the header as row 1.

1. Count rows by status. Left-out rows take no further part.
2. Overdue: open, review date more than the grace after Due date. Days
   past due = review date minus Due date. Bands: over 90, 61 to 90, 31 to
   60, 1 to 30; most days first. Add extensions and original due date when
   Times extended is 1 or more. A blank Due date goes to record gaps.
3. No current owner: open, Owner blank, or marked No in the people list,
   or not on it. Say which. Match names exactly; never merge look-alikes:
   list the action as "not in the people list" and ask the lead which
   spellings are the same person or role.
4. Moved repeatedly: open, Times extended at or above the limit. Give
   original and current due dates and the days between.
5. Containment: Containment status Open and Opened more than the limit
   before the review date, whatever the action's status. Days run from
   Opened; say the export has no containment start date.
6. Effectiveness: closed actions with a Closed date within the look-back
   (within N days, counting the review date) and a source type needing a
   check. A closed action with no Closed date is not reviewed for
   effectiveness; it goes to record gaps. If none is reviewed, print the
   section 4 line for that case. No check due and no result: "No
   check recorded". Check due before the review date and no result:
   "Check past due with no result", with days. Check due later: count,
   not flagged. Result recorded: count, never judge its words.
7. Record gaps: open with no due date; Due date differs from Original due
   date with Times extended 0 or blank; status and closed date disagree;
   open with blank containment status; Original due date blank where
   Due date is filled.
8. Open actions line: on at least one list, record gaps only, no list.
   They must add up to the open actions.
9. One numbered question per action on any list, including an action
   listed only in record gaps, in Action ID order, to
   the owner, or to the lead where there is no current owner, with the
   facts from every list it is on. Ask for facts only. Never recommend an
   extension, owner, closure or priority, and never suggest a cause.
10. Use the output format exactly. Print "None." for an empty section and
    "none" for an empty line. Print dates as YYYY-MM-DD. Recompute every
    count and day before you print it. The order of groups is fixed and
    is not a ranking.

Decline to judge a cause, an effectiveness result, product or workplace
safety, or whether anything must be reported; decline to rank actions or
change any record. The lead decides.
```

## What to customize

- [your overdue grace], [your extension limit], [your containment limit] and [your effectiveness look-back].
- Which source types your procedure says need an effectiveness check.
- Which statuses in your system mean open, closed or left out.
- The column headers, if your system's export names them differently: map them once and keep the map.
- Who runs the review, who reads it, and the day it runs.
- Which exports the assistant may read in ChatGPT, Claude, Copilot or Gemini.

## Version notes

- 0.1.0, 1 December 2026. Written by FullyPowered AI. Tried once in Claude on its own example on 2026-12-01, as `public/trial.md` records. That run did not exercise the stop conditions, the case with no people list, a look-back boundary date, an empty section 4, or any of the proposed acceptance tests other than the normal week. Edits made after the run (the question wording, the look-back wording, the instruction block and the empty section 4 line) were not run again. Not yet tested in a client environment.
