# Mijn Ironman

Mobiele trainingsapp voor een halve (70.3) of hele (140.6) triatlon. Vooraf ingevuld voor de Ironman 70.3 Maastricht op 5 september 2027.

- **Vandaag:** training van de dag, hoe je je voelt en uren deze week
- **Schema:** weekschema dat terugrekent vanaf de racedatum, met basis, opbouw, piek, taper en herstelweken
- **Loggen:** duur, afstand, zwaarte, hartslag en notitie
- **Voortgang:** uren, conditie, vermoeidheid, logboek en testwaarden (FTP, drempeltempo, CSS)
- **Doelen:** tussendoelen en een raceplan met tijdslimieten

## Gebruiken

De app is één HTML-bestand zonder installatie of buildstap. Open `index.html` in een browser, of start een lokale server:

```sh
python3 -m http.server 8000
```

Ga daarna naar `http://localhost:8000`.

## Online zetten met GitHub Pages

1. Zet deze bestanden in de hoofdmap van je repository.
2. Ga naar **Settings > Pages**.
3. Kies bij **Source** voor *Deploy from a branch*, dan `main` en `/ (root)`.
4. Open de link op je telefoon en kies in het browsermenu voor toevoegen aan het beginscherm.

## Gegevens

Alles wat je invult blijft in de browser van je apparaat (`localStorage`, sleutel `mijn-ironman`). Er gaat niets naar de repository of een server. Gegevens worden niet gedeeld tussen apparaten en verdwijnen als je de browsergegevens wist. Je logboek kun je via het menu als CSV downloaden.

De lettertypes (Bebas Neue en Archivo) komen van Google Fonts. Daarvoor is internet nodig.

## Bestanden

| Bestand | Inhoud |
|---|---|
| `index.html` | De hele app: opmaak, schermen en logica |
| `manifest.webmanifest` | Naam en icoon voor het beginscherm |
| `icon-192.png`, `icon-512.png` | App-icoon |
| `.nojekyll` | Laat GitHub Pages de bestanden ongewijzigd tonen |

## Let op

Het schema volgt algemene trainingsprincipes en is geen persoonlijk of medisch advies. Overleg bij klachten met je huisarts of een sportarts. Controleer tijdslimieten en parcours in de atletengids van je race.
