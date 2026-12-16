---
description: >-
  Maak de interne audits en eindaudits van een conformiteitsproject aan, voer ze
  uit en rond ze af: scoring, non-conformiteiten, herstelbudget en rapport.
---

# Audits

In de fasen **Interne audit** en **Eindaudit** van een project beoordeelt u de conformiteit op een bepaald moment, intern of met externe auditors.

Een audit heeft betrekking op één kader van het project. De auditors beoordelen elke vereiste op basis van de controles, tests en het bewijs die al in het project staan, waarna de audit wordt afgerond met een algemene beoordeling.

<figure><img src="../../../.gitbook/assets/image-509.png" alt="Overzicht van een project in de fase Interne audit met de checklist van de assistent" width="493"><figcaption></figcaption></figure>

## Wat de module doet

* Interne of externe audits uitvoeren, met standaardkaders (AVG, AI-verordening enzovoort) of met uw eigen kaders.
* Vereisten beoordelen met conformiteitsstatussen of met scores, afhankelijk van de scoremethode van het kader.
* Majeure en mineure non-conformiteiten opsporen en het verschil met de doelscore meten.
* Het herstelbudget per vereiste schatten.
* De controles, tests en het bewijs bekijken die het project tijdens de beoordeling heeft verzameld.
* De problemen melden die in tests zijn gevonden en corrigerende taken aanmaken.
* De resultaten exporteren als XLSX, PDF, DOCX, JSON, HTML of Markdown.

## De lijst van audits beheren

Het tabblad **Audits** van het project toont de audits van alle kaders. Het label **Actief** markeert de audit die voor elk kader als huidige audit is gedefinieerd. Voor een kader met een gescoorde methode verschijnt naast het conformiteitspercentage een scorelabel `x / schaal` (zie [Scoring en non-conformiteiten](#scoring-en-non-conformiteiten)).

<figure><img src="../../../.gitbook/assets/image-508.png" alt="Tabblad Audits van een project met de lijst van audits en de knop Maak een nieuwe audit aan"><figcaption></figcaption></figure>

Het menu **⋯** van elke rij biedt:

* **Exporteren**;
* **Bewerken**;
* **Audit activeren**: de audit wordt de huidige audit van haar kader;
* **Naar de prullenbak verplaatsen**, daarna **Herstellen** of **Verwijderen**.

## Een audit aanmaken

Maak een audit aan vanuit het conformiteitsproject, niet vanuit de module Vragenlijsten.

{% columns %}
{% column %}
1. Open het tabblad **Audits** van het project en klik op **Maak een nieuwe audit aan**. U kunt ook het menu **⋯** van een kaderkaart op het **Overzicht** van het project openen en **Maak een nieuwe audit aan** kiezen: het kader is dan al geselecteerd.
2. Kies in **Selecteer een kader om te auditen** het kader. De lijst toont voor elk kader of er al een audit loopt.
3. Vul de algemene informatie, de auditfase en de data in (tabellen hieronder).
4. Kies de opties.
5. Klik op **Valideren**. Het **Auditoverzicht** opent.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/image-510.png" alt="Venster voor het aanmaken van een audit met de naam, de auditors, de fase en de data" width="339"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

Als het project geen kader heeft, toont Dastra **Geen kader om te auditen**: voeg eerst een kader aan het project toe (zie [Projectontwerp](design.md)).

{% hint style="info" %}
Een audit aanmaken buiten een auditfase wordt niet aanbevolen: Dastra toont een waarschuwing maar blokkeert u niet. Als u **Eindaudit** kiest als **Fase van de audit** terwijl het project niet in de fase **Eindaudit** is, verschijnt een vergelijkbare waarschuwing.
{% endhint %}

### Algemene informatie

| Veld | Beschrijving |
| --- | --- |
| **Naam** | Titel van de audit, bijvoorbeeld "Jaarlijkse conformiteitsaudit". Verplicht, maximaal 80 tekens. |
| **Samenvatting** | Context of specifieke perimeter van de audit. Optioneel, maximaal 500 tekens. |
| **Auditeurs** | Gebruikers die de audit mogen uitvoeren. Verplicht. Staat u niet in deze lijst, dan kunt u de vereisten niet beoordelen, ook niet als u de eigenaar van de organisatie bent. |

### Auditfase en data

De **Fase van de audit** segmenteert de audit en laat u de governancedashboards filteren. Ze staat los van de fase van het project.

| Fase | Gebruik |
| --- | --- |
| **Initiële analyse** | Afbakening: bepaling van de perimeter, het kader en de regelgevende vraagstukken. Standaardwaarde. |
| **Voorbereiding** | Logistiek: controles aan auditors toewijzen en gesprekken plannen. |
| **Vooraudit** | Proefaudit: zelfbeoordeling om hiaten op te sporen vóór de officiële deadline. |
| **Eindaudit** | Afsluiting: definitieve scoring, conclusies en officieel rapport. |

Vul de **Startdatum** en de **Deadline** in om de audit in de tijd af te bakenen. Beide zijn verplicht.

### Opties

* **Resultaten van een eerdere audit behouden?**: start vanaf de beoordelingen van een bestaande audit, met hun statussen, opmerkingen, scores per dimensie en herstelbudget. Dit is nuttig voor terugkerende audits of om een audit over te doen waarvan de controles niet bevredigend waren. Selecteer daarna de audit waarvan u de resultaten wilt hergebruiken.
* **Definieer als actieve audit**: de audit voedt de opvolgingsindicatoren van het kader, waaronder het conformiteitspercentage dat op het projectoverzicht staat. Standaard ingeschakeld.
* **Stuur een e-mail naar de auditor**: verstuurt een uitnodiging aan de aangewezen auditors. Voer indien nodig een **Inhoud van het bericht** in en laat **Stuur de e-mail onmiddellijk** ingeschakeld, of schakel het uit en kies een datum en tijdstip binnen de komende 3 dagen.

De valuta van het herstelbudget kiest u niet bij het aanmaken: ze is standaard EUR. Om ze te wijzigen, klikt u in het auditoverzicht op **Bewerken** en stelt u daarna de **Valuta van het budget** in.

## De audit uitvoeren

Het **Auditoverzicht** bundelt de voortgang, de resultaten en het team. Het heeft twee kolommen.

| Gedeelte | Inhoud |
| --- | --- |
| Linkerkolom, tabblad **Beoordeelde vereisten (x/y)** | De boom van het kader met de status van elke vereiste. **Filteren op status** en **Non-conformiteiten** beperken de lijst. De schakelaars **Opmerkingen** en **Kosten** tonen de opmerking en het herstelbudget onder elke vereiste. |
| Linkerkolom, tabblad **Testbevindingen (n)** | De problemen die auditors in tests hebben gemeld (zie [Een probleem in een test melden](#een-probleem-in-een-test-melden)). |
| Linkerkolom, tabblad **Grafieken** | Eén grafiek, als radar of als staven, van de vereisten van het eerste of tweede niveau: voltooiingsgraad, conformiteit en gevalideerde controles van elk ervan. |
| Rechterkolom, bovenaan | De geauditeerde perimeter, de titel, de beschrijving, de status en fase van de audit, de data en het kader met zijn versie. **Bewerken** opent de algemene informatie en de valuta van het budget. |
| **Voortgang** | Het voortgangspercentage en de verdeling van de vereisten (niet geauditeerd, conform, deels conform, niet conform, niet van toepassing). Voor een gescoorde methode voegt de kaart de **Conformiteitsscore**, het doellabel en het gemiddelde van elke dimensie toe. De labels voor majeure en mineure non-conformiteiten verschijnen zodra er zijn. |
| **Herstelbudget** | De totale **Inspanning**, **Implementatiekosten** en **Terugkerende kosten** (per jaar) van de audit. De kaart verschijnt alleen als er minstens één budget is ingevoerd. |
| **Auditeurs** | De auditors, met het aantal beoordelingen dat elk van hen heeft afgerond. Met **Auditor toevoegen** en **Auditor verwijderen** past u het team tijdens de audit aan. |
| **Bijlagen** | De externe bewijsdocumenten, beschikbaar voor alle auditors. |

<figure><img src="../../../.gitbook/assets/compliance-audits-2.png" alt="Rechterkolom van het overzicht van een gescoorde audit met de score, het doel, de gemiddelden per dimensie, de non-conformiteiten en het herstelbudget" width="317"><figcaption></figcaption></figure>

Met de knoppen voor taken en opmerkingen van het overzicht volgt u de audit samen met andere gebruikers, bijvoorbeeld om corrigerende taken aan te maken.

De knop **Audit invullen** opent de beoordeling op de eerste vereiste die nog moet worden beoordeeld. Het menu ervan biedt ook:

* **Heropen de audit**: maakt een afgeronde audit opnieuw bewerkbaar;
* **Exporteren**;
* **Link kopiëren**;
* **Audit archiveren**, daarna **Herstellen** om ze terug te halen. De audit die als huidige audit is gedefinieerd, kan niet worden gearchiveerd.

Bent u niet als auditor aangewezen, dan is de knop **Audit invullen** vergrendeld: vraag om aan de lijst **Auditeurs** te worden toegevoegd. Eenmaal afgerond wordt de audit alleen-lezen getoond. Vanuit het tabblad **Audits** opent het overzicht ervan met een vergrendelde knop **Audit invullen**. **Heropen de audit** maakt de audit opnieuw bewerkbaar.

## Scoring en non-conformiteiten

Hoe vereisten worden beoordeeld, hangt af van de **Scoremethode** van het geauditeerde kader. De audit gebruikt die methode, samen met het doel en de drempels die erbij zijn gedefinieerd: zie [Scoremethode](../library/frameworks/scoring.md) om ze in te stellen.

| Methode | Wat de auditor invoert | Conformiteitsscore |
| --- | --- | --- |
| **Conformiteitsstatussen** | Eén status per vereiste: **Conform**, **Deels conform**, **Niet conform** of **Niet van toepassing**. | Een percentage: conforme vereisten plus de helft van de deels conforme, gedeeld door de toepasselijke vereisten. |
| **CyberFundamentals (CyFun)** | Twee scores van 1 tot 5: **Documentatie** en **Implementatie**. | Het gemiddelde van de twee scores, afgerond op 0,5, is de score van de vereiste. De score van de audit is het gemiddelde van deze scores, op 5. |
| **Volwassenheidsniveau** | Eén score **Volwassenheid**, van 0 tot 5. | Het gemiddelde van de scores, op 5. |
| **Dekkingsgraad** | Eén score **Dekking**, van 0 tot 100%. | Het gemiddelde van de scores, op 100. |

Niet-toepasselijke vereisten worden buiten de score gelaten.

### Doel en oordeel

Voor een gescoorde methode kan het kader een **Doelscore**, een **Minimum voor kernmaatregelen** en een **Minimum per categorie** definiëren. De audit toont dan **Doel {n} bereikt** of **Doel {n} niet bereikt**. Houd de muisaanwijzer boven het label om te lezen waarom het doel is gemist:

* **Gemiddelde score onder het doel**;
* **Kernmaatregelen onder hun minimum**;
* **Categorieën onder hun minimum**;
* **Sommige toepasselijke vereisten hebben nog geen score**.

De statusmethode heeft geen doel en geen oordeel.

### Non-conformiteiten

Dastra kwalificeert non-conformiteiten automatisch terwijl auditors beoordelen:

* met de statusmethode is een vereiste **Niet conform** een non-conformiteit. Een vereiste **Deels conform** is dat niet;
* met een gescoorde methode is een vereiste met een score onder de **Doelscore** een non-conformiteit. Voor een **Kernmaatregel** geldt het **Minimum voor kernmaatregelen**, of het doel als dat minimum niet is gedefinieerd. Zonder **Doelscore** zijn alleen kernmaatregelen onder het **Minimum voor kernmaatregelen** non-conformiteiten. Zonder doel of minimum is geen enkele vereiste een non-conformiteit.

Een non-conformiteit is majeur als de vereiste een kernmaatregel is en anders mineur. Kernmaatregelen dragen het label **Sleutel** in de boom en de vermelding **Kernmaatregel** op de vereiste.

De labels **{n} majeure** en **{n} mineure** verschijnen in de kop van de beoordeling en in het overzicht. In de beoordeling filtert een klik op een label de boom.

## De vereisten beoordelen

In de beoordeling gaat u elke vereiste van het kader langs zonder de auditpagina te verlaten.

| Gedeelte | Inhoud |
| --- | --- |
| Navigatiebalk | **Vorige** en **Volgende** bewegen door de vereisten. Een pijl springt naar de volgende vereiste die nog niet is beoordeeld. Een teller toont de positie (bijvoorbeeld 1/31). |
| Linkerpaneel | De boom van het kader, met bovenaan het statusfilter (zie hieronder). |
| Middengedeelte | Het doel van de vereiste, daarna de bijbehorende controles met hun tests. Klik op een controle, een test of een stuk bewijs om het in een zijpaneel te openen, zonder de beoordeling te verlaten. Elke test toont zijn bewijs: bestanden (voorbeeld en download), links en, voor een geautomatiseerde test, **Resultaten van de geautomatiseerde test**. Een test zonder bewijs toont **Deze test bevat geen bewijs**. |
| Rechterpaneel | De kop van de audit, daarna de tabbladen **Evaluatie**, **Activiteit**, **Audit** en **Kader**. |

<figure><img src="../../../.gitbook/assets/compliance-audits-1.png" alt="Beoordeling van een audit met de boom van het kader, de controles en tests, de kop van de audit en het beoordelingsformulier"><figcaption></figcaption></figure>

### Kop van de audit

Boven de tabbladen bundelt de kop:

* de knop **Audit afronden**, ingeschakeld wanneer alle vereisten zijn beoordeeld, met het aantal resterende vereisten (zie [De audit afronden](#de-audit-afronden));
* de knoppen voor taken en opmerkingen en, zodra een test is gemeld, een vlagknop **Testbevindingen** die de lijst van meldingen opent zonder de beoordeling te verlaten;
* de **Conformiteitsscore** (`x / schaal` voor een gescoorde methode, anders een percentage) en het doel, met een tooltip die de berekening toelicht;
* het aantal beoordeelde vereisten ("{assessed}/{total} vereisten beoordeeld", daarna **Alle vereisten beoordeeld**) en een verdelingsbalk;
* het totale **Herstelbudget** en de labels voor non-conformiteiten.

<figure><img src="../../../.gitbook/assets/compliance-audits-3.png" alt="Kop van de beoordeling met de score, het doel, de voortgang, het herstelbudget en de labels voor non-conformiteiten" width="402"><figcaption></figcaption></figure>

### De vereisten filteren

Het statusfilter van de boom, **Alle (n)**, biedt **Te beoordelen**, **Alleen commentaar**, **Beoordeeld**, **Majeure non-conformiteiten**, **Mineure non-conformiteiten** en **Niet van toepassing**. Elke ingang toont het aantal betrokken vereisten.

<figure><img src="../../../.gitbook/assets/compliance-audits-5.png" alt="Statusfilter van de boom met het aantal vereisten per status" width="320"><figcaption></figcaption></figure>

### De beoordeling invoeren

Vul na analyse van het bewijs het tabblad **Evaluatie** in. Het formulier slaat automatisch op: een indicator bevestigt het opslaan en toont de naam van de auditor. Het blijft bewerkbaar na de beslissing.

1. Voer een **Opmerking** in (maximaal 5.000 tekens) om uw oordeel te onderbouwen. Zonder status opgeslagen zet ze de vereiste in de status **Alleen commentaar**.
2. Open zo nodig **Herstelbudget** en vul **Inspanning (mensdagen)**, **Implementatiekosten** en **Terugkerende kosten** in, in de valuta van de audit. Het blok opent vanzelf wanneer de vereiste herstel nodig heeft.
3. Beslis over de vereiste, afhankelijk van de methode van het kader:

{% tabs %}
{% tab title="Statusmethode" %}
Kies een van de statussen:

| Status | Betekenis |
| --- | --- |
| **Conform** | Het aangeleverde bewijs voldoet volledig aan de vereiste. |
| **Deels conform** | Er is bewijs, maar het is onvoldoende of onvolledig. |
| **Niet conform** | Er is geen bewijs, of de controle wordt als niet doeltreffend beschouwd. |
| **Niet van toepassing** | De vereiste heeft geen betrekking op de perimeter van de audit. |
{% endtab %}

{% tab title="Gescoorde methode" %}
Geef elke dimensie een score: één knop per niveau voor **Documentatie**, **Implementatie** of **Volwassenheid**, een schuifregelaar voor **Dekking**. Wanneer alle dimensies een score hebben, gaat de vereiste naar de status **Gescoord**. De knop **Niet van toepassing** laat de vereiste buiten de score.

<figure><img src="../../../.gitbook/assets/compliance-audits-4.png" alt="Beoordelingsformulier van een gescoorde vereiste met de niveaus voor documentatie en implementatie en het herstelbudget" width="402"><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}

Zodra over de vereiste is beslist, verschijnen onder het formulier twee knoppen: een prullenbakknop die de beoordeling verwijdert en **Naar de volgende**, die naar de volgende te beoordelen vereiste gaat. De sneltoets Ctrl+Enter (Cmd+Enter op Mac) doet hetzelfde.

Het tabblad **Activiteit** toont de beoordelingen van dezelfde vereiste in de audits van hetzelfde project. Het tabblad **Audit** herinnert aan de informatie van de audit, waaronder de **Valuta van het budget**, en het tabblad **Kader** aan die van het kader.

### Een probleem in een test melden

Als het bewijs van een test niet bevredigend is, meldt u dat aan de eigenaar van de test zonder de beoordeling te blokkeren.

{% columns %}
{% column %}
1. Zoek in het middengedeelte de test en klik op **Probleem melden**.
2. Kies de **Ernst**: **Laag**, **Gemiddeld** (standaard) of **Hoog**.
3. Beschrijf het probleem in **Wat is er mis met de verstrekte bewijzen**. De opmerking is optioneel, maar helpt de eigenaar van de test het bewijs te verbeteren.
4. Klik op **Probleem aanmaken**.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-audit-findings-1.png" alt="Venster Probleem melden met de ernst en de opmerking" width="420"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

De knop wordt dan vervangen door een vlag die naar ernst is gekleurd. Houd de muisaanwijzer erboven om de opmerking te lezen of de melding te verwijderen. Een test kan per audit maar één melding hebben.

Meldingen worden verzameld in het tabblad **Testbevindingen** van het auditoverzicht, met de referentie, de test, zijn status en zijn ernst. Filter op **Ernst** en vink daarna tests aan om:

* **Tests ongeldig maken**: de gemelde tests gaan terug naar de status **Te doen**. Dastra vraagt dan of u een testcampagne opnieuw wilt starten om hun eigenaars te informeren, die hun bewijs vóór de volgende audit bijwerken;
* **Start van een testcampagne**: maakt rechtstreeks een campagne aan met de aangevinkte tests (zie [Conformiteitsmonitoring](monitoring.md)).

<figure><img src="../../../.gitbook/assets/compliance-audit-findings-2.png" alt="Tabblad Testbevindingen met de gemelde tests, hun ernst en de knoppen Tests ongeldig maken en Start van een testcampagne" width="600"><figcaption></figcaption></figure>

## De audit afronden

Wanneer alle vereisten zijn beoordeeld, komt de knop **Audit afronden** in de kop van de beoordeling beschikbaar. Ze opent een venster waarin u de **Eindbeoordeling van de audit** invoert (verplicht, maximaal 1.000 tekens). Deze samenvatting geeft een algemeen oordeel over het volwassenheidsniveau van de geauditeerde perimeter, wijst op aandachtspunten of successen en kan ondersteunende documenten bevatten die vanuit het bestandsbeheer zijn bijgevoegd.

Klik op **Valideren** om de audit te sluiten.

{% hint style="warning" %}
Zodra de audit is afgerond, kunnen de individuele beoordelingen niet meer worden bewerkt, tenzij u de audit heropent met **Heropen de audit**.
{% endhint %}

## De resultaten gebruiken

De afgeronde audit voedt de conformiteitsopvolging:

* het conformiteitspercentage per kader verschijnt op het projectoverzicht en in **Conformiteit** > **Statistieken**. Voor een gescoorde methode tonen de kaderkaart en de lijst van audits de score `x / schaal`;
* de **Eindbeoordeling van de audit** staat bovenaan het auditoverzicht;
* niet-conforme of deels conforme vereisten kunt u opvolgen met taken, aangemaakt via de taakknop van de audit, vóór de volgende monitoringcyclus.

<figure><img src="../../../.gitbook/assets/image-506.png" alt="Conformiteitspercentage per audit op het dashboard"><figcaption></figcaption></figure>

### De audit exporteren

Het menu van de knop **Audit invullen** en het menu **⋯** van de lijst van audits bieden **Exporteren**. Kies het formaat: XLSX, PDF, DOCX, JSON, HTML of Markdown.

Voor de formaten PDF, DOCX, HTML en Markdown bepalen drie opties de inhoud van het rapport:

* **Controles en tests opnemen**, standaard ingeschakeld;
* **Actieplan opnemen (gekoppelde taken)**, standaard uitgeschakeld. Voor deze optie is het recht om taken te lezen vereist;
* **Budget opnemen**, standaard ingeschakeld.

Het rapport bevat de onderdelen **Samenvatting**, **Non-conformiteiten** (eerst majeure, dan mineure), **Actieplan**, **Score per categorie**, **Auditeurs**, **Eindbeoordeling van de audit**, **Beoordeling van de vereisten** en **Score per functie**. Onderdelen die niet van toepassing zijn op de scoremethode of op de audit, worden weggelaten.

De Excelexport van een gescoorde audit bevat één kolom per scoredimensie, met de score van elke vereiste, evenals de kolommen van het herstelbudget.
