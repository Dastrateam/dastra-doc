---
description: >-
  Identifizieren und bewerten Sie die Risiken der Bibliothek, verknüpfen Sie
  Kontrollen und Bedrohungen mit ihnen und führen Sie Duplikate zusammen.
---

# Risiken

In Dastra ist ein Risiko ein befürchtetes Ereignis, das sich negativ auf die Organisation auswirken kann und mit der Nutzung, Entwicklung oder dem Betrieb von Systemen zusammenhängt, zum Beispiel KI-Systemen. Risiken messen die Exposition der Organisation und die tatsächliche Wirksamkeit der eingerichteten Kontrollen.

Eine Kontrolle kann ein oder mehrere Risiken verringern. Kontrollen sind die Maßnahmen des Risikomanagements: Sie verringern seine Eintrittswahrscheinlichkeit, seine Auswirkung oder beides. Eine Bedrohung beschreibt eine mögliche Ursache des Risikos (siehe [Bedrohungen](threats.md)).

## Liste der Risiken

**Compliance** > **Bibliothek** > **Risiken** gibt einen Gesamtüberblick über die identifizierten Risiken. Standardmäßig zeigt die Tabelle den Namen, die interne Referenz, die Tags, das Erstellungsdatum und die anfängliche Auswirkungs- und Wahrscheinlichkeitsstufe. Die Beschreibung lässt sich mit der Spaltenauswahl hinzufügen.

<figure><img src="../../../.gitbook/assets/compliance-risks-1.png" alt="Risikobibliothek mit der Liste der Risiken und den Filtern"><figcaption></figcaption></figure>

Die Filter sind **Tags**, **Anforderungen**, **Risiko bewertet**, **Nicht bewertete Risiken**, **Mit zugehörigen Kontrollen**, **Mit damit verbundenen Risiken** und **Framework**. Sie helfen Ihnen, wesentliche Risiken zu erkennen, ihre Abdeckung durch Kontrollen zu prüfen und die Maßnahmen zu priorisieren.

* **Ein Risiko erstellen** legt ein Risiko an. Ihr Pfeil bietet **Importieren** (siehe [Daten importieren](../../general/import.md)) und **Exportieren**.
* Wählen Sie Zeilen aus, um die Sammelaktionen anzuzeigen: **Felder bearbeiten**, **Exportieren**, **Zusammenführen** und **Löschen**.

## Blatt des Risikos

Klicken Sie auf **Ein Risiko erstellen**, füllen Sie den Namen und die Referenz aus und bestätigen Sie dann: Das Blatt des Risikos öffnet sich. Klicken Sie auf eine Zeile der Liste, um das Blatt eines bestehenden Risikos zu öffnen.

Das Blatt zeigt links:

* den **Namen** (höchstens 240 Zeichen), die **Interne Referenz** und die **Tags**;
* die **Zusammenfassung**, die das Risikoszenario beschreibt;
* die Tabelle **Zugehörige Kontrollen (n)** mit der Schaltfläche **Kontrollen verknüpfen**;
* die Tabelle **Zugehörige Bedrohungen (n)** mit den Schaltflächen **Bedrohungen zuordnen** und **Eine Bedrohung schaffen**.

Rechts enthält die Karte **Risikobewertung** das **Anfängliche Risiko**, das **Restrisiko** und das Risikoraster. Das Menü **⋯** oben im Blatt bietet **Zusammenführen** und **Löschen**.

<figure><img src="../../../.gitbook/assets/compliance-risks-2.png" alt="Blatt eines Risikos mit den Tabellen der verknüpften Kontrollen und Bedrohungen und der Bewertungskarte"><figcaption></figcaption></figure>

## Ein Risiko bewerten

Ein Risiko hat drei Stufen: Zwei werden eingetragen, die dritte wird in einem Projekt berechnet.

| Stufe | Eingetragen oder berechnet | Was sie misst | Wo Sie sie sehen |
| --- | --- | --- | --- |
| **Anfängliches Risiko** | Eingetragen: eine Wahrscheinlichkeit und eine Auswirkung | Die Stufe, bevor Kontrollen eingerichtet werden | Die Karte **Risikobewertung** des Blatts |
| **Restrisiko** | Eingetragen: eine Wahrscheinlichkeit und eine Auswirkung | Die Stufe, nachdem die verknüpften Kontrollen angewendet wurden | Die Karte **Risikobewertung** des Blatts |
| **Aktuelles Risiko** | Berechnet, nur in einem Projekt | Die Stufe zu einem bestimmten Zeitpunkt, je nach tatsächlichem Stand der Abhilfemaßnahmen und Kontrollen. Es bewegt sich zwischen dem anfänglichen Risiko und dem Restrisiko. | Die Ansicht **Datenkartierung** des Tabs **Risiken** eines Projekts, das Panel **Risikodetails** und die Spalte **Aktuelles Risiko** der Risikotabelle im Blatt einer Projektkontrolle |

Wahrscheinlichkeit und Auswirkung werden in einem Risikoraster eingetragen. Dieses Raster ist für alle Risiken gleich, sodass die Bewertungen vergleichbar bleiben. Der Vergleich von anfänglichem Risiko und Restrisiko ermöglicht es, die Wirksamkeit der Kontrollen zu messen und Entscheidungen über Abhilfemaßnahmen zu begründen. In einem Projekt darf das Restrisiko das anfängliche Risiko nicht übersteigen.

Das aktuelle Risiko bleibt gleich dem anfänglichen Risiko, bis das Restrisiko bewertet ist oder solange dem Risiko keine Kontrolle zugeordnet ist. Danach bewegt es sich auf das Restrisiko zu, wenn die Tests der verknüpften Kontrollen bestanden werden. Nur ein Risiko, dessen **Risikobewältigung** **Risikominderung** ist, kann Kontrollen erhalten, und seine Karte zeigt dann das aktuelle Risiko. Siehe [Projektimplementierung](../projects/implement.md).

## Kontrollen verknüpfen

{% columns %}
{% column %}
Klicken Sie in der Tabelle **Zugehörige Kontrollen (n)** auf **Kontrollen verknüpfen**, suchen und wählen Sie die Kontrollen aus und bestätigen Sie dann. Um eine Kontrolle zu entfernen, klicken Sie auf das Papierkorb-Symbol ihrer Zeile (**Löschen**): Nur die Verknüpfung wird gelöscht.

Die Verknüpfung zeigt die Hebel, die das Risiko verringern, und ermöglicht es, die Wirkung der Kontrollen auf das Restrisiko zu verfolgen. In einem Projekt können Kontrollen nur mit einem Risiko verknüpft werden, wenn seine **Risikobewältigung** **Risikominderung** ist.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-risks-3.png" alt="Suche nach Kontrollen, die mit einem Risiko verknüpft werden"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Bedrohungen verknüpfen

Klicken Sie in der Tabelle **Zugehörige Bedrohungen (n)** auf **Bedrohungen zuordnen**, um bestehende Bedrohungen zu verknüpfen, oder auf **Eine Bedrohung schaffen**, um eine anzulegen. Eine Bedrohung beschreibt das Ereignis oder die Ursache, die das Risiko auslösen kann.

Zum Beispiel kann die Bedrohung „fehlende Überwachung der KI-Protokolle“ das Risiko „Informationsabfluss über KI-Anfragen“ auslösen. Die Verknüpfung lässt sich auch im Blatt einer Bedrohung verwalten (siehe [Bedrohungen](threats.md)).

## Risiken zusammenführen

Die Risikobibliothek kann Duplikate enthalten, wie die Bibliotheken der Kontrollen und Tests.

1. Wählen Sie 2 bis 29 Risiken aus und klicken Sie dann in den Sammelaktionen auf **Zusammenführen**. Die Aktion erscheint nur, wenn weniger als 30 Zeilen ausgewählt sind. Verwenden Sie im Blatt eines Risikos **⋯** > **Zusammenführen**.
2. Wählen Sie im **Tool zum Zusammenführen von Daten** die **Referenzversion** und die Felder, die übernommen werden. Die Zusammenführung übernimmt die markierten Tags, Kontrollen und Bedrohungen.

Sie funktioniert wie bei Kontrollen (siehe [Kontrollen](controls.md)). Die Zusammenführung ist unumkehrbar.
