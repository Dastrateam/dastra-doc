---
description: >-
  Interne und abschließende Audits eines Compliance-Projekts erstellen,
  durchführen und abschließen: Bewertung, Abweichungen, Budget für
  Abhilfemaßnahmen und Bericht.
---

# Audits

Die Phasen **Interne Prüfung** und **Abschlussprüfung** eines Projekts bewerten die Compliance zu einem bestimmten Zeitpunkt, intern oder mit externen Auditoren.

Ein Audit deckt ein Framework des Projekts ab. Die Auditoren bewerten jede Anforderung anhand der Kontrollen, Tests und Nachweise, die bereits im Projekt vorhanden sind. Anschließend wird das Audit mit einer Gesamtbewertung abgeschlossen.

<figure><img src="../../../.gitbook/assets/image-509.png" alt="Übersicht eines Projekts in der Phase Interne Prüfung mit der Checkliste des Assistenten" width="493"><figcaption></figcaption></figure>

## Was das Modul leistet

* Audits durchführen, intern oder extern, mit Standard-Frameworks (DSGVO, KI-Verordnung usw.) oder mit Ihren eigenen Frameworks.
* Anforderungen mit Compliance-Status oder mit Scores bewerten, je nach Bewertungsmethode des Frameworks.
* Schwerwiegende und geringfügige Nichtkonformitäten erkennen und die Abweichung vom Zielscore messen.
* Das Budget für Abhilfemaßnahmen Anforderung für Anforderung schätzen.
* Die Kontrollen, Tests und Nachweise, die das Projekt gesammelt hat, bei der Bewertung einsehen.
* Probleme, die an Tests festgestellt werden, melden und Korrekturaufgaben erstellen.
* Die Ergebnisse als XLSX, PDF, DOCX, JSON, HTML oder Markdown exportieren.

## Die Liste der Audits verwalten

Der Tab **Audits** des Projekts listet die Audits aller Frameworks auf. Das Badge **Aktiv** kennzeichnet das Audit, das für jedes Framework als aktuell definiert ist. Bei einem Framework mit Bewertungsmethode erscheint neben dem Compliance-Prozentsatz ein Score-Badge `x / Skala` (siehe [Bewertung und Abweichungen](#bewertung-und-abweichungen)).

<figure><img src="../../../.gitbook/assets/image-508.png" alt="Tab Audits eines Projekts mit der Liste der Audits und der Schaltfläche Neues Audit erstellen"><figcaption></figcaption></figure>

Das Menü **⋯** jeder Zeile bietet:

* **Exportieren**;
* **Bearbeiten**;
* **Audit aktivieren**: Das Audit wird zum aktuellen Audit seines Frameworks;
* **In den Papierkorb verschieben**, anschließend **Wiederherstellen** oder **Löschen**.

## Ein Audit erstellen

Erstellen Sie ein Audit im Compliance-Projekt, nicht im Modul Fragebögen.

{% columns %}
{% column %}
1. Öffnen Sie den Tab **Audits** des Projekts und klicken Sie auf **Neues Audit erstellen**. Sie können auch im **Überblick** des Projekts das Menü **⋯** einer Framework-Karte öffnen und **Neues Audit erstellen** wählen: Das Framework ist dann bereits ausgewählt.
2. Wählen Sie unter **Bitte wählen Sie ein zu prüfendes Framework aus.** das Framework. Die Liste zeigt für jedes Framework, ob bereits ein Audit läuft.
3. Füllen Sie die allgemeinen Informationen, die Audit-Phase und die Termine aus (Tabellen unten).
4. Wählen Sie die Optionen.
5. Klicken Sie auf **Bestätigen**. Die **Zusammenfassung des Audits** öffnet sich.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/image-510.png" alt="Dialogfenster zum Erstellen eines Audits mit Name, Auditoren, Phase und Terminen" width="339"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

Hat das Projekt kein Framework, zeigt Dastra **Kein Framework muss geprüft werden**: Fügen Sie dem Projekt zuerst ein Framework hinzu (siehe [Projektgestaltung](design.md)).

{% hint style="info" %}
Ein Audit außerhalb einer Audit-Phase zu erstellen, wird nicht empfohlen: Dastra zeigt eine Warnung an, blockiert Sie aber nicht. Die Auswahl von **Abschlussprüfung** als **Audit-Phase** löst eine ähnliche Warnung aus, solange sich das Projekt nicht in der Phase **Abschlussprüfung** befindet.
{% endhint %}

### Allgemeine Informationen

| Feld | Beschreibung |
| --- | --- |
| **Name** | Titel des Audits, zum Beispiel „Jährliches Compliance-Audit“. Pflichtfeld, höchstens 80 Zeichen. |
| **Zusammenfassung** | Kontext oder besonderer Umfang des Audits. Optional, höchstens 500 Zeichen. |
| **Auditoren** | Nutzer, die das Audit durchführen dürfen. Pflichtfeld. Stehen Sie nicht in dieser Liste, können Sie die Anforderungen nicht bewerten, auch wenn Sie der Inhaber der Organisation sind. |

### Audit-Phase und Termine

Die **Audit-Phase** gliedert das Audit und ermöglicht es, die Governance-Dashboards zu filtern. Sie ist unabhängig von der Projektphase.

| Phase | Verwendung |
| --- | --- |
| **Initiale Analyse** | Abgrenzung: Festlegung des Scopes, des Frameworks und der regulatorischen Anforderungen. Standardwert. |
| **Vorbereitung** | Organisation: Zuweisung der Kontrollen an die Auditoren und Planung der Interviews. |
| **Vorprüfung** | Probeaudit: Selbstbewertung, um Lücken vor der offiziellen Frist zu erkennen. |
| **Abschlussprüfung** | Abschluss: endgültige Bewertung, Schlussfolgerungen und offizieller Bericht. |

Tragen Sie das **Anfangsdatum** und die **Frist** ein, um das Audit zeitlich einzugrenzen. Beide Angaben sind Pflicht.

### Optionen

* **Möchten Sie die Ergebnisse eines früheren Audits speichern?**: Das Audit beginnt mit den Bewertungen eines bestehenden Audits, mit ihren Status, Kommentaren, Scores pro Dimension und dem Budget für Abhilfemaßnahmen. Das ist nützlich bei wiederkehrenden Audits oder um ein Audit zu wiederholen, dessen Kontrollen nicht zufriedenstellend waren. Wählen Sie dann das Audit aus, dessen Ergebnisse Sie wiederverwenden möchten.
* **Als aktives Audit definieren**: Das Audit fließt in die Verfolgungskennzahlen des Frameworks ein, darunter die Compliance-Quote, die im Projektüberblick angezeigt wird. Standardmäßig aktiviert.
* **Benachrichtigen Sie den Prüfer per E-Mail**: Sendet den bestimmten Auditoren eine Einladung. Geben Sie bei Bedarf einen **Inhalt der Nachricht** ein und lassen Sie **E-Mail sofort versenden** aktiviert, oder deaktivieren Sie die Option und wählen Sie ein Datum und eine Uhrzeit innerhalb der nächsten 3 Tage.

Die Währung des Budgets für Abhilfemaßnahmen wird beim Erstellen nicht gewählt: Standard ist EUR. Um sie zu ändern, klicken Sie in der Zusammenfassung des Audits auf **Bearbeiten** und legen Sie dann die **Budgetwährung** fest.

## Das Audit durchführen

Die **Zusammenfassung des Audits** bündelt Fortschritt, Ergebnisse und Team. Sie hat zwei Spalten.

| Bereich | Inhalt |
| --- | --- |
| Linke Spalte, Tab **Geprüfte Anforderungen (x/y)** | Der Framework-Baum mit dem Status jeder Anforderung. **Nach Status filtern** und **Nichtkonformitäten** grenzen die Liste ein. Die Schalter **Kommentare** und **Kosten** zeigen den Kommentar und das Budget für Abhilfemaßnahmen unter jeder Anforderung. |
| Linke Spalte, Tab **Fehlerprüfungen (n)** | Die Probleme, die Auditoren an Tests gemeldet haben (siehe [Einen Fehler an einem Test melden](#einen-fehler-an-einem-test-melden)). |
| Linke Spalte, Tab **Datenkartierung** | Ein Diagramm, als Radar oder als Balken, der Anforderungen der ersten oder zweiten Ebene: Abschlussrate, Compliance und validierte Kontrollen jeder Anforderung. |
| Rechte Spalte, oben | Der geprüfte Scope, der Titel, die Beschreibung, der Status und die Phase des Audits, die Termine und das Framework mit seiner Version. **Bearbeiten** öffnet die allgemeinen Informationen und die Budgetwährung. |
| **Fortschritt** | Der Fortschritt in Prozent und die Verteilung der Anforderungen (nicht geprüft, konform, teilweise konform, nicht konform, nicht zutreffend). Bei einer Bewertungsmethode ergänzt die Karte den **Compliance-Score**, das Zielbadge und den Durchschnitt jeder Dimension. Die Badges für schwerwiegende und geringfügige Nichtkonformitäten erscheinen, sobald es welche gibt. |
| **Budget für Abhilfemaßnahmen** | Der gesamte **Aufwand**, die **Implementierungskosten** und die **Laufenden Kosten** (pro Jahr) des Audits. Die Karte erscheint nur, wenn mindestens ein Budget eingetragen ist. |
| **Auditoren** | Die Auditoren mit der Anzahl der Bewertungen, die jeder abgeschlossen hat. Mit **Einen Prüfer hinzufügen** und **Den Prüfer entfernen** passen Sie das Team während des Audits an. |
| **Anhänge** | Die externen Nachweisdokumente, auf die alle Auditoren zugreifen können. |

<figure><img src="../../../.gitbook/assets/compliance-audits-2.png" alt="Rechte Spalte der Zusammenfassung eines Audits mit Bewertung mit Score, Ziel, Durchschnitten pro Dimension, Nichtkonformitäten und Budget für Abhilfemaßnahmen" width="317"><figcaption></figcaption></figure>

Mit den Schaltflächen für Aufgaben und Kommentare der Zusammenfassung verfolgen Sie das Audit gemeinsam mit anderen Nutzern, zum Beispiel um Korrekturaufgaben zu erstellen.

Die Schaltfläche **Das Audit abschließen** öffnet die Bewertung bei der ersten Anforderung, die noch zu bewerten ist. Ihr Menü bietet außerdem:

* **Das Audit erneut öffnen**: macht ein abgeschlossenes Audit wieder bearbeitbar;
* **Exportieren**;
* **Link kopieren**;
* **Audit archivieren**, anschließend **Wiederherstellen**, um es zurückzuholen. Das als aktuell definierte Audit kann nicht archiviert werden.

Sind Sie nicht als Auditor bestimmt, ist die Schaltfläche **Das Audit abschließen** gesperrt: Bitten Sie darum, in die Liste der **Auditoren** aufgenommen zu werden. Ein abgeschlossenes Audit wird schreibgeschützt angezeigt. Im Tab **Audits** öffnet sich seine Zusammenfassung mit gesperrter Schaltfläche **Das Audit abschließen**. **Das Audit erneut öffnen** macht es wieder bearbeitbar.

## Bewertung und Abweichungen

Wie die Anforderungen bewertet werden, hängt von der **Bewertungsmethode** des geprüften Frameworks ab. Das Audit verwendet diese Methode zusammen mit dem Ziel und den Schwellenwerten, die mit ihr definiert sind: Wie Sie sie festlegen, lesen Sie unter [Bewertungsmethode](../library/frameworks/scoring.md).

| Methode | Was der Auditor einträgt | Compliance-Score |
| --- | --- | --- |
| **Compliance-Status** | Ein Status pro Anforderung: **Konform**, **Teilweise konform**, **Nicht konform** oder **Nicht zutreffend**. | Ein Prozentsatz: konforme Anforderungen plus die Hälfte der teilweise konformen, geteilt durch die anwendbaren Anforderungen. |
| **CyberFundamentals (CyFun)** | Zwei Scores von 1 bis 5: **Dokumentation** und **Implementierung**. | Der auf 0,5 gerundete Durchschnitt der beiden Scores ist der Score der Anforderung. Der Audit-Score ist der Durchschnitt dieser Scores, von 5. |
| **Reifegrad** | Ein Score **Reifegrad**, von 0 bis 5. | Der Durchschnitt der Scores, von 5. |
| **Abdeckungsgrad** | Ein Score **Abdeckung**, von 0 bis 100 %. | Der Durchschnitt der Scores, von 100. |

Nicht zutreffende Anforderungen werden im Score nicht berücksichtigt.

### Ziel und Ergebnis

Bei einer Bewertungsmethode kann das Framework einen **Zielscore**, ein **Minimum der Schlüsselmaßnahmen** und ein **Minimum pro Kategorie** festlegen. Das Audit zeigt dann **Ziel {n} erreicht** oder **Ziel {n} nicht erreicht**. Fahren Sie mit der Maus über das Badge, um zu lesen, warum das Ziel verfehlt wurde:

* **Durchschnittlicher Score unter dem Ziel**;
* **Schlüsselmaßnahmen unter ihrem Minimum**;
* **Kategorien unter ihrem Minimum**;
* **Einige anwendbare Anforderungen sind noch nicht bewertet**.

Die Methode mit Status hat kein Ziel und kein Ergebnis.

### Nichtkonformitäten

Dastra stuft Nichtkonformitäten automatisch ein, während die Auditoren bewerten:

* Bei der Methode mit Status ist eine Anforderung mit **Nicht konform** eine Nichtkonformität. Eine Anforderung mit **Teilweise konform** ist keine;
* bei einer Bewertungsmethode ist eine Anforderung mit einem Score unter dem **Zielscore** eine Nichtkonformität. Bei einer **Schlüsselmaßnahme** gilt das **Minimum der Schlüsselmaßnahmen**, oder das Ziel, wenn dieses Minimum nicht definiert ist. Ohne **Zielscore** sind nur Schlüsselmaßnahmen unter dem **Minimum der Schlüsselmaßnahmen** Nichtkonformitäten. Ohne Ziel und ohne Minimum ist keine Anforderung eine Nichtkonformität.

Eine Nichtkonformität ist schwerwiegend, wenn die Anforderung eine Schlüsselmaßnahme ist, andernfalls geringfügig. Schlüsselmaßnahmen tragen im Baum das Badge **Schlüssel** und an der Anforderung den Hinweis **Schlüsselmaßnahme**.

Die Badges **{n} schwerwiegende** und **{n} geringfügige** erscheinen im Kopf der Bewertung und in der Zusammenfassung. In der Bewertung filtert ein Klick auf ein Badge den Baum.

## Die Anforderungen bewerten

Mit der Bewertung gehen Sie jede Anforderung des Frameworks durch, ohne die Audit-Seite zu verlassen.

| Bereich | Inhalt |
| --- | --- |
| Navigationsleiste | **Zurück** und **Weiter** wechseln zwischen den Anforderungen. Ein Pfeil springt zur nächsten noch nicht bewerteten Anforderung. Ein Zähler zeigt die Position an (zum Beispiel 1/31). |
| Linker Bereich | Der Framework-Baum, oben mit dem Statusfilter (siehe unten). |
| Mittlerer Bereich | Das Ziel der Anforderung, darunter die zugehörigen Kontrollen mit ihren Tests. Klicken Sie auf eine Kontrolle, einen Test oder einen Nachweis, um ihn in einem Seitenpanel zu öffnen, ohne die Bewertung zu verlassen. Jeder Test zeigt seine Nachweise: Dateien (Vorschau und Download), Links und, bei einem automatisierten Test, **Ergebnisse des automatisierten Tests**. Ein Test ohne Nachweis zeigt **Dieser Test enthält keine Nachweise.** |
| Rechter Bereich | Der Kopf des Audits, dann die Tabs **Bewertung**, **Aktivitätsverlauf**, **Audit** und **Framework**. |

<figure><img src="../../../.gitbook/assets/compliance-audits-1.png" alt="Bewertung eines Audits mit dem Framework-Baum, den Kontrollen und Tests, dem Kopf des Audits und dem Bewertungsformular"><figcaption></figcaption></figure>

### Kopf des Audits

Über den Tabs bündelt der Kopf:

* die Schaltfläche **Abschluss der Prüfung**, die aktiviert ist, wenn alle Anforderungen bewertet sind, mit der Anzahl der verbleibenden Anforderungen (siehe [Das Audit abschließen](#das-audit-abschliessen));
* die Schaltflächen für Aufgaben und Kommentare und, sobald ein Test gemeldet ist, eine Flaggenschaltfläche **Testfeststellungen**, die die Liste der Meldungen öffnet, ohne die Bewertung zu verlassen;
* den **Compliance-Score** (`x / Skala` bei einer Bewertungsmethode, sonst ein Prozentsatz) und das Ziel, mit einem Tooltip, der die Berechnung erläutert;
* die Anzahl der bewerteten Anforderungen („{assessed}/{total} Anforderungen bewertet“, dann **Alle Anforderungen bewertet**) und eine Verteilungsleiste;
* das gesamte **Budget für Abhilfemaßnahmen** und die Badges der Nichtkonformitäten.

<figure><img src="../../../.gitbook/assets/compliance-audits-3.png" alt="Kopf der Bewertung mit Score, Ziel, Fortschritt, Budget für Abhilfemaßnahmen und den Badges der Nichtkonformitäten" width="402"><figcaption></figcaption></figure>

### Die Anforderungen filtern

Der Statusfilter des Baums, **Alle (n)**, bietet **Zu bewerten**, **Nur Kommentar**, **Bewertet**, **Schwerwiegende Nichtkonformitäten**, **Geringfügige Nichtkonformitäten** und **Nicht zutreffend**. Jeder Eintrag zeigt die Anzahl der betroffenen Anforderungen.

<figure><img src="../../../.gitbook/assets/compliance-audits-5.png" alt="Statusfilter des Baums mit der Anzahl der Anforderungen pro Status" width="320"><figcaption></figcaption></figure>

### Die Bewertung eintragen

Füllen Sie nach der Analyse der Nachweise den Tab **Bewertung** aus. Das Formular speichert automatisch: Ein Indikator bestätigt das Speichern und zeigt den Namen des Auditors. Es bleibt auch nach der Entscheidung bearbeitbar.

1. Tragen Sie einen **Kommentar** ein (höchstens 5.000 Zeichen), der Ihre Einschätzung begründet. Ohne Status gespeichert, versetzt er die Anforderung in den Zustand **Nur Kommentar**.
2. Öffnen Sie bei Bedarf **Budget für Abhilfemaßnahmen** und füllen Sie **Aufwand (Personentage)**, **Implementierungskosten** und **Laufende Kosten** in der Währung des Audits aus. Der Block öffnet sich von selbst, wenn die Anforderung Abhilfemaßnahmen benötigt.
3. Entscheiden Sie über die Anforderung, je nach Methode des Frameworks:

{% tabs %}
{% tab title="Methode mit Status" %}
Wählen Sie einen der Status:

| Status | Bedeutung |
| --- | --- |
| **Konform** | Die vorgelegten Nachweise erfüllen die Anforderung vollständig. |
| **Teilweise konform** | Es gibt Nachweise, aber sie sind unzureichend oder unvollständig. |
| **Nicht konform** | Es gibt keine Nachweise, oder die Kontrolle gilt als unwirksam. |
| **Nicht zutreffend** | Die Anforderung betrifft nicht den Scope des Audits. |
{% endtab %}

{% tab title="Methode mit Bewertung" %}
Bewerten Sie jede Dimension: eine Schaltfläche pro Stufe für **Dokumentation**, **Implementierung** oder **Reifegrad**, ein Schieberegler für **Abdeckung**. Sind alle Dimensionen bewertet, wechselt die Anforderung in den Zustand **Bewertet**. Die Schaltfläche **Nicht zutreffend** nimmt die Anforderung aus dem Score heraus.

<figure><img src="../../../.gitbook/assets/compliance-audits-4.png" alt="Bewertungsformular einer bewerteten Anforderung mit den Stufen für Dokumentation und Implementierung und dem Budget für Abhilfemaßnahmen" width="402"><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}

Sobald über die Anforderung entschieden ist, erscheinen unter dem Formular zwei Schaltflächen: eine Papierkorb-Schaltfläche, die die Bewertung löscht, und **Zur nächsten**, die zur nächsten zu bewertenden Anforderung wechselt. Das Tastenkürzel Strg+Eingabe (Cmd+Eingabe auf dem Mac) bewirkt dasselbe.

Der Tab **Aktivitätsverlauf** zeigt die Bewertungen derselben Anforderung in den Audits desselben Projekts. Der Tab **Audit** ruft die Informationen des Audits in Erinnerung, einschließlich der **Budgetwährung**, und der Tab **Framework** die des Frameworks.

### Einen Fehler an einem Test melden

Sind die Nachweise eines Tests nicht zufriedenstellend, melden Sie dies dem Testinhaber, ohne die Bewertung zu blockieren.

{% columns %}
{% column %}
1. Suchen Sie im mittleren Bereich den Test und klicken Sie auf **Fehler melden**.
2. Wählen Sie unter **Strenge** den Schweregrad: **Niedrig**, **Mittel** (Standard) oder **Hoch**.
3. Beschreiben Sie unter **Bitte erläutern Sie das Problem unter Vorlage der entsprechenden Nachweise.**, was an den vorgelegten Nachweisen nicht stimmt. Der Kommentar ist optional, hilft dem Testinhaber aber, den Nachweis zu verbessern.
4. Klicken Sie auf **Erstellen Sie einen Fehlerbericht**.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-audit-findings-1.png" alt="Dialogfenster Fehler melden mit Schweregrad und Kommentar" width="420"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

Die Schaltfläche wird dann durch eine nach Schweregrad eingefärbte Flagge ersetzt. Fahren Sie mit der Maus darüber, um den Kommentar zu lesen oder die Meldung zu löschen. Ein Test kann pro Audit nur eine Meldung tragen.

Die Meldungen werden im Tab **Fehlerprüfungen** der Zusammenfassung des Audits gesammelt, mit Referenz, Test, Status und Schweregrad. Filtern Sie nach **Schweregrad des Fehlers** und markieren Sie dann Tests, um:

* **Tests ungültig machen**: Die gemeldeten Tests erhalten wieder den Status **Zu erledigen**. Dastra fragt dann, ob Sie eine Testkampagne erneut starten möchten, um deren Inhaber zu benachrichtigen, damit sie ihre Nachweise vor dem nächsten Audit aktualisieren;
* **Start einer Testkampagne**: erstellt direkt eine Kampagne mit den markierten Tests (siehe [Compliance-Überwachung](monitoring.md)).

<figure><img src="../../../.gitbook/assets/compliance-audit-findings-2.png" alt="Tab Fehlerprüfungen mit den gemeldeten Tests, ihrem Schweregrad und den Schaltflächen Tests ungültig machen und Start einer Testkampagne" width="600"><figcaption></figcaption></figure>

## Das Audit abschließen

Sind alle Anforderungen bewertet, wird die Schaltfläche **Abschluss der Prüfung** im Kopf der Bewertung verfügbar. Sie öffnet ein Dialogfenster, in dem Sie die **Abschließende Bewertung des Audits** eingeben (Pflichtfeld, höchstens 1.000 Zeichen). Dieser Text gibt eine Gesamteinschätzung zum Reifegrad des geprüften Scopes ab, hebt Beachtenswertes oder Erfolge hervor und kann Übersichtsdokumente enthalten, die aus dem Dateimanager angehängt werden.

Klicken Sie auf **Bestätigen**, um das Audit zu schließen.

{% hint style="warning" %}
Sobald das Audit abgeschlossen ist, können die einzelnen Bewertungen nicht mehr bearbeitet werden, es sei denn, Sie öffnen das Audit mit **Das Audit erneut öffnen** wieder.
{% endhint %}

## Die Ergebnisse nutzen

Das abgeschlossene Audit fließt in die Compliance-Verfolgung ein:

* der Compliance-Prozentsatz pro Framework erscheint im Projektüberblick und unter **Compliance** > **Statistiken**. Bei einer Bewertungsmethode zeigen die Framework-Karte und die Liste der Audits den Score `x / Skala`;
* die **Abschließende Bewertung des Audits** erscheint oben in der Zusammenfassung des Audits;
* nicht konforme oder teilweise konforme Anforderungen können mit Aufgaben nachverfolgt werden, die über die Aufgabenschaltfläche des Audits erstellt werden, bevor der nächste Überwachungszyklus beginnt.

<figure><img src="../../../.gitbook/assets/image-506.png" alt="Compliance-Prozentsatz pro Audit im Dashboard"><figcaption></figcaption></figure>

### Das Audit exportieren

Das Menü der Schaltfläche **Das Audit abschließen** und das Menü **⋯** der Liste der Audits bieten **Exportieren**. Wählen Sie das Format: XLSX, PDF, DOCX, JSON, HTML oder Markdown.

Für die Formate PDF, DOCX, HTML und Markdown legen drei Optionen den Inhalt des Berichts fest:

* **Kontrollen und Tests einbeziehen**, standardmäßig aktiviert;
* **Aktionsplan einbeziehen (verknüpfte Aufgaben)**, standardmäßig deaktiviert. Diese Option setzt das Recht voraus, Aufgaben zu lesen;
* **Budget einbeziehen**, standardmäßig aktiviert.

Der Bericht enthält die Abschnitte **Zusammenfassung**, **Nichtkonformitäten** (schwerwiegende, dann geringfügige), **Aktionsplan**, **Score nach Kategorie**, **Auditoren**, **Abschließende Bewertung des Audits**, **Bewertung der Anforderungen** und **Score nach Funktion**. Abschnitte, die für die Bewertungsmethode oder das Audit nicht zutreffen, entfallen.

Der Excel-Export eines bewerteten Audits enthält eine Spalte pro Bewertungsdimension mit dem Score jeder Anforderung sowie die Spalten des Budgets für Abhilfemaßnahmen.
