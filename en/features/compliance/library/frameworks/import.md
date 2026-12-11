---
description: >-
  Create a framework from a Dastra template or import it from a JSON or Excel
  file, then adapt it by creating a version.
---

# Dastra import and templates

In **Compliance** > **Library** > **Frameworks**, click **Create a framework**. Two of the three methods in the window create a framework that is already filled in: **Built-in template** and **Import a framework**. The third one, **Personalized**, creates an empty framework (see [Create a custom framework](custom.md)) and depends on your plan.

<figure><img src="../../../../.gitbook/assets/compliance-import-1.png" alt="Create a framework window with the three creation methods" width="700"><figcaption></figcaption></figure>

A framework created from a template or a file is **published** right away. Its chapters and requirements are locked and the **Edit** button is disabled: to adapt them, create a version (see [Framework versions](versions.md)). The name, the logo and the description remain editable, as does the [scoring method](scoring.md) depending on your plan.

Both methods require the import right on the library.

{% hint style="warning" %}
Creating a framework consumes a framework credit of your organization. When the quota is reached, you can still view the details of a template, but you cannot create it until you free up room or increase your quota. Versions do not consume a credit.
{% endhint %}

{% tabs %}
{% tab title="Built-in template" %}
A Dastra template brings the structure of the chapters, the requirements, the linked controls, risks and threats, as well as the scoring method, the thresholds and the key measures of the framework. Check it before use: the app reminds you that templates are purely indicative and that Dastra guarantees neither their completeness nor their compliance.

<figure><img src="../../../../.gitbook/assets/compliance-framework-import-template-1.png" alt="Create a framework window with the template library, the library source and the language"><figcaption></figcaption></figure>

{% columns %}
{% column %}
1. Click **Create a framework**, then **Built-in template**.
2. Search for a template by name. If needed, set the **Choose the library source** filter (**Dastra default library** by default; **Partner library** if your organization has one) and the language. The list also offers the workspaces where you have a role, all of them for an owner, the current one included. A template from another workspace is loaded with your rights in that workspace.
3. To examine a template before choosing it, open its details. The panel has the **Detail**, **Requirements**, **Controls**, **Risks** and **Threats** tabs. The **Detail** tab shows the scoring method read-only.
4. Select the template. The window shows a **Preview**: a simulation that indicates, for each item, whether it will be created or updated. A control, test, risk or threat with the same reference already in your library is updated with the content of the template. Nothing is saved yet.
5. Click **Create**. The framework is added to your library.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-import-3.png" alt="Preview of the items that will be created from the framework template"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

<figure><img src="../../../../.gitbook/assets/compliance-import-2.png" alt="Details panel of a framework template with the Detail, Requirements, Controls, Risks and Threats tabs"><figcaption></figcaption></figure>

You can create a framework from the same template again, even if a framework with that name already exists in the workspace for the same language. The new framework gets a number, for example "ISO 27001 (2)". Frameworks in the recycle bin count in this numbering.
{% endtab %}

{% tab title="Import a file" %}
You can import a framework that you prepared or exported from Dastra. This method requires an available framework credit. The file can contain the scoring method, the thresholds and the key measures of the framework.

1. Click **Create a framework**, then **Import a framework**. If the library is empty, the **Import a framework** button is also offered directly.
2. Choose the format: **JSON** for a .json file, or **Complex excel workbook** for a workbook with several sheets.
3. For an Excel workbook, click **Download the file template**: the import uses it to recognize the data. Turn on **Use native column names or reports (recommended for importing data)** if your file uses the native column names.
4. Upload your file, one at a time.
5. Dastra first shows a simulation, without changing anything. The table indicates for each item whether it will be **Created**, **Updated**, **Ignored** or **Simulated**, with the totals. Check it, then click **Validate** to import.

<figure><img src="../../../../.gitbook/assets/compliance-framework-import-file-1.png" alt="Framework import window in Excel format with the file template to download and the native columns option" width="700"><figcaption></figcaption></figure>

The import creates the framework and all the items it contains. As with a template, importing a file whose name and language already exist again adds a number to the new framework.
{% endtab %}
{% endtabs %}

## Update from the original template

When a newer version of the original template is available, the framework card shows the **Update available** badge and its page offers to update. The update creates a new published version, which becomes the current version, without changing earlier versions or the projects that use them. See [Framework versions](versions.md).
