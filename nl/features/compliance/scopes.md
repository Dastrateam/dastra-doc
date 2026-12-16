---
description: >-
  Een perimeter groepeert organisatorische eenheden om het toepassingsgebied van
  een conformiteitsproject te bepalen. Maak ze aan en hergebruik ze.
---

# Perimeters

Een perimeter groepeert organisatorische eenheden om aan te geven op welk deel van de organisatie een conformiteitsproject van toepassing is. Hij bepaalt waar conformiteit geldt, niet wat er geldt: hij wijzigt de kaders niet.

Een perimeter wordt gedefinieerd op basis van de organisatorische eenheden van de werkruimte. Hij kan de hele onderneming vertegenwoordigen (bijvoorbeeld _Global_), een divisie of een afdeling (_IT_, _HR_), een vestiging, een dochteronderneming of een activiteit. Eenheden kunnen een voor een of in groepen worden geselecteerd, met inachtneming van hun hiërarchie.

## Waar de perimeter wordt gebruikt

* Elk conformiteitsproject heeft een perimeter, die verplicht is. U kiest hem bij het aanmaken van het project, waar de keuzelijst ook **Een perimeter aanmaken** biedt, en u kunt hem daarna wijzigen in de instellingen van het project.
* Het conformiteitsdashboard kan worden gefilterd op **Perimeters** en toont de widget **Conformiteit per perimeter** (zie [Conformiteit](README.md#statistieken)).
* Audits tonen de perimeter van het project.

Eén perimeter kan voor meerdere projecten dienen: zo past u hetzelfde kader toe op meerdere delen van de organisatie en vergelijkt u hun resultaten.

## Lijst van perimeters

**Conformiteit** > **Perimeters** toont de perimeters van de werkruimte in een tabel, met onder meer hun naam, hun organisatorische eenheden, hun maker en hun aanmaakdatum. Klik op een rij om de perimeter te openen. Het menu van de rij biedt **Bewerken** en **Verwijderen**.

## Een perimeter aanmaken

{% columns %}
{% column %}
1. Klik in **Conformiteit** > **Perimeters** op **Een perimeter aanmaken**. Rechts opent een paneel.
2. Vul de **Naam** van de perimeter in (verplicht), bijvoorbeeld _Global_ of _IT & Security_.
3. Voeg desgewenst een **Beschrijving** toe.
4. Selecteer de **Organisatorische eenheden gekoppeld aan de perimeter**. Een perimeter moet minstens één eenheid bevatten. De keuzelijst biedt **Selecteer alle entiteiten** en **Wissen**.
5. Sla op.

Voor een perimeter die al in gebruik is, toont het paneel ook de **Gekoppelde projecten**: klik op een project om het te openen.
{% endcolumn %}

{% column %}
<figure><img src="../../.gitbook/assets/compliance-scopes-1.png" alt="Paneel om een perimeter aan te maken met de naam, de beschrijving en de organisatorische eenheden"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

Voorbeeld van een perimeter voor de hele onderneming:

| Veld | Waarde |
| --- | --- |
| Naam | Global |
| Beschrijving | De hele onderneming |
| Organisatorische eenheden | Global, HR, IT, Factory, Sub / Service |

## Goede praktijken

* Maak een globale perimeter voor transversale initiatieven en beperktere perimeters voor gerichte projecten.
* Hergebruik perimeters in meerdere projecten om de resultaten vergelijkbaar te houden.
* Geef perimeters expliciete namen die de vakafdelingen herkennen.
