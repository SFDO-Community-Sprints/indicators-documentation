---
layout: default
title: The Indicator Bundle
summary: "Create the Bundle that groups your Indicator Items on the page."
parent: Set Up Salesforce Indicators
nav_order: 1
has_children: false
previous_url: "/docs/setup/overview/"
previous_title: "Setup Overview"
next_url: "/docs/setup/indicator-item/"
next_title: "The Indicator Item"
---

{% include reading-time.html %}

{% include step-progress.html parent="Set Up Salesforce Indicators" max_steps=6 %}

See [Install Salesforce Indicators](/docs/install/) if you have not already installed Salesforce Indicators.

{% include erd-diagram.html focus="b" %}

## Indicator Bundle

An Indicator Bundle is a Collection of Indicator Items for display on the Lightning Record Page. Multiple Bundles can be created for each Object, and conditionally displayed on the Lightning Record Page using Visibility Rules.  

## Add a new Indicator Bundle
{% include open-indicator-setup.html new="Indicator Bundle" %}

## Edit an existing Indicator Bundle

* Go to the Tab **Indicators Setup** Tab: 
  * Choose the Indicator Bundle from the drop down list. The existing bundle details will be displayed.
  * Click the **Edit Bundle** button

OR, alternatively

* Edit the Settings in CMDT:
  * Navigate to Salesforce **Setup** > **Custom Metadata Types**
  * Scroll to **Indicator Bundles** and click **Manage Records**
  * Click **Edit** next to the Bundle you want to edit

## Indicator Bundle Fields

|Field|Example Value|Description|Tip|
|---------|----------|-------------------|--------------------------|
|Label|`Account Bundle`||Include the Object Name in the Label
|Indicator Bundle Name|`Account_Bundle`|The API name|Make the API Name the same as the Label, but include underscores instead of spaces
|Card Title|`Account Indicators`|Shows at top of card|
|sObject|`Account`|Choose the Object that this Bundle will be for|
|Card Icon|`standard:account`|The Icon name from [SLDS Icons](https://www.lightningdesignsystem.com/icons/){:target="_blank"}|Use default icons such as `standard:account`, `standard:opportunity`
|Card Icon Background| |Override the color of the icon's background|💎SLDS1 Only
|Card Icon Background| |Override the color of the icon's foreground|💎SLDS1 Only
|Card Text|`Key Indicators for Account`|The text to display below the Card Title
|Active|`true`||Uncheck Active if you need to quickly remove the Bundle from being visible on the page
|Description|`Shown on the Account page for standard Business Accounts`||Be an angel and write something useful here, _especially_ if you have more than one bundle for the same Object. Your future self will thank you.

## Custom Metadata Page Layout

![Indicator Bundle Layout](../../images/setup/layout-bundle.png){: width="800"}

## Validation Rules

* **Object is required** - An **sObject** must be assigned, or the Bundle has nothing to render on the page.

## Rules

* You can add the **Indicator Bundle** to the Lightning Record Page before any **Indicator Items** have been added, and then refresh the Bundle as you add your Items. 
* ❗Remember to Save and [Activate](https://help.salesforce.com/s/articleView?id=sf.lightning_app_builder_customize_lex_pages_activate.htm&type=5){:target="_blank"} the Lightning Record Page❗

See [Build Glanceable Indicators](../best-practices/index.md) for more design tips and tricks. 

{: .issue-title}
>Bundle Known Issues
>
>Color overrides on Bundle Card Icons don't work in SLDS2 yet. See [SLDS1 and SLDS2](../best-practices/slds2.md#known-differences) for the details.

## Next Steps

* Use the New button to add a new [Indicator Item](indicator-item.md), and continue to add more Items
* Use the New button to add a new [Indicator Bundle Item](indicator-bundle-item.md) to link the Bundle to the Item
* Add the Bundle to your [Lightning Page](add-to-lightning-page.md) and check [The Key](the-key.md)
* Optionally use the **New** button to add a new [Indicator Item Extension](item-extension.md) to an existing Item
* Watch the 🎥 [Setup Video](https://www.youtube.com/watch?v=f76BGw0H2kg){:target="_blank"} for more details on how to setup Salesforce Indicators.
