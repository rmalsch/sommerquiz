# Sommerquiz – Leitfaden für die Arbeit im Repository

Gilt für das gesamte Repository einschließlich `kartenwerk/` und `google-apps-script/`.
Dies ist die bestehende Sommerquiz-Website für Gäste und Quizleitung. Die folgenden
Entscheidungen gelten bis zu einer ausdrücklichen Änderung durch den Nutzer.

## Arbeitsweise

- Auf Deutsch antworten. Zuerst `git status --short --branch` prüfen, dann die betroffene
  Seite, ihre Daten und die zugehörigen Skripte lesen. Manuelle Änderungen erhalten.
- Nur den Auftrag umsetzen. Texte und Bezeichnungen des Nutzers nur auf Wunsch ändern.
  Keine beiläufigen Designänderungen, großen Umbauten, Umbenennungen oder neuen
  Abhängigkeiten. Neue Prototypen bei Bedarf außerhalb der veröffentlichten Website halten.
- Neue Gästetexte freundlich, locker, leicht verspielt und auf Deutsch schreiben.
  Keine Entwicklerhinweise, Platzhalter oder übertriebene Missionssprache im Frontend.
- Zum Abschluss geänderte Dateien, Grund, tatsächlich ausgeführte Tests und nötige
  manuelle Schritte nennen. Bei Cache- oder Konfigurationsproblemen die Quelle erklären.
  Dauerhafte Änderungen an den hier beschriebenen Abläufen hier nachführen.

## Start und Veröffentlichung

- GitHub-Repository `rmalsch/sommerquiz`. Auf einem neuen Rechner den geklonten Ordner
  mit dieser Datei als Projekt öffnen. `README.md` gibt einen Überblick. Bei Abweichungen
  den aktuellen Code prüfen. Alte Prototypen und frühere Chatverläufe sind nicht nötig.
- Statisches HTML, CSS und klassisches JavaScript ohne Build-Schritt. Relative Pfade
  und exakte Groß-/Kleinschreibung für GitHub Pages beibehalten. UTF-8 verwenden.
- Lokal im Repository-Stamm z. B. `py -m http.server 8771 --bind 127.0.0.1` starten
  (alternativ `python3` statt `py`). Über `http://127.0.0.1:8771/` testen.
  Das Kartenwerk lädt GeoJSON per Fetch und benötigt dafür HTTP statt `file://`.
  Auch die lokale Vorschau nutzt standardmäßig das echte Google-Backend.
- `.github/workflows/static.yml` veröffentlicht bei Push auf `main` oder manuellem
  Start den Repository-Inhalt auf GitHub Pages. `CNAME` enthält `sommerquiz26.fun`.
  Nur auf Auftrag committen, pushen oder veröffentlichen. Keine privaten Daten,
  Zugangsdaten, Tabellenexporte oder Testantworten ins Repository aufnehmen.
- Die Seiten verwenden `noindex, nofollow`. Keine SEO-Beschreibungen ergänzen.
  Weder diese Angabe noch der Frontend-Zugang schützen vertrauliche Inhalte.

## Seiten und Textquellen

- `assets/data/site-config.js` definiert `window.SiteConfig`. Globale Texte hier einmal
  pflegen. `assets/js/app.js` befüllt beim Laden `.brand__title`, `.brand__subtitle`,
  `#intro-text`, die `data-event-*`-Felder, Navigation, Freischalthinweise und Footer
  (`socialHint`). `assets/js/navigation.js` ist nur ein Hinweis auf diese Zuständigkeit.
  Daten vor den verbrauchenden Skripten laden und bestehende DOM-Hooks erhalten.
- Öffentlich sind `index.html`, `raetsel.html` und das versteckte `kartenwerk/`.
  Die öffentliche Navigation zeigt nur Start. Nach Freischaltung ergänzt `app.js`
  die Einträge aus `protectedNav`. Die acht Unterseiten verwenden `data-protected="true"`
  am Body sowie `data-access-required` und `data-protected-content`. Den Hinweis für
  direkte Aufrufe ohne Freischaltung beibehalten.
- Startseite mit Intro, Countdown, Zusagezähler, Passwortfeld, Rätsellink und
  „Wann und wo?“. `eventDate` bestimmt Quizstart und Countdown (`assets/js/countdown.js`),
  `eventAdmissionDate` den Einlass, `eventLocation` den Ort. Zeitzonenoffset erhalten.
  Die Startseiten-H1 mit Jahr steht direkt in `index.html`, der Zählertext dort und
  in `rsvp.html`. Bei einem Jahreswechsel auch statische Texte und FAQ prüfen.
- `news.html`, `blog.html`, `gallery.html` und `faq.html` beziehen redaktionelle Inhalte
  aus `assets/data/<name>.js`, dargestellt durch `assets/js/render-<name>.js`.
  Überschriften, Formularbeschriftungen und einzelne Hinweise stehen zusätzlich im HTML.
  Redaktionelle Inhalte können HTML enthalten. Gästereingaben nur als Text ausgeben.
- News und Blog sind absteigend sortiert. Der Blog akzeptiert auch reine Jahreszahlen
  und hat links aufklappbare Beiträge. Die Chronik zeigt 2025 und 2023 als aufklappbare,
  scrollbare Bildfolgen. Reihenfolge, Bildunterschriften, vollständige Bildausschnitte,
  transparente Container, Lazy Loading und Kontakt-Hinweis zur Bildentfernung erhalten.
- `assets/css/main.css` enthält die Basis, danach folgt `assets/css/doomsday-theme.css`.
  Dunkelgrüne Metall-/Glasoptik mit Patina, dezente Partikel auf den Hauptseiten
  (`assets/js/doomsday-theme.js`), animiertes Hintergrundlogo nur im Countdown.
  Keine Tickgeräusche oder sonstige Tonkulisse. Mobile Bedienung und reduzierte Bewegung beachten.

## Zugang und Prüfung des Quizmasters

- Einfache Frontend-Hürde. Direkte Passworteingabe auf der Startseite bleibt möglich.
  Prüfung und Rätselauflösung verwenden beide `SiteConfig.accessPassword` ohne feste Länge.
  Keine Kopie des Passworts anlegen. Fehlversuche verwenden `wrongPasswordMessages`.
- `localStorage` speichert die Freischaltung unter `accessStorageKey` als Wahrheitswert
  in Textform. Ein Passwortwechsel hebt eine bestehende Freischaltung nicht auf.
  Zum Testen „Zugang zurücksetzen“ oder ein frisches Browserprofil verwenden.
- `accessNextSteps` liefert die kompakte Linkliste nach Freischaltung (Zusage, Mitbringen,
  Sommerquiz-Profil, danach Bonuspunkte-Hinweis). Die Rätselauflösung zeigt die längere
  Übersicht ohne Links zu geschützten Seiten. Die Freischaltung erfolgt auf der Startseite.
- `raetsel.html`, `assets/js/riddle-gate.js` und `assets/css/riddle-gate.css` gehören zusammen.
  Frei per Pfeil zwischen sechs Spielen wechseln, kein automatisches Weiterschalten.
  Erst nach allen sechs Erfolgen führt der rechte Pfeil bei Spiel 6 zur Auflösung.
  `ALLOW_FINAL_SCREEN_FOR_TESTING` im veröffentlichten Stand immer `false` lassen.
- Reihenfolge und Besonderheiten
  1. Memory mit neun Paaren und 16 Zügen. Kleine Motive aus `assets/images/sq2025/memory/`
     vorladen. Beim ersten Aufbau kein Aufleuchten, beim Neumischen nur verdeckte Karten aufhellen.
  2. Mastermind mit sechs farbigen Pins.
  3. Zufällige Musterfolge mit drei Runden (4, 5, 6 Felder) und Rückmeldung bei Fehlern.
  4. Impuls mit drei Leisten, gemeinsamem Start-/Stoppknopf und leichterer dritter Stufe mobil.
  5. Deutsches Fünfbuchstaben-Worträtsel mit lokaler Wortprüfung in `assets/data/wordle-words.js`.
  6. Lösbares 4 × 4-Schiebepuzzle mit `assets/images/theme/logo-sq-web.jpg`.
- Unter `riddleProgressStorageKey` werden abgeschlossene Schritte und aktive Station
  gespeichert, keine laufenden Einzelpartien. „Nochmal spielen“ setzt den Rätselstand
  zurück. Browserdaten sind geräte- und ursprungsgebunden und reisen nicht mit Git mit.

## Formulare und Google Sheets

`assets/data/forms.js` definiert `window.FormConfig` mit der `/exec`-URL, `modes`,
`remoteFormTypes` und Meldungen (`messages.byKind`, `messages.errorByKind`).
`assets/js/forms.js` verarbeitet `data-form-kind`, Validierung, Normalisierung,
Sendesperre und Feedback. Alle sieben Formulare nutzen `remote`.

Bei Änderungen immer HTML-Feldnamen, Frontend, `google-apps-script/Code.gs`
(`normalizePayload_`, `writeRow_`, ggf. Lesefunktionen) und Tabellen abgleichen.
Die Blätter müssen existieren. Zeile 1 ist die Kopfzeile. `appendRow` schreibt nach
Position, unabhängig vom Spaltentitel. **Zeitstempel immer in Spalte A**, auch beim Profil.

| Seite | Formular | formType und Blatt | Spalten ab A in Schreibreihenfolge |
|---|---|---|---|
| `rsvp.html` | `rsvp` | `rsvp` | timestamp, names, person_count, comment |
| `bring.html` | `bring` | `bring` | timestamp, name, item, quantity |
| `games.html` | `games` | `games` | timestamp, name, contribution_type, description |
| `news.html` | `newsletter` | `newsletter` | timestamp, name, email |
| `teams.html` | `teams` | `team_profiles` | timestamp, name, danach die neun Werte unten |
| `faq.html` | `faq` | `faq_questions` | timestamp, name, question |
| `faq.html` | `pickup` | `pickup_requests` | timestamp, name, note |

- Zusage ohne Absage, Vielleicht oder Bearbeitung. Eine Person pro nichtleerer Zeile,
  Kommentar optional. Antworten anhängen, nie überschreiben. `getRsvpSummary_` zählt
  Personen, nicht Einsendungen. Bei Zeilen mit Namen gilt der manuell korrigierte
  `person_count` **auch bei 0**. Nur bei fehlendem oder ungültigem Wert Namen neu zählen.
- Mitbringen hat eine optionale Menge, keine Kategorien und eine sichtbare Liste.
  Themen & Spiele erfasst einen Beitrag pro Versand, einschließlich der Option „Sonstiges“.
  Newsletter nur unten in den News, zur manuellen Kontaktaufnahme.
- Sommerquiz-Profil statt Teamabstimmung. Name und neun Radiogruppen sind Pflicht.
  Werte nur `1, 2, 4, 5`, bewusst keine Mitte. Kein Teamnamenfeld, keine automatische
  Teambildung und keine öffentliche Auswertung. Spalten C bis K in dieser Reihenfolge
  - Wissen (C–E) `classic_knowledge`, `recognition`, `estimation_curiosity`
  - Logik (F–G) `patterns_puzzling`, `clue_combination`
  - Geschick (H–I) `fine_motor_skills`, `movement_coordination`
  - Teamarbeit (J–K) `explain_coordinate`, `motivate_perform`
- FAQ-Fragen intern sammeln und nur manuell veröffentlichen. Für die Mitfahrgelegenheit
  sind Name und Hinweis Pflicht. `render-faq.js` verschiebt das Formular zur Frage mit
  `pickupInterest`. Zugverbindungen stehen in `connections` in den FAQ-Daten.
- POST läuft über ein verstecktes Formular und iframe. Dessen Ladeereignis löst die
  Erfolgsmeldung aus, bestätigt aber keinen erfolgreichen Sheet-Eintrag. Tests mit
  Testdaten und separatem Testziel durchführen. Keine Probeeinträge im echten Sheet ohne Auftrag.
- Änderungen an `Code.gs` werden durch GitHub Pages **nicht** bei Google aktiv.
  Nach Abgleich mit der dortigen Version das gebundene Apps Script aktualisieren
  und die bestehende Web-App mit neuer Version bereitstellen. Bei geänderter
  `/exec`-URL auch `FormConfig.endpoint` anpassen. Lokalen und Live-Stand unterscheiden.

## Live-Daten und Fehlersuche

- `assets/js/live-data.js` ruft `doGet` mit `rsvpSummary` (Start und Zusage) oder
  `bringList` (Mitbringen) auf. Erst JSON per Fetch, dann JSONP als Ersatz.
  Aktualisierung beim Laden, alle 15 Sekunden und über `sq:access-granted` und
  `sq:form-submitted`. Ladeplatz, letzte brauchbare Werte und Ersatzmeldungen erhalten.
- Bei veralteten Werten zuerst die Live-Antwort mit der Tabelle vergleichen, danach
  Netzwerkfehler und lokale Caches `sq_rsvp_total_persons_v1` und `sq_bring_entries_v1`
  prüfen. Kein pauschales Löschen aller Browserdaten, sonst geht auch Rätselstand verloren.
- Bei unerwarteten Texten oder altem Verhalten auch JS-Überschreibungen und die
  unterschiedlichen `?v=`-Versionen der HTML-Seiten prüfen. Bei geänderten versionierten
  Skripten oder Styles die betroffenen Verweise konsistent aktualisieren.

## Schiffe versenken

- Eigenständiges Kartenwerkzeug im Unterordner `kartenwerk/`. Einstieg über den
  unauffälligen Kompass beim Ort auf der Startseite. Kein Menüpunkt. „Weitere Werkzeuge“
  ist standardmäßig eingeklappt und für jeden erreichbar, kein geschützter Adminbereich.
- `kartenwerk/index.html`, `kartenwerk/assets/styles.css` und `kartenwerk/assets/app.js`
  verwenden lokales D3 und Natural-Earth-GeoJSON. Keine Ortsnamen oder Ländergrenzen
  auf der Grundkarte. Keine automatische Trefferprüfung oder Punktevergabe.
- 01 Rastergröße und Zoom, 02 Kartenausschnitt. `GRIDS` und `MAPS` mit den Schaltflächen
  und der Regieübersicht im HTML abgleichen. Nur Deutschland, Europa, Asien und Nordamerika.
  Rasterstufen `grid=1/2/3` entsprechen 2 × 2, 6 × 6, 10 × 10. Buchstaben oben und
  Zahlen links, Feldcodes ohne Präfix von A1 bis B2, F6 bzw. J10.
- Kartenprojektion, Raster und Marker gemeinsam zoomen (80–500 %) und verschieben.
  Die Zuordnung eines Orts zu allen drei Feldern muss stabil bleiben. Änderungen an
  Projektion oder Zuschnitt können vorhandene Lösungsfolien ungültig machen.
- 03 Koordinaten und optionaler Name, 04 Regieübersicht, 05 Raster ein/aus und PNG.
  Gleiche SVG-Ansicht für Anzeige und PNG mit 3200 Pixeln an der langen Seite.
  `raster=off` blendet Linien und Achsen auch im Export aus, die Feldberechnung bleibt.
  Zielort und Marker werden nicht in der URL gespeichert. Keine vorbereitete Ortsliste.

## Prüfung je nach Änderung

- `git diff --check` und bei verfügbarem Node `node --check <geänderte.js>`.
  Es gibt keinen zentralen Build- oder Testbefehl. Unversionierte Dateien separat prüfen.
- Betroffene Seiten auf Desktop und Mobil testen. Auf iPhones, langsame Verbindungen,
  wiederholtes Öffnen der Navigation nach Seitenwechseln und Layoutsprünge achten.
- Bei Zugang oder Rätseln direkte Aufrufe, falsches und richtiges Passwort, Neuladen,
  Fortschritt und gesperrtes Finale prüfen. Bei Formularen Pflichtfelder, Doppelklick,
  Fehlerfall, Spaltenreihenfolge und ggf. manuell gesetzten Nullwert testen.
- Beim Kartenwerk unter `/kartenwerk/` Kartenwechsel, Raster, Zoom, Verschieben,
  Ortsmarkierung, Regiecodes und tatsächlich exportiertes PNG mit und ohne Raster prüfen.
