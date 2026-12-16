---
description: Leer hoe u het register van de verwerker in Dastra gebruikt.
---

# Register van de verwerker

## Inleiding

Artikel 30 van de AVG bevat specifieke verplichtingen voor het register van de verwerkingsverantwoordelijke en voor het register van de verwerker. Als uw organisatie zowel als verwerker als als verwerkingsverantwoordelijke optreedt, moet uw register de twee categorieën activiteiten duidelijk onderscheiden.

In dat geval raadt de CNIL aan twee registers bij te houden:

1. een register voor de verwerkingen van persoonsgegevens waarvoor u zelf verantwoordelijk bent,
2. een register voor de verwerkingen die u als verwerker uitvoert namens uw klanten.

De rest van deze pagina gaat alleen over het register van de verwerker.

## Het register van de verwerker

Elke verwerker moet een minder uitgebreid register bijhouden.

Dit register bevat:

* de contactgegevens van de verwerker, van zijn vertegenwoordiger (indien van toepassing) en van zijn FG
* de contactgegevens van alle verwerkingsverantwoordelijken namens wie de verwerker optreedt (meestal de klanten)
* de categorieën van verwerkte gegevens
* de ontvangers
* de doorgiften buiten de EER
* de beveiligingsmaatregelen

In Dastra wordt een verwerkingsactiviteit die als verwerker is aangemaakt, gedocumenteerd in 12 secties: **Algemeen**, **Stakeholders**, **Doeleinden**, **Activa**, **Gegevens**, **Klanten**, **Betrokkenen**, **Rechten van betrokkenen**, **Ontvangers**, **Maatregelen**, **Documentatie** en **Samenvatting**.

Vergeleken met een activiteit als verwerkingsverantwoordelijke kunt u in de sectie **Klanten** de verwerkingsverantwoordelijken opgeven namens wie u optreedt (meestal uw klanten), en er is geen sectie **Impactanalyse**.

<figure><img src="../../.gitbook/assets/ropa-processor-1.png" alt="Sectienavigatie van een verwerkingsactiviteit als verwerker"><figcaption><p>De verschillende secties van een verwerkingsactiviteit als verwerker in Dastra</p></figcaption></figure>

## De sectie Klanten

De sectie **Klanten** bevat de verwerkingsverantwoordelijken namens wie u de gegevens verwerkt, meestal uw klanten. U moet met elk van hen een contract ondertekenen waarin de clausules van artikel 28 van de AVG zijn opgenomen.

<figure><img src="../../.gitbook/assets/ropa-processor-2.png" alt="Sectie Klanten van een verwerkingsactiviteit als verwerker met de knop Voeg klant/RT toe"><figcaption><p>De sectie Klanten van een verwerkingsactiviteit als verwerker</p></figcaption></figure>

Een verwerkingsverantwoordelijke opgeven:

1. Klik op **Verwerkingsverantwoordelijke toevoegen**.
2. Kies **Actorenlijst** om een stakeholder uit uw repository te selecteren, of **Selecteer een organisatorische eenheid**. Alleen entiteiten kunnen als verwerkingsverantwoordelijke worden gekozen (zie [Entiteiten selecteren](#entiteiten-selecteren)).
3. Beschrijf eventueel uw bewerkingen bij **Beschrijf hoe de gegevens worden verwerkt**.
4. Ontvangt de verwerkingsverantwoordelijke ook de gegevens, schakel dan **Is de klant/verwerkingsverantwoordelijke ontvanger?** in. Kies bij **Tot welke gegevens heeft hij toegang?** voor **Toegang tot alle gegevens (standaard)** of **Toegang tot bepaalde datasets** en vink de betreffende datasets aan.
5. Bevestig.

Om meerdere verwerkingsverantwoordelijken tegelijk toe te voegen, klikt u op de pijl rechts van **Verwerkingsverantwoordelijke toevoegen** en kiest u **Actoren in bulk toevoegen** om meerdere stakeholders te selecteren, of **Voeg org. eenheden in bulk toe** om meerdere organisatie-eenheden te selecteren.

Met het menu aan het einde van elke rij kunt u de verwerkingsverantwoordelijke **Bewerken**, **E-mail verzenden** (zie [Een e-mail naar de verwerkingsverantwoordelijken sturen](#een-e-mail-naar-de-verwerkingsverantwoordelijken-sturen)), **Actor bewerken** of **Verwijderen**. Gebruikt uw werkruimte de module Contracten, dan maakt **DPA genereren** de verwerkersovereenkomst van de verwerkingsverantwoordelijke aan. Om meerdere verwerkingsverantwoordelijken te verwijderen, vinkt u ze aan en klikt u op **Verwijderen**.

Om een verwerkingsverantwoordelijke alleen zijn eigen gegevens te sturen, gebruikt u de optie **Exporteren voor klant/verwerkingsverantwoordelijke** van het exportvenster: het bestand sluit dan de andere verwerkingsverantwoordelijken uit (zie [Het register exporteren en importeren](export-import.md)).

### Entiteiten selecteren

Alleen entiteiten kunnen verwerkingsverantwoordelijke zijn, omdat een afdeling geen rechtspersoonlijkheid heeft. In de boomstructuur van de organisatorische eenheden blijven afdelingen zichtbaar, maar u kunt ze niet selecteren.

In het venster **Voeg org. eenheden in bulk toe** kunt u meerdere entiteiten tegelijk aanvinken:

1. Beweeg de muis over een entiteit die andere entiteiten bevat.
2. Klik op **Onderliggende entiteiten selecteren (n)**. Dastra vinkt alle entiteiten aan die erin zitten, op alle niveaus, zonder de entiteit zelf aan te vinken. Het getal tussen haakjes is het aantal van deze entiteiten.
3. Haal het vinkje weg bij de entiteiten die u niet wilt, of vink andere aan: elk vakje blijft bewerkbaar.

Zijn alle onderliggende entiteiten aangevinkt, dan wordt de knop **Onderliggende entiteiten deselecteren (n)**. Entiteiten die al als verwerkingsverantwoordelijke zijn opgegeven, zijn aangevinkt en vergrendeld.

<figure><img src="../../.gitbook/assets/ropa-processor-4.png" alt="Venster Voeg org. eenheden in bulk toe met de knop Onderliggende entiteiten selecteren bij het aanwijzen van een entiteit" width="1140"><figcaption><p>Onderliggende entiteiten selecteren in de boomstructuur van de organisatorische eenheden</p></figcaption></figure>

### Een e-mail naar de verwerkingsverantwoordelijken sturen

U kunt uw verwerkingsverantwoordelijken schrijven zonder de verwerkingsactiviteit te verlaten. Open het venster **E-mail verzenden** op een van deze manieren:

* **Eén verwerkingsverantwoordelijke**: klik in het menu **...** van de rij op **E-mail verzenden**. De optie is uitgeschakeld voor een verwerkingsverantwoordelijke die is ingevoerd zonder actor of organisatorische eenheid.
* **Alle verwerkingsverantwoordelijken**: klik op de enveloppeknop rechts van **Verwerkingsverantwoordelijke toevoegen** (tooltip **Een e-mail naar deze personen verzenden**). Het venster toont alle verwerkingsverantwoordelijken van de verwerkingsactiviteit; verwijder degenen die de e-mail niet moeten ontvangen.
* **Vanuit elke sectie**: klik op de pijl naast de knop **Opslaan** en vervolgens op **E-mail verzenden**. U voegt de ontvangers dan zelf toe.

Hetzelfde venster is beschikbaar in de secties **Stakeholders** en **Ontvangers**.

In het venster:

1. Controleer de ontvangers bij **Aan**. Elke ontvanger is een chip die u verwijdert met het prullenbakpictogram. Gebruik **Gebruiker toevoegen** of **Actor toevoegen** om er meer toe te voegen. Een actor of een gebruiker ontvangt de e-mail op het eigen adres, en een organisatorische eenheid ontvangt hem via de verantwoordelijke ervan.
2. Verschijnt het bericht **n ontvanger(s) ontvangen de e-mail niet. Bekijk waarom**, klik dan op dit bericht. De reden wordt per ontvanger vermeld (zie de onderstaande tabel).
3. Vul het **Onderwerp** (maximaal 180 tekens) en het **Bericht** in. Om te beginnen met een documentsjabloon klikt u op **Selecteer een sjabloon** in de werkbalk van de editor.
4. Kies bij **Sectie** de sectie van de verwerkingsactiviteit die de link in de e-mail opent. Standaard is dat de sectie waarin u zich bevond; met **Alle secties** opent de link de **Samenvatting** van de verwerkingsactiviteit. Gebruikers ontvangen deze link. Actoren ontvangen de e-mail zonder de link, omdat zij geen toegang hebben tot de verwerkingsactiviteit.
5. Klik op **Verzenden naar n ontvanger(s)**.

De mogelijke redenen zijn:

| Reden | Betekenis |
| --- | --- |
| **Geen e-mailadres** | De actor heeft geen adres. Voer het in onder zijn naam in het venster: het wordt bij de actor opgeslagen en hergebruikt. Hebt u niet het recht om actoren te bewerken, vraag dan iemand die dat recht heeft om het adres toe te voegen. |
| **Geen verantwoordelijke** | De organisatorische eenheid heeft geen verantwoordelijke die lid is van de werkruimte. |
| **E-mailadres niet geverifieerd** | De gebruiker, of de verantwoordelijke van de eenheid, heeft zijn adres niet geverifieerd. |
| **Zelfde adres als een andere ontvanger** | Een adres ontvangt maar één e-mail. De ontvanger wordt bereikbaar als u de andere ontvanger verwijdert. |

<figure><img src="../../.gitbook/assets/ropa-processor-3.png" alt="Venster E-mail verzenden met de ontvangers, een gemarkeerde ontvanger en de velden Onderwerp, Bericht en Sectie" width="1000"><figcaption><p>Het venster E-mail verzenden, geopend vanuit de sectie Klanten</p></figcaption></figure>

Een voortgangsbalk (**Verzonden e-mails: x/y**) toont de voortgang. Aan het einde toont het venster hoeveel e-mails zijn verzonden en hoeveel mislukt zijn; klik op **Sluiten**. Sluit u het venster vóór het verzenden, dan blijft uw bericht bewaard zolang de verwerkingsactiviteit geopend blijft.

Een e-mail gaat naar maximaal 100 ontvangers en u kunt pas een nieuwe e-mail starten nadat uw vorige is verzonden. Binnen een voortschrijdend tijdvak van 24 uur kan een gebruiker maximaal 300 ontvangers e-mailen en een organisatie 1.000. Bereikt u een limiet, dan weigert Dastra het verzenden en vraagt het u het later opnieuw te proberen.

Elke e-mail die vanuit de verwerkingsactiviteit is verzonden, wordt vastgelegd in de **Activiteitengeschiedenis**: de auteur, het onderwerp, het aantal ontvangers en het aantal verzonden en mislukte e-mails. De adressen en de tekst van het bericht worden daar niet bewaard.

***

{% hint style="info" %}
U kunt het type van een verwerkingsactiviteit wijzigen (van een activiteit als verwerkingsverantwoordelijke naar een activiteit als verwerker, en omgekeerd).\
[De werkwijze staat in de veelgestelde vragen](faq.md#hoe-wijzigt-u-het-type-van-een-verwerkingsactiviteit-van-een-activiteit-als-verwerkingsverantwoordelijke-naar-een-activiteit-als-verwerker-en-omgekeerd)

Zet u een activiteit als verwerker terug naar een activiteit als verwerkingsverantwoordelijke, dan worden de eraan gekoppelde klanten verwijderd.
{% endhint %}

## Meer informatie

{% content-ref url="controller.md" %}
[Register van de verwerkingsverantwoordelijke](controller.md)
{% endcontent-ref %}
