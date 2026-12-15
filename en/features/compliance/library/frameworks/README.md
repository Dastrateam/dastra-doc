---
description: >-
  Browse the frameworks of the library, open their page and choose how to create
  one: template, file or custom creation.
---

# Frameworks

A framework gathers requirements, controls, risks and threats. You then add it to your compliance projects. It also carries a [scoring method](scoring.md), which sets how auditors assess its requirements.

## List of frameworks

Open **Compliance** > **Library** > **Frameworks**. The list shows the frameworks of your organization: those you created, those you imported from a Dastra template and those you imported from a file.

<figure><img src="../../../../.gitbook/assets/compliance-library-frameworks-1.png" alt="List of the library frameworks with the side menu and the used frameworks gauge"><figcaption></figcaption></figure>

Use the search and the **Status** (draft or published) and **Framework language** filters. **View recycle bin** shows the frameworks moved to the recycle bin.

Each card shows:

* the logo and the name of the framework;
* **Version n** and, for a draft version, the **Draft** badge;
* the **Update available** badge when a newer version of the source template exists (see [Framework versions](versions.md));
* the number of requirements, controls, tests and risks.

The card menu offers **Detail**, **Edit** and **Export**. When the library is empty, the page directly offers **Import a framework** and **Create a framework**.

At the bottom of the side menu, the gauge of used frameworks shows your consumption of credits. The quota is shared across the whole organization, not per workspace. The versions of a framework do not consume a credit.

## Create and evolve a framework

Click **Create a framework**: the window offers to start from a template, to start from scratch or to import a file. The following pages detail each method, as well as versions and scoring.

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Dastra import and templates</strong></td><td>Start from a template of the library, or import a JSON or Excel file.</td><td><a href="import.md">import.md</a></td></tr><tr><td><strong>Create a custom framework</strong></td><td>Build your own framework chapter by chapter.</td><td><a href="custom.md">custom.md</a></td></tr><tr><td><strong>Framework versions</strong></td><td>Evolve a framework without changing the projects that use it.</td><td><a href="versions.md">versions.md</a></td></tr><tr><td><strong>Scoring method</strong></td><td>Choose how requirements are scored in audits, and set the thresholds.</td><td><a href="scoring.md">scoring.md</a></td></tr></tbody></table>

## Framework page

Click a card to open the page of the framework.

<figure><img src="../../../../.gitbook/assets/compliance-frameworks-1.png" alt="Framework page with its tabs, the Publish and Edit buttons and the Actions menu"><figcaption></figcaption></figure>

Under the name, the page shows the version, the **Current version** mention and the status. The name and the logo can be edited directly in the header.

The buttons at the top right are:

* **Publish** or **Cancel publication**, depending on the status;
* **Edit**, which opens the framework editor. It is disabled on a published version, whose requirements are locked: create a version to evolve them;
* **Actions**: **Export** (PDF, Word, Excel, JSON, HTML or Markdown), **Create a copy** and **Move to recycle bin**. In the recycle bin, the menu offers **Restore** and **Delete**.

The tabs present the content of the framework:

* **Requirements**: the tree of chapters and requirements, read-only;
* **Controls**, **Tests**, **Risks** and **Threats**: the objects attached to the framework (see [Controls](../controls.md), [Tests](../tests.md), [Risks](../risks.md) and [Threats](../threats.md));
* **Detail**: the **General information** (status, language, website, description), **Scoring method** and **Version information** cards;
* **Versions**: the history of versions.
