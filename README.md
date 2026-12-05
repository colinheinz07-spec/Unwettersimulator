# Unwettersimulator – Storm Lab HD

**Fiktive Wetterwelt.** Sämtliche Wetterdaten, Modellläufe, Warnungen und Medienmeldungen sind synthetisch und keine realen oder amtlichen Informationen.

## Start
Statische Web-App ohne Build-Schritt. Repository auf einem statischen HTTPS-Webserver (z. B. Cloudflare Pages) bereitstellen; Ausgabeordner ist das Repository-Wurzelverzeichnis. Lokal etwa mit `python -m http.server 8000` starten und http://localhost:8000 öffnen. Die HTML-Datei nicht per file:// öffnen, da ES-Module HTTP benötigen. Internetzugriff wird für Leaflet und CARTO-Kartenkacheln benötigt. Bei Kartenstartfehler bleibt die Zeitsteuerung verwendbar.

## Funktionsumfang v0.1
- Interaktive Grundkarte, Europa/Deutschland/West, Zoom und Kartenpunktanalyse.
- Synthetisches Radar mit unregelmäßigen kleinen Niederschlagskernen und 40-Minuten-Zugbahnen.
- Zellwachstum, Energie-/Feuchtezufuhr, Hagel- und Böenpotenzial, vereinfachte Zellteilung, Cold Pools und Neubildung.
- Frei platzierbare Hochs, Tiefs, Fronten, Luftmassen, Jetstream und Kaltluftausflüsse.
- Zeitachse in 5-Minuten-Schritten, Wiedergabe, Rückspulen und alternative Verläufe durch Änderungen; maximal 289 gespeicherte Zeitschritte.
- Drei synthetische Modellvarianten mit 6 Stunden Horizont, automatisch stündlich oder manuell aktualisierbar. Keine Vorhersage aus dem gespeicherten zukünftigen Verlauf.
- Automatische regionale Warnstatuswechsel, redaktionelle Meldungen und abstrakter Aufmerksamkeitsindex der Bevölkerung. Keine externen Meldungen, keine echten Bevölkerungsdaten.

## Architektur
- `src/engine.js`: deterministische regelbasierte Wetterentwicklung, Prognosen und Reaktionen.
- `src/app.js`: Kartenrendering, Zeitachse, Editor, Modellzentrale und Medien.
- `index.html`, `style.css`: responsive Oberfläche.

## Grenzen und offene Arbeiten
Das Modell ist keine wissenschaftlich validierte Atmosphärensimulation. Die hochauflösende visuelle Kartendarstellung ist nicht mit physikalischer Gitterauflösung gleichzusetzen; kein echtes 1-km-Wettermodell. Synoptische Drucklinien sind schematisch; Zellen, Hagel, Böen und Wolkenhöhen sind Näherungen. Prognosevarianten teilen sich dieselbe Engine. Regionen sind vereinfachte kreisförmige Analysebereiche, keine administrativen Warnpolygone. Mehrtagesprognosen, zeitabhängige Tagesgänge, tatsächliche Topografie in der Wetterphysik, eigenständige Zyklogenese, vollständige Niederschlagsmikrophysik, realistische MCS/Bow-Echo-Dynamik und differenzierte gesellschaftliche Agentenmodelle fehlen. Kein Browser-/iPhone-Abnahmetest, keine Live-Bereitstellung erfolgt. Grundkarte © OpenStreetMap contributors © CARTO; Leaflet 1.9.4.
