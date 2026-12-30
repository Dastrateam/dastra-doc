---
description: >-
  Erstellen und dokumentieren Sie die Kontrollen der Bibliothek, verknüpfen Sie
  sie mit Anforderungen, Tests und Risiken und führen Sie Duplikate zusammen.
---

# Kontrollen

Eine Kontrolle übersetzt eine Anforderung in eine konkrete Maßnahme, die Sie im Zeitverlauf überprüfen und auditieren können. Sie kann mehrere Anforderungen abdecken, von mehreren Frameworks gemeinsam genutzt und mit Tests und Risiken verknüpft werden. Kontrollen in der Bibliothek haben keinen Status: Der Status einer Kontrolle (zum Beispiel **Nicht umgesetzt**) existiert nur in einem Projekt.

## Wo Sie Kontrollen finden

{% tabs %}
{% tab title="Im Framework" %}
Im Tab **Kontrollen** der Seite eines Frameworks sehen Sie die Kontrollen, die den Anforderungen des Frameworks zugeordnet sind, ihre Art der Abhilfe und die Anforderungen, die sie abdecken. Diese Ansicht hilft Ihnen, die Abdeckung des Frameworks zu verstehen.

Die Spalten für zugehörige Tests und Risiken werden standardmäßig nicht angezeigt: Fügen Sie sie mit der Spaltenauswahl hinzu.

<figure><img src="../../../.gitbook/assets/compliance-controls-1.png" alt="Tab Kontrollen eines Frameworks mit der Liste der Kontrollen und ihrer Art der Abhilfe"><figcaption></figcaption></figure>
{% endtab %}

{% tab title="In der Bibliothek" %}
**Compliance** > **Bibliothek** > **Kontrollen** listet alle Kontrollen der Organisation auf, über alle Frameworks hinweg. Die Kacheln oben zählen die Kontrollen: **Gesamt**, **Waisen**, **Mit Tests**, **Mit Risiken** und die Anzahl der **Verbände**. Die Filter sind **Tags**, **Waisen**, **Anforderungen** und **Framework**.

* **Eine Kontrolle erstellen** legt eine Kontrolle an. Ihr Pfeil bietet **Importieren** (siehe [Daten importieren](../../general/import.md)).
* Wählen Sie Zeilen aus, um die Sammelaktionen anzuzeigen: **Felder bearbeiten**, **Exportieren**, **Zusammenführen** und **Löschen**. Das Menü einer Zeile bietet ebenfalls den Export.

<figure><img src="../../../.gitbook/assets/compliance-controls-2.png" alt="Kontrollbibliothek mit den Kacheln, den Filtern und der Liste aller Kontrollen"><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}

## Eine Kontrolle erstellen

1. Klicken Sie in der Kontrollbibliothek auf **Eine Kontrolle erstellen**.
2. Füllen Sie die **Bezeichnung der Kontrollmaßnahme** aus. Dastra füllt die **Referenz** mit einem Vorschlag aus, den Sie ändern können.
3. Bestätigen Sie: Das Blatt **Die Kontrolle bearbeiten** öffnet sich, damit Sie die Kontrolle vervollständigen. Die Vorschlagsschaltfläche rechts neben der **Referenz** schlägt dort einen anderen Wert vor.

Die Referenz ist die eindeutige Kennung der Kontrolle in der Bibliothek. Dastra schlägt sie anhand des Kontexts der Kontrolle und der Namenskonventionen vor; Sie können sie ändern.

<figure><img src="../../../.gitbook/assets/compliance-controls-4.png" alt="Fenster zum Erstellen einer Kontrolle mit der vorgeschlagenen Referenz" width="700"><figcaption></figcaption></figure>

## Blatt der Kontrolle

{% columns %}
{% column %}
Das Blatt **Die Kontrolle bearbeiten** enthält diese Felder:

* **Bezeichnung der Kontrollmaßnahme** (Pflichtfeld): die umgesetzte Handlung oder Maßnahme;
* **Referenz** (Pflichtfeld);
* **Beschreibung** (optional);
* **Art der Abhilfe** (Pflichtfeld): **Präventiv**, wenn die Kontrolle verhindern soll, dass ein Risiko eintritt (Schulung, Zugriffsregeln, Freigabe vor der Produktivsetzung), **Minderung**, wenn sie die Auswirkung oder die Wahrscheinlichkeit eines bestehenden Risikos verringern soll (Überwachung, Erkennung, Minderungsplan);
* **Tags**, um Kontrollen zu kategorisieren, zu suchen und zu filtern.

Drei einklappbare Abschnitte folgen: **Verwandte Anforderungen (n)**, **Zugehörige Tests (n)** und **Zugehörige Risiken (n)**.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-controls-3.png" alt="Blatt einer Kontrolle mit den Feldern und den Abschnitten für verknüpfte Anforderungen, Tests und Risiken"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Anforderungen verknüpfen

Klicken Sie unter **Verwandte Anforderungen (n)** auf **Anforderungen verknüpfen**. Eine Kontrolle kann mehrere Anforderungen eines einzelnen Frameworks und Anforderungen verschiedener Frameworks beantworten. Das Fenster zeigt jeweils ein Framework mit einer nach Framework gruppierten Zusammenfassung der ausgewählten Anforderungen. Im Blatt der Kontrolle gruppiert der Abschnitt **Verwandte Anforderungen (n)** die Anforderungen nach Framework, mit der Versionsnummer neben dem Namen (zum Beispiel _Version 2_). So verknüpfen Sie eine interne Kontrolle mit einem regulatorischen Framework und bauen Brücken zwischen Frameworks.

<figure><img src="../../../.gitbook/assets/compliance-controls-6.png" alt="Fenster zum Verknüpfen einer Kontrolle mit Anforderungen, mit einem Framework pro Ansicht und der Zusammenfassung nach Framework"><figcaption></figcaption></figure>

### Tests verknüpfen

[Tests](tests.md) überprüfen das Bestehen, die Anwendung und die Wirksamkeit einer Kontrolle. Unter **Zugehörige Tests (n)** werden zwei Schaltflächen angeboten: **Tests verknüpfen**, um bestehende Tests zu verknüpfen, und **Test erstellen**, um einen Test anzulegen.

{% columns %}
{% column %}
So nutzen Sie die Hilfe der KI:

1. Klicken Sie auf **Tests verknüpfen**.
2. Wählen Sie **Auswahl oder Generierung von Tests mittels KI**.
3. Sehen Sie sich die **Bestehende Tests** der Bibliothek an, dann die **Neue Tests**, die der Assistent zur Erstellung vorschlägt.
4. Wählen Sie die gewünschten aus und bestätigen Sie.

Die Option setzt das KI-Abonnement für das Modul Compliance und Schreibzugriff auf die Bibliothek voraus. Jeder Aufruf verbraucht 1 KI-Guthaben.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-controls-5.png" alt="Fenster Auswahl oder Generierung von Tests mittels KI mit den bestehenden und den neuen Tests"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Risiken verknüpfen

Klicken Sie unter **Zugehörige Risiken (n)** auf **Risiken zuordnen**, um bestehende [Risiken](risks.md) zu verknüpfen, oder auf **Ein Risiko erstellen**, um aus dem Blatt eines anzulegen. Die Verknüpfung zeigt, welche Risiken eine Kontrolle abdeckt, und ermöglicht es, ihre Wirkung auf das Restrisiko zu bewerten.

## Kontrollen zusammenführen

Mit der Zeit kann die Bibliothek redundante Kontrollen aus verschiedenen Frameworks enthalten. Führen Sie sie zu einer einzigen Referenzkontrolle zusammen.

Der Abgleich erfolgt vollständig manuell: Dastra erkennt keine Duplikate, Sie wählen also selbst die Kontrollen aus, die zusammengeführt werden.

1. Wählen Sie in der Bibliothek oder in einem Projekt 2 bis 29 Kontrollen aus. Die Sammelaktion **Zusammenführen** erscheint nur, wenn weniger als 30 Zeilen ausgewählt sind.
2. Klicken Sie auf **Zusammenführen**. Sie können auch eine Kontrolle öffnen und **⋯** > **Zusammenführen** wählen: Ein Schritt lässt Sie dann die anderen Kontrollen auswählen.
3. Wählen Sie im **Tool zum Zusammenführen von Daten** die beizubehaltende Kontrolle mit dem Optionsfeld ihrer Spalte: Sie trägt die Bezeichnung **Referenzversion**.
4. Markieren Sie in den anderen Spalten, die mit **Auswahl behalten** beschriftet sind, die Felder, die in die Referenzversion übernommen werden. **Alle auswählen** markiert die gesamte Spalte.
5. Bestätigen Sie. Die anderen Kontrollen werden gelöscht, und die Projektkontrollen, die aus den gelöschten Kontrollen stammen, werden der beibehaltenen Kontrolle zugeordnet.

Bei einer Bibliothekskontrolle übernimmt die Zusammenführung die markierten Tags, Risiken, Tests und Anforderungen. Bei einer Projektkontrolle übernimmt sie die Anforderungen, Tests, Risiken, Tags und den Inhaber.

<figure><img src="../../../.gitbook/assets/compliance-controls-7.png" alt="Auswahl mehrerer Kontrollen und Menü der Sammelaktionen mit der Option Zusammenführen"><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/compliance-controls-8.png" alt="Vergleichstabelle der Kontrollen nebeneinander mit der Auswahl der beizubehaltenden Werte"><figcaption><p>Das Tool zum Zusammenführen zeigt die Kontrollen nebeneinander, eine Spalte pro Kontrolle</p></figcaption></figure>

{% hint style="warning" %}
Die Zusammenführung ist unumkehrbar. Prüfen Sie die Verknüpfungen jeder Kontrolle, bevor Sie bestätigen.
{% endhint %}

Typische Anwendungsfälle:

* Mehrere Framework-Importe haben gleichwertige Kontrollen erzeugt: Die Zusammenführung fasst sie zu einer einzigen Kontrolle zusammen;
* eine Kontrolle, die sowohl ISO 27001 als auch die KI-Verordnung abdeckt, lässt sich durch das Zusammenführen der Kontrollen aus jedem Framework erhalten;
* vor einem Audit macht das Löschen verwaister oder redundanter Kontrollen das Dashboard übersichtlicher.
