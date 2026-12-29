---
layout: default
title: "Path 2 > Enhance your Indicators"
parent: Your Path to Success
nav_order: 2
has_children: false
previous_url: "/docs/guided-pathway/new-to-indicators/"
previous_title: "Path 1 > New to Indicators"
next_url: "/docs/guided-pathway/contribute-to-indicators/"
next_title: "Path 3 > Help Build Indicators"
---

## Path 2 > Enhance your Indicators

You already have Salesforce Indicators running somewhere in your org. This path is about the newer, more powerful capabilities - and about not overusing them.

### 1. Refresh the model, then look at what's new

* [Release Notes](../release-notes/index.md) - skim the highlights of the last couple of versions.
* [Build Glanceable Indicators](../best-practices/index.md) - specifically **Choosing a Display Style** and **Adding Actions: Which Component Makes Sense?**. If you set up your Bundles before 🆕Badges, 🆕Pills, and 🆕Actions existed, this section is the fastest way to see what's changed.

{: .tip-title}
>Don't go to far!
>
>Because Indicators is fully customizable, it's easy to drift away from looking like Salesforce the more Bundles you add. The more custom colors, icon styles, and Action buttons you introduce, the more your page stops reading as "Salesforce" and starts reading as a bespoke UI a user has to re-learn. Staying close to SLDS colors and using Actions sparingly is what keeps that from happening.

### 2. The feature people ask about most: Actions

* 🆕[Indicator Actions](../best-practices/actions.md) - turns a static icon into something clickable: open a URL, a report, another record, a Quick Action, or a Flow.

### 3. Show a range, not just a value: 🆕Date Range Extensions

* [Indicator Item Extension - Date Ranges](../setup/item-extension.md#indicator-item-extension-fields) - use Salesforce Date Literals (`NEXT_N_DAYS:30`, `THIS_YEAR`, and so on) to drive an icon off a date field, not just an exact value.

### 4. Change how a Bundle looks: 🆕Badges and Pills

* [Indicator Style (Badges and Pills)](../setup/add-to-lightning-page.md#indicator-style) - when to use each, suggested color scheme, and the known display differences between SLDS1 and SLDS2.
* [SLDS1 and SLDS2](../best-practices/slds2.md) - if your org is mid-transition between the two themes.

### 5. Beyond the record page

* 🆕[Indicators in Flow](../components/flows.md) - a full Bundle, or a single configurable Indicator, on a Screen Flow.
* 🆕[Experience Cloud Components](../components/experience-cloud.md) - the Bundle on a portal or community page (Beta).

### 6. Get inspiration instead of starting from a blank page

* [Recipes](../recipes/index.md) and [Find a Recipe](../recipes/find-a-recipe.md) - filter by what you're trying to show, not just by object.
* 🆕[Preview and Share Recipes](../recipes/share.md) - preview someone else's bundle before you commit to bringing it into your org, or share your own.

{: .info-title}
>In Progress
>
>This path is a first draft. It's missing a section on planning bundles around user groups (Component Visibility) and a worked "before / after" example of a Bundle upgraded from plain Avatars to Badges + one Action.
