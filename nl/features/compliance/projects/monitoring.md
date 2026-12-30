---
description: >-
  Verzamel bewijs met testcampagnes, volg de conformiteit in de loop van de tijd
  en exporteer de verklaring van toepasselijkheid.
---

# Conformiteitsmonitoring

In de fase **Monitoring** verzamelt u bewijs met terugkerende testcampagnes en volgt u hoe de conformiteit zich in de loop van de tijd ontwikkelt.

## Algemene opvolging van controles en tests

In het gedeelte **Controles & tests** van het **Overzicht** van het project vatten vier indicatoren de status van het project samen:

* **Status van de controles**: het aandeel gevalideerde controles, dat wil zeggen geïmplementeerde controles waarvan alle tests slagen;
* **Implementatie van controles**: de **Geïmplementeerde** en **Niet geïmplementeerde** controles. Uitgesloten controles tellen in geen van beide mee. Controles die met een kader zijn geïmporteerd, beginnen als **Niet geïmplementeerd**: deze indicator vordert naarmate u ze op **Geïmplementeerd** zet;
* **Teststatus**: geslaagde tests, tests met ontbrekend bewijs en mislukte tests;
* **Actualiteit van de tests**: actuele tests en verlopen tests die nieuw bewijs nodig hebben.

<figure><img src="../../../.gitbook/assets/image-464.png" alt="Projectoverzicht in de fase Monitoring met de indicatoren voor controles en tests" width="748"><figcaption></figcaption></figure>

### Projectgeschiedenis

Onder deze indicatoren toont de grafiek **Projectgeschiedenis** hoe het project zich in de loop van de tijd ontwikkelt. Kies de periode met de datumkiezer (maximaal 3 jaar) en stel vervolgens in:

* **Tijdseenheid**: **Dag**, **Week**, **Maand** of **jaar**;
* **Metriek**: **Tests**, **Controles**, **Vereisten**, **Risico's** of **Conformiteit**.

Gebruik deze grafiek om de voortgang van de conformiteit aan het management of aan auditors te tonen.

<figure><img src="../../../.gitbook/assets/compliance-monitoring-history-1.png" alt="Grafiek Projectgeschiedenis met de periode, de tijdseenheid en de metriek Tests"><figcaption></figcaption></figure>

### Opvolging van risico's

Het blok **Risico's** van het **Overzicht** bundelt:

* het **Gemiddeld herstelpercentage** en het **Beoordelingspercentage** van het project;
* de **Risicokaart**, die de risico's op de matrix plaatst, met een keuzelijst voor het initiële, het huidige of het restrisico;
* de **Verdeling van de initiële risiconiveaus**, de **Verdeling van de huidige risiconiveaus** en de **Verdeling van de restrisiconiveaus**, die het aantal risico's per niveau tonen.

Voor de details van een risico, zie [Projectimplementatie](implement.md#risicos-koppelen-en-beoordelen).

## Bewijsbeheer

{% columns %}
{% column %}
Bewijs is de kern van de monitoringfase. Voeg het rechtstreeks vanuit een test toe met **Bewijs toevoegen**: een stuk bewijs kan worden hergebruikt in meerdere tests van het project.

U kunt toevoegen:

* bewijsbestanden;
* externe links;
* bewijs dat al in het project aanwezig is.

Documenteer elk stuk bewijs met een **Beschrijving van het bewijs** om latere audits te vergemakkelijken.

Dastra kan bewijs ook met AI analyseren en het resultaat tonen in de kolom **AI-beoordeling**: zie [Tests](../library/tests.md).
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/image-466.png" alt="Venster Bewijs toevoegen met het bestand, de externe link en de beschrijving" width="362"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Testcampagnes

Een testcampagne groepeert tests die moeten worden uitgevoerd, elk met een eigenaar, vóór een deadline. Ze wordt beheerd in het tabblad **Testcampagnes** van het project, waar u de voortgang van alle tests van de campagne volgt.

1. Klik op **Een testcampagne aanmaken**.
2. Voer het **Campagnelabel** in.
3. Vink zo nodig **Selecteer vooraf alle tests van uw project die wachten op bewijs** aan.
4. De campagne opent in configuratie: voeg onder **Stel de inhoud van de testcampagne in** de tests toe en controleer of elke test een eigenaar heeft.
5. Start de campagne door de uitnodigingen te versturen (zie hieronder).

{% hint style="warning" %}
Als een of meer tests van de campagne geen eigenaar hebben, toont Dastra een waarschuwing en vraagt het u ze na te kijken voordat u de uitnodigingen verstuurt. Gebruik **Bekijk tests zonder eigenaren** om ze te vinden.
{% endhint %}

Een campagne starten buiten de fase **Monitoring** wordt niet aanbevolen: Dastra toont een waarschuwing, zonder u te blokkeren.

<figure><img src="../../../.gitbook/assets/image-467.png" alt="Configuratie van een testcampagne met de inhoud, de eigenaars en de deadline"><figcaption></figcaption></figure>

## Campagnes starten en opvolgen

{% columns %}
{% column %}
Zodra de campagne is geconfigureerd:

* ontvangen de betrokken gebruikers een uitnodiging per e-mail, die u verstuurt met **Stuur de uitnodigingen** nadat u de eigenaars hebt geselecteerd die u wilt informeren;
* kunt u een persoonlijk bericht toevoegen om het verzoek te duiden;
* vordert elke test afzonderlijk: **Te doen**, **In beoordeling** en daarna **Voltooid**.

De algemene voortgang van de campagne is in real time zichtbaar.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/image-468.png" alt="Venster Stuur de uitnodigingen met de lijst van testeigenaars" width="389"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Een campagne herinneren, sluiten en opvolgen

In de lijst van campagnes biedt het menu **⋯** van elke rij:

* **Configureren**: heropent de configuratie van de campagne;
* **Details**: opent het dashboard van de campagne (zie hieronder);
* **Stuur een herinnering**: selecteer de eigenaars die nog tests moeten voltooien. Er wordt een standaardherinnering verstuurd, waaraan u een **Aangepast herinneringsbericht** kunt toevoegen;
* **Sluit de campagne**: beëindigt de campagne; **Heropen de campagne** zet ze weer in uitvoering;
* **Link kopiëren**: kopieert de link naar de campagne;
* **Naar de prullenbak verplaatsen**: verwijdert de campagne uit de lijst. Gebruik **Herstellen** om ze terug te halen of **Verwijderen** om ze definitief te verwijderen.

Het dashboard dat **Details** opent, toont:

* de lijst **Campagnetests**, die u filtert op **Status**;
* een paneel met de eigenaar en de **Deadline** van de campagne, de voortgang van de **Gevalideerde tests** en de indicatoren **Tests**, **Gebruikers** en **Kaders**.

## Tests valideren

Een test valideren:

1. Lees de **Testprocedure**.
2. Voeg het bewijs toe of werk het bij.
3. Klik op **Test valideren**.

Het resultaat van een test is **Geslaagd**, **Fout**, **Ontbrekend bewijs** of **Verlopen bewijs**. Voor een handmatige test zet **Test valideren** de status op **Voltooid**; **Test ongeldig maken** annuleert de validatie. Zodra een test is gevalideerd, draagt hij bij aan de verbetering van de status van de bijbehorende controle en aan de algemene indicatoren van het project.

De uitnodiging leidt de gebruiker naar een persoonlijk opvolgingsdashboard waarin hij het bewijs invult voor de tests waarvan hij eigenaar is. Dit dashboard is ook beschikbaar via **Mijn tests** (zie [Projecten](README.md)). Wanneer een gebruiker al zijn tests heeft voltooid, toont Dastra een felicitatiebericht met de knop **Bekijk mijn taken**.

<figure><img src="../../../.gitbook/assets/image-469.png" alt="Opvolgingsdashboard van een testeigenaar met de in te vullen tests" width="661"><figcaption></figcaption></figure>

## De verklaring van toepasselijkheid (SOA) exporteren

De verklaring van toepasselijkheid (Statement of Applicability, SOA) is het referentiedocument dat alle controles van een kader van het project bundelt. U gebruikt ze voor certificeringsaudits, bijvoorbeeld ISO 27001, en om de dekking van de vereisten aan uw management of auditors aan te tonen.

De export gebeurt per kader, als XLSX-bestand:

{% columns %}
{% column %}
1. Open het conformiteitsproject.
2. Klik op het **Overzicht** op het menu **⋯** van de kaderkaart, of open het tabblad **Vereisten** en gebruik het menu **⋯** van het kader.
3. Klik op **Exporteer de verklaring van toepasselijkheid**.

Hiervoor is exporttoegang tot operationele conformiteit vereist.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-monitoring-1.png" alt="Menu van de kaderkaart met de actie Exporteer de verklaring van toepasselijkheid" width="376"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

Het bestand bevat één rij per controle, met de volgende kolommen:

| Kolom | Inhoud |
| --- | --- |
| `ControlId` | Referentie van de controle. |
| `Label` | Naam van de controle. |
| `Description` | Beschrijving van de controle, zonder opmaak. |
| `Applicable` | Toepasselijkheid: een controle met de status **Uitgesloten** is niet van toepassing. |
| `Justification` | Rechtvaardiging van de uitsluiting die op de controle is ingevoerd (zie [Status en uitsluiting van een controle](implement.md#status-en-uitsluiting-van-een-controle)). |
| `ImplementationStatus` | Status van de controle: **Niet geïmplementeerd**, **Geïmplementeerd** of **Uitgesloten**. |
| `Evidence` | Verwijzingen naar het bewijs dat op de tests van de controle is verzameld. |
| `Auditor` | Eigenaar van de controle. |
| `RequirementNodes` | Vereisten waarop de controle betrekking heeft. |
