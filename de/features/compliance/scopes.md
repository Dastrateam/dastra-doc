---
description: >-
  Ein Scope fasst Organisationseinheiten zusammen, um den Anwendungsbereich
  eines Compliance-Projekts festzulegen. Erstellen und verwenden Sie ihn
  wieder.
---

# Scopes

Ein Scope fasst Organisationseinheiten zusammen, um anzugeben, für welchen Teil der Organisation ein Compliance-Projekt gilt. Er legt fest, wo die Compliance gilt, nicht was gilt: Er ändert die Frameworks nicht.

Ein Scope wird aus den Organisationseinheiten des Mandanten gebildet. Er kann das gesamte Unternehmen darstellen (zum Beispiel _Global_), einen Geschäftsbereich oder eine Abteilung (_IT_, _HR_), einen Standort, eine Tochtergesellschaft oder eine Tätigkeit. Organisationseinheiten können einzeln oder gruppenweise ausgewählt werden, unter Berücksichtigung ihrer Hierarchie.

## Wo der Scope verwendet wird

* Jedes Compliance-Projekt hat einen Scope, der Pflicht ist. Sie wählen ihn beim Erstellen des Projekts aus, wo die Auswahl auch **Einen Scope erstellen** anbietet, und können ihn danach in den Projekteinstellungen ändern.
* Das Compliance-Dashboard lässt sich nach **Scopes** filtern und zeigt das Widget **Anforderungen nach Scope** (siehe [Compliance](README.md#statistiken)).
* Audits zeigen den Scope des Projekts an.

Ein einzelner Scope kann mehrere Projekte bedienen: So wenden Sie dasselbe Framework auf mehrere Teile der Organisation an und vergleichen deren Ergebnisse.

## Liste der Scopes

**Compliance** > **Scopes** zeigt die Scopes des Mandanten in einer Tabelle, insbesondere mit ihrem Namen, ihren Organisationseinheiten, ihrem Ersteller und ihrem Erstellungsdatum. Klicken Sie auf eine Zeile, um den Scope zu öffnen. Das Zeilenmenü bietet **Bearbeiten** und **Löschen**.

## Einen Scope erstellen

{% columns %}
{% column %}
1. Klicken Sie unter **Compliance** > **Scopes** auf **Einen Scope erstellen**. Rechts öffnet sich ein Panel.
2. Füllen Sie den **Namen** des Scopes aus (Pflichtfeld), zum Beispiel _Global_ oder _IT & Sicherheit_.
3. Fügen Sie auf Wunsch eine **Beschreibung** hinzu.
4. Wählen Sie die **Organisationseinheiten, die mit dem Scope verbunden sind**. Ein Scope muss mindestens eine Einheit enthalten. Die Auswahl bietet **Bitte wählen Sie alle Entitäten aus.** und **Löschen**.
5. Speichern Sie.

Bei einem bereits verwendeten Scope listet das Panel außerdem die **Verwandte Projekte** auf: Klicken Sie auf ein Projekt, um es zu öffnen.
{% endcolumn %}

{% column %}
<figure><img src="../../.gitbook/assets/compliance-scopes-1.png" alt="Panel zum Erstellen eines Scopes mit Name, Beschreibung und Organisationseinheiten"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

Beispiel für einen Scope für das gesamte Unternehmen:

| Feld | Wert |
| --- | --- |
| Name | Global |
| Beschreibung | Das gesamte Unternehmen |
| Organisationseinheiten | Global, HR, IT, Fabrik, Sub / Service |

## Bewährte Vorgehensweisen

* Legen Sie einen globalen Scope für bereichsübergreifende Ansätze und enger gefasste Scopes für gezielte Projekte an.
* Verwenden Sie Scopes projektübergreifend wieder, um die Ergebnisse vergleichbar zu halten.
* Benennen Sie Scopes eindeutig, sodass die Fachbereiche sie wiedererkennen.
