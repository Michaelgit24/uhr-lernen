# Uhr lernen (Vorschule) – PWA

## Start (lokal)
Moderne Browser blockieren Service Worker bei file://.
Nutze daher einen kleinen lokalen Webserver:

### Option A: Python (empfohlen)
1) Öffne ein Terminal im Ordner
2) `python -m http.server 8000`
3) Öffne im Browser: http://localhost:8000

### Option B: Node
`npx serve .`

## Installation auf dem Handy (als "App")
- Android (Chrome): Menü → "Zum Startbildschirm hinzufügen" / "App installieren"
- iOS (Safari): Teilen → "Zum Home-Bildschirm"

## Dateien
- index.html (App)
- manifest.json (PWA Metadaten)
- service-worker.js (Offline Cache)
- icons/ (App-Icons)
