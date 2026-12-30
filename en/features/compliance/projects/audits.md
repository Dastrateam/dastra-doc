---
description: >-
  Create, run and finalize the internal and final audits of a compliance
  project: scoring, non-conformities, remediation budget and report.
---

# Audits

The **Internal audit** and **Final audit** phases of a project assess compliance at a given point in time, internally or with external auditors.

An audit covers one framework of the project. Auditors assess each requirement using the controls, tests and evidence already in the project, then the audit is finalized with an overall assessment.

<figure><img src="../../../.gitbook/assets/image-509.png" alt="Overview of a project in the Internal audit phase with the assistant checklist" width="493"><figcaption></figcaption></figure>

## What the module does

* Run audits, internal or external, with standard frameworks (GDPR, AI Act, etc.) or your own frameworks.
* Assess requirements with compliance statuses, or with scores, depending on the scoring method of the framework.
* Spot major and minor non-conformities, and measure the gap to the target score.
* Estimate the remediation budget requirement by requirement.
* View the controls, tests and evidence collected by the project during the assessment.
* Report the issues found on tests and create corrective tasks.
* Export the results as XLSX, PDF, DOCX, JSON, HTML or Markdown.

## Manage the list of audits

The **Audits** tab of the project lists the audits of all frameworks. The **Active** badge marks the audit defined as current for each framework. For a framework with a scored method, a score badge `x / scale` appears next to the compliance percentage (see [Scoring and non-conformities](#scoring-and-non-conformities)).

<figure><img src="../../../.gitbook/assets/image-508.png" alt="Audits tab of a project with the list of audits and the Create a new audit button"><figcaption></figcaption></figure>

The **⋯** menu of each row offers:

* **Export**;
* **Edit**;
* **Activate audit**: the audit becomes the current audit of its framework;
* **Move to recycle bin**, then **Restore** or **Delete**.

## Create an audit

Create an audit from the compliance project, not from the Questionnaires module.

{% columns %}
{% column %}
1. Open the **Audits** tab of the project and click **Create a new audit**. You can also open the **⋯** menu of a framework card on the project **Overview** and choose **Create a new audit**: the framework is then already selected.
2. In **Please select the framework you would like to audit**, choose the framework. The list shows for each one whether an audit is already in progress.
3. Fill in the general information, the audit phase and the dates (tables below).
4. Choose the options.
5. Click **Validate**. The **Audit digest** opens.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/image-510.png" alt="Audit creation dialog with the name, auditors, phase and dates" width="339"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

If the project has no framework, Dastra shows **There is no framework to audit**: add a framework to the project first (see [Project design](design.md)).

{% hint style="info" %}
Creating an audit outside an audit phase is not recommended: Dastra shows a warning but does not block you. Choosing **Final audit** as the **Audit phase** triggers a similar warning while the project is not in the **Final audit** phase.
{% endhint %}

### General information

| Field | Description |
| --- | --- |
| **Name** | Title of the audit, for example "Annual compliance audit". Required, 80 characters at most. |
| **Summary** | Context or specific scope of the audit. Optional, 500 characters at most. |
| **Auditors** | Users allowed to perform the audit. Required. If you are not in this list, you cannot assess the requirements, even if you are the organization owner. |

### Audit phase and dates

The **Audit phase** segments the audit and lets you filter the governance dashboards. It is independent of the project phase.

| Phase | Use |
| --- | --- |
| **Initial analysis** | Scoping: definition of the scope, the framework and the regulatory stakes. Default value. |
| **Preparation** | Logistics: assigning controls to auditors and planning interviews. |
| **Pre-audit** | Mock audit: self-assessment to identify gaps before the official deadline. |
| **Final audit** | Closing: final scoring, conclusions and official report. |

Fill in the **Start date** and the **Deadline** to frame the audit in time. Both are required.

### Options

* **Preserve results from a previous audits ?**: starts from the assessments of an existing audit, with their statuses, comments, scores per dimension and remediation budget. It is useful for recurring audits or to redo an audit whose controls were not satisfactory. Then select the audit whose results you want to reuse.
* **Define as current audit**: the audit feeds the tracking indicators of the framework, including the compliance rate shown on the project overview. Enabled by default.
* **Notify auditor by email**: sends an invitation to the designated auditors. Enter a **Message content** if needed, then keep **Send email immediately** enabled, or disable it and choose a date and time within the next 3 days.

The currency of the remediation budget is not chosen at creation: it is EUR by default. To change it, click **Edit** in the audit digest, then set **Budget currency**.

## Run the audit

The **Audit digest** gathers progress, results and team. It has two columns.

| Area | Content |
| --- | --- |
| Left column, **Assessed requirements (x/y)** tab | The framework tree with the status of each requirement. **Filter by status** and **Non-conformities** narrow the list. The **Comments** and **Costs** switches show the comment and the remediation budget under each requirement. |
| Left column, **Test issues (n)** tab | The issues reported by auditors on tests (see [Report an issue on a test](#report-an-issue-on-a-test)). |
| Left column, **Graphs** tab | One chart, as a radar or as bars, of the first-level or second-level requirements: completion rate, compliance and validated controls of each. |
| Right column, top | The audited scope, the title, the description, the status and phase of the audit, the dates and the framework with its version. **Edit** opens the general information and the budget currency. |
| **Progression** | The progress percentage and the distribution of requirements (not audited, compliant, partially compliant, not compliant, not applicable). For a scored method, the card adds the **Compliance score**, the target badge and the average of each dimension. The badges for major and minor non-conformities appear as soon as there are any. |
| **Remediation budget** | The total **Effort**, **Implementation cost** and **Recurring cost** (per year) of the audit. The card appears only when at least one budget is entered. |
| **Auditors** | The auditors, with the number of assessments each one completed. **Add auditor** and **Remove auditor** let you adjust the team during the audit. |
| **Attachments** | The external evidence documents, available to all auditors. |

<figure><img src="../../../.gitbook/assets/compliance-audits-2.png" alt="Right column of the digest of a scored audit with the score, the target, the averages per dimension, the non-conformities and the remediation budget" width="317"><figcaption></figcaption></figure>

The task and comment buttons of the digest let you follow the audit with other users, for example to create corrective tasks.

The **Fill in audit** button opens the assessment on the first requirement still to assess. Its menu also offers:

* **Reopen the audit**: makes a finalized audit editable again;
* **Export**;
* **Copy link**;
* **Archive audit**, then **Restore** to bring it back. The audit defined as current cannot be archived.

If you are not designated as an auditor, the **Fill in audit** button is locked: ask to be added to the **Auditors** list. Once finalized, the audit is shown read-only. From the **Audits** tab, its digest opens with **Fill in audit** locked. **Reopen the audit** makes it editable again.

## Scoring and non-conformities

How requirements are assessed depends on the **Scoring method** of the audited framework. The audit uses that method, together with the target and the thresholds defined with it: see [Scoring method](../library/frameworks/scoring.md) to set them.

| Method | What the auditor enters | Compliance score |
| --- | --- | --- |
| **Compliance statuses** | One status per requirement: **Compliant**, **Partially compliant**, **Not compliant** or **Not applicable**. | A percentage: compliant requirements plus half of the partially compliant ones, divided by the applicable requirements. |
| **CyberFundamentals (CyFun)** | Two scores from 1 to 5: **Documentation** and **Implementation**. | The average of the two scores, rounded to 0.5, is the score of the requirement. The audit score is the average of these scores, out of 5. |
| **Maturity level** | One **Maturity** score, from 0 to 5. | The average of the scores, out of 5. |
| **Coverage rate** | One **Coverage** score, from 0 to 100%. | The average of the scores, out of 100. |

Not applicable requirements are left out of the score.

### Target and verdict

For a scored method, the framework can define a **Target score**, a **Key measure minimum** and a **Category minimum**. The audit then shows **Target {n} reached** or **Target {n} not reached**. Hover over the badge to read why the target was missed:

* **Average score below the target**;
* **Key measures below their minimum**;
* **Categories below their minimum**;
* **Some applicable requirements are not scored yet**.

The statuses method has no target and no verdict.

### Non-conformities

Dastra qualifies non-conformities automatically as auditors assess:

* with the statuses method, a **Not compliant** requirement is a non-conformity. A **Partially compliant** requirement is not;
* with a scored method, a requirement scoring below the **Target score** is a non-conformity. For a **Key measure**, the **Key measure minimum** applies, or the target when that minimum is not defined. Without a **Target score**, only key measures below the **Key measure minimum** are non-conformities. Without a target or a minimum, no requirement is one.

A non-conformity is major when the requirement is a key measure, and minor otherwise. Key measures carry the **Key** badge in the tree and the **Key measure** note on the requirement.

The **{n} major** and **{n} minor** badges appear in the assessment header and in the digest. In the assessment, clicking a badge filters the tree.

## Assess the requirements

The assessment lets you go through each requirement of the framework without leaving the audit page.

| Area | Content |
| --- | --- |
| Navigation bar | **Back** and **Next** move through the requirements. An arrow jumps to the next requirement not yet assessed. A counter shows the position (for example 1/31). |
| Left pane | The framework tree, with the state filter at the top (see below). |
| Central area | The objective of the requirement, then the associated controls with their tests. Click a control, a test or a piece of evidence to open it in a side panel, without leaving the assessment. Each test shows its evidence: files (preview and download), links and, for an automated test, **Automated test results**. A test without evidence shows **This test doesn't have any evidences**. |
| Right pane | The audit header, then the **Assessment**, **History**, **Audit** and **Framework** tabs. |

<figure><img src="../../../.gitbook/assets/compliance-audits-1.png" alt="Audit assessment with the framework tree, the controls and tests, the audit header and the assessment form"><figcaption></figcaption></figure>

### Audit header

Above the tabs, the header gathers:

* the **Complete audit** button, enabled when all requirements are assessed, with the number of requirements left (see [Finalize the audit](#finalize-the-audit));
* the task and comment buttons and, as soon as a test is reported, a **Test findings** flag button that opens the list of reports without leaving the assessment;
* the **Compliance score** (`x / scale` for a scored method, a percentage otherwise) and the target, with a tooltip that details the calculation;
* the number of requirements assessed ("{assessed}/{total} requirements assessed", then **All requirements assessed**) and a distribution bar;
* the total **Remediation budget** and the non-conformity badges.

<figure><img src="../../../.gitbook/assets/compliance-audits-3.png" alt="Assessment header with the score, the target, the progress, the remediation budget and the non-conformity badges" width="402"><figcaption></figcaption></figure>

### Filter the requirements

The state filter of the tree, **All (n)**, offers **To assess**, **Comment only**, **Assessed**, **Major non-conformities**, **Minor non-conformities** and **Not applicable**. Each entry shows the number of requirements concerned.

<figure><img src="../../../.gitbook/assets/compliance-audits-5.png" alt="State filter of the tree with the number of requirements per state" width="320"><figcaption></figcaption></figure>

### Enter the assessment

After analyzing the evidence, fill in the **Assessment** tab. The form saves automatically: an indicator confirms the save and shows the name of the auditor. It stays editable after the decision.

1. Enter a **Comment** (5,000 characters at most) to justify your opinion. Saved without a status, it puts the requirement in the **Comment only** state.
2. If needed, open **Remediation budget** and fill in **Effort (person-days)**, **Implementation cost** and **Recurring cost**, in the currency of the audit. The block opens by itself when the requirement needs remediation.
3. Decide on the requirement, depending on the method of the framework:

{% tabs %}
{% tab title="Statuses method" %}
Choose one of the statuses:

| Status | Meaning |
| --- | --- |
| **Compliant** | The evidence provided fully satisfies the requirement. |
| **Partially compliant** | Evidence exists but it is insufficient or incomplete. |
| **Not compliant** | No evidence, or the control is considered ineffective. |
| **Not applicable** | The requirement does not concern the scope of the audit. |
{% endtab %}

{% tab title="Scored method" %}
Score each dimension: one button per level for **Documentation**, **Implementation** or **Maturity**, a slider for **Coverage**. When all dimensions are scored, the requirement moves to the **Scored** state. The **Not applicable** button leaves the requirement out of the score.

<figure><img src="../../../.gitbook/assets/compliance-audits-4.png" alt="Assessment form of a scored requirement with the documentation and implementation levels and the remediation budget" width="402"><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}

Once the requirement is decided, two buttons appear under the form: a trash button that deletes the assessment, and **Move next**, which goes to the next requirement to assess. The Ctrl+Enter shortcut (Cmd+Enter on Mac) does the same.

The **History** tab shows the assessments of the same requirement in the audits of the same project. The **Audit** tab recalls the information of the audit, including the **Budget currency**, and the **Framework** tab that of the framework.

### Report an issue on a test

When the evidence of a test is not satisfactory, report it to the test owner without blocking the assessment.

{% columns %}
{% column %}
1. In the central area, find the test and click **Report issue**.
2. Choose the **Severity**: **Low**, **Medium** (default) or **High**.
3. In **What is wrong with the evidences provided**, describe the problem. The comment is optional, but it helps the test owner improve the evidence.
4. Click **Create issue**.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-audit-findings-1.png" alt="Report issue dialog with the severity and the comment" width="420"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

The button is then replaced by a flag colored by severity. Hover over it to read the comment or delete the report. A test can carry only one report per audit.

Reports are gathered in the **Test issues** tab of the audit digest, with the reference, the test, its status and its severity. Filter by **Severity**, then tick tests to:

* **Invalidate tests**: the reported tests go back to the **To Do** status. Dastra then asks whether you want to relaunch a test campaign to notify their owners, who update their evidence before the next audit;
* **Test campaign launch**: directly creates a campaign with the ticked tests (see [Compliance monitoring](monitoring.md)).

<figure><img src="../../../.gitbook/assets/compliance-audit-findings-2.png" alt="Test issues tab with the reported tests, their severity and the Invalidate tests and Test campaign launch buttons" width="600"><figcaption></figcaption></figure>

## Finalize the audit

When all requirements are assessed, the **Complete audit** button in the assessment header becomes available. It opens a dialog where you enter the **Final Audit Assessment** (required, 1,000 characters at most). This summary gives an overall opinion on the maturity level of the audited scope, highlights points of attention or successes, and can include summary documents attached from the file manager.

Click **Validate** to close the audit.

{% hint style="warning" %}
Once the audit is finalized, individual assessments can no longer be edited, unless you reopen the audit with **Reopen the audit**.
{% endhint %}

## Use the results

The finalized audit feeds compliance tracking:

* the compliance percentage per framework appears on the project overview and in **Compliance** > **Statistics**. For a scored method, the framework card and the list of audits show the `x / scale` score;
* the **Final Audit Assessment** appears at the top of the audit digest;
* non-compliant or partially compliant requirements can be followed with tasks, created from the audit task button, before the next monitoring cycle.

<figure><img src="../../../.gitbook/assets/image-506.png" alt="Compliance percentage per audit on the dashboard"><figcaption></figcaption></figure>

### Export the audit

The menu of the **Fill in audit** button and the **⋯** menu of the list of audits offer **Export**. Choose the format: XLSX, PDF, DOCX, JSON, HTML or Markdown.

For the PDF, DOCX, HTML and Markdown formats, three options set the content of the report:

* **Include the controls and tests**, enabled by default;
* **Include the action plan (linked tasks)**, disabled by default. This option requires the right to read tasks;
* **Include the budget**, enabled by default.

The report contains the sections **Summary**, **Non-conformities** (major, then minor), **Action plan**, **Score by category**, **Auditors**, **Final audit appreciation**, **Requirements assessment** and **Score by function**. Sections that do not apply to the scoring method or to the audit are left out.

The Excel export of a scored audit contains one column per scoring dimension, with the score of each requirement, as well as the remediation budget columns.
