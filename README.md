
# Engine OS Playlist Generator

Automatisch playlists aanmaken in Engine OS op basis van je mappenstructuur — werkt volledig in je browser, geen installatie nodig.

## Wat doet het?

De app scant je Engine OS database en groepeert muziekbestanden op mapnaam. Alle tracks in mappen met dezelfde naam (bv. `breaks`) uit verschillende jaar-mappen (`HOUSE 2022`, `HOUSE 2023`...) worden samengevoegd in één playlist `breaks`.

**Voorbeeld:**
```
FAVI HOUSE\
  HOUSE 2022\ → breaks\ → track1.mp3, track2.mp3
  HOUSE 2023\ → breaks\ → track3.mp3
  HOUSE 2024\ → breaks\ → track4.mp3
```
Resultaat: playlist `breaks` met track1 t/m track4.

## Gebruik

### Stap 1 — Voorbereiding
1. Sluit Engine OS volledig af
2. Ga naar je externe schijf: `Engine Library / Database2 /`
3. Kopieer `m.db` naar een veilige plek als backup

### Stap 2 — Open de app
Dubbelklik op `engine_playlist_generator.html` — opent in je browser.

### Stap 3 — Upload de database
Klik op het uploadgebied en selecteer `m.db` van je externe schijf.  
De app laadt alle tracks en bouwt de mappenstructuur op.

### Stap 4 — Kies de bronmap
Blader naar de map die de jaar-mappen bevat (bv. `FAVI HOUSE`).  
Klik op **"2 niveaus diep"** — de app toont alle genre-mappen die hij gevonden heeft.

### Stap 5 — Stel opties in
- **Mapnaam in Engine OS:** de naam van de subfolder waarin alle playlists komen (bv. `Auto-gegenereerd`)
- **Dubbels verwijderen:** aan = zelfde artiest + titel komt maar één keer voor

### Stap 6 — Maak playlists aan
Selecteer de gewenste genre-mappen en klik **"Playlists aanmaken"**.

### Stap 7 — Download en terugzetten
Klik **"Download schijf m.db"** en zet het bestand terug op je schijf:  
`[schijf] / Engine Library / Database2 / m.db` — origineel overschrijven.

Verwijder ook `m.db-journal` als dat bestand aanwezig is.

### Stap 8 — Engine OS herstarten
Start Engine OS opnieuw en sluit de schijf aan — de playlists verschijnen automatisch.

---

## Nieuwe mappen later toevoegen

Wanneer je een nieuwe jaar-map toevoegt (bv. `HOUSE 2026`):

1. Importeer de nieuwe tracks eerst in Engine OS zoals gewoonlijk
2. Sluit Engine OS af
3. Open de app en upload de `m.db`
4. Kies dezelfde bronmap en instellingen als voorheen
5. Klik **"Playlists aanmaken"** — bestaande playlists worden **bijgewerkt** met de nieuwe tracks, nieuwe mapnamen krijgen een nieuwe playlist
6. Download en terugzetten zoals in stap 7-8

De app herkent zijn eigen playlists via een onzichtbaar label `[auto]` en raakt **handmatige playlists nooit aan**.

---

## Beveiliging

- ✅ Maak altijd eerst een **backup** van `m.db` voordat je de app gebruikt
- ✅ Handmatig aangemaakte playlists worden nooit gewijzigd of verwijderd
- ✅ De database verlaat je computer niet — alles gebeurt lokaal in je browser
- ✅ Als er iets misgaat: zet de backup terug

---

## Compatibiliteit

Getest met Engine OS / Engine DJ op een externe schijf (USB/HDD).  
Database schema versie 3.0.x.

---

## Technische details

De app leest en schrijft de SQLite database `m.db` direct in de browser via sql.js.  
Playlists worden aangemaakt in de `Playlist` tabel met een `[auto]` markering in de `comment` kolom.  
Track-koppelingen worden opgeslagen in `PlaylistEntity` met de correcte `originDatabaseUuid` per track en een achterwaartse `nextEntityId` linked list zoals Engine OS dat zelf doet.

