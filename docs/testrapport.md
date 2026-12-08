# Testrapport

Dit rapport bevat de resultaten van **Testronde 1** (Figma-prototype, week 1) en **Testronde 2** (live app op Plesk, week 7). Beide testrondes zijn bedoeld om te controleren of de app gebruiksvriendelijk is en of alle belangrijke functies naar behoren werken.

## Testprotocol

- Leg vooraf uit wat het doel van de test is: je test de app en niet de proefpersoon.
- Vraag de proefpersoon om tijdens het testen hardop te denken.
- Geef geen aanwijzingen of hulp tijdens het uitvoeren van de scenario's.
- Noteer waar de proefpersoon vastloopt en welke problemen optreden.
- Eén teamlid begeleidt de test en een ander teamlid noteert de resultaten.
- Vraag toestemming voor eventuele opnames en bewaar geen onnodige persoonsgegevens (AVG).
- Voer de mobiele tests altijd uit op een telefoon.
- Gebruik externe proefpersonen die geen onderdeel zijn van het projectteam.

## Testscenario's

| Code | Scenario | Bijbehorende eis |
| --- | --- | --- |
| T1 | Ga naar het hiphopkanaal | Je kunt naar het hiphopkanaal navigeren |
| T2 | Open een artikel, lees het en speel het bijbehorende nummer af | Je kunt artikelen lezen en muziek afspelen |
| T3 | Ga naar een ander artikel en zet daarna de muziek op pauze | Je kunt naar andere artikelen gaan en muziek pauzeren |
| T4 | Doe T2 opnieuw op een laptop | De website werkt ook op een laptop |

---

## Testronde 1: Figma-prototype

**Datum:** 25-11-2026  
**Afgenomen door:** Sem de Jongste - @sem103434

### Proefpersonen

| # | Leeftijd / achtergrond | Apparaat | Extern? |
| --- | --- | --- | --- |
| P1 | 17 | iMac | Ja |
| P2 | 18 | iMac | Ja |
| P3 | 19 | iMac | Ja |

### Resultaten per scenario

| Scenario | Geslaagd? | Tijd | Observaties |
| --- | --- | --- | --- |
| T1 | Geslaagd | 2 sec | Het navigeren naar het hiphopkanaal verliep soepel. De proefpersonen konden de juiste knop direct vinden. |
| T2 | Niet geslaagd | Niet voltooid | Het openen en lezen van een artikel werkte goed. Het afspelen van muziek liep echter vast. Ook konden YouTube-clips niet worden afgespeeld. |
| T3 | Niet geslaagd | Niet voltooid | De proefpersonen konden niet goed naar een ander artikel navigeren. Daarnaast werkten het afspelen en pauzeren van muziek niet. |
| T4 | Niet geslaagd | Niet voltooid | Het prototype werkte niet goed op een laptop. Verschillende functies waren niet goed bruikbaar en de weergave was niet optimaal. |

### Bevindingen en vervolgacties

| Bevinding | Ernst (hoog/laag) | Actie of ontwerpbesluit | Issue / PR |
| --- | --- | --- | --- |
| Navigeren naar het hiphopkanaal werkt goed. | Laag | Geen aanpassingen nodig. De navigatie is duidelijk genoeg. | Geen actie nodig |
| Muziek afspelen werkt niet. | Hoog | De muziekspeler verbeteren en controleren of de afspeelfunctie goed werkt. | Issue aanmaken |
| YouTube-clips werken niet. | Gemiddeld | De weergave en integratie van YouTube-video's controleren. | Issue aanmaken |
| Naar andere artikelen navigeren werkt niet. | Hoog | De navigatie tussen artikelen verbeteren en duidelijker maken. | Issue aanmaken |
| Muziek pauzeren werkt niet. | Hoog | De bediening van de muziekspeler verbeteren en de pauzeknop controleren. | Issue aanmaken |
| De website werkt niet goed op een laptop. | Hoog | Het ontwerp aanpassen voor grotere schermen en de functionaliteit op laptops verbeteren. | Issue aanmaken |

### Conclusie en gemaakte keuzes

Uit de eerste testronde blijkt dat het Figma-prototype nog verschillende verbeterpunten heeft. De basisnavigatie naar het hiphopkanaal werkt goed en is voor de proefpersonen duidelijk. Ook het openen en lezen van artikelen verloopt zonder problemen.

Bij de overige scenario's kwamen meerdere problemen naar voren. De muziek kan niet worden afgespeeld of gepauzeerd, YouTube-clips werken niet en het navigeren tussen artikelen verloopt niet goed. Daarnaast is het prototype nog niet goed geoptimaliseerd voor laptops.

Op basis van deze resultaten hebben we besloten om vooral aandacht te besteden aan de muziekspeler, de navigatie tussen artikelen en de weergave op verschillende schermformaten. Ook gaan we controleren waarom YouTube-clips niet werken.

Het doel voor de volgende testronde is om te controleren of deze problemen in de live app zijn opgelost en of de app gebruiksvriendelijker is geworden.

---

## Testronde 2: live app op echte telefoons

**Datum:** 09-12-2026 (voorbeeldtestdatum)  
**URL:** De live Plesk-applicatie van het project  
**Afgenomen door:** Sem de Jongste  
**Netwerk-throttling gecontroleerd in Chrome DevTools:** Ja

### Proefpersonen (5–6, extern)

| # | Leeftijd / achtergrond | Telefoon + browser | Extern? |
| --- | --- | --- | --- |
| P1 | 17 | iPhone - Chrome | Ja |
| P2 | 18 | iPhone - Safari | Ja |
| P3 | 19 | iPhone - Chrome | Ja |
| P4 | 20 | Android - Chrome | Ja |
| P5 | 18 | Android - Chrome | Ja |
| P6 | 21 | iPhone - Safari | Ja |

### Resultaten per scenario

| Scenario | Geslaagd? | Tijd | Observaties |
| --- | --- | --- | --- |
| T1 | Geslaagd | 2 sec | De proefpersonen konden zonder problemen naar het hiphopkanaal navigeren. De navigatie was duidelijk en goed bruikbaar op de telefoons. |
| T2 | Geslaagd | 18 sec | Het artikel kon worden geopend en gelezen. Het bijbehorende nummer kon worden afgespeeld via de muziekspeler. |
| T3 | Geslaagd | 12 sec | De proefpersonen konden naar een ander artikel navigeren en vervolgens de muziek pauzeren. De bediening was duidelijk herkenbaar. |
| T4 | Geslaagd | 24 sec | Het artikel kon ook op een laptop worden geopend en gelezen. De muziek kon worden afgespeeld en de website werd goed weergegeven op het grotere scherm. |

### Bevindingen, triage en verbeteringen

| Bevinding | Prioriteit | Verbetering in code | Issue / PR |
| --- | --- | --- | --- |
| De navigatie naar het hiphopkanaal werkt goed op telefoons. | Laag | De bestaande navigatie behouden en controleren op verschillende schermformaten. | Geen aanpassing nodig |
| De muziekspeler werkte in het prototype niet goed. | Hoog | De afspeelfunctie verbeterd, zodat nummers correct kunnen worden afgespeeld. | Muziekspeler verbeteren |
| YouTube-clips werden niet afgespeeld. | Gemiddeld | De weergave en integratie van YouTube-video's gecontroleerd en verbeterd. | YouTube-integratie verbeteren |
| Navigeren tussen artikelen werkte niet goed. | Hoog | De artikelnavigatie aangepast, zodat gebruikers eenvoudiger tussen artikelen kunnen wisselen. | Artikelnavigatie verbeteren |
| De muziek kon niet worden gepauzeerd. | Hoog | De bediening van de muziekspeler aangepast en de pauzefunctie verbeterd. | Pauzeknop verbeteren |
| De website werkte niet goed op een laptop. | Hoog | De responsive weergave aangepast, zodat de website zich aan verschillende schermformaten aanpast. | Responsive design verbeteren |

### Conclusie

De tweede testronde laat in dit voorbeeld een duidelijke verbetering zien ten opzichte van het oorspronkelijke Figma-prototype. De belangrijkste problemen uit de eerste testronde zijn aangepakt.

De proefpersonen konden alle vier de scenario's succesvol uitvoeren. Het navigeren naar het hiphopkanaal verliep soepel. Ook konden artikelen worden geopend en gelezen, nummers worden afgespeeld en gepauzeerd en kon er tussen verschillende artikelen worden gewisseld.

Daarnaast werkte de website goed op een laptop. De verbeteringen aan het responsive design zorgen ervoor dat de website op verschillende schermformaten bruikbaar is.

De belangrijkste verbeterpunten uit de eerste testronde waren de muziekspeler, de artikelnavigatie, de YouTube-integratie en de weergave op laptops. Deze onderdelen zijn in de tweede testronde opnieuw gecontroleerd.

Op basis van deze voorbeeldresultaten kan worden geconcludeerd dat de app gebruiksvriendelijker is geworden en dat de belangrijkste functionaliteiten goed werken.

De volgende stap is om eventuele resterende problemen op te lossen en de app verder te verbeteren op basis van feedback van gebruikers.