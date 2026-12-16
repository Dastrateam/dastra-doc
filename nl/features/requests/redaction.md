---
description: >-
  Verberg gegevens in documenten die bij een verzoek van een betrokkene horen
  rechtstreeks in Dastra, met of zonder hulp van AI.
---

# Documenten verbergen

Bij de behandeling van een verzoek van een betrokkene moet u vaak documenten naar de aanvrager sturen: een kopie van een identiteitsbewijs, een contract, een rekeninghistorie, een klantdossier. Deze documenten bevatten bijna altijd vertrouwelijke informatie die niet mag worden bekendgemaakt: gegevens over derden, interne contractvoorwaarden, benoemde verwijzingen.

Dastra bevat een hulpmiddel om gegevens te verbergen in het verzoek zelf. De interface noemt het **Bestand weglakken**.

***

## Het hulpmiddel openen

Het hulpmiddel opent vanuit de bijlagen van het verzoek. Het accepteert PDF-, PNG- en JPEG-bestanden en hangt af van uw abonnement: de knop verschijnt niet als verbergen niet is inbegrepen.

1. Open in het menu **Verzoeken** het **Register van verzoeken** en open daarna het te behandelen verzoek.
2. Open in de sectie **Uitvoering van het verzoek** het tabblad **Bijlagen**. Upload het document indien nodig.
3. Klik op de bestandsrij op het pictogram **Weglakken van gegevens**. U kunt ook het voorbeeld van het bestand openen en op **Weglakken van gegevens** klikken.

De editor **Bestand weglakken** opent op het document.

<figure><img src="../../.gitbook/assets/dsr-request-processing-attachments.png" alt="Het tabblad Bijlagen van een verzoek, met de pictogrammen voor voorbeeld, verbergen, downloaden en verwijderen op de bestandsrij"><figcaption><p>De bijlagen van het verzoek, met het pictogram om te verbergen bij elk compatibel bestand</p></figcaption></figure>

***

## Handmatig verbergen

Teken met de muis op elke pagina de te verbergen gebieden. De editor toont het aantal verhullingen en biedt deze acties:

* **Weglakking verwijderen** verwijdert één gebied.
* **Laatste weglakking ongedaan maken** gaat één gebied terug.
* **Weglakkingen op de pagina wissen** en **Alle weglakkingen wissen** beginnen opnieuw met een schone pagina.
* De knoppen voor zoomen en pagina's maken lange documenten leesbaarder.

<figure><img src="../../.gitbook/assets/caviardage-manuel.gif" alt="De te verbergen gebieden van een document handmatig selecteren"><figcaption><p>Teken de te verbergen gebieden rechtstreeks op het document</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/requests-redaction-1.png" alt="De editor Bestand verbergen met het document, de verborgen gebieden in zwart en de werkbalk"><figcaption><p>De editor Bestand verbergen</p></figcaption></figure>

***

## Wisselen tussen documenten

Wanneer het verzoek meerdere PDF-, PNG- of JPEG-bestanden bevat, toont de editor links in de werkbalk de knoppen **Vorig document** en **Volgend document** (pijlen) en de lijst **Document om weg te lakken**. De lijst nummert de documenten en laat u ze op naam zoeken. Deze bedieningselementen verschijnen niet als het verzoek maar één te verbergen bestand bevat, en ze zijn inactief terwijl een document wordt geladen, terwijl de AI het analyseert en terwijl het bestand wordt opgeslagen.

Heeft het geopende document niet-opgeslagen weglakkingen, dan vraagt Dastra om bevestiging met het bericht "Uw weglakkingen in dit document zijn niet opgeslagen en gaan verloren. Toch het andere document openen?". Elk document opent zonder weglakkingen, met een paneel **Automatisch weglakken met AI** dat weer in zijn beginstand staat.

<figure><img src="../../.gitbook/assets/requests-redaction-5.png" alt="De werkbalk van de editor met de knoppen Vorig document en Volgend document en de geopende lijst Document om weg te lakken, die drie documenten nummert" width="500"><figcaption><p>De bedieningselementen om van document te wisselen</p></figcaption></figure>

***

## Verbergen met AI

Klik in de editor op **Automatisch weglakken met AI** om het paneel **Automatisch weglakken met AI** rechts van het document te openen. De AI analyseert het document, vindt persoonsgegevens van derden (namen, adressen, contactgegevens, identificatienummers) en plaatst gebieden om te verbergen. Er worden geen gegevens bewaard na de sessie. De tekst van het document, uitgelezen met optische tekenherkenning (OCR), wordt in blokken naar het AI-model gestuurd: hij bevat van nature persoonsgegevens. Dastra logt noch deze tekst noch de gevonden waarden, en de voorgestelde gebieden worden pas opgeslagen nadat u ze hebt bevestigd. Zie [Gegevens die naar het model worden gestuurd](../general/ai-assistant/how-it-works.md#gegevens-die-naar-het-model-worden-gestuurd) voor details.

{% hint style="warning" %}
**Bleu-aanbod.** De optische tekenherkenning en de tekstanalyse worden uitgevoerd door Mistral AI, niet door Azure.
{% endhint %}

Het paneel blijft naast het document open: u kunt van pagina wisselen, zoomen en gebieden tekenen of verwijderen terwijl u de analyse aanpast. Van boven naar beneden biedt het:

* **De eigen gegevens van de betrokkene uitsluiten van weglakking**: standaard geselecteerd, zodat de eigen gegevens van de aanvrager leesbaar blijven.
* **Weglakregels**: de regels die voor deze analyse worden gebruikt. Zie [AI-weglakregels](redaction-rules.md).
* **Alleen voor deze weglakking**, met de twee velden die specifiek zijn voor het document:
  * **Aangepaste instructie**: een aanvullende instructie, bijvoorbeeld ook alle bedrijfsnamen verbergen.
  * **Extra zinsdelen om weg te lakken**: maximaal 20 uitdrukkingen die overal waar ze voorkomen worden verborgen. Typ een uitdrukking en druk op Enter.
* **Regel opslaan**, onder deze twee velden, die ze omzet in een herbruikbare regel.

Klik daarna onderaan het paneel op **Automatisch weglakken met AI**. Het paneel blijft tijdens de analyse open en de velden ervan zijn inactief tot ze klaar is. Een melding geeft het aantal voorgestelde gebieden, bijvoorbeeld "3 weglakzones voorgesteld. Controleer deze voordat u opslaat." Vindt de AI geen persoonsgegevens van derden meer, dan meldt ze dat ook. De knop **Automatisch weglakken met AI** verschijnt alleen als verbergen met AI in uw abonnement is inbegrepen.

<figure><img src="../../.gitbook/assets/requests-redaction-2.png" alt="De editor Bestand weglakken met het paneel Automatisch weglakken met AI rechts van het document: de gebruikte weglakregels en de aangepaste instructie en de uitdrukking voor alleen deze weglakking"><figcaption><p>Het paneel Automatisch weglakken met AI, naast het document</p></figcaption></figure>

De voorgestelde gebieden worden toegevoegd aan de gebieden die al op het document staan: verwijder de gebieden die ten onrechte zijn gevonden en voeg de gebieden toe die de AI heeft gemist. Om een instructie aan te passen, wijzigt u het paneel en klikt u opnieuw op **Automatisch weglakken met AI**: de nieuwe gebieden worden aan de vorige toegevoegd. Om vóór een nieuwe poging met een leeg document te beginnen, klikt u eerst op **Alle weglakkingen wissen**.

Sluit het paneel met **Paneel sluiten** (kruisje), of door opnieuw op **Automatisch weglakken met AI** in de werkbalk te klikken. Zolang de editor op dit document open blijft, behoudt het paneel zijn instellingen. Telkens wanneer een document wordt geopend, ook hetzelfde na het sluiten van de editor, keert het paneel terug naar zijn beginstand: standaardregels en onthouden regels, lege velden.

<figure><img src="../../.gitbook/assets/caviardage-analyse-ia.gif" alt="AI-analyse van een document en automatische detectie van de gebieden met identificatiegegevens van derden"><figcaption><p>De AI analyseert het document en plaatst de gebieden die u daarna controleert</p></figcaption></figure>

{% hint style="warning" %}
Het AI-resultaat is een eerste voorstel, geen definitieve beslissing. Een bevoegde persoon moet elk gebied controleren en valideren voordat het document wordt verstuurd.
{% endhint %}

***

## AI-weglakregels

Om te vermijden dat u voor elk document dezelfde instructies opnieuw typt, slaat u ze op als weglakregels, die door alle gebruikers van de werkruimte worden gedeeld. De gebruikte regels verschijnen in de sectie **Weglakregels** van het paneel. Hoe u ze aanmaakt, welke rechten ervoor gelden en hoe u ze in de instellingen beheert, staat in [AI-weglakregels](redaction-rules.md).

***

## Het afgeschermde bestand opslaan

Klik na de controle op **Weggelakt bestand opslaan**. De knop blijft inactief tot er ten minste één gebied is getekend. De schakelaar **Origineel bestand verwijderen**, standaard ingeschakeld, bepaalt wat er met het origineel gebeurt:

* Aan: het afgeschermde bestand vervangt het origineel definitief en het origineel wordt verwijderd.
* Uit: het afgeschermde bestand wordt als nieuwe bijlage toegevoegd, met het achtervoegsel `-redacted`, en het origineel blijft behouden.

Dastra vraagt u om bevestiging voordat het bestand wordt opgeslagen. Pagina's worden platgemaakt tot afbeeldingen: de verborgen tekst bestaat niet meer in het resulterende bestand en kan niet worden geëxtraheerd. Een afgeschermd bestand toont de indicator **Bestandsgegevens weggelakt**, met het aantal verborgen gebieden.

Het afgeschermde bestand mag niet groter zijn dan 50 MB. Is het groter, dan slaat Dastra niets op en toont het "Het weggelakte bestand zou groter worden dan 50 MB en kan niet worden opgeslagen. Splits het document in kleinere bestanden voordat u het weglakt." Om een grote PDF te splitsen, zie [Bijlagen](process.md#bijlagen).

{% hint style="info" %}
Een gewone ondoorzichtige rechthoek over een niet-platgemaakte PDF kan worden omzeild en is geen conforme redactie. Platmaken tot een afbeelding is de methode die gegevensbeschermingsautoriteiten aanbevelen.
{% endhint %}

***

## Aanbevelingen

* Controleer het afgeschermde document voordat u het verstuurt, om na te gaan dat er geen vertrouwelijke informatie zichtbaar is.
* Schakel **Origineel bestand verwijderen** uit om het origineel in het verzoek te bewaren, bijvoorbeeld voor uw compliancedossier, tenzij uw intern beleid verwijdering vereist.
* Combineer bij lange of complexe documenten (contracten met meerdere pagina's, rekeningafschriften) detectie met AI met een handmatige controle per pagina.
