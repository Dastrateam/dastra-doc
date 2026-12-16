---
description: Erfahren Sie, wie Sie Fragebögen und DSFA mit Dastra durchführen.
---

# Fragebögen

Mit dem Fragebogenmodul von Dastra erfassen Sie die Informationen, die Sie für Ihre Compliance benötigen: DSFA, Fragebögen für Auftragsverarbeiter, Compliance-Fragebögen, Transfer Impact Assessments und mehr.

Um das Modul zu öffnen, klicken Sie im linken Menü auf **Fragebögen**. Das Menü bietet drei Einträge:

* **Vorlagen**: die Vorlagen, die Sie erstellen, importieren oder aus der Bibliothek installieren;
* **Alle Fragebögen**: die Antworten auf alle im Mandanten geplanten Fragebögen;
* **Meine Fragebögen**: die Fragebögen, die an Sie gerichtet sind, als Befragter oder als Genehmiger.

## Einen an Sie gerichteten Fragebogen beantworten

Wenn Sie Befragter oder Genehmiger sind, öffnen Sie **Fragebögen** > **Meine Fragebögen**. Die Liste zeigt nur die an Sie gerichteten Fragebögen mit Frist, Befragten, Status und Bearbeitungsgrad. Ein Fragebogen nach Ablauf der Frist trägt das Badge **Abgelaufen**.

1. Filtern Sie mit den Tabs über der Liste nach Status: **Alle**, **Validierung ausstehend**, **Validiert** oder **Abgelaufen**.
2. Klicken Sie auf eine Zeile, um den Fragebogen zu öffnen und zu beantworten.
3. Wenn Sie alle erforderlichen Fragen beantwortet haben, schließen Sie den Fragebogen ab. Er geht dann an seine Genehmiger: siehe [Einen Fragebogen validieren](validate.md).

Das Menü einer Zeile bietet je nach Ihren Berechtigungen außerdem **Teilen**, **Exportieren** und **Den Fragebogen abbrechen**. Fragebögen, die Sie in den Papierkorb verschieben, erscheinen, wenn Sie **Papierkorb anzeigen** aktivieren, wie unter [Einen Fragebogen oder eine Vorlage löschen](delete.md) beschrieben.

### Im Fragebogen navigieren

Die Antwortseite passt sich der Breite Ihres Browserfensters an, mit vier Layouts: Smartphone (unter 768 px), Tablet (768 bis 991 px), Laptop (992 bis 1.437 px) und großer Bildschirm (ab 1.438 px). Sie sieht für interne und externe Befragte gleich aus. Die Fragen des aktuellen Abschnitts erscheinen direkt unter der Symbolleiste, ohne einen Informationsblock, an dem Sie zuerst vorbeiscrollen müssen.

<figure><img src="../../.gitbook/assets/questionnaires-answer-1.png" alt="Antwortseite eines Fragebogens auf einem Laptop-Bildschirm mit der Symbolleiste, den Avataren eines anderen Befragten, der Abschnittsspalte und den Fragen"><figcaption><p>Die Antwortseite auf einem Laptop-Bildschirm, mit einem anderen anwesenden Befragten</p></figcaption></figure>

{% columns %}
{% column %}
* **Symbolleiste**: Sie bleibt oben auf der Seite sichtbar, während Sie durch die Fragen scrollen. Auf einem Laptop oder großen Bildschirm zeigt sie links den Fortschrittsbalken mit der Anzahl der fehlenden erforderlichen Antworten. Rechts zeigt sie den Status der automatischen Speicherung, die anderen anwesenden Personen, die Schaltfläche **Details** und die Schaltfläche zum Abschließen.
* **Abschnitte**: Auf einem Laptop oder großen Bildschirm bleibt die Abschnittsspalte links neben den Fragen. Auf einem Tablet oder Smartphone ersetzt sie eine Abschnittsauswahl links in der Symbolleiste. Sie zeigt die Position des aktuellen Abschnitts von der Gesamtzahl der Abschnitte (zum Beispiel 3/12) und seinen Namen. Klicken Sie darauf, um das vollständige Inhaltsverzeichnis zu öffnen, in dem Sie einen Abschnitt oder eine Frage auswählen.
* **Schwebende Navigation**: Unter den Fragen bietet eine Leiste **Zurück** und **Weiter**, um von einem Abschnitt zum anderen zu wechseln. Die Position des Abschnitts (zum Beispiel 3/12) öffnet die Liste der Abschnitte, und die Schaltfläche **Abschließen** steht daneben.
* **Fragebogendetails**: Die Schaltfläche **Details** öffnet das Panel **Fragebogendetails**, das standardmäßig geschlossen ist. Es fasst die zweitrangigen Informationen zusammen: Status und Anzahl der Korrekturen, verknüpftes Objekt, Erstellungsdatum, Frist, Genehmiger oder den Hinweis **Keine Validierungsphase** und Befragte. Auf einem großen Bildschirm steht es rechts neben den Fragen und schiebt sie beiseite; darunter öffnet es sich als Seitenleiste über der Seite. Auf einem Tablet oder Smartphone enthält es außerdem den Fortschritt und den Status der automatischen Speicherung.
{% endcolumn %}

{% column %}
<figure><img src="../../.gitbook/assets/questionnaires-answer-2.png" alt="Antwortseite eines Fragebogens auf einem Smartphone mit der Abschnittsauswahl und der schwebenden Navigationsleiste" width="390"><figcaption><p>Die Antwortseite auf einem Smartphone</p></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

Die Fragen werden im einfachen Modus angezeigt. Unter jeder Frage blenden Schaltflächen die Anmerkungen (für interne Nutzer), die Anhänge und die Begründung ein. Die Begründung ist standardmäßig eingeblendet, wenn sie erforderlich oder bereits ausgefüllt ist, und die Anhänge und Anmerkungen, wenn die Frage bereits welche hat.

Das Menü der Schaltfläche zum Abschließen bietet **Exportieren** und **Importieren** für Ihre Antworten, nur wenn Sie alle Fragen des Fragebogens sehen können. **Exportieren** erscheint nur, wenn die Vorlage den Export durch Befragte erlaubt. Die Schaltfläche zum Abschließen ist deaktiviert, solange eine erforderliche Frage unbeantwortet ist, wenn die Frist abgelaufen ist und wenn die Antwort keine Antworten mehr annimmt oder Sie nicht zu ihren Befragten gehören.

### Mit mehreren Befragten antworten

Ist ein Fragebogen an mehrere Befragte gerichtet, Dastra-Nutzer oder externe Befragte, sieht jeder von ihnen, wer gleichzeitig daran arbeitet.

* **Wer da ist**: Die Symbolleiste zeigt die Avatare der anderen Personen, die gerade im Fragebogen sind, höchstens drei, gefolgt von der Anzahl der weiteren Personen. Fahren Sie darüber, um **Antworten ebenfalls** anzuzeigen, oder klicken Sie darauf, um die Liste der aktiven Personen mit Name und Abschnitt zu öffnen. Der Link **Anmelden** öffnet diesen Abschnitt. Unter dem Titel eines Abschnitts nennt eine Zeile die anderen Personen darin, zum Beispiel „Marie ist ebenfalls in diesem Abschnitt“. Dieselben Avatare erscheinen auf der Abschnittskarte im Inhaltsverzeichnis. Ein Befragter ohne Namen, der nur per E-Mail eingeladen wurde, erscheint als **Externer Befragter**.
* **Antworten der anderen**: Die Antworten, die sie speichern, erscheinen auf Ihrem Bildschirm, ohne dass die Seite neu geladen wird. Haben Sie an derselben Frage eine noch nicht gespeicherte Änderung, bleibt Ihre Änderung erhalten und wird nach der üblichen Verzögerung gespeichert.
* **Abschluss**: Schließt ein anderer Befragter den Fragebogen ab, teilt Ihnen eine Meldung mit, wer es war und dass der Fragebogen keine Antworten mehr annimmt. Klicken Sie auf **Aktualisieren**, um die Seite des abgeschlossenen Fragebogens zu öffnen.

Nur der Name und der Avatar der Befragten werden mit den anderen geteilt. Es wird keine E-Mail-Adresse angezeigt.

## Eine Vorlage erstellen

{% content-ref url="templates/README.md" %}
[Eine Fragebogenvorlage erstellen](templates/README.md)
{% endcontent-ref %}

Die Anzahl der Vorlagen hängt von Ihrem Abonnement ab: siehe [Credits und Kontingente](../../getting-started/setup/key-concepts.md#credits-und-kontingente).

## Einen Fragebogen planen

{% content-ref url="schedule.md" %}
[Einen Fragebogen planen](schedule.md)
{% endcontent-ref %}

## Fragebögen überwachen

{% content-ref url="monitor.md" %}
[Fragebögen überwachen](monitor.md)
{% endcontent-ref %}

## Einen Fragebogen validieren

{% content-ref url="validate.md" %}
[Einen Fragebogen validieren](validate.md)
{% endcontent-ref %}

## Einen Bericht exportieren

{% content-ref url="export.md" %}
[Einen Bericht exportieren](export.md)
{% endcontent-ref %}

## Fragebogentypen

{% content-ref url="types/README.md" %}
[Fragebogentypen](types/README.md)
{% endcontent-ref %}

## Einen Fragebogen mit KI übersetzen

{% content-ref url="translate.md" %}
[Einen Fragebogen mit KI übersetzen](translate.md)
{% endcontent-ref %}

## Einen Fragebogen oder eine Vorlage löschen

{% content-ref url="delete.md" %}
[Einen Fragebogen oder eine Vorlage löschen](delete.md)
{% endcontent-ref %}

## Häufig gestellte Fragen

{% content-ref url="faq.md" %}
[Häufig gestellte Fragen](faq.md)
{% endcontent-ref %}

## Weiterführende Informationen

{% content-ref url="../risks/README.md" %}
[Risikomanagement](../risks/README.md)
{% endcontent-ref %}
