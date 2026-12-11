---
description: >-
  Define the tests that verify your controls: procedure, frequency, evidence,
  automatic connectors and AI analysis of evidence.
---

# Tests

A test defines how and how often a control is verified, and which evidence this verification relies on. It links controls, collected evidence and the compliance results observed over time. It answers one question: is the control actually applied and effective?

A test is linked to one or more reference controls, runs at a defined frequency and, in compliance projects, is used to produce evidence and usable results.

## List of tests

**Compliance** > **Library** > **Tests** lists all the available tests: their type (manual or automated), their creation date and their linked controls. The filters are **Orphans**, **Requirements**, **Type** and **Framework**. They help you spot tests reused in several contexts and tests that are not attached to any control.

<figure><img src="../../../.gitbook/assets/compliance-tests-1.png" alt="Test library with the type, the linked controls and the filters"><figcaption></figcaption></figure>

* **Create a test** creates a test. Its arrow offers **Import** (see [Import your data](../../general/import.md)).
* Select rows to display the bulk actions: **Edit fields...**, **Export**, **Merge** and **Delete**.

## Create and configure a test

Click **Create a test**, fill in the **Reference** and the **Test name**, then confirm: the **Update test** sheet opens.

{% columns %}
{% column %}
The sheet contains:

* the **Name** and the **Reference** of the test, with a reference suggestion button;
* the **Test frequency**, for a manual test;
* the **Summary**: the purpose of the test, the procedure to follow and the expected evidence;
* the **Automation** section, with **Add connector** (see below);
* at the top of the sheet, the **Linked reference controls** button, which lets you link and unlink controls.

This information guides the execution of the test in a project.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-tests-2.png" alt="Test sheet with the name, the reference, the frequency, the summary and the Automation section"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Manual tests

A test is manual by default. It relies on a human action: document review, interview with teams, check of a register, one-off audit of a process.

When a manual test is added to a project, it requires regular updates of the evidence, according to the frequency defined in the test (monthly, quarterly, yearly, etc.). Evidence thus stays up to date.

### Test window in a project

In a project, a test opens in a window with tabs:

* **Test details**: label, **Test owner**, status, **Test procedure**, **Test frequency** and evidence;
* **Related controls**: the controls verified by the test;
* **Test issues**: the issues reported by auditors on this test (see [Audits](../projects/audits.md));
* **Context**: the project, frameworks and scope the test belongs to.

Adding evidence, running and validating a test are described in [Compliance monitoring](../projects/monitoring.md). In a project, the **⋯** menu of a test in the sheet of a control also offers **Create a copy**, which creates a copy of the test linked to the same control (see [Project implementation](../projects/implement.md)).

## Automated tests with connectors

In addition to manual tests, you can set up automated tests with Dastra connectors, also called automatic evidence collectors. An automated test directly queries items of the workspace, collects evidence and verifies compliance according to defined criteria. It suits recurring or structured controls.

### Install a connector on a test

1. Open a manual test and click **Add connector**.
2. In **Choose an automatic evidence collector to install**, select the connector.

<figure><img src="../../../.gitbook/assets/compliance-tests-3.png" alt="Window to choose an automatic evidence collector to install on a test"><figcaption></figcaption></figure>

3. Set the **Test frequency** (in days, months or years) and configure the default values of the connector.
4. Click **Validate**. The collection of evidence starts immediately with this configuration.

Then click **Execute** to run the collection again on demand. Each execution is saved as evidence of the test. If the configuration of a connector is invalid, automatic collection stays disabled until you fix it.

### Available connectors

| Connector | Collects |
| --- | --- |
| **Collect audits** | The questionnaires of the workspace, according to criteria. |
| **Collect a contract or policy** | A contract or policy, for example to verify its presence and update. |
| **Collect the register of actors** | The stakeholders (third parties) of the workspace. |
| **Collect the AI systems registry** | The register of AI systems, for example to verify their documentation. |
| **Collect the asset register** | The assets of the workspace. |
| **Collect data breach** | The incidents of the workspace. |
| **Collects data processing** | The processing activities of the register. |
| **HTTP Request** | The result of a request to any API or endpoint (see below). |

An automated test can, for example, verify that every AI system has up-to-date, compliant documentation, with no manual intervention.

## HTTP Request connector

Dastra does not let you create other connectors: the **HTTP Request** connector is the generic one. It queries any exposed API or endpoint, for example to query a third-party tool, verify the existence or state of a resource, or automate a technical or documentary control.

<figure><img src="../../../.gitbook/assets/compliance-tests-4.png" alt="HTTP Request connector configuration window with the URL and HTTP Method fields and the Auth, Headers, Query parameters and Body tabs"><figcaption><p>The configuration of the HTTP Request connector, with its Auth, Headers, Query parameters and Body tabs</p></figcaption></figure>

You build the request without writing any JSON:

| Field | Description |
| --- | --- |
| **URL** | Endpoint to query. Required, in `http://` or `https://` format. |
| **HTTP Method** | `GET` or `POST`. |
| **Auth** tab | Choose the **Authentication**: **None**, **API Key**, **Authorization Token (Bearer)** or **Basic Authentication**. The matching header is added automatically to each request. |
| **Headers** tab | Custom headers as key/value pairs, sent in addition to the authentication. |
| **Query parameters** tab | Query parameters as key/value pairs, added to the URL. |
| **Body** tab | **Request body** in JSON format. |

Sensitive fields (API key, token, password) are masked by default; an eye icon lets you reveal them temporarily. Read-only previews show what will be sent: **Headers that will be sent**, **URL that will be called** and **Request body that will be sent**, with sensitive values still masked.

### Result of the request

The test passes when the endpoint answers with an HTTP code in the 2xx family. A response larger than 10 MB is refused, and the request is interrupted after 30 seconds. Each execution is saved as evidence in the compliance project, and the test runs again according to the **Test frequency** chosen when the connector was installed. Success criteria cannot be configured.

## Attach evidence from the file manager

{% columns %}
{% column %}
To add evidence to a test, you can select a file already present in the Dastra file manager, without importing it again. Click **File explorer** in the add evidence window.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-tests-5.png" alt="Add evidence window with the File explorer button"><figcaption><p>The File explorer button selects evidence already present in the file manager</p></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## AI analysis of evidence

Dastra can analyze the evidence attached to a test and indicate whether it matches what the procedure expected. This analysis helps the auditor decide: it never replaces their judgment and neither accepts nor rejects evidence on their behalf.

### How the analysis works

When evidence is added to a test, the AI compares its content with the label and the description of the test procedure. The result is shown in the **AI Appreciation** column of the evidence table, as a colored badge:

| Appreciation | Meaning |
| --- | --- |
| **Correct** | The evidence matches the procedure. |
| **Likely Correct** | The evidence seems to match, a human check is recommended. |
| **Not Correct** | The evidence does not match the procedure. |
| **Unknown** | The AI cannot conclude. |

Hover over the badge to display the **Document** (summary of the analyzed document), the **Analysis confidence** (from 0 to 100%) and the **Details** that justify the appreciation.

The analysis adapts to the type of evidence:

| Evidence type | Analysis method |
| --- | --- |
| Image (screenshot, JPEG, PNG, etc.) | Visual analysis of the content by a vision model |
| Document (PDF, Word) | Text extraction, then text analysis |

The tooltip of the **AI Appreciation** column header recalls this method.

### Activation and settings

The feature depends on the AI subscription for the Compliance module. It is enabled by default in workspaces created since version 2.0.3. In an older workspace, it stays off until an administrator turns it on: open **Workspace settings** > **Compliance** (the **Compliance settings** page) and turn on the **AI evidence auto-scan** option.

{% hint style="info" %}
As long as the option is not turned on, no evidence data is sent to the AI model.
{% endhint %}

To disable the analysis, click **I want to disable this analysis** in the tooltip of a result: the link leads to the compliance settings. The AI model used is configured according to your organization's choice, in the AI assistant settings (model family or Custom AI provider).

### Limits of the analysis

* It neither accepts nor rejects evidence automatically: the final decision belongs to the auditor.
* It does not change the status of the test.
* It is non-binding: an **Unknown** or **Likely Correct** appreciation signals that a human check is recommended.

## Merge tests

After importing several frameworks, the library may contain redundant tests. Merge them into a single reference test.

1. In the test library, select 2 to 29 tests. The **Merge** bulk action only appears with fewer than 30 rows selected. You can also open a test and choose **⋯** > **Merge**.
2. Click **Merge**.
3. In the **Merging tool**, choose the **Reference version**, that is, the test to keep.
4. In the **Keep selected fields** columns, tick the fields to carry over. For a library test, the merge carries over the linked controls.
5. Confirm. The other tests are deleted, and the project tests that came from the deleted tests are attached to the kept test.

It works the same way as for controls (see [Controls](controls.md)).

{% hint style="warning" %}
The merge is irreversible. Check the associations of each source test before confirming.
{% endhint %}

## Link a test to a document

A compliance test can be linked to one or more documents of the Dastra file manager (contracts, policies, documentary evidence, data processing agreements). The link lets you find the tests linked to a document, and the other way around.

### From a document view

When a test is linked to a document, a **Tests** panel appears in the edit view of the document or contract. It shows the reference, name and status of each linked test.

<figure><img src="../../../.gitbook/assets/compliance-test-linked-document.png" alt="View of a contract with the Tests panel listing the linked compliance tests"><figcaption><p>A linked test appears in the Tests panel on the right of the document (here: G-T2 Lawful Basis Spot Check, Done / Pass)</p></figcaption></figure>

### From the file manager

In the file manager, the detail sheet of a document shows in the side column all the Dastra entities it is attached to: processing activities, contracts and compliance tests.

<figure><img src="../../../.gitbook/assets/file-manager-document-with-test.png" alt="Document sheet in the file manager with the Tests section in the side column"><figcaption><p>The file manager shows the tests linked to each document in the detail column</p></figcaption></figure>

This two-way link tells you which tests rely on which document, and lets you find documentary evidence from the file manager.
