# WCAG Audit
Ik heb voor deze opdracht de website van [Nike](https://www.nike.com/nl/en/?cp=62037330654_search_&Macro=-nike-g-10582770848-104693151116-e-c-EN-pure-452320253674-aud-316031110216:kwd-11642601-1010543&ds_rl=1252249&gclid=CjwKCAjwvrOpBhBdEiwAR58-3EhhWLRblT7119-fYzOcYP_NZt8-4G1b6jc7WUTeYwm36xm349Nu8hoCYTsQAvD_BwE&gclsrc=aw.ds) getest op toegankelijkheid.

## Lighthouse Test
Nike heeft een score van 88 op toegankelijkheid met Lighthouse.

![image](https://github.com/Mossati/all-human-wcag-audit/assets/47789542/bdad572d-e4f7-4c7f-b172-38f2a6928d0f)

### Lighthouse fouten:

**[role]-elementen zijn niet opgenomen in het vereiste bovenliggende element**

Sommige onderliggende ARIA-rollen moeten opgenomen zijn in specifieke bovenliggende rollen om de beoogde toegankelijkheidsfuncties op de juiste manier uit te voeren.

![image](https://github.com/Mossati/all-human-wcag-audit/assets/47789542/419cd844-9240-4b83-9540-fa934ef34aae)

**button-, link- en menuitem-elementen hebben geen toegankelijke namen**

Als een element geen toegankelijke naam heeft, kondigen schermlezers dit aan met een generieke naam, waardoor het veld onbruikbaar wordt voor gebruikers die afhankelijk zijn van schermlezers.

![image](https://github.com/Mossati/all-human-wcag-audit/assets/47789542/fe6dc9d7-47ac-4835-ac9f-3ead0fdc6e7e)

**[aria-hidden="true"]-elementen bevatten focusbare onderliggende elementen**

Focusbare onderliggende elementen in een [aria-hidden="true"]-element voorkomen dat die interactieve elementen beschikbaar zijn voor gebruikers van ondersteunende technologieën, zoals schermlezers.

![image](https://github.com/Mossati/all-human-wcag-audit/assets/47789542/3ca80b02-9ec0-4eb5-af39-6287418817e7)

**Links hebben geen herkenbare naam**

Met linktekst (en alternatieve tekst voor afbeeldingen, indien gebruikt als links) die herkenbaar, uniek en focusbaar is, verbeter je de navigatiefunctionaliteit voor gebruikers van een schermlezer.

![image](https://github.com/Mossati/all-human-wcag-audit/assets/47789542/1bffd00c-28e9-4972-b881-10b9aa16c599)

**Kopelementen worden niet weergegeven in aflopende volgorde**

Goed geordende koppen die geen niveaus overslaan, laten de semantische structuur van de pagina zien. Dit maakt navigeren op de pagina makkelijker en de pagina kan beter worden geïnterpreteerd door ondersteunende technologieën.

![image](https://github.com/Mossati/all-human-wcag-audit/assets/47789542/4ac6124c-59d2-47ae-88eb-5c26ae881781)

**<video>-elementen bevatten een <track>-element met [kind="captions"]**

Video's met ondertiteling bieden doven en slechthorenden betere toegang tot de bijbehorende informatie.

![image](https://github.com/Mossati/all-human-wcag-audit/assets/47789542/671995cc-1496-4207-9f53-94fdd288b847)

### Lighthouse geslaagde controles:

* [aria-*]-kenmerken komen overeen met hun rollen
* [aria-hidden="true"] is niet aanwezig in het document <body>
* [role]-elementen bevatten alle vereiste [aria-*]-kenmerken
* Elementen met een ARIA [role] die vereisen dat onderliggende elementen een specifieke [role] bevatten, bevatten alle vereiste onderliggende elementen.
* [role]-waarden zijn geldig
* [aria-*]-kenmerken bevatten geldige waarden
* [aria-*]-kenmerken zijn geldig en niet verkeerd gespeld
* Knoppen hebben een toegankelijke naam
* ARIA-ID's zijn uniek
* Afbeeldingselementen bevatten [alt]-kenmerken
* Formulierelementen hebben bijbehorende labels
* [user-scalable="no"] wordt niet gebruikt in het <meta name="viewport">-element en het [maximum-scale]-kenmerk is niet minder dan 5.
* De contrastverhouding van achtergrond- en voorgrondkleuren is voldoende
* Document bevat een <title>-element
* [id]-kenmerken voor actieve, focusbare elementen zijn uniek
* <html>-element bevat een [lang]-kenmerk
* <html>-element bevat een geldige waarde voor het [lang]-kenmerk
* Lijsten bevatten alleen <li>-elementen en elementen voor scriptondersteuning (<script> en <template>).
* Lijstitems (<li>) zijn geplaatst tussen bovenliggende <ul>-, <ol>- of <menu>-elementen
* Geen element dat een [tabindex]-waarde heeft die groter is dan 0
* [lang]-kenmerken bevatten een geldige waarde

## Handmatige test
* The page has a logical tab order
* Interactive controls are keyboard focusable
* Interactive elements indicate their purpose and state
* The user's focus is directed to new content added to the page
* User focus is not accidentally trapped in a region
* Custom controls have associated labels
* Custom controls have ARIA roles
* Visual order on the page follows DOM order
* Offscreen content is hidden from assistive technology
* HTML5 landmark elements are used to improve navigation

**Keyboard**

Het tabben door de website werkt prima, hij selecteerd alle elementen waarop je kan klikken en gaat in logische volgorde
naar beneden.

**Screenreader**

* Elke image heeft een alt tekst.
* Alle controls hebben aria labels
* De aria labels kloppen en hebben de juiste rol
* De volgorde van de elementen is ook juist

**Interactive Elements**

De buttons worden duidelijk aangegeven waardoor je weet op wat je kan klikken, maar je hebt ook lijsten van producten waarop je kan
klikken maar dat wordt niet heel erg duidelijk uitgebeeld.

**Headings and landmarks**

De website maakt geen gebruik van "main", "article" of "section" alles is gemaakt met "div" wat de code
niet zo overzichtelijk maakt.
De kop teksten zijn wel goed aangegeven.

## Kleur contrast
### Check the contrast for all large-sized text.
De kleur contrast bij Nike heeft als resultaat 18.9 voor de headers omdat ze een
witte achtergrond gebruiken met zwarte tekst kleur wat zorgt voor een duidelijk contrast.
De zwarte tekst slaagd voor alle levels.

### Check the contrast for all normal-sized text.
De grijze tekst heeft een resultaat van 3.8 wat zorgt voor een niet zo duidelijk contrast.
het slaagd alleen voor grote tekst in level AA minimum en voor de UI in level AA non-text contrast.
Maar ze gebruiken ook zwarte kleur voor normale tekst wat weer wel een goed contrast heeft.

![image](https://github.com/Mossati/all-human-wcag-audit/assets/47789542/c9077e1e-a18e-42d6-88af-a609d147d2c8)

### Check the contrast for all icons.
De icons van Nike zijn zwart met een witte achtergrond waardoor ze ook een score hebben van 18.9

### Check the contrast of borders for input elements (text input, radio buttons, checkboxes, etc.)
Nike gebruikt geen borders voor de input elementen.

### Check text that overlaps images or video.
Voor afbeeldingen met tekst erop is de contrast ook duidelijk want de afbeeldingen zijn wat donkerder en de
tekst is wit wat zorgt voor een goed contrast.
De contrast heeft een gemiddelde score van 8.9 voor de afbeeldingen wat slaagd voor alle levels.

![image](https://github.com/Mossati/all-human-wcag-audit/assets/47789542/96af4599-7699-426e-afc9-5ed5797b6db7)

### Check custom ::selection colors.
Nike gebruikt de standaard blauwe selection kleur wat een duidelijk contrast heeft.
