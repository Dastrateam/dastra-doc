---
description: >-
  Save redaction rules shared by the workspace to apply the same instructions
  to every document redacted with AI.
---

# AI redaction rules

A redaction rule saves instructions you would otherwise retype for every document. Rules belong to the workspace: all its users who can run AI auto-redaction see and apply them, so every document is redacted with the same instructions. They only apply to AI auto-redaction, not to areas drawn by hand. You use them from the panel described in [Document redaction](redaction.md).

A rule has:

* a **Name**, up to 100 characters, unique in the workspace regardless of case;
* a **Custom instruction**, up to 600 characters;
* **Additional phrases to redact**, up to 20;
* the **Apply by default** setting, reserved for users who have the **Advanced configuration** permission.

A rule holds at least an instruction or a phrase. A workspace holds at most 50 rules.

## Choose the rules of a redaction

The **Redaction rules** section of the panel lists the rules retained for the next analysis, with the **default** badge on the ones applied by default.

* Each time you open a document, the rules marked **Apply by default** are retained. You can remove one for the open document: it comes back the next time you open a document.
* To add a rule, click **Add rules** (plus icon), then choose the rule in the list, which shows its creator. The button is inactive when every rule is already retained.
* Click the name of a retained rule to see its instruction, its phrases and its creator.
* **Remove the rule** (cross) takes the rule out of this redaction without deleting it.
* The rules you add are remembered for you, in this browser and for this workspace: they are retained again, in addition to the default rules, when you open the following documents. A rule you create from the panel is remembered too. Removing a rule you had added forgets it.
* **Reset** retains only the default rules, including the ones you had removed, forgets the remembered rules, and empties the **Custom instruction** and **Additional phrases to redact** fields. It changes neither the **Exclude the data subject's own information from redaction** box nor the areas on the document.

Without a retained rule, the analysis relies on the instructions of the document only. If the workspace has no rule yet, the section says so: create one to get started.

## Create a rule from the panel

1. Enter the instructions in **Custom instruction** and **Additional phrases to redact**, run the analysis, and adjust them until the result suits you.
2. Click **Save the rule**. The button stays inactive while both fields are empty, and when the workspace already holds 50 rules.
3. In the **New redaction rule** window, prefilled with your instructions, enter the rule **Name**. Correct the instruction and the phrases if needed. If you have the **Advanced configuration** permission, select **Apply by default** so the rule is retained for every user at each redaction.
4. Click **Save changes**.

The notification "The rule has been created." appears. The rule is retained for the current redaction and remembered for your next documents, the two panel fields are emptied, and the areas already drawn do not change. If the name is already taken, or if the instruction and the phrases are both empty, the window stays open and shows the error under the field concerned.

<figure><img src="../../.gitbook/assets/requests-redaction-3.png" alt="The New redaction rule window with the name, the instruction, the phrases and the Apply by default box" width="500"><figcaption><p>The window to create a rule</p></figcaption></figure>

## Edit or delete a rule

In the panel, click **Edit the rule** (pencil) to the right of a retained rule. The **Edit the rule** window shows the creator of the rule. A change applies to the next redactions of every user of the workspace.

To delete the rule, click **Delete the rule** at the bottom of this window, then confirm. The rule is no longer offered in future redactions; files already redacted stay unchanged.

Your rights depend on your role:

| | User allowed to run AI redaction | Same user who also has the **Advanced configuration** permission |
| --- | --- | --- |
| See and apply every rule | Yes | Yes |
| Create a rule | Yes | Yes |
| Edit or delete a rule | Their own rules | Every rule |
| Select **Apply by default** | No, the box does not appear | Yes |

Organization owners have these rights in every workspace. A button for an action you are not allowed to do is not displayed.

## Manage the library in the settings

Users who have the **Advanced configuration** permission find all the rules in the workspace settings: **Process** section, **Requests**, **AI redaction rules** section. The section only appears if your plan includes file redaction and AI auto-redaction. In the panel, the help icon of the **Redaction rules** section offers, if you have this permission, the **Manage redaction rules** link, which opens this section in a new tab.

At the top of the section, the number of rules is shown with the limit, for example "3 rules out of 50", next to the **Add a rule** button. Each row shows:

* the name of the rule, with the **Apply by default** badge when it applies;
* the preview of the instruction, or **No instruction**;
* the creator, with the **Created by** label;
* the number of phrases;
* the **Edit** and **Delete** buttons.

Rules are sorted by name. When no rule exists, the **Create a first rule** button opens the creation window. At 50 rules, the creation buttons are inactive: delete a rule to add a new one.

<figure><img src="../../.gitbook/assets/requests-redaction-4.png" alt="The AI redaction rules section of the Requests settings, with the list of rules, their badges and their buttons" width="485"><figcaption><p>The rule library in the Requests settings</p></figcaption></figure>

## What the AI takes into account

* The phrases of every retained rule and those of the document are searched in the text, and each occurrence found becomes a proposed area. A phrase found in several rules, or in a rule and in the document fields, is searched only once, whatever its case: it does not produce duplicate areas.
* The instructions of the retained rules, then the one of the document, are sent to the AI together. The character and phrase limits apply to each rule and to the document fields separately, not to their total.
* A modified rule applies from the next analysis, for every user.
* The audit log records the creation, change and deletion of a rule with its name, never its instruction or its phrases, which may contain personal data. They remain visible to the users allowed to run AI redaction.
