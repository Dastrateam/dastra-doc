---
description: >-
  Maak de controles van de bibliotheek aan, documenteer ze en koppel ze aan
  vereisten, tests en risico's, en voeg daarna duplicaten samen.
---

# Controles

Een controle zet een vereiste om in een concrete maatregel die u in de loop van de tijd kunt verifiëren en auditen. Ze kan meerdere vereisten dekken, over meerdere kaders heen worden gedeeld en aan tests en risico's worden gekoppeld. Controles in de bibliotheek hebben geen status: de status van een controle (bijvoorbeeld **Niet geïmplementeerd**) bestaat alleen in een project.

## Waar vindt u de controles

{% tabs %}
{% tab title="Vanuit het kader" %}
In het tabblad **Controles** van de pagina van een kader ziet u de controles die aan de vereisten van het kader zijn gekoppeld, hun type herstelactie en de vereisten die ze dekken. Deze weergave helpt u de dekking van het kader te begrijpen.

De kolommen voor gekoppelde tests en risico's worden standaard niet getoond: voeg ze toe met de kolomkiezer.

<figure><img src="../../../.gitbook/assets/compliance-controls-1.png" alt="Tabblad Controles van een kader met de lijst van controles en hun type herstelactie"><figcaption></figcaption></figure>
{% endtab %}

{% tab title="Vanuit de bibliotheek" %}
**Conformiteit** > **Bibliotheek** > **Controles** toont alle controles van de organisatie, over alle kaders heen. De tegels bovenaan tellen de controles: **Totaal**, **Niet-gekoppelde items**, **Met tests**, **Met risico's** en het aantal **Koppelingen**. De filters zijn **Labels**, **Niet-gekoppelde items**, **Vereisten** en **Kader**.

* **Een controle aanmaken** maakt een controle aan. De pijl ernaast biedt **Importeren** (zie [Uw gegevens importeren](../../general/import.md)).
* Selecteer rijen om de bulkacties weer te geven: **Velden bewerken...**, **Exporteren**, **Samenvoegen** en **Verwijderen**. Het menu van een rij biedt ook de export.

<figure><img src="../../../.gitbook/assets/compliance-controls-2.png" alt="Controlebibliotheek met de tegels, de filters en de lijst van alle controles"><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}

## Een controle aanmaken

1. Klik in de controlebibliotheek op **Een controle aanmaken**.
2. Vul de **Naam van de controle** in. Dastra vult de **Referentie** in met een voorgestelde waarde, die u kunt wijzigen.
3. Bevestig: het paneel **Controle wijzigen** opent zodat u de controle kunt aanvullen. De suggestieknop rechts van de **Referentie** stelt daar een andere waarde voor.

De referentie is de unieke identificatie van de controle in de bibliotheek. Dastra stelt ze voor op basis van de context van de controle en naamgevingsconventies; u kunt ze wijzigen.

<figure><img src="../../../.gitbook/assets/compliance-controls-4.png" alt="Venster om een controle aan te maken met de voorgestelde referentie" width="700"><figcaption></figcaption></figure>

## Controlepaneel

{% columns %}
{% column %}
Het paneel **Controle wijzigen** bevat deze velden:

* **Naam van de controle** (verplicht): de uitgevoerde actie of maatregel;
* **Referentie** (verplicht);
* **Beschrijving** (optioneel);
* **Type herstelactie** (verplicht): **Preventief** als de controle een risico wil voorkomen (opleiding, toegangsregels, validatie vóór de ingebruikname), **Mitigatie** als ze de impact of de waarschijnlijkheid van een bestaand risico wil verminderen (monitoring, detectie, mitigatieplan);
* **Labels**, om controles te categoriseren, op te zoeken en te filteren.

Daarna volgen drie inklapbare secties: **Gekoppelde vereisten (n)**, **Gekoppelde tests (n)** en **Gekoppelde risico's (n)**.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-controls-3.png" alt="Controlepaneel met de velden en de secties Gekoppelde vereisten, tests en risico's"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Vereisten koppelen

Klik in **Gekoppelde vereisten (n)** op **Vereisten koppelen**. Een controle kan antwoorden op meerdere vereisten van één kader en op vereisten uit verschillende kaders. Het venster toont telkens één kader, met een samenvatting van de geselecteerde vereisten, gegroepeerd per kader. In het controlepaneel groepeert de sectie **Gekoppelde vereisten (n)** de vereisten per kader, met het versienummer naast de naam (bijvoorbeeld _Versie 2_). Zo kunt u een interne controle aan een regelgevend kader koppelen en bruggen tussen kaders bouwen.

<figure><img src="../../../.gitbook/assets/compliance-controls-6.png" alt="Venster om een controle aan vereisten te koppelen, met telkens één kader en de samenvatting per kader"><figcaption></figcaption></figure>

### Tests koppelen

[Tests](tests.md) verifiëren het bestaan, de toepassing en de doeltreffendheid van een controle. In **Gekoppelde tests (n)** worden twee knoppen aangeboden: **Tests koppelen** om bestaande tests te koppelen en **Een test aanmaken** om er een aan te maken.

{% columns %}
{% column %}
Om hulp van AI te krijgen:

1. Klik op **Tests koppelen**.
2. Kies **Selecteer of genereer tests met AI**.
3. Blader door de **Bestaande tests** van de bibliotheek en daarna door de **Nieuwe tests** die de assistent voorstelt aan te maken.
4. Selecteer de gewenste tests en bevestig.

Voor deze optie zijn het AI-abonnement voor de module Conformiteit en schrijftoegang tot de bibliotheek vereist. Elke aanroep gebruikt 1 AI-credit.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-controls-5.png" alt="Venster Selecteer of genereer tests met AI met de bestaande tests en de nieuwe tests"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Risico's koppelen

Klik in **Gekoppelde risico's (n)** op **Risico's koppelen** om bestaande [risico's](risks.md) te koppelen, of op **Een risico aanmaken** om er vanuit het paneel een aan te maken. Zo ziet u welke risico's een controle dekt en kunt u het effect ervan op het restrisico beoordelen.

## Controles samenvoegen

In de loop van de tijd kan de bibliotheek overbodige controles bevatten die uit verschillende kaders komen. Voeg ze samen tot één referentiecontrole.

De selectie gebeurt volledig handmatig: Dastra detecteert geen duplicaten, dus u kiest zelf de controles die u wilt consolideren.

1. Selecteer in de bibliotheek of in een project 2 tot 29 controles. De bulkactie **Samenvoegen** verschijnt alleen als er minder dan 30 rijen zijn geselecteerd.
2. Klik op **Samenvoegen**. U kunt ook een controle openen en **⋯** > **Samenvoegen** kiezen: in een stap kiest u dan de andere controles.
3. Kies in de **Samenvoegtool** de controle die u wilt behouden met het keuzerondje van haar kolom: ze draagt het label **Referentieversie**.
4. Vink in de andere kolommen, met het label **Geselecteerde velden behouden**, de velden aan die naar de referentieversie moeten worden overgenomen. **Alles selecteren** vinkt de hele kolom aan.
5. Bevestig. De andere controles worden verwijderd en de projectcontroles die uit de verwijderde controles afkomstig waren, worden aan de behouden controle gekoppeld.

Voor een bibliotheekcontrole neemt het samenvoegen de aangevinkte labels, risico's, tests en vereisten over. Voor een projectcontrole neemt het de vereisten, tests, risico's, labels en eigenaar over.

<figure><img src="../../../.gitbook/assets/compliance-controls-7.png" alt="Selectie van meerdere controles en menu met bulkacties met de optie Samenvoegen"><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/compliance-controls-8.png" alt="Vergelijkingstabel van de controles naast elkaar met selectie van de te behouden waarden"><figcaption><p>De Samenvoegtool toont de controles naast elkaar, met één kolom per controle</p></figcaption></figure>

{% hint style="warning" %}
Het samenvoegen is onomkeerbaar. Controleer de koppelingen van elke controle voordat u bevestigt.
{% endhint %}

Veelvoorkomende gebruiksgevallen:

* meerdere kaderimporten hebben gelijkwaardige controles aangemaakt: het samenvoegen groepeert ze tot één controle;
* een controle die zowel ISO 27001 als de AI-verordening dekt, kunt u verkrijgen door de controles van elk kader samen te voegen;
* vóór een audit maakt het verwijderen van niet-gekoppelde of overbodige controles het dashboard overzichtelijker.
