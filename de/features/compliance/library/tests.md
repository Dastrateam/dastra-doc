---
description: >-
  Legen Sie die Tests fest, die Ihre Kontrollen überprüfen: Verfahren,
  Häufigkeit, Nachweise, automatische Konnektoren und KI-Analyse der Nachweise.
---

# Tests

Ein Test legt fest, wie und wie oft eine Kontrolle überprüft wird und auf welchen Nachweisen diese Überprüfung beruht. Er verbindet Kontrollen, gesammelte Nachweise und die im Zeitverlauf beobachteten Compliance-Ergebnisse. Er beantwortet eine Frage: Wird die Kontrolle tatsächlich angewendet und ist sie wirksam?

Ein Test ist mit einer oder mehreren Referenzkontrollen verknüpft, läuft mit einer festgelegten Häufigkeit und dient in Compliance-Projekten dazu, Nachweise und verwertbare Ergebnisse zu erzeugen.

## Liste der Tests

**Compliance** > **Bibliothek** > **Tests** listet alle verfügbaren Tests auf: ihren Typ (manuell oder automatisiert), ihr Erstellungsdatum und ihre verknüpften Kontrollen. Die Filter sind **Waisen**, **Anforderungen**, **Typ** und **Framework**. Sie helfen Ihnen, Tests zu erkennen, die in mehreren Kontexten wiederverwendet werden, und Tests, die keiner Kontrolle zugeordnet sind.

<figure><img src="../../../.gitbook/assets/compliance-tests-1.png" alt="Testbibliothek mit dem Typ, den verknüpften Kontrollen und den Filtern"><figcaption></figcaption></figure>

* **Test erstellen** legt einen Test an. Ihr Pfeil bietet **Importieren** (siehe [Daten importieren](../../general/import.md)).
* Wählen Sie Zeilen aus, um die Sammelaktionen anzuzeigen: **Felder bearbeiten**, **Exportieren**, **Zusammenführen** und **Löschen**.

## Einen Test erstellen und konfigurieren

Klicken Sie auf **Test erstellen**, füllen Sie die **Referenz** und die **Bezeichnung des Tests** aus und bestätigen Sie dann: Das Blatt **Test bearbeiten** öffnet sich.

{% columns %}
{% column %}
Das Blatt enthält:

* den **Namen** und die **Referenz** des Tests, mit einer Schaltfläche für einen Referenzvorschlag;
* die **Häufigkeit der Tests**, bei einem manuellen Test;
* die **Zusammenfassung**: den Zweck des Tests, das zu befolgende Verfahren und die erwarteten Nachweise;
* den Abschnitt **Automatisierung** mit **Connector installieren** (siehe unten);
* oben im Blatt die Schaltfläche **Verwandte Referenzkontrollen**, mit der Sie Kontrollen verknüpfen und die Verknüpfung aufheben.

Diese Angaben dienen als Anleitung, wenn der Test in einem Projekt durchgeführt wird.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-tests-2.png" alt="Blatt eines Tests mit dem Namen, der Referenz, der Häufigkeit, der Zusammenfassung und dem Abschnitt Automatisierung"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Manuelle Tests

Ein Test ist standardmäßig manuell. Er beruht auf einer menschlichen Handlung: Prüfung von Dokumenten, Gespräch mit den Teams, Überprüfung eines Verzeichnisses, punktuelle Prüfung eines Prozesses.

Wird ein manueller Test zu einem Projekt hinzugefügt, erfordert er eine regelmäßige Aktualisierung der Nachweise, gemäß der im Test festgelegten Häufigkeit (monatlich, vierteljährlich, jährlich usw.). So bleiben die Nachweise aktuell.

### Das Testfenster in einem Projekt

In einem Projekt öffnet sich ein Test in einem Fenster mit Tabs:

* **Testdetails**: Bezeichnung, **Inhaber des Tests**, Status, **Testverfahren**, **Häufigkeit der Tests** und Nachweise;
* **Verwandte Kontrollen**: die Kontrollen, die der Test überprüft;
* **Fehlerprüfungen**: die Probleme, die Auditoren zu diesem Test gemeldet haben (siehe [Audits](../projects/audits.md));
* **Kontext**: das Projekt, die Frameworks und der Scope, zu denen der Test gehört.

Das Hinzufügen von Nachweisen sowie das Ausführen und Bestätigen eines Tests sind unter [Compliance-Überwachung](../projects/monitoring.md) beschrieben. In einem Projekt bietet das Menü **⋯** eines Tests im Blatt einer Kontrolle außerdem **Duplizieren**, das eine Kopie des Tests erstellt, die mit derselben Kontrolle verknüpft ist (siehe [Projektimplementierung](../projects/implement.md)).

## Automatisierte Tests mit Konnektoren

Zusätzlich zu den manuellen Tests lassen sich automatisierte Tests mit Dastra-Konnektoren einrichten, auch automatische Nachweissammler genannt. Ein automatisierter Test fragt direkt Elemente des Mandanten ab, sammelt Nachweise und überprüft die Compliance anhand festgelegter Kriterien. Er eignet sich für wiederkehrende oder strukturierte Kontrollen.

### Einen Konnektor für einen Test installieren

1. Öffnen Sie einen manuellen Test und klicken Sie auf **Connector installieren**.
2. Wählen Sie unter **Wählen Sie einen automatischen Nachweis-Sammler zur Installation aus** den Konnektor aus.

<figure><img src="../../../.gitbook/assets/compliance-tests-3.png" alt="Fenster zur Auswahl eines automatischen Nachweissammlers, der für einen Test installiert wird"><figcaption></figcaption></figure>

3. Legen Sie die **Häufigkeit der Tests** fest (in Tagen, Monaten oder Jahren) und konfigurieren Sie die Standardwerte des Konnektors.
4. Klicken Sie auf **Bestätigen**. Die Sammlung der Nachweise beginnt sofort mit dieser Konfiguration.

Klicken Sie anschließend auf **Ausführen**, um die Sammlung bei Bedarf erneut zu starten. Jede Ausführung wird als Nachweis des Tests gespeichert. Ist die Konfiguration eines Konnektors ungültig, bleibt die automatische Sammlung deaktiviert, bis Sie sie korrigieren.

### Verfügbare Konnektoren

| Konnektor | Sammelt |
| --- | --- |
| **Fragebogen sammeln** | Die Fragebögen des Mandanten, gemäß Kriterien. |
| **Einen Vertrag oder eine Richtlinie sammeln** | Einen Vertrag oder eine Richtlinie, zum Beispiel, um deren Vorhandensein und Aktualität zu überprüfen. |
| **Verzeichnis der Stakeholder sammeln** | Die Stakeholder (Dritte) des Mandanten. |
| **Sammeln Sie das Verzeichnis der KI-Systeme** | Das Verzeichnis der KI-Systeme, zum Beispiel, um deren Dokumentation zu überprüfen. |
| **Sammeln Sie das Verzeichnis der Assets** | Die Assets des Mandanten. |
| **Sammeln Sie das Verzeichnis der Vorfälle** | Die Vorfälle des Mandanten. |
| **Sammeln Sie das Verzeichnis der Datenverarbeitung** | Die Verarbeitungstätigkeiten des Verzeichnisses. |
| **HTTP-Anfrage** | Das Ergebnis einer Anfrage an eine beliebige API oder einen beliebigen Endpoint (siehe unten). |

Ein automatisierter Test kann zum Beispiel überprüfen, dass jedes KI-System über eine aktuelle, konforme Dokumentation verfügt, ganz ohne manuellen Eingriff.

## Der Konnektor HTTP-Anfrage

Dastra bietet keine Möglichkeit, weitere Konnektoren zu erstellen: Der Konnektor **HTTP-Anfrage** ist der generische. Er fragt jede bereitgestellte API und jeden Endpoint ab, zum Beispiel um ein Drittanbieter-Tool abzufragen, das Vorhandensein oder den Zustand einer Ressource zu überprüfen oder eine technische oder dokumentarische Kontrolle zu automatisieren.

<figure><img src="../../../.gitbook/assets/compliance-tests-4.png" alt="Konfigurationsfenster des Konnektors HTTP-Anfrage mit den Feldern URL und HTTP Method und den Tabs Auth, Header, URL-Parameter und Body"><figcaption><p>Die Konfiguration des Konnektors HTTP-Anfrage mit den Tabs Auth, Header, URL-Parameter und Body</p></figcaption></figure>

Sie erstellen die Anfrage, ohne JSON zu schreiben:

| Feld | Beschreibung |
| --- | --- |
| **URL** | Abzufragender Endpoint. Pflichtfeld, im Format `http://` oder `https://`. |
| **HTTP Method** | `GET` oder `POST`. |
| Tab **Auth** | Wählen Sie die **Authentifizierung**: **Keine**, **API-Schlüssel**, **Autorisierungs-Token (Bearer)** oder **Basis-Authentifizierung (Basic)**. Der passende Header wird automatisch zu jeder Anfrage hinzugefügt. |
| Tab **Header** | Benutzerdefinierte Header als Schlüssel-Wert-Paare, die zusätzlich zur Authentifizierung gesendet werden. |
| Tab **URL-Parameter** | Abfrageparameter als Schlüssel-Wert-Paare, die an die URL angehängt werden. |
| Tab **Body** | **Anfrage-Body** im JSON-Format. |

Sensible Felder (API-Schlüssel, Token, Passwort) sind standardmäßig maskiert; über ein augenförmiges Symbol lassen sie sich vorübergehend anzeigen. Schreibgeschützte Vorschauen zeigen, was gesendet wird: **Header, die gesendet werden**, **URL, die aufgerufen wird** und **Anfrage-Body, der gesendet wird**, wobei sensible Werte maskiert bleiben.

### Ergebnis der Anfrage

Der Test gilt als bestanden, wenn der Endpoint mit einem HTTP-Code der Familie 2xx antwortet. Eine Antwort von mehr als 10 MB wird abgelehnt, und die Anfrage wird nach 30 Sekunden unterbrochen. Jede Ausführung wird als Nachweis im Compliance-Projekt gespeichert, und der Test läuft gemäß der **Häufigkeit der Tests** erneut, die bei der Installation des Konnektors gewählt wurde. Die Erfolgskriterien lassen sich nicht konfigurieren.

## Nachweise aus dem Dateimanager anhängen

{% columns %}
{% column %}
Um einem Test einen Nachweis hinzuzufügen, können Sie eine Datei auswählen, die bereits im Dateimanager von Dastra vorhanden ist, ohne sie erneut zu importieren. Klicken Sie dazu im Fenster zum Hinzufügen eines Nachweises auf **Datei-Explorer**.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-tests-5.png" alt="Fenster zum Hinzufügen eines Nachweises mit der Schaltfläche Datei-Explorer"><figcaption><p>Mit der Schaltfläche Datei-Explorer lassen sich Nachweise auswählen, die bereits im Dateimanager vorhanden sind</p></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## KI-Analyse der Nachweise

Dastra kann die an einen Test angehängten Nachweise analysieren und angeben, ob sie dem entsprechen, was das Verfahren erwartet. Diese Analyse ist eine Entscheidungshilfe für die Auditoren: Sie ersetzt niemals ihr Urteil und akzeptiert oder lehnt Nachweise nicht in ihrem Namen ab.

### Funktionsweise der Analyse

Wird ein Nachweis zu einem Test hinzugefügt, vergleicht die KI seinen Inhalt mit der Bezeichnung und der Beschreibung des Testverfahrens. Das Ergebnis erscheint in der Spalte **KI-Bewertung** der Nachweistabelle als farbiges Badge:

| Bewertung | Bedeutung |
| --- | --- |
| **Richtig** | Der Nachweis entspricht dem Verfahren. |
| **Wahrscheinlich richtig** | Der Nachweis scheint zu passen, eine Prüfung durch einen Menschen wird empfohlen. |
| **Nicht konform** | Der Nachweis entspricht nicht dem Verfahren. |
| **Unbekannt** | Die KI kann keine Aussage treffen. |

Fahren Sie mit der Maus über das Badge, um das **Dokument** (Zusammenfassung des analysierten Dokuments), das **Vertrauen in die Analyse** (von 0 bis 100 %) und die **Details**, die die Bewertung begründen, anzuzeigen.

Die Analyse passt sich der Art des Nachweises an:

| Art des Nachweises | Analysemethode |
| --- | --- |
| Bild (Screenshot, JPEG, PNG usw.) | Visuelle Analyse des Inhalts durch ein Bildverarbeitungsmodell |
| Dokument (PDF, Word) | Textextraktion, danach Analyse des Texts |

Die Kurzinfo der Spaltenüberschrift **KI-Bewertung** erinnert an diese Methode.

### Aktivierung und Einstellungen

Die Funktion hängt vom KI-Abonnement für das Modul Compliance ab. In Mandanten, die seit Version 2.0.3 erstellt wurden, ist sie standardmäßig aktiviert. In einem älteren Mandanten bleibt sie deaktiviert, bis ein Administrator sie einschaltet: Öffnen Sie **Mandanteneinstellungen** > **Compliance** (die Seite **Compliance-Konfiguration**) und schalten Sie die Option **Automatische KI-Analyse von Nachweisen** ein.

{% hint style="info" %}
Solange die Option nicht eingeschaltet ist, werden keine Nachweisdaten an das KI-Modell gesendet.
{% endhint %}

Um die Analyse zu deaktivieren, klicken Sie in der Kurzinfo eines Ergebnisses auf **Ich möchte diese Funktion deaktivieren**: Der Link führt zu den Compliance-Einstellungen. Das verwendete KI-Modell wird nach der Wahl Ihrer Organisation in den Einstellungen des KI-Assistenten konfiguriert (Modellfamilie oder benutzerdefinierter KI-Anbieter).

### Grenzen der Analyse

* Sie akzeptiert oder lehnt Nachweise nicht automatisch ab: Die endgültige Entscheidung liegt bei den Auditoren.
* Sie ändert den Status des Tests nicht.
* Sie ist unverbindlich: Eine Bewertung **Unbekannt** oder **Wahrscheinlich richtig** signalisiert, dass eine Prüfung durch einen Menschen empfohlen wird.

## Tests zusammenführen

Nach dem Import mehrerer Frameworks kann die Bibliothek redundante Tests enthalten. Führen Sie sie zu einem einzigen Referenztest zusammen.

1. Wählen Sie in der Testbibliothek 2 bis 29 Tests aus. Die Sammelaktion **Zusammenführen** erscheint nur, wenn weniger als 30 Zeilen ausgewählt sind. Sie können auch einen Test öffnen und **⋯** > **Zusammenführen** wählen.
2. Klicken Sie auf **Zusammenführen**.
3. Wählen Sie im **Tool zum Zusammenführen von Daten** die **Referenzversion**, also den Test, der erhalten bleibt.
4. Markieren Sie in den Spalten **Auswahl behalten** die Felder, die übernommen werden. Bei einem Bibliothekstest übernimmt die Zusammenführung die verknüpften Kontrollen.
5. Bestätigen Sie. Die anderen Tests werden gelöscht, und die Projekttests, die aus den gelöschten Tests stammen, werden dem beibehaltenen Test zugeordnet.

Es funktioniert wie bei Kontrollen (siehe [Kontrollen](controls.md)).

{% hint style="warning" %}
Die Zusammenführung ist unumkehrbar. Prüfen Sie die Verknüpfungen jedes Quelltests, bevor Sie bestätigen.
{% endhint %}

## Einen Test mit einem Dokument verknüpfen

Ein Compliance-Test lässt sich mit einem oder mehreren Dokumenten aus dem Dateimanager von Dastra verknüpfen (Verträge, Richtlinien, dokumentarische Nachweise, Auftragsverarbeitungsverträge). Mit dieser Verknüpfung finden Sie die Tests, die zu einem Dokument gehören, und umgekehrt.

### Aus der Ansicht eines Dokuments

Ist ein Test mit einem Dokument verknüpft, erscheint in der Bearbeitungsansicht des Dokuments oder Vertrags ein Bereich **Tests**, der die Referenz, den Namen und den Status jedes verknüpften Tests anzeigt.

<figure><img src="../../../.gitbook/assets/compliance-test-linked-document.png" alt="Ansicht eines Vertrags mit dem Bereich Tests, der die verknüpften Compliance-Tests auflistet"><figcaption><p>Ein verknüpfter Test erscheint im Bereich Tests rechts neben dem Dokument (hier: G-T2 Lawful Basis Spot Check, Done / Pass)</p></figcaption></figure>

### Aus dem Dateimanager

Im Dateimanager zeigt das Detailblatt eines Dokuments in der Seitenspalte alle Dastra-Elemente an, mit denen es verknüpft ist: Verarbeitungstätigkeiten, Verträge und Compliance-Tests.

<figure><img src="../../../.gitbook/assets/file-manager-document-with-test.png" alt="Dokumentblatt im Dateimanager mit dem Abschnitt Tests in der Seitenspalte"><figcaption><p>Der Dateimanager zeigt die mit jedem Dokument verknüpften Tests in der Detailspalte an</p></figcaption></figure>

Diese Verknüpfung in beide Richtungen zeigt Ihnen, welche Tests auf welchem Dokument beruhen, und ermöglicht es, dokumentarische Nachweise über den Dateimanager zu finden.
