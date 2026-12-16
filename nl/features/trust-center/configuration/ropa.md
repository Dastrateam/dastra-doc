---
description: >-
  Voeg het tabblad Verwerkingsregister toe aan uw Trust Center en kies welke
  verwerkingsactiviteiten het publiceert: alle gepubliceerde, die aan voorwaarden
  voldoen, of een selectie.
---

# Register van verwerkingen

Deze functie voegt een tabblad **Verwerkingsregister** toe aan het portaal. Ze is bedoeld voor de personen die het Trust Center configureren en vereist de functie [Verwerkingsregister](../../ropa/README.md) in uw abonnement.

## Het tabblad activeren

Vink **Verwerkingsregister** aan in de sectie **Configuratie** van de bewerkingspagina. De sectie **Verwerkingsregister** wordt dan verderop op de pagina ontgrendeld, met de keuze van de gepubliceerde verwerkingsactiviteiten. Zie [Startpagina en algemene configuratie](home.md).

## De gepubliceerde verwerkingsactiviteiten kiezen

Kies in de sectie **Verwerkingsregister** een van de drie modi. Elk Trust Center heeft zijn eigen instelling: twee Trust Centers van dezelfde organisatorische eenheid kunnen verschillende verwerkingsactiviteiten publiceren.

| Modus | Gepubliceerde verwerkingsactiviteiten |
| --- | --- |
| **Alle actieve verwerkingsactiviteiten publiceren** | Elke verwerkingsactiviteit met de status **Gepubliceerd**. Dit is de modus van een Trust Center dat nog nooit is ingesteld. |
| **Alleen de verwerkingsactiviteiten publiceren die aan deze voorwaarden voldoen** | De verwerkingsactiviteiten die voldoen aan de voorwaarden die u definieert. |
| **Alleen de hieronder gekozen verwerkingsactiviteiten publiceren, ongeacht hun status** | De verwerkingsactiviteiten die u een voor een kiest, ook concepten. |

Het wijzigen van de modus vervangt de huidige instelling: de voorwaarden of de gekozen verwerkingsactiviteiten gaan verloren.

<figure><img src="../../../.gitbook/assets/trust-center-ropa-1.png" alt="Sectie Verwerkingsregister met de modus voorwaarden, twee voorwaarden (Status en Type) en het vak met het aantal gepubliceerde verwerkingsactiviteiten" width="994"><figcaption><p>De modus voorwaarden en het vak dat de gepubliceerde verwerkingsactiviteiten telt</p></figcaption></figure>

### Publiceren op basis van voorwaarden

Kiest u deze modus, dan verschijnt een eerste voorwaarde: **Status** **Gelijk aan** **Gepubliceerd**. Wijzig of vul ze aan:

1. Kies bij **Selecteer een veld** de kolom die u wilt vergelijken. De velden zijn de kolommen van het verwerkingsregister.
2. Kies de operator en vervolgens de waarde.
3. Klik op **Voeg een voorwaarde toe** om er een toe te voegen, of op **Voeg een groep voorwaarden toe** om meerdere voorwaarden te groeperen.
4. Klik op de knop **En**, links van de voorwaarden, om over te schakelen naar **of**, en omgekeerd. Het scheidingsteken geldt voor alle voorwaarden van de groep: om **En** en **of** te combineren, gebruikt u een groep voorwaarden.

Een Trust Center accepteert maximaal 10 voorwaarden. Zolang een voorwaarde onvolledig is, verschijnt het vak met het aantal gepubliceerde verwerkingsactiviteiten niet.

Bijvoorbeeld: **Status** **Gelijk aan** **Gepubliceerd**, gevolgd door **En** **Type** **Gelijk aan** **Verwerker**, publiceert alleen de gepubliceerde verwerkingsactiviteiten die u als verwerker uitvoert.

{% hint style="warning" %}
De voorwaarden vervangen de regel over de status. Verwijdert u de voorwaarde op de **Status**, dan worden de conceptverwerkingsactiviteiten die aan de overige voorwaarden voldoen, gepubliceerd.
{% endhint %}

### Een selectie publiceren

Kiest u deze modus, dan verschijnt het veld **Verwerkingsactiviteiten**. Kies de te publiceren verwerkingsactiviteiten: hun status doet er niet toe. Zolang u er geen kiest, is het register leeg.

### Eén Trust Center per klant

Een verwerker kan per klant een Trust Center openen, elk met zijn eigen verwerkingsactiviteiten. Om alleen de verwerkingsactiviteiten te publiceren die voor één klant worden uitgevoerd, koppelt u ze op een van twee manieren aan die klant:

* kies ze een voor een met de selectiemodus;
* of geef ze een label dat specifiek is voor de klant en voeg vervolgens, in de modus voorwaarden, een voorwaarde toe op het veld **Labels** met het label van de klant.

### Het aantal gepubliceerde verwerkingsactiviteiten controleren

Onder de instelling toont een vak live hoeveel verwerkingsactiviteiten de instelling publiceert, bijvoorbeeld "12 verwerkingsactiviteiten zijn gepubliceerd". Het wordt bij elke wijziging bijgewerkt, nog voordat u opslaat. Controleer het voordat u het Trust Center opslaat of publiceert.

## Bereik en weergave

Ongeacht de modus bevat het register alleen de verwerkingsactiviteiten die tot de organisatorische eenheid van het Trust Center of tot een van de onderliggende eenheden behoren. Een verwerkingsactiviteit die de instelling niet publiceert, blijft onbereikbaar, zelfs met het rechtstreekse adres.

Op de openbare pagina krijgen bezoekers ook een filter **Organisatorische eenheid** op het register wanneer de eenheid van het Trust Center onderliggende eenheden heeft. Het biedt alleen de eenheid van het Trust Center en de onderliggende eenheden ervan aan.
