---
description: >-
  Publish the list of your subprocessors in your Trust Center: choose the
  stakeholders, their order and their description.
---

# Subprocessors

This feature adds a **Subprocessors** tab to the portal. It presents the third parties that process personal data on your behalf, with a link to their privacy policy. It is for the people who configure the Trust Center.

You choose the subprocessors among the [stakeholders](../../mapping/repositories/stakeholders.md) of the workspace. The list does not depend on the organizational unit of the Trust Center.

## Activate the tab

Check **Subprocessors** in the **Configuration** section of the edit page. The **Subprocessors** section then unlocks further down the page. Its title shows the number of listed subprocessors, for example **Subprocessors (3)**. See [Homepage and general configuration](home.md).

## Choose the subprocessors

1. Open the **Subprocessors** section of the edit page.
2. Click **Add subprocessors**.
3. In the window, check the stakeholders to display. To find a stakeholder, use the search and the filters:
   * **Data processings**: the stakeholders that are recipients of the processing activities you choose;
   * **Responsibility**: the role of the stakeholder, for example processor.
4. Click **Validate**. The stakeholders already listed are no longer offered.
5. Save the Trust Center.

<figure><img src="../../../.gitbook/assets/trust-center-subprocessors-2.png" alt="Add subprocessors window with the list of stakeholders and the Data processings and Responsibility filters, the latter open" width="1000"><figcaption><p>Selecting the stakeholders to display as subprocessors</p></figcaption></figure>

## Set how each subprocessor appears

Each row of **Listed subprocessors** shows the logo of the stakeholder, its name, which opens its record in a new tab, and its privacy policy. You can:

* enter a short description of at most 160 characters, for example what the subprocessor does for you. This description belongs to the Trust Center: it is not read from the stakeholder record;
* change the order by dragging the handle at the left of the row. The portal follows this order;
* remove a subprocessor from the list with the trash icon. This does not delete the stakeholder.

The privacy policy comes from the stakeholder record, in the **Privacy policy url** field. A stakeholder without this address shows the **No privacy policy** warning: fill in the field in its record. See [Stakeholders](../../mapping/repositories/stakeholders.md).

<figure><img src="../../../.gitbook/assets/trust-center-subprocessors-1.png" alt="Subprocessors section with three listed subprocessors, each with its logo, privacy policy and description" width="994"><figcaption><p>The Subprocessors section of the edit page</p></figcaption></figure>

## What visitors see

The **Subprocessors** tab of the portal shows the number of subprocessors and a search field on the name. The list holds 10 subprocessors per page. Each row presents:

* the logo and the name of the subprocessor, followed by its description;
* the **Privacy policy** link, when the stakeholder has an address;
* the country of the stakeholder, or **Worldwide** when it has none.

No contact data is published. When the list is empty, the tab shows **No subprocessor to display**.

<figure><img src="../../../.gitbook/assets/trust-center-subprocessors-3.png" alt="Subprocessors tab of the public portal with the search, three subprocessors and their country" width="1034"><figcaption><p>The Subprocessors tab of the public portal</p></figcaption></figure>

## Keep the list up to date

The list follows the stakeholders repository:

* a deleted stakeholder disappears from every Trust Center;
* when you merge stakeholders, the kept stakeholder replaces the others in every Trust Center. If it was not listed, it takes the position and the description of the first merged stakeholder;
* the name, logo, country and privacy policy address of a stakeholder are those of its record: a change applies right away.

{% hint style="info" %}
Deleting or merging a stakeholder changes the published list without any other action from you. Review the **Subprocessors** section after cleaning up the repository.
{% endhint %}
