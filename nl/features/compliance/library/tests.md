---
description: >-
  Definieer de tests die uw controles verifiëren: procedure, frequentie,
  bewijs, automatische connectoren en AI-analyse van bewijs.
---

# Tests

Een test bepaalt hoe en hoe vaak een controle wordt geverifieerd en op welk bewijs die verificatie steunt. Hij verbindt controles, verzameld bewijs en de conformiteitsresultaten die in de loop van de tijd worden waargenomen. Hij beantwoordt één vraag: wordt de controle echt toegepast en is ze doeltreffend?

Een test is gekoppeld aan een of meer referentiecontroles, wordt uitgevoerd volgens een vastgelegde frequentie en wordt in conformiteitsprojecten gebruikt om bewijs en bruikbare resultaten te leveren.

## Lijst van tests

**Conformiteit** > **Bibliotheek** > **Tests** toont alle beschikbare tests: hun type (handmatig of geautomatiseerd), hun aanmaakdatum en hun gekoppelde controles. De filters zijn **Niet-gekoppelde items**, **Vereisten**, **Type** en **Kader**. Ze helpen u tests te herkennen die in meerdere contexten worden hergebruikt en tests die aan geen enkele controle zijn gekoppeld.

<figure><img src="../../../.gitbook/assets/compliance-tests-1.png" alt="Testbibliotheek met het type, de gekoppelde controles en de filters"><figcaption></figcaption></figure>

* **Een test aanmaken** maakt een test aan. De pijl ernaast biedt **Importeren** (zie [Uw gegevens importeren](../../general/import.md)).
* Selecteer rijen om de bulkacties weer te geven: **Velden bewerken...**, **Exporteren**, **Samenvoegen** en **Verwijderen**.

## Een test aanmaken en configureren

Klik op **Een test aanmaken**, vul de **Referentie** en de **Naam van de test** in en bevestig: het paneel **Test bewerken** opent.

{% columns %}
{% column %}
Het paneel bevat:

* de **Naam** en de **Referentie** van de test, met een knop om een referentie voor te stellen;
* de **Frequentie van de test**, voor een handmatige test;
* de **Samenvatting**: het doel van de test, de te volgen procedure en het verwachte bewijs;
* de sectie **Automatisering**, met **Koppeling toevoegen** (zie hieronder);
* bovenaan het paneel de knop **Bijbehorende referentiecontroles**, waarmee u controles koppelt en ontkoppelt.

Deze informatie stuurt de uitvoering van de test in een project.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-tests-2.png" alt="Testpaneel met de naam, de referentie, de frequentie, de samenvatting en de sectie Automatisering"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Handmatige tests

Een test is standaard handmatig. Hij steunt op een menselijke handeling: een documentenonderzoek, een gesprek met de teams, de controle van een register, een eenmalige audit van een proces.

Wanneer een handmatige test aan een project wordt toegevoegd, moet het bewijs regelmatig worden bijgewerkt, volgens de frequentie die in de test is vastgelegd (maandelijks, driemaandelijks, jaarlijks enzovoort). Zo blijft het bewijs actueel.

### Testvenster in een project

In een project opent een test in een venster met tabbladen:

* **Testdetails**: label, **Eigenaar van de test**, status, **Testprocedure**, **Frequentie van de test** en bewijs;
* **Gerelateerde controles**: de controles die de test verifieert;
* **Testbevindingen**: de problemen die auditors bij deze test hebben gemeld (zie [Audits](../projects/audits.md));
* **Context**: het project, de kaders en de perimeter waartoe de test behoort.

Hoe u bewijs toevoegt en een test uitvoert en valideert, staat beschreven in [Conformiteitsmonitoring](../projects/monitoring.md). In een project biedt het menu **⋯** van een test in het paneel van een controle ook **Kopie maken**, dat een kopie van de test maakt die aan dezelfde controle is gekoppeld (zie [Projectimplementatie](../projects/implement.md)).

## Geautomatiseerde tests met connectoren

Naast handmatige tests kunt u geautomatiseerde tests configureren met de connectoren van Dastra, ook automatische bewijsverzamelaars genoemd. Een geautomatiseerde test bevraagt rechtstreeks elementen van de werkruimte, verzamelt bewijs en verifieert de conformiteit aan de hand van vastgelegde criteria. Hij is geschikt voor terugkerende of gestructureerde controles.

### Een connector op een test installeren

1. Open een handmatige test en klik op **Koppeling toevoegen**.
2. Selecteer de connector in **Kies een automatische bewijsverzamelaar om te installeren**.

<figure><img src="../../../.gitbook/assets/compliance-tests-3.png" alt="Venster om een automatische bewijsverzamelaar te kiezen die op een test wordt geïnstalleerd"><figcaption></figcaption></figure>

3. Stel de **Frequentie van de test** in (in dagen, maanden of jaren) en configureer de standaardwaarden van de connector.
4. Klik op **Valideren**. Het verzamelen van bewijs start onmiddellijk met deze configuratie.

Klik vervolgens op **Uitvoeren** om het verzamelen op aanvraag opnieuw uit te voeren. Elke uitvoering wordt opgeslagen als bewijs van de test. Als de configuratie van een connector ongeldig is, blijft het automatisch verzamelen uitgeschakeld totdat u de configuratie corrigeert.

### Beschikbare connectoren

| Connector | Verzamelt |
| --- | --- |
| **Verzamel audits** | De vragenlijsten van de werkruimte, volgens criteria. |
| **Verzamel een contract of beleid** | Een contract of beleidsdocument, bijvoorbeeld om te controleren of het aanwezig en bijgewerkt is. |
| **Verzamel het register van actoren** | De stakeholders (derden) van de werkruimte. |
| **Verzamel het register van AI-systemen** | Het register van AI-systemen, bijvoorbeeld om hun documentatie te controleren. |
| **Verzamel het register van activa** | De activa van de werkruimte. |
| **Verzamel datalekken** | De incidenten van de werkruimte. |
| **Verzamelt verwerkingsactiviteiten** | De verwerkingsactiviteiten van het register. |
| **HTTP-verzoek** | Het resultaat van een verzoek aan een willekeurige API of een willekeurig eindpunt (zie hieronder). |

Een geautomatiseerde test kan bijvoorbeeld nagaan of elk AI-systeem actuele, conforme documentatie heeft, zonder handmatige tussenkomst.

## Connector HTTP-verzoek

Dastra laat u geen andere connectoren aanmaken: de connector **HTTP-verzoek** is de generieke. Hij bevraagt elke beschikbare API of elk eindpunt, bijvoorbeeld om een tool van derden te bevragen, het bestaan of de status van een resource te controleren of een technische of documentaire controle te automatiseren.

<figure><img src="../../../.gitbook/assets/compliance-tests-4.png" alt="Configuratievenster van de connector HTTP-verzoek met de velden URL en HTTP Method en de tabbladen Auth, Headers, URL-parameters en Body"><figcaption><p>De configuratie van de connector HTTP-verzoek, met de tabbladen Auth, Headers, URL-parameters en Body</p></figcaption></figure>

U bouwt het verzoek op zonder JSON te schrijven:

| Veld | Beschrijving |
| --- | --- |
| **URL** | Het te bevragen eindpunt. Verplicht, in de indeling `http://` of `https://`. |
| **HTTP Method** | `GET` of `POST`. |
| Tabblad **Auth** | Kies de **Authenticatie**: **Geen**, **API-sleutel**, **Autorisatietoken (Bearer)** of **Basisauthenticatie (Basic)**. De bijbehorende header wordt automatisch aan elk verzoek toegevoegd. |
| Tabblad **Headers** | Eigen headers als sleutel/waarde-paren, verzonden naast de authenticatie. |
| Tabblad **URL-parameters** | Queryparameters als sleutel/waarde-paren, aan de URL toegevoegd. |
| Tabblad **Body** | **Hoofdtekst van het verzoek** in JSON-indeling. |

Gevoelige velden (API-sleutel, token, wachtwoord) zijn standaard afgeschermd; met een oogpictogram maakt u ze tijdelijk zichtbaar. Alleen-lezen voorbeelden tonen wat er wordt verzonden: **Headers die worden verzonden**, **URL die wordt aangeroepen** en **Hoofdtekst van het verzoek die wordt verzonden**, waarbij gevoelige waarden afgeschermd blijven.

### Resultaat van het verzoek

De test slaagt wanneer het eindpunt antwoordt met een HTTP-code uit de 2xx-reeks. Een antwoord groter dan 10 MB wordt geweigerd en het verzoek wordt na 30 seconden onderbroken. Elke uitvoering wordt als bewijs opgeslagen in het conformiteitsproject en de test wordt opnieuw uitgevoerd volgens de **Frequentie van de test** die u bij de installatie van de connector hebt gekozen. De succescriteria kunt u niet configureren.

## Bewijs bijvoegen vanuit Bestandsbeheer

{% columns %}
{% column %}
Om bewijs aan een test toe te voegen, kunt u een bestand selecteren dat al in het **Bestandsbeheer** van Dastra staat, zonder het opnieuw te importeren. Klik in het venster **Bewijs toevoegen** op **Bestandsverkenner**.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-tests-5.png" alt="Venster Bewijs toevoegen met de knop Bestandsverkenner"><figcaption><p>Met de knop Bestandsverkenner selecteert u bewijs dat al in Bestandsbeheer staat</p></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## AI-analyse van bewijs

Dastra kan het bewijs dat aan een test is gekoppeld analyseren en aangeven of het overeenkomt met wat de procedure verwachtte. Deze analyse helpt de auditor beslissen: ze vervangt zijn oordeel nooit en accepteert of weigert geen bewijs namens hem.

### Werking van de analyse

Wanneer u bewijs aan een test toevoegt, vergelijkt de AI de inhoud ervan met het label en de beschrijving van de testprocedure. Het resultaat verschijnt in de kolom **AI-beoordeling** van de bewijstabel, als een gekleurde badge:

| Beoordeling | Betekenis |
| --- | --- |
| **Correct** | Het bewijs komt overeen met de procedure. |
| **Waarschijnlijk correct** | Het bewijs lijkt overeen te komen, een menselijke controle wordt aanbevolen. |
| **Niet correct** | Het bewijs komt niet overeen met de procedure. |
| **Onbekend** | De AI kan geen conclusie trekken. |

Houd de muisaanwijzer boven de badge om het **Document** (samenvatting van het geanalyseerde document), het **Vertrouwen in de analyse** (van 0 tot 100%) en de **Details** weer te geven die de beoordeling onderbouwen.

De analyse past zich aan het type bewijs aan:

| Soort bewijs | Analysemethode |
| --- | --- |
| Afbeelding (schermafdruk, JPEG, PNG enzovoort) | Visuele analyse van de inhoud door een visueel model |
| Document (PDF, Word) | Extractie van de tekst, daarna analyse van de tekst |

De tooltip van de kolomkop **AI-beoordeling** herinnert aan deze methode.

### Activering en instellingen

De functie hangt af van het AI-abonnement voor de module Conformiteit. Ze is standaard ingeschakeld in werkruimten die sinds versie 2.0.3 zijn aangemaakt. In een oudere werkruimte blijft ze uitgeschakeld totdat een beheerder ze inschakelt: open **Instellingen van de werkruimte** > **Conformiteit** (de pagina met de conformiteitsinstellingen) en schakel de optie **Automatische AI-analyse van bewijzen** in.

{% hint style="info" %}
Zolang de optie niet is ingeschakeld, worden er geen bewijsgegevens naar het AI-model verzonden.
{% endhint %}

Om de analyse uit te schakelen klikt u op **Ik wil deze analyse uitschakelen** in de tooltip van een resultaat: de link leidt naar de conformiteitsinstellingen. Het AI-model dat wordt gebruikt, wordt geconfigureerd volgens de keuze van uw organisatie, in de instellingen van de AI-assistent (modelfamilie of aangepaste AI-provider).

### Grenzen van de analyse

* Ze accepteert of weigert bewijs niet automatisch: de eindbeslissing blijft bij de auditor.
* Ze wijzigt de status van de test niet.
* Ze is niet bindend: een beoordeling **Onbekend** of **Waarschijnlijk correct** geeft aan dat een menselijke controle wordt aanbevolen.

## Tests samenvoegen

Na het importeren van meerdere kaders kan de bibliotheek overbodige tests bevatten. Voeg ze samen tot één referentietest.

1. Selecteer in de testbibliotheek 2 tot 29 tests. De bulkactie **Samenvoegen** verschijnt alleen als er minder dan 30 rijen zijn geselecteerd. U kunt ook een test openen en **⋯** > **Samenvoegen** kiezen.
2. Klik op **Samenvoegen**.
3. Kies in de **Samenvoegtool** de **Referentieversie**, dat wil zeggen de test die u wilt behouden.
4. Vink in de kolommen **Geselecteerde velden behouden** de velden aan die moeten worden overgenomen. Voor een bibliotheektest neemt het samenvoegen de gekoppelde controles over.
5. Bevestig. De andere tests worden verwijderd en de projecttests die uit de verwijderde tests afkomstig waren, worden aan de behouden test gekoppeld.

Het werkt op dezelfde manier als bij controles (zie [Controles](controls.md)).

{% hint style="warning" %}
Het samenvoegen is onomkeerbaar. Controleer de koppelingen van elke brontest voordat u bevestigt.
{% endhint %}

## Een test aan een document koppelen

Een conformiteitstest kunt u koppelen aan een of meer documenten uit het Bestandsbeheer van Dastra (contracten, beleidsdocumenten, documentair bewijs, verwerkersovereenkomsten). Dankzij deze koppeling vindt u de tests die bij een document horen, en omgekeerd.

### Vanuit de weergave van een document

Wanneer een test aan een document is gekoppeld, verschijnt in de bewerkingsweergave van het document of contract een paneel **Tests**. Het toont de referentie, de naam en de status van elke gekoppelde test.

<figure><img src="../../../.gitbook/assets/compliance-test-linked-document.png" alt="Weergave van een contract met het paneel Tests, dat de gekoppelde conformiteitstests toont"><figcaption><p>Een gekoppelde test verschijnt in het paneel Tests rechts van het document (hier: G-T2 Lawful Basis Spot Check, Done / Pass)</p></figcaption></figure>

### Vanuit Bestandsbeheer

In Bestandsbeheer toont het detailblad van een document in de zijkolom alle Dastra-entiteiten waaraan het is gekoppeld: verwerkingsactiviteiten, contracten en conformiteitstests.

<figure><img src="../../../.gitbook/assets/file-manager-document-with-test.png" alt="Documentblad in Bestandsbeheer met de sectie Tests in de zijkolom"><figcaption><p>Bestandsbeheer toont de tests die bij elk document horen in de detailkolom</p></figcaption></figure>

Dankzij deze tweerichtingskoppeling ziet u welke tests op welk document steunen en vindt u documentair bewijs vanuit Bestandsbeheer.
