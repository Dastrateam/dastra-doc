---
description: >-
  Legen Sie fest, wie Auditoren die Anforderungen eines Frameworks bewerten,
  setzen Sie die zu erreichenden Schwellenwerte und kennzeichnen Sie die
  Schlüsselmaßnahmen.
---

# Bewertungsmethode

Jede Version eines Frameworks trägt eine Bewertungsmethode. Sie legt fest, was der Auditor bei einem Audit für jede Anforderung einträgt und wie Dastra den Score, die Nichtkonformitäten und das Erreichen des Ziels berechnet. Die Standardmethode bleiben die Compliance-Status: Bestehende Frameworks werden nicht geändert.

Diese Einstellung richtet sich an die Verwalter der Bibliothek. Sie hängt von Ihrem Tarif ab, wie das Erstellen eines Frameworks von Grund auf. Sie setzt außerdem Schreibzugriff auf die Compliance-Bibliothek voraus; ohne ihn ist die Karte schreibgeschützt.

## Die Methode wählen

1. Öffnen Sie **Compliance** > **Bibliothek** > **Frameworks** und öffnen Sie dann das Framework.
2. Öffnen Sie den Tab **Details**. Die Karte **Bewertungsmethode** liegt zwischen **Allgemeine Informationen** und **Versionsinformationen**.
3. Klicken Sie unter **Methode** auf die gewünschte Methode.
4. Füllen Sie bei einer Bewertungsmethode die Schwellenwerte aus (siehe unten) und klicken Sie dann auf **Speichern**. Die Schaltfläche ist erst nach einer Änderung aktiv.

Die Karte bleibt bei einer veröffentlichten Version bearbeitbar: Sie hängt nicht vom Bearbeitungsmodus des Frameworks ab.

<figure><img src="../../../../.gitbook/assets/compliance-scoring-1.png" alt="Karte Bewertungsmethode eines Frameworks mit den vier Methoden, den CyFun-Voreinstellungen und den drei Schwellenwerten"><figcaption><p>Die Karte Bewertungsmethode im Tab Details eines Frameworks</p></figcaption></figure>

### Die vier Methoden

| Methode | Was der Auditor einträgt | Skala |
| --- | --- | --- |
| **Compliance-Status** (Standard) | Ein Status pro Anforderung: konform, teilweise konform, nicht konform oder nicht zutreffend. | Keine, kein Schwellenwert |
| **CyberFundamentals (CyFun)** | Zwei Scores von 1 bis 5 pro Anforderung, der Reifegrad der Dokumentation und der Implementierung. Der Score der Anforderung ist ihr auf die nächsten 0,5 gerundeter Durchschnitt. | 1 bis 5 |
| **Reifegrad** | Ein Reifegrad von 0 (Nicht vorhanden) bis 5 (Optimiert) pro Anforderung. | 0 bis 5 |
| **Abdeckungsgrad** | Ein Abdeckungsgrad von 0 bis 100 % pro Anforderung. | 0 bis 100 |

Bei den drei Bewertungsmethoden ist der Score eines Audits der Durchschnitt der Scores der bewerteten Anforderungen. Als nicht zutreffend gekennzeichnete Anforderungen werden nicht gezählt.

{% hint style="info" %}
Ein Wechsel der Methode löscht die eingetragenen Schwellenwerte: Sie werden auf der Skala der gewählten Methode festgelegt.
{% endhint %}

## Die Schwellenwerte festlegen

Bewertungsmethoden fügen drei Schwellenwerte hinzu, alle optional. Unter den Feldern erinnert die Zeile **Skala der Methode** an die zulässigen Werte, zum Beispiel „von 1 bis 5“ bei CyFun. Ein Wert außerhalb der Skala wird abgelehnt. Die Felder verwenden Schritte von 0,1 für CyFun und Reifegrad (zum Beispiel 2,5) und Schritte von 1 für den Abdeckungsgrad.

| Schwellenwert | Wirkung in einem Audit |
| --- | --- |
| **Zielscore** | Der durchschnittliche Score, den das Audit erreichen muss. Eine Anforderung mit einem Score darunter ist eine Nichtkonformität. |
| **Minimum der Schlüsselmaßnahmen** | Der Score, den jede Schlüsselmaßnahme erreichen muss. Darunter ist die Schlüsselmaßnahme eine schwerwiegende Nichtkonformität. Bleibt das Feld leer, gilt der Zielscore für Schlüsselmaßnahmen. |
| **Minimum pro Kategorie** | Der durchschnittliche Score, den jede Kategorie erreichen muss. Eine Kategorie ist das Kapitel direkt über den Anforderungen. Lassen Sie das Feld leer, wenn es nicht zutrifft. |

Ohne Schwellenwert gilt keine Anforderung aufgrund ihres Scores als nicht konform.

### CyFun-Voreinstellungen

Bei der Methode CyFun füllen die Schaltflächen **Basic**, **Important** und **Essential** unter **CCB-Schwellenwerte der Vertrauenswürdigkeitsstufe** die drei Schwellenwerte mit einem Klick aus. Es sind die Schwellenwerte des Konformitätsbewertungsschemas CyberFundamentals des CCB (Centre for Cybersecurity Belgium). Die Schaltfläche der Stufe, deren Werte Ihren Schwellenwerten entsprechen, ist hervorgehoben.

| Voreinstellung | Zielscore | Minimum der Schlüsselmaßnahmen | Minimum pro Kategorie |
| --- | --- | --- | --- |
| **Basic** | 2,5 | 2,5 | leer |
| **Important** | 3 | 3 | leer |
| **Essential** | 3,5 | 3 | 3 |

Anschließend können Sie die Werte von Hand anpassen.

## Schlüsselmaßnahmen

Eine Schlüsselmaßnahme ist eine Anforderung, die das Framework als entscheidend ansieht. Eine nicht konforme Schlüsselmaßnahme ist eine schwerwiegende Nichtkonformität, jede andere nicht konforme Anforderung eine geringfügige. Der Begriff gilt für jede Methode.

Um eine Anforderung als Schlüsselmaßnahme zu kennzeichnen, bearbeiten Sie sie im Editor des Frameworks und schalten Sie **Schlüsselmaßnahme** ein (siehe [Benutzerdefiniertes Framework erstellen](custom.md)). Wie die Methode hängt diese Einstellung von Ihrem Tarif ab. Im Baum erscheint dann ein Badge **Schlüssel** an der Anforderung. Nur eine Entwurfsversion lässt sich bearbeiten. Ein Framework, das aus einer Vorlage oder aus einer JSON- oder Excel-Datei importiert wird, kommt bereits mit seinen gekennzeichneten Schlüsselmaßnahmen.

## Ziel erreicht oder nicht

Ist ein **Zielscore** festgelegt, zeigt das Audit **Ziel n erreicht** oder **Ziel n nicht erreicht**. Das Ziel ist nur erreicht, wenn alle diese Bedingungen erfüllt sind:

* alle anwendbaren Anforderungen sind bewertet;
* der durchschnittliche Score erreicht den Zielscore;
* keine Schlüsselmaßnahme liegt unter ihrem Minimum;
* keine Kategorie liegt unter ihrem Minimum.

Ist das Ziel nicht erreicht, nennt das Audit die Ursachen: **Einige anwendbare Anforderungen sind noch nicht bewertet**, **Durchschnittlicher Score unter dem Ziel**, **Schlüsselmaßnahmen unter ihrem Minimum** oder **Kategorien unter ihrem Minimum**. Das Eintragen der Scores und das Lesen der Ergebnisse sind unter [Audits](../../projects/audits.md) beschrieben.

## Sperrung und Neuberechnung

### Nach einem Audit gesperrte Methode

Die Methode ist gesperrt, sobald für die Version des Frameworks ein Audit existiert, auch ein archiviertes: Die bereits eingetragenen Scores hätten mit einer anderen Methode keine Bedeutung. Dastra lehnt die Änderung dann mit der Meldung „The scoring method cannot change once the framework has been audited. Create a new version of the framework instead.“ ab.

### Immer bearbeitbare Schwellenwerte

Die Schwellenwerte bleiben bearbeitbar, auch bei einer veröffentlichten und geprüften Version. Eine Änderung eines Schwellenwerts oder das Kennzeichnen oder Entkennzeichnen einer Schlüsselmaßnahme berechnet die Audits neu, die nicht archiviert sind: Ihre Scores, Nichtkonformitäten und der Zielstatus werden aktualisiert.

### Neue Version

Eine neue Version behält die Methode und die Schwellenwerte der Version, von der sie stammt. Eine mit **Neue Version erstellen** angelegte Version behält auch ihre Schlüsselmaßnahmen. Eine importierte oder aus der Quelle übernommene Version übernimmt die Schlüsselmaßnahmen der Datei oder der Quelle. Sie hat noch kein Audit, ihre Methode lässt sich also ändern. Siehe [Framework-Versionen](versions.md).

## Vorlage oder importierte Datei

Ein Framework, das aus einer Dastra-Vorlage erstellt oder aus einer Datei importiert wird, kommt mit seiner Methode, seinen Schwellenwerten und seinen Schlüsselmaßnahmen. Der Tab **Details** der Vorlage zeigt sie vor der Erstellung schreibgeschützt an (siehe [Import und Dastra-Vorlagen](import.md)). Eine aus Dastra exportierte JSON- oder Excel-Datei enthält die Methode, die Schwellenwerte und die Schlüsselmaßnahmen.

### Eine Excel-Datei erneut importieren

Importieren Sie die Datei mit derselben Oberflächensprache wie beim Export oder markieren Sie auf beiden Seiten die nativen Spalten (siehe [Import und Dastra-Vorlagen](import.md)). Andernfalls werden die Spalten nicht erkannt, und der Import wird abgelehnt. In derselben Sprache wird eine geänderte oder falsch geschriebene Bezeichnung der Methode ohne Warnung durch **Compliance-Status** ersetzt: Behalten Sie die exportierte Bezeichnung bei.

### Eine neue Version importieren

Bei **Eine neue Version importieren** (Excel oder JSON) oder einer Aktualisierung aus der Quelle werden die Methode und die Schwellenwerte der Datei oder der Vorlage ignoriert: Die Version behält die der vorherigen Version. Die Schlüsselmaßnahmen der Datei werden angewendet. Eine Datei ohne die Spalte **Schlüsselmaßnahme** entfernt die Schlüsselmaßnahmen der Anforderungen, die sie enthält.
