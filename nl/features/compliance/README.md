---
description: Beheer uw conformiteit met de verschillende kaders in Dastra.
---

# Conformiteit

De module **Conformiteit** ordent uw kaders, controles, tests en audits om uw naleving van regelgeving aan te tonen. In het menu geeft **Conformiteit** toegang tot vier onderdelen.

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Projecten</strong></td><td>De conformiteitsprojecten, hun fasen, hun audits en uw taken.</td><td><a href="projects/README.md">README.md</a></td></tr><tr><td><strong>Bibliotheek</strong></td><td>De herbruikbare kaders, controles, tests, risico's en bedreigingen.</td><td><a href="library/README.md">README.md</a></td></tr><tr><td><strong>Perimeters</strong></td><td>De organisatorische eenheden die een project dekt.</td><td><a href="scopes.md">scopes.md</a></td></tr></tbody></table>

Het vierde onderdeel, **Statistieken**, opent het conformiteitsdashboard van de werkruimte (zie [Statistieken](#statistieken)).

***

## De objecten van de module

De module berust op een keten van objecten, van regelgevende kaders tot bewijs van conformiteit.

<figure><img src="../../.gitbook/assets/compliance-object-chain.svg" alt="Keten van objecten van de module: kader, vereisten, controles, risicoscenario's, tests, bewijs en audits"><figcaption></figcaption></figure>

| Object | Rol | Voorbeelden | Verbanden met de andere objecten |
| --- | --- | --- | --- |
| Kader | Bundelt de vereisten van een regelgevend of normatief kader. Het bevat ook een [scoremethode](library/frameworks/scoring.md). | AVG, ISO 27701, ISO 27001, AI-verordening | Het bevat meerdere vereisten (1 tot N). |
| Vereiste | Een verplichting uit een kader, die tijdens audits wordt beoordeeld. Ze kan als kernmaatregel worden aangemerkt. | Toegangsbeheer, beheer van autorisaties, logging | Ze wordt uitgevoerd met een of meer controles (N tot N). |
| Controle | Beschrijft hoe een vereiste concreet wordt toegepast. | Periodieke toegangsreview, autorisatieprocedure | Ze geeft invulling aan meerdere vereisten, ook uit verschillende kaders. Ze is gekoppeld aan een of meer risico's (N tot N) en wordt geverifieerd met tests (N tot N). |
| Risico | Een gevreesde gebeurtenis die een negatieve impact kan hebben op de organisatie. Het verschijnt als **Risico's** in de toepassing. | Onbevoegde toegang tot gevoelige gegevens | Controles voorkomen of beperken het risico en tonen de genomen herstelmaatregelen aan. |
| Test | Verifieert de doeltreffendheid van controles en levert meetbare resultaten op. | Terugkerende toegangsreview, validatie van delegatie | Ze verifieert een of meer controles en wordt onderbouwd met meerdere stukken bewijs (1 tot N). |
| Testcampagne | Organiseert tests op grote schaal: verzending naar teams of klanten, centrale verzameling van de antwoorden, opvolging van de voortgang. | | Ze groepeert tests. |
| Bewijs | Toont conformiteit aan. | Beleid, procedures, rapporten van toegangsreviews | Het is gekoppeld aan een test en wordt gebruikt tijdens audits. |
| Audit | Beoordeelt het niveau van conformiteit: interne audit, zelfbeoordeling, voorbereiding op een externe audit. | | Ze berust op vereisten, controles, tests en hun bewijs. |

## Een controle gedeeld door meerdere kaders

Een controle kan voldoen aan vereisten uit meerdere kaders. Tests en bewijs worden gedeeld, zodat u dubbel werk vermijdt en conformiteit over de kaders heen kunt sturen.

De controle Periodieke review van toegangsrechten voldoet bijvoorbeeld aan een vereiste van de AVG en aan een vereiste van ISO 27001. Ze wordt geverifieerd met een test die door bewijs wordt onderbouwd, en ze beperkt twee risico's.

<figure><img src="../../.gitbook/assets/compliance-shared-control-example.svg" alt="Voorbeeld van één controle gedeeld door de AVG en ISO 27001, met test, bewijs en de twee risico's die ze beperkt"><figcaption></figcaption></figure>

***

## Statistieken

**Conformiteit** > **Statistieken** opent het **Dashboard voor conformiteit**, dat alle projecten van de werkruimte samenbrengt. Filter het op **Status** (fase van het project), **Organisatorische eenheden** en **Perimeters**.

Het dashboard bevat:

* globale indicatoren, gegroepeerd als volgt:
  * **Controles**: **Totaal aantal controles**, **Geslaagde controles**, **Niet geïmplementeerd** en **Weescontroles** (zonder gekoppelde vereiste);
  * **Tests**: **Totaal aantal tests**, **Geslaagde tests**, **Mislukte tests** en **Ontbrekende bewijzen**;
  * **Audits**: **Totaal aantal audits**, **Voltooide audits** en **Gemiddelde gereedheid**, met de verdeling van de vereisten over **Conform**, **Deels conform**, **Niet conform** en **Niet van toepassing**;
* **Voortgang per kader**: per kader het aantal projecten en de voortgang van controles, tests, vereisten en risico's;
* **Projecten per status**: de verdeling van de projecten per fase;
* **Conformiteit per perimeter**: het conformiteitsniveau van elke perimeter.

**Gemiddelde gereedheid** is het gemiddelde van de projecten die niet zijn gearchiveerd en overeenkomen met de filters, waarbij elk project even zwaar weegt. In een project telt een conforme vereiste voor 1, een deels conforme vereiste voor 0,5 en een gescoorde vereiste voor haar score gedeeld door de schaal van haar methode (een 3 op 5 in CyFun telt voor 60%). Het totaal wordt gedeeld door de toepasselijke vereisten van alle kaders van het project, dus een kader dat nog niet is geaudit, verlaagt het cijfer. Alleen de actieve audit van elk kader wordt in aanmerking genomen.

De verdeling over **Conform**, **Deels conform**, **Niet conform** en **Niet van toepassing** naast deze indicator telt de audits die conformiteitsstatussen gebruiken. In een gescoorde audit worden daar alleen de niet-toepasselijke vereisten geteld: gescoorde vereisten komen in geen van deze tellers voor.

<figure><img src="../../.gitbook/assets/compliance-statistics-1.png" alt="Conformiteitsdashboard met de globale indicatoren, de voortgang van de kaders en de conformiteit per perimeter"><figcaption></figcaption></figure>
