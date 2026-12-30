---
description: Erfahren Sie, wie Sie das Verzeichnis „Auftragsverarbeiter“ von Dastra verwenden.
---

# Verzeichnis „Auftragsverarbeiter“

## Einführung

Artikel 30 der DSGVO legt besondere Pflichten für das _Verzeichnis des Verantwortlichen_ und das _Verzeichnis des Auftragsverarbeiters_ fest. Wenn Ihre Organisation sowohl als Auftragsverarbeiter als auch als Verantwortlicher tätig ist, muss Ihr Verzeichnis die beiden Kategorien von Tätigkeiten daher klar unterscheiden.

**In der Praxis empfiehlt die CNIL in diesem Fall, zwei Verzeichnisse zu führen:**

1. eines für die Verarbeitungen personenbezogener Daten, für die Sie selbst verantwortlich sind,
2. ein weiteres für die Verarbeitungen, die Sie als Auftragsverarbeiter im Auftrag Ihrer Kunden durchführen.

Der Rest dieser Seite behandelt ausschließlich das Verzeichnis „Auftragsverarbeiter“.

## Das Verzeichnis „Auftragsverarbeiter“

Jeder Auftragsverarbeiter muss ein weniger umfangreiches Verzeichnis führen.

Dieses Verzeichnis enthält:

* die **Kontaktdaten des Auftragsverarbeiters**, gegebenenfalls seines Vertreters und seines Datenschutzbeauftragten
* die **Kontaktdaten aller Verantwortlichen, in deren Auftrag der Auftragsverarbeiter tätig ist** (in der Regel die Kunden)
* die **Kategorien der verarbeiteten Daten**
* die **Empfänger**
* die **Übermittlungen** außerhalb des EWR
* die **Sicherheitsmaßnahmen**

In Dastra wird eine als Auftragsverarbeiter angelegte Verarbeitungstätigkeit in 12 Abschnitten dokumentiert: **Allgemeines**, **Interessengruppen**, **Zweck**, **Assets**, **Daten**, **Kunden**, **Betroffene Person**, **Rechte von Personen**, **Empfänger**, **Maßnahmen**, **Dokumentation** und **Zusammenfassung**.

Im Vergleich zu einer Tätigkeit als Verantwortlicher können Sie im Abschnitt **Kunden** die Verantwortlichen angeben, in deren Auftrag Sie tätig sind (in der Regel Ihre Kunden). Einen Abschnitt **Folgenabschätzung** gibt es nicht.

<figure><img src="../../.gitbook/assets/ropa-processor-1.png" alt="Navigation durch die Abschnitte einer Verarbeitungstätigkeit als Auftragsverarbeiter"><figcaption><p>Die verschiedenen Abschnitte einer Verarbeitungstätigkeit „Auftragsverarbeiter“ in Dastra</p></figcaption></figure>

## Der Abschnitt Kunden

Der Abschnitt **Kunden** listet die Verantwortlichen auf, in deren Auftrag Sie die Daten verarbeiten, in der Regel Ihre Kunden. Mit jedem von ihnen müssen Sie einen Vertrag schließen, der die in Artikel 28 der DSGVO vorgesehenen Klauseln enthält.

<figure><img src="../../.gitbook/assets/ropa-processor-2.png" alt="Abschnitt Kunden einer Verarbeitungstätigkeit als Auftragsverarbeiter mit der Schaltfläche Kunden/RT hinzufügen"><figcaption><p>Der Abschnitt Kunden einer Verarbeitungstätigkeit als Auftragsverarbeiter</p></figcaption></figure>

So geben Sie einen Verantwortlichen an:

1. Klicken Sie auf **Kunden/RT hinzufügen**.
2. Wählen Sie **Verzeichnis der Stakeholder (empfohlen)**, um einen Stakeholder Ihres Verzeichnisses auszuwählen, oder **Bitte wählen Sie eine Organisationseinheit aus**. Als Verantwortliche können nur Entitäten gewählt werden (siehe [Entitäten auswählen](#entitaten-auswahlen)).
3. Beschreiben Sie bei Bedarf Ihre Vorgänge unter **Beschreibung der mit den Daten durchgeführten Vorgänge**.
4. Wenn der Verantwortliche die Daten auch erhält, aktivieren Sie **Ist der Kunde/Verantwortliche für die Datenverarbeitung der Empfänger der Daten?**. Wählen Sie unter **Auf welche Daten hat er Zugriff?** den Eintrag **Zugriff auf alle Daten (Standard)** oder **Zugriff auf bestimmte Datensätze** und aktivieren Sie die betreffenden Datenkategorien.
5. Bestätigen Sie.

Um mehrere Verantwortliche gleichzeitig hinzuzufügen, klicken Sie auf den Pfeil rechts neben **Kunden/RT hinzufügen** und wählen dann **Mehrere Stakeholder gleichzeitig hinzufügen**, um mehrere Stakeholder auszuwählen, oder **Organisationseinheiten in großer Anzahl hinzufügen**, um mehrere Organisationseinheiten auszuwählen.

Das Menü am Ende jeder Zeile bietet **Bearbeiten**, **E-Mail senden** (siehe [E-Mails an Verantwortliche senden](#e-mails-an-verantwortliche-senden)), **Stakeholder bearbeiten** und **Löschen**. Wenn Ihr Mandant das Modul Verträge nutzt, erstellt **DPA generieren** die Auftragsverarbeitungsvereinbarung des Verantwortlichen. Um mehrere Verantwortliche zu löschen, aktivieren Sie sie und klicken auf **Löschen**.

Um einem Verantwortlichen nur seine eigenen Daten zu senden, verwenden Sie die Option **Für einen Kunden exportieren** im Exportfenster: Die Datei enthält dann nicht die anderen Verantwortlichen (siehe [Verzeichnis exportieren / importieren](export-import.md)).

### Entitäten auswählen

Nur Entitäten können Verantwortliche sein, weil eine Abteilung keine Rechtspersönlichkeit hat. Im Baum der Organisationseinheiten bleiben Abteilungen sichtbar, lassen sich aber nicht auswählen.

Im Fenster **Organisationseinheiten in großer Anzahl hinzufügen** können Sie mehrere Entitäten auf einmal markieren:

1. Fahren Sie mit der Maus über eine Entität, die weitere Entitäten enthält.
2. Klicken Sie auf **Untergeordnete Entitäten auswählen (n)**. Dastra markiert jede Entität, die sie enthält, auf allen Ebenen, ohne die Entität selbst zu markieren. Die Zahl in Klammern ist die Anzahl dieser Entitäten.
3. Heben Sie die Markierung der Entitäten auf, die Sie nicht möchten, oder markieren Sie andere: Jedes Kontrollkästchen bleibt bearbeitbar.

Sind alle untergeordneten Entitäten markiert, wird die Schaltfläche zu **Untergeordnete Entitäten abwählen (n)**. Bereits als Verantwortliche angegebene Entitäten sind markiert und gesperrt.

<figure><img src="../../.gitbook/assets/ropa-processor-4.png" alt="Fenster Organisationseinheiten in großer Anzahl hinzufügen mit der Schaltfläche Untergeordnete Entitäten auswählen, die beim Überfahren einer Entität angezeigt wird" width="1140"><figcaption><p>Untergeordnete Entitäten im Baum der Organisationseinheiten auswählen</p></figcaption></figure>

### E-Mails an Verantwortliche senden

Sie können Ihre Verantwortlichen anschreiben, ohne die Verarbeitungstätigkeit zu verlassen. Öffnen Sie das Fenster **E-Mail senden** auf eine dieser Arten:

* **Ein Verantwortlicher**: Klicken Sie im Menü **...** seiner Zeile auf **E-Mail senden**. Der Eintrag ist bei einem Verantwortlichen deaktiviert, der ohne Stakeholder oder Organisationseinheit erfasst wurde.
* **Alle Verantwortlichen**: Klicken Sie auf die Umschlag-Schaltfläche rechts neben **Kunden/RT hinzufügen** (Tooltip **E-Mail an diese Personen senden**). Das Fenster listet jeden Verantwortlichen der Verarbeitungstätigkeit auf; entfernen Sie diejenigen, die die E-Mail nicht erhalten sollen.
* **Aus jedem Abschnitt**: Klicken Sie auf den Pfeil neben der Schaltfläche **Speichern** und dann auf **E-Mail senden**. Die Empfänger fügen Sie dann selbst hinzu.

Dasselbe Fenster steht in den Abschnitten **Interessengruppen** und **Empfänger** zur Verfügung.

Im Fenster:

1. Prüfen Sie die Empfänger unter **An**. Jeder ist ein Chip, den Sie mit dem Papierkorb-Symbol entfernen. Mit **Nutzer hinzufügen** oder **Stakeholder hinzufügen** fügen Sie weitere hinzu. Ein Stakeholder oder ein Nutzer erhält die E-Mail an seiner eigenen Adresse, eine Organisationseinheit über die für sie verantwortliche Person.
2. Erscheint die Meldung **n Empfänger erhalten die E-Mail nicht. Grund anzeigen**, klicken Sie darauf. Der Grund wird für jeden Empfänger genannt (siehe die Tabelle unten).
3. Geben Sie den **Betreff** (höchstens 180 Zeichen) und die **Nachricht** ein. Um von einer Dokumentvorlage auszugehen, klicken Sie in der Symbolleiste des Editors auf **Wählen Sie eine Vorlage aus**.
4. Wählen Sie unter **Abschnitt** den Abschnitt der Verarbeitungstätigkeit, den der Link in der E-Mail öffnet. Standardmäßig ist es der Abschnitt, in dem Sie waren; mit **Alle Abschnitte** öffnet der Link die **Zusammenfassung** der Verarbeitungstätigkeit. Nutzer erhalten diesen Link. Stakeholder erhalten die E-Mail ohne den Link, weil sie keinen Zugriff auf die Verarbeitungstätigkeit haben.
5. Klicken Sie auf **An n Empfänger senden**.

Die möglichen Gründe sind:

| Grund | Bedeutung |
| --- | --- |
| **Keine E-Mail-Adresse** | Der Stakeholder hat keine Adresse. Geben Sie sie im Fenster unter seinem Namen ein: Sie wird beim Stakeholder gespeichert und wiederverwendet. Haben Sie nicht das Recht, Stakeholder zu bearbeiten, bitten Sie jemanden, der es hat, die Adresse hinzuzufügen. |
| **Keine verantwortliche Person** | Die Organisationseinheit hat keine verantwortliche Person, die Mitglied des Mandanten ist. |
| **E-Mail-Adresse nicht verifiziert** | Der Nutzer oder die für die Einheit verantwortliche Person hat seine oder ihre Adresse nicht verifiziert. |
| **Gleiche Adresse wie ein anderer Empfänger** | Eine Adresse erhält nur eine E-Mail. Der Empfänger wird erreichbar, wenn Sie den anderen entfernen. |

<figure><img src="../../.gitbook/assets/ropa-processor-3.png" alt="Fenster E-Mail senden mit den Empfängern, einem markierten Empfänger und den Feldern Betreff, Nachricht und Abschnitt" width="1000"><figcaption><p>Das Fenster E-Mail senden, aus dem Abschnitt Kunden geöffnet</p></figcaption></figure>

Eine Fortschrittsleiste (**Gesendete E-Mails: x/y**) zeigt den Fortschritt. Am Ende zeigt das Fenster, wie viele E-Mails gesendet wurden und wie viele fehlgeschlagen sind; klicken Sie auf **Schließen**. Schließen Sie das Fenster vor dem Senden, bleibt Ihre Nachricht erhalten, solange die Verarbeitungstätigkeit geöffnet bleibt.

Eine E-Mail geht an höchstens 100 Empfänger, und Sie können eine neue E-Mail erst starten, wenn Ihre vorherige gesendet wurde. Innerhalb von 24 gleitenden Stunden kann ein Nutzer höchstens 300 Empfänger anschreiben und eine Organisation 1.000. Erreichen Sie eine Grenze, lehnt Dastra den Versand ab und bittet Sie, es später erneut zu versuchen.

Jede aus der Verarbeitungstätigkeit gesendete E-Mail wird in ihrem **Aktivitätsverlauf** festgehalten: der Autor, der Betreff, die Anzahl der Empfänger sowie die Anzahl der gesendeten und fehlgeschlagenen E-Mails. Die Adressen und der Text der Nachricht werden dort nicht aufbewahrt.

***

{% hint style="info" %}
Sie können den Typ einer Verarbeitungstätigkeit ändern (von einer als Verantwortlicher angelegten zu einer als Auftragsverarbeiter angelegten und umgekehrt). Die Vorgehensweise finden Sie in den [häufig gestellten Fragen](faq.md#wie-andere-ich-den-typ-einer-verarbeitungstatigkeit-von-verantwortlicher-zu-auftragsverarbeiter-und-umgekehrt).

Wenn Sie eine Tätigkeit als Auftragsverarbeiter wieder in eine Tätigkeit als Verantwortlicher umwandeln, werden die damit verknüpften Kunden entfernt.
{% endhint %}

## Weiterführende Informationen

{% content-ref url="controller.md" %}
[Verzeichnis „Verantwortlicher“](controller.md)
{% endcontent-ref %}
