# Unwettersimulator – Storm Lab HD

**Fiktive Wetterwelt.** Sämtliche Wetterdaten, Modellläufe, Warnungen und Medienmeldungen sind synthetisch und keine realen oder amtlichen Informationen.

## Start
In SPCK das Repository `https://github.com/colinheinz07-spec/Unwettersimulator.git` klonen, `index.html` öffnen und Preview/Run starten. Kein Build, keine Serverprozesse oder Cloudflare nötig. Die Karte ist vollständig lokal eingebettet: statisches SVG beim Start und interaktive Canvas-Karte mit vereinfachten Natural-Earth-Ländergrenzen. Keine externen Kartenserver erforderlich. Alternativ lokal über `python -m http.server 8000` aufrufen. GitHub Pages ist optional und nicht eingerichtet.

## Funktionsumfang v0.3
- Interaktive Grundkarte, Europa/Deutschland/West, Zoom und Kartenpunktanalyse.
- Synthetisches Radar mit unregelmäßigen kleinen Niederschlagskernen und 40-Minuten-Zugbahnen.
- Zellwachstum, Energie-/Feuchtezufuhr, Hagel- und Böenpotenzial, vereinfachte Zellteilung, Cold Pools und Neubildung.
- Frei platzierbare Hochs, Tiefs, Fronten, Luftmassen, Jetstream und Kaltluftausflüsse.
- Zeitachse in 5-Minuten-Schritten, Wiedergabe, Rückspulen und alternative Verläufe durch Änderungen; maximal 289 gespeicherte Zeitschritte.
- Drei synthetische Modellvarianten mit 6 Stunden Horizont, automatisch stündlich oder manuell aktualisierbar. Keine Vorhersage aus dem gespeicherten zukünftigen Verlauf.
- Automatische regionale Warnstatuswechsel, redaktionelle Meldungen und abstrakter Aufmerksamkeitsindex der Bevölkerung. Keine externen Meldungen, keine echten Bevölkerungsdaten.

- Startuhrzeit, Extremwetter-Preset, +15 Minuten und +6 Stunden.
- Lokales Speichern/Laden des aktuellen Simulationsstands (nicht der gesamten Zeitachse).
- Archiv der letzten zwölf Modellläufe mit regionalen Spitzenwerten für Hagel, Böen und Regen.
- Filter für Nachrichten und zusätzliche fiktive Veranstalter-/Bevölkerungsschutzreaktionen.

- Tagesgang, CIN, Temperatur 500 hPa, lokale Frontenpassage, Zellorganisation und begrenzte Cold-Pool-Überlagerungen.
- Ausführliche fiktive Wetterberichte mit Prognosebandbreiten, Radarentwicklung und klar getrennten Beobachtungs- und Prognoseinformationen.

## Architektur
- `src/engine.js`: deterministische regelbasierte Wetterentwicklung, Prognosen und Reaktionen.
- `src/app.js`: Kartenrendering, Zeitachse, Editor, Modellzentrale und Medien.
- `index.html`, `style.css`: responsive Oberfläche.

## Grenzen und offene Arbeiten
Das Modell ist keine wissenschaftlich validierte Atmosphärensimulation. Die hochauflösende visuelle Kartendarstellung ist nicht mit physikalischer Gitterauflösung gleichzusetzen; kein echtes 1-km-Wettermodell. Synoptische Drucklinien sind schematisch; Zellen, Hagel, Böen und Wolkenhöhen sind Näherungen. Prognosevarianten teilen sich dieselbe Engine. Regionen sind vereinfachte kreisförmige Analysebereiche, keine administrativen Warnpolygone. Mehrtagesprognosen, zeitabhängige Tagesgänge, tatsächliche Topografie in der Wetterphysik, eigenständige Zyklogenese, vollständige Niederschlagsmikrophysik, realistische MCS/Bow-Echo-Dynamik und differenzierte gesellschaftliche Agentenmodelle fehlen. Kein Browser-/iPhone-Abnahmetest, keine Live-Bereitstellung erfolgt. Grundkarte: vereinfachte Natural-Earth-Daten (Public Domain). Keine detaillierten Kreis- oder Straßengrenzen.
