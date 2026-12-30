---
description: Learn how to use Dastra's "Data processor" record.
---

# "Data processor" record

## Introduction

Article 30 of the GDPR sets out specific obligations for the personal _data controller record_ and the _data_ _processor record_. If your organization acts as both a processor and a controller, your record must therefore clearly distinguish between the two categories of activities.

**In practice, in this case, the CNIL recommends that you keep 2 records:**

1. one for the processing of personal data for which you yourself are responsible,
2. another for the processing operations that you carry out, as a data processor, on behalf of your clients.

The rest of this page deals only with the "Data processor" record.

## The "Data processor" record

Each data processor is required to keep a less extensive record.&#x20;

This record contains:&#x20;

* the **contact details of the data processor**, its representative, if applicable, and its DPO&#x20;
* the **contact details of all data controllers on whose behalf the data processor acts** (usually the clients)&#x20;
* the **categories of data** processed&#x20;
* the **recipients**&#x20;
* the **transfers** outside the EEA&#x20;
* the **security measures**

In Dastra, a processing activity created as a data processor is documented in 12 sections: **General**, **Parties involved**, **Purposes**, **Assets**, **Datasets**, **Controllers**, **Data subject**, **Subject's rights**, **Recipients**, **Measures**, **Documentation** and **Summary**.

Compared with a data controller activity, the **Controllers** section lets you declare the data controllers on whose behalf you act (usually your clients), and there is no **Impact assessment** section.

<figure><img src="../../.gitbook/assets/ropa-processor-1.png" alt="Section navigation of a data processor processing activity"><figcaption><p>The different sections of a "data processor" processing activity in Dastra</p></figcaption></figure>

## The Controllers section

The **Controllers** section lists the data controllers on whose behalf you process the data, usually your clients. You must sign a contract with each of them that includes the clauses set out in Article 28 of the GDPR.

<figure><img src="../../.gitbook/assets/ropa-processor-2.png" alt="Controllers section of a data processor processing activity with the Add controller button"><figcaption><p>The Controllers section of a data processor activity</p></figcaption></figure>

To declare a controller:

1. Click **Add controller**.
2. Choose **Directory** to select a stakeholder of your repository, or **Select an organizational unit**. Only entities can be chosen as controllers (see [Select entities](#select-entities)).
3. Optionally, describe your operations in **Describe how data are processed**.
4. If the controller also receives the data, turn on **Is client/data controller recipient ?**. Under **What data does he have access to?**, choose **Access to all data (default)** or **Access to certain data sets** and tick the datasets concerned.
5. Confirm.

To add several controllers at once, click the arrow on the right of **Add controller**, then choose **Add actors in batch** to select several stakeholders, or **Add org. units in batch** to select several organizational units.

The menu at the end of each row offers **Edit** the controller, **Send an email** (see [Send an email to controllers](#send-an-email-to-controllers)), **Edit stakeholder** and **Delete**. When your workspace uses the Contracts module, **Generate DPA** creates the data processing agreement of the controller. To delete several controllers, tick them and click **Delete**.

To send a controller only its own data, use the **Export for customer/data controller** option of the export window: the file then excludes the other controllers (see [Export / import the record](export-import.md)).

### Select entities

Only entities can be controllers, because a department has no legal personality. In the organizational unit tree, departments stay visible but you cannot select them.

In the **Add org. units in batch** window, you can tick several entities at once:

1. Hover over an entity that contains other entities.
2. Click **Select child entities (n)**. Dastra ticks every entity it contains, at all levels, without ticking the entity itself. The number in parentheses is the number of these entities.
3. Untick the entities you do not want, or tick others: each box stays editable.

When all the child entities are ticked, the button becomes **Deselect child entities (n)**. Entities already declared as controllers are ticked and locked.

<figure><img src="../../.gitbook/assets/ropa-processor-4.png" alt="Add org. units in batch window with the Select child entities button shown when hovering an entity" width="1140"><figcaption><p>Selecting child entities in the organizational unit tree</p></figcaption></figure>

### Send an email to controllers

You can write to your controllers without leaving the processing activity. Open the **Send an email** window in one of these ways:

* **One controller**: in the **...** menu of its row, click **Send an email**. The entry is disabled for a controller entered without a stakeholder or an organizational unit.
* **All controllers**: click the envelope button on the right of **Add controller** (tooltip **Send an email to these people**). The window lists every controller of the processing activity; remove the ones that should not receive the email.
* **From any section**: click the arrow next to the **Save changes** button, then **Send an email**. You then add the recipients yourself.

The same window is available in the **Parties involved** and **Recipients** sections.

In the window:

1. Check the recipients in **To**. Each one is a chip that you remove with the trash icon. Use **Add a user** or **Add a stakeholder** to add more. A stakeholder or a user receives the email at their own address, and an organizational unit receives it through the person responsible for it.
2. If a message **n recipient(s) will not receive the email** appears, click this message. The reason is given for each recipient (see the table below).
3. Enter the **Subject** (180 characters at most) and the **Message**. To start from a document template, click **Select a template** in the editor toolbar.
4. In **Section**, choose the section of the processing activity that the link in the email opens. By default it is the section you were in; with **All sections**, the link opens the **Summary** of the processing activity. Users receive this link. Stakeholders receive the email without the link, because they have no access to the processing activity.
5. Click **Send to n recipient(s)**.

The possible reasons are:

| Reason | Meaning |
| --- | --- |
| **No email address** | The stakeholder has no address. Type it under their name in the window: it is saved on the stakeholder and reused. Without the right to edit stakeholders, ask someone who has it to add the address. |
| **No responsible** | The organizational unit has no responsible person who is a member of the workspace. |
| **Email address not verified** | The user, or the person responsible for the unit, has not verified their address. |
| **Same address as another recipient** | An address receives one email only. The recipient becomes reachable if you remove the other one. |

<figure><img src="../../.gitbook/assets/ropa-processor-3.png" alt="Send an email window with the recipients, one flagged recipient and the Subject, Message and Section fields" width="1000"><figcaption><p>The Send an email window opened from the Controllers section</p></figcaption></figure>

A progress bar (**Emails sent: x/y**) shows the progress. At the end, the window shows how many emails were sent and how many failed; click **Close**. If you close the window before sending, your message is kept as long as the processing activity stays open.

An email goes to 100 recipients at most, and you can start a new email only once your previous one has been sent. Over a rolling 24 hours, a user can email 300 recipients at most and an organization 1,000. If you reach a limit, Dastra refuses the sending and asks you to try again later.

Each email sent from the processing activity is recorded in its **Activity history**: the author, the subject, the number of recipients, and the number of emails sent and failed. The addresses and the text of the message are not kept there.

***

{% hint style="info" %}
You can change the type of processing activity (from one created as a data controller to one created as a processor, and vice versa)\
[The procedure is available here](faq.md#how-can-i-change-my-type-of-processing-activity-from-one-created-as-a-data-controller-to-one-created)

When you switch a processor activity back to a data controller activity, the clients linked to it are removed.
{% endhint %}

## For more information

{% content-ref url="controller.md" %}
[data-controller-record.md](controller.md)
{% endcontent-ref %}
