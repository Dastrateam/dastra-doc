---
description: Verwalten Sie Ihre Compliance mit den verschiedenen Frameworks in Dastra.
---

# Compliance

Das Modul **Compliance** organisiert Ihre Frameworks, Kontrollen, Tests und Audits, um Ihre regulatorische Compliance nachzuweisen. Im Menü bietet **Compliance** vier Einträge.

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Projekte</strong></td><td>Compliance-Projekte, ihre Phasen, ihre Audits und Ihre Aufgaben.</td><td><a href="projects/README.md">README.md</a></td></tr><tr><td><strong>Bibliothek</strong></td><td>Wiederverwendbare Frameworks, Kontrollen, Tests, Risiken und Bedrohungen.</td><td><a href="library/README.md">README.md</a></td></tr><tr><td><strong>Scopes</strong></td><td>Die Organisationseinheiten, die ein Projekt abdeckt.</td><td><a href="scopes.md">scopes.md</a></td></tr></tbody></table>

Der vierte Eintrag, **Statistiken**, öffnet das Compliance-Dashboard des Mandanten (siehe [Statistiken](#statistiken)).

***

## Die Objekte des Moduls

Das Modul beruht auf einer Kette von Objekten, von den regulatorischen Frameworks bis zu den Compliance-Nachweisen.

<figure><img src="../../.gitbook/assets/compliance-object-chain.svg" alt="Objektkette des Moduls: Framework, Anforderungen, Kontrollen, Risikoszenarien, Tests, Nachweise und Audits"><figcaption></figcaption></figure>

| Objekt | Rolle | Beispiele | Verbindungen zu den anderen Objekten |
| --- | --- | --- | --- |
| Framework | Fasst die Anforderungen eines regulatorischen oder normativen Rahmens zusammen. Es trägt auch eine [Bewertungsmethode](library/frameworks/scoring.md). | DSGVO, ISO 27701, ISO 27001, KI-Verordnung | Es enthält mehrere Anforderungen (1 zu N). |
| Anforderung | Eine Verpflichtung aus einem Framework, die bei Audits bewertet wird. Sie kann als Schlüsselmaßnahme gekennzeichnet werden. | Zugriffskontrolle, Berechtigungsverwaltung, Protokollierung | Sie wird durch eine oder mehrere Kontrollen umgesetzt (N zu N). |
| Kontrolle | Beschreibt, wie eine Anforderung konkret umgesetzt wird. | Regelmäßige Überprüfung der Zugriffsrechte, Berechtigungsverfahren | Sie beantwortet mehrere Anforderungen, auch aus verschiedenen Frameworks. Sie ist mit einem oder mehreren Risiken verknüpft (N zu N) und wird durch Tests überprüft (N zu N). |
| Risiko | Ein befürchtetes Ereignis, das sich negativ auf die Organisation auswirken kann. Es erscheint in der Anwendung als **Risiken**. | Unbefugter Zugriff auf sensible Daten | Kontrollen verhindern oder verringern das Risiko und zeigen die ergriffenen Abhilfemaßnahmen. |
| Test | Überprüft die Wirksamkeit der Kontrollen und liefert messbare Ergebnisse. | Wiederkehrende Überprüfung der Zugriffsrechte, Delegation der Freigabe | Er prüft eine oder mehrere Kontrollen und stützt sich auf mehrere Nachweise (1 zu N). |
| Testkampagne | Steuert Tests im großen Maßstab: Versand an Teams oder Kunden, zentrale Erfassung der Antworten, Verfolgung des Fortschritts. | | Sie fasst Tests zusammen. |
| Nachweis | Belegt die Compliance. | Richtlinien, Verfahren, Berichte über die Überprüfung der Zugriffsrechte | Er ist einem Test zugeordnet und wird bei Audits verwendet. |
| Audit | Bewertet den Compliance-Grad: internes Audit, Selbstbewertung, Vorbereitung eines externen Audits. | | Es stützt sich auf Anforderungen, Kontrollen, Tests und deren Nachweise. |

## Eine Kontrolle für mehrere Frameworks

Eine Kontrolle kann Anforderungen mehrerer Frameworks beantworten. Tests und Nachweise werden gemeinsam genutzt, was Doppelarbeit vermeidet und es ermöglicht, die Compliance frameworkübergreifend zu steuern.

Die Kontrolle „Regelmäßige Überprüfung der Zugriffsrechte“ erfüllt zum Beispiel eine Anforderung der DSGVO und eine der ISO 27001. Sie wird durch einen Test mit Nachweis geprüft und mindert zwei Risiken.

<figure><img src="../../.gitbook/assets/compliance-shared-control-example.svg" alt="Beispiel einer Kontrolle für DSGVO und ISO 27001, mit Test, Nachweis und den zwei Risiken, die sie mindert"><figcaption></figcaption></figure>

***

## Statistiken

**Compliance** > **Statistiken** öffnet das **Compliance-Dashboard**, das alle Projekte des Mandanten zusammenführt. Sie können es nach **Status** (Projektphase), **Organisationseinheiten** und **Scopes** filtern.

Das Dashboard enthält:

* globale Kennzahlen, gruppiert wie folgt:
  * **Kontrollen**: **Gesamtzahl der Kontrollen**, **Validierte Kontrollen**, **Nicht implementiert** und **Ohne Zuordnung** (Kontrollen ohne zugehörige Anforderung);
  * **Tests**: **Gesamtzahl der Tests**, **Validierte Tests**, **Fehlgeschlagene Tests** und **Fehlende Nachweise**;
  * **Audits**: **Gesamtzahl der Audits**, **Abgeschlossene Audits** und **Durchschnittliche Compliance**, mit der Verteilung der Anforderungen auf **Konform**, **Teilweise konform**, **Nicht konform** und **Nicht zutreffend**;
* **Fortschritte bei den Frameworks**: für jedes Framework die Anzahl der Projekte und der Fortschritt bei Kontrollen, Tests, Anforderungen und Risiken;
* **Compliance-Projekte nach Schritt**: die Verteilung der Projekte nach Phase;
* **Anforderungen nach Scope**: der Compliance-Grad jedes Scopes.

Die **Durchschnittliche Compliance** ist der Durchschnitt der Projekte, die nicht archiviert sind und den Filtern entsprechen, wobei jedes Projekt gleich zählt. In einem Projekt zählt eine konforme Anforderung 1, eine teilweise konforme Anforderung 0,5 und eine bewertete Anforderung ihren Score geteilt durch die Skala ihrer Methode (eine 3 von 5 in CyFun zählt 60 %). Die Summe wird durch die anwendbaren Anforderungen aller Frameworks des Projekts geteilt, sodass ein noch nicht geprüftes Framework den Wert senkt. Berücksichtigt wird nur das aktive Audit jedes Frameworks.

Die Verteilung auf **Konform**, **Teilweise konform**, **Nicht konform** und **Nicht zutreffend** neben dieser Kennzahl zählt die Audits, die Compliance-Status verwenden. In einem bewerteten Audit werden dort nur die nicht zutreffenden Anforderungen gezählt: Bewertete Anforderungen erscheinen in keinem dieser Zähler.

<figure><img src="../../.gitbook/assets/compliance-statistics-1.png" alt="Compliance-Dashboard mit den globalen Kennzahlen, den Fortschritten bei den Frameworks und der Compliance nach Scope"><figcaption></figcaption></figure>
