---
description: >-
  Sammeln Sie Nachweise mit Testkampagnen, verfolgen Sie die Compliance im
  Zeitverlauf und exportieren Sie die Anwendungserklärung.
---

# Compliance-Überwachung

In der Phase **Überwachung** sammeln Sie Nachweise mit wiederkehrenden Testkampagnen und verfolgen, wie sich die Compliance im Zeitverlauf entwickelt.

## Gesamtüberwachung der Kontrollen und Tests

Im Bereich **Kontrollen und Tests** des Projekt-**Überblicks** fassen vier Kennzahlen den Projektstand zusammen:

* **Status der Kontrollen**: der Anteil der validierten Kontrollen, also der implementierten Kontrollen, deren Tests alle bestanden sind;
* **Implementierung**: die Kontrollen mit dem Status **Implementiert** und **Nicht umgesetzt**. Ausgeschlossene Kontrollen werden in keiner der beiden Gruppen gezählt. Mit einem Framework importierte Kontrollen starten als **Nicht umgesetzt**: Diese Kennzahl schreitet voran, wenn Sie sie auf **Implementiert** setzen;
* **Teststatus**: bestandene Tests, Tests mit fehlenden Nachweisen und fehlgeschlagene Tests;
* **Aktualität der Tests**: aktuelle Tests und abgelaufene Tests, die neue Nachweise erfordern.

<figure><img src="../../../.gitbook/assets/image-464.png" alt="Projektübersicht in der Phase Überwachung mit den Kennzahlen zu Kontrollen und Tests" width="748"><figcaption></figcaption></figure>

### Projektverlauf

Unterhalb dieser Kennzahlen zeigt die Grafik **Projektverlauf**, wie sich das Projekt im Zeitverlauf entwickelt. Wählen Sie den Zeitraum über die Datumsauswahl (höchstens 3 Jahre) und legen Sie dann fest:

* **Zeiteinheit**: **Tag**, **Woche**, **Monat** oder **Jahr**;
* **Metrik**: **Tests**, **Kontrollen**, **Anforderungen**, **Risiken** oder **Compliance**.

Mit der Grafik können Sie der Geschäftsleitung oder den Auditoren den Compliance-Fortschritt zeigen.

<figure><img src="../../../.gitbook/assets/compliance-monitoring-history-1.png" alt="Grafik des Projektverlaufs mit Zeitraum, Zeiteinheit und der Metrik Tests"><figcaption></figcaption></figure>

### Risikoverfolgung

Der Block **Risiken** des **Überblicks** bündelt:

* die **Durchschnittliche Behebungsrate** und die **Bewertungsrate** des Projekts;
* die **Risikokartierung**, die die Risiken in der Matrix darstellt, mit einer Auswahl für das anfängliche, aktuelle oder Restrisiko;
* die **Einteilung der anfänglichen Risikostufen**, die **Aufschlüsselung der gängigen Risikostufen** und die **Aufteilung der Risikostufen**, die die Anzahl der Risiken pro Stufe zeigen.

Die Einzelheiten eines Risikos finden Sie unter [Projektimplementierung](implement.md#risiken-verknüpfen-und-bewerten).

## Nachweisverwaltung

{% columns %}
{% column %}
Nachweise sind das Herzstück der Überwachungsphase. Ergänzen Sie sie direkt an einem Test mit **Nachweis hinzufügen**: Ein Nachweis kann für mehrere Tests des Projekts wiederverwendet werden.

Sie können hinzufügen:

* Nachweisdateien;
* externe Links;
* Nachweise, die bereits im Projekt vorhanden sind.

Dokumentieren Sie jeden Nachweis mit einer **Beschreibung des Nachweises**, um spätere Audits zu erleichtern.

Dastra kann Nachweise auch mit KI analysieren und das Ergebnis in der Spalte **KI-Bewertung** anzeigen: siehe [Tests](../library/tests.md).
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/image-466.png" alt="Dialogfenster zum Hinzufügen eines Nachweises mit Datei, externem Link und Beschreibung" width="362"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Testkampagnen

Eine Testkampagne fasst auszuführende Tests zusammen, jeweils mit einem Inhaber, vor einer Frist. Sie wird im Tab **Testkampagnen** des Projekts verwaltet, in dem Sie den Fortschritt aller Tests der Kampagne verfolgen können.

1. Klicken Sie auf **Erstellen Sie eine Testkampagne**.
2. Geben Sie die **Bezeichnung der Kampagne** ein.
3. Aktivieren Sie bei Bedarf **Bitte wählen Sie alle Tests Ihres Projekts aus, die auf Nachweise warten.**
4. Die Kampagne öffnet sich in der Konfiguration: Fügen Sie unter **Legen Sie den Inhalt der Testkampagne fest** die Tests hinzu und prüfen Sie, dass jeder einen Inhaber hat.
5. Starten Sie die Kampagne, indem Sie die Einladungen versenden (siehe unten).

{% hint style="warning" %}
Hat einer oder haben mehrere Tests der Kampagne keinen Inhaber, zeigt Dastra eine Warnung an und bittet Sie, diese vor dem Versand der Einladungen zu prüfen. Mit **Tests ohne Inhaber anzeigen** finden Sie sie.
{% endhint %}

Eine Kampagne außerhalb der Phase **Überwachung** zu starten, wird nicht empfohlen: Dastra zeigt eine Warnung an, blockiert Sie aber nicht.

<figure><img src="../../../.gitbook/assets/image-467.png" alt="Konfiguration einer Testkampagne mit Inhalt, Inhabern und Frist"><figcaption></figcaption></figure>

## Kampagnen starten und verfolgen

{% columns %}
{% column %}
Sobald die Kampagne konfiguriert ist:

* erhalten die betroffenen Nutzer eine Einladung per E-Mail, die Sie mit **Einladungen versenden** verschicken, nachdem Sie die zu benachrichtigenden Inhaber ausgewählt haben;
* können Sie eine persönliche Nachricht hinzufügen, um die Anfrage in den Kontext zu stellen;
* durchläuft jeder Test einzeln seine Status: **Zu erledigen**, **Derzeit in Überprüfung**, dann **Abgeschlossen**.

Der Gesamtfortschritt der Kampagne ist in Echtzeit sichtbar.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/image-468.png" alt="Dialogfenster Einladungen versenden mit der Liste der Testinhaber" width="389"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Eine Kampagne erinnern, abschließen und verfolgen

In der Liste der Kampagnen bietet das Menü **⋯** jeder Zeile:

* **Konfigurieren**: öffnet die Konfiguration der Kampagne erneut;
* **Details**: öffnet das Dashboard der Kampagne (siehe unten);
* **Bitte senden Sie mir eine Erinnerung**: Wählen Sie die Inhaber aus, die noch Tests abzuschließen haben. Es wird eine Standarderinnerung versendet, der Sie eine **Personalisierte Erinnerungsnachricht** hinzufügen können;
* **Kampagne abschließen**: beendet die Kampagne; **Kampagne erneut starten** setzt sie wieder in Bearbeitung;
* **Link kopieren**: kopiert den Link zur Kampagne;
* **In den Papierkorb verschieben**: entfernt die Kampagne aus der Liste. Mit **Wiederherstellen** holen Sie sie zurück, mit **Löschen** entfernen Sie sie endgültig.

Das mit **Details** geöffnete Dashboard zeigt:

* die Liste **Kampagnentests**, die Sie nach **Status** filtern;
* ein Panel mit dem Inhaber und der **Frist** der Kampagne, dem Fortschritt der **Validierte Tests** und den Kennzahlen **Tests**, **Nutzer** und **Frameworks**.

## Tests validieren

So validieren Sie einen Test:

1. Lesen Sie das **Testverfahren**.
2. Fügen Sie die Nachweise hinzu oder aktualisieren Sie sie.
3. Klicken Sie auf **Test bestätigen**.

Das Ergebnis eines Tests lautet **Erfolgreich**, **Fehler**, **Nachweis fehlt** oder **Nachweis abgelaufen**. Bei einem manuellen Test setzt **Test bestätigen** ihn auf **Abgeschlossen**; **Test ungültig machen** hebt die Validierung auf. Nach der Validierung trägt der Test dazu bei, den Status der zugehörigen Kontrolle und die Gesamtkennzahlen des Projekts zu verbessern.

Die Einladung führt die Nutzer zu einem persönlichen Verfolgungs-Dashboard, in dem sie die Nachweise für die ihnen zugewiesenen Tests ausfüllen. Diese Ansicht ist auch über **Meine Tests** erreichbar (siehe [Projekte](README.md)). Hat ein Nutzer alle seine Tests abgeschlossen, zeigt Dastra eine Glückwunschnachricht mit der Schaltfläche **Meine Aufgaben anzeigen**.

<figure><img src="../../../.gitbook/assets/image-469.png" alt="Verfolgungs-Dashboard eines Testinhabers mit den auszufüllenden Tests" width="661"><figcaption></figcaption></figure>

## Export der Anwendungserklärung (SOA)

Die Anwendungserklärung (Statement of Applicability, SOA) ist das Referenzdokument, das alle Kontrollen eines Frameworks des Projekts zusammenführt. Sie wird für Zertifizierungsaudits verwendet, zum Beispiel nach ISO 27001, und um Ihrer Geschäftsleitung oder Ihren Auditoren die Abdeckung der Anforderungen nachzuweisen.

Der Export erfolgt pro Framework als XLSX-Datei:

{% columns %}
{% column %}
1. Öffnen Sie das Compliance-Projekt.
2. Klicken Sie im **Überblick** auf das Menü **⋯** der Framework-Karte oder öffnen Sie den Tab **Anforderungen** und verwenden Sie das Menü **⋯** des Frameworks.
3. Klicken Sie auf **Anwendungserklärung exportieren**.

Erforderlich ist der Zugriff auf den Export der operativen Compliance.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-monitoring-1.png" alt="Menü der Framework-Karte mit der Aktion Anwendungserklärung exportieren" width="376"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

Die Datei enthält eine Zeile pro Kontrolle mit den folgenden Spalten:

| Spalte | Inhalt |
| --- | --- |
| `ControlId` | Referenz der Kontrolle. |
| `Label` | Name der Kontrolle. |
| `Description` | Beschreibung der Kontrolle, ohne Formatierung. |
| `Applicable` | Anwendbarkeit: Eine Kontrolle mit dem Status **Ausgeschlossen** ist nicht anwendbar. |
| `Justification` | Begründung des Ausschlusses, die an der Kontrolle eingetragen ist (siehe [Status und Ausschluss einer Kontrolle](implement.md#status-und-ausschluss-einer-kontrolle)). |
| `ImplementationStatus` | Status der Kontrolle: **Nicht umgesetzt**, **Implementiert** oder **Ausgeschlossen**. |
| `Evidence` | Verweise auf die Nachweise, die an den Tests der Kontrolle erfasst wurden. |
| `Auditor` | Inhaber der Kontrolle. |
| `RequirementNodes` | Anforderungen, die von der Kontrolle abgedeckt werden. |
