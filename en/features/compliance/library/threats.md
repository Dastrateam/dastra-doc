---
description: >-
  Document the threats that can trigger a risk, link them to risks and merge the
  duplicates of the library.
---

# Threats

In Dastra, a threat is the trigger of a risk: it describes how or why a risk can materialize. A threat carries no numerical assessment and is not directly linked to controls.

## Threats, risks and controls

The Dastra model follows a causal chain: a threat can trigger a risk, controls limit the occurrence or effects of the risk, and tests verify the effectiveness of the controls.

| Threat | Risk | Controls | Tests |
| --- | --- | --- | --- |
| No supervision of AI logs | Information leak through AI requests | Logging, supervision, awareness | Log checks, periodic audits |

## List of threats

**Compliance** > **Library** > **Threats** centralizes the identified threats. The table shows their name, their reference and their creation date; the linked risks column can be added with the column selector. The filters are **Requirements** and **Framework**. Reusing existing threats keeps terminology consistent from one risk to another.

<figure><img src="../../../.gitbook/assets/compliance-threats-1.png" alt="Threat library with the list of threats"><figcaption></figcaption></figure>

* **Create a threat** creates a threat. Its arrow offers **Import** (see [Import your data](../../general/import.md)).
* Select rows to display the bulk actions, including **Edit fields...**, **Export** and **Merge**.

## Create and edit a threat

{% columns %}
{% column %}
Click **Create a threat** and fill in:

* the **Threat name** (160 characters at most);
* the **Reference** (required, 50 characters at most);
* the **Description**, optional, which gives context to the threat.

To edit a threat, click its row: the sheet opens, where the name is labeled **Name**.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-threats-2.png" alt="Threat sheet with the Linked risks button, the name, the reference and the description"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Link threats to risks

The link between a threat and a risk is optional: a threat can contribute to several risks, and a risk can have several threats. You manage it from the threat or from the risk (see [Risks](risks.md)).

{% columns %}
{% column %}
1. Open the sheet of the threat and click **Linked risks (n)**. A panel lists the risks already linked.
2. Click **Link risks**, select the risks, then confirm.
3. To remove a link, click the icon of the row (tooltip **Detach**) and confirm. Only the link is deleted.

The **Linked risks** button exists in the library, in the **Threats** tab of a framework and in the **Threats** tab of a project. In read-only mode, the **Link risks** button and the detach icon are hidden.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-threats-3.png" alt="Linked risks panel of a threat with the Link risks button"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Merge threats

The threat library is merged like the risk library. Merging only exists in the library: the **⋯** menu of the sheet is not offered in a project.

1. Select 2 to 29 threats, then click **Merge** in the bulk actions. The action only appears with fewer than 30 rows selected. In the sheet of a threat, use **⋯** > **Merge**.
2. In the **Merging tool**, choose the **Reference version** and the fields to carry over.

It works the same way as for controls (see [Controls](controls.md)). The merge is irreversible. **⋯** > **Delete** deletes the threat.
