# Corrective action aging review

Every open corrective and preventive action on one weekly list: overdue, unowned, moved repeatedly, containment open, no effectiveness check.

> [!TIP]
> **Missing a template that is not listed here, or want these customized for your organization? Reach out to us.** This is a template, made to be customized and deployed. FullyPowered AI customizes and builds AI workflows, connects them to your business systems, installs them in your agents and puts them in the hands of the people who own the work. [See Corrective action aging review on our website](https://fullypowered.ai/workflows/corrective-action-aging-review/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=quality-corrective-action-aging-review&from=gh-corrective-action-aging-review). Not sure where to start? Email hello@fullypowered.ai and a person will answer.

**Quick start**

1. Read EXAMPLE.md to see what a good result looks like.
2. Copy all of TEMPLATE.md into your assistant, then give it your own inputs, or the sample ones from EXAMPLE.md.
3. Read what comes back. It marks what it checked and what is left for you.

*Workflow template · Quality management · version 0.1.0 · [Workflows Directory](https://fullypowered.ai/workflows/corrective-action-aging-review/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=quality-corrective-action-aging-review&from=gh-corrective-action-aging-review)*

## The outcome

Corrective actions rarely fail in one dramatic moment. They drift. A due date slides a month, then another. The owner changes shift or leaves and the action sits with nobody. A temporary containment becomes the way the line runs. An action is closed on the day the work finished, and the check that it actually worked, the one the procedure asks for, never happens.

This workflow template catches the drift every week. It reads the action export and puts every action that needs the lead's attention on one list, in five fixed groups: overdue, oldest first; no current owner; due date moved repeatedly; closed without the effectiveness check; containment open past your limit. Every line names the action, its source record and the row of the export it came from, so the lead can go straight to the record. Gaps in the records themselves, such as an open action with no due date, are listed apart. The review ends with one question for each owner, carrying the facts.

The lead sets priorities and decides every extension, reassignment and closure. The review judges no cause, makes no clinical, product-safety or workplace-safety judgment, and changes no record. The order of the groups is fixed and is not a ranking.

It is not a periodic brief for senior leaders: for that, use [Quality management review pack](https://fullypowered.ai/workflows/quality-management-review-pack/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=quality-corrective-action-aging-review&from=gh-corrective-action-aging-review), which carries action status as one section among measures, complaints and audits. It does not test whether one finding's evidence supports closing it: that is [Audit finding closure evidence](https://fullypowered.ai/workflows/audit-finding-closure-evidence/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=quality-corrective-action-aging-review&from=gh-corrective-action-aging-review). It does not group incidents by cause, which is [Repeat incident pattern review](https://fullypowered.ai/workflows/repeat-incident-pattern-review/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=quality-corrective-action-aging-review&from=gh-corrective-action-aging-review). And it is not [Incident investigation and corrective actions](https://fullypowered.ai/workflows/incident-investigation-and-corrective-actions/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=quality-corrective-action-aging-review&from=gh-corrective-action-aging-review), which covers the actions of one investigation, where a qualified person decides causes and the assistant prepares the record. This one sweeps every action, every week, for age and follow-through.

## Who starts the work, and when

The quality lead or the safety lead, or the coordinator who keeps the action list for them, runs it once a week, usually before the weekly quality or safety meeting, from a fresh export. The lead reads the review, decides what to chase, extend, reassign or close, and makes those changes in the system themselves.

## What they supply

- **The action export from your quality or safety system:** one row per corrective or preventive action, with its source record, title, owner, opened date, due date, original due date, number of extensions, status, containment status, closed date and effectiveness check, taken from the system as a spreadsheet or report.
- **The people list, if they keep one:** each owner, by name or role, and whether they are still active.
- **A few settings:** the review date, the grace days before an action counts as overdue, how many extensions count as repeated, how long containment may stay open, how far back to look at closed actions, which source types need an effectiveness check, which statuses mean open, closed or left out, and the lead's role.

The export is read by its column headers. If a header does not match, the work stops and asks which column is which. The assistant never connects to the system, and needs no access to it.

## What comes out

One review in seven numbered sections: overdue actions by age band; actions with no current owner; actions whose due date has moved repeatedly; closed actions with no effectiveness check recorded or with the check past due; actions whose containment has been open past the limit; gaps in the records; and numbered questions for owners. Above them, a count of the export by status and a line saying how many open actions are on a list and how many on none.

An action that qualifies for more than one group appears in each. A section with nothing in it says "None." Every day count is worked out from the dates in the export and the review date.

See the worked example in [EXAMPLE.md](EXAMPLE.md).

## Where it fits

- [Quality management](https://fullypowered.ai/functions/quality-management/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=quality-corrective-action-aging-review&from=gh-corrective-action-aging-review), which owns the corrective and preventive actions raised from nonconformances, complaints and audits.
- [Health, safety and environment](https://fullypowered.ai/functions/health-safety-and-environment/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=quality-corrective-action-aging-review&from=gh-corrective-action-aging-review), where actions raised from incidents and inspections need the same weekly follow-through.
- [Manufacturing](https://fullypowered.ai/industries/manufacturing/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=quality-corrective-action-aging-review&from=gh-corrective-action-aging-review), where an open containment can quietly become the way a line runs.
- [Life sciences](https://fullypowered.ai/industries/life-sciences/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=quality-corrective-action-aging-review&from=gh-corrective-action-aging-review), where the procedure asks for an effectiveness check before an action is truly finished.
- [Construction](https://fullypowered.ai/industries/construction/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=quality-corrective-action-aging-review&from=gh-corrective-action-aging-review), where actions from site inspections outlive the crew that owned them.
- [Established businesses](https://fullypowered.ai/situations/established-businesses/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=quality-corrective-action-aging-review&from=gh-corrective-action-aging-review), where years of actions sit in the system and nobody reads them by age.
- [Growth and scaling](https://fullypowered.ai/situations/growth-and-scaling/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=quality-corrective-action-aging-review&from=gh-corrective-action-aging-review), when new sites and shifts add actions faster than one lead can follow.

## What has to change for your company

Decide who runs the review, on which day, and who reads it. Set your grace days, your extension limit and your containment limit once, and keep them stable so the weekly lists compare. Write down which statuses in your system mean open, closed or left out, and which source types your procedure says need an effectiveness check. Keep the people list current, or the review cannot tell an active owner from one who has left. It runs in ChatGPT, Claude, Copilot or Gemini, from the export you supply.

## What has been checked

FullyPowered AI wrote this workflow template. It was editorially reviewed on 1 December 2026. It was tried once in Claude on its own example on 1 December 2026, and the record is in its trial notes. That run did not exercise the stop conditions, the case with no people list, a look-back boundary date or an empty effectiveness section, and some wording was edited afterwards and not run again. It has not yet been tested in a client environment. It has not yet been tested as a packaged version in ChatGPT, Claude, Copilot or Gemini.

Testing in your environment means running it on a past week's export your lead already knows, with cases written in advance: a renamed column, an owner who has left, a due date moved with no extension counted, a closed action with no check, a containment opened a month ago. The lead checks every line against the system before anyone relies on it. [Pilot acceptance-test preparation](https://fullypowered.ai/workflows/pilot-acceptance-test-preparation/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=quality-corrective-action-aging-review&from=gh-corrective-action-aging-review) sets those cases up, and [what we test before we call an AI workflow ready](https://fullypowered.ai/insights/what-we-test-before-a-workflow-is-ready/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=quality-corrective-action-aging-review&from=gh-corrective-action-aging-review) describes the record we keep.

- Written by FullyPowered AI.
- Sources and rights reviewed.
- Editorially reviewed on 1 December 2026.
- Package format checked by script on every release.
- Tried once on its example in Claude on 1 December 2026. The record is in [TRIAL.md](TRIAL.md).
- Not yet tested in a client environment.

## What is in this folder

- [TEMPLATE.md](TEMPLATE.md): the complete workflow template. Roles, inputs, the procedure, exceptions and stop conditions, the output format, a reviewer checklist, acceptance tests, the instructions for an AI assistant and what to customize.
- [EXAMPLE.md](EXAMPLE.md): a worked example.
- [TRIAL.md](TRIAL.md): what came out when the template was tried on its example.
- [SKILL.md](SKILL.md): the technical file, for AI products that load packaged instructions from a folder.
- [SOURCES.md](SOURCES.md): what the workflow template drew on, with licences.
- [LICENSE](LICENSE): MIT. Use it, change it, make it yours.

## Start using it

1. Read [EXAMPLE.md](EXAMPLE.md) to see what a good result looks like.
2. Open [TEMPLATE.md](TEMPLATE.md) and set every item under "What to customize" to your own rules, roles and limits.
3. Give your AI assistant the instruction block and the output format from the template, with your own limits in place of the ones the instructions leave open in square brackets. Paste them in as custom instructions in ChatGPT, Claude, Copilot or Gemini, or copy this whole folder into a product that loads `SKILL.md` packages. This folder stands alone; you do not need the rest of the repository.
4. Run it on past work first, using the reviewer checklist and acceptance tests in the template, before anyone relies on it.

## Related workflow templates

- [Quality management review pack](../quality-management-review-pack/)
- [Audit finding closure evidence](https://fullypowered.ai/workflows/audit-finding-closure-evidence/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=quality-corrective-action-aging-review&from=gh-corrective-action-aging-review)
- [Nonconformity record draft](../nonconformity-record-draft/)

## Make it yours

This workflow template is an example and a starting point. FullyPowered AI adapts it to how your company works, proves it on real work and rolls it out to the roles that use it. We can also build any other workflow for your company, including one that runs several steps, in a Workflow Sprint or a scoped implementation. [Talk with us](https://fullypowered.ai/contact/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=quality-corrective-action-aging-review&from=gh-corrective-action-aging-review).
