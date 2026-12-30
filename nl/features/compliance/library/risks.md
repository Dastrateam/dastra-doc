---
description: >-
  Identificeer en beoordeel de risico's van de bibliotheek, koppel er controles
  en bedreigingen aan en voeg duplicaten samen.
---

# Risico's

In Dastra is een risico een gevreesde gebeurtenis die een negatieve impact kan hebben op de organisatie, in verband met het gebruik, de ontwikkeling of de werking van systemen, bijvoorbeeld AI-systemen. Risico's meten de blootstelling van de organisatie en de werkelijke doeltreffendheid van de bestaande controles.

Een controle kan een of meer risico's verminderen. Controles zijn de maatregelen voor risicobeheer: ze verminderen de waarschijnlijkheid, de impact of beide. Een bedreiging beschrijft een mogelijke oorzaak van het risico (zie [Bedreigingen](threats.md)).

## Lijst van risico's

**Conformiteit** > **Bibliotheek** > **Risico's** geeft een globaal overzicht van de geïdentificeerde risico's. Standaard toont de tabel de naam, de interne referentie, de labels, de aanmaakdatum en het initiële impact- en waarschijnlijkheidsniveau. De beschrijving kunt u toevoegen met de kolomkiezer.

<figure><img src="../../../.gitbook/assets/compliance-risks-1.png" alt="Risicobibliotheek met de lijst van risico's en de filters"><figcaption></figcaption></figure>

De filters zijn **Labels**, **Vereisten**, **Met beoordeling**, **Niet-beoordeelde risico's**, **Met bijbehorende controles**, **Met bijbehorende bedreigingen** en **Kader**. Ze helpen u grote risico's te identificeren, hun dekking door controles na te gaan en uw inspanningen te prioriteren.

* **Een risico aanmaken** maakt een risico aan. De pijl ernaast biedt **Importeren** (zie [Uw gegevens importeren](../../general/import.md)) en **Exporteren**.
* Selecteer rijen om de bulkacties weer te geven: **Velden bewerken...**, **Exporteren**, **Samenvoegen** en **Verwijderen**.

## Risicopaneel

Klik op **Een risico aanmaken**, vul de naam en de referentie in en bevestig: het risicopaneel opent. Klik op een rij van de lijst om het paneel van een bestaand risico te openen.

Links toont het paneel:

* de **Naam** (maximaal 240 tekens), de **Interne referentie** en de **Labels**;
* de **Samenvatting**, die het risicoscenario beschrijft;
* de tabel **Geassocieerde controles (n)**, met de knop **Controles koppelen**;
* de tabel **Gekoppelde bedreigingen (n)**, met de knoppen **Bedreigingen koppelen** en **Een bedreiging aanmaken**.

Rechts bevat de kaart **Risicobeoordeling** het **Initieel risico**, het **Restrisico** en het risicoraster. Het menu **⋯** bovenaan het paneel biedt **Samenvoegen** en **Verwijderen**.

<figure><img src="../../../.gitbook/assets/compliance-risks-2.png" alt="Risicopaneel met de tabellen van de gekoppelde controles en bedreigingen en de beoordelingskaart"><figcaption></figcaption></figure>

## Een risico beoordelen

Een risico heeft drie niveaus: twee worden ingevoerd, het derde wordt in een project berekend.

| Niveau | Ingevoerd of berekend | Wat het meet | Waar u het ziet |
| --- | --- | --- | --- |
| **Initieel risico** | Ingevoerd: een waarschijnlijkheid en een impact | Het niveau voordat er controles zijn ingevoerd | De kaart **Risicobeoordeling** van het paneel |
| **Restrisico** | Ingevoerd: een waarschijnlijkheid en een impact | Het niveau nadat de gekoppelde controles zijn toegepast | De kaart **Risicobeoordeling** van het paneel |
| **Huidig risico** | Berekend, alleen in een project | Het niveau op een bepaald moment, volgens de werkelijke stand van de herstelacties en controles. Het beweegt tussen het initiële risico en het restrisico. | De weergave **Cartografie** van het tabblad **Risico's** van een project, het paneel **Details van het risico** en de kolom **Huidig risico** van de risicotabel in het paneel van een projectcontrole |

Waarschijnlijkheid en impact worden op een risicoraster geplaatst. Dit raster is voor alle risico's hetzelfde, waardoor de beoordelingen vergelijkbaar blijven. Door het initiële risico en het restrisico te vergelijken, meet u de doeltreffendheid van controles en kunt u herstelkeuzes onderbouwen. In een project kan het restrisico het initiële risico niet overschrijden.

Het huidige risico blijft gelijk aan het initiële risico zolang het restrisico niet is beoordeeld of zolang er geen controle aan het risico is gekoppeld. Het beweegt daarna naar het restrisico naarmate de tests van de gekoppelde controles slagen. Alleen een risico waarvan de **Risicobehandeling** **Risicoreductie** is, kan controles ontvangen, en de kaart ervan toont dan het huidige risico. Zie [Projectimplementatie](../projects/implement.md).

## Controles koppelen

{% columns %}
{% column %}
Klik in de tabel **Geassocieerde controles (n)** op **Controles koppelen**, zoek en selecteer de controles en bevestig. Om een controle te verwijderen, klikt u op het prullenbakpictogram van haar rij (**Verwijderen**): alleen de koppeling wordt verwijderd.

De koppeling toont de hefbomen die het risico verminderen en laat u het effect van controles op het restrisico volgen. In een project kunnen controles alleen aan een risico worden gekoppeld als de **Risicobehandeling** ervan **Risicoreductie** is.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-risks-3.png" alt="Zoeken naar controles om aan een risico te koppelen"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Bedreigingen koppelen

Klik in de tabel **Gekoppelde bedreigingen (n)** op **Bedreigingen koppelen** om bestaande bedreigingen te koppelen, of op **Een bedreiging aanmaken** om er een aan te maken. Een bedreiging beschrijft de gebeurtenis of oorzaak die het risico kan veroorzaken.

De bedreiging "geen toezicht op AI-logs" kan bijvoorbeeld het risico "informatielek via AI-verzoeken" veroorzaken. De koppeling kunt u ook beheren vanuit het paneel van een bedreiging (zie [Bedreigingen](threats.md)).

## Risico's samenvoegen

De risicobibliotheek kan duplicaten bevatten, net als de bibliotheken van controles en tests.

1. Selecteer 2 tot 29 risico's en klik vervolgens op **Samenvoegen** in de bulkacties. De actie verschijnt alleen als er minder dan 30 rijen zijn geselecteerd. Gebruik in het paneel van een risico **⋯** > **Samenvoegen**.
2. Kies in de **Samenvoegtool** de **Referentieversie** en de velden die moeten worden overgenomen. Het samenvoegen neemt de aangevinkte labels, controles en bedreigingen over.

Het werkt op dezelfde manier als bij controles (zie [Controles](controls.md)). Het samenvoegen is onomkeerbaar.
