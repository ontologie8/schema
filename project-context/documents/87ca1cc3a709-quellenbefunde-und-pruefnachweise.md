<!-- Generated from rdf/knowledge.ttl; edit RDF, not this file. -->
# Quellenbefunde und Prüfnachweise

Stand: 18.10.2026 · Version 0.1.0 · Lizenz: CC-BY-4.0

## Auftrag und Modellgrenze

Der Auftrag ergänzt das Projekt nach Prüfung der Sammlung [claude-fuer-deutsches-recht](https://github.com/Klotzkette/claude-fuer-deutsches-recht) um explizite Quellenbefunde und getrennte Prüfnachweise. Übernommen wird die methodische Anregung, keine fremde Implementierung, kein Prompttext und keine Rechtsaussage. Insbesondere [Qualitätslabor](https://github.com/Klotzkette/claude-fuer-deutsches-recht/blob/main/quality/README.md) und [Quellenprofil](https://github.com/Klotzkette/claude-fuer-deutsches-recht/blob/main/quality/evals/fachanwalt-erbrecht.json) sind Inspiration, keine fachliche Autorität. Die Prüfung bezog sich auf ausgewählte Dateien des abrufbaren main-Stands vom 18.10.2026; ein Commit-SHA wurde nicht ermittelt. Es entsteht keine externe Laufzeitabhängigkeit.

Ein ergänzender versionierter Prüfvertrag führt Artefaktidentität, Quellenlektüre, auf Aussagen bezogene Belege und Prüfberichte zusammen. Er verändert weder Kernschema 0.1.0 noch bestehende Fachprofile oder veröffentlichte Paketstände. Produktive Dokumente, Rechtsfolgenberechnung, Modell-API-Aufrufe und notarielle Freigabe bleiben außerhalb dieser Lieferung. Alle lokalen Belege und Berichte sind ausdrücklich synthetisch.

## Alternativen und Entscheidung

Nur zusätzliche Markdown-Checklisten wären lesbar, aber ohne Referenz- und Versionsprüfung. Eine Erweiterung des Kernschemas würde alle bisherigen Anwendungen und Pakete berühren. Gewählt wird ein eigener Prüfvertrag 0.1.0 mit JSON Schema, semantischer Prüfung und strukturierter RDF-Projektion. Er verwendet dieselben Grundsätze für unbekannte Angaben und explizite Erfassungszeiten, ohne eine Rechtsentscheidung zu automatisieren.

## Datenvertrag

| Gegenstand | Inhalt und Grenze |
| --- | --- |
| Artefakt | Stabile ID, portabler lokaler Pfad und SHA-256 der unveränderten Bytes; Identität ist keine Bestätigung der Wahrheit. |
| Quelle | Eigene ID, Art und sprachgekennzeichnete Bezeichnung; optionaler externer Herkunftsverweis wird nicht automatisch abgerufen. |
| Quellenbefund | Quelle, konkretes Artefakt, Erfassungszeit, Lektüremethode, gelesener Umfang, gestützte Aussage, Übertragungsgrenze und Prüfstatus. Metadatenlektüre bestätigt keinen gelesenen Text. |
| Fallfrage | Eigene ID, Bezug zum vorhandenen synthetischen EA-Fall und sprachgekennzeichnete konkrete Behauptung. |
| Belegzuordnung | Verbindet eine Fallfrage mit einem Quellenbefund als stützend oder entgegenstehend; eine Korrektur ersetzt explizit eine frühere Zuordnung. |
| Prüfnachweis | Art, Status, Erfassungszeit, betroffene Artefakte und bei ausgeführten Prüfungen ein eigener Bericht als Artefakt. Struktur, Redaktion, Quellenprüfung, Verhalten, Ergebnis und Fachfreigabe bleiben getrennte Arten. |

Alle Objektarten besitzen geschlossene Felder. Sprachabhängige Werte verwenden Sammlungen expliziter Textwerte mit BCP-47-Sprachkennzeichen; die Referenzinhalte sind deutsch. Quellen- und Berichtsdateien werden unterhalb der Prüfablage gelesen. Pfadtraversierung, Links aus der Ablage heraus, falsche Hashes, doppelte IDs und unbekannte Referenzen sind Fehler.

## Zeit und Fortsetzung

Eine Abfrage verwendet einen expliziten Wissensstichtag. Sichtbar sind nur bis dahin erfasste Befunde und Zuordnungen. Ein späterer Befund wirkt nicht rückwirkend. Eine Korrektur verweist auf die ersetzte Zuordnung derselben Fallfrage, muss später erfasst sein und darf keine Verzweigung oder Zyklen erzeugen. Die ursprüngliche Zuordnung bleibt für frühere Abfragen erhalten. Eine reine Korrektur der Dokumentauswertung behauptet keine Rücknahme eines tatsächlichen Ereignisses.

Der Auswerter liefert ausschließlich die Beleglage der bezeichneten Behauptung: `unbekannt`, `gestuetzt`, `entgegenstehend` oder `widerspruechlich`. Nur Befunde mit geprüftem Textumfang tragen dazu bei. Eine nicht zugängliche oder nur anhand von Metadaten gelesene Quelle bleibt als offene Grenze sichtbar. Ein Quellenbefund ist ein protokollierter Prüfbericht, kein technisch bewiesener menschlicher Lesevorgang. Weder stützende Beleglage noch erfolgreiche technische Tests erzeugen eine rechtliche Wirksamkeitsentscheidung.

Prüfarten werden einzeln mit Status ausgewiesen; es gibt keinen übergreifenden automatischen Freigabeschalter. `vorbereitet` und `nicht_ausgefuehrt` sind keine bestandenen Läufe. Ein Berichtshash bindet den gemeldeten Lauf an seine Datei, beweist aber nicht, dass dessen Inhalt wahr ist. Auch ein gespeicherter fachlicher Prüfbericht ist nur ein Nachweisdatensatz, keine vom Validator erteilte Freigabe.

## Unabhängige Erwartungen

| Fall | Fortschreibung | Erwartung |
| --- | --- | --- |
| QP-A, Bezug EA-A | Gerichtseingangsbeleg wird später erfasst. | Vorher unbekannt, danach gestützt; Versand allein wird nicht zum Gerichtseingang. |
| QP-C, Bezug EA-C | Eine zunächst nicht zugängliche Kenntnisquelle wird als lesbarer synthetischer Beleg nachgereicht. | Die erste Fassung liefert keine positive Beleglage; erst der spätere gelesene Befund stützt die ausdrücklich bezeichnete Kenntnisbehauptung. Keine Fristberechnung. |
| QP-D, Bezug EA-D | Zwei Quellen widersprechen sich zum Vorliegen einer Handlung; eine dokumentierte Korrektur ersetzt die erste Zuordnung. | Zunächst gestützt, dann widersprüchlich, nach Korrektur entgegenstehend. Keine automatische Annahme oder Wirksamkeitsfolge. |

Erwartungen werden getrennt von den Eingaben gepflegt. Sie dienen technischen Regressionstests und sind keine verdeckten Bewertungsdaten für einen echten Modelllauf. Ein solcher würde tatsächliche Zugriffsisolation, aufgezeichnete Ausgaben und eigenständige Bewertung benötigen; diese Lieferung führt ihn nicht aus.

## Akzeptanz, Risiken und Prüfplan vor Umsetzung

AC-24: Quellenbefunde binden Quelle, exakte Artefaktfassung, Lektüreumfang, Aussage und Grenze; unbekannte Angaben erzeugen kein positives Prüfergebnis.

AC-25: Die sechs Prüfarten besitzen getrennte Status. Vorbereitung, Textreview, Quellenprüfung und beobachtete Modellausführung sind nicht austauschbar.

AC-26: Die drei Fortsetzungsfälle liefern vor/nach Belegeingang beziehungsweise Korrektur die unabhängig festgelegten Beleglagen; frühere Wissensstände bleiben rekonstruierbar.

AC-27: Identitäten, Sprachwerte, Referenzen, Zeitordnung und Korrekturen bleiben nach tatsächlicher Turtle-/JSON-LD-Serialisierung und Rückvalidierung erhalten.

AC-28: Geänderte Artefakte, unzulässige Pfade, falsche Referenzen, verzweigte Korrekturen, fehlende Ausführungsberichte und unerlaubte Status werden zurückgewiesen; bestehende Profile und Pakete bestehen weiterhin ihre Prüfungen.

Risiko: Ein Dateihash könnte als Wahrheitsbeweis, ein bestandener Strukturtest als fachliche Freigabe oder ein neuer Beleg als rückwirkend bekannt erscheinen. Begrenzte Ergebnisbegriffe, explizite Prüfarten, gebundene Berichte und historische Abfragen verhindern diese Gleichsetzungen im Vertrag. Gegen semantisch falsche oder erfundene Berichte hilft die Strukturprüfung allein nicht.

Plan: Erst diesen Vertrag und seine Alternativen reviewen, dann Schema und synthetische Belege anlegen; semantischen Validator und explizite RDF-Abbildung implementieren; unabhängige Erwartungen und negative Varianten testen; Befunde korrigieren und abschließend Projektstruktur, bestehende Verträge, vollständige Tests sowie RDF-Ansichten prüfen.

Designreview vor Code: Der ergänzende Vertrag hält den Bestand kompatibel und die sechs Prüfaussagen auseinander. Korrektur gegenüber einem einzigen Status: Es gibt kein `gesamt_bestanden` und keine aus technischen Ergebnissen abgeleitete Fachfreigabe. Korrektur gegenüber bloßen Links: Erfolgreiche Lektüre bindet eine lokale Artefaktfassung und ihren gelesenen Umfang. Korrektur gegenüber Überschreiben: Belegzuordnungen besitzen explizite erhaltene Korrekturketten. Der Auswerter benennt Beleglage statt rechtlicher Wahrheit.

## Benutzung und Ergebnis

Der JSON-Schema-Vertrag (historical local source: `../../../vertraege/pruefnachweise/0.1.0/vertrag.schema.json`), das Prüfprofil (historical local source: `../../../profile/pruefnachweise/0.1.0/profil.json`), die Eingaben (historical local source: `../../../beispiele/synthetisch/quellenbefunde/faelle.json`) und die unabhängigen Erwartungen (historical local source: `../../../beispiele/synthetisch/quellenbefunde/erwartungen.json`) bilden den ergänzenden Pilot. Er ist noch nicht Bestandteil der unveränderten Pakete 0.1.0 oder 0.1.1.

Aus dem Projektordner mit der geprüften Projektumgebung ausführen:

```powershell
.\.venv\Scripts\python.exe scripts/pruefe_pruefnachweise.py
.\.venv\Scripts\python.exe -m unittest discover -s tests -p test_pruefnachweise.py -v
```

Semantische Prüfung und historische Auswahl (historical local source: `../../../scripts/pruefnachweise.py`), Prüfeinstieg (historical local source: `../../../scripts/pruefe_pruefnachweise.py`) und RDF-Abbildung (historical local source: `../../../abbildungen/formate/pruefnachweise.py`) sind eigenständige lokale Werkzeuge. Es gibt keine Netzabfragen, Installationen oder Modellaufrufe. Die Artefakthashes werden bytegenau geprüft; frühere Fassungen müssen als eigene unveränderte Dateien erhalten bleiben. Das Werkzeug archiviert sie nicht automatisch.

Die Quelle nennt eine Fassung; optionale Herkunfts-URI und Rechtsraum bleiben von Sprachkennzeichen getrennt. Es wird weder Normgeltung noch Übergangsrecht berechnet. Prüfnachweise sind erhaltene Einzelberichte, kein System zur automatischen Aufhebung älterer Freigaben. Entgegenstehende Berichte bleiben gemeinsam sichtbar.

Umsetzungsreview: Die RDF-Abbildung verwendet Ressourcen, Referenz-IRIs und echte Sprachliterale; sie speichert kein JSON-Gesamtliteral. Fremde oder verwaiste Tripel und mehrfach belegte Einzelfelder werden zurückgewiesen. Quellenbefund und Prüfbericht sind gemeldete Nachweise, keine technisch bewiesene Lektüre oder Ausführung. Die mitgelieferte bestandene Strukturprüfung im Datensatz ist ausdrücklich ein synthetischer Bericht; die tatsächlichen lokalen Validatorläufe werden getrennt ausgeführt. Der P0-Fachpfad bleibt in Bearbeitung; produktive Rechtsregeln und tatsächliche Modelltests benötigen eigene Prüfaufträge.


## Lokaler Abschlussnachweis

Alle 112 Testmethoden bestanden, darunter 26 neue Tests für diesen Vertrag. Drei synthetische Fallfragen und acht unabhängige historische Abfragen behalten ihre erwarteten Ergebnisse nach Turtle- und JSON-LD-Serialisierung; die Projektion enthält 213 Tripel. Bestehender Pilot, Erbausschlagungsprofil und Paketstände 0.1.0/0.1.1 bestanden unverändert ihre Prüfungen.

Der tatsächliche Nachweisdatensatz (historical local source: `../../../nachweise/pruefnachweise-20261018/nachweis.json`) verwendet denselben Vertrag und bindet 69 Dateien einschließlich des Laufberichts (historical local source: `../../../nachweise/pruefnachweise-20261018/laufbericht.json`). Die Kategorie Struktur bezeichnet hier lokale Vertrags- und Regressionstests, keine Beobachtung eines juristischen Agenten. Redaktion bleibt mangels eigenständiger unabhängiger Bewertung offen; Quellenprüfung, Verhaltensprüfung, Ergebnisprüfung und Fachfreigabe bleiben nicht ausgeführt. Diese realen Prüfberichte sind getrennt von den ausdrücklich synthetischen Beispielberichten. Spätere Dateiänderungen machen die damalige Bindung für den aktuellen Stand ungültig, ohne den historischen Lauf umzuschreiben.

Reviewkorrektur: Das Prüfprofil muss auf den tatsächlich geprüften Datenbestand zeigen; ein bloß vorhandener anderer Pfad genügt nicht. Eine negative Probe vertauscht Eingaben und Erwartungen und wird zurückgewiesen. Die bestehenden Artefaktstände werden nicht nachträglich auf neue Inhalte umgebunden.

Nächster Schritt: Quellenbefunde und Belegzuordnungen für einen fachlich ausgewählten Pilotprozess inhaltlich unabhängig prüfen. Eine Aufnahme in einen neuen Modul-/Paketstand benötigt anschließend eine eigene Versionsentscheidung; die vorliegenden historischen Pakete bleiben unverändert.
