---
title: Lightning Web Components
summary: "The Lightning Web Components users see, and how they fit together."
parent: Architecture & Technical Documentation
nav_order: 3
has_children: false
previous_url: "/docs/technical-documentation/apex-classes/"
previous_title: "Apex Classes"
next_url: "/docs/technical-documentation/permissions-explained/"
next_title: "Permissions Explained"
---

{% include reading-time.html %}

# Lightning Web Components
{: .no_toc }

The components users see and interact with. For the data they display, see [Data Model](data-model.md); for the Apex that feeds them, see [Apex Classes](apex-classes.md).

<details open markdown="block">
  <summary>
    Page contents
  </summary>
  {: .text-delta }
{% include toc.html %}
</details>

## Illustration

An image and inline text that work in tandem to communicate a state in a more friendly way. Use within other components, such as cards, to express the state of the component.

## Illustration Image

The image portion of the Illustration component. Expands to fill the width of its container.

## Indicator Bundle

Displays at-a-glance visual representations of status, values, and key details about a record. Utilizes the Illustration component to display more information.

## Configuration Manager

Displays a picklist of all Bundles and renders the respective Key component upon selection.

## Custom Permission
{: .no_toc }

To help manage access, a custom permission was set up and is used inside of the LWCs to grant additional access to users with the Manage Indicator Key permission.

## Key

The details portion of the Indicator Bundle Key and Configuration Manager components.

## Indicator Key Row
{: .no_toc }

The row portion for each Indicator Item or Indicator Item Extension within the Key component.

## Indicator Bundle Key
{: .no_toc }

The modal used to display the Key component associated with the Indicator Bundle component.

## Indicator Bundle Item
{: .no_toc }

The image/avatar depicting a field value used by the Indicator Bundle and the Indicator Key Row components. 

![Salesforce Indicators Configuration Manager LWC Layout](../../images/technical/ConfigurationManagerLWCGuide.png){: width="590"}
![Salesforce Indicators Indciator Bundle LWC Layout](../../images/technical/IndicatorBundleLWCGuide.png){: width="590"}

{: .info-title}
>In Progress
>
>This page needs more details, more images, and links to the code. 

**Contributed by** [Tim Schug](https://github.com/tschug){: target="_blank"}
