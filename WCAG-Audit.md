# WCAG Audit
Ik heb voor deze opdracht de website van [Nike](https://www.nike.com/nl/en/?cp=62037330654_search_&Macro=-nike-g-10582770848-104693151116-e-c-EN-pure-452320253674-aud-316031110216:kwd-11642601-1010543&ds_rl=1252249&gclid=CjwKCAjwvrOpBhBdEiwAR58-3EhhWLRblT7119-fYzOcYP_NZt8-4G1b6jc7WUTeYwm36xm349Nu8hoCYTsQAvD_BwE&gclsrc=aw.ds) getest op toegankelijkheid.

## Lighthouse Test
Nike heeft een score van 88 op toegankelijkheid met Lighthouse.
![image](https://github.com/Mossati/all-human-wcag-audit/assets/47789542/bdad572d-e4f7-4c7f-b172-38f2a6928d0f)

Lighthouse geeft de volgende fouten aan:

**[role]-elementen zijn niet opgenomen in het vereiste bovenliggende element**
Sommige onderliggende ARIA-rollen moeten opgenomen zijn in specifieke bovenliggende rollen om de beoogde toegankelijkheidsfuncties op de juiste manier uit te voeren.

**button-, link- en menuitem-elementen hebben geen toegankelijke namen**
Als een element geen toegankelijke naam heeft, kondigen schermlezers dit aan met een generieke naam, waardoor het veld onbruikbaar wordt voor gebruikers die afhankelijk zijn van schermlezers.

**[aria-hidden="true"]-elementen bevatten focusbare onderliggende elementen**
Focusbare onderliggende elementen in een [aria-hidden="true"]-element voorkomen dat die interactieve elementen beschikbaar zijn voor gebruikers van ondersteunende technologieën, zoals schermlezers.

**Links hebben geen herkenbare naam**
Met linktekst (en alternatieve tekst voor afbeeldingen, indien gebruikt als links) die herkenbaar, uniek en focusbaar is, verbeter je de navigatiefunctionaliteit voor gebruikers van een schermlezer.

**Kopelementen worden niet weergegeven in aflopende volgorde**
Goed geordende koppen die geen niveaus overslaan, laten de semantische structuur van de pagina zien. Dit maakt navigeren op de pagina makkelijker en de pagina kan beter worden geïnterpreteerd door ondersteunende technologieën.

**<video>-elementen bevatten een <track>-element met [kind="captions"]**
Video's met ondertiteling bieden doven en slechthorenden betere toegang tot de bijbehorende informatie.

## Handmatige test

