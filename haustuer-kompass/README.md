# Haustür-Kompass (MVP)

Geodaten-Tool für den Haustürwahlkampf zur Landtagswahl NRW am 25.04.2027:
Grünen-Potenzial und Briefwahl-Timing je Stimmbezirk auf einer Karte.

Eine einzige Datei (`index.html`), läuft offline im Browser. Keine Daten verlassen den Rechner.

## Was es kann

- Interaktive Karte (Leaflet): Zoom, Vollbild, Bezirk-Suche, Infokarte je Bezirk, umschaltbar zwischen Priorität, Grünen-Anteil, Briefwahl-Quote, Mobilisierungsreserve
- Stadtplan (OpenStreetMap) als Hintergrund, wenn die Datei lokal oder über GitHub Pages läuft. Im Claude-Viewer sind externe Kacheln gesperrt.
- Straßen-Layer (GeoJSON aus overpass-turbo.eu): Klick auf einen Bezirk liefert die Straßenliste als Laufzettel
- Priorität 0 bis 100 = gewichteter Perzentil-Rang aus
  - **Hochburg**: Grüne / gültige Stimmen (Urne)
  - **Reserve**: Nichtwähler:innen ohne Wahlschein × Grünen-Anteil
  - **Türdichte**: Wahlberechtigte je km²
- Zwei Wellen: Bezirke mit hohem Wahlschein-Anteil zuerst (6 bis 3 Wochen vor der Wahl), der Rest im Schlussspurt (letzte 2 Wochen)
- Aufwand: Türen und Team-Stunden für die Top 10
- Export als CSV (Download oder Zwischenablage)

## Eigene Daten

1. **Grenzen** als GeoJSON (WGS84 oder UTM/EPSG 25832). Shapefile vorher in mapshaper.org umwandeln.
2. **Ergebnisse** als CSV, votemanager-Export wird erkannt:
   `gebiet-nr`, `A` (Wahlberechtigte), `A2` (mit Wahlschein), `B` (Wähler:innen), `D`/`F` (gültige Erst-/Zweitstimmen), Spalte der Grünen.
3. Verknüpfung über die Bezirksnummer (führende Nullen egal).

## Bekannte Grenzen

- Briefwahlstimmen werden in Briefwahlbezirken gezählt. Der Grünen-Anteil je Stimmbezirk ist der Urnen-Anteil.
- 2027 wählen erstmals 16- und 17-Jährige. Die alten Ergebnisse kennen sie nicht.
- Stimmbezirke können für 2027 neu zugeschnitten werden. Vor dem Einsatz mit dem Wahlamt abgleichen.
- Straßenliste je Bezirk prüft, ob ein Straßenpunkt im Bezirk liegt. Lange Straßen tauchen in mehreren Bezirken auf, Hausnummernbereiche kennt sie nicht.
