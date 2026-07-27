# Thomas Roulette

Ein kleines Wahrscheinlichkeitsspiel im Browser. Sechs Kammern, eine Kugel,
kein erneutes Drehen — mit jedem leeren Zug steigt die Chance: 1/6, 1/5, 1/4 …
bis die letzte Kammer sicher trifft.

Reine Simulation, ohne Bezug zu einer realen Handlung.

## Auf dem Handy installieren

1. Den Link im Browser öffnen
2. **iPhone (Safari):** Teilen-Symbol → *Zum Home-Bildschirm*
   **Android (Chrome):** Menü ⋮ → *App installieren* / *Zum Startbildschirm hinzufügen*
3. Das Icon liegt danach neben den normalen Apps und startet im Vollbild

Nach dem ersten Öffnen läuft das Spiel dank Service Worker auch **ohne Internet**.

## Aufbau

| Datei | Zweck |
|---|---|
| `index.html` | Komplettes Spiel — Markup, Styles und Logik in einer Datei |
| `manifest.json` | Damit Android es als richtige App installiert |
| `sw.js` | Service Worker für den Offline-Betrieb |
| `fonts/` | Oswald + JetBrains Mono, lokal eingebettet (siehe `fonts/LICENSE.md`) |
| `icon-*.png`, `apple-touch-icon.png` | Icons für Home-Screen und Installation |

Keine externen Requests, kein Tracking, keine Abhängigkeiten. Alle Pfade sind
relativ, das Projekt läuft deshalb auch in einem Unterordner.

## Spiellogik

Beim Laden wird eine Kammer per `crypto.getRandomValues` als geladen bestimmt.
Die Trommel wird danach **nicht** neu gedreht — jeder Zug rückt eine Kammer
weiter. Die angezeigte Chance ist die bedingte Wahrscheinlichkeit
`1 / verbleibende Kammern`, die Trefferwahrscheinlichkeit pro Runde ist über das
ganze Spiel gesehen aber gleichverteilt.

Der Rekord (`Rekord` = meiste überlebte Runden) liegt in `localStorage` und
bleibt auf dem Gerät erhalten.

## Lokal ausprobieren

Für Service Worker und Manifest braucht es `http://`, `file://` reicht nicht:

```bash
python -m http.server 8000
```

Dann `http://localhost:8000` öffnen.

## Änderungen veröffentlichen

Push auf `main` genügt — GitHub Pages baut automatisch neu. Wenn sich Dateien
ändern, in `sw.js` die `CACHE_VERSION` hochzählen, sonst zeigen installierte
Geräte weiter die alte Version aus dem Cache.
