---
description: >-
  Fügen Sie Ihrem Trust Center den Tab Verarbeitungsverzeichnis hinzu und
  wählen Sie, welche Verarbeitungstätigkeiten er veröffentlicht: alle
  veröffentlichten, solche mit Bedingungen oder eine Auswahl.
---

# Verarbeitungsverzeichnis

Diese Funktion fügt dem Portal einen Tab **Verarbeitungsverzeichnis** hinzu. Sie richtet sich an die Personen, die das Trust Center konfigurieren, und erfordert die Funktion [Verarbeitungsverzeichnis](../../ropa/README.md) in Ihrem Abonnement.

## Den Tab aktivieren

Aktivieren Sie im Abschnitt **Konfiguration** der Bearbeitungsseite das Kontrollkästchen **Verarbeitungsverzeichnis**. Der Abschnitt **Verarbeitungstätigkeiten** wird dann weiter unten auf der Seite freigeschaltet, mit der Auswahl der veröffentlichten Verarbeitungstätigkeiten. Siehe [Startseite und allgemeine Konfiguration](home.md).

## Die veröffentlichten Verarbeitungstätigkeiten auswählen

Wählen Sie im Abschnitt **Verarbeitungstätigkeiten** einen von drei Modi. Jedes Trust Center hat seine eigene Einstellung: Zwei Trust Center derselben Organisationseinheit können unterschiedliche Verarbeitungstätigkeiten veröffentlichen.

| Modus | Veröffentlichte Verarbeitungstätigkeiten |
| --- | --- |
| **Alle aktiven Verarbeitungen veröffentlichen** | Jede Verarbeitungstätigkeit mit dem Status **Veröffentlicht**. Das ist der Modus eines Trust Centers, das nie eingerichtet wurde. |
| **Nur Verarbeitungen veröffentlichen, die diese Bedingungen erfüllen** | Die Verarbeitungstätigkeiten, die die von Ihnen festgelegten Bedingungen erfüllen. |
| **Nur die unten ausgewählten Verarbeitungen veröffentlichen, unabhängig von ihrem Status** | Die Verarbeitungstätigkeiten, die Sie einzeln auswählen, Entwürfe eingeschlossen. |

Ein Wechsel des Modus ersetzt die aktuelle Einstellung: Die Bedingungen oder die ausgewählten Verarbeitungstätigkeiten gehen verloren.

<figure><img src="../../../.gitbook/assets/trust-center-ropa-1.png" alt="Abschnitt Verarbeitungstätigkeiten mit dem Modus für Bedingungen, zwei Bedingungen (Status und Typ) und dem Feld mit der Anzahl der veröffentlichten Verarbeitungstätigkeiten" width="994"><figcaption><p>Der Modus für Bedingungen und das Feld, das die veröffentlichten Verarbeitungstätigkeiten zählt</p></figcaption></figure>

### Nach Bedingungen veröffentlichen

Wenn Sie diesen Modus wählen, erscheint eine erste Bedingung: **Status** **Gleichwertig mit** **Veröffentlicht**. Ändern Sie sie oder ergänzen Sie sie:

1. Wählen Sie unter **Bitte wählen Sie ein Feld aus** die Spalte, die verglichen werden soll. Die Felder sind die Spalten des Verarbeitungsverzeichnisses.
2. Wählen Sie den Operator, dann den Wert.
3. Klicken Sie auf **Eine Bedingung hinzufügen**, um eine hinzuzufügen, oder auf **Eine Gruppe von Bedingungen hinzufügen**, um mehrere Bedingungen zu gruppieren.
4. Klicken Sie links neben den Bedingungen auf die Schaltfläche **Und**, um zu **Oder** zu wechseln, und umgekehrt. Das Trennzeichen gilt für alle Bedingungen der Gruppe: Um **Und** und **Oder** zu kombinieren, verwenden Sie eine Gruppe von Bedingungen.

Ein Trust Center akzeptiert höchstens 10 Bedingungen. Solange eine Bedingung unvollständig ist, erscheint das Feld mit der Anzahl der veröffentlichten Verarbeitungstätigkeiten nicht.

Zum Beispiel veröffentlicht **Status** **Gleichwertig mit** **Veröffentlicht**, dann **Und** **Typ** **Gleichwertig mit** **Auftragsverarbeiter** nur die veröffentlichten Verarbeitungstätigkeiten, die Sie als Auftragsverarbeiter durchführen.

{% hint style="warning" %}
Die Bedingungen ersetzen die Regel zum Status. Löschen Sie die Bedingung zum **Status**, werden die Entwürfe unter den Verarbeitungstätigkeiten veröffentlicht, die die anderen Bedingungen erfüllen.
{% endhint %}

### Eine Auswahl veröffentlichen

Wenn Sie diesen Modus wählen, erscheint das Feld **Verarbeitungen**. Wählen Sie die Verarbeitungstätigkeiten aus, die veröffentlicht werden sollen: Ihr Status spielt keine Rolle. Solange keine ausgewählt ist, ist das Verzeichnis leer.

### Ein Trust Center pro Kunde

Ein Auftragsverarbeiter kann ein Trust Center pro Kunde einrichten, die jeweils ihre eigenen Verarbeitungstätigkeiten veröffentlichen. Um nur die Verarbeitungstätigkeiten zu veröffentlichen, die für einen Kunden durchgeführt werden, verknüpfen Sie sie auf zwei Arten mit diesem Kunden:

* Wählen Sie sie einzeln mit dem Auswahlmodus aus;
* oder geben Sie ihnen ein Tag, das für den Kunden spezifisch ist, und fügen Sie dann im Modus für Bedingungen eine Bedingung zum Feld **Tags** mit dem Tag des Kunden hinzu.

### Die Anzahl der veröffentlichten Verarbeitungstätigkeiten prüfen

Unter der Einstellung zeigt ein Feld live an, wie viele Verarbeitungstätigkeiten die Einstellung veröffentlicht, zum Beispiel „12 Verarbeitungen werden veröffentlicht“. Es aktualisiert sich bei jeder Änderung, noch vor dem Speichern. Prüfen Sie es, bevor Sie das Trust Center speichern oder veröffentlichen.

## Umfang und Anzeige

Unabhängig vom Modus enthält das Verzeichnis nur die Verarbeitungstätigkeiten, die zur Organisationseinheit des Trust Centers oder zu einer ihrer untergeordneten Einheiten gehören. Eine Verarbeitungstätigkeit, die die Einstellung nicht veröffentlicht, bleibt auch mit ihrer direkten Adresse unerreichbar.

Auf der öffentlichen Seite erhalten Besucher beim Verzeichnis außerdem einen Filter **Organisationseinheit**, wenn die Einheit des Trust Centers untergeordnete Einheiten hat. Er bietet nur die Einheit des Trust Centers und ihre untergeordneten Einheiten an.
