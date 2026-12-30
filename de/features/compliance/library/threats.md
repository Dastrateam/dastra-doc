---
description: >-
  Dokumentieren Sie die Bedrohungen, die ein Risiko auslösen können,
  verknüpfen Sie sie mit Risiken und führen Sie die Duplikate der Bibliothek
  zusammen.
---

# Bedrohungen

In Dastra ist eine Bedrohung der Auslöser eines Risikos: Sie beschreibt, wie oder warum ein Risiko eintreten kann. Eine Bedrohung trägt keine numerische Bewertung und ist nicht direkt mit Kontrollen verknüpft.

## Bedrohungen, Risiken und Kontrollen

Das Modell von Dastra folgt einer Kausalkette: Eine Bedrohung kann ein Risiko auslösen, Kontrollen begrenzen das Eintreten oder die Folgen des Risikos, und Tests überprüfen die Wirksamkeit der Kontrollen.

| Bedrohung | Risiko | Kontrollen | Tests |
| --- | --- | --- | --- |
| Fehlende Überwachung der KI-Protokolle | Informationsabfluss über KI-Anfragen | Protokollierung, Überwachung, Sensibilisierung | Prüfung der Protokolle, regelmäßige Audits |

## Liste der Bedrohungen

**Compliance** > **Bibliothek** > **Bedrohungen** bündelt die identifizierten Bedrohungen. Die Tabelle zeigt ihren Namen, ihre Referenz und ihr Erstellungsdatum; die Spalte der verknüpften Risiken lässt sich mit der Spaltenauswahl hinzufügen. Die Filter sind **Anforderungen** und **Framework**. Die Wiederverwendung bestehender Bedrohungen hält die Terminologie von einem Risiko zum anderen einheitlich.

<figure><img src="../../../.gitbook/assets/compliance-threats-1.png" alt="Bedrohungsbibliothek mit der Liste der Bedrohungen"><figcaption></figcaption></figure>

* **Eine Bedrohung schaffen** legt eine Bedrohung an. Ihr Pfeil bietet **Importieren** (siehe [Daten importieren](../../general/import.md)).
* Wählen Sie Zeilen aus, um die Sammelaktionen anzuzeigen, darunter **Felder bearbeiten**, **Exportieren** und **Zusammenführen**.

## Eine Bedrohung erstellen und bearbeiten

{% columns %}
{% column %}
Klicken Sie auf **Eine Bedrohung schaffen** und füllen Sie aus:

* den **Namen der Bedrohung** (höchstens 160 Zeichen);
* die **Referenz** (Pflichtfeld, höchstens 50 Zeichen);
* die **Beschreibung**, optional, die der Bedrohung Kontext gibt.

Um eine Bedrohung zu bearbeiten, klicken Sie auf ihre Zeile: Das Blatt öffnet sich, in dem der Name mit **Name** beschriftet ist.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-threats-2.png" alt="Blatt einer Bedrohung mit der Schaltfläche Verbundene Risiken, dem Namen, der Referenz und der Beschreibung"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Bedrohungen mit Risiken verknüpfen

Die Verknüpfung zwischen einer Bedrohung und einem Risiko ist optional: Eine Bedrohung kann zu mehreren Risiken beitragen, und ein Risiko kann mehrere Bedrohungen haben. Sie verwalten sie an der Bedrohung oder am Risiko (siehe [Risiken](risks.md)).

{% columns %}
{% column %}
1. Öffnen Sie das Blatt der Bedrohung und klicken Sie auf **Verbundene Risiken (n)**. Ein Panel listet die bereits verknüpften Risiken auf.
2. Klicken Sie auf **Risiken zuordnen**, wählen Sie die Risiken aus und bestätigen Sie dann.
3. Um eine Verknüpfung zu entfernen, klicken Sie auf das Symbol der Zeile (Tooltip **Bitte entfernen Sie den Link.**) und bestätigen Sie. Nur die Verknüpfung wird gelöscht.

Die Schaltfläche **Verbundene Risiken** gibt es in der Bibliothek, im Tab **Bedrohungen** eines Frameworks und im Tab **Bedrohungen** eines Projekts. Im Lesemodus sind die Schaltfläche **Risiken zuordnen** und das Symbol zum Entfernen ausgeblendet.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-threats-3.png" alt="Panel Verbundene Risiken einer Bedrohung mit der Schaltfläche Risiken zuordnen"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Bedrohungen zusammenführen

Die Bedrohungsbibliothek wird wie die Risikobibliothek zusammengeführt. Das Zusammenführen gibt es nur in der Bibliothek: Das Menü **⋯** des Blatts wird in einem Projekt nicht angeboten.

1. Wählen Sie 2 bis 29 Bedrohungen aus und klicken Sie dann in den Sammelaktionen auf **Zusammenführen**. Die Aktion erscheint nur, wenn weniger als 30 Zeilen ausgewählt sind. Verwenden Sie im Blatt einer Bedrohung **⋯** > **Zusammenführen**.
2. Wählen Sie im **Tool zum Zusammenführen von Daten** die **Referenzversion** und die Felder, die übernommen werden.

Es funktioniert wie bei Kontrollen (siehe [Kontrollen](controls.md)). Die Zusammenführung ist unumkehrbar. **⋯** > **Löschen** löscht die Bedrohung.
