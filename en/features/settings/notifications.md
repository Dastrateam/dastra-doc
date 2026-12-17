---
description: >-
  Manage notifications in Dastra: the in-app notification center, email
  notifications and the Notification permission of roles.
---

# Notifications

## Overview

Notifications in Dastra keep you informed of important activity on your processing activities, questionnaires, tasks and data subject requests.

There are **two types of notifications**:

1. **The notification center**, opened by the bell icon at the top right of the screen. It shows activity notifications in the application.
2. **Email notifications**. You choose the events you receive on the **Notifications center** page of your avatar menu.

For the events of a module, the **Notification** permission of your role applies to both: without it, you receive these notifications neither in the bell nor by email. Only organization owners see all activity in the bell.

{% hint style="warning" %}
The **Notifications center** page of your avatar menu only configures emails. The events you turn on or off there do not change what the bell shows.
{% endhint %}

## Notification center (in the application)

The notification center groups activity notifications, which you see through the bell icon at the top right of the screen. It has two tabs: **Notifications** and **Task assigned**.

* It is available to all users of the workspace.
* Organization owners see all activity of the workspace in it.
* Other users see their own actions and the notifications they are recipients of, according to the rules described in [Role and preferences](#role-and-preferences).
* Your email preferences have no effect on its content.
* It contains notifications about recent activity: creation, modification or deletion of items.
* The **Refresh** button reloads the list, **View more** opens the history page, and the **My activity** switch limits the list to your own actions.

<figure><img src="../../.gitbook/assets/settings-notifications-1.png" alt="The notification center panel with the Notifications and Task assigned tabs"><figcaption><p>The notification center</p></figcaption></figure>

{% hint style="info" %}
Example: "The processing activity Recruitment management has been modified".
{% endhint %}

## Email notifications

Dastra sends activity emails based on two settings: the **Notification** permission of your role, set by an administrator, and your personal preferences, which you manage from your profile.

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

The two settings add up:

* The **Notification** permission of the role is set per module. An administrator ticks it or not in **Organisation Configuration** > **Roles and permissions**.
* Your preferences are set per event, on the **Notifications center** page.

| Event type                                                  | Condition to receive the email                                                          |
| ----------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Module event (creation, modification, state change, etc.)   | **Notification** box of the module ticked in your role, and event on in your preferences |
| Mention, comment, assignment to a task or a request         | Event on in your preferences, whatever your role                                        |

Without the **Notification** box, you receive no email about the events of the module, even if they are on in your preferences. These events do not appear in your bell either, unless you are an organization owner. For modules that have a scope, you also need access to the scope concerned. The **Notifications center** page still shows every switch, whatever your role.

Mentions, comments and assignments name their recipients directly: only your preferences count.

{% hint style="info" %}
Example: your role has the **Notification** box ticked for the Tasks module, but not for the Processing activities module. You receive the emails of the task events that are on in your preferences. You receive no email about the creation or modification of a processing activity, even if these events are on. If someone mentions you in a comment on a processing activity, you receive the email, provided the mention event is on.
{% endhint %}

Most emails are sent within the hour, as a summary. Every hour on the hour, Dastra groups the events pending for you into one email, without those you turned off. If all pending events are turned off, no email is sent. Some events, such as comments and mentions, are sent immediately, one email per event, according to your preferences.

[Automatic notifications](#automatic-notifications) are sent whatever your preferences.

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

Some notifications are **systemic**: Dastra sends them by email whatever your notification preferences.

**Your account**

* Invitation to join the organization
* Email address verification and email address change
* Password reset
* One-time sign-in code
* Welcome message when a trial account is created

**Questionnaires**

* Invitation to respond to a questionnaire
* Validation request, sent to the validators when a response is submitted (except for a questionnaire without validation), then sent again as a reminder to those who have not validated yet
* Questionnaire validated, sent to the participants if the person who validates chooses to send the notification

**Compliance**

* Test campaign: invitation, reminder and expiration
* Compliance audit: invitation, reminder and expiration

**Trust Center**

* Request to download a document, sent to the users designated on the Trust Center or, failing that, to the organization owners

**Emails sent by a user or a rule**

* Share link sent by email
* Email sent by the send email action of a workflow rule
* Message sent from the page of a processing activity, a data breach or an AI system to the people linked to it

**Alerts**

* Repeated errors of an integration (three errors in a row) and integration disabled, sent to the organization owners
* Webhook error, sent to the report address configured on the webhook
* Filerskeepers or ServiceNow synchronization result, sent to the users chosen in the integration
* Contract deadline, 7 days then 1 day before, sent to the users of the contract
* Data subject request: failure to deliver a message to the requester, sent to the operator, and request sent to the owners of the assets concerned by the request
* End of subscription, sent to the organization owners

Other emails follow your preferences, including mentions, comments, assignments, new messages from a requester, the expiration alert of a contract or a data breach on the deadline day, and the monthly report.

## Best practices

* Turn on emails for activities that need action from you (questionnaires, requests, data breaches).
* Check the notification center regularly to follow the activity that concerns you.
* Check your "Notifications" folder in your mailbox if you think you no longer receive some messages.
* For a DPO: turn on all categories and check that their role has the **Notification** box ticked for the modules they follow.
* For a contributor: prioritize tasks, comments and questionnaires.

## FAQ

### I no longer receive my notifications. What should I do?

Check these points in order:

1. Your preferences: in **Notifications center**, from your avatar menu, check that the event is on.
2. Your role: for module events (creation, modification, state change, etc.), ask an administrator whether the **Notification** box of that module is ticked in your role (**Organisation Configuration** > **Roles and permissions**). Without it, you receive neither the email nor the notification in the bell.
3. The sending delay: most emails are grouped in a summary sent every hour on the hour.
4. Who performed the action: by default, you do not receive notifications for actions that you perform yourself.
5. Your mailbox: make sure that Dastra emails are not redirected to your "Promotions" or "Spam" folder.

### Can I receive a monthly summary?

Yes, you can receive a monthly summary of your workspace activity. In **Notifications center**, turn on the **Preferences : mensual report subscription** event of the **Analytics reporting** category.

## See also

* [Set up your user profile](../../getting-started/setup/profile.md)
* [Manage roles and permissions](roles.md)
* [Monitor your questionnaires](../questionnaires/README.md)
