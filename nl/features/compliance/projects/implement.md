---
description: >-
  Configureer de tests, beoordeel de risico's, wijs eigenaars toe en automatiseer
  het verzamelen van bewijs.
---

# Projectimplementatie

In de fase **Implementatie** configureert u de controles, bepaalt u hoe ze worden geverifieerd en bereidt u het verzamelen van bewijs voor. Het project heeft al de kaders, controles, tests en risico's die tijdens de ontwerpfase zijn geïmporteerd (zie [Projectontwerp](design.md)).

## Status van tests

{% columns %}
{% column %}
Standaard hebben alle tests van het project het resultaat **Ontbrekend bewijs**: de controle bestaat en de test is gedefinieerd, maar er is nog geen bewijs aangeleverd of verzameld.

Zolang het project zich niet in de fase **Monitoring** bevindt, is het niet aanbevolen bewijs te wijzigen of te valideren: Dastra toont een waarschuwing, zonder u te blokkeren.

Het tabblad **Context** van de details van de test toont waar de test vandaan komt: het **Project** (naam, status, beschrijving en **Kaders**) en de **Perimeter** ervan.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/image-458.png" alt="Details van een projecttest met het resultaat Ontbrekend bewijs" width="497"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Conformiteitstests configureren

Elke controle kunt u verifiëren met een of meer tests. Een test bepaalt:

* een verificatieprocedure;
* een frequentie (bijvoorbeeld maandelijks, driemaandelijks of jaarlijks);
* een eigenaar.

Een test is handmatig, wanneer er een menselijke handeling en bewijs nodig zijn, of geautomatiseerd, via een Dastra-connector of een aangepaste connector.

<figure><img src="../../../.gitbook/assets/image-459.png" alt="Een connector installeren op een test" width="462"><figcaption></figcaption></figure>

### Een test dupliceren

Open in het tabblad **Controles** van het project een controle: de tabel **Tests (n)** toont de tests ervan. Het menu **⋯** van een test biedt **Kopie maken**, naast **Relatie verwijderen**.

**Kopie maken** maakt een kopie van de test, gekoppeld aan dezelfde controle. De kopie behoudt de naam, beschrijving, het type, de frequentie, de eigenaar en de bibliotheektest van het origineel en krijgt een nieuwe referentie. Hernoem ze zo nodig. Gebruik ze bijvoorbeeld om dezelfde test op meerdere toepassingen te herhalen.

<figure><img src="../../../.gitbook/assets/compliance-implement-1.png" alt="Het menu ⋯ van een test in het venster van een controle, met de acties Kopie maken en Relatie verwijderen" width="954"><figcaption></figcaption></figure>

## Status en uitsluiting van een controle

Elke controle van het project heeft een **Status van de controle**, die u wijzigt in de lijst van het tabblad **Controles** of in het venster van de controle:

| Status | Betekenis |
| --- | --- |
| **Niet geïmplementeerd** | De controle is geïdentificeerd, maar nog niet ingevoerd. Dit is de status van de controles die vanuit een kader aan het project zijn toegevoegd. |
| **Geïmplementeerd** | De controle is ingevoerd. Ze wordt gevalideerd wanneer al haar tests slagen. |
| **Uitgesloten** | De controle is niet van toepassing op het project. |

Om een controle uit te sluiten, kiest u **Uitgesloten**: het venster **Uitsluiting van de controle rechtvaardigen** opent. Geef de reden op in **Leg uit waarom deze controle moet worden uitgesloten** (maximaal 2.000 tekens). De rechtvaardiging is optioneel, maar wordt aanbevolen. Ze wordt getoond op de controle en tijdens audits. Ze wordt overgenomen in de verklaring van toepasselijkheid, waar de uitgesloten controle als niet van toepassing wordt gemarkeerd (zie [Conformiteitsmonitoring](monitoring.md)).

Een uitgesloten controle wordt niet langer beoordeeld: tijdens een audit wordt de rechtvaardiging getoond in plaats van de tests. Als u een uitgesloten controle in bulk opnieuw aan het project toevoegt, krijgt ze weer de status **Niet geïmplementeerd**: zet ze op **Geïmplementeerd** zodra ze is ingevoerd.

<figure><img src="../../../.gitbook/assets/compliance-project-control-exclusion-1.png" alt="Venster Uitsluiting van de controle rechtvaardigen met het uitlegveld" width="700"><figcaption></figcaption></figure>

## Een eigenaar toewijzen aan alle controles en tests van een vereiste

In het tabblad **Vereisten** van het project opent de gebruikersknop rechts van een vereiste het venster **Een eigenaar toewijzen aan alle controles en tests**. Gebruik het aan het begin van de implementatie, vóór de checkliststap **Eigenaren toewijzen aan de tests**.

1. Klik op de knop van de betreffende vereiste. De actie geldt voor de vereiste en haar subvereisten.
2. Kies de persoon in **Een gebruiker selecteren om als eigenaar toe te wijzen**.
3. Schakel **Bestaande eigenaarschaptoewijzingen overschrijven** in als u de reeds bepaalde eigenaren wilt vervangen. Anders worden alleen items zonder eigenaar ingevuld.
4. Klik op **Valideren**.

Hiervoor is schrijftoegang tot operationele conformiteit vereist.

<figure><img src="../../../.gitbook/assets/compliance-project-mass-assign-owner-1.png" alt="Venster Een eigenaar toewijzen aan alle controles en tests met de gebruikerskeuze en de optie om te overschrijven" width="700"><figcaption></figcaption></figure>

## Risico's koppelen en beoordelen

Controles kunnen aan een of meer risico's worden gekoppeld om hun effect op de risicovermindering te meten. Klik in het tabblad **Risico's** van het project op een risico om het paneel **Details van het risico** te openen. Daarmee kunt u:

* de initiële beoordeling (waarschijnlijkheid × impact) en de resterende beoordeling vastleggen, nadat de controles zijn toegepast;
* de **Risicobehandeling** kiezen: **Risicoreductie**, **Risicoacceptatie**, **Risicovermijding** of **Risico-overdracht**. De keuze is beschikbaar zodra het initiële en het restrisico zijn beoordeeld;
* controles koppelen met **Controles toewijzen** en bedreigingen met **Dreigingen toewijzen**.

<figure><img src="../../../.gitbook/assets/compliance-implement-2.png" alt="Paneel Details van het risico met het initiële, het huidige en het restrisico, de mitigatie, de gekoppelde controles en de gekoppelde bedreigingen" width="986"><figcaption></figcaption></figure>

Bovenaan het paneel toont een tegel het **Initieel risico**, het **Huidig risico** en het **Restrisico** naast elkaar. Zolang het restrisico niet is beoordeeld, is het huidige risico gelijk aan het initiële risico.

Het **Huidig risico** en de **Mitigatie** verschijnen alleen wanneer de **Risicobehandeling** **Risicoreductie** is. Bij elke andere behandeling blijft de kaart **Geassocieerde controles** leeg en vraagt ze u om mitigatie te kiezen om controles te koppelen.

* **Mitigatie**: het deel van het verschil tussen het initiële en het restrisico dat al is bereikt. Het is de gemiddelde doeltreffendheid van de gekoppelde controles. Uitgesloten controles tellen niet mee.
* **Geassocieerde controles**: elke controle toont haar doeltreffendheid, dat wil zeggen het aandeel van haar tests dat slaagt, met de vermelding "{n}/{totaal} tests geslaagd". Een controle zonder test toont "Geen test: deze controle vermindert het risico nog niet". Een uitgesloten controle is gemarkeerd als **Niet meegeteld**.

### Risico's op een kaart weergeven

In het tabblad **Risico's** van het project schakelt de keuzeknop boven de lijst tussen de weergave **Tabel**, die elk risico met zijn scores toont, en de weergave **Cartografie**, die de risico's op een matrix van waarschijnlijkheid × impact plaatst.

De weergave **Cartografie** toont drie matrices naast elkaar:

* **Initieel risico**: het niveau dat is beoordeeld toen het risico werd geïdentificeerd, vóór elke herstelmaatregel;
* **Huidig risico**: het niveau op een bepaald moment, op basis van de werkelijke voortgang van de herstelacties en controles;
* **Restrisico**: het niveau dat wordt verwacht zodra alle geplande maatregelen zijn uitgevoerd, dat wil zeggen het risico dat de organisatie aanvaardt of tolereert.

Filter op **Kader** om alleen de risico's van één kader te zien, klik op een risico om het te openen of klik op **Afdrukken** om de pagina af te drukken.

<figure><img src="../../../.gitbook/assets/compliance-project-risks-cartography-1.png" alt="Weergave Cartografie van de risico's van een project met de matrices Initieel risico, Huidig risico en Restrisico"><figcaption></figcaption></figure>

## Bedreigingen, risico's en controles koppelen

Bedreigingen zijn de concrete scenario's die een risico kunnen veroorzaken, bijvoorbeeld de injectie van kwaadaardige gegevens, een gebrek aan toezicht of de exfiltratie van informatie. Een bedreiging kan aan een of meer risico's worden gekoppeld en wordt indirect gedekt door de ingevoerde controles.

Deze keten zorgt voor traceerbaarheid: bedreiging, risico, controle, test, bewijs. Zie [Bedreigingen](../library/threats.md) om risico's aan een bedreiging te koppelen.

## Een connector installeren om bewijs te automatiseren

Voor bepaalde tests kunt u een Dastra-connector installeren om het verzamelen van bewijs te automatiseren. Met een connector kunt u bijvoorbeeld:

* controleren of een beleidsdocument of een contract bestaat;
* een register (AI-systemen, activa, incidenten, verwerkingsactiviteiten, derden) of de audits bevragen;
* een controle herhalen zonder handmatige actie.

De lijst van connectoren en hun configuratie staan beschreven in [Tests](../library/tests.md). Elke connector wordt geconfigureerd met een frequentie en verzamelparameters die bij de test passen.

<figure><img src="../../../.gitbook/assets/image-462.png" alt="Lijst van de connectoren die u kunt installeren" width="461"><figcaption></figcaption></figure>

## De projectlijsten exporteren

De tabbladen **Controles**, **Tests** en **Risico's** van een project hebben elk een knop **Exporteren**. Ze exporteert de lijst zoals ze wordt weergegeven: de actieve filters zijn van toepassing. Kies in het exportvenster het formaat (CSV, Excel of JSON) en de op te nemen kolommen en klik daarna op **Bestand downloaden**.

De knop vereist de machtiging om de operationele gegevens van de module Conformiteit te exporteren. Zonder die machtiging is ze uitgeschakeld.
