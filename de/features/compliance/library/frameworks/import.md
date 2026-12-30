---
description: >-
  Erstellen Sie ein Framework aus einer Dastra-Vorlage oder importieren Sie es
  aus einer JSON- oder Excel-Datei und passen Sie es dann über eine Version an.
---

# Import und Dastra-Vorlagen

Klicken Sie unter **Compliance** > **Bibliothek** > **Frameworks** auf **Ein Framework erstellen**. Zwei der drei Methoden im Fenster erstellen ein bereits ausgefülltes Framework: **Basierend auf einer Vorlage** und **Ein Framework importieren**. Die dritte, **Von Grund auf**, erstellt ein leeres Framework (siehe [Benutzerdefiniertes Framework erstellen](custom.md)) und hängt von Ihrem Tarif ab.

<figure><img src="../../../../.gitbook/assets/compliance-import-1.png" alt="Fenster Ein Framework erstellen mit den drei Erstellungsmethoden" width="700"><figcaption></figcaption></figure>

Ein aus einer Vorlage oder einer Datei erstelltes Framework ist sofort **veröffentlicht**. Seine Kapitel und Anforderungen sind gesperrt, und die Schaltfläche **Bearbeiten** ist deaktiviert: Um sie anzupassen, erstellen Sie eine Version (siehe [Framework-Versionen](versions.md)). Der Name, das Logo und die Beschreibung bleiben bearbeitbar, ebenso die [Bewertungsmethode](scoring.md), je nach Tarif.

Beide Methoden setzen das Importrecht für die Bibliothek voraus.

{% hint style="warning" %}
Das Erstellen eines Frameworks verbraucht ein Framework-Guthaben Ihrer Organisation. Ist das Kontingent erreicht, können Sie die Details einer Vorlage weiterhin einsehen, sie aber nicht erstellen, bis Sie Platz schaffen oder Ihr Kontingent erhöhen. Versionen verbrauchen kein Guthaben.
{% endhint %}

{% tabs %}
{% tab title="Basierend auf einer Vorlage" %}
Eine Dastra-Vorlage bringt die Struktur der Kapitel, die Anforderungen, die verknüpften Kontrollen, Risiken und Bedrohungen sowie die Bewertungsmethode, die Schwellenwerte und die Schlüsselmaßnahmen des Frameworks mit. Prüfen Sie sie vor der Verwendung: Die Anwendung weist darauf hin, dass Vorlagen rein indikativ sind und dass Dastra weder ihre Vollständigkeit noch ihre Konformität garantiert.

<figure><img src="../../../../.gitbook/assets/compliance-framework-import-template-1.png" alt="Fenster Ein Framework erstellen mit der Vorlagenbibliothek, der Datenquelle der Bibliothek und der Sprache"><figcaption></figcaption></figure>

{% columns %}
{% column %}
1. Klicken Sie auf **Ein Framework erstellen** und dann auf **Basierend auf einer Vorlage**.
2. Suchen Sie eine Vorlage nach Namen. Legen Sie bei Bedarf den Filter **Datenquelle der Bibliothek** fest (standardmäßig **Von Dastra erstellte Vorlagen**; **Partnerbibliothek**, wenn Ihre Organisation eine hat) und die Sprache. Die Liste bietet auch die Mandanten an, in denen Sie eine Rolle haben, für einen Inhaber alle, einschließlich des aktuellen. Eine Vorlage aus einem anderen Mandanten wird mit Ihren Rechten in diesem Mandanten geladen.
3. Um eine Vorlage vor der Auswahl zu prüfen, öffnen Sie ihre Details. Das Panel hat die Tabs **Details**, **Anforderungen**, **Kontrollen**, **Risiken** und **Bedrohungen**. Der Tab **Details** zeigt die Bewertungsmethode schreibgeschützt.
4. Wählen Sie die Vorlage aus. Das Fenster zeigt eine **Übersicht**: eine Simulation, die für jedes Element angibt, ob es erstellt oder aktualisiert wird. Eine Kontrolle, ein Test, ein Risiko oder eine Bedrohung mit derselben Referenz, die bereits in Ihrer Bibliothek vorhanden ist, wird mit dem Inhalt der Vorlage aktualisiert. Noch wird nichts gespeichert.
5. Klicken Sie auf **Erstellen**. Das Framework wird Ihrer Bibliothek hinzugefügt.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-import-3.png" alt="Übersicht der Elemente, die aus der Framework-Vorlage erstellt werden"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

<figure><img src="../../../../.gitbook/assets/compliance-import-2.png" alt="Detailpanel einer Framework-Vorlage mit den Tabs Details, Anforderungen, Kontrollen, Risiken und Bedrohungen"><figcaption></figcaption></figure>

Sie können erneut ein Framework aus derselben Vorlage erstellen, auch wenn im Mandanten für dieselbe Sprache bereits ein Framework mit diesem Namen existiert. Das neue Framework erhält eine Nummer, zum Beispiel „ISO 27001 (2)“. Frameworks im Papierkorb zählen bei dieser Nummerierung mit.
{% endtab %}

{% tab title="Datei importieren" %}
Sie können ein Framework importieren, das Sie vorbereitet oder aus Dastra exportiert haben. Diese Methode setzt ein verfügbares Framework-Guthaben voraus. Die Datei kann die Bewertungsmethode, die Schwellenwerte und die Schlüsselmaßnahmen des Frameworks enthalten.

1. Klicken Sie auf **Ein Framework erstellen** und dann auf **Ein Framework importieren**. Ist die Bibliothek leer, wird die Schaltfläche **Ein Framework importieren** auch direkt angeboten.
2. Wählen Sie das Format: **JSON** für eine .json-Datei oder **Komplexe Excel-Tabelle** für eine Arbeitsmappe mit mehreren Blättern.
3. Klicken Sie bei einer Excel-Arbeitsmappe auf **Laden Sie die Dateivorlage herunter**: Der Import verwendet sie, um die Daten zu erkennen. Schalten Sie **Verwenden Sie die nativen Spalten- oder Berichtsnamen (empfohlen für den Datenimport).** ein, wenn Ihre Datei die nativen Spaltennamen verwendet.
4. Laden Sie Ihre Datei hoch, jeweils eine.
5. Dastra zeigt zuerst eine Simulation, ohne etwas zu ändern. Die Tabelle gibt für jedes Element an, ob es **Erstellt**, **Aktualisiert**, **Ignoriert** oder **Simulated** wird, mit den Summen. Prüfen Sie sie und klicken Sie dann auf **Bestätigen**, um zu importieren.

<figure><img src="../../../../.gitbook/assets/compliance-framework-import-file-1.png" alt="Fenster zum Importieren eines Frameworks im Excel-Format mit der herunterzuladenden Dateivorlage und der Option für native Spalten" width="700"><figcaption></figcaption></figure>

Der Import erstellt das Framework und alle darin enthaltenen Elemente. Wie bei einer Vorlage erhält das neue Framework eine Nummer, wenn Sie eine Datei importieren, deren Name und Sprache bereits existieren.
{% endtab %}
{% endtabs %}

## Aktualisierung aus der ursprünglichen Vorlage

Ist eine neuere Version der ursprünglichen Vorlage verfügbar, zeigt die Framework-Karte das Badge **Update verfügbar**, und die Seite bietet an, es zu aktualisieren. Die Aktualisierung erstellt eine neue veröffentlichte Version, die zur aktuellen Version wird, ohne frühere Versionen oder die Projekte zu ändern, die sie verwenden. Siehe [Framework-Versionen](versions.md).
