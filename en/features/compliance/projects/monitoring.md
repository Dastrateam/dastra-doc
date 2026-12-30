---
description: >-
  Collect evidence with test campaigns, track compliance over time and export
  the statement of applicability.
---

# Compliance monitoring

In the **Monitoring** phase, you collect evidence with recurring test campaigns and track how compliance evolves over time.

## Overall monitoring of controls and tests

In the **Controls & tests** area of the project **Overview**, four indicators summarize the status of the project:

* **Controls status**: the proportion of validated controls, meaning implemented controls whose tests all pass;
* **Controls implementation**: the **Implemented** and **Not implemented** controls. Excluded controls are counted in neither. Controls imported with a framework start as **Not implemented**: this indicator moves forward as you set them to **Implemented**;
* **Tests status**: passing tests, missing evidence and failing tests;
* **Tests freshness**: up-to-date tests and expired tests that need new evidence.

<figure><img src="../../../.gitbook/assets/image-464.png" alt="Project overview in the Monitoring phase with the control and test indicators" width="748"><figcaption></figcaption></figure>

### Project history

Below these indicators, the **Project history** chart shows how the project evolves over time. Choose the period with the date picker (3 years at most), then set:

* **Time unit**: **Day**, **Week**, **Month** or **year**;
* **Metric**: **Tests**, **Controls**, **Requirements**, **Risks** or **Compliance**.

Use this chart to show the progress of compliance to management or auditors.

<figure><img src="../../../.gitbook/assets/compliance-monitoring-history-1.png" alt="Project history chart with the period, the time unit and the Tests metric"><figcaption></figcaption></figure>

### Risk tracking

The **Risks** block of the **Overview** gathers:

* the **Average remediation rate** and the **Risk assessment rate** of the project;
* the **Risk map**, which places the risks on the matrix, with a selector for the initial, current or residual risk;
* the **Initial Risk level breakdown**, the **Current Risk level breakdown** and the **Residual Risk level breakdown**, which show the number of risks per level.

For the details of a risk, see [Project implementation](implement.md#link-and-assess-risks).

## Evidence management

{% columns %}
{% column %}
Evidence is the core of the monitoring phase. Add it directly from a test with **Add evidence**: a piece of evidence can be reused across several tests of the project.

You can add:

* evidence files;
* external links;
* evidence already present in the project.

Document each piece of evidence with an **Evidence description** to make later audits easier.

Dastra can also analyze evidence with AI and show the result in the **AI Appreciation** column: see [Tests](../library/tests.md).
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/image-466.png" alt="Add evidence dialog with the file, the external link and the description" width="362"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Test campaigns

A test campaign groups tests to run, each with an owner, before a deadline. It is managed in the **Test campaigns** tab of the project, where you can follow the progress of all the tests of the campaign.

1. Click **Create tests campaign**.
2. Enter the **Campaign label**.
3. If needed, tick **Pre-select all your project tests awaiting evidences**.
4. The campaign opens in configuration: under **Define the test campaign content**, add the tests and check that each one has an owner.
5. Launch the campaign by sending the invitations (see below).

{% hint style="warning" %}
If one or more tests of the campaign have no owner, Dastra shows a warning and asks you to review them before sending the invitations. Use **View tests without owners** to find them.
{% endhint %}

Launching a campaign outside the **Monitoring** phase is not recommended: Dastra shows a warning without blocking you.

<figure><img src="../../../.gitbook/assets/image-467.png" alt="Test campaign configuration with the content, the owners and the deadline"><figcaption></figcaption></figure>

## Launching and tracking campaigns

{% columns %}
{% column %}
Once the campaign is configured:

* the users concerned receive an invitation by email, which you send with **Send invitations** after selecting the owners to notify;
* you can add a personalized message to give context to the request;
* each test progresses individually: **To Do**, **In review**, then **Done**.

The overall progress of the campaign is visible in real time.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/image-468.png" alt="Send invitations dialog with the list of test owners" width="389"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Remind, close and track a campaign

In the list of campaigns, the **⋯** menu of each row offers:

* **Configure**: reopens the campaign configuration;
* **Detail**: opens the campaign dashboard (see below);
* **Send reminder**: select the owners who still have tests to complete. A default reminder is sent, to which you can add a **Custom reminder message**;
* **Close test campaign**: ends the campaign; **Re open campaign** puts it back in progress;
* **Copy link**: copies the link to the campaign;
* **Move to recycle bin**: removes the campaign from the list. Use **Restore** to bring it back, or **Delete** to remove it permanently.

The dashboard opened by **Detail** shows:

* the **Campaign tests** list, which you filter by **Status**;
* a panel with the owner and the **Deadline** of the campaign, the **Validated tests** progress and the **Tests**, **Users** and **Frameworks** indicators.

## Validate tests

To validate a test:

1. Read the **Test procedure**.
2. Add or update the evidence.
3. Click **Validate test**.

The result of a test is **Pass**, **Fail**, **Missing Evidence** or **Expired Evidence**. For a manual test, **Validate test** sets it to **Done**; **Invalidate test** cancels the validation. Once validated, the test contributes to improving the status of the associated control and to the overall indicators of the project.

The invitation sends the user to a personalized tracking dashboard in which they fill in the evidence for the tests they own. This dashboard is also available from **My tests** (see [Projects](README.md)). When a user has completed all their tests, Dastra shows a congratulation message with the **View My Tasks** button.

<figure><img src="../../../.gitbook/assets/image-469.png" alt="Tracking dashboard of a test owner with the tests to fill in" width="661"><figcaption></figcaption></figure>

## Export the statement of applicability (SOA)

The statement of applicability (SOA) is the reference document that gathers all the controls of a framework of the project. It is used for certification audits, for example ISO 27001, and to demonstrate the coverage of requirements to your management or auditors.

The export is done per framework, as an XLSX file:

{% columns %}
{% column %}
1. Open the compliance project.
2. On the **Overview**, click the **⋯** menu of the framework card, or open the **Requirements** tab and use the **⋯** menu of the framework.
3. Click **Export statement of applicability**.

Export access to operational compliance is required.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-monitoring-1.png" alt="Framework card menu with the Export statement of applicability action" width="376"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

The file contains one row per control, with the following columns:

| Column | Content |
| --- | --- |
| `ControlId` | Reference of the control. |
| `Label` | Name of the control. |
| `Description` | Description of the control, without formatting. |
| `Applicable` | Applicability: a control whose status is **Excluded** is not applicable. |
| `Justification` | Exclusion justification entered on the control (see [Control status and exclusion](implement.md#control-status-and-exclusion)). |
| `ImplementationStatus` | Status of the control: **Not implemented**, **Implemented** or **Excluded**. |
| `Evidence` | References to the evidence collected on the tests of the control. |
| `Auditor` | Owner of the control. |
| `RequirementNodes` | Requirements covered by the control. |
