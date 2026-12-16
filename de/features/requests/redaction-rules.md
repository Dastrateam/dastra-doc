---
description: >-
  Speichern Sie Schwärzungsregeln, die der Mandant teilt, um dieselben
  Anweisungen auf jedes mit KI geschwärzte Dokument anzuwenden.
---

# KI-Schwärzungsregeln

Eine Schwärzungsregel speichert Anweisungen, die Sie sonst für jedes Dokument neu eingeben müssten. Regeln gehören zum Mandanten: Alle seine Nutzer, die die automatische KI-Schwärzung ausführen dürfen, sehen und wenden sie an, sodass jedes Dokument mit denselben Anweisungen geschwärzt wird. Sie gelten nur für die automatische KI-Schwärzung, nicht für von Hand gezeichnete Bereiche. Sie verwenden sie im Bereich, der unter [Dokumente schwärzen](redaction.md) beschrieben ist.

Eine Regel hat:

* einen **Namen**, bis zu 100 Zeichen, im Mandanten eindeutig, unabhängig von der Groß- und Kleinschreibung;
* eine **Individuelle Schulung**, bis zu 600 Zeichen;
* **Weitere auszublendenen Ausdrücke**, bis zu 20;
* die Einstellung **Standardmäßig anwenden**, Nutzern mit der Berechtigung **Erweiterte Konfiguration** vorbehalten.

Eine Regel enthält mindestens eine Anweisung oder einen Ausdruck. Ein Mandant enthält höchstens 50 Regeln.

## Die Regeln einer Schwärzung auswählen

Der Abschnitt **Schwärzungsregeln** des Bereichs listet die Regeln auf, die für die nächste Analyse berücksichtigt werden, mit dem Badge **Standard** bei den standardmäßig angewendeten.

* Bei jedem Öffnen eines Dokuments werden die Regeln mit **Standardmäßig anwenden** berücksichtigt. Sie können eine davon für das geöffnete Dokument entfernen: Sie kommt beim nächsten Öffnen eines Dokuments wieder.
* Um eine Regel hinzuzufügen, klicken Sie auf **Regeln hinzufügen** (Plus-Symbol) und wählen Sie die Regel in der Liste, die ihren Ersteller zeigt. Die Schaltfläche ist inaktiv, wenn bereits alle Regeln berücksichtigt werden.
* Klicken Sie auf den Namen einer berücksichtigten Regel, um ihre Anweisung, ihre Ausdrücke und ihren Ersteller zu sehen.
* **Regel entfernen** (Kreuz) nimmt die Regel aus dieser Schwärzung heraus, ohne sie zu löschen.
* Die Regeln, die Sie hinzufügen, werden für Sie in diesem Browser und für diesen Mandanten gemerkt: Sie werden beim Öffnen der folgenden Dokumente zusätzlich zu den Standardregeln wieder berücksichtigt. Eine Regel, die Sie im Bereich erstellen, wird ebenfalls gemerkt. Das Entfernen einer von Ihnen hinzugefügten Regel vergisst sie.
* **Zurücksetzen** berücksichtigt nur die Standardregeln, auch die, die Sie entfernt hatten, vergisst die gemerkten Regeln und leert die Felder **Individuelle Schulung** und **Weitere auszublendenen Ausdrücke**. Es ändert weder das Kontrollkästchen **Die Daten der betroffenen Person von der Anonymisierung ausnehmen** noch die Bereiche auf dem Dokument.

Ohne berücksichtigte Regel stützt sich die Analyse nur auf die Anweisungen des Dokuments. Hat der Mandant noch keine Regel, weist der Abschnitt darauf hin: Erstellen Sie eine, um zu beginnen.

## Eine Regel aus dem Bereich erstellen

1. Geben Sie die Anweisungen in **Individuelle Schulung** und **Weitere auszublendenen Ausdrücke** ein, führen Sie die Analyse aus und passen Sie sie an, bis das Ergebnis Ihnen zusagt.
2. Klicken Sie auf **Regel speichern**. Die Schaltfläche bleibt inaktiv, solange beide Felder leer sind und wenn der Mandant bereits 50 Regeln enthält.
3. Geben Sie im Fenster **Neue Schwärzungsregel**, das mit Ihren Anweisungen vorausgefüllt ist, den **Namen** der Regel ein. Korrigieren Sie bei Bedarf die Anweisung und die Ausdrücke. Wenn Sie die Berechtigung **Erweiterte Konfiguration** haben, wählen Sie **Standardmäßig anwenden** aus, damit die Regel für alle Nutzer bei jeder Schwärzung berücksichtigt wird.
4. Klicken Sie auf **Speichern**.

Die Benachrichtigung „Die Regel wurde erstellt.“ erscheint. Die Regel wird für die aktuelle Schwärzung berücksichtigt und für Ihre nächsten Dokumente gemerkt, die beiden Felder des Bereichs werden geleert, und die bereits gezeichneten Bereiche ändern sich nicht. Ist der Name bereits vergeben oder sind Anweisung und Ausdrücke beide leer, bleibt das Fenster offen und zeigt den Fehler unter dem betroffenen Feld.

<figure><img src="../../.gitbook/assets/requests-redaction-3.png" alt="Das Fenster Neue Schwärzungsregel mit dem Namen, der Anweisung, den Ausdrücken und dem Kontrollkästchen Standardmäßig anwenden" width="500"><figcaption><p>Das Fenster zum Erstellen einer Regel</p></figcaption></figure>

## Eine Regel bearbeiten oder löschen

Klicken Sie im Bereich rechts neben einer berücksichtigten Regel auf **Regel bearbeiten** (Stift). Das Fenster **Regel bearbeiten** zeigt den Ersteller der Regel. Eine Änderung gilt für die künftigen Schwärzungen aller Nutzer des Mandanten.

Um die Regel zu löschen, klicken Sie unten in diesem Fenster auf **Regel löschen** und bestätigen Sie. Die Regel wird bei künftigen Schwärzungen nicht mehr vorgeschlagen; bereits geschwärzte Dateien bleiben unverändert.

Ihre Rechte hängen von Ihrer Rolle ab:

| | Nutzer, der die KI-Schwärzung ausführen darf | Derselbe Nutzer mit der Berechtigung **Erweiterte Konfiguration** |
| --- | --- | --- |
| Jede Regel sehen und anwenden | Ja | Ja |
| Eine Regel erstellen | Ja | Ja |
| Eine Regel bearbeiten oder löschen | Die eigenen Regeln | Jede Regel |
| **Standardmäßig anwenden** auswählen | Nein, das Kontrollkästchen erscheint nicht | Ja |

Inhaber der Organisation haben diese Rechte in jedem Mandanten. Eine Schaltfläche für eine Aktion, die Sie nicht ausführen dürfen, wird nicht angezeigt.

## Die Bibliothek in den Einstellungen verwalten

Nutzer mit der Berechtigung **Erweiterte Konfiguration** finden alle Regeln des Mandanten in den Einstellungen: Abschnitt **Prozess**, **Anfragen**, Bereich **KI-Schwärzungsregeln**. Der Bereich erscheint nur, wenn Ihr Tarif die Dateischwärzung und die automatische KI-Schwärzung enthält. Im Bereich bietet das Hilfesymbol des Abschnitts **Schwärzungsregeln** mit dieser Berechtigung den Link **Schwärzungsregeln verwalten**, der diesen Bereich in einem neuen Tab öffnet.

Oben im Bereich wird die Anzahl der Regeln mit dem Limit angezeigt, zum Beispiel „3 Regeln von 50“, neben der Schaltfläche **Regel hinzufügen**. Jede Zeile zeigt:

* den Namen der Regel, mit dem Badge **Standardmäßig anwenden**, wenn sie angewendet wird;
* die Vorschau der Anweisung oder **Keine Anweisung**;
* den Ersteller, mit der Angabe **Erstellt von**;
* die Anzahl der Ausdrücke;
* die Schaltflächen **Bearbeiten** und **Löschen**.

Die Regeln sind nach Namen sortiert. Gibt es noch keine Regel, öffnet die Schaltfläche **Erste Regel erstellen** das Fenster zum Erstellen. Bei 50 Regeln sind die Schaltflächen zum Erstellen inaktiv: Löschen Sie eine Regel, um eine neue hinzuzufügen.

<figure><img src="../../.gitbook/assets/requests-redaction-4.png" alt="Der Bereich KI-Schwärzungsregeln der Einstellungen für Anfragen mit der Liste der Regeln, ihren Badges und ihren Schaltflächen" width="485"><figcaption><p>Die Regelbibliothek in den Einstellungen für Anfragen</p></figcaption></figure>

## Was die KI berücksichtigt

* Die Ausdrücke jeder berücksichtigten Regel und die des Dokuments werden im Text gesucht, und jedes gefundene Vorkommen wird zu einem vorgeschlagenen Bereich. Ein Ausdruck, der in mehreren Regeln oder in einer Regel und in den Feldern des Dokuments vorkommt, wird unabhängig von der Groß- und Kleinschreibung nur einmal gesucht: Er erzeugt keine doppelten Bereiche.
* Die Anweisungen der berücksichtigten Regeln, dann die des Dokuments, werden gemeinsam an die KI gesendet. Die Grenzen für Zeichen und Ausdrücke gelten für jede Regel und für die Felder des Dokuments getrennt, nicht für ihre Summe.
* Eine geänderte Regel gilt ab der nächsten Analyse für alle Nutzer.
* Das Audit-Protokoll hält das Erstellen, Ändern und Löschen einer Regel mit ihrem Namen fest, niemals ihre Anweisung oder ihre Ausdrücke, die personenbezogene Daten enthalten können. Sie bleiben für die Nutzer sichtbar, die die KI-Schwärzung ausführen dürfen.
