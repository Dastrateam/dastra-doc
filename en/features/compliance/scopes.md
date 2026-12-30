---
description: >-
  A scope groups organizational units to define the field of application of a
  compliance project. Create and reuse them.
---

# Scopes

A scope groups organizational units to indicate which part of the organization a compliance project applies to. It determines where compliance applies, not what applies: it does not change the frameworks.

A scope is defined from the organizational units of the workspace. It can represent the entire company (for example _Global_), a division or a department (_IT_, _HR_), a site, a subsidiary or an activity. Units can be selected one by one or in groups, respecting their hierarchy.

## Where the scope is used

* Every compliance project has a scope, which is required. You choose it when you create the project, where the selector also offers **Create a scope**, and you can change it afterwards in the project settings.
* The compliance dashboard can be filtered by **Scopes** and shows the **Compliance by Scope** widget (see [Compliance](README.md#statistics)).
* Audits show the scope of the project.

A single scope can serve several projects: you can thus apply the same framework to several parts of the organization and compare their results.

## List of scopes

**Compliance** > **Scopes** shows the scopes of the workspace in a table, with in particular their name, their organizational units, their creator and their creation date. Click a row to open the scope. The row menu offers **Edit** and **Delete**.

## Create a scope

{% columns %}
{% column %}
1. In **Compliance** > **Scopes**, click **Create a scope**. A panel opens on the right.
2. Fill in the **Name** of the scope (required), for example _Global_ or _IT & Security_.
3. If you wish, add a **Description**.
4. Select the **Organizational Units linked to the scope**. A scope must contain at least one unit. The selector offers **Select all entities** and **Clear**.
5. Save.

For a scope already in use, the panel also lists the **Linked projects**: click a project to open it.
{% endcolumn %}

{% column %}
<figure><img src="../../.gitbook/assets/compliance-scopes-1.png" alt="Scope creation panel with the name, the description and the organizational units"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

Example of a scope for the whole company:

| Field | Value |
| --- | --- |
| Name | Global |
| Description | The entire company |
| Organizational units | Global, HR, IT, Factory, Sub / Service |

## Best practices

* Create a global scope for cross-cutting initiatives and narrower scopes for targeted projects.
* Reuse scopes across projects to keep results comparable.
* Give scopes explicit names that business teams recognize.
