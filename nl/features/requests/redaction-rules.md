---
description: >-
  Sla weglakregels op die de werkruimte deelt om dezelfde instructies toe te
  passen op elk document dat met AI wordt weggelakt.
---

# AI-weglakregels

Een weglakregel slaat instructies op die u anders voor elk document opnieuw zou typen. Regels horen bij de werkruimte: alle gebruikers die automatisch weglakken met AI mogen uitvoeren, zien en gebruiken ze, zodat elk document met dezelfde instructies wordt weggelakt. Ze gelden alleen voor automatisch weglakken met AI, niet voor gebieden die u met de hand tekent. U gebruikt ze vanuit het paneel dat is beschreven in [Documenten verbergen](redaction.md).

Een regel heeft:

* een **Naam**, maximaal 100 tekens, uniek in de werkruimte ongeacht hoofdletters;
* een **Aangepaste instructie**, maximaal 600 tekens;
* **Extra zinsdelen om weg te lakken**, maximaal 20;
* de instelling **Standaard toepassen**, gereserveerd voor gebruikers met de machtiging **Geavanceerde configuratie**.

Een regel bevat minstens een instructie of een uitdrukking. Een werkruimte bevat maximaal 50 regels.

## De regels van een weglakking kiezen

De sectie **Weglakregels** van het paneel toont de regels die voor de volgende analyse worden gebruikt, met het label **standaard** bij de regels die standaard worden toegepast.

* Telkens wanneer u een document opent, worden de regels met **Standaard toepassen** gebruikt. U kunt er een weghalen voor het geopende document: ze komt terug wanneer u de volgende keer een document opent.
* Om een regel toe te voegen, klikt u op **Regels toevoegen** (plusicoon) en kiest u de regel in de lijst, die de maker toont. De knop is inactief wanneer alle regels al worden gebruikt.
* Klik op de naam van een gebruikte regel om haar instructie, haar uitdrukkingen en haar maker te zien.
* **Regel weghalen** (kruisje) haalt de regel uit deze weglakking zonder haar te verwijderen.
* De regels die u toevoegt, worden voor u onthouden, in deze browser en voor deze werkruimte: ze worden opnieuw gebruikt, naast de standaardregels, wanneer u de volgende documenten opent. Een regel die u vanuit het paneel aanmaakt, wordt ook onthouden. Een regel weghalen die u had toegevoegd, laat haar vergeten.
* **Reset** gebruikt alleen de standaardregels, ook de regels die u had weggehaald, vergeet de onthouden regels en maakt de velden **Aangepaste instructie** en **Extra zinsdelen om weg te lakken** leeg. Het wijzigt noch het vakje **De eigen gegevens van de betrokkene uitsluiten van weglakking** noch de gebieden op het document.

Zonder gebruikte regel steunt de analyse alleen op de instructies van het document. Heeft de werkruimte nog geen regel, dan meldt de sectie dat: maak er een aan om te beginnen.

## Een regel aanmaken vanuit het paneel

1. Voer de instructies in bij **Aangepaste instructie** en **Extra zinsdelen om weg te lakken**, voer de analyse uit en pas ze aan tot het resultaat u bevalt.
2. Klik op **Regel opslaan**. De knop blijft inactief zolang beide velden leeg zijn en wanneer de werkruimte al 50 regels bevat.
3. Voer in het venster **Nieuwe weglakregel**, dat vooraf met uw instructies is ingevuld, de **Naam** van de regel in. Corrigeer zo nodig de instructie en de uitdrukkingen. Hebt u de machtiging **Geavanceerde configuratie**, selecteer dan **Standaard toepassen** zodat de regel bij elke weglakking voor alle gebruikers wordt gebruikt.
4. Klik op **Opslaan**.

De melding "De regel is aangemaakt." verschijnt. De regel wordt gebruikt voor de huidige weglakking en onthouden voor uw volgende documenten, de twee velden van het paneel worden leeggemaakt en de gebieden die al zijn getekend, veranderen niet. Is de naam al in gebruik, of zijn de instructie en de uitdrukkingen beide leeg, dan blijft het venster open en toont het de fout onder het betrokken veld.

<figure><img src="../../.gitbook/assets/requests-redaction-3.png" alt="Het venster Nieuwe weglakregel met de naam, de instructie, de uitdrukkingen en het vakje Standaard toepassen" width="500"><figcaption><p>Het venster om een regel aan te maken</p></figcaption></figure>

## Een regel bewerken of verwijderen

Klik in het paneel op **Regel bewerken** (potlood) rechts van een gebruikte regel. Het venster **Regel bewerken** toont de maker van de regel. Een wijziging geldt voor de volgende weglakkingen van alle gebruikers van de werkruimte.

Om de regel te verwijderen, klikt u onderaan dit venster op **Regel verwijderen** en bevestigt u. De regel wordt bij volgende weglakkingen niet meer voorgesteld; bestanden die al zijn weggelakt, blijven ongewijzigd.

Uw rechten hangen af van uw rol:

| | Gebruiker die AI-weglakking mag uitvoeren | Dezelfde gebruiker die ook de machtiging **Geavanceerde configuratie** heeft |
| --- | --- | --- |
| Elke regel zien en gebruiken | Ja | Ja |
| Een regel aanmaken | Ja | Ja |
| Een regel bewerken of verwijderen | Zijn eigen regels | Elke regel |
| **Standaard toepassen** selecteren | Nee, het vakje verschijnt niet | Ja |

Eigenaars van de organisatie hebben deze rechten in elke werkruimte. Een knop voor een actie die u niet mag uitvoeren, wordt niet weergegeven.

## De bibliotheek beheren in de instellingen

Gebruikers met de machtiging **Geavanceerde configuratie** vinden alle regels in de instellingen van de werkruimte: sectie **Proces**, **Verzoeken van betrokkenen**, sectie **AI-weglakregels**. De sectie verschijnt alleen als uw abonnement het weglakken van bestanden en het automatisch weglakken met AI omvat. In het paneel biedt het helppictogram van de sectie **Weglakregels**, als u deze machtiging hebt, de link **Weglakregels beheren**, die deze sectie in een nieuw tabblad opent.

Bovenaan de sectie staat het aantal regels met de limiet, bijvoorbeeld "3 regels van 50", naast de knop **Regel toevoegen**. Elke rij toont:

* de naam van de regel, met het label **Standaard toepassen** wanneer het van toepassing is;
* het voorbeeld van de instructie, of **Geen instructie**;
* de maker, met het label **Aangemaakt door**;
* het aantal uitdrukkingen;
* de knoppen **Bewerken** en **Verwijderen**.

Regels zijn op naam gesorteerd. Bestaat er nog geen regel, dan opent de knop **Eerste regel aanmaken** het venster om er een aan te maken. Bij 50 regels zijn de knoppen om aan te maken inactief: verwijder een regel om een nieuwe toe te voegen.

<figure><img src="../../.gitbook/assets/requests-redaction-4.png" alt="De sectie AI-weglakregels van de instellingen voor Verzoeken, met de lijst van regels, hun labels en hun knoppen" width="485"><figcaption><p>De bibliotheek van regels in de instellingen voor Verzoeken</p></figcaption></figure>

## Waarmee de AI rekening houdt

* De uitdrukkingen van elke gebruikte regel en die van het document worden in de tekst gezocht en elke gevonden voorkomen wordt een voorgesteld gebied. Een uitdrukking die in meerdere regels, of in een regel en in de velden van het document voorkomt, wordt maar één keer gezocht, ongeacht hoofdletters: ze levert geen dubbele gebieden op.
* De instructies van de gebruikte regels, daarna die van het document, worden samen naar de AI gestuurd. De limieten voor tekens en uitdrukkingen gelden voor elke regel en voor de velden van het document afzonderlijk, niet voor hun totaal.
* Een gewijzigde regel geldt vanaf de volgende analyse, voor alle gebruikers.
* Het auditlogboek registreert het aanmaken, wijzigen en verwijderen van een regel met haar naam, nooit met haar instructie of haar uitdrukkingen, die persoonsgegevens kunnen bevatten. Die blijven zichtbaar voor de gebruikers die AI-weglakking mogen uitvoeren.
