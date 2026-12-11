---
description: >-
  Choose how auditors score the requirements of a framework, set the thresholds
  to reach and flag the key measures.
---

# Scoring method

Each version of a framework carries a scoring method. It sets what the auditor enters for each requirement during an audit, and how Dastra calculates the score, the non-conformities and whether the target is reached. The default method remains compliance statuses: existing frameworks are not changed.

This setting is meant for library managers. It depends on your plan, like creating a framework from scratch. It also requires write access to the compliance library; without it, the card is read-only.

## Choose the method

1. Open **Compliance** > **Library** > **Frameworks**, then open the framework.
2. Open the **Detail** tab. The **Scoring method** card sits between **General information** and **Version information**.
3. Under **Method**, click the method you want.
4. For a scored method, fill in the thresholds (see below), then click **Save changes**. The button is only active after a change.

The card stays editable on a published version: it does not depend on the framework's edit mode.

<figure><img src="../../../../.gitbook/assets/compliance-scoring-1.png" alt="Scoring method card of a framework with the four methods, the CyFun presets and the three thresholds"><figcaption><p>The Scoring method card, in the Detail tab of a framework</p></figcaption></figure>

### The four methods

| Method | What the auditor enters | Scale |
| --- | --- | --- |
| **Compliance statuses** (default) | One status per requirement: compliant, partially compliant, not compliant or not applicable. | None, no threshold |
| **CyberFundamentals (CyFun)** | Two scores from 1 to 5 per requirement, the maturity of the documentation and of the implementation. The score of the requirement is their average, rounded to the nearest 0.5. | 1 to 5 |
| **Maturity level** | One maturity level from 0 (None) to 5 (Optimized) per requirement. | 0 to 5 |
| **Coverage rate** | One coverage rate from 0 to 100% per requirement. | 0 to 100 |

With the three scored methods, the score of an audit is the average of the scores of the scored requirements. Requirements marked not applicable are not counted.

{% hint style="info" %}
Changing the method clears the thresholds you entered: they are set on the scale of the method you choose.
{% endhint %}

## Set the thresholds

Scored methods add three thresholds, all optional. Under the fields, the **Scale of the method** line reminds you of the accepted values, for example "1 to 5" for CyFun. A value outside the scale is refused. The fields use steps of 0.1 for CyFun and maturity level (2.5 for example), and steps of 1 for coverage rate.

| Threshold | Effect in an audit |
| --- | --- |
| **Target score** | The average score the audit must reach. A requirement scored below this score is a non-conformity. |
| **Key measure minimum** | The score each key measure must reach. Below it, the key measure is a major non-conformity. When left empty, the target score applies to key measures. |
| **Category minimum** | The average score each category must reach. A category is the chapter directly above the requirements. Leave it empty if it does not apply. |

Without any threshold, no requirement is treated as non-conforming on the basis of its score.

### CyFun presets

With the CyFun method, the **Basic**, **Important** and **Essential** buttons under **CCB thresholds for the assurance level** fill in the three thresholds in one click. They are the thresholds of the CyberFundamentals conformity assessment scheme of the CCB (Centre for Cybersecurity Belgium). The button of the level whose values match your thresholds is highlighted.

| Preset | Target score | Key measure minimum | Category minimum |
| --- | --- | --- | --- |
| **Basic** | 2.5 | 2.5 | empty |
| **Important** | 3 | 3 | empty |
| **Essential** | 3.5 | 3 | 3 |

You can then adjust the values by hand.

## Key measures

A key measure is a requirement that the framework considers decisive. A non-compliant key measure is a major non-conformity, whereas any other non-compliant requirement is a minor non-conformity. The notion applies to every method.

To flag a requirement as a key measure, edit it in the framework editor and turn on **Key measure** (see [Create a custom framework](custom.md)). Like the method, this setting depends on your plan. A **Key** badge then appears on the requirement in the tree. Only a draft version can be edited. A framework imported from a template or from a JSON or Excel file arrives with its key measures already flagged.

## Target reached or not

When a **Target score** is set, the audit displays **Target n reached** or **Target n not reached**. The target is reached only if all of these conditions are met:

* all applicable requirements are scored;
* the average score reaches the target score;
* no key measure is below its minimum;
* no category is below its minimum.

When the target is not reached, the audit gives the causes: **Some applicable requirements are not scored yet**, **Average score below the target**, **Key measures below their minimum** or **Categories below their minimum**. Entering scores and reading the results are described in [Audits](../../projects/audits.md).

## Locking and recalculation

### Method locked after an audit

The method is locked as soon as an audit exists on the framework version, including an archived audit: the scores already entered would mean nothing with another method. Dastra then refuses the change with the message "The scoring method cannot change once the framework has been audited. Create a new version of the framework instead."

### Thresholds always editable

Thresholds remain editable, even on a published and audited version. Changing a threshold, or flagging or unflagging a key measure, recalculates the audits that are not archived: their scores, non-conformities and target status are updated.

### New version

A new version keeps the method and the thresholds of the version it comes from. A version created with **Create a new version** also keeps its key measures. A version imported or taken from the source takes the key measures of the file or of the source. It has no audit yet, so its method can be changed. See [Framework versions](versions.md).

## Template or imported file

A framework created from a Dastra template or imported from a file arrives with its method, thresholds and key measures. The **Detail** tab of the template shows them read-only before creation (see [Dastra import and templates](import.md)). A JSON or Excel file exported from Dastra carries the method, the thresholds and the key measures.

### Re-import an Excel file

Import the file with the same interface language as the export, or tick the native columns on both sides (see [Dastra import and templates](import.md)). Otherwise the columns are not recognized and the import is refused. In the same language, a method label that is changed or mistyped is replaced without warning by **Compliance statuses**: keep the exported label.

### Import a new version

With **Import a new version** (Excel or JSON) or an update from the source, the method and the thresholds of the file or template are ignored: the version keeps those of the previous version. The key measures of the file are applied. A file without the **Key measure** column removes the key measures of the requirements it contains.
