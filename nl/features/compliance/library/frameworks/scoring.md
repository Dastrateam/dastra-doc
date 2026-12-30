---
description: >-
  Kies hoe auditors de vereisten van een kader scoren, stel de te halen drempels
  in en markeer de kernmaatregelen.
---

# Scoremethode

Elke versie van een kader heeft een scoremethode. Ze bepaalt wat de auditor tijdens een audit voor elke vereiste invoert en hoe Dastra de score, de non-conformiteiten en het al dan niet halen van het doel berekent. De standaardmethode blijft die van de conformiteitsstatussen: bestaande kaders worden niet gewijzigd.

Deze instelling is bedoeld voor de beheerders van de bibliotheek. Ze hangt af van uw abonnement, net als het aanmaken van een kader vanaf nul. Ze vereist ook schrijftoegang tot de conformiteitsbibliotheek; zonder die toegang is de kaart alleen-lezen.

## De methode kiezen

1. Open **Conformiteit** > **Bibliotheek** > **Kaders** en open het kader.
2. Open het tabblad **Details**. De kaart **Scoremethode** staat tussen **Algemene informatie** en **Versie-informatie**.
3. Klik onder **Methode** op de gewenste methode.
4. Vul bij een gescoorde methode de drempels in (zie hieronder) en klik op **Opslaan**. De knop is pas actief na een wijziging.

De kaart blijft bewerkbaar op een gepubliceerde versie: ze hangt niet af van de bewerkingsmodus van het kader.

<figure><img src="../../../../.gitbook/assets/compliance-scoring-1.png" alt="Kaart Scoremethode van een kader met de vier methoden, de CyFun-voorinstellingen en de drie drempels"><figcaption><p>De kaart Scoremethode, in het tabblad Details van een kader</p></figcaption></figure>

### De vier methoden

| Methode | Wat de auditor invoert | Schaal |
| --- | --- | --- |
| **Conformiteitsstatussen** (standaard) | Eén status per vereiste: conform, deels conform, niet conform of niet van toepassing. | Geen, geen drempel |
| **CyberFundamentals (CyFun)** | Twee scores van 1 tot 5 per vereiste: de volwassenheid van de documentatie en van de implementatie. De score van de vereiste is hun gemiddelde, afgerond op het dichtstbijzijnde 0,5. | 1 tot 5 |
| **Volwassenheidsniveau** | Eén volwassenheidsniveau van 0 (Niet aanwezig) tot 5 (Geoptimaliseerd) per vereiste. | 0 tot 5 |
| **Dekkingsgraad** | Eén dekkingsgraad van 0 tot 100% per vereiste. | 0 tot 100 |

Bij de drie gescoorde methoden is de score van een audit het gemiddelde van de scores van de gescoorde vereisten. Vereisten die als niet van toepassing zijn gemarkeerd, worden niet meegeteld.

{% hint style="info" %}
Als u de methode wijzigt, worden de drempels gewist die u hebt ingevoerd: ze worden ingesteld op de schaal van de methode die u kiest.
{% endhint %}

## De drempels instellen

Gescoorde methoden voegen drie drempels toe, alle optioneel. Onder de velden herinnert de regel **Schaal van de methode** u aan de toegestane waarden, bijvoorbeeld "van 1 tot 5" voor CyFun. Een waarde buiten de schaal wordt geweigerd. De velden werken met stappen van 0,1 voor CyFun en volwassenheidsniveau (bijvoorbeeld 2,5) en met stappen van 1 voor dekkingsgraad.

| Drempel | Effect in een audit |
| --- | --- |
| **Doelscore** | De gemiddelde score die de audit moet halen. Een vereiste met een lagere score is een non-conformiteit. |
| **Minimum voor kernmaatregelen** | De score die elke kernmaatregel moet halen. Daaronder is de kernmaatregel een majeure non-conformiteit. Als u het veld leeg laat, geldt de doelscore voor de kernmaatregelen. |
| **Minimum per categorie** | De gemiddelde score die elke categorie moet halen. Een categorie is het hoofdstuk direct boven de vereisten. Laat het veld leeg als dit niet van toepassing is. |

Zonder drempel wordt geen enkele vereiste op basis van haar score als niet-conform beschouwd.

### CyFun-voorinstellingen

Met de CyFun-methode vullen de knoppen **Basic**, **Important** en **Essential** onder **CCB-drempels van het zekerheidsniveau** de drie drempels in met één klik. Het zijn de drempels van het conformiteitsbeoordelingsschema CyberFundamentals van het CCB (Centrum voor Cybersecurity België). De knop van het niveau waarvan de waarden overeenkomen met uw drempels, is gemarkeerd.

| Voorinstelling | Doelscore | Minimum voor kernmaatregelen | Minimum per categorie |
| --- | --- | --- | --- |
| **Basic** | 2,5 | 2,5 | leeg |
| **Important** | 3 | 3 | leeg |
| **Essential** | 3,5 | 3 | 3 |

U kunt de waarden daarna met de hand aanpassen.

## Kernmaatregelen

Een kernmaatregel is een vereiste die het kader als doorslaggevend beschouwt. Een niet-conforme kernmaatregel is een majeure non-conformiteit, terwijl elke andere niet-conforme vereiste een mineure non-conformiteit is. Dit begrip geldt voor elke methode.

Om een vereiste als kernmaatregel te markeren, bewerkt u ze in de editor van het kader en schakelt u **Kernmaatregel** in (zie [Een eigen kader aanmaken](custom.md)). Net als de methode hangt deze instelling af van uw abonnement. In de boom verschijnt dan een label **Sleutel** bij de vereiste. Alleen een conceptversie kan worden bewerkt. Een kader dat uit een sjabloon of uit een JSON- of Excelbestand is geïmporteerd, bevat zijn kernmaatregelen al gemarkeerd.

## Doel bereikt of niet

Wanneer een **Doelscore** is ingesteld, toont de audit **Doel n bereikt** of **Doel n niet bereikt**. Het doel is alleen bereikt als aan alle volgende voorwaarden is voldaan:

* alle toepasselijke vereisten hebben een score;
* de gemiddelde score haalt de doelscore;
* geen enkele kernmaatregel ligt onder zijn minimum;
* geen enkele categorie ligt onder haar minimum.

Als het doel niet is bereikt, geeft de audit de oorzaken: **Sommige toepasselijke vereisten hebben nog geen score**, **Gemiddelde score onder het doel**, **Kernmaatregelen onder hun minimum** of **Categorieën onder hun minimum**. Hoe u scores invoert en de resultaten leest, staat beschreven in [Audits](../../projects/audits.md).

## Vergrendeling en herberekening

### Methode vergrendeld na een audit

De methode is vergrendeld zodra er een audit bestaat op de versie van het kader, ook een gearchiveerde audit: de scores die al zijn ingevoerd, zouden met een andere methode niets betekenen. Dastra weigert de wijziging dan met het bericht "De scoremethode kan niet meer worden gewijzigd zodra het kader is geaudit. Maak in plaats daarvan een nieuwe versie van het kader aan."

### Drempels altijd bewerkbaar

De drempels blijven bewerkbaar, zelfs op een gepubliceerde en geaudite versie. Als u een drempel wijzigt of een kernmaatregel markeert of de markering ervan verwijdert, worden de audits die niet zijn gearchiveerd opnieuw berekend: hun scores, non-conformiteiten en doelstatus worden bijgewerkt.

### Nieuwe versie

Een nieuwe versie behoudt de methode en de drempels van de versie waarvan ze afkomstig is. Een versie die met **Een nieuwe versie aanmaken** is gemaakt, behoudt ook haar kernmaatregelen. Een geïmporteerde versie of een versie die uit de bron is overgenomen, krijgt de kernmaatregelen van het bestand of van de bron. Ze heeft nog geen audit, dus haar methode kan worden gewijzigd. Zie [Versies van een kader](versions.md).

## Sjabloon of geïmporteerd bestand

Een kader dat uit een Dastra-sjabloon is aangemaakt of uit een bestand is geïmporteerd, bevat zijn methode, drempels en kernmaatregelen. Het tabblad **Details** van het sjabloon toont ze alleen-lezen vóór het aanmaken (zie [Importeren en sjablonen van Dastra](import.md)). Een JSON- of Excelbestand dat uit Dastra is geëxporteerd, bevat de methode, de drempels en de kernmaatregelen.

### Een Excelbestand opnieuw importeren

Importeer het bestand met dezelfde interfacetaal als bij de export, of vink de oorspronkelijke kolommen aan beide kanten aan (zie [Importeren en sjablonen van Dastra](import.md)). Anders worden de kolommen niet herkend en wordt de import geweigerd. In dezelfde taal wordt een gewijzigd of verkeerd getypt label van de methode zonder waarschuwing vervangen door **Conformiteitsstatussen**: behoud het geëxporteerde label.

### Een nieuwe versie importeren

Met **Een nieuwe versie importeren** (Excel of JSON) of een update vanuit de bron worden de methode en de drempels van het bestand of sjabloon genegeerd: de versie behoudt die van de vorige versie. De kernmaatregelen van het bestand worden wel toegepast. Een bestand zonder kolom **Kernmaatregel** verwijdert de kernmaatregelen van de vereisten die het bevat.
