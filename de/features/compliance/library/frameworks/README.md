---
description: >-
  Durchsuchen Sie die Frameworks der Bibliothek, öffnen Sie ihre Seite und
  wählen Sie, wie Sie eines erstellen: Vorlage, Datei oder eigene Erstellung.
---

# Frameworks

Ein Framework fasst Anforderungen, Kontrollen, Risiken und Bedrohungen zusammen. Anschließend fügen Sie es Ihren Compliance-Projekten hinzu. Es trägt außerdem eine [Bewertungsmethode](scoring.md), die festlegt, wie Auditoren seine Anforderungen bewerten.

## Liste der Frameworks

Öffnen Sie **Compliance** > **Bibliothek** > **Frameworks**. Die Liste zeigt die Frameworks Ihrer Organisation: die, die Sie erstellt haben, die, die Sie aus einer Dastra-Vorlage importiert haben, und die, die Sie aus einer Datei importiert haben.

<figure><img src="../../../../.gitbook/assets/compliance-library-frameworks-1.png" alt="Liste der Frameworks der Bibliothek mit dem Seitenmenü und der Anzeige der genutzten Frameworks"><figcaption></figcaption></figure>

Verwenden Sie die Suche und die Filter **Status** (Entwurf oder veröffentlicht) und **Sprache des Frameworks**. **Papierkorb anzeigen** zeigt die Frameworks, die in den Papierkorb verschoben wurden.

Jede Karte zeigt:

* das Logo und den Namen des Frameworks;
* **Version n** und, bei einer Entwurfsversion, das Badge **Entwurf**;
* das Badge **Update verfügbar**, wenn eine neuere Version der Quellvorlage existiert (siehe [Framework-Versionen](versions.md));
* die Anzahl der Anforderungen, Kontrollen, Tests und Risiken.

Das Kartenmenü bietet **Details**, **Bearbeiten** und **Exportieren**. Ist die Bibliothek leer, bietet die Seite direkt **Ein Framework importieren** und **Ein Framework erstellen** an.

Unten im Seitenmenü zeigt die Anzeige der genutzten Frameworks Ihren Verbrauch an Guthaben. Das Kontingent gilt für die gesamte Organisation, nicht pro Mandant. Die Versionen eines Frameworks verbrauchen kein Guthaben.

## Ein Framework erstellen und weiterentwickeln

Klicken Sie auf **Ein Framework erstellen**: Das Fenster bietet an, von einer Vorlage auszugehen, von Grund auf zu beginnen oder eine Datei zu importieren. Die folgenden Seiten beschreiben jede Methode sowie Versionen und Bewertung.

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Import und Dastra-Vorlagen</strong></td><td>Von einer Vorlage der Bibliothek ausgehen oder eine JSON- oder Excel-Datei importieren.</td><td><a href="import.md">import.md</a></td></tr><tr><td><strong>Benutzerdefiniertes Framework erstellen</strong></td><td>Ihr eigenes Framework Kapitel für Kapitel aufbauen.</td><td><a href="custom.md">custom.md</a></td></tr><tr><td><strong>Framework-Versionen</strong></td><td>Ein Framework weiterentwickeln, ohne die Projekte zu ändern, die es verwenden.</td><td><a href="versions.md">versions.md</a></td></tr><tr><td><strong>Bewertungsmethode</strong></td><td>Festlegen, wie Anforderungen in Audits bewertet werden, und die Schwellenwerte setzen.</td><td><a href="scoring.md">scoring.md</a></td></tr></tbody></table>

## Seite des Frameworks

Klicken Sie auf eine Karte, um die Seite des Frameworks zu öffnen.

<figure><img src="../../../../.gitbook/assets/compliance-frameworks-1.png" alt="Seite eines Frameworks mit ihren Tabs, den Schaltflächen Veröffentlichen und Bearbeiten und dem Menü Aktionen"><figcaption></figcaption></figure>

Unter dem Namen zeigt die Seite die Version, den Hinweis **Aktuelle Version** und den Status. Der Name und das Logo lassen sich direkt im Kopf bearbeiten.

Die Schaltflächen oben rechts sind:

* **Veröffentlichen** oder **Veröffentlichung abbrechen**, je nach Status;
* **Bearbeiten**, das den Editor des Frameworks öffnet. Bei einer veröffentlichten Version, deren Anforderungen gesperrt sind, ist die Schaltfläche deaktiviert: Erstellen Sie eine Version, um sie weiterzuentwickeln;
* **Aktionen**: **Exportieren** (PDF, Word, Excel, JSON, HTML oder Markdown), **Duplizieren** und **In den Papierkorb verschieben**. Im Papierkorb bietet das Menü **Wiederherstellen** und **Löschen**.

Die Tabs zeigen den Inhalt des Frameworks:

* **Anforderungen**: der Baum der Kapitel und Anforderungen, schreibgeschützt;
* **Kontrollen**, **Tests**, **Risiken** und **Bedrohungen**: die dem Framework zugeordneten Objekte (siehe [Kontrollen](../controls.md), [Tests](../tests.md), [Risiken](../risks.md) und [Bedrohungen](../threats.md));
* **Details**: die Karten **Allgemeine Informationen** (Status, Sprache, Website, Beschreibung), **Bewertungsmethode** und **Versionsinformationen**;
* **Versionen**: der Versionsverlauf.
