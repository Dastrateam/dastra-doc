---
description: >-
  Konfigurieren Sie die Tests, bewerten Sie die Risiken, weisen Sie Inhaber zu
  und automatisieren Sie die Sammlung von Nachweisen.
---

# Projektimplementierung

In der Phase **Implementierung** konfigurieren Sie die Kontrollen, legen fest, wie sie überprüft werden, und bereiten die Sammlung von Nachweisen vor. Das Projekt verfügt bereits über die Frameworks, Kontrollen, Tests und Risiken, die in der Konzeptionsphase importiert wurden (siehe [Projektgestaltung](design.md)).

## Status der Tests

{% columns %}
{% column %}
Standardmäßig haben alle Tests des Projekts das Ergebnis **Nachweis fehlt**: Die Kontrolle existiert und der Test ist definiert, aber es wurde noch kein Nachweis erbracht oder gesammelt.

Solange sich das Projekt nicht in der Phase **Überwachung** befindet, wird davon abgeraten, Nachweise zu ändern oder zu bestätigen: Dastra zeigt eine Warnung an, ohne Sie zu blockieren.

Der Tab **Kontext** der Testdetails zeigt, woher der Test stammt: das **Projekt** (Name, Status, Beschreibung und **Frameworks**) und seinen **Scope**.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/image-458.png" alt="Details eines Projekttests mit dem Ergebnis Nachweis fehlt" width="497"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Compliance-Tests konfigurieren

Jede Kontrolle lässt sich mithilfe eines oder mehrerer Tests überprüfen. Ein Test legt fest:

* ein Überprüfungsverfahren;
* eine Häufigkeit (zum Beispiel monatlich, vierteljährlich oder jährlich);
* einen Inhaber.

Ein Test ist manuell, wenn er eine menschliche Handlung und Nachweise erfordert, oder automatisiert, über einen Dastra-Konnektor oder einen benutzerdefinierten Konnektor.

<figure><img src="../../../.gitbook/assets/image-459.png" alt="Installation eines Konnektors für einen Test" width="462"><figcaption></figcaption></figure>

### Einen Test duplizieren

Öffnen Sie im Tab **Kontrollen** des Projekts eine Kontrolle: Die Tabelle **Tests (n)** listet ihre Tests auf. Das Menü **⋯** eines Tests bietet **Duplizieren** neben **Die Beziehung löschen**.

**Duplizieren** erstellt eine Kopie des Tests, die mit derselben Kontrolle verknüpft ist. Die Kopie übernimmt Name, Beschreibung, Typ, Häufigkeit, Inhaber und Bibliothekstest des Originals und erhält eine neue Referenz. Benennen Sie sie bei Bedarf um. Damit wiederholen Sie zum Beispiel denselben Test für mehrere Anwendungen.

<figure><img src="../../../.gitbook/assets/compliance-implement-1.png" alt="Das Menü ⋯ eines Tests im Fenster der Kontrolle mit den Aktionen Duplizieren und Die Beziehung löschen" width="954"><figcaption></figcaption></figure>

## Status und Ausschluss einer Kontrolle

Jede Kontrolle des Projekts hat einen **Status der Überprüfung**, den Sie in der Liste des Tabs **Kontrollen** oder im Fenster der Kontrolle ändern können:

| Status | Bedeutung |
| --- | --- |
| **Nicht umgesetzt** | Die Kontrolle ist identifiziert, aber noch nicht eingerichtet. Das ist der Status der Kontrollen, die aus einem Framework zum Projekt hinzugefügt werden. |
| **Implementiert** | Die Kontrolle ist eingerichtet. Sie gilt als bestätigt, wenn alle ihre Tests bestanden sind. |
| **Ausgeschlossen** | Die Kontrolle gilt für das Projekt nicht. |

Um eine Kontrolle auszuschließen, wählen Sie **Ausgeschlossen**: Der Dialog **Den Ausschluss von der Kontrolle begründen** öffnet sich. Geben Sie den Grund im Feld **Bitte erläutern Sie, warum diese Kontrolle ausgeschlossen werden sollte.** ein (höchstens 2.000 Zeichen). Die Begründung ist optional, wird aber empfohlen. Sie wird an der Kontrolle und bei Audits angezeigt. Sie wird in die Anwendungserklärung übernommen, in der eine ausgeschlossene Kontrolle als nicht anwendbar gekennzeichnet wird (siehe [Compliance-Überwachung](monitoring.md)).

Eine ausgeschlossene Kontrolle wird nicht mehr bewertet: Bei einem Audit wird statt ihrer Tests die Begründung angezeigt. Wird eine ausgeschlossene Kontrolle in einer Sammelaktion erneut zum Projekt hinzugefügt, steht sie wieder auf **Nicht umgesetzt**: Setzen Sie sie auf **Implementiert**, sobald sie eingerichtet ist.

<figure><img src="../../../.gitbook/assets/compliance-project-control-exclusion-1.png" alt="Dialog Den Ausschluss von der Kontrolle begründen mit dem Erklärungsfeld" width="700"><figcaption></figcaption></figure>

## Allen Kontrollen und Tests einer Anforderung einen Inhaber zuweisen

In der Registerkarte **Anforderungen** des Projekts öffnet die Nutzerschaltfläche rechts neben einer Anforderung den Dialog **Weisen Sie allen Kontrollen und Tests einen Inhaber zu**. Nutzen Sie ihn zu Beginn der Implementierung, vor dem Checklistenschritt **Zuweisung von Inhabern zu Tests**.

1. Klicken Sie auf die Schaltfläche der betreffenden Anforderung. Die Aktion gilt für die Anforderung und ihre Unteranforderungen.
2. Wählen Sie unter **Wählen Sie einen Nutzer aus, der als Inhaber zugewiesen werden soll** die Person aus.
3. Schalten Sie **Bestehende Zuweisungen für Inhaber überschreiben** ein, wenn Sie die bereits festgelegten Inhaber ersetzen möchten. Andernfalls werden nur Elemente ohne Inhaber ausgefüllt.
4. Klicken Sie auf **Bestätigen**.

Dafür ist Schreibzugriff auf die operative Compliance erforderlich.

<figure><img src="../../../.gitbook/assets/compliance-project-mass-assign-owner-1.png" alt="Dialog Weisen Sie allen Kontrollen und Tests einen Inhaber zu mit der Nutzerauswahl und der Option zum Überschreiben" width="700"><figcaption></figcaption></figure>

## Risiken verknüpfen und bewerten

Kontrollen lassen sich mit einem oder mehreren Risiken verknüpfen, um ihre Wirkung auf die Risikoreduzierung zu messen. Klicken Sie im Tab **Risiken** des Projekts auf ein Risiko, um das Panel **Risikodetails** zu öffnen. Damit können Sie:

* die anfängliche Bewertung (Eintrittswahrscheinlichkeit × Auswirkung) und die Restbewertung nach Anwendung der Kontrollen festlegen;
* die **Risikobewältigung** wählen: **Risikominderung**, **Risikoakzeptanz**, **Risikovermeidung** oder **Risikoübertragung**. Die Auswahl ist verfügbar, sobald das anfängliche Risiko und das Restrisiko bewertet sind;
* Kontrollen mit **Kontrollen zuweisen** und Bedrohungen mit **Bedrohungen zuweisen** verknüpfen.

<figure><img src="../../../.gitbook/assets/compliance-implement-2.png" alt="Panel Risikodetails mit dem anfänglichen, aktuellen und Restrisiko, der Minderung, den verknüpften Kontrollen und den verknüpften Bedrohungen" width="986"><figcaption></figcaption></figure>

Oben im Panel zeigt eine Kachel das **Anfängliche Risiko**, das **Aktuelle Risiko** und das **Restrisiko** nebeneinander. Solange das Restrisiko nicht bewertet ist, entspricht das aktuelle Risiko dem anfänglichen Risiko.

Das **Aktuelle Risiko** und die **Minderung** erscheinen nur, wenn die **Risikobewältigung** **Risikominderung** ist. Bei jeder anderen Bewältigung bleibt die Karte **Zugehörige Kontrollen** leer und fordert Sie auf, die Minderung zu wählen, um Kontrollen zu verknüpfen.

* **Minderung**: der bereits erreichte Anteil der Differenz zwischen dem anfänglichen Risiko und dem Restrisiko. Er entspricht der durchschnittlichen Wirksamkeit der verknüpften Kontrollen. Ausgeschlossene Kontrollen zählen nicht.
* **Zugehörige Kontrollen**: Jede Kontrolle zeigt ihre Wirksamkeit, also den Anteil ihrer bestandenen Tests, mit dem Hinweis „{n}/{total} Tests bestanden“. Eine Kontrolle ohne Test zeigt „Kein Test: Diese Kontrolle reduziert das Risiko noch nicht“. Eine ausgeschlossene Kontrolle ist mit **Nicht berücksichtigt** gekennzeichnet.

### Risiken auf einer Karte darstellen

In der Registerkarte **Risiken** des Projekts wechselt die Auswahl über der Liste zwischen der Ansicht **Tabelle**, die jedes Risiko mit seinen Werten auflistet, und der Ansicht **Datenkartierung**, die die Risiken in einer Matrix aus Eintrittswahrscheinlichkeit × Auswirkung darstellt.

Die Ansicht **Datenkartierung** zeigt drei Matrizen nebeneinander:

* **Anfängliches Risiko**: das Niveau, das bei der Identifizierung des Risikos bewertet wurde, vor jeder Abhilfemaßnahme;
* **Aktuelles Risiko**: das Niveau zu einem bestimmten Zeitpunkt, basierend auf dem tatsächlichen Fortschritt der Abhilfemaßnahmen und Kontrollen;
* **Restrisiko**: das Niveau, das erwartet wird, sobald alle geplanten Maßnahmen umgesetzt sind, das heißt das Risiko, das die Organisation akzeptiert oder toleriert.

Filtern Sie nach **Framework**, um nur die Risiken eines Frameworks zu sehen, klicken Sie auf ein Risiko, um es zu öffnen, oder auf **Drucken**, um die Seite zu drucken.

<figure><img src="../../../.gitbook/assets/compliance-project-risks-cartography-1.png" alt="Ansicht Datenkartierung der Risiken eines Projekts mit den Matrizen Anfängliches Risiko, Aktuelles Risiko und Restrisiko"><figcaption></figcaption></figure>

## Bedrohungen, Risiken und Kontrollen verknüpfen

Bedrohungen sind die konkreten Szenarien, die ein Risiko auslösen können, zum Beispiel das Einschleusen bösartiger Daten, fehlende Überwachung oder der Abfluss von Informationen. Eine Bedrohung kann mit einem oder mehreren Risiken verknüpft sein und wird indirekt durch die eingerichteten Kontrollen abgedeckt.

Diese Verkettung gewährleistet die Nachvollziehbarkeit: Bedrohung, Risiko, Kontrolle, Test, Nachweis. Wie Sie Risiken mit einer Bedrohung verknüpfen, lesen Sie unter [Bedrohungen](../library/threats.md).

## Einen Konnektor installieren, um Nachweise zu automatisieren

Für bestimmte Tests können Sie einen Dastra-Konnektor installieren, um die Sammlung von Nachweisen zu automatisieren. Ein Konnektor kann zum Beispiel:

* das Vorhandensein einer Richtlinie oder eines Vertrags überprüfen;
* ein Verzeichnis (KI-Systeme, Assets, Vorfälle, Verarbeitungstätigkeiten, Dritte) oder die Audits abfragen;
* eine Kontrolle ohne manuelle Handlung wiederholen.

Die Liste der Konnektoren und ihre Konfiguration sind unter [Tests](../library/tests.md) beschrieben. Jeder Konnektor wird mit einer Häufigkeit und Erfassungsparametern konfiguriert, die auf den Test abgestimmt sind.

<figure><img src="../../../.gitbook/assets/image-462.png" alt="Liste der Konnektoren, die installiert werden können" width="461"><figcaption></figcaption></figure>

## Die Listen des Projekts exportieren

Die Tabs **Kontrollen**, **Tests** und **Risiken** eines Projekts haben jeweils eine Schaltfläche **Exportieren**. Sie exportiert die Liste so, wie sie angezeigt wird: Die aktiven Filter gelten. Wählen Sie im Exportfenster das Format (CSV, Excel oder JSON) und die einzuschließenden Spalten und klicken Sie dann auf **Datei herunterladen**.

Die Schaltfläche setzt die Berechtigung voraus, die operativen Daten des Compliance-Moduls zu exportieren. Ohne sie ist sie deaktiviert.
