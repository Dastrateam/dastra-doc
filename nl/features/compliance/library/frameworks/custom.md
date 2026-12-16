---
description: >-
  Maak uw eigen kader aan: hoofdstukken, vereisten, kernmaatregelen en koppeling
  van controles, met AI-hulp voor referenties en controles.
---

# Een eigen kader aanmaken

Met een eigen kader maakt u van een kader dat specifiek is voor uw organisatie items die u in Dastra kunt gebruiken: intern beleid, sectorstandaard, AI-aanpak, beveiliging, kwaliteit of governance. Deze methode hangt af van uw abonnement. Ze verbruikt een frameworkcredit, net als een import.

## Het kader aanmaken

{% columns %}
{% column %}
1. Klik in **Conformiteit** > **Bibliotheek** > **Kaders** op **Een kader aanmaken** en vervolgens op **Aangepast**.
2. Voeg desgewenst een logo toe en vul de **Naam van het kader** in (maximaal 120 tekens, bijvoorbeeld _Custom AI_ of _AI-ISSP, Demo_) en de **Taal van het kader**. De naam en de taal zijn verplicht.
3. Klik op **Aanmaken**.

Het kader wordt als concept aan de bibliotheek toegevoegd en de pagina ervan opent. De taal blijft bewerkbaar in het tabblad **Details**.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-1.png" alt="Venster om een kader aan te maken met het logo, de naam en de taal"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## De editor openen

Een nieuw aangemaakt kader is leeg en de pagina ervan is alleen-lezen. Klik op **Bewerken**: de editor opent en toont **Uw kader is leeg**, met de knoppen **Hoofdstuk aanmaken** en **Vereiste aanmaken**. De link **Terug naar de details van het kader** brengt u terug naar de pagina.

Vanaf de pagina blijven **Publiceren** en het menu **Acties** beschikbaar: **Exporteren** (PDF, Word, Excel, JSON, HTML of Markdown), **Kopie maken** en **Naar de prullenbak verplaatsen**. Met **Herstellen** haalt u een kader uit de prullenbak terug, met **Verwijderen** verwijdert u het definitief.

<figure><img src="../../../../.gitbook/assets/compliance-custom-2.png" alt="Editor van een leeg kader met de knoppen Hoofdstuk aanmaken en Vereiste aanmaken"><figcaption></figcaption></figure>

{% hint style="warning" %}
De editor is alleen beschikbaar voor een conceptversie. De vereisten van een gepubliceerde versie zijn vergrendeld en **Bewerken** is uitgeschakeld: maak een versie aan om ze te laten evolueren (zie [Versies van een kader](versions.md)). De naam, het logo en de beschrijving blijven bewerkbaar, net als de **Taal van het kader**, de **Website url** en, afhankelijk van uw abonnement, de [scoremethode](scoring.md).
{% endhint %}

## Structureren met hoofdstukken

Dastra accepteert hoofdhoofdstukken en subhoofdstukken, op maximaal twee niveaus.

{% columns %}
{% column %}
Klik op **Hoofdstuk aanmaken** en vul in:

* **Referentie**: verplicht, maximaal 50 tekens. Ze moet uniek zijn in het kader, en Dastra controleert de beschikbaarheid terwijl u typt;
* **Naam**: verplicht, maximaal 200 tekens.

Gebruik hoofdstukken om per hoofdthema te groeperen, bijvoorbeeld governance, beveiliging, operaties of toepassingen.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-3.png" alt="Venster om een hoofdstuk aan te maken"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Een vereiste aanmaken

Een vereiste geeft aan waaraan de organisatie moet voldoen. Ze koppelt het kader aan controles.

{% columns %}
{% column %}
Klik op **Vereiste aanmaken** en vul in:

* **Referentie**: verplicht, maximaal 50 tekens;
* **Naam**: verplicht, maximaal 200 tekens;
* **Beschrijving**: optioneel, maximaal 4.000 tekens.

Dastra kan een referentie voorstellen die past bij de naam van de vereiste, het bovenliggende hoofdstuk en de context van het kader. U kunt ze wijzigen.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-4.png" alt="Venster om een vereiste aan te maken met de voorgestelde referentie"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Een vereiste als kernmaatregel markeren

De schakelaar **Kernmaatregel** staat niet in het venster voor het aanmaken.

{% columns %}
{% column %}
1. Klik in de editor op de vereiste om de kaart ervan weer te geven.
2. Klik op **Bewerken** op de kaart.
3. Schakel **Kernmaatregel** in: een niet-conforme kernmaatregel is een majeure non-conformiteit.
4. Klik op **Opslaan**.

In de boom verschijnt dan een label **Sleutel** bij de vereiste. Alleen vereisten kunnen kernmaatregelen zijn, hoofdstukken niet. Het effect in audits wordt beschreven in [Scoremethode](scoring.md).
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-5.png" alt="Kaart van een vereiste in bewerkingsmodus met de schakelaar Kernmaatregel"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Hoofdstukken en vereisten organiseren

Het menu van elk item in de boom biedt:

* **Hernoemen**, voor een hoofdstuk;
* **Verplaatsen naar**, om een ander hoofdstuk of het **Hoogste niveau van het kader** te kiezen;
* **Verwijderen**.

U kunt items ook opnieuw ordenen met slepen en neerzetten. Elke vereiste toont het aantal gekoppelde controles, tests en risico's, wat haar dekkingsniveau aangeeft.

<figure><img src="../../../../.gitbook/assets/compliance-custom-6.png" alt="Verplaatsmenu van een vereiste in de boom van het kader" width="730"><figcaption></figcaption></figure>

## Controles aan een vereiste koppelen

Controles zijn de concrete maatregelen die conformiteit met een vereiste aantonen. Open de vereiste: de knop **Controles toevoegen** opent een venster met twee opties. Het menu ervan biedt ook **Een controle aanmaken**, om een nieuwe aan te maken.

<figure><img src="../../../../.gitbook/assets/compliance-custom-7.png" alt="Keuze tussen bestaande controles koppelen of aanmaken of koppelen met AI"><figcaption></figcaption></figure>

### Bestaande controles koppelen

{% columns %}
{% column %}
Kies **Controles koppelen**, selecteer een of meer controles die al in de bibliotheek staan en koppel ze aan de vereiste. Eén controle kan op meerdere vereisten antwoorden: ze wordt dan door die vereisten gedeeld.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-8.png" alt="Lijst van bestaande controles om aan een vereiste te koppelen"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Aanmaken of koppelen met AI

{% columns %}
{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-9.png" alt="Venster Aanmaken of koppelen met AI met de bestaande controles en de voorgestelde nieuwe controles"><figcaption></figcaption></figure>
{% endcolumn %}

{% column %}
Kies **Aanmaken of koppelen met AI**. Op basis van de inhoud van de vereiste, de context van het kader en de controles van de bibliotheek spoort de assistent de relevante bestaande controles op en stelt hij voor de ontbrekende aan te maken. Een controle die zo wordt aangemaakt, krijgt zijn beschrijving, zijn koppeling aan de vereiste en de bijbehorende tests. Voor deze optie zijn het AI-abonnement voor de module Conformiteit en schrijftoegang tot de bibliotheek vereist, en elke aanroep gebruikt 1 AI-credit.
{% endcolumn %}
{% endcolumns %}
