# Vergessene Worte & Dialekte

Interaktive Web-App (PWA) zum Entdecken und Lernen von **1.000 kuratierten Begriffen** – von historischen deutschen Wörtern des 17.–20. Jahrhunderts über **schwäbische, badische, alemannische und schweizerdeutsche Dialekte** bis hin zu **jiddischen & rotwelschen Lehnwörtern** und **französischen Lehnwörtern (Gallizismen)** wie *Canapé*, *Portemonnaie* oder *Visavis*.

- **Live-Demo (GitHub Pages):** https://ulisbots.github.io/DialektLernen/
- **Repository:** https://github.com/UlisBots/DialektLernen

---

## Funktionen

- **Quiz (Multiple Choice):** Zufällige Fragen mit 4 Antwortmöglichkeiten, Live-Statistik (Serie, Trefferquote), Herkunfts- und Beispielanzeige sowie dezentes haptisches Feedback auf Mobilgeräten.
- **Karteikarten (3D-Flip + Spaced Repetition):** 5-Box-System mit Intervallen (10 Min. bis 21 Tage), Filter für fällige Karten, Tastatursteuerung (`Leertaste`) auf Desktop sowie **Touch-Swipe** (links = *Nochmal*, rechts = *Konnte ich*) auf dem Smartphone.
- **Glossar:** Live-Suche über Wort, Bedeutung, Herkunft, Beispiel, Kategorie und Region (mit 120 ms Debounce), Statusfilter (*Alle / Nur gelernte / Noch offen*), schrittweises Nachladen (Pagination: 40 Einträge pro Seite) und *„Nach oben“*-Button.
- **Eigene Wörter:** Lokale Erfassung eigener Begriffe inkl. Kategorie, Herkunft und Beispielsatz – sofort verfügbar in Quiz, Karteikarten und Glossar.
- **Filter & Region-Subfilter:** Hauptkategorien oben plus kontextabhängige Region-Subfilter (mit Live-Zählern) für den Südwesten.
- **Tageswort & Statistik:** Täglich wechselndes *Wort des Tages* (auf Smartphones standardmäßig einklappbar) und Fortschrittsbalken.
- **Light / Dark Mode:** Manuell umschaltbar mit automatischer Anpassung der Browser-Statusleiste (`theme-color`).
- **Smartphone-App (PWA) & Offline-Modus:** Installierbar über *„Zum Home-Bildschirm hinzufügen“* (iOS & Android) mit Offline-Cache via Service Worker.

---

## Wortschatz (1.000 Begriffe)

Die gesamte kuratierte Wortdatenbank liegt in [`words.json`](words.json) (1.000 eindeutige Einträge, bestehende IDs bleiben für den Lernstand erhalten).

| Hauptkategorie | Region / Subfilter | Anzahl |
| :--- | :--- | ---: |
| **Süddeutsch / Alemannisch / Schwäbisch** *(714)* | Schwäbisch | 205 |
| | Alemannisch | 175 |
| | Badisch | 170 |
| | Schweizerisch | 150 |
| | Sonstiges Süddeutsch | 14 |
| **Jiddisch & Rotwelsch** | Jiddisch | 110 |
| **Französisch im Deutschen** *(Gallizismen)* | Französisch | 93 |
| **17./18. Jh.** | – | 22 |
| **19. Jh. / Biedermeier / Kaiserzeit** | – | 21 |
| **Frühes 20. Jh. / Zwischenkriegszeit** | – | 18 |
| **Mittel- & Norddeutsch** | – | 22 |
| **Gesamt** | | **1.000** |

---

## Architektur

Die Anwendung folgt bewusst einem **Zero-Dependency-Ansatz**: kein Framework, kein Build-Step, kein Backend, kein Tracking. Alle Dateien werden statisch über GitHub Pages ausgeliefert und laufen vollständig im Browser.

### Projektstruktur

```text
DialektLernen/
├── index.html      # UI, Responsive-CSS (Light/Dark) und komplette App-Logik (Vanilla JS)
├── words.json      # Ausgelagerte Wortdatenbank (1.000 Einträge)
├── sw.js           # Service Worker (Precache + Network-First für Offline-Betrieb)
├── manifest.json   # PWA-Manifest (Name, Start-URL, Standalone-Anzeige, Theme)
├── icon.svg        # Vektor-App-Icon (Favicon & Home-Screen-Icon)
└── README.md       # Projektdokumentation
```

### Zusammenspiel & Datenfluss

```mermaid
flowchart TD
    GHP["GitHub Pages (HTTPS)"] --> SW["Service Worker (sw.js)"]
    SW <--> CACHE["Cache Storage (dialekt-lernen-v3)"]
    SW --> APP["index.html (HTML / CSS / JS)"]
    SW --> DATA["words.json (1.000 Wörter)"]
    DATA -->|"fetch('./words.json')"| APP
    APP <-->|"Persistenz (client-seitig)"| LS["localStorage"]
    LS --- SR["vw_sr_progress_v1 (Spaced Repetition)"]
    LS --- ST["vw_stats_v1 (Serie & Trefferquote)"]
    LS --- CW["vw_custom_words_v1 (Eigene Wörter)"]
    LS --- TH["vw_theme_v1 (Light / Dark Mode)"]
```

### Datenmodell (`words.json`)

Jeder Eintrag ist ein JSON-Objekt mit einheitlichem Schema (`region` ist bei regionalen Dialekten und Jiddisch gesetzt):

```json
{
  "id": "w109",
  "word": "Breschdling",
  "meaning": "Erdbeere (meist die rote Gartenerdbeere)",
  "category": "Süddeutsch / Alemannisch / Schwäbisch",
  "region": "Schwäbisch",
  "type": "Alltag",
  "origin": "Schwäbisch – abgeleitet von „Brustling“/„Prestling“, ...",
  "example": "„Im Juni holen wir auf dem Markt frische Breschdling mit Rahm.“"
}
```

### Client-seitige Datenhaltung (`localStorage`)

Alle Benutzerdaten bleiben ausschließlich lokal auf dem jeweiligen Gerät:

| Key | Inhalt |
| :--- | :--- |
| `vw_sr_progress_v1` | Lernstand je Wort-ID (`box`: 0–5, `nextDue`: Timestamp, `learned`: Boolean) |
| `vw_stats_v1` | Quiz-Statistiken (`streak`, `correct`, `total`) |
| `vw_custom_words_v1` | Vom Nutzer angelegte eigene Begriffe |
| `vw_theme_v1` | Gewähltes Farbschema (`light` / `dark`) |

### Spaced-Repetition-Intervalle

| Box | Intervall bis zur nächsten Wiederholung |
| :---: | :--- |
| 1 | 10 Minuten |
| 2 | 1 Tag |
| 3 | 3 Tage *(gilt ab hier als „gelernt“)* |
| 4 | 7 Tage |
| 5 | 21 Tage |

### PWA- & Offline-Strategie (`sw.js`)

- **Precaching** beim Installieren: `./`, `./index.html`, `./words.json`, `./manifest.json`, `./icon.svg`.
- **Network-First** bei `GET`-Anfragen derselben Origin: online werden Änderungen sofort geladen und im Cache aktualisiert; offline liefert der Cache zuverlässig weiter.
- Bei größeren Updates wird `CACHE_NAME` in [`sw.js`](sw.js) hochgezählt (aktuell `dialekt-lernen-v3`), wodurch alte Caches beim Aktivieren automatisch entfernt werden.
- Alle Pfade sind relativ (`./`), damit die App unter dem GitHub-Pages-Unterpfad `/DialektLernen/` ebenso wie lokal funktioniert.

### Smartphone-UX

- **Daumenfreundliche Navigation:** unter `640px` als fixierte Bottom-Bar inkl. `env(safe-area-inset-bottom)`.
- **Platzsparendes Layout:** einklappbares *Wort des Tages*, einzeiliger Statistik-Streifen und horizontal scrollbare Filter-Chips (`scroll-snap`).
- **Touch-Feinschliff:** dynamische Kartenhöhe via CSS Grid (`grid-area: 1 / 1`) ohne internes Scrollen, `font-size: 16px` auf Formularfeldern (verhindert iOS-Auto-Zoom), `min-height: 44px` Touch-Targets und `@media (hover: hover)` für Hover-Effekte.

---

## Lokal starten

Da `words.json` per `fetch()` geladen wird, blockieren Browser das direkte Öffnen über `file://`. Für den lokalen Test reicht ein einfacher HTTP-Server:

```bash
cd /Users/ulid/AI-Projects/DialektLernen
python3 -m http.server 8000
```

Danach im Browser öffnen: `http://localhost:8000`

---

## Wortschatz erweitern & veröffentlichen

- **Neue Begriffe in bestehenden Kategorien/Regionen:** Einfach in [`words.json`](words.json) mit fortlaufender `id` ergänzen – Wortanzahl, Live-Zähler, Quiz, Karteikarten und Glossar aktualisieren sich automatisch.
- **Offline-Cache auffrischen (optional):** `CACHE_NAME` in [`sw.js`](sw.js) hochzählen.
- **Neue Hauptkategorie oder Region-Chip:** Zusätzlich in `CATEGORIES` bzw. `REGION_FILTERS` in [`index.html`](index.html) eintragen.
- **Deployment:** Änderungen auf `main` pushen – GitHub Pages baut und veröffentlicht die App automatisch:

```bash
git add words.json index.html sw.js
git commit -m "Wortschatz aktualisiert"
git push
```
