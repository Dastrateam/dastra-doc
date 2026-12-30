---
description: >-
  Fügen Sie die Frameworks eines Compliance-Projekts hinzu und wählen Sie die
  Kontrollen, Tests und Risiken aus, die importiert werden.
---

# Projektgestaltung

In der Phase **Konzeption** fügen Sie die Frameworks des Projekts hinzu und wählen die Kontrollen, Tests und Risiken aus, die importiert werden. Einen Überblick über die Phasen finden Sie unter [Projekte](README.md).

Der Scope und die Nutzer des Projekts werden beim Erstellen festgelegt: siehe [Ein Projekt erstellen](README.md#ein-projekt-erstellen).

<figure><img src="../../../.gitbook/assets/image-433.png" alt="Die Phasen des Compliance-Projekts, mit der Phase Konzeption" width="500"><figcaption></figcaption></figure>

## Ein Framework hinzufügen

Ein Compliance-Projekt beruht auf einem oder mehreren Frameworks: Standards, interne oder benutzerdefinierte Referenzwerke. Durch das Hinzufügen eines Frameworks importieren Sie seine Anforderungen und, je nach Ihrer Auswahl, seine Kontrollen, Tests und Risiken. Sie können mehrere Frameworks nacheinander zum selben Projekt hinzufügen.

1. Klicken Sie im **Überblick** des Projekts auf **Ein Framework zum Projekt hinzufügen**.
2. Klicken Sie im Schritt **Auswahl des Frameworks** auf der Karte des Frameworks auf **Hinzufügen**. **Übersicht** zeigt seinen Inhalt.
3. Wählen Sie im Schritt **Auswahl der Kontrollen** die Option **Alle Kontrollen des Frameworks importieren** oder **Keine Kontrolle importieren, ich möchte das Framework selbst implementieren.** und klicken Sie dann auf **Weiter**.
4. Wählen Sie im Schritt **Risikoauswahl** die Option **Alle Risiken des Frameworks importieren** oder **Ich möchte das Framework selbst implementieren, ohne Risiken einzugehen.** und klicken Sie dann auf **Weiter**.
5. Prüfen Sie im Schritt **Ergebnis** die Elemente, die Ihrem Projekt hinzugefügt werden: Kontrollen, Tests, Risiken und Bedrohungen, jeweils mit ihrem Status. Klicken Sie auf **Bestätigen**.

<figure><img src="../../../.gitbook/assets/image-434.png" alt="Auswahl eines Frameworks, das dem Projekt hinzugefügt wird"><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/compliance-design-1.png" alt="Schritt Auswahl der Kontrollen mit den Optionen zum Import der Kontrollen des Frameworks"><figcaption></figcaption></figure>

Es werden nur die veröffentlichten Versionen eines Frameworks angeboten. Gibt es mehrere veröffentlichte Versionen, wählen Sie die Version in der Liste **Zu installierende Version**, die im Schritt **Auswahl der Kontrollen** neben dem Namen des Frameworks angezeigt wird; die aktuelle Version ist vorausgewählt.

Das Projekt bleibt an die installierte Version gebunden. Ist sie nicht mehr die aktuelle Version, zeigt die Framework-Karte in der Projektübersicht das Badge **Update verfügbar** an. Der Wechsel zu einer anderen Version erfolgt manuell mit der Aktion **Die Version des Frameworks aktualisieren**; sie ist nicht möglich, solange im Projekt ein Audit läuft (siehe [Framework-Versionen](../library/frameworks/versions.md)).

## Kontrollen zwischen Frameworks gemeinsam nutzen

Werden dem Projekt mehrere Frameworks hinzugefügt, erkennt Dastra die gemeinsamen Kontrollen. Eine Kontrolle, die sich bereits im Projekt befindet, wird kein zweites Mal importiert: Ihre Umsetzung deckt auch die Anforderungen des neuen Frameworks ab. Auf der Karte eines Frameworks zeigt der Prozentsatz im Schritt **Auswahl des Frameworks** den Anteil seiner Kontrollen, die sich bereits im Projekt befinden.

## Kontrollen und Tests initialisieren

Die importierten Kontrollen werden dem Projekt mit dem Status **Nicht umgesetzt** hinzugefügt: Sie müssen sie noch umsetzen und ihren Status dann auf **Implementiert** setzen (siehe [Status und Ausschluss einer Kontrolle](implement.md#status-und-ausschluss-einer-kontrolle)). Ihre Tests werden den Kontrollen mit dem Ergebnis **Nachweis fehlt** zugeordnet: Es wurden noch keine Nachweise gesammelt.

<figure><img src="../../../.gitbook/assets/image-438.png" alt="Projektübersicht mit den importierten Frameworks" width="551"><figcaption></figcaption></figure>

## Die Risikoanalyse vorbereiten

Die mit einem Framework importierten Risiken bilden die Grundlage der anfänglichen Risikobewertung und den Bezugspunkt für die Berechnung des Restrisikos, nachdem die Kontrollen angewendet wurden. Zur Bewertung siehe [Projektimplementierung](implement.md#risiken-verknüpfen-und-bewerten).

<figure><img src="../../../.gitbook/assets/image-439.png" alt="Risikomatrix des Projekts" width="508"><figcaption></figcaption></figure>

## Ein Framework aus dem Projekt entfernen

Im **Überblick** des Projekts bietet das Menü **⋯** einer Framework-Karte die Aktion **Das Framework entfernen**. Dastra entfernt dann aus dem Projekt die Kontrollen, Tests, Risiken und Bedrohungen, die nur an dieses Framework gebunden sind. Eine Kontrolle, die das Projekt noch über ein anderes Framework anwendet, bleibt erhalten. Die archivierten Audits dieses Frameworks werden mit ihm gelöscht, einschließlich der Bewertungen.

Das Entfernen ist nicht möglich, solange ein Audit dieses Frameworks nicht archiviert ist (siehe [Audits](audits.md)).

Wechseln Sie anschließend zur Phase **Implementierung** (siehe [Projektimplementierung](implement.md)).
