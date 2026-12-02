# Corrective action aging review: an example

*Illustrative example with sample data.* A weekly review at an illustrative 140-person precision-machining company whose quality and safety actions sit in one system. The company, its records and its roles exist nowhere.

## What was supplied

**Settings:** review date 2026-11-30. Lead: Quality manager. Overdue grace 0 days. Extension limit 2. Containment limit 14 days. Effectiveness look-back 90 days. Check needed for all source types. Open statuses: Open, In progress. Closed: Closed. Left out: Cancelled.

**People list (sample):**

| Person or role | Active |
|---|---|
| Machining supervisor | Yes |
| Quality engineer | Yes |
| Maintenance lead | Yes |
| Purchasing lead | Yes |
| Safety coordinator | Yes |
| Second-shift supervisor | No |

**Action export (sample),** 14 actions. The header is row 1, so CA-090 is row 2 and CA-113 is row 15.

| Action ID | Source type | Source ID | Title | Owner | Opened | Due date | Original due date | Times extended | Status | Containment status | Closed date | Effectiveness check due | Effectiveness check result |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| CA-090 | audit | AUD-24-02 | Document review dates overdue | Quality engineer | 2026-03-02 | 2026-05-15 | 2026-05-15 | 0 | Closed | Not required | 2026-05-14 | | |
| CA-101 | nonconformance | NC-311 | Burr on bore of housing part | Machining supervisor | 2026-09-02 | 2026-10-15 | 2026-10-15 | 0 | In progress | Closed | | | |
| CA-102 | audit | AUD-24-07 | Calibration labels missing on two gauges | Quality engineer | 2026-08-20 | 2026-12-11 | 2026-09-30 | 3 | In progress | Not required | | | |
| CA-103 | incident | INC-058 | Forklift contact with racking upright | Second-shift supervisor | 2026-10-05 | 2026-11-20 | 2026-11-06 | 1 | Open | Open | | | |
| CA-104 | complaint | CMP-092 | Wrong thread pitch on customer shipment | | 2026-11-10 | 2026-12-18 | 2026-12-18 | 0 | Open | Open | | | |
| CA-105 | inspection | INS-140 | Guard interlock bypassed on press 4 | Safety coordinator | 2026-11-23 | 2026-12-07 | 2026-12-07 | 0 | Open | Open | | | |
| CA-106 | nonconformance | NC-298 | Wrong drawing revision used at cell 3 | Quality engineer | 2026-07-14 | 2026-10-02 | 2026-08-14 | 2 | Closed | Closed | 2026-09-30 | | |
| CA-107 | audit | AUD-24-05 | Training records incomplete for new starters | Machining supervisor | 2026-06-10 | 2026-08-28 | 2026-08-28 | 0 | Closed | Not required | 2026-09-08 | 2026-11-25 | |
| CA-108 | incident | INC-061 | Cut to hand while changing insert | Machining supervisor | 2026-09-15 | 2026-10-30 | 2026-10-30 | 0 | Closed | Closed | 2026-10-28 | 2026-12-28 | |
| CA-109 | nonconformance | NC-305 | Coolant concentration out of range | Maintenance lead | 2026-08-04 | 2026-09-18 | 2026-09-18 | 0 | Closed | Closed | 2026-09-16 | 2026-11-16 | Within range on 8 weekly checks |
| CA-110 | complaint | CMP-088 | Shipment sent without certificate of conformity | Purchasing lead | 2026-07-01 | 2026-08-14 | 2026-07-17 | 1 | Open | Closed | | | |
| CA-111 | audit | AUD-24-07 | Gauge storage not segregated | Quality engineer | 2026-08-20 | 2026-11-27 | 2026-09-30 | 0 | In progress | Not required | | | |
| CA-112 | inspection | INS-133 | Spill kit missing from bay 2 | Safety coordinator | 2026-10-20 | | | 0 | Open | Closed | | | |
| CA-113 | nonconformance | NC-301 | Scrap bin mislabelled | Machining supervisor | 2026-08-11 | 2026-09-04 | 2026-09-04 | 0 | Cancelled | Not required | | | |

## What came back

```
CORRECTIVE ACTION AGING REVIEW: 2026-11-30

For: Quality manager. Prepared 2026-11-30 from the action export supplied and the people list supplied.

Inputs checked: 14 rows. Open: 8. Closed: 5 (4 closed within 90 days, counting the review date, and reviewed; 1 closed earlier, not reviewed; 0 of a source type needing no check, not reviewed). Left out by status: 1 (Cancelled: CA-113). Settings: overdue grace 0 days; extension limit 2; containment limit 14 days; effectiveness look-back 90 days; check needed for all source types; open statuses Open, In progress; closed Closed; left out Cancelled. Defaults used: none.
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
1. To Machining supervisor, on CA-101, "Burr on bore of housing part": due 2026-10-15, 46 days past due. Where does the work stand, and what date do you now expect it to be finished?
2. To Quality engineer, on CA-102, "Calibration labels missing on two gauges": extended 3 times, from 2026-09-30 to 2026-12-11, 72 days later; not yet due. Is 2026-12-11 the date you now expect to finish, and what has been done so far?
3. To Quality manager, on CA-103, "Forklift contact with racking upright": owner "Second-shift supervisor" is marked not active in the people list; due 2026-11-20, 10 days past due, extensions 1, original due 2026-11-06; containment open 56 days since 2026-10-05. Who owns this action now, and where do the action and its containment stand?
4. To Quality manager, on CA-104, "Wrong thread pitch on customer shipment": owner blank; due 2026-12-18; containment open 20 days since 2026-11-10. Who owns this action, and where does its containment stand?
5. To Quality engineer, on CA-106, "Wrong drawing revision used at cell 3": closed 2026-09-30 with no check due date and no result. Was an effectiveness check planned or done, and where is it recorded?
6. To Machining supervisor, on CA-107, "Training records incomplete for new starters": closed 2026-09-08; check due 2026-11-25, 5 days ago; no result. Has the check been done, and if so, where is its result?
7. To Purchasing lead, on CA-110, "Shipment sent without certificate of conformity": due 2026-08-14, 108 days past due; extensions 1, original due 2026-07-17. Where does the work stand, and what date do you now expect it to be finished?
8. To Quality engineer, on CA-111, "Gauge storage not segregated": due 2026-11-27, 3 days past due; due date moved 58 days from 2026-09-30 with no extension counted. Was the due date changed by an extension, and what date do you now expect it to be finished?
9. To Safety coordinator, on CA-112, "Spill kit missing from bay 2": open with no due date. What due date was agreed for this action?

Prepared from the action export only. Quality manager decides priorities, extensions, owners and closures. This review judges no cause, makes no clinical, product-safety or workplace-safety judgment, and changes no record.
```

## How the figures were worked out

- Days past due, from 2026-11-30: CA-110, 17 days left in August after the 14th, plus 30, 31 and 30, makes 108. CA-101, 16 days left in October after the 15th, plus 30, makes 46. CA-103, 10. CA-111, 3.
- Days moved: CA-102, 2026-09-30 to 2026-12-11 is 31 + 30 + 11 = 72. CA-111, 2026-09-30 to 2026-11-27 is 31 + 27 = 58.
- Containment: CA-103, 26 days left in October after the 5th, plus 30, makes 56. CA-104, 20.
- Look-back of 90 days: CA-106 closed 61 days before the review date, CA-107 83, CA-108 33, CA-109 75, all reviewed. CA-090 closed 200 days before and is counted, not reviewed.
- CA-105 is open, due 2026-12-07, owned by an active role, extended 0 times, with containment open 7 days, under the limit: on no list.
- Open actions: 6 on a list + 1 in record gaps only + 1 on no list = 8. Rows: 8 open + 5 closed + 1 cancelled = 14.
