---
description: >-
  Erstellen Sie Ihr eigenes Framework: Kapitel, Anforderungen,
  Schlüsselmaßnahmen und Verknüpfung mit Kontrollen, mit KI-Hilfe für
  Referenzen und Kontrollen.
---

# Benutzerdefiniertes Framework erstellen

Ein benutzerdefiniertes Framework macht ein Framework, das Ihrer Organisation eigen ist, in Dastra nutzbar: interne Richtlinie, Branchenstandard, KI-Ansatz, Sicherheit, Qualität oder Governance. Diese Methode hängt von Ihrem Tarif ab. Sie verbraucht ein Framework-Guthaben, wie ein Import.

## Das Framework erstellen

{% columns %}
{% column %}
1. Klicken Sie unter **Compliance** > **Bibliothek** > **Frameworks** auf **Ein Framework erstellen** und dann auf **Von Grund auf**.
2. Fügen Sie auf Wunsch ein Logo hinzu und füllen Sie dann den **Namen des Frameworks** (höchstens 120 Zeichen, zum Beispiel _Custom AI_ oder _AI-ISSP, Demo_) und die **Sprache des Frameworks** aus. Der Name und die Sprache sind Pflicht.
3. Klicken Sie auf **Erstellen**.

Das Framework wird der Bibliothek als Entwurf hinzugefügt, und seine Seite öffnet sich. Die Sprache bleibt im Tab **Details** bearbeitbar.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-1.png" alt="Fenster zum Erstellen eines Frameworks mit Logo, Name und Sprache"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Den Editor öffnen

Ein neu erstelltes Framework ist leer, und seine Seite ist schreibgeschützt. Klicken Sie auf **Bearbeiten**: Der Editor öffnet sich und zeigt **Ihr Framework ist leer** mit den Schaltflächen **Kapitel erstellen** und **Anforderung erstellen**. Der Link **Zurück zur Detailansicht des Frameworks** führt Sie zur Seite zurück.

Auf der Seite bleiben **Veröffentlichen** und das Menü **Aktionen** verfügbar: **Exportieren** (PDF, Word, Excel, JSON, HTML oder Markdown), **Duplizieren** und **In den Papierkorb verschieben**. **Wiederherstellen** holt ein Framework aus dem Papierkorb zurück, **Löschen** entfernt es endgültig.

<figure><img src="../../../../.gitbook/assets/compliance-custom-2.png" alt="Editor eines leeren Frameworks mit den Schaltflächen Kapitel erstellen und Anforderung erstellen"><figcaption></figcaption></figure>

{% hint style="warning" %}
Der Editor ist nur für eine Entwurfsversion verfügbar. Die Anforderungen einer veröffentlichten Version sind gesperrt, und **Bearbeiten** ist deaktiviert: Erstellen Sie eine Version, um sie weiterzuentwickeln (siehe [Framework-Versionen](versions.md)). Der Name, das Logo und die Beschreibung bleiben bearbeitbar, ebenso die **Sprache des Frameworks**, die **URL der Website** und, je nach Tarif, die [Bewertungsmethode](scoring.md).
{% endhint %}

## Mit Kapiteln strukturieren

Dastra akzeptiert Stammkapitel und Unterkapitel, auf höchstens zwei Ebenen.

{% columns %}
{% column %}
Klicken Sie auf **Kapitel erstellen** und füllen Sie aus:

* **Referenz**: Pflichtfeld, höchstens 50 Zeichen. Sie muss im Framework eindeutig sein, und Dastra prüft ihre Verfügbarkeit während der Eingabe;
* **Name**: Pflichtfeld, höchstens 200 Zeichen.

Verwenden Sie Kapitel, um nach großen Themen zu gruppieren, zum Beispiel Governance, Sicherheit, Betrieb oder Nutzungen.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-3.png" alt="Fenster zum Erstellen eines Kapitels"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Eine Anforderung erstellen

Eine Anforderung gibt an, was die Organisation einhalten muss. Sie verbindet das Framework mit Kontrollen.

{% columns %}
{% column %}
Klicken Sie auf **Anforderung erstellen** und füllen Sie aus:

* **Referenz**: Pflichtfeld, höchstens 50 Zeichen;
* **Name**: Pflichtfeld, höchstens 200 Zeichen;
* **Beschreibung**: optional, höchstens 4.000 Zeichen.

Dastra kann eine Referenz vorschlagen, die zum Namen der Anforderung, ihrem übergeordneten Kapitel und dem Kontext des Frameworks passt. Sie können sie ändern.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-4.png" alt="Fenster zum Erstellen einer Anforderung mit der vorgeschlagenen Referenz"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Eine Anforderung als Schlüsselmaßnahme kennzeichnen

Der Schalter **Schlüsselmaßnahme** erscheint nicht im Erstellungsfenster.

{% columns %}
{% column %}
1. Klicken Sie im Editor auf die Anforderung, um ihre Karte anzuzeigen.
2. Klicken Sie auf der Karte auf **Bearbeiten**.
3. Schalten Sie **Schlüsselmaßnahme** ein: Eine nicht konforme Schlüsselmaßnahme ist eine schwerwiegende Nichtkonformität.
4. Klicken Sie auf **Speichern**.

Im Baum erscheint dann ein Badge **Schlüssel** an der Anforderung. Nur Anforderungen können Schlüsselmaßnahmen sein, keine Kapitel. Die Wirkung in Audits ist unter [Bewertungsmethode](scoring.md) beschrieben.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-5.png" alt="Karte einer Anforderung im Bearbeitungsmodus mit dem Schalter Schlüsselmaßnahme"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Kapitel und Anforderungen organisieren

Das Menü jedes Elements im Baum bietet:

* **Umbenennen**, bei einem Kapitel;
* **Verschieben zu**, um ein anderes Kapitel oder die **Wurzel des Frameworks** zu wählen;
* **Löschen**.

Sie können Elemente auch per Drag-and-drop neu anordnen. Jede Anforderung zeigt die Anzahl der verknüpften Kontrollen, Tests und Risiken, was ihren Abdeckungsgrad angibt.

<figure><img src="../../../../.gitbook/assets/compliance-custom-6.png" alt="Menü zum Verschieben einer Anforderung im Framework-Baum" width="730"><figcaption></figcaption></figure>

## Kontrollen mit einer Anforderung verknüpfen

Kontrollen sind die konkreten Maßnahmen, die die Einhaltung einer Anforderung belegen. Öffnen Sie die Anforderung: Die Schaltfläche **Kontrollen verknüpfen** öffnet ein Fenster mit zwei Optionen. Ihr Menü bietet außerdem **Eine Kontrolle erstellen**, um eine neue anzulegen.

<figure><img src="../../../../.gitbook/assets/compliance-custom-7.png" alt="Auswahl zwischen dem Verknüpfen bestehender Kontrollen und dem Erstellen oder Verknüpfen mit KI"><figcaption></figcaption></figure>

### Bestehende Kontrollen verknüpfen

{% columns %}
{% column %}
Wählen Sie **Kontrollen verknüpfen**, wählen Sie eine oder mehrere Kontrollen aus, die bereits in der Bibliothek vorhanden sind, und ordnen Sie sie der Anforderung zu. Eine einzelne Kontrolle kann mehrere Anforderungen beantworten: Sie wird dann zwischen ihnen geteilt.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-8.png" alt="Liste der bestehenden Kontrollen, die mit einer Anforderung verknüpft werden können"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Mit KI erstellen oder verknüpfen

{% columns %}
{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-9.png" alt="Fenster Erstellen oder verknüpfen Sie mit KI mit den bestehenden Kontrollen und den vorgeschlagenen neuen Kontrollen"><figcaption></figcaption></figure>
{% endcolumn %}

{% column %}
Wählen Sie **Erstellen oder verknüpfen Sie mit KI**. Anhand des Inhalts der Anforderung, des Kontexts des Frameworks und der Kontrollen der Bibliothek erkennt der Assistent die passenden bestehenden Kontrollen und schlägt vor, die fehlenden zu erstellen. Eine so erstellte Kontrolle übernimmt ihre Beschreibung, ihre Verknüpfung mit der Anforderung und die zugehörigen Tests. Die Option setzt das KI-Abonnement für das Modul Compliance und Schreibzugriff auf die Bibliothek voraus, und jeder Aufruf verbraucht 1 KI-Guthaben.
{% endcolumn %}
{% endcolumns %}
