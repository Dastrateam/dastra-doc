---
description: >-
  Voeg de kaders van een conformiteitsproject toe en kies de controles, tests en
  risico's die u importeert.
---

# Projectontwerp

In de fase **Design** voegt u de kaders van het project toe en kiest u de controles, tests en risico's die u importeert. Voor een overzicht van de fasen, zie [Projecten](README.md).

De perimeter en de gebruikers van het project worden bepaald bij het aanmaken ervan: zie [Een project aanmaken](README.md#een-project-aanmaken).

<figure><img src="../../../.gitbook/assets/image-433.png" alt="De fasen van het conformiteitsproject, met de fase Design" width="500"><figcaption></figcaption></figure>

## Een kader toevoegen

Een conformiteitsproject is gebaseerd op een of meer kaders: standaarden, of interne of eigen kaders. Als u een kader toevoegt, importeert u de vereisten ervan en, afhankelijk van uw keuzes, de controles, tests en risico's. U kunt meerdere kaders na elkaar aan hetzelfde project toevoegen.

1. Klik op het **Overzicht** van het project op **Een kader aan het project toevoegen**.
2. Klik bij de stap **Selectie van het kader** op **Toevoegen** op de kaart van het kader. **Voorbeeld** toont de inhoud ervan.
3. Kies bij de stap **Controles selecteren** voor **Importeer alle controles van het kader** of **Geen enkele controle importeren, ik wil het kader zelf implementeren** en klik op **Volgende**.
4. Kies bij de stap **Risico's selecteren** voor **Importeer alle risico's van het kader** of **Importeer geen risico, ik wil het kader zelf implementeren** en klik op **Volgende**.
5. Controleer bij de stap **Voorbeeld** de elementen die aan uw project worden toegevoegd: controles, tests, risico's en bedreigingen, elk met zijn status. Klik op **Valideren**.

<figure><img src="../../../.gitbook/assets/image-434.png" alt="Selectie van een kader om aan het project toe te voegen"><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/compliance-design-1.png" alt="Stap Controles selecteren met de opties om de controles van het kader te importeren"><figcaption></figcaption></figure>

Alleen gepubliceerde versies van een kader worden aangeboden. Bestaan er meerdere gepubliceerde versies, kies dan de versie in de lijst **Te installeren versie** die bij de stap **Controles selecteren** naast de naam van het kader staat; de huidige versie is vooraf geselecteerd.

Het project blijft gekoppeld aan de geïnstalleerde versie. Wanneer dat niet meer de huidige versie is, toont de kaderkaart in het projectoverzicht het label **Beschikbare update**. Overstappen naar een andere versie gebeurt handmatig met de actie **De versie van het kader bijwerken**, die niet mogelijk is zolang er een audit loopt in het project (zie [Versies van een kader](../library/frameworks/versions.md)).

## Controles delen tussen kaders

Wanneer er meerdere kaders aan het project worden toegevoegd, detecteert Dastra de gemeenschappelijke controles. Een controle die al in het project staat, wordt niet een tweede keer geïmporteerd: door haar uit te voeren dekt u ook de vereisten van het nieuwe kader. Op de kaart van een kader bij de stap **Selectie van het kader** toont het percentage het aandeel van zijn controles dat al in het project staat.

## Initialisatie van controles en tests

De geïmporteerde controles worden met de status **Niet geïmplementeerd** aan het project toegevoegd: u moet ze nog invoeren en daarna hun status op **Geïmplementeerd** zetten (zie [Status en uitsluiting van een controle](implement.md#status-en-uitsluiting-van-een-controle)). Hun tests worden aan de controles gekoppeld met het resultaat **Ontbrekend bewijs**: er is nog geen bewijs verzameld.

<figure><img src="../../../.gitbook/assets/image-438.png" alt="Projectoverzicht met de geïmporteerde kaders" width="551"><figcaption></figcaption></figure>

## Voorbereiding van de risicoanalyse

De risico's die met een kader worden geïmporteerd, vormen de basis van de initiële risicobeoordeling en het referentiepunt voor de berekening van het restrisico nadat de controles zijn toegepast. Om ze te beoordelen, zie [Projectimplementatie](implement.md#risicos-koppelen-en-beoordelen).

<figure><img src="../../../.gitbook/assets/image-439.png" alt="Risicomatrix van het project" width="508"><figcaption></figcaption></figure>

## Een kader uit het project verwijderen

Op het **Overzicht** van het project biedt het menu **⋯** van een kaderkaart **Verwijder het kader**. Dastra verwijdert dan uit het project de controles, tests, risico's en bedreigingen die alleen aan dat kader zijn gekoppeld. Een controle die het project nog via een ander kader toepast, blijft behouden. De gearchiveerde audits van dat kader worden samen met het kader verwijderd, beoordelingen inbegrepen.

Verwijderen is niet mogelijk zolang een audit van dat kader niet is gearchiveerd (zie [Audits](audits.md)).

Ga daarna verder met de fase **Implementatie** (zie [Projectimplementatie](implement.md)).
