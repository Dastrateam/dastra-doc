---
description: >-
  Maak een kader aan op basis van een sjabloon van Dastra of importeer het uit
  een JSON- of Excelbestand en pas het daarna aan met een versie.
---

# Importeren en sjablonen van Dastra

Klik in **Conformiteit** > **Bibliotheek** > **Kaders** op **Een kader aanmaken**. Twee van de drie methoden in het venster maken een kader aan dat al is ingevuld: **Ingebouwd sjabloon** en **Een kader importeren**. De derde, **Aangepast**, maakt een leeg kader aan (zie [Een eigen kader aanmaken](custom.md)) en hangt af van uw abonnement.

<figure><img src="../../../../.gitbook/assets/compliance-import-1.png" alt="Venster Een kader aanmaken met de drie aanmaakmethoden" width="700"><figcaption></figcaption></figure>

Een kader dat uit een sjabloon of een bestand is aangemaakt, is meteen **gepubliceerd**. De hoofdstukken en vereisten ervan zijn vergrendeld en de knop **Bewerken** is uitgeschakeld: om ze aan te passen, maakt u een versie aan (zie [Versies van een kader](versions.md)). De naam, het logo en de beschrijving blijven bewerkbaar, net als de [scoremethode](scoring.md), afhankelijk van uw abonnement.

Beide methoden vereisen het importrecht op de bibliotheek.

{% hint style="warning" %}
Een kader aanmaken verbruikt een frameworkcredit van uw organisatie. Als het quotum is bereikt, kunt u de details van een sjabloon nog steeds bekijken, maar u kunt het pas aanmaken nadat u ruimte hebt vrijgemaakt of uw quotum hebt verhoogd. Versies verbruiken geen credit.
{% endhint %}

{% tabs %}
{% tab title="Ingebouwd sjabloon" %}
Een sjabloon van Dastra bevat de structuur van de hoofdstukken, de vereisten, de gekoppelde controles, risico's en bedreigingen, evenals de scoremethode, de drempels en de kernmaatregelen van het kader. Controleer het vóór gebruik: de toepassing herinnert u eraan dat sjablonen louter indicatief zijn en dat Dastra noch hun volledigheid noch hun conformiteit garandeert.

<figure><img src="../../../../.gitbook/assets/compliance-framework-import-template-1.png" alt="Venster Een kader aanmaken met de sjabloonbibliotheek, de bron van de bibliotheek en de taal"><figcaption></figcaption></figure>

{% columns %}
{% column %}
1. Klik op **Een kader aanmaken** en vervolgens op **Ingebouwd sjabloon**.
2. Zoek een sjabloon op naam. Stel zo nodig het filter **Kies de bron van de bibliotheek** in (standaard **Dastra-standaardbibliotheek**; **Partnerbibliotheek** als uw organisatie er een heeft) en de taal. De lijst biedt ook de werkruimten waarin u een rol hebt, alle werkruimten voor een eigenaar, de huidige inbegrepen. Een sjabloon uit een andere werkruimte wordt geladen met uw rechten in die werkruimte.
3. Om een sjabloon te bekijken voordat u het kiest, opent u de details ervan. Het paneel heeft de tabbladen **Details**, **Vereisten**, **Controles**, **Risico's** en **Bedreigingen**. Het tabblad **Details** toont de scoremethode alleen-lezen.
4. Selecteer het sjabloon. Het venster toont een **Voorbeeld**: een simulatie die voor elk item aangeeft of het wordt aangemaakt of bijgewerkt. Een controle, test, risico of bedreiging met dezelfde referentie die al in uw bibliotheek staat, wordt bijgewerkt met de inhoud van het sjabloon. Er wordt nog niets opgeslagen.
5. Klik op **Aanmaken**. Het kader wordt aan uw bibliotheek toegevoegd.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-import-3.png" alt="Voorbeeld van de items die uit het kadersjabloon worden aangemaakt"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

<figure><img src="../../../../.gitbook/assets/compliance-import-2.png" alt="Detailpaneel van een kadersjabloon met de tabbladen Details, Vereisten, Controles, Risico's en Bedreigingen"><figcaption></figcaption></figure>

U kunt opnieuw een kader aanmaken uit hetzelfde sjabloon, ook als er in de werkruimte al een kader met die naam bestaat voor dezelfde taal. Het nieuwe kader krijgt een nummer, bijvoorbeeld "ISO 27001 (2)". Kaders in de prullenbak tellen mee in deze nummering.
{% endtab %}

{% tab title="Een bestand importeren" %}
U kunt een kader importeren dat u zelf hebt voorbereid of uit Dastra hebt geëxporteerd. Voor deze methode hebt u een beschikbare frameworkcredit nodig. Het bestand kan de scoremethode, de drempels en de kernmaatregelen van het kader bevatten.

1. Klik op **Een kader aanmaken** en vervolgens op **Een kader importeren**. Is de bibliotheek leeg, dan wordt de knop **Een kader importeren** ook rechtstreeks aangeboden.
2. Kies het formaat: **Json** voor een .json-bestand, of **Complexe Excel-werkmap** voor een werkmap met meerdere bladen.
3. Klik voor een Excel-werkmap op **Het bestandssjabloon downloaden**: de import gebruikt het om de gegevens te herkennen. Schakel **Native kolomnamen of rapporten gebruiken (aanbevolen voor het importeren van gegevens)** in als uw bestand de native kolomnamen gebruikt.
4. Upload uw bestand, telkens één.
5. Dastra toont eerst een simulatie, zonder iets te wijzigen. De tabel geeft per item aan of het wordt **Gemaakt**, **Bijgewerkt**, **Genegeerd** of **Gesimuleerd**, met de totalen. Controleer de tabel en klik vervolgens op **Valideren** om te importeren.

<figure><img src="../../../../.gitbook/assets/compliance-framework-import-file-1.png" alt="Importvenster van een kader voor een Excel-werkmap met het te downloaden bestandssjabloon en de optie voor native kolommen" width="700"><figcaption></figcaption></figure>

De import maakt het kader en alle items die het bevat aan. Net als bij een sjabloon krijgt het nieuwe kader een nummer als u opnieuw een bestand importeert waarvan de naam en de taal al bestaan.
{% endtab %}
{% endtabs %}

## Bijwerken vanuit het oorspronkelijke sjabloon

Is er een nieuwere versie van het oorspronkelijke sjabloon beschikbaar, dan toont de kaderkaart het label **Beschikbare update** en biedt de pagina van het kader aan om bij te werken. De update maakt een nieuwe gepubliceerde versie aan, die de huidige versie wordt, zonder de eerdere versies of de projecten die ze gebruiken te wijzigen. Zie [Versies van een kader](versions.md).
