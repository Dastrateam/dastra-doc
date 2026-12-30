---
description: >-
  Schwärzen Sie Dokumente, die einer Betroffenenanfrage angehängt sind,
  direkt in Dastra, mit oder ohne KI-Unterstützung.
---

# Dokumente schwärzen

Bei der Bearbeitung einer Betroffenenanfrage müssen Sie dem Antragsteller oft Dokumente übermitteln: die Kopie eines Ausweises, einen Vertrag, einen Kontoverlauf, eine Kundenakte. Diese Dokumente enthalten fast immer vertrauliche Informationen, die nicht offengelegt werden dürfen: Daten Dritter, interne Vertragsbedingungen, namentlich genannte Referenzen.

Dastra enthält dafür ein Schwärzungswerkzeug direkt in der Anfrage. In der Oberfläche heißt es **Dateiverdeckung**.

***

## Das Schwärzungswerkzeug öffnen

Das Werkzeug öffnet sich über die Anhänge der Anfrage. Es akzeptiert PDF-, PNG- und JPEG-Dateien und hängt von Ihrem Tarif ab: Ist die Schwärzung nicht enthalten, erscheint die Schaltfläche nicht.

1. Öffnen Sie im Menü **Anfragen** den Eintrag **Anfragen** und dann die Anfrage, die Sie bearbeiten möchten.
2. Öffnen Sie im Abschnitt **Ausführung der Anfrage** den Tab **Anhänge**. Laden Sie bei Bedarf das Dokument hoch.
3. Klicken Sie in der Zeile der Datei auf das Symbol **Datensperrung**. Sie können auch die Dateivorschau öffnen und dort auf **Datensperrung** klicken.

Der Editor **Dateiverdeckung** öffnet sich mit dem Dokument.

<figure><img src="../../.gitbook/assets/dsr-request-processing-attachments.png" alt="Der Tab Anhänge einer Anfrage mit den Symbolen für Vorschau, Schwärzung, Download und Löschen in der Dateizeile"><figcaption><p>Die Anhänge der Anfrage, mit dem Schwärzungssymbol bei jeder kompatiblen Datei</p></figcaption></figure>

***

## Manuell schwärzen

Zeichnen Sie mit der Maus auf jeder Seite die Bereiche ein, die ausgeblendet werden sollen. Der Editor zeigt die Anzahl der Ausblendungen an und bietet diese Aktionen:

* **Ausblendung aufheben** löscht einen Bereich.
* **Letzte Ausblendung rückgängig machen** geht um einen Bereich zurück.
* **Ausblendungen auf der Seite entfernen** und **Alle Ausblendungen löschen** beginnen mit einer sauberen Seite von vorn.
* Mit den Schaltflächen für Zoom und Seitenwechsel lassen sich lange Dokumente leichter lesen.

<figure><img src="../../.gitbook/assets/caviardage-manuel.gif" alt="Manuelle Auswahl der Bereiche, die in einem Dokument ausgeblendet werden"><figcaption><p>Zeichnen Sie die zu schwärzenden Bereiche direkt auf das Dokument</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/requests-redaction-1.png" alt="Der Editor Dateiverdeckung mit dem Dokument, den geschwärzten Bereichen in Schwarz und der Werkzeugleiste"><figcaption><p>Der Editor Dateiverdeckung</p></figcaption></figure>

***

## Zwischen Dokumenten wechseln

Enthält die Anfrage mehrere PDF-, PNG- oder JPEG-Dateien, zeigt der Editor links in der Symbolleiste die Schaltflächen **Vorheriges Dokument** und **Nächstes Dokument** (Pfeile) und die Liste **Zu schwärzendes Dokument**. Die Liste nummeriert die Dokumente und lässt Sie nach Namen suchen. Diese Bedienelemente erscheinen nicht, wenn die Anfrage nur eine zu schwärzende Datei enthält, und sie sind inaktiv, während ein Dokument lädt, während die KI es analysiert und während die Datei gespeichert wird.

Hat das geöffnete Dokument nicht gespeicherte Schwärzungen, bittet Dastra Sie mit der Meldung „Ihre Schwärzungen in diesem Dokument wurden nicht gespeichert und gehen verloren. Das andere Dokument trotzdem öffnen?“ um Bestätigung. Jedes Dokument öffnet sich ohne Schwärzungen, mit einem Bereich **Automatische Schwärzung** im Ausgangszustand.

<figure><img src="../../.gitbook/assets/requests-redaction-5.png" alt="Die Symbolleiste des Editors mit den Schaltflächen Vorheriges Dokument und Nächstes Dokument und der geöffneten Liste Zu schwärzendes Dokument, die drei Dokumente nummeriert" width="500"><figcaption><p>Die Bedienelemente zum Wechseln des Dokuments</p></figcaption></figure>

***

## Mit KI schwärzen

Klicken Sie im Editor auf **Automatische Schwärzung**, um den Bereich **Automatische Schwärzung** rechts neben dem Dokument zu öffnen. Die KI analysiert das Dokument, findet personenbezogene Daten Dritter (Namen, Adressen, Kontaktdaten, Identifikationsnummern) und setzt Schwärzungsbereiche. Über die Sitzung hinaus werden keine Daten gespeichert. Der Text des Dokuments, per optischer Zeichenerkennung (OCR) extrahiert, wird blockweise an das KI-Modell gesendet: Er enthält von Natur aus personenbezogene Daten. Dastra protokolliert weder diesen Text noch die erkannten Werte, und die vorgeschlagenen Bereiche werden erst nach Ihrer Bestätigung gespeichert. Einzelheiten finden Sie unter [An das Modell übermittelte Daten](../general/ai-assistant/how-it-works.md#an-das-modell-ubermittelte-daten).

{% hint style="warning" %}
**Bleu-Angebot.** Die optische Zeichenerkennung und die Textanalyse werden von Mistral AI durchgeführt, nicht von Azure.
{% endhint %}

Der Bereich bleibt neben dem Dokument geöffnet: Sie können die Seite wechseln, zoomen und Bereiche zeichnen oder entfernen, während Sie die Analyse anpassen. Von oben nach unten bietet er:

* **Die Daten der betroffenen Person von der Anonymisierung ausnehmen**: standardmäßig ausgewählt, damit die Daten des Antragstellers lesbar bleiben.
* **Schwärzungsregeln**: die für diese Analyse berücksichtigten Regeln. Siehe [KI-Schwärzungsregeln](redaction-rules.md).
* **Nur für diese Schwärzung**, mit den beiden Feldern, die für das Dokument gelten:
  * **Individuelle Schulung**: eine zusätzliche Anweisung, zum Beispiel auch alle Firmennamen zu schwärzen.
  * **Weitere auszublendenen Ausdrücke**: bis zu 20 Ausdrücke, die überall ausgeblendet werden, wo sie vorkommen. Geben Sie einen Ausdruck ein und drücken Sie die Eingabetaste.
* **Regel speichern**, unter diesen beiden Feldern, macht daraus eine wiederverwendbare Regel.

Klicken Sie anschließend unten im Bereich auf **Automatische Schwärzung**. Der Bereich bleibt während der Analyse geöffnet, und seine Felder sind bis zu ihrem Ende inaktiv. Eine Benachrichtigung nennt die Anzahl der vorgeschlagenen Bereiche, zum Beispiel „3 Schwärzungsbereiche vorgeschlagen. Prüfen Sie sie vor dem Speichern.“ Findet die KI keine weiteren Daten Dritter, teilt sie das ebenfalls mit. Die Schaltfläche **Automatische Schwärzung** erscheint nur, wenn die KI-Schwärzung in Ihrem Tarif enthalten ist.

<figure><img src="../../.gitbook/assets/requests-redaction-2.png" alt="Der Editor Dateiverdeckung mit dem Bereich Automatische Schwärzung rechts neben dem Dokument: berücksichtigte Schwärzungsregeln sowie individuelle Anweisung und Ausdruck nur für diese Schwärzung"><figcaption><p>Der Bereich Automatische Schwärzung neben dem Dokument</p></figcaption></figure>

Die vorgeschlagenen Bereiche kommen zu denen hinzu, die bereits auf dem Dokument stehen: Entfernen Sie die irrtümlich erkannten und ergänzen Sie die, die die KI übersehen hat. Um eine Anweisung anzupassen, ändern Sie den Bereich und klicken Sie erneut auf **Automatische Schwärzung**: Die neuen Bereiche werden zu den vorherigen hinzugefügt. Um vor einem neuen Versuch mit einem leeren Dokument zu beginnen, klicken Sie zuerst auf **Alle Ausblendungen löschen**.

Schließen Sie den Bereich mit **Bereich schließen** (Kreuz) oder indem Sie in der Symbolleiste erneut auf **Automatische Schwärzung** klicken. Solange der Editor auf diesem Dokument geöffnet bleibt, behält der Bereich seine Einstellungen. Bei jedem Öffnen eines Dokuments, auch desselben nach dem Schließen des Editors, kehrt der Bereich in seinen Ausgangszustand zurück: Standardregeln und gemerkte Regeln, leere Felder.

<figure><img src="../../.gitbook/assets/caviardage-analyse-ia.gif" alt="KI-Analyse eines Dokuments und automatische Erkennung der Bereiche mit Kennungen Dritter"><figcaption><p>Die KI analysiert das Dokument und setzt die Schwärzungsbereiche, die Sie anschließend prüfen</p></figcaption></figure>

{% hint style="warning" %}
Das Ergebnis der KI ist ein Vorschlag, keine endgültige Entscheidung. Eine qualifizierte Person muss jeden Bereich prüfen und bestätigen, bevor das Dokument versendet wird.
{% endhint %}

***

## KI-Schwärzungsregeln

Um nicht für jedes Dokument dieselben Anweisungen neu eingeben zu müssen, speichern Sie sie als Schwärzungsregeln, die alle Nutzer des Mandanten teilen. Die berücksichtigten Regeln erscheinen im Abschnitt **Schwärzungsregeln** des Bereichs. Das Erstellen, die Rechte und die Verwaltung in den Einstellungen sind unter [KI-Schwärzungsregeln](redaction-rules.md) beschrieben.

***

## Die geschwärzte Datei speichern

Klicken Sie nach der Prüfung auf **Ausgeblendete Datei speichern**. Die Schaltfläche bleibt inaktiv, bis mindestens ein Bereich eingezeichnet ist. Der Schalter **Die Originaldatei löschen**, standardmäßig aktiviert, legt fest, was mit dem Original geschieht:

* Aktiviert: Die geschwärzte Datei ersetzt das Original endgültig, das Original wird gelöscht.
* Deaktiviert: Die geschwärzte Datei wird als neuer Anhang mit dem Suffix `-redacted` hinzugefügt, das Original bleibt erhalten.

Dastra bittet Sie vor dem Speichern um eine Bestätigung. Die Seiten werden zu Bildern abgeflacht: Der ausgeblendete Text existiert in der entstehenden Datei nicht mehr und lässt sich nicht extrahieren. Eine geschwärzte Datei zeigt den Hinweis **Anonymisierte Daten** mit der Anzahl der geschwärzten Bereiche.

Die geschwärzte Datei darf höchstens 50 MB groß sein. Darüber speichert Dastra nichts und zeigt „Die geschwärzte Datei würde 50 MB überschreiten und kann nicht gespeichert werden. Teilen Sie das Dokument vor dem Schwärzen in kleinere Dateien auf.“ Um eine große PDF-Datei aufzuteilen, siehe [Anhänge](process.md#anhange).

{% hint style="info" %}
Ein einfaches deckendes Rechteck über einem nicht abgeflachten PDF lässt sich umgehen und ist keine konforme Schwärzung. Das Abflachen zu einem Bild ist die von den Datenschutzbehörden empfohlene Methode.
{% endhint %}

***

## Bewährte Vorgehensweisen

* Prüfen Sie das geschwärzte Dokument vor dem Versand, um sicherzustellen, dass keine vertraulichen Informationen sichtbar sind.
* Deaktivieren Sie **Die Originaldatei löschen**, um das Original in der Anfrage zu behalten, zum Beispiel für Ihre Compliance-Dokumentation, sofern Ihre interne Richtlinie das Löschen nicht verlangt.
* Kombinieren Sie bei langen oder komplexen Dokumenten (mehrseitige Verträge, Kontoauszüge) die KI-Erkennung mit einer manuellen Prüfung Seite für Seite.
