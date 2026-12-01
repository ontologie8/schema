# Einzelne RDF-Projektregeln

Stand: 18.10.2026. Lizenz: CC-BY-4.0. Diese Werkzeugdokumentation beschreibt die Strukturmigration; aktive Regeltexte bleiben ausschließlich in `knowledge.ttl`.

## Auftrag, Umfang und Alternativen

Auf ausdrücklichen Auftrag werden die bisherigen acht abschnittsweisen Regelressourcen durch einzeln benannte Vorgaben ersetzt. Titel und Abschnittsüberschriften sind Darstellung, keine Regeln. Die erzeugte `AGENTS.md` bleibt bytegleich. Fachmodell, Pakete, fachliche AC-01 bis AC-23 und Roadmap-Status ändern sich nicht.

Alternative A: Nur die acht Abschnitts-IDs umbenennen. Das verbessert Namen, lässt aber unabhängig geltende Vorgaben zusammengebunden. Alternative B: Jede Vorgabe einzeln referenzieren und die Darstellung im Dokumenttemplate belassen. Gewählt: B. Eine zusätzliche Auslagerung in Skills oder eine automatische Regelauswahl gehört nicht zum Auftrag.

Zusammengehörende Bedingungen, Schutzgrenzen und zugehörige Nachweislinks bleiben am jeweiligen Regeltext. Texte werden weder umformuliert noch als neue fachliche Freigaben ausgegeben. Die Aufteilung erfolgt an Satz- bzw. Listenpunktgrenzen. Sprechende deutsche IDs benennen den Inhalt; eine Reihenfolge ist keine Identität.

## Prüfziele und Risiken

| ID | Prüfziel |
| --- | --- |
| RS-01 | Jede aktive Regel hat eine eindeutige sprechende ID und enthält weder Überschrift noch mehrere Absätze oder Listenpunkte. |
| RS-02 | Jede Regel wird genau einmal im AGENTS-Template und im lokalen Workflow-Skill referenziert; unbekannte und verwaiste Verweise werden abgelehnt. |
| RS-03 | Historische Migrationsentscheidungen bleiben erhalten. Jede neue Regel besitzt eine eigene Strukturentscheidung mit passender Regel-ID und Verweis auf ihre ursprüngliche Abschnittsentscheidung. |
| RS-04 | Die erzeugte AGENTS.md ist bytegleich zum Stand vor der Aufteilung; ein unveränderter SHA-256 und eine Zuordnung alter Abschnitte zu neuen IDs belegen die Migration. |
| RS-05 | SHACL, zusätzliche Strukturprüfung, Projektvalidator und abschließende Vorschau bestehen. Fehlerproben prüfen doppelte IDs, unbekannte Platzhalter, verwaiste Regeln und falsche Entscheidungsbezüge. |

Risiken: Verlorene Leerzeichen könnten Ausgaben verändern; wiederverwendete Altentscheidungen könnten eine neue Freigabe vortäuschen; nicht aktualisierte Skill-/Template-Verweise könnten Regeln auslassen. Die Migration erhält Textsegmente einschließlich ihrer Trennzeichen im Template. Neue Entscheidungen dokumentieren ausschließlich die vom Nutzer beauftragte Strukturaufteilung; ihr Herkunftsverweis ist keine zusätzliche fachliche Genehmigung.

## Plan und Designreview vor Umsetzung

1. Bestehenden AGENTS-Hash sichern und Regeltexte sowie alle eingehenden Verweise erfassen.
2. Überschriften ins Template verschieben; Einzelregeln, sprechende IDs und Herkunftsbezüge erzeugen. Historische Entscheidungen unverändert erhalten.
3. Einen projektspezifischen Strukturvalidator mit positiven und gezielt beschädigten Eingaben ergänzen; die zentrale Engine und ihre Prüfsummen unverändert lassen.
4. Inhalt und Verweise reviewen, RDF validieren und Vorschau prüfen. Nur erwartete Dokumentänderungen übernehmen und danach erneut lokal prüfen.

Designreview: Alternative B erfüllt die gezielte Referenzierbarkeit ohne Änderung des geltenden Regeltexts. Korrektur gegenüber einer bloßen Neunummerierung: Titel werden keine Regeln, neue Entscheidungen übernehmen keine alte Genehmigung als neue, und bytegleiche Ausgabe wird explizit geprüft. Die Prüfung der Inhalte bleibt menschliche Arbeit; der Validator behauptet keine automatische semantische Bewertung.

## Prüfumfang

Die Datei `regelaufteilung-20261018.json` enthält ausschließlich historische IDs, Zuordnungen und Hashes, keine zweite gepflegte Textfassung. Die bestehende Engine prüft SHACL und erzeugte Ansichten. `scripts/pruefe_regelstruktur.py` prüft die zusätzlichen Beziehungsinvarianten. Der historische AGENTS-Hash ist ein einmaliger Migrationsnachweis und keine Sperre gegen spätere ausdrücklich beauftragte Regeländerungen.

## Umsetzungsreview und Korrektur

Umgesetzt: 44 Regeln mit sprechenden IDs, 44 dazu passende Strukturentscheidungen und erhaltene acht historische Abschnittsentscheidungen. Das AGENTS-Template und der lokale Workflow referenzieren jede aktive Regel genau einmal. Der Titel des früheren Abschnitts 1 bleibt reine Darstellung. Aufeinander bezogene Sätze mit Nachweislinks bleiben gemeinsam; die Prüfung behauptet keine automatische semantische Atomarität.

Reviewkorrektur: Beim lokalen Schreiben zunächst entstandene CRLF-Abweichungen wurden vor der Übernahme auf LF normalisiert. Die Vorschau bestätigt anschließend ausschließlich die beauftragte Board-Ergänzung; AGENTS und die übrigen zehn Ansichten bleiben bytegleich. Die zentrale Engine samt Prüfsummen wurde nicht geändert. Der Projektstarter verwendet die zusätzliche Beziehungsprüfung vor `validate`, `preview` und `apply`.

Prüfergebnis: Alle 86 vorhandenen und ergänzten Tests bestanden, darunter acht Strukturtests mit sieben gezielten Fehlerproben. Der SHA-256 der unveränderten AGENTS-Ausgabe lautet `0ec8d747cb49592da34ae703f3784f44d1f916761372040febce554656a40f80`. Der Desktop-Editor wurde nicht gestartet; eine visuelle Prüfung ist damit nicht belegt.
