---
description: >-
  Leer hoe u een vragenlijst plant met Dastra: snelle creatie, een campagne met
  uitnodigingen, een uitnodigingslink en een AI-ondersteunde reactie.
---

# Een audit of PIA plannen

Een vragenlijst plannen betekent een sjabloon naar de respondenten versturen, of de vragenlijst zelf beantwoorden. Deze pagina behandelt de vier creatiemodi, de planningsinstellingen en de koppeling met andere objecten in Dastra.

## Een planning starten

Zodra het sjabloon voor de vragenlijst is gemaakt en aangepast, klikt u op **Plan een audit**. De knop staat in de lijst **Vragenlijstsjablonen**, boven aan de pagina van een sjabloon en, voor PIA-, TIA- en LIA-vragenlijsten, in de betreffende verwerkingsactiviteit (zie [Effectbeoordeling (PIA / DPIA)](types/dpia.md)).

Het venster **Een vragenlijst plannen** biedt vier creatiemodi.

<figure><img src="../../.gitbook/assets/questionnaires-schedule-1.png" alt="Venster Een vragenlijst plannen met de vier creatiemodi"><figcaption><p>De vier creatiemodi van een vragenlijst</p></figcaption></figure>

### Snelle vragenlijst

**Snelle vragenlijst**: u beantwoordt de vragenlijst zelf en slaat de configuratie over. Dastra maakt de vragenlijst meteen aan, met u als respondent en als goedkeurder, zonder beoordelingsstap of uitnodiging per e-mail, en opent het antwoordformulier. Deze modus past bij interne zelfevaluaties.

### Vragenlijstcampagne

**Vragenlijstcampagne**: u nodigt gebruikers, teams en actoren uit om de vragenlijst te beantwoorden. Deze modus opent het planningsformulier dat in de volgende paragraaf wordt beschreven. Interne en externe respondenten ontvangen een e-mail met een link naar een onlineomgeving waar ze hun antwoorden invullen. Mensen die niet hebben gereageerd, nodigt u opnieuw uit met **Uitnodigingen versturen** in het menu van de reactie.

### Uitnodigingslink

**Uitnodigingslink**: u deelt de link naar uw vragenlijst. In het venster dat opent:

1. Kies de **Organisatorische eenheid** en, als het sjabloon aan een objecttype is gekoppeld, het betreffende object.
2. Klik op **Link kopiëren** en deel de link.

Deze modus schakelt het delen via een link voor het sjabloon zelf in: er is geen schakelaar om aan te zetten. Iedereen met de link wordt respondent van de vragenlijst. Bij elke toegang wordt een vragenlijst gegenereerd en de link blijft beschikbaar tot u hem uitschakelt: zet de optie uit om reeds verstuurde links ontoegankelijk te maken. Komt het e-mailadres dat de respondent invult overeen met een Dastra-account, dan wordt het overgenomen naar de aanmeldstap, en de respondent wordt rechtstreeks naar de identiteitsprovider van zijn organisatie gestuurd als SSO is ingesteld.

Om de link terug te vinden of later uit te schakelen opent u de pagina van het sjabloon en klikt u onder de titel op de knop **Toegang**. Het venster **Instellingen voor delen via link** opent, met de schakelaar **Enable the ability to respond to the questionnaire by link**. Hetzelfde venster is beschikbaar via het menu naast **Plan een audit**. Een sjabloon dat in een Trust Center wordt gebruikt, kan niet worden uitgeschakeld zolang het niet uit dat Trust Center is verwijderd.

<figure><img src="../../.gitbook/assets/questionnaires-schedule-5.png" alt="Venster Instellingen uitnodigingslink met de deelschakelaar en de te kopiëren link"><figcaption><p>De instellingen voor het delen van een sjabloon via een link</p></figcaption></figure>

#### Wat de respondent ziet

De respondent voert zijn e-mailadres in en geeft daarna op voor welke organisatie hij antwoordt. Deze vraag komt vóór elke nieuwe vragenlijst, ongeacht of de respondent een account heeft in de werkruimte van het sjabloon.

* Een respondent zonder account die de link voor het eerst opent, vult **Volledige naam** en **Organisatie** in op hetzelfde scherm.
* In de andere gevallen toont een scherm **Voor welke organisatie antwoordt u?** alleen het veld **Organisatie**. Dit geldt voor een respondent die een account heeft, voor een respondent die dit sjabloon al heeft beantwoord en voor een klik op **Een nieuw antwoord aanmaken** in de lijst van zijn laatst actieve vragenlijsten.

Het veld **Organisatie** is verplicht en beperkt tot 120 tekens: de knop **Ga verder** blijft uitgeschakeld zolang het leeg is. Voor een respondent met een account wordt het vooraf ingevuld met de naam van de organisatorische eenheid van de link wanneer die eenheid een entiteit is, of met de naam van de eerste entiteit erboven in het organigram wanneer het een afdeling is. De respondent kan deze waarde wijzigen.

#### Naam van de gegenereerde vragenlijst

De vragenlijst draagt de naam van de organisatie, gevolgd door de naam van de respondent tussen haakjes, zonder de naam van het sjabloon: bijvoorbeeld "Acme Consulting (Jean-Marc Dupont)". In de lijst van vragenlijsten van een sjabloon ziet u in één oogopslag welke organisatie is beoordeeld en wie heeft geantwoord. Deze naam verschijnt ook in de aanmaakmelding en in de export van de lijst.

De naam van de respondent is de naam van zijn Dastra-account, of die hij bij zijn eerste toegang heeft getypt. Een respondent zonder account die terugkomt, behoudt de naam van zijn vorige antwoord. Een naam van meer dan 150 tekens wordt ingekort: alleen de naam van de respondent wordt afgekapt en eindigt op "...", de organisatie blijft volledig. U kunt de vragenlijst vanaf haar pagina hernoemen.

De organisatie wordt alleen in de naam van de vragenlijst bewaard: er is geen speciale kolom of filter. Vragenlijsten die via een e-mailuitnodiging zijn aangemaakt, behouden de naam die u bij het plannen hebt gegeven, en vragenlijsten die vóór versie 3.0.1 zijn gegenereerd, worden niet hernoemd.

### AI-ondersteunde reactie

**Antwoord met AI-ondersteuning**: u bespaart tijd door met AI een reactie op een vragenlijst te genereren. Dit is een creatiemodus, geen actie in een vragenlijst die al openstaat. De optie is grijs wanneer de AI-functie voor vragenlijsten niet is ingeschakeld voor uw organisatie.

In het venster **Antwoord met AI-ondersteuning**:

1. Vul de **Naam van de vragenlijst** in en kies de **Organisatorische eenheid**.
2. Selecteer, als het sjabloon aan een object is gekoppeld, het betreffende item: de gegevens ervan worden naar de AI gestuurd.
3. Voeg zo nodig aanwijzingen toe bij **Geef gedetailleerde instructies aan de assistent** (maximaal 300 tekens).
4. Kies de **Answer language**. De antwoorden worden in die taal geschreven, ongeacht de taal van de interface, en Dastra onthoudt de keuze van de ene generatie op de andere.
5. Voeg met **Voeg een document toe** maximaal drie documenten toe (PDF, Word, Markdown, HTML, JSON, CSV of tekst: projectnotities, beveiligingsbeleid, verwerkersovereenkomst, bestaande analyse enzovoort), of geef een websiteadres op bij **Website-URL**.
6. Klik op **Genereren**.

Dastra maakt de vragenlijst aan, met u als respondent en als goedkeurder, vult de antwoorden in die de AI voorstelt en opent de vragenlijst. Controleer elk antwoord, pas het zo nodig aan en rond de vragenlijst daarna af zoals elke andere reactie. Deze modus is vooral nuttig voor lange vragenlijsten zoals DPIA's, TIA's of LIA's, wanneer u al over documentatie beschikt.

Een indicator **Gebruik** verschijnt zodra uw quotum aan AI-credits 80 % bereikt. De generatie wordt geblokkeerd wanneer het quotum is overschreden.

{% hint style="info" %}
Het gebruik van de AI-ondersteunde reactie verbruikt AI-credits. Zie de pagina [AI-assistent](../general/ai-assistant/README.md) voor details over uw quotum en gebruik.
{% endhint %}

<figure><img src="../../.gitbook/assets/questionnaires-schedule-6.png" alt="Venster AI-ondersteunde reactie met de instructies, de antwoordtaal en de bijlagen"><figcaption><p>Het antwoord op een vragenlijst genereren met AI</p></figcaption></figure>

## Planningsinstellingen

De modus **Vragenlijstcampagne** opent een formulier met vier secties.

<figure><img src="../../.gitbook/assets/questionnaires-schedule-2.png" alt="Planningsformulier voor vragenlijsten, sectie Algemene informatie"><figcaption><p>De sectie Algemene informatie van het planningsformulier</p></figcaption></figure>

### Algemene informatie

* **Naam van de vragenlijst** en **Organisatorische eenheid** zijn verplicht.
* **Auditobject** verschijnt wanneer het sjabloon aan een objecttype is gekoppeld (zie de paragraaf "De vragenlijst koppelen aan andere objecten in Dastra" hieronder).
* **De vragenlijst vooraf invullen** kopieert de velden van het gekoppelde object naar de antwoorden. Voor een sjabloon van het type PIA heet de optie **Vul de DPIA automatisch in met de gegevens van de verwerkingsactiviteit**.
* **Beoordelingsstap uitschakelen** publiceert de reactie zodra de respondenten die hebben afgerond (zie [Een vragenlijst valideren](validate.md)).

### Respondenten

Kies eerst de antwoordmodus:

* **Individuele audit**: elke respondent beantwoordt zijn eigen vragenlijst. Voegt u meerdere respondenten toe, dan genereert Dastra voor elk van hen een aparte vragenlijst. Deze modus past bij het verzamelen van vergelijkbare informatie bij meerdere personen of entiteiten (beoordelingen van leveranciers, evaluaties per afdeling) en het opstellen van geconsolideerde rapportages.
* **Collaboratieve audit**: de respondenten werken samen aan dezelfde vragenlijst. Deze modus past bij lange of multidisciplinaire vragenlijsten waarbij meerdere teams betrokken zijn (bijvoorbeeld een DPIA waarvoor juridische, IT- en businessteams input leveren).

Klik daarna op **Respondenten toevoegen**:

* **Gebruikers toevoegen** en **Een team toevoegen** voor Dastra-gebruikers;
* **Externe e-mailadressen toevoegen** voor externe respondenten;
* **E-mailadressen van actoren toevoegen** om het contactadres van actoren in uw werkruimte te gebruiken;
* **Voeg uzelf toe als respondent**;
* **E-mailadressen importeren uit een .csv-bestand**, met de kolommen `email` en `displayName` (UTF-8, puntkomma als scheidingsteken).

Een vragenlijst accepteert maximaal 50 respondenten. Elke respondent kan verplicht zijn of niet: de reactie gaat naar de status in afwachting van validatie zodra alle verplichte respondenten hun antwoorden hebben afgerond.

<figure><img src="../../.gitbook/assets/questionnaires-schedule-3.png" alt="Sectie Respondenten met de keuze tussen individuele en collaboratieve vragenlijst"><figcaption><p>De sectie Respondenten van het planningsformulier</p></figcaption></figure>

### Uitnodigingen

* **Deadline**: de uiterste datum en tijd om te antwoorden. Ze wordt voorgesteld op basis van het **Aantal dagen vóór de deadline** van het sjabloon.
* **Uitnodigingen per e-mail verzenden**: schakel de optie uit als u de toegangslinks liever zelf verstuurt. Schrijf anders het **Uitnodigingsbericht**, of hergebruik een berichtsjabloon met **Selecteer een sjabloon**.
* **Melding inplannen**: kies een **Datum van de melding**, binnen de komende 70 uur.

Een externe respondent moet mogelijk zijn identiteit bevestigen met een code van 6 cijfers die per e-mail wordt verstuurd voordat hij toegang krijgt tot de vragenlijst. De [veelgestelde vragen](faq.md) leggen uit wanneer.

<figure><img src="../../.gitbook/assets/questionnaires-schedule-4.png" alt="Sectie Uitnodigingen met de deadline, de uitnodigingen per e-mail en het bericht"><figcaption><p>De sectie Uitnodigingen van het planningsformulier</p></figcaption></figure>

### Goedkeurders

Goedkeurders controleren de reacties en valideren de vragenlijst. Kies minstens één van de **Vereiste goedkeurders** en schakel zo nodig **Voeg optionele goedkeurders toe** in. Het volledige proces staat in [Een vragenlijst valideren](validate.md).

## Reacties importeren

Om reacties te importeren die u al hebt verzameld, opent u de pagina van het sjabloon, klikt u op de pijl naast **Plan een audit** en daarna op **Antwoorden importeren**. Download het xlsx-sjabloonbestand, vul het in volgens de vereiste indeling voor elke vraag en importeer het daarna (xlsx of csv).

## Terugkerende vragenlijsten en vernieuwing

Antwoord in de configuratie van het sjabloon **Ja** op **Moet deze vragenlijst regelmatig worden uitgevoerd?** en stel de **Dagen tussen antwoorden** in. Een gevalideerde reactie toont dan de datum waarop ze moet worden vernieuwd, en het label **Te vernieuwen** markeert in de lijsten de reacties die moeten worden vernieuwd.

Om een reactie te vernieuwen opent u de reactie en kiest u **Vragenlijst vernieuwen** in het menu. U kunt de versie van het sjabloon kiezen en daarna aangeven of de vernieuwde vragenlijst de antwoorden van de vorige behoudt. Antwoordt u **Nee**, dan begint u met een lege vragenlijst en worden de oude antwoorden gearchiveerd.

## De vragenlijst koppelen aan andere objecten in Dastra

U kunt de vragenlijst koppelen aan een andere module van Dastra. Kies in de configuratie van het sjabloon, nadat u het een naam en een beschrijving hebt gegeven, een objecttype bij **Gekoppeld aan**. De mogelijke objecten zijn actoren, activa, verwerkingsactiviteiten, datalekken, verzoeken, beveiligingsmaatregelen, datasets, risicobeoordelingen, AI-systemen en contracten.

<figure><img src="../../.gitbook/assets/questionnaires-schedule-2.png" alt="Planningsformulier met het aan de reactie gekoppelde onderwerp"><figcaption><p>Het veld Auditobject bij het plannen</p></figcaption></figure>

Bestaat het sjabloon al, dan kunt u er achteraf nog een object aan koppelen: open het menu van het sjabloon (de drie puntjes), klik op **Instellingen** en vul **Gekoppeld aan** in.

Wanneer u de vragenlijst daarna plant, verschijnt het veld **Auditobject**. Met de selector kiest u het exacte object waaraan u de reactie koppelt.

{% hint style="info" %}
U kunt een vragenlijst maar aan één object in Dastra koppelen.
{% endhint %}

## Directe toegang tot een DPIA vanuit een verwerkingsactiviteit

Voor vragenlijsten van het type PIA start u de effectbeoordeling vanuit een verwerkingsactiviteit. In de stap **Impactanalyse** van de verwerkingsactiviteit opent de knop **DPIA aanmaken** de bijbehorende vragenlijst zonder de verwerkingsactiviteit te verlaten.
