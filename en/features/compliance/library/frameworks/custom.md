---
description: >-
  Create your own framework: chapters, requirements, key measures and control
  linking, with AI help for references and controls.
---

# Create a custom framework

A custom framework turns a framework specific to your organization into items you can use in Dastra: internal policy, sector standard, AI approach, security, quality or governance. This method depends on your plan. It consumes a framework credit, like an import.

## Create the framework

{% columns %}
{% column %}
1. In **Compliance** > **Library** > **Frameworks**, click **Create a framework**, then **Personalized**.
2. If you wish, add a logo, then fill in the **Framework label** (120 characters at most, for example _Custom AI_ or _AI-ISSP, Demo_) and the **Framework language**. The name and the language are required.
3. Click **Create**.

The framework is added to the library as a draft and its page opens. The language remains editable in the **Detail** tab.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-1.png" alt="Framework creation window with the logo, the name and the language"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Open the editor

A newly created framework is empty and its page is read-only. Click **Edit**: the editor opens and shows **Your framework is empty**, with the **Create chapter** and **Create requirement** buttons. The **Go back to framework detail** link takes you back to the page.

From the page, **Publish** and the **Actions** menu remain available: **Export** (PDF, Word, Excel, JSON, HTML or Markdown), **Create a copy** and **Move to recycle bin**. **Restore** brings a framework back from the recycle bin, **Delete** removes it permanently.

<figure><img src="../../../../.gitbook/assets/compliance-custom-2.png" alt="Editor of an empty framework with the Create chapter and Create requirement buttons"><figcaption></figcaption></figure>

{% hint style="warning" %}
The editor is only available for a draft version. The requirements of a published version are locked and **Edit** is disabled: create a version to evolve them (see [Framework versions](versions.md)). The name, the logo and the description remain editable, as do the **Framework language**, the **Website url** and, depending on your plan, the [scoring method](scoring.md).
{% endhint %}

## Structure with chapters

Dastra accepts root chapters and sub-chapters, on two levels at most.

{% columns %}
{% column %}
Click **Create chapter** and fill in:

* **Reference**: required, 50 characters at most. It must be unique in the framework, and Dastra checks its availability as you type;
* **Name**: required, 200 characters at most.

Use chapters to group by major themes, for example governance, security, operations or uses.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-3.png" alt="Chapter creation window"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Create a requirement

A requirement states what the organization must comply with. It links the framework to controls.

{% columns %}
{% column %}
Click **Create requirement** and fill in:

* **Reference**: required, 50 characters at most;
* **Name**: required, 200 characters at most;
* **Description**: optional, 4,000 characters at most.

Dastra can suggest a reference consistent with the name of the requirement, its parent chapter and the context of the framework. You can change it.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-4.png" alt="Requirement creation window with the suggested reference"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Flag a requirement as a key measure

The **Key measure** switch does not appear in the creation window.

{% columns %}
{% column %}
1. In the editor, click the requirement to display its card.
2. Click **Edit** on the card.
3. Turn on **Key measure**: a non-compliant key measure is a major non-conformity.
4. Click **Save changes**.

A **Key** badge then appears on the requirement in the tree. Only requirements can be key measures, not chapters. The effect in audits is described in [Scoring method](scoring.md).
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-5.png" alt="Card of a requirement in edit mode with the Key measure switch"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Organize chapters and requirements

The menu of each item in the tree offers:

* **Rename**, for a chapter;
* **Move to**, to choose another chapter or the **Framework's root**;
* **Delete**.

You can also reorder items by drag and drop. Each requirement shows the number of linked controls, tests and risks, which gives its coverage level.

<figure><img src="../../../../.gitbook/assets/compliance-custom-6.png" alt="Move menu of a requirement in the framework tree" width="730"><figcaption></figcaption></figure>

## Link controls to a requirement

Controls are the concrete measures that demonstrate compliance with a requirement. Open the requirement: the **Add controls** button opens a window with two options. Its menu also offers **Create a control**, to create a new one.

<figure><img src="../../../../.gitbook/assets/compliance-custom-7.png" alt="Choice between linking existing controls or creating or linking with AI"><figcaption></figcaption></figure>

### Link existing controls

{% columns %}
{% column %}
Choose **Link controls**, select one or more controls already in the library and attach them to the requirement. A single control can answer several requirements: it is then shared between them.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-8.png" alt="List of existing controls to link to a requirement"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Create or link with AI

{% columns %}
{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-9.png" alt="Create or link with AI window with the existing controls and the proposed new controls"><figcaption></figcaption></figure>
{% endcolumn %}

{% column %}
Choose **Create or link with AI**. From the content of the requirement, the context of the framework and the controls of the library, the assistant spots the relevant existing controls and offers to create the missing ones. A control created this way takes its description, its link to the requirement and the associated tests. The option requires the AI subscription for the Compliance module and write access to the library, and each call uses 1 AI credit.
{% endcolumn %}
{% endcolumns %}
