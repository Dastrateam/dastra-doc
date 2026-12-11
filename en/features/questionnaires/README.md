---
description: Learn how to perform questionnaires and DPIAs with Dastra.
---

# Questionnaires

Dastra's questionnaire module lets you collect the information you need to manage your compliance: DPIAs, processor questionnaires, compliance questionnaires, transfer impact assessments, and more.

To open the module, click **Questionnaires** in the left menu. The menu has three entries:

* **Questionnaire templates**: the templates you create, import or install from the library;
* **View questionnaires**: the responses to all questionnaires scheduled in the workspace;
* **My responses**: the questionnaires addressed to you, as a respondent or as an approver.

## Answer a questionnaire addressed to you

If you are a respondent or an approver, open **Questionnaires** > **My responses**. The list shows only the questionnaires addressed to you, with their deadline, respondents, status and completion rate. A questionnaire past its deadline carries the **Overdue** badge.

1. Use the tabs above the list to filter by status: **All**, **Pending validation**, **Validated** or **Overdue**.
2. Click a line to open the questionnaire and answer it.
3. When you have answered all the required questions, finalize the questionnaire. It then goes to its approvers: see [Validate a questionnaire](validate.md).

The menu of a line also offers **Share**, **Export** and **Cancel questionnaire**, depending on your permissions. Questionnaires you move to the recycle bin appear when you turn on **View recycle bin**, as described in [Delete a questionnaire or a template](delete.md).

### Move through the questionnaire

The answer page adapts to the width of your browser window, with four layouts: smartphone (under 768 px), tablet (768 to 991 px), laptop (992 to 1,437 px) and large screen (1,438 px and above). It looks the same for internal and external respondents. The questions of the current section appear right below the toolbar, with no block of information to scroll past first.

<figure><img src="../../.gitbook/assets/questionnaires-answer-1.png" alt="Answer page of a questionnaire on a laptop screen, with the toolbar, the avatars of another respondent, the section column and the questions"><figcaption><p>The answer page on a laptop screen, with another respondent present</p></figcaption></figure>

{% columns %}
{% column %}
* **Toolbar**: it stays visible at the top of the page while you scroll through the questions. On a laptop or a large screen, it shows the progress bar on the left, with the number of missing required answers. On the right, it shows the auto-save status, the other people present, the **Details** button and the finalize button.
* **Sections**: on a laptop or a large screen, the section column stays on the left of the questions. On a tablet or a smartphone, a section selector on the left of the toolbar replaces it. It shows the position of the current section out of the number of sections (for example 3/12) and its name. Click it to open the full table of contents, where you choose a section or a question.
* **Floating navigation**: below the questions, a bar offers **Back** and **Next** to move from one section to another. The position of the section (for example 3/12) opens the list of sections, and the **Finalize** button sits next to it.
* **Questionnaire details**: the **Details** button opens the **Questionnaire details** panel, closed by default. It gathers the secondary information: status and number of corrections, related object, creation date, deadline, approvers or the **No validation step** note, and respondents. On a large screen, it sits on the right of the questions and pushes them aside; below that, it opens as a drawer over the page. On a tablet or a smartphone, it also holds the progress and the auto-save status.
{% endcolumn %}

{% column %}
<figure><img src="../../.gitbook/assets/questionnaires-answer-2.png" alt="Answer page of a questionnaire on a smartphone, with the section selector and the floating navigation bar" width="390"><figcaption><p>The answer page on a smartphone</p></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

Questions are displayed in simple mode. Under each question, buttons expand the annotations (for internal users), the attachments and the justification. The justification is expanded by default when it is required or already filled in, and the attachments and annotations when the question already has some.

The menu of the finalize button offers **Export** and **Import** for your answers, only when you can see all the questions of the questionnaire. **Export** appears only if the template allows respondents to export. The finalize button is disabled while a required question has no answer, when the deadline has passed, and when the response no longer accepts answers or you are not one of its respondents.

### Answer with several respondents

When a questionnaire is addressed to several respondents, Dastra users or external respondents, each of them sees who else is working on it at the same time.

* **Who is there**: the toolbar shows the avatars of the other people currently in the questionnaire, three at most, followed by the number of additional people. Hover over them to display **Also answering**, or click them to open the list of active people, with each person's name and section. The **Join** link opens that section. Below the title of a section, a line names the other people on it, for example "Marie is also on this section". The same avatars appear on the section card in the table of contents. A respondent without a name, invited by email only, appears as **External respondent**.
* **Answers of the others**: the answers they save appear on your screen without reloading the page. If you have an edit on the same question that is not saved yet, your edit is kept and is saved after the usual delay.
* **Finalization**: when another respondent finalizes the questionnaire, a message tells you who did it and that the questionnaire no longer accepts answers. Click **Refresh** to open the page of the finalized questionnaire.

Only the name and the avatar of the respondents are shared with the others. No email address is displayed.

## Create a template

{% content-ref url="templates/README.md" %}
[Create a questionnaire template](templates/README.md)
{% endcontent-ref %}

The number of templates depends on your subscription: see [Credits and quotas](../../getting-started/setup/key-concepts.md#credits-and-quotas).

## Schedule a questionnaire

{% content-ref url="schedule.md" %}
[Schedule a questionnaire](schedule.md)
{% endcontent-ref %}

## Monitor questionnaires

{% content-ref url="monitor.md" %}
[Monitor questionnaires](monitor.md)
{% endcontent-ref %}

## Validate a questionnaire

{% content-ref url="validate.md" %}
[Validate a questionnaire](validate.md)
{% endcontent-ref %}

## Export a report

{% content-ref url="export.md" %}
[Export a report](export.md)
{% endcontent-ref %}

## Questionnaire types

{% content-ref url="types/README.md" %}
[Questionnaire types](types/README.md)
{% endcontent-ref %}

## Translate a questionnaire with AI

{% content-ref url="translate.md" %}
[Translate a questionnaire with AI](translate.md)
{% endcontent-ref %}

## Delete a questionnaire or a template

{% content-ref url="delete.md" %}
[Delete a questionnaire or a template](delete.md)
{% endcontent-ref %}

## FAQ

{% content-ref url="faq.md" %}
[FAQ](faq.md)
{% endcontent-ref %}

## Go further

{% content-ref url="../risks/README.md" %}
[Risk management](../risks/README.md)
{% endcontent-ref %}
