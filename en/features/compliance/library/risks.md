---
description: >-
  Identify and assess the risks of the library, link controls and threats to
  them, and merge duplicates.
---

# Risks

In Dastra, a risk is a feared event that may have a negative impact on the organization, related to the use, development or operation of systems, for example AI systems. Risks measure the exposure of the organization and the real effectiveness of the controls in place.

A control can reduce one or more risks. Controls are the risk management measures: they reduce its probability, its impact, or both. A threat describes a possible cause of the risk (see [Threats](threats.md)).

## List of risks

**Compliance** > **Library** > **Risks** gives a global view of the identified risks. By default, the table shows the name, the internal reference, the tags, the creation date and the initial impact and probability levels. The description can be added with the column selector.

<figure><img src="../../../.gitbook/assets/compliance-risks-1.png" alt="Risk library with the list of risks and the filters"><figcaption></figcaption></figure>

The filters are **Tags**, **Requirements**, **Has assessment**, **Unassessed risks**, **With linked controls**, **With linked threats** and **Framework**. They help you identify major risks, check their coverage by controls and prioritize efforts.

* **Create a risk** creates a risk. Its arrow offers **Import** (see [Import your data](../../general/import.md)) and **Export**.
* Select rows to display the bulk actions: **Edit fields...**, **Export**, **Merge** and **Delete**.

## Risk sheet

Click **Create a risk**, fill in the name and the reference, then confirm: the risk sheet opens. Click a row of the list to open the sheet of an existing risk.

The sheet shows, on the left:

* the **Name** (240 characters at most), the **Internal reference** and the **Tags**;
* the **Summary**, which describes the risk scenario;
* the **Linked controls (n)** table, with the **Link controls** button;
* the **Linked threats (n)** table, with the **Link threats** and **Create a threat** buttons.

On the right, the **Risk assessment** card holds the **Initial risk**, the **Residual risk** and the risk grid. The **⋯** menu at the top of the sheet offers **Merge** and **Delete**.

<figure><img src="../../../.gitbook/assets/compliance-risks-2.png" alt="Risk sheet with the linked controls and threats tables and the assessment card"><figcaption></figcaption></figure>

## Assess a risk

A risk has three levels: two are entered, the third is calculated in a project.

| Level | Entered or calculated | What it measures | Where to see it |
| --- | --- | --- | --- |
| **Initial risk** | Entered: a probability and an impact | The level before controls are put in place | The **Risk assessment** card of the sheet |
| **Residual risk** | Entered: a probability and an impact | The level after the linked controls are applied | The **Risk assessment** card of the sheet |
| **Current risk** | Calculated, in a project only | The level at a given time, according to the actual state of remediation actions and controls. It moves between the initial risk and the residual risk. | The **Cartography** view of the **Risks** tab of a project, the **Risk details** panel and the **Current risk** column of the risk table in the sheet of a project control |

Probability and impact are placed on a risk grid. This grid is the same for all risks, which keeps assessments comparable. Comparing the initial risk and the residual risk lets you measure the effectiveness of controls and justify remediation choices. In a project, the residual risk cannot exceed the initial risk.

The current risk stays equal to the initial risk until the residual risk is assessed or as long as no control is linked to the risk. It then moves toward the residual risk as the tests of the linked controls pass. Only a risk whose **Risk response** is **Risk mitigation** can receive controls, and its card then shows the current risk. See [Project implementation](../projects/implement.md).

## Link controls

{% columns %}
{% column %}
In the **Linked controls (n)** table, click **Link controls**, search and select the controls, then confirm. To remove a control, click the trash icon of its row (**Delete**): only the link is deleted.

The link shows the levers that reduce the risk and lets you follow the effect of controls on the residual risk. In a project, controls can only be linked to a risk if its **Risk response** is **Risk mitigation**.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-risks-3.png" alt="Search for controls to link to a risk"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Link threats

In the **Linked threats (n)** table, click **Link threats** to link existing threats, or **Create a threat** to create one. A threat describes the event or cause that can trigger the risk.

For example, the threat "no supervision of AI logs" can trigger the risk "information leak through AI requests". The link can also be managed from the sheet of a threat (see [Threats](threats.md)).

## Merge risks

The risk library may contain duplicates, like the control and test libraries.

1. Select 2 to 29 risks, then click **Merge** in the bulk actions. The action only appears with fewer than 30 rows selected. In the sheet of a risk, use **⋯** > **Merge**.
2. In the **Merging tool**, choose the **Reference version** and the fields to carry over. The merge carries over the ticked tags, controls and threats.

It works the same way as for controls (see [Controls](controls.md)). The merge is irreversible.
