---
name: "corrective-action-aging-review"
description: "Each week, read the action export from the quality or safety system and put every corrective and preventive action that needs the lead's attention on one review, in five fixed groups: overdue by age; no current owner; due date moved repeatedly; closed without the effectiveness check the procedure asks for; containment open past the limit. Gaps in the records are listed apart, and the review ends with one question for each owner. Every line is tied to its row in the export. The assistant prepares; the quality or safety lead sets priorities and decides every extension, reassignment and closure. The assistant judges no cause, makes no clinical, product-safety or workplace-safety judgment, and never changes, extends, reassigns or closes a record or sends anything."
license: "MIT"
metadata:
  version: "0.1.0"
  publisher: "FullyPowered AI"
  template: "Corrective action aging review"
---

# Corrective action aging review

This is the technical file for a FullyPowered workflow template. It carries the instructions an AI product follows. The complete template, with roles, inputs, exceptions, the reviewer checklist, acceptance tests and what to customize, is in [TEMPLATE.md](TEMPLATE.md). A worked example is in [EXAMPLE.md](EXAMPLE.md).

## Instructions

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

## Before relying on it

Decide every item under "What to customize" in TEMPLATE.md and set the limits the instructions in this file leave open, written in square brackets such as [N], to your own. Then run the acceptance tests in TEMPLATE.md on past work. A person starts this work, supplies the inputs and decides what happens with the result.
