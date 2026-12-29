---
layout: default
title: Release Notes
nav_order: 110
has_children: false
previous_url: "/docs/technical-documentation/permissions-explained/"
previous_title: "Permissions Explained"
next_url: "/docs/technical-documentation/known-issues/"
next_title: "Known Issues"
---

## Release Notes
{: .no_toc }

Below are version release notes. Each release note will capture **Highlights** and **Known Issues**. We will always try to link **Known Issues** to the **_Issues_** log on Github, as well as link any new features to their documentation.

{% include toc.html %}

## Release 0.0.6

{: .note-title}
>Version 0.6 
>
>Version 0.5.0.5 has all the features listed below. Version 0.6.0.1 has modifications to the release package that removes the Samples and Training Indicators as the new Preview functionality can allow Admins to see how Indicators will look in their own org. Sample Indicators can still be installed in a Sandbox or Dev Org. 

### Upgrade Steps
{: .no_toc }

* Ensure all new fields are added to the **Page Layouts** in **Custom Metadata Types**. See our example layouts for each of the following CMDT types.  
  * [Indicator Bundle](../setup/indicator-bundle.md#custom-metadata-page-layout)
  * [Indicator Item](../setup/indicator-item/index.md#custom-metadata-page-layout)
  * [Indicator Bundle Item](../setup/indicator-bundle-item/index.md#custom-metadata-page-layout)
  * [Indicator Item Extension](../setup/item-extension.md#custom-metadata-page-layout)

### Highlights
{: .no_toc }

{: .tip-title}
>New Features!
>
>There are so many new features in this release, we have added a page [Indicators Navigator](../setup/indicators-navigator.md) where you can see at-a-glance, where each new and existing feature sits within the Setup of Salesforce Indicators. 

- The Indicator Bundle can now display as **Avatar, Badges or Pills**. Avatar is the original icon style, [Badges, or Pills](../setup/add-to-lightning-page/index.md#indicator-style) can now be set with the new **Indicator Style** property when adding the Bundle to the Lightning Record Page. 
- **Indicators are now clickable!** Set up an [Action](../best-practices/actions.md) on an **Indicator Bundle Item** to open a URL, a Report, another record, a Quick Action, or launch a Screen Flow when the Indicator is clicked. Merge fields are supported in the Action Target, so you can build URLs or Flow parameters from the record's own data. 
- **Indicator Item Extensions** now support [Date Ranges](../setup/item-extension.md), using standard Salesforce Date Literals (eg `THIS_YEAR`) to control when an icon displays.
- To help with accessibility, we have now enabled the **Hover Text to display as a Popover**. This allows the Hover Text to be available on Mobile also. A tooltip is shown when you hover over the icon for longer than a second or two - the tooltip shows the name of the Indicator Item. The tooltip helps screen readers know what is on the screen. 
- **Hover Text** can now show [Field Values](../setup/indicator-item/#indicator-item-fields) using the _Merge Syntax_ (eg `{!Name}` `{!Industry}`), and field values show up as formatted to match what the User sees. 
- Utility Icons can have their **Foreground color overridden** even in SLDS2 - see [Icon Tips](../best-practices/icon-tips.md). Unfortunately Utility backgrounds don't override and standard icons still can't be overridden in SLDS2 at all, but there is a new feature in Developer Preview in Winter '27 that allows component level styling hooks in SLDS2. _Come join us to build this new feature_. 
- The **Indicator Bundle is now available on Experience Cloud**, on Record Pages (Beta). See [Experience Cloud](../components/experience-cloud.md)
- The **Indicator Bundle is now available as a Flow Component**, in addition to the existing single Indicator Item Flow component (Beta). See [Flow component](../components/flows.md).
- You can now **Preview a Recipe** directly in your org, and **Share a Recipe** with this documentation site, or with other Salesforce Admins. This feature is a game-changer - see [Preview and Share a Recipe](../recipes/share.md)
- There is now a **Refresh Button on The Key**, so Admins can refresh a Bundle while making changes without refreshing the whole page. 

### New and Changed 
{: .no_toc }

* We have improved the Validation Rules on the Custom Metadata Type objects to prevent you from creating an Indicator that does not show correctly. We've got way more in depth details in [Known Issues](../technical-documentation/known-issues.md) and [Breaking Changes](#breaking-changes) below. 
* The tooltip now displays the Indicator Name rather than the Field Name. This is better for screen readers. See [Indicator Item](../setup/indicator-item/index.md).
* (💎 SLDS2 only) For color overrides instead of using html color names `red` or hex color values `#FFFFFF`, the whole of the [Salesforce Color Pallette](https://www.lightningdesignsystem.com/2e1ef8501/p/98b493-styling-hook-index){:target="_blank"} is open to you. Eg enter `var(--slds-g-color-palette-purple-40)` for a vibrant purple that fits with the Salesforce Color Scheme. See [Badges Color Tips](../best-practices/index.md#badge-color-tips) for using these color values for Success, Warning, Error and Info.
* With the change to the **Hover Text** now showing as Popovers, and the tooltip showing the Indicator Name, We've added an option to show the field value in a Popover when **Hover Text** is blank. When adding the Bundle to the Lightning Record Page, check **Show field value in popover when Hover Text is blank**. Check the functionality on Mobile after enabling this to see if this setting is right for your users. This change allows the field values to be formatted too! 
* Dynamic Forms Bundle Title Style now shows the Icon to distinguish Bundles from regular field regions. The Icon displays as black only. 

### Breaking Changes
{: .no_toc }

Some of these are tiny, but our mate Claude was so very thorough when we built a full test automated test suite:

* We’ve implemented some new validation rules to ensure that Indicators display correctly. If you modify an existing Indicator Item or Indicator Item Extension, the new validation rule may fire. The main VRs are:
  * Including a fallback icon if you use an Image for the icon (use `standard:default` or the Object's icon `standard:account` if you can't decide).
  * **Icon Value** and **Inverse Icon Value** must start with `standard:`, `custom:`, `utility:`, `doctype:`, or `action:` - fix any typo'd or malformed icon values.
  * Choose either a **Field** or an **Advanced Field** on an Indicator Item, not both and not neither.
  * Choose an **Empty Static Text Behavior** on any Indicator Item where **Static Text** is blank.
  * Extensions are no longer allowed on Checkbox fields - if you had one configured, it was likely already misbehaving rather than working correctly.
  * Ensuring a **Minimum** is set for an Extension on a Numeric Field.
  * Note: In some circumstances, the Indicator Item may not display or the Indicator Bundle may even error. If this happens, simply edit the Indicator Item or Indicator Item Extension and fix the issue that is now causing a validation issue.
* If you had left **Hover Text** blank so the field value was shown in the tooltip, enter a nice sentence in the **Hover Text** and include the field value as a Merge field, eg `The Annual Revenue is {!AnnualRevenue}`
* In version 0.4, a Numeric (Number, Currency, Percent) Extension was only evaluated when **Minimum** was set. Now **Minimum** is required and the minimum value is what the Extension is evaluated on.  
* An Avatar with **Hover Text** but no Icon or Image now displays Salesforce's generic default icon (`standard:default`).
* Depending on your Indicator configuration, you may see an Indicator with the `standard:default` icon. This is due to the new Validation Rules because something has been mis-configured, eg **Display when False or Blank** is checked, but no Icon entered. 
* We’ve made a change to the Priority value on Indicator Item Extension - this is only affected when there is no **Priority** value entered, or two **Priority** values are the same on one Indicator Item. Previously the order was **Priority** then **Label** (Z-A), now it is **Priority** then **Label** (A-Z). Please check that all Indicator Item Extensions have a Priority. 

Please contact us on our Slack Channel if you experience any issues with this new release.

### Bug Fixes/Requests Closed
{: .no_toc }

- [Buttons in The Key were not opening directly to the CMDT record](https://github.com/SFDO-Community/Salesforce-Indicators/issues/224).
- [Field-Level Security was not being honored when Show when False or Blank was checked](https://github.com/SFDO-Community/Salesforce-Indicators/issues/214).
- [The Setup Component on the Indicators Setup page is now width aware](https://github.com/SFDO-Community/Salesforce-Indicators/issues/176).
- [The Parent field when adding a Bundle to the Page now works for Grandparent also](https://github.com/SFDO-Community/Salesforce-Indicators/issues/206).
- [Hover Text was not retrieving the correct field value in some cases, eg the Billing Country icon on the Company Details LWC](https://github.com/SFDO-Community/Salesforce-Indicators/issues/209).

### Known Issues
{: .no_toc }

- **Hover Text Popover overlap:** When **Hover Text** is entered on an Avatar Indicator, the new Popover displays over the top of the standard Tooltip, rather than replacing it. This is to allow for screen readers to show the name of the Indicator Item that is displaying. 
- **Pill icon alignment:** Pill icons are not vertically aligned on Mobile when a Click Action is added to the Pill. This is unfortunately built into the Lightning Component itself. 
- **SLDS2 icon color overrides:** Standard and Custom icons cannot have their colors overridden in SLDS2 - use a Utility Icon (it can have Foreground Color overrides), or an SVG/PNG Static Resource instead. This may be fixable in an upcoming Salesforce Release.
- **Mobile Badges/Pills:** The Mobile app only shows the SLDS1 style for Badges and Pills, regardless of your org's desktop theme - we suggest sticking with the SLDS1 look for Badges and Pills if your users are often on Mobile.
- **Badge/Pill icon centering:** Icons in Badges and Pills are not centered vertically, and items with an icon are taller than items without one. This is unfortunately built into the Lightning Component itself. 
- **Experience Cloud icon CORS errors:** Some externally-hosted icons cause CORS errors in Experience Cloud sites (both standard and LWR). Upload the icon to your site's Static Resources or Content Assets instead.
- **The Key** still states the Field Value will be visible if there is no **Hover Yext**. This is only correct if the **Show field value in popover when Hover Text is blank** is checked when adding the Bundle to the Lightning Record Page. 
- **Boolean Values** don't show on Badges and Pills, ensure **Badge/Pill Text** and **Inverse Badge/Pill Text** are entered. See [#247](https://github.com/SFDO-Community/Salesforce-Indicators/issues/247). 
- **Dotted Underlines on Indicators** No you have not done anything wrong if you don't see dotted underlines under your Indicators showing that there is a Popover, and your colleague does, even after you have tested it in multiple browsers... This is a feature of Windows touch screen devices, so users can tell that a touch input is available there. (whoever gets one of the new fancy touch screen macs, let us know!).

We've added a full page of [Known Issues](../technical-documentation/known-issues.md) because our mate Claude was so very thorough when we built a full test automated test suite. 

### Documentation Updates
{: .no_toc }

* Added a [Recipe finder](../recipes/find-a-recipe.md), and tidied up individual Recipes. Thanks to [DLRS](https://sfdo-community-sprints.github.io/DLRS-Documentation/){:target="_blank"} for leading the charge on the Recipes idea. 
* Added JSON to each Recipe to use in our [Indicators Preview](../recipes/share.md) functionality so you can see each Recipe in your own Org. 
* Added [Guided Pathway](../guided-pathway/index.md) to help Admins new to Indicators get started.
* Added Next and Previous links at the bottom of each page to navigate through the Help Docs. 
* Added [Indicators Feature Navigator](../setup/index.md#indicators-feature-navigator) to help you find the docs for any of the Salesforce Indicators Features.  
* Added enhancements like Reading Time, and a colored indicator to show how far through the page you are. 
* Added some great mermaid graphics to explain the relationships between the CMDT Objects. 
* Added a progress bar to help you navigate the way through Setup. 
* Many fixes and improvements after using Claude to help with the structure of our Docs. 

## Release 0.4.0.8

### Upgrade Steps
{: .no_toc }

None required; please review new features.

### Highlights
{: .no_toc }

- Resolved (hopefully) reported issues trying to deploy Lightning Record Pages (Flexipages) that have the Indicators LWC on them.
- Resolved Installing Sample Indicators from Metadeploy install page.
- Display individual Indicators in Flow with the [Indicator Item Component](../components/flows.md)!
- Allow an Indicator Bundle to be based on a [Lookup Field](../setup/add-to-lightning-page/) on the record.
  - Added new property attribute to use a lookup field API Name rather than the default Record Id of the displayed record.
  - Added a property attribute to enable/disable a footer informing the user that this Bundle is from a Related Record.
- Style fixes.
  - A new option in the Property Editor to select the usage of the Bundle on the Page - either Standard Lightning (default) or [Dynamic Forms](../setup/add-to-lightning-page/). If Dynamic Forms is chosen it changes the header of the Bundle to a look more in keeping with Dynamic Forms. This allows the Bundle to be displayed in between field sections if that is more useful to display icons near the fields they relate to.
  - Corrected CSS style hooks to address hover colors and utility icon colors.
  - Removed the "forced" uppercase for static text.
  - Changed the layout of the buttons so they can be displayed in the same top right hand corner if there is full title and description, no title, no description or no title or description.
  - Changed the buttons to be base style to match the other buttons on the page.
  - Changed the icon spacing in the heading to more closely match the standard components.
  - Added extra vertical space between Indicator Items so when the Items wrap within the card, there is vertical space between the icons.

### Bug Fixes/Requests Closed
{: .no_toc }

- [Error on installing Sample Page Layouts](https://github.com/SFDO-Community/Salesforce-Indicators/issues/169)
- [Hover text color](https://github.com/SFDO-Community/Salesforce-Indicators/issues/143)
- [Utility Icons Seemingly Don't Allow for Colour Overides](https://github.com/SFDO-Community/Salesforce-Indicators/issues/165)
- [Do not enforce capitalization on Static Text](https://github.com/SFDO-Community/Salesforce-Indicators/issues/166)
- [Move The Key and Refresh buttons to the right of the Icons](https://github.com/SFDO-Community/Salesforce-Indicators/issues/171)
- [Add styling option to more closely match Dynamic Forms](https://github.com/SFDO-Community/Salesforce-Indicators/issues/173)
- [Extra vertical space between icons](https://github.com/SFDO-Community/Salesforce-Indicators/pull/170)
- [The indicator icons lack vertical spacing between them](https://github.com/SFDO-Community/Salesforce-Indicators/issues/146)

### Developer Log
{: .no_toc }

None

### Known Issues
{: .no_toc }

- Mapped fields are case-sensitive for their API names. It appears that when trying to use id as the mapped API name, it will not generate an error illustration nor will it display any data. Other combinations were tested and appeared to be cache issues, but id has consistently resulted in this scenario.

## Release 0.3.0.3

### Upgrade Steps
{: .no_toc }

None

### Highlights
{: .no_toc }

Maintainence release for non-feature fixes

### Bug Fixes
{: .no_toc }

- [Install Sample Page Layouts fails](https://github.com/SFDO-Community/Salesforce-Indicators/issues/163)
- [Reconfigure Sample Locations](https://github.com/SFDO-Community/Salesforce-Indicators/issues/162)

### Developer Log
{: .no_toc }

- Ordered `getBudles` method by label
- Updated CCI file to add English names for MetaDeploy
- `.forceignore` file causes scratch org retrieve issues because of `unpackaged` line

### Known Issues
{: .no_toc }

Still having deployment issues of Lightning Record Pages.

## Release 0.2.0.5

### Upgrade Steps
{: .no_toc }

#### Indicator Item Page Layout: Add the Display Multiple field
{: .no_toc }

- Navigate to Setup
- Quick Find Search for Custom Metadata Types
- Select the Indicator Item by clicking the name (not Manage Records)
- Scroll to the Page Layouts section at the bottom and click Edit next to the layout
- Add the Display Multiple checkbox to the page

{: .note-title}
>Recommendation
>
>Recommended to replace the blank space in the first column with the Display Multiple checkbox

#### Indicator Item Extension Page Layout: Add the Text Operator field
{: .no_toc }

- Navigate to Setup
- Quick Find Search for Custom Metadata Types
- Select the Indicator Item by clicking the name (not Manage Records)
- Scroll to the Page Layouts section at the bottom and click Edit next to the layout
- Add the Text Operator picklist to the page

{: .note-title}
>Recommendation
>
>Recommended to add a blank space above the Active Checkbox in the second column, then add the Text Operator field under the Active Checkbox, and move the Contains Text field from the first column to the second column under the Text Operator just added

### Highlights
{: .no_toc }

✨ **Extension Text Matching Logic**: 

Used to specify conditions for a field value to match the criteria of the extension. Note that the default (when left blank) will remain "contains" so it does not have to be set when upgrading the package. [Feature](https://github.com/SFDO-Community/Salesforce-Indicators/issues/111)

New options are:
- Contains (default)
- Does Not Equal
- Equals
- Starts With

See [Indicator Item Extension](../setup/item-extension.md) for more details

✨ **Multiple Extension Matching**: 

Used to display multiple extensions when a field value matches the criteria of one or more extensions. Note that the default "has any value" will not be matched in this situation and will only display when no matches are found and it does not meet the the display false or blank. [Feature](https://github.com/SFDO-Community/Salesforce-Indicators/issues/110)

See [Indicator Item Extension](../setup/item-extension.md) for more details

**Updates to the Indicator Bundle Component**:

- Various spacing and UI adjustments
- Removed help icon when no Bundle assigned
- Resized the error image whe no Bundle assigned

**Updates to the Key Component**: 

- Multiple Extension Matching is indicated next to the Display Criteria column header with a help icon/text if this feature is enabled for a specific Indicator Item.
- Object Name has been added to the details of the Bundle for more clarity
- Enhanced the Fill Type descriptions to better articulate metadata configurations
- Corrected the hardcoded empty static text to reflect user experience


✨ **Metadeploy / Installation Updates**:

- Optional sample Account & Contact indicators and respective Lightning Record Pages [Feature](https://github.com/SFDO-Community/Salesforce-Indicators/issues/135)
- Optional set of Training indicators to teach functionality and configuration

### Bug Fixes
{: .no_toc }

- [Contains logic was not case sensitive](https://github.com/SFDO-Community/Salesforce-Indicators/issues/147)
- [Static text was displaying more than 3 characters](https://github.com/SFDO-Community/Salesforce-Indicators/issues/144)
- [Awkward space rendered when no card icon assigned to a Bundle](https://github.com/SFDO-Community/Salesforce-Indicators/issues/138)
- [Certain settings for overriding the foreground/background would result in an icon/indicator not rendering](https://github.com/SFDO-Community/Salesforce-Indicators/issues/142)
- [Fixed Spacing that changed in SLDS in Winter '24](https://github.com/SFDO-Community/Salesforce-Indicators/issues/132)


### Developer Log
{: .no_toc }

- Release steps / notes document
- Removed comments/console logs
- Sample data through Snowfakery
- Converted CSS from sds to slds
- Removed miscellaneous, unused files from the package repo
- Updates the GitHub issues template

### Known Issues
{: .no_toc }

The sample Account and Contact indicators will not deploy with the Metadeploy installer (install.salesforce.org) because of a retired Lightning Page Layout component.

## Release 0.1.0.3

Initial release of the package in a stable form.

### Highlights
{: .no_toc }

Package includes:
- Setup page and tab using Indicators Setup LWC
- Record Page Indicators LWC with Help Key LWC
- Custom Metadata Type objects for configuration
- Manager permission set
- User permission set

### Known Issues
{: .no_toc }

Not applicable for first release.
