---
layout: default
title: Indicators Examples and Ideas
summary: "A gallery of Indicators built by the community."
parent: Recipes and Examples
nav_order: 100
has_children: false
nav_exclude: false
previous_url: "/docs/recipes/recipe-template/"
previous_title: "Contribute a Recipe"
next_url: "/docs/setup/"
next_title: "Set Up Salesforce Indicators"
---

## Indicator Examples

These are some examples of Indicators we've built. See [Recipes](../recipes/index.md) for more examples and steps for how to build specific Indicators. 

![image](https://user-images.githubusercontent.com/2966583/199662739-961930e1-9abe-49f8-bad2-3d0f9569685a.png)

_Hover Text shown_

### Icon Styles
![image](https://user-images.githubusercontent.com/2966583/199662784-399cc868-9b8f-4c13-a378-0d9de78e3779.png)

_Large Round Icons_

![image](https://user-images.githubusercontent.com/2966583/199662803-715179e0-9dae-47e3-b6a3-844c6af0c342.png)

_Small Square Icons (no heading)_

![image](https://user-images.githubusercontent.com/2966583/199662853-e16bcd29-5e2b-4d42-b284-296f8e935eb1.png)

_Strip - Small Round Icons, no Heading, no Title, no Icon_

### Pushing the Limits

![image](https://user-images.githubusercontent.com/2966583/199662971-e072dc12-ace3-4c83-a299-db372690a608.png)

_Long Strip_

![image](https://user-images.githubusercontent.com/2966583/199663004-764e81fa-cb97-4580-9376-bd6f652f8401.png)

_Lots of Icons_

![image](https://user-images.githubusercontent.com/2966583/199663025-9b4f5ef6-3422-4e20-8378-6e8e084d3a8f.png)

_But is this going too far?_

![image](https://user-images.githubusercontent.com/2966583/199663057-3cd44d12-9833-486a-bcba-087c48ad75cd.png)

_Funky icons to tell a story. Icons from https://icons8.com/_

![image](https://user-images.githubusercontent.com/2966583/199663142-91be06a0-0f23-4aa7-8918-baaeb5441caf.png)

_Serious business icons. Icons from https://icons8.com/_


## Further Recipe Ideas

* High Value Client

* Is Active

* Is Subscriber / Type of Subscriber

* On Credit Hold!

* Has Cases

* High Rating

* Is Local (eg in your State / Country, or the opposite)

* Contract due for Renewal

* SLA Level

* Is Event Attendee

* Funds in (eg Donor)

* Funds out (eg Grant Recipient)

* Should this Contact exist? (eg has no valid information)

* **Account Health Indicators** — ideas from Dan Donin's 2017 blog post (no longer active) *"Customer Account Health Indicators"* (written up after a conversation with a Customer Success Manager about how he tracked which accounts needed attention):
  * **Active Contacts with a Key Role** — flag an account with zero active Contacts marked with a Key Role. Built with a [DLRS](https://sfdo-community-sprints.github.io/DLRS-Documentation/){:target="_blank"} rollup count feeding a formula field (checkbox-style: true when the count is 0).
  * **Days Since Last Activity Logged** — flag no logged activity in 90+ days, so the account team is prompted to reach out at least quarterly. Built with Process Builder stamping the most recent Activity Date onto the Account, specifically excluding activity created or owned by automated systems (marketing automation, sales engagement tools) so it only reflects real human contact.
  * **Escalated Cases in the last 90 Days** — flag too many Escalated Cases in that window (DLRS rollup).
  * **Cases in the last 60 Days** — a two-sided signal: too few cases can mean under-adoption, too many can mean the customer is struggling (DLRS rollup, with a scheduled recalculation so the count still refreshes even when no new Cases come in).
  * **Utilization** — actual vs. allowed usage of the product, surfaced as a percentage; flagged as a problem if still low more than 6 months after start date.
  * **Adoption** — breadth of user adoption across the account. Utilization and Adoption were calculated in a BI warehouse and brought into Salesforce via Informatica into a child "Utilization" object, then rolled up onto the Account with DLRS.
  * He also added a **"No Longer At Risk Reason"** text field, so a rep could explain away a false-positive flag and exclude it from exception reports.

## Common Indicators by Object

Ideas collected for four objects that come up constantly. Case and Opportunity now have example recipes - see [Case Recipes](../recipes/case/case.md) and [Opportunity Recipes](../recipes/opportunity/opportunity.md). Lead and Campaign are listed as ideas only; nobody's built and shared a full recipe for them yet - see [Contribute a Recipe](../recipes/recipe-template.md) if you build one.

**Case**
- Priority (color icon per Low/Medium/High) - see [Case: Priority](../recipes/case/case.md#case-priority)
- Status as a Badge - see [Case: Status](../recipes/case/case.md#case-status)
- Escalated flag (soft exception) - see [Case: Escalated](../recipes/case/case.md#case-escalated)
- Origin (Email/Phone/Web) - see [Case: Origin](../recipes/case/case.md#case-origin)
- Age / SLA breach (days since CreatedDate or a Milestone due date, using a Date Range Extension)
- Has open Child Cases (a rollup of related Cases still open)

**Lead**
- Lead Status (New/Working/Qualified) as a Badge or Pill
- Lead Source, as an at-a-glance icon
- Lead Score or Rating (Hot/Warm/Cold)
- Response time exception - flag a Lead that's been New for more than N hours/days (Soft Exception, Date Range Extension)
- Is Converted (mostly useful on list views/reports rather than the Lead page itself, since a converted Lead is usually not being worked anymore)
- Next Up: "Take Control of Lead" Action for an unassigned or newly-routed Lead (see [Example 3](../best-practices/actions.md#example-3-lead-take-control-flow) on the Actions page)

**Opportunity**
- Stage as a Pill - see [Opportunity: Stage](../recipes/opportunity/opportunity.md#opportunity-stage)
- High Value Deal - see [Opportunity: High Value Deal](../recipes/opportunity/opportunity.md#opportunity-high-value)
- Close Date Approaching - see [Opportunity: Close Date Approaching](../recipes/opportunity/opportunity.md#opportunity-close-date-approaching)
- Stalled deal (no recent Activity) - see [Opportunity: Stalled](../recipes/opportunity/opportunity.md#opportunity-stalled)
- Probability, as a Quantitative Badge/Pill
- Days in current Stage (needs a rollup or automation to capture the stage-change date first)

**Campaign**
- Campaign Status (Planned/In Progress/Completed) as a Badge
- Campaign Type, as an at-a-glance icon
- Is Active (based on Start Date/End Date, using Date Range Extensions)
- Budget vs. Actual Cost - a Soft Exception when Actual Cost exceeds Budgeted Cost
- Response Rate tier (needs a rollup of Campaign Members by status first, eg via [DLRS](https://sfdo-community-sprints.github.io/DLRS-Documentation/){:target="_blank"})
- Days until/since Start Date, for planning at-a-glance

## Other Examples for Indicators

* [Use Case for Indicators for Monitoring and Evaluation](../recipes/nonprofit/nonprofit.md#background-monitoring-and-evaluation)
* [Use Case for Program and Case Management](../recipes/nonprofit/nonprofit.md#program-and-case-management-ideas)
* [Indicators Videos](indicators-videos.md) hidden away here until we have a great set of new videos. 
