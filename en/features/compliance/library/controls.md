---
description: >-
  Create, document and link the controls of the library to requirements, tests
  and risks, then merge duplicates.
---

# Controls

A control turns a requirement into a concrete measure that you can verify and audit over time. It can cover several requirements, be shared across several frameworks and be linked to tests and risks. Controls in the library have no status: the status of a control (for example **Not implemented**) only exists in a project.

## Where to find controls

{% tabs %}
{% tab title="From the framework" %}
In the **Controls** tab of a framework page, you see the controls attached to the requirements of the framework, their remediation type and the requirements they cover. This view helps you understand the coverage of the framework.

The columns for associated tests and risks are not displayed by default: add them with the column selector.

<figure><img src="../../../.gitbook/assets/compliance-controls-1.png" alt="Controls tab of a framework with the list of controls and their remediation type"><figcaption></figcaption></figure>
{% endtab %}

{% tab title="From the library" %}
**Compliance** > **Library** > **Controls** lists all the controls of the organization, across all frameworks. The tiles at the top count the controls: **Total**, **Orphans**, **With tests**, **With risks** and the number of **Associations**. The filters are **Tags**, **Orphans**, **Requirements** and **Framework**.

* **Create a control** creates a control. Its arrow offers **Import** (see [Import your data](../../general/import.md)).
* Select rows to display the bulk actions: **Edit fields...**, **Export**, **Merge** and **Delete**. The menu of a row also offers the export.

<figure><img src="../../../.gitbook/assets/compliance-controls-2.png" alt="Control library with the tiles, the filters and the list of all controls"><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}

## Create a control

1. In the control library, click **Create a control**.
2. Fill in the **Control name**. Dastra fills in the **Reference** with a suggested value, which you can change.
3. Confirm: the **Edit control reference** sheet opens so you can complete the control. The suggestion button on the right of the **Reference** proposes another value there.

The reference is the unique identifier of the control in the library. Dastra suggests it from the context of the control and naming conventions; you can change it.

<figure><img src="../../../.gitbook/assets/compliance-controls-4.png" alt="Control creation window with the suggested reference" width="700"><figcaption></figcaption></figure>

## Control sheet

{% columns %}
{% column %}
The **Edit control reference** sheet contains these fields:

* **Control name** (required): the action or measure implemented;
* **Reference** (required);
* **Description** (optional);
* **Remediation type** (required): **Preventive** if the control aims to prevent a risk from occurring (training, access rules, validation before going live), **Mitigation** if it aims to reduce the impact or probability of an existing risk (monitoring, detection, mitigation plan);
* **Tags**, to categorize controls, search them and filter them.

Three collapsible sections follow: **Linked requirements (n)**, **Linked tests (n)** and **Linked risks (n)**.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-controls-3.png" alt="Control sheet with the fields and the Linked requirements, tests and risks sections"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Link requirements

In **Linked requirements (n)**, click **Link requirements**. A control can answer several requirements of a single framework and requirements of different frameworks. The window shows one framework at a time, with a summary of the selected requirements grouped by framework. In the control sheet, the **Linked requirements (n)** section groups the requirements by framework, with the version number next to the name (for example _Version 2_). This lets you link an internal control to a regulatory framework and build bridges between frameworks.

<figure><img src="../../../.gitbook/assets/compliance-controls-6.png" alt="Window to link a control to requirements, with one framework at a time and the summary by framework"><figcaption></figcaption></figure>

### Link tests

[Tests](tests.md) verify the existence, application and effectiveness of a control. In **Linked tests (n)**, two buttons are offered: **Link tests** to link existing tests, and **Create a test** to create one.

{% columns %}
{% column %}
To get help from AI:

1. Click **Link tests**.
2. Choose **Select or generate tests with AI**.
3. Browse the **Existing tests** of the library, then the **New tests** the assistant offers to create.
4. Select the ones you want and confirm.

The option requires the AI subscription for the Compliance module and write access to the library. Each call uses 1 AI credit.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-controls-5.png" alt="Select or generate tests with AI window with the existing tests and the new tests"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Link risks

In **Linked risks (n)**, click **Link risks** to link existing [risks](risks.md), or **Create a risk** to create one from the sheet. The link shows which risks a control covers and lets you assess its effect on the residual risk.

## Merge controls

Over time, the library may contain redundant controls coming from different frameworks. Merge them into a single reference control.

The matching is entirely manual: Dastra does not detect duplicates, so it is up to you to choose the controls to consolidate.

1. In the library, or in a project, select 2 to 29 controls. The **Merge** bulk action only appears with fewer than 30 rows selected.
2. Click **Merge**. You can also open a control and choose **⋯** > **Merge**: a step then lets you choose the other controls.
3. In the **Merging tool**, choose the control to keep with the radio button of its column: it carries the **Reference version** label.
4. In the other columns, labeled **Keep selected fields**, tick the fields to carry over to the reference version. **Select all** ticks the whole column.
5. Confirm. The other controls are deleted, and the project controls that came from the deleted controls are attached to the kept control.

For a library control, the merge carries over the ticked tags, risks, tests and requirements. For a project control, it carries over the requirements, tests, risks, tags and owner.

<figure><img src="../../../.gitbook/assets/compliance-controls-7.png" alt="Selection of several controls and bulk actions menu with the Merge option"><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/compliance-controls-8.png" alt="Side-by-side comparison table of the controls with selection of the values to keep"><figcaption><p>The Merging tool shows the controls side by side, one column per control</p></figcaption></figure>

{% hint style="warning" %}
The merge is irreversible. Check the associations of each control before confirming.
{% endhint %}

Common use cases:

* several framework imports created equivalent controls: the merge groups them into a single control;
* a control that covers both ISO 27001 and the AI Act can be obtained by merging the controls coming from each framework;
* before an audit, deleting orphan or redundant controls makes the dashboard easier to read.
