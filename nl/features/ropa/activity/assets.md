---
description: >-
  Lijst de activa, binnen of buiten de organisatie, op die de
  verwerkingsactiviteit ondersteunen.
---

# Activa

Hier lijst u de activa op, binnen of buiten de organisatie (toepassingen, software, middelen, gebouwen enzovoort), die de uitvoering van de verwerkingsactiviteit ondersteunen.

_Gebruikt u bijvoorbeeld crm-software, voeg die dan aan deze lijst toe._

Deze informatie is niet verplicht voor het register, maar met haar brengt u de toepassingsketen in kaart die de gegevens met elkaar verbindt.

Het doel is u te helpen de gegevensdragers te beheersen en uw activa te koppelen aan uw gegevenscatalogus.

Zo kunt u de soorten gegevens opgeven die met deze verwerkingsactiviteit worden verwerkt.

NB: activa zijn niet noodzakelijk gekoppeld aan verwerkers. Het kan bijvoorbeeld gaan om software die op uw eigen server is geïnstalleerd, zonder enige tussenkomst van de uitgever bij de verwerking van persoonsgegevens.

## Activa aan de verwerkingsactiviteit koppelen

1. Klik in de sectie **Activa** op **Activum koppelen**.
2. Zoek de te koppelen activa en selecteer ze. Bestaat een activum nog niet, klik dan op **Activum toevoegen** om het aan te maken.

De gekoppelde activa staan in een tabel. Voor elk activum kunt u:

* op het potloodpictogram (tooltip **Beschrijving toevoegen**) klikken, dat wordt getoond zolang het activum geen beschrijving heeft, om de rol van dit activum in deze verwerkingsactiviteit te beschrijven;
* op **Gegevens synchroniseren** klikken om de gegevens van het activum in de verwerkingsactiviteit te importeren (zie hieronder);
* het menu **...** gebruiken om het activum te **Bewerken**, **Beschrijving toevoegen** of **Beschrijving bewerken**, of uit de verwerkingsactiviteit te **Verwijderen**.

De beschrijving van elk activum staat onder zijn naam, op maximaal twee regels. Om ze te wijzigen, klikt u erop of gebruikt u het menu **...**.

<figure><img src="../../../.gitbook/assets/ropa-assets-1.png" alt="Tabel met activa van een verwerkingsactiviteit met de beschrijving van elk activum onder zijn naam" width="1064"><figcaption><p>De beschrijving van het activum in deze verwerkingsactiviteit, onder de naam van het activum</p></figcaption></figure>

## De gegevens van een activum met de verwerkingsactiviteit synchroniseren

Een activum kan al zijn gedocumenteerd in uw datamapping, met zijn uitgever, zijn datasets en zijn beveiligingsmaatregelen. In plaats van die informatie opnieuw in te voeren, kopieert u ze naar de verwerkingsactiviteit.

1. Klik op de rij van het activum op **Gegevens synchroniseren**. Het venster **Gegevens van het activum synchroniseren met de verwerking** toont de elementen die aan de verwerkingsactiviteit zouden worden toegevoegd:
   * **Uitgever van het activum om als verwerker toe te voegen**, met zijn doorgifteland of -landen;
   * **Dataset gekoppeld aan dit activum**;
   * **Categorieën van betrokkenen (gekoppeld aan datasets)** van de geselecteerde datasets;
   * de beveiligingsmaatregelen van het activum.
2. Selecteer de toe te voegen elementen, of vink **Alles selecteren** aan.
3. Klik op **Toevoegen**.

De geselecteerde elementen worden toegevoegd aan de overeenkomstige secties van de verwerkingsactiviteit: de uitgever wordt een ontvanger van de categorie **Verwerkers** in de sectie **Ontvangers**, de datasets komen in de sectie **Gegevens**, de categorieën van betrokkenen in de sectie **Betrokkenen** en de beveiligingsmaatregelen in de sectie **Maatregelen**. Is er een land ingesteld voor het activum of voor zijn uitgever, dan wordt ook een doorgifte naar dat land aan de ontvanger toegevoegd: controleer die in de sectie **Ontvangers**.

Een pictogram in de knop **Gegevens synchroniseren** toont in een tooltip of de gegevens van het activum **Gesynchroniseerd** of **Niet gesynchroniseerd** zijn, of wanneer ze voor het laatst zijn gesynchroniseerd als het activum sindsdien is gewijzigd.
