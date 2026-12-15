---
description: >-
  Add the Record of processing activities tab to your Trust Center and choose
  which processing activities it publishes: all published ones, those that meet
  conditions, or a selection.
---

# Record of processing activities

This feature adds a **Record of processing activities** tab to the portal. It is for the people who configure the Trust Center and requires the [Record of processing activities](../../ropa/README.md) feature in your subscription.

## Activate the tab

Check **Record of processing activities** in the **Configuration** section of the edit page. The **Record of processing activities** section then unlocks further down the page, with the choice of the published processing activities. See [Homepage and general configuration](home.md).

## Choose the published processing activities

In the **Record of processing activities** section, choose one of three modes. Each Trust Center has its own setting: two Trust Centers of the same organizational unit can publish different processing activities.

| Mode | Published processing activities |
| --- | --- |
| **Publish every active processing activity** | Every processing activity whose state is **Published**. This is the mode of a Trust Center that has never been set up. |
| **Only publish the processing activities matching these conditions** | The processing activities that meet the conditions you define. |
| **Only publish the processing activities picked below, whatever their state** | The processing activities you pick one by one, drafts included. |

Changing the mode replaces the current setting: the conditions or the picked processing activities are lost.

<figure><img src="../../../.gitbook/assets/trust-center-ropa-1.png" alt="Record of processing activities section with the conditions mode, two conditions (State and Type) and the box showing the number of published processing activities" width="994"><figcaption><p>The conditions mode and the box that counts the published processing activities</p></figcaption></figure>

### Publish according to conditions

When you choose this mode, a first condition appears: **State** **Is equal to** **Published**. Change it or add to it:

1. In **Select a field**, choose the column to compare. The fields are the columns of the record of processing activities.
2. Choose the operator, then the value.
3. Click **Add a condition** to add one, or **Add a group of conditions** to group several conditions.
4. Click the **And** button, at the left of the conditions, to switch to **Or**, and the other way round. The separator applies to all the conditions of the group: to combine **And** and **Or**, use a group of conditions.

A Trust Center accepts at most 10 conditions. While a condition is incomplete, the box with the number of published processing activities does not appear.

For example, **State** **Is equal to** **Published**, then **And** **Type** **Is equal to** **Processor**, publishes only the published processing activities that you carry out as a processor.

{% hint style="warning" %}
The conditions replace the rule on the state. If you delete the condition on the **State**, the draft processing activities that meet the other conditions are published.
{% endhint %}

### Publish a selection

When you choose this mode, the **Processing activities** field appears. Pick the processing activities to publish: their state does not matter. While none is picked, the record is empty.

### One Trust Center per client

A processor can open one Trust Center per client, each publishing its own processing activities. To publish only the processing activities carried out for one client, link them to that client in one of two ways:

* pick them one by one with the selection mode;
* or give them a tag specific to the client, then, in the conditions mode, add a condition on the **Tags** field with the client's tag.

### Check the number of published processing activities

Under the setting, a box shows live how many processing activities the setting publishes, for example "12 processing activities are published". It updates with every change, before you save. Check it before you save or publish the Trust Center.

## Scope and display

Whatever the mode, the record only contains the processing activities that belong to the organizational unit of the Trust Center or to one of its child units. A processing activity that the setting does not publish stays unreachable, even with its direct address.

On the public page, visitors also get an **Organizational unit** filter on the record when the unit of the Trust Center has child units. It only offers the unit of the Trust Center and its child units.
