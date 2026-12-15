---
description: >-
  Redact documents attached to a data subject request directly inside Dastra,
  with or without AI assistance.
---

# Document redaction

When you process a data subject request, you often have to send documents to the requester: a copy of an ID, a contract, an account history, a customer file. These documents almost always contain confidential information that must not be disclosed: data about third parties, internal contract terms, named references.

Dastra includes a redaction tool inside the request. The interface calls it **File redaction**.

***

## Open the redaction tool

The tool opens from the attachments of the request. It accepts PDF, PNG and JPEG files and depends on your plan: the button does not appear if redaction is not included.

1. In the **Requests** menu, open **Record of requests**, then open the request to process.
2. In the **Request processing** section, open the **Attachments** tab. Upload the document if needed.
3. On the file row, click the **Data redaction** icon. You can also open the file preview and click **Data redaction**.

The **File redaction** editor opens on the document.

<figure><img src="../../.gitbook/assets/dsr-request-processing-attachments.png" alt="The Attachments tab of a request, with the preview, redaction, download and delete icons on the file row"><figcaption><p>The request attachments, with the redaction icon on each compatible file</p></figcaption></figure>

***

## Redact manually

Draw the areas to hide on each page with the mouse. The editor shows the number of redactions and offers these actions:

* **Remove redaction** deletes one area.
* **Undo last redaction** goes back by one area.
* **Clear page redactions** and **Clear all redactions** start again from a clean page.
* The zoom and page buttons make long documents easier to read.

<figure><img src="../../.gitbook/assets/caviardage-manuel.gif" alt="Manually selecting the areas to hide on a document"><figcaption><p>Draw the areas to redact directly on the document</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/requests-redaction-1.png" alt="The File redaction editor with the document, redacted areas in black and the toolbar"><figcaption><p>The File redaction editor</p></figcaption></figure>

***

## Switch between documents

When the request holds several PDF, PNG or JPEG files, the editor shows the **Previous document** and **Next document** buttons (arrows) and the **Document to redact** list at the left of the toolbar. The list numbers the documents and lets you search them by name. These controls do not appear when the request holds a single file to redact, and they are inactive while a document loads, while the AI analyzes it and while the file is saved.

If the open document has unsaved redactions, Dastra asks you to confirm with the message "Your redactions on this document have not been saved and will be lost. Open the other document anyway?". Each document opens without redactions, with an **Auto-redact with AI** panel back to its starting state.

<figure><img src="../../.gitbook/assets/requests-redaction-5.png" alt="The editor toolbar with the Previous document and Next document buttons and the Document to redact list open, numbering three documents" width="500"><figcaption><p>The controls to switch document</p></figcaption></figure>

***

## Redact with AI

In the editor, click **Auto-redact with AI** to open the **Auto-redact with AI** panel, to the right of the document. The AI analyzes the document, finds third-party personal data (names, addresses, contact details, identification numbers) and places redaction areas. No data is kept beyond the session. The text of the document, extracted by optical character recognition (OCR), is sent to the AI model in blocks: it contains personal data by nature. Dastra does not log this text or the detected values, and the proposed areas are not saved before you validate them. See [What data is transmitted to the model](../general/ai-assistant/how-it-works.md#what-data-is-transmitted-to-the-model) for details.

{% hint style="warning" %}
**Bleu offer.** Optical character recognition and text analysis are performed by Mistral AI, not by Azure.
{% endhint %}

The panel stays open next to the document: you can change page, zoom, and draw or remove areas while you adjust the analysis. From top to bottom, it offers:

* **Exclude the data subject's own information from redaction**: selected by default, so the requester's own data stays readable.
* **Redaction rules**: the rules retained for this analysis. See [AI redaction rules](redaction-rules.md).
* **For this redaction only**, with the two fields specific to the document:
  * **Custom instruction**: an additional instruction, for example also redact all company names.
  * **Additional phrases to redact**: up to 20 phrases to hide wherever they appear. Type a phrase, then press Enter.
* **Save the rule**, under these two fields, which turns them into a reusable rule.

Then click **Auto-redact with AI** at the bottom of the panel. The panel stays open during the analysis, and its fields are inactive until it ends. A notification gives the number of proposed areas, for example "3 redaction zones proposed. Review them before saving." If the AI finds no more third-party data, it says so too. The **Auto-redact with AI** button only appears if AI redaction is included in your plan.

<figure><img src="../../.gitbook/assets/requests-redaction-2.png" alt="The File redaction editor with the Auto-redact with AI panel open to the right of the document: retained redaction rules, and the custom instruction and phrase for this redaction only"><figcaption><p>The Auto-redact with AI panel, next to the document</p></figcaption></figure>

The proposed areas are added to the ones already on the document: remove the ones detected by mistake and add the ones the AI missed. To adjust an instruction, edit the panel and click **Auto-redact with AI** again: the new areas are added to the previous ones. To start again from a blank document before a new attempt, click **Clear all redactions** first.

Close the panel with **Close the panel** (cross), or by clicking **Auto-redact with AI** again in the toolbar. While the editor stays open on this document, the panel keeps its settings. Each time a document is opened, the same one included after you close the editor, the panel returns to its starting state: default and remembered rules, empty fields.

<figure><img src="../../.gitbook/assets/caviardage-analyse-ia.gif" alt="AI analysis of a document and automatic detection of the areas containing third-party identifiers"><figcaption><p>The AI analyzes the document and places the redaction areas for you to review</p></figcaption></figure>

{% hint style="warning" %}
The AI result is a starting proposal, not a final decision. A qualified person must review and validate every area before the document is sent.
{% endhint %}

***

## AI redaction rules

To avoid retyping the same instructions for every document, save them as redaction rules, shared by all the users of the workspace. The retained rules appear in the **Redaction rules** section of the panel. Creating them, their rights and their management in the settings are described in [AI redaction rules](redaction-rules.md).

***

## Save the redacted file

When the review is done, click **Save redacted file**. The button stays inactive until at least one area is drawn. The **Delete original file** switch, on by default, decides what happens to the original:

* On: the redacted file permanently replaces the original, which is deleted.
* Off: the redacted file is added as a new attachment, named with the suffix `-redacted`, and the original is kept.

Dastra asks you to confirm before saving. Pages are flattened into images: the hidden text no longer exists in the resulting file and cannot be extracted. A redacted file shows the **File data redacted** indicator, with the number of redacted areas.

The redacted file cannot exceed 50 MB. Beyond that, Dastra saves nothing and shows "The redacted file would exceed 50 MB and cannot be saved. Split the document into smaller files before redacting it." To split a large PDF, see [Attachments](process.md#attachments).

{% hint style="info" %}
A plain opaque rectangle over an unflattened PDF can be bypassed and is not a compliant redaction. Flattening to an image is the method recommended by data protection authorities.
{% endhint %}

***

## Best practices

* Review the redacted document before sending it to check that no confidential information is visible.
* Turn off **Delete original file** to keep the original in the request, for example for your compliance record, unless your internal policy requires deleting it.
* For long or complex documents (multi-page contracts, account statements), combine AI detection with a page-by-page manual review.
