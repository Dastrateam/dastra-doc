---
description: >-
  Documenteer de bedreigingen die een risico kunnen veroorzaken, koppel ze aan
  risico's en voeg de duplicaten van de bibliotheek samen.
---

# Bedreigingen

In Dastra is een bedreiging de oorzaak van een risico: ze beschrijft hoe of waarom een risico zich kan voordoen. Een bedreiging heeft geen numerieke beoordeling en is niet rechtstreeks aan controles gekoppeld.

## Bedreigingen, risico's en controles

Het model van Dastra volgt een oorzakelijke keten: een bedreiging kan een risico veroorzaken, controles beperken het optreden of de gevolgen van het risico en tests verifiëren de doeltreffendheid van de controles.

| Bedreiging | Risico | Controles | Tests |
| --- | --- | --- | --- |
| Geen toezicht op AI-logs | Informatielek via AI-verzoeken | Logging, toezicht, bewustmaking | Logcontroles, periodieke audits |

## Lijst van bedreigingen

**Conformiteit** > **Bibliotheek** > **Bedreigingen** centraliseert de geïdentificeerde bedreigingen. De tabel toont hun naam, hun referentie en hun aanmaakdatum; de kolom met de gekoppelde risico's kunt u toevoegen met de kolomkiezer. De filters zijn **Vereisten** en **Kader**. Door bestaande bedreigingen te hergebruiken, blijft de terminologie van risico tot risico consistent.

<figure><img src="../../../.gitbook/assets/compliance-threats-1.png" alt="Bedreigingsbibliotheek met de lijst van bedreigingen"><figcaption></figcaption></figure>

* **Een bedreiging aanmaken** maakt een bedreiging aan. De pijl ernaast biedt **Importeren** (zie [Uw gegevens importeren](../../general/import.md)).
* Selecteer rijen om de bulkacties weer te geven, waaronder **Velden bewerken...**, **Exporteren** en **Samenvoegen**.

## Een bedreiging aanmaken en bewerken

{% columns %}
{% column %}
Klik op **Een bedreiging aanmaken** en vul in:

* de **Naam van de bedreiging** (maximaal 160 tekens);
* de **Referentie** (verplicht, maximaal 50 tekens);
* de **Beschrijving**, optioneel, die de bedreiging context geeft.

Om een bedreiging te bewerken, klikt u op haar rij: het paneel opent, waar de naam het label **Naam** draagt.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-threats-2.png" alt="Bedreigingspaneel met de knop Gerelateerde risico's, de naam, de referentie en de beschrijving"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Bedreigingen aan risico's koppelen

De koppeling tussen een bedreiging en een risico is optioneel: een bedreiging kan bijdragen aan meerdere risico's en een risico kan meerdere bedreigingen hebben. U beheert ze vanuit de bedreiging of vanuit het risico (zie [Risico's](risks.md)).

{% columns %}
{% column %}
1. Open het paneel van de bedreiging en klik op **Gerelateerde risico's (n)**. Een paneel toont de risico's die al zijn gekoppeld.
2. Klik op **Risico's koppelen**, selecteer de risico's en bevestig.
3. Om een koppeling te verwijderen, klikt u op het pictogram van de rij (tooltip **Ontkoppelen**) en bevestigt u. Alleen de koppeling wordt verwijderd.

De knop **Gerelateerde risico's** bestaat in de bibliotheek, in het tabblad **Bedreigingen** van een kader en in het tabblad **Bedreigingen** van een project. In de leesmodus zijn de knop **Risico's koppelen** en het pictogram om te ontkoppelen verborgen.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-threats-3.png" alt="Paneel Gerelateerde risico's van een bedreiging met de knop Risico's koppelen"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Bedreigingen samenvoegen

De bedreigingsbibliotheek wordt op dezelfde manier samengevoegd als de risicobibliotheek. Samenvoegen bestaat alleen in de bibliotheek: het menu **⋯** van het paneel wordt in een project niet aangeboden.

1. Selecteer 2 tot 29 bedreigingen en klik vervolgens op **Samenvoegen** in de bulkacties. De actie verschijnt alleen als er minder dan 30 rijen zijn geselecteerd. Gebruik in het paneel van een bedreiging **⋯** > **Samenvoegen**.
2. Kies in de **Samenvoegtool** de **Referentieversie** en de velden die moeten worden overgenomen.

Het werkt op dezelfde manier als bij controles (zie [Controles](controls.md)). Het samenvoegen is onomkeerbaar. **⋯** > **Verwijderen** verwijdert de bedreiging.
