### Wat hebben we overwogen?

De briefing vraagt om een website én een app.

| Optie | Voordelen | Nadelen |
|---|---|---|
| **Eén responsive web-app (HTML, CSS, JavaScript)** | Eén keer bouwen, werkt als website en als app op je beginscherm. | Kan geen muziek afspelen als het scherm uit staat. |
| Website + aparte app in Kotlin | Echte app uit de Play Store. | Alles twee keer bouwen. Werkt niet op iPhone. |
| React Native + website | Echte app voor iPhone en Android. | Nog steeds twee projecten. Wij kennen React nog niet. |

### Onze keuze

We bouwen **één responsive web-app in HTML, CSS en JavaScript**. Je kunt hem openen als website en op je telefoon op je beginscherm zetten als app. De muziek en video's komen van Spotify en YouTube. Die kun je in je eigen pagina zetten met hun speler (embed). De artikelen staan in een JSON-bestand.

Waarom? 39 van de 42 jongeren gebruiken het op de telefoon, maar ze willen het thuis ook op de laptop (I6, eis E4). Eén web-app werkt op allebei. Spotify en YouTube gebruiken we omdat jongeren daar al zijn (I1) en wij geen muziekrechten hebben. Een aparte Kotlin-app hebben we niet gekozen: dan bouwen we alles twee keer en werkt het niet op iPhones.

---

## 6. Testen

### Zo gaan we testen

- **Wanneer:** in twee rondes. Eerst met de wireframes in Figma, daarna met de werkende versie. Na elke ronde passen we het ontwerp aan.
- **Prototype:** het klikbare Figma-prototype voor ronde 1 staat klaar: [open het Figma-bestand](https://www.figma.com/design/zBHpqHIOHlG2kSoscij3tk). Zo gebruik je het:
  1. Kies in Figma **Duplicate** (of **Duplicate to your drafts**). Nu heb je je eigen kopie.
  2. Klik rechtsboven op **Present (▶)** en kies linksboven de flow die je wilt testen:
     - **Muziek ontdekken** begint bij het scherm "Start: kies een genre".
     - **Festival voorbereiden** begint bij het scherm "Kanaal: hiphop".
  3. Wil je op een telefoon testen? Klik op **Share prototype** en open de link op de telefoon.
  4. Typen in invulvelden werkt niet in een Figma-prototype. Vertel je testpersoon dat de velden al ingevuld zijn.
- **Wie:** 5 jongeren tussen 14 en 25 per ronde. Geen groepsleden. Minstens één festivalganger.
- **Hoe:** ze gebruiken het prototype op hun eigen telefoon. Eén taak doen ze op een laptop. Wij kijken mee, zeggen niets en schrijven op wat er gebeurt.

| Code | Taak (scenario) | Test welke eis | Uitkomst: geslaagd als |
|---|---|---|---|
| T1 | "Ga naar het hiphop-kanaal." | E2 | Binnen 15 seconden |
| T2 | "Lees een artikel en luister naar het nummer dat erbij hoort." | E1, E3 | Zonder de site te verlaten |
| T3 | "Ga naar een ander artikel. Zet daarna de muziek op pauze." | E5 | Muziek blijft spelen, pauze lukt |
| T4 | "Doe taak T2 nog een keer op de laptop." | E4 | Zonder hulp |