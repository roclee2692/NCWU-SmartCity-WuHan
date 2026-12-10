# NCWU SmartCity Wuhan

[简体中文](README.md) · [English](README_EN.md) · **Deutsch**

Dies ist die öffentliche Portfolio-Version eines WebGIS-Prototyps aus einem Teamprojekt für Wuhan, kein Live-Monitoring der Stadt. Das Dashboard nutzt **Vue 3, Vite, Leaflet und OpenStreetMap**. Mitgelieferte GeoJSON-Dateien liefern Straßen, Brücken, Ereignispunkte und Kennzahlen zu Beispiel-Flugrouten. Ein Mapbox-Token ist nicht erforderlich.

## Schnellstart

Starte für die Entwicklung `npm run dev` oder nutze die folgenden Befehle für die Vorschau des Produktions-Builds. Öffne die lokale Adresse aus dem Terminal. Das Dashboard braucht keine Mock-API; nur für die Online-Grundkarte ist eine Internetverbindung nötig.

```bash
npm ci --include=dev
npm run build
npm run preview
```

## Prüfen, ob die Beispieldaten geladen wurden

- Erwartet werden **44 Ereignispunkte, 4 Brückenobjekte und 48 Beispiel-Flugrouteneinträge**. Straßen, Brücken und Ereignisse lassen sich als Kartenebenen ein- und ausblenden. Flugrouten werden gezählt, aber nicht als 48 Linien gezeichnet.
- Die Texte in den Brücken-Pop-ups dienen als Beispiele. Einige Beschreibungen sind doppelt und sollten nicht als Sachquelle zitiert werden.
- Die Kennzahl zum Auslandsbetrag zeigt **8920.1 $10k**. Sie summiert 48 Zielortwerte und rundet auf eine Nachkommastelle (Summe vor dem Runden: 8920,09). Berichtszeitraum, finanzielle Quelle und Bedeutung außerhalb der Demo sind nicht verifiziert. Das angezeigte Jahr stammt aus der Browseruhr; die Ereignisdatei enthält keine Zeitstempel.
- Wenn die Kennzahl `0.0 $10k` anzeigt, suche unter **Data notice** nach `Destinations failed to load`. Der Hinweis zur Darstellungsgrenze für Straßen bestätigt nicht, dass die Zielortdaten geladen wurden. Prüfe bei Bedarf die `fly_end`-Anfrage und ihre Antwort im Netzwerk-Tab des Browsers. Prüfe Kartenkacheln und lokale Daten getrennt.

## Architektur und Technik

| Bereich | In der öffentlichen Version |
| --- | --- |
| Oberfläche und Kennzahlen | Vue 3 + Vite; [App.vue](src/App.vue) berechnet die Werte und zeigt sie an |
| Karte | Leaflet zeichnet lokales GeoJSON; OpenStreetMap liefert Online-Rasterkacheln |
| Daten | Das Dashboard lädt [fünf GeoJSON-Dateien](GIS_DATA/) zur Laufzeit, ohne JSON Server |
| Optionale Mock-API | [mock.js](mock.js) stellt Beispieldaten über JSON Server / Mock.js bereit; bei Bedarf `npm run mock` in einem zweiten Terminal starten (Port 8080) |
| Beibehaltene Dateien | Element Plus, AntV und Turf stehen in den [Abhängigkeiten](package.json); außerdem sind [3D-Assets](src/assets/models/) enthalten. Das bedeutet nicht, dass das Dashboard diese Bibliotheken nutzt oder eine 3D-Szene anbietet. |

```mermaid
flowchart LR
  Dashboard["Dashboard"] --> Data["Lokales GeoJSON"]
  Dashboard --> Map["Leaflet-Ebenen"]
  Map --> Tiles["OSM-Online-Kacheln"]
  Mock["Optionale Mock-API"] -.-> Data
```

## Daten und Grundkarte

- Die Straßendatei ist **rund 12 MB groß (unkomprimiert)**. Der Browser lädt und liest die gesamte Datei separat; die Karte zeichnet nur die ersten **900** Objekte. Das ist eine Darstellungsgrenze, keine repräsentative Stichprobe. Der Zähler kann die Gesamtzahl anzeigen.
- Die Ereignisse sind mitgelieferte Beispiele mit Platzhalter-Kennungen. Ursprung der Koordinaten und Herkunft der Daten wurden nicht überprüft. Die Beispiele sind weder nachweislich anonymisierte Originaldaten noch eine Grundlage für Planungs-, Finanz- oder Betriebsentscheidungen.
- Lokale Schlüssel, Datenbank-Snapshots und die große Gebäudedatei sind ausgeschlossen. Siehe [.gitignore](.gitignore) und [Umgebungsbeispiel](.env.example). Für das gesamte Repository wurde keine Lizenzdatei gefunden. Öffentliche Sichtbarkeit erlaubt nicht automatisch die Weiterverbreitung aller Daten und Dateien.
- Die öffentliche Version nennt OpenStreetMap als Quelle. Die Verfügbarkeit der Kacheln ist nicht garantiert. Prüfe vor einer öffentlichen Bereitstellung die Standard-Kacheladresse, den sichtbaren Quellenhinweis und den HTTP-Referer anhand der [OSMF-Richtlinie zur Kachelnutzung](https://operations.osmfoundation.org/policies/tiles/). Diese Anleitung bestätigt nicht, dass die aktuelle Umsetzung alle Vorgaben erfüllt.

## Verzeichnisstruktur und Projektbeitrag

- [GIS_DATA/](GIS_DATA/): Beispieldateien für Dashboard und Mock-API.
- [src/App.vue](src/App.vue), [src/main.js](src/main.js), [src/styles.css](src/styles.css): Dashboard, Einstiegspunkt und Styles.
- [mock.js](mock.js), [vite.config.js](vite.config.js): optionale Mock-API und Build-Konfiguration.
- Der [Commit zur öffentlichen Version](https://github.com/roclee2692/NCWU-SmartCity-WuHan/commit/69e39e38668c9f6a8239b056bd0f4dff23079345) dokumentiert den Wechsel von Mapbox zu Leaflet/OSM und die Einbindung lokaler Daten. Der Prototyp entstammt einem Teamprojekt; der Commit belegt nicht die ursprüngliche Aufgabenteilung.

Eine produktive Version könnte zuerst die großen Straßendaten kacheln oder nach Bedarf laden und anschließend typisierte API-Verträge und eine echte Ereignisverarbeitung ergänzen. Diese Version dient als lokal lauffähige Portfolio-Demo.
