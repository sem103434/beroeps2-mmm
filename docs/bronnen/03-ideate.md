### Brainstorm

Iedereen in het team heeft 6 snelle schetsen gemaakt in 8 minuten. Van de 24 schetsen hebben we de beste ideeën samengevoegd tot drie concepten.

### De drie concepten

**Concept A: Genre-kanalen**
Je kiest een genre, bijvoorbeeld hiphop. Het scherm verandert dan helemaal: andere kleuren, een video op de achtergrond, korte artikelen en een speler onderin. Alles van dat genre komt samen.

**Concept B: Swipe-feed**
Net als TikTok. Je swipet omhoog en krijgt steeds een nieuw nummer met video en een korte tekst.

**Concept C: Online magazine**
Een gewoon magazine met artikelen. In het artikel staan de nummers en clips.

### Vergelijking met de eisen

| Eis | A: Genre-kanalen | B: Swipe-feed | C: Online magazine |
|---|---|---|---|
| E1 alles op één scherm (Must) | ✔ | ✔ | ✔ |
| E2 genre laat alles samenkomen (Must) | ✔ dat is het hele idee | ✘ geen genres, alles door elkaar | ✘ alleen per artikel |
| E3 korte artikelen (Must) | ✔ | ✔ heel kort | ✘ lange artikelen |
| E4 telefoon en laptop (Must) | ✔ | ✘ werkt alleen goed op telefoon | ✔ |
| E5 muziek blijft spelen (Should) | ✔ mini-speler | ✘ stopt bij elke swipe | ✘ |

### Onze keuze

We kiezen **concept A, genre-kanalen**. Het is het enige concept dat alle Must-eisen haalt. Het past ook het best bij de briefing: daar staat dat de kanalen "fuseren" als je een genre aanklikt (E2).

Concept B was populair in ons team, maar het werkt niet goed op een laptop (E4) en heeft geen genres (E2). Concept C lijkt te veel op de oude magazines waar jongeren op afhaken (I2, I5).

### User flows van concept A

In de diagrammen is een rechthoek een scherm of een actie, een ruit een keuze, en een afgeronde vorm het begin of einde.

#### Flow 1: muziek ontdekken via een genre

```mermaid
flowchart TD
    A(["Bezoeker opent de website of app"]) --> B["Start"]
    B --> C["Kies een genre"]
    C --> D["Genre-kanaal: kleur, video en artikelen"]
    D --> E["Artikel van 1 minuut"]
    E --> F["Nummer speelt in de mini-speler"]
    F --> G{"Wat wil je nu?"}
    G -- "Clip kijken" --> H["Video"]
    H --> G
    G -- "Ander artikel" --> E
    G -- "Ander genre" --> C
    G -- Stoppen --> I(["Muziek op pauze of site sluiten"])
```

#### Flow 2: een festival voorbereiden

```mermaid
flowchart TD
    A(["Bezoeker opent de website of app"]) --> B["Start"]
    B --> C["Genre-kanaal"]
    C --> D["Artikel over de line-up"]
    D --> E["Festivalpagina met alle artiesten"]
    E --> F["Luister een nummer in de mini-speler"]
    F --> G{"Meer weten over deze artiest?"}
    G -- Ja --> H["Artikel over de artiest"]
    H --> E
    G -- Nee --> I{"Nog een artiest beluisteren?"}
    I -- Ja --> F
    I -- Nee --> J(["Klaar voor het festival"])
```