---
description: >-
  Manage notifications in Dastra: the in-app notification center, email
  notifications and the Notification permission of roles.
---

# Notifications

## Overview

Notifications in Dastra keep you informed of important activity on your processing activities, questionnaires, tasks and data subject requests.

There are **two types of notifications**, independent of each other:

1. **The notification panel**, opened by the notifications icon at the top right of the screen. It shows the recent activity of the workspace in the application.
2. **Email notifications**. Each user chooses the events they receive on the **Notifications center** page, and their role determines the modules for which these emails are sent.

{% hint style="warning" %}
Despite its name, the **Notifications center** page of your avatar menu does not configure the notification panel of the application. The events you turn on or off there only apply to emails.
{% endhint %}

## Notification panel in the application

The notification panel groups the alerts you see through the notifications icon at the top right of the screen. It has two tabs: **Notifications** and **Task assigned**.

* It is available to all users of the workspace.
* It cannot be customized: it is shared across the whole workspace.
* It depends neither on the **Notification** permission of roles nor on your email preferences.
* It contains general notifications about recent activity: creation, modification or deletion of items.
* The **Refresh** button reloads the list, **View more** opens the history page, and the **My activity** switch limits the list to your own actions.

<figure><img src="../../.gitbook/assets/settings-notifications-1.png" alt="The notification panel with the Notifications and Task assigned tabs"><figcaption><p>The notification panel</p></figcaption></figure>

{% hint style="info" %}
Example: "The processing activity Recruitment management has been modified".
{% endhint %}

## Email notifications

An activity email depends on two settings: the **Notification** permission of your role, set by an administrator, and your personal preferences, which you manage from your profile.

### How to customize your notifications

1. Click your **avatar** at the top right of Dastra.
2. Select **Notifications center**.
3. Turn events on or off according to your needs. Each change is saved immediately.

<figure><img src="../../.gitbook/assets/settings-notifications-2.png" alt="The avatar menu with the Notifications center entry"><figcaption><p>The "Notifications center" entry of the avatar menu</p></figcaption></figure>

The page has three blocks: **Push notifications** (desktop notifications, even when your browser is closed), **Marketing and advertising** (newsletter subscription and commercial communication) and **Notifications event subscription**, which groups the email events. The switch at the top of that last block turns all events on or off at once.

{% hint style="info" %}
Email notifications are ideal for being alerted to actions that need a quick response (questionnaires, requests, data breaches, etc.).
{% endhint %}

### Role and preferences

These two settings work at different levels:

* The **Notification** permission of the role is set per module. An administrator ticks it or not in **Organisation Configuration** > **Roles and permissions**. It turns the emails of that module on or off for all users who have that role.
* Your preferences are set per event. Each user turns each event on or off on the **Notifications center** page.

You receive an email only when both are on:

| **Notification** box of the module in your role | Event in your preferences | Result                                                                               |
| ----------------------------------------------- | ------------------------- | ------------------------------------------------------------------------------------ |
| Ticked                                          | On                        | You receive a compiled email, about one hour after the last activity on the module. |
| Ticked                                          | Off                       | No email for this event.                                                             |
| Not ticked                                      | On                        | No email for this module, even though the switch is on in your preferences.         |
| Not ticked                                      | Off                       | No email.                                                                            |

The two settings are not linked. Ticking the **Notification** box in a role turns on no event in users' preferences, and unticking it turns none off. The **Notifications center** page shows every switch, whatever your role: a switch that is on does not guarantee that an email is sent.

{% hint style="info" %}
Example: your role has the **Notification** box ticked for the Tasks module, but not for the Processing activities module. You receive the emails of the task events you turned on. You receive no email about processing activities, even if every event of the Processing activity category is on in your preferences.
{% endhint %}

[Automatic notifications](#automatic-notifications) are the exception: they are sent even if the event is turned off in your preferences.

### Notification categories

Email notifications are organized by **categories**, one per object type. Each category contains several events that you can turn on individually.

| Category                      | Events offered                                                                                                                  |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Processing activity           | Creation, modification, status change, publication, archiving, deletion, relationships, invitation, review                       |
| Request                       | Creation, modification, status change, new message, assignment, identity validation, suspension, anonymization                  |
| Data breach                   | Creation, modification, state change, archiving, invitation                                                                     |
| Task                          | Creation, modification, status change, mention, assignment, archiving, deletion                                                 |
| Comment                       | New message, new mention                                                                                                        |
| Cookie consent's widgets      | Widget creation                                                                                                                 |
| Responding to a questionnaire | Response refused, validated or finalized, invitation, annotations, action plan generated, response pending validation           |
| Questionnaire template        | Creation, modification, deletion                                                                                                |
| Trust Center                  | Creation, update                                                                                                                |
| Analytics reporting           | Monthly report subscription                                                                                                     |
| Generic relationships         | Creation, deletion of a relationship                                                                                            |
| Risk assessment               | Creation, modification, state change                                                                                            |
| Control point                 | Creation, modification, review                                                                                                  |
| Stakeholder                   | Import, creation, modification, status change, deletion, review                                                                 |
| Dataset                       | Import                                                                                                                          |
| Asset                         | Import, creation, modification, status change, deletion, review                                                                 |
| Category of data subjects     | Import, creation, modification, status change, deletion                                                                         |
| Datafield                     | Import, creation, modification, status change, deletion                                                                         |
| Security measure              | Import, creation, modification, status change, deletion                                                                         |
| Team                          | User added or removed, creation, modification, deletion                                                                         |
| Organizational unit           | Team added or removed, modification, deletion                                                                                   |
| Contract                      | Creation, modification, status change, deletion, review, electronic signature, assignment, expiration                           |
| AI system                     | Creation, update, stage change, deletion, review, invitation to complete                                                        |
| Compliance project            | Creation, archiving, status change                                                                                              |
| Compliance Audit              | Creation, archiving, finalization                                                                                               |
| Test campaign                 | Creation, finalization                                                                                                          |
| Custom report                 | Creation, modification, moved to recycle bin, restoration, permanent deletion                                                   |

For example, for processing activities you can choose whether to be notified of a modification, a status change or the removal of a relationship:

<figure><img src="../../.gitbook/assets/settings-notifications-3.png" alt="Events of the Processing activity category, each with its switch"><figcaption><p>The events of the Processing activity category</p></figcaption></figure>

For questionnaires, you can choose to receive an email when a response is rejected or validated, on an invitation to respond, or when an annotation is added:

<figure><img src="../../.gitbook/assets/settings-notifications-4.png" alt="Events of the Responding to a questionnaire category, each with its switch"><figcaption><p>The events of the Responding to a questionnaire category</p></figcaption></figure>

## Automatic notifications

Some notifications are **systemic**: Dastra sends them by email even if you turned off the matching event or category in your preferences. They concern actions addressed directly to you:

* Invitation to a **questionnaire**
* **Assignment** to a task or a request
* Invitation to complete the **record of processing activities**
* Immediate sending of a **scheduled invitation** (if the option is enabled)

Mentions (@name) in a comment or a task are not systemic. Like the other events of the Comment and Task categories, they follow the rule of the role and your preferences.

## Best practices

* Turn on emails for activities that need action from you (questionnaires, requests, data breaches).
* Check the notification panel regularly for an overview of the workspace.
* Check your "Notifications" folder in your mailbox if you think you no longer receive some messages.
* For a DPO: turn on all categories and check that their role has the **Notification** box ticked for the modules they follow.
* For a contributor: prioritize tasks, comments and questionnaires.

## FAQ

### I no longer receive my notifications. What should I do?

Check these points in order:

1. Your role: ask an administrator whether the **Notification** box is ticked for the module concerned in your role (**Organisation Configuration** > **Roles and permissions**). Without it, you receive no email for that module, even if the event is on in your preferences.
2. Your preferences: in **Notifications center**, from your avatar menu, check that the event is on.
3. Who performed the action: by default, you do not receive notifications for actions that you perform yourself.
4. The sending delay: the email is compiled and sent about one hour after the last activity on the module.
5. Your mailbox: make sure that Dastra emails are not redirected to your "Promotions" or "Spam" folder.

### Can I receive a monthly summary?

Yes, you can receive a monthly summary of your workspace activity. In **Notifications center**, turn on the **Preferences : mensual report subscription** event of the **Analytics reporting** category.

## See also

* [Set up your user profile](../../getting-started/setup/profile.md)
* [Manage roles and permissions](roles.md)
* [Monitor your questionnaires](../questionnaires/README.md)
