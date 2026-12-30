---
description: >-
  Configure the tests, assess the risks, assign owners and automate evidence
  collection.
---

# Project implementation

In the **Implementation** phase, you configure the controls, decide how they are checked and prepare evidence collection. The project already has the frameworks, controls, tests and risks imported during the design phase (see [Project design](design.md)).

## Test status

{% columns %}
{% column %}
By default, all the tests of the project have the **Missing Evidence** result: the control exists and the test is defined, but no evidence has been provided or collected yet.

While the project is not in the **Monitoring** phase, editing or validating evidence is not recommended: Dastra shows a warning, without blocking you.

The **Context** tab of the test details shows where the test comes from: the **Project** (name, status, description and **Frameworks**) and its **Scope**.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/image-458.png" alt="Details of a project test with its Missing Evidence result" width="497"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Configure the compliance tests

Each control can be checked by one or more tests. A test defines:

* a verification procedure;
* a frequency (for example monthly, quarterly or yearly);
* an owner.

A test is manual, when it needs a human action and evidence, or automated, through a Dastra or custom connector.

<figure><img src="../../../.gitbook/assets/image-459.png" alt="Installing a connector on a test" width="462"><figcaption></figcaption></figure>

### Duplicate a test

In the **Controls** tab of the project, open a control: the **Tests (n)** table lists its tests. The **⋯** menu of a test offers **Create a copy**, next to **Delete relationship**.

**Create a copy** creates a copy of the test, linked to the same control. The copy keeps the name, description, type, frequency, owner and library test of the original, and gets a new reference. Rename it if needed. For example, use it to repeat the same test on several applications.

<figure><img src="../../../.gitbook/assets/compliance-implement-1.png" alt="The ⋯ menu of a test in the control window, with the Create a copy and Delete relationship actions" width="954"><figcaption></figcaption></figure>

## Control status and exclusion

Each control of the project has a **Control status**, editable in the list of the **Controls** tab or in the control window:

| Status | Meaning |
| --- | --- |
| **Not implemented** | The control is identified but not put in place yet. This is the status of the controls added to the project from a framework. |
| **Implemented** | The control is in place. It is validated when all its tests pass. |
| **Excluded** | The control does not apply to the project. |

To exclude a control, choose **Excluded**: the **Justify control exclusion** dialog opens. Enter the reason in **Explain why this control should be excluded** (2,000 characters at most). The justification is optional, but recommended. It is displayed on the control and during audits. It is carried over to the statement of applicability, where the excluded control is marked as not applicable (see [Compliance monitoring](monitoring.md)).

An excluded control is no longer assessed: during an audit, the justification is displayed in place of its tests. Adding an excluded control back to the project, with a bulk add, sets it to **Not implemented** again: move it to **Implemented** once it is in place.

<figure><img src="../../../.gitbook/assets/compliance-project-control-exclusion-1.png" alt="Justify control exclusion dialog with the explanation field" width="700"><figcaption></figcaption></figure>

## Assign an owner to all the controls and tests of a requirement

In the **Requirements** tab of the project, the users button to the right of a requirement opens the **Assign owner to all controls and tests** dialog. Use it at the start of implementation, before the **Assign owners to tests** checklist step.

1. Click the button of the requirement concerned. The action applies to the requirement and its sub-requirements.
2. In **Select a user to assign as owner**, choose the person.
3. Turn on **Overwrite existing owner assignments** if you want to replace the owners already defined. Otherwise, only items without an owner are filled in.
4. Click **Validate**.

You need the write right on operational compliance.

<figure><img src="../../../.gitbook/assets/compliance-project-mass-assign-owner-1.png" alt="Assign owner to all controls and tests dialog with the user selection and the overwrite option" width="700"><figcaption></figcaption></figure>

## Link and assess risks

Controls can be linked to one or more risks to measure their effect on risk reduction. In the **Risks** tab of the project, click a risk to open the **Risk details** panel. It lets you:

* define the initial assessment (probability × impact) and the residual assessment, after the controls are applied;
* choose the **Risk response**: **Risk mitigation**, **Risk acceptance**, **Risk avoidance** or **Risk transfer**. The choice is available once the initial and residual risks are assessed;
* link controls with **Assign controls**, and threats with **Assign threats**.

<figure><img src="../../../.gitbook/assets/compliance-implement-2.png" alt="Risk details panel with the initial, current and residual risks, the mitigation, the linked controls and the linked threats" width="986"><figcaption></figcaption></figure>

At the top of the panel, a tile shows the **Initial risk**, the **Current risk** and the **Residual risk** side by side. Until the residual risk is assessed, the current risk equals the initial risk.

The **Current risk** and the **Mitigation** appear only when the **Risk response** is **Risk mitigation**. For any other response, the **Linked controls** card stays empty and asks you to choose mitigation to link controls.

* **Mitigation**: the share of the gap between the initial and the residual risk already achieved. It is the average effectiveness of the linked controls. Excluded controls do not count.
* **Linked controls**: each control shows its effectiveness, that is, the share of its tests that pass, with the note "{n}/{total} tests passing". A control without a test shows "No test: this control does not reduce the risk yet". An excluded control is marked **Not counted**.

### Visualize risks on a map

In the **Risks** tab of the project, the selector above the list switches between the **Table** view, which lists each risk with its scores, and the **Cartography** view, which places the risks on a probability × impact matrix.

The **Cartography** view shows three matrices side by side:

* **Initial risk**: the level assessed when the risk was identified, before any remediation measure;
* **Current risk**: the level at a given point in time, based on the actual progress of remediation actions and controls;
* **Residual risk**: the level expected once all planned measures are implemented, that is, the risk accepted or tolerated by the organization.

Filter by **Framework** to see only the risks of one framework, click a risk to open it, or click **Print** to print the page.

<figure><img src="../../../.gitbook/assets/compliance-project-risks-cartography-1.png" alt="Cartography view of the risks of a project with the Initial risk, Current risk and Residual risk matrices"><figcaption></figcaption></figure>

## Link threats, risks and controls

Threats are the concrete scenarios that can trigger a risk, for example the injection of malicious data, a lack of supervision or the exfiltration of information. A threat can be linked to one or more risks, and it is indirectly covered by the controls in place.

This chain ensures traceability: threat, risk, control, test, evidence. See [Threats](../library/threats.md) to link risks to a threat.

## Install a connector to automate evidence

For some tests, you can install a Dastra connector to automate evidence collection. For example, a connector can:

* check that a policy or a contract exists;
* query a register (AI systems, assets, incidents, processing activities, third parties) or the audits;
* repeat a check without manual action.

The list of connectors and their configuration are described in [Tests](../library/tests.md). Each connector is configured with a frequency and collection parameters suited to the test.

<figure><img src="../../../.gitbook/assets/image-462.png" alt="List of the connectors available to install" width="461"><figcaption></figcaption></figure>

## Export the project lists

The **Controls**, **Tests** and **Risks** tabs of a project each have an **Export** button. It exports the list as it is displayed: the active filters apply. In the export window, choose the format (CSV, Excel or JSON) and the columns to include, then click **Download file**.

The button requires the permission to export the operational data of the compliance module. Without it, it is disabled.
