<!-- Generated from rdf/knowledge.ttl; edit RDF, not this file. -->
# Projekt: Ontologie und Schemas

Stand: 2026-10-18. Eigenständiges Projekt in [ontologie8/schema](https://github.com/ontologie8/schema).

## Auftrag und Projektstatus

Das Projekt entwickelt einen gemeinsamen Modellkern mit Fachmodulen, Anwendungsfallprofilen und unabhängigen Speicherprofilen. Zeit, Herkunft, Bewertungen, Szenarien und mehrsprachige Textwerte sind gemeinsame Bausteine. Der [P0-Entwurf](../../docs/de/architektur/p0-weltmodell.md) führt diese Struktur zusammen; der [Pilot 0.1.0](../../docs/de/architektur/p0-pilot-benutzung.md) prüft den ersten ausführbaren Vertrag. Die [Personen-/Nachlassroadmap](../../roadmap/de/personen-nachlass-roadmap.md) bleibt ein Fachpfad einschließlich JSON Schema, RDF/Turtle, SHACL, SPARQL, NetworkX und optionaler Graphdatenbank.

Arbeitsmethode: Kanban, wöchentlicher Review, bedarfsbezogener Kurzsync; Maintainer funktion8 / ofunk. Dies plant keine Termine oder Erinnerungen. P0 ist in Bearbeitung; P1–P6 bleiben Backlog.

## Gemeinsamer SDLC mit editor8 und pc-setup (03.11.2026)

Auftrag: eine führende lokale Vertragsfassung und einen gemeinsamen Change-/Releasedatensatz schaffen. [SDLC 0.1.0](d077a150af80-gemeinsamer-sdlc.md) führt Owner, Phasen, ACs SDLC-01 bis SDLC-08, Abhängigkeiten, Freigaben und Sperrgründe. Führend sind `vertraege/sdlc/0.1.0/vertrag.ttl` und `register/integrationsrelease-2026-11-03.ttl`; Markdown/JSON sind erzeugte Ansichten.

Status: lokal vorbereitet und validiert; pc-setup-Komponentenreview liegt vor. Keine produktive SDLC-Gate-/Startankerbindung, keine Migration oder Cutover-Abnahme. Aktuell geplant ist nur technischer HMAC-Cutover mit Bestandsschutz; Regelpin, Assetzuordnung, vollständiger Artefaktkandidat, große Last/Recovery und konkrete Umschaltfreigabe bleiben offen. Nächster begrenzter Change: ausführbare Manifestprüfung und Projekt-/Regeldienst-Einstiegsbindung vor weiteren produktiven Integrationsänderungen. Die fachlichen P0–P6-Phasen behalten ihren Stand.

## Quellanbindungen und Editor-Setup vom 03.11.2026

Auftrag: Bronze um dauerhaft editierbare Quellanbindungen, native Graph- und Dokumentverarbeitung, versionierte Analyseprofile, Modellwahl, nachvollziehbare Läufe und ausdrücklichen Ergebnisvergleich erweitern. Modell-Endpunkte werden in einem eigenen Editor-Setup außerhalb von Bronze gepflegt. [Design und EA-01 bis EA-14](5c53d659af0b-quellanbindungen-und-analyse.md) führen Alternativen, Risiken, Plan und internen Review. Der zusätzliche neutrale RDF-/SHACL-Vertrag liegt unter `vertraege/eingangsverwaltung/1.0.0`; bestehende veröffentlichte Verträge bleiben unverändert.

Status: lokal implementiert und intern reviewt. Datei-/HTTP-/App-Eingänge, Dateibeobachtung, RDF-/JSON-Abbildung, digitale PDF, Windows-OCR, kompatible Text-/Bildmodellanalyse, getrenntes geschütztes Editor-Setup und ausdrückliche Dreiwegeübernahme sind geprüft. 150 Pythonprüfungen, 39 Workbench-Browserprüfungen, vier Rollenprüfungen und die Handbuch-/Trainingsprüfung bestehen. Tatsächliche aktivierte Regeln und Arbeitsentwurf sind fest angebunden und technisch geprüft; die separate Prüfquelle bleibt wegen 32 Lesbarkeitsbefunden blockiert. Sicherung, Wiederherstellung, RDF-Wiederimport mit genauer Prüfgrundlage und Darstellung in Edge sind nachgewiesen. Quellen und aktivierte Regeln wurden nicht verändert. Produktive Anbieterberechtigung oder fachliche Freigabe wird durch einen lokalen HTTP-Prüfdienst nicht behauptet. Die Design-Spec führt EA-01 bis EA-14 und die Betriebsgrenzen. P0–P6 behalten ihren bisherigen Fachstatus.

## Graph-Lebenszyklus und Bronze-Arbeitsräume vom 02.11.2026

Auftrag: Der Graph selbst führt seinen Lebenszyklus. Bronze sammelt Originalquellen, Vollständigkeitsbefunde, Nachforderungen und dokumentierte Handarbeit. Silber und Gold binden ausdrücklich gewählte Vorfassungen. [Design und LZ-01 bis LZ-11](0c32c4bfd05c-lebenszyklus-arbeitsraeume.md) führen Alternativen, Risiken, Plan und internen Designreview. Der neutrale RDF-Vertrag liegt in `vertraege/lebenszyklus/1.0.0`; Speicherung, Benutzeroberfläche und Rechte werden im Editor umgesetzt. Bestehende veröffentlichte Fachverträge bleiben unverändert.

Status: RDF-Vokabular und SHACL-Profil sowie atomare Revisions-/Auditführung, Originalquellenarchiv, Befunde, technische Prüfung, getrennte Fachfreigabe, unabhängige Stufen und ausdrücklicher Dreiwegeabgleich lokal implementiert. 134 Editor-Python-Tests und 40 Browserprüfungen einschließlich Training und Rollen bestehen; der getrennte pc-setup-Bronze-Bestand ist in Edge geprüft und gesichert. Vollständige Wiederherstellung sowie RDF-Wiederimport erhalten den Inhalt und die beiden Originalquellen. Abschließender interner Review und Nachweise stehen in der Design-Spec. Technische Prüfung bestätigt keine fachliche Richtigkeit und keine natürliche Person. P0–P6 behalten ihren bisherigen Fachstatus.

## Quellengebundene Ereignisszenarien vom 31.10.2026

Auftrag: SM-01/02/03 des von NaC zentral koordinierten lokalen MVP ausführen. Die [Spec](d4846abf4202-ereignisszenarien.md) hält Scope, Alternativen, ES-01 bis ES-07, Risiko, Plan und Designreview vor Implementierung fest. Bestehende Lebenswelt-IDs/Aussagen werden unverändert eingebunden; Dokumentrevision, Quellenbefund, Fundstelle und historische menschliche Bestätigung bleiben getrennt. Isolierte Ereignisszenarien erhalten benannte Baselines, explizite Lebenswelt-Annahmen, Tages-/Jahres-/unbekannte Zeiten und partielle Ordnung. Zyklen, unmögliche Abhängigkeiten und Fremdbezüge werden abgelehnt. Ergebnisse binden beide Stichtage, Eingaben und genaue Vertrags-/Auswerterversionen. Keine Erbquoten, automatischen Rechts-, Eigentums- oder Bewertungsfolgen.

Status: neutraler Vertrag 0.1.0, reine Standardbibliotheks-API und synthetischer A/B-Referenzfall lokal implementiert; 52 neue Testmethoden sowie 106 unveränderte P0-/Lebenswelt-/Quellenregressionen bestanden. Ein anfänglicher Gesamtlauf erreichte das 60-Sekunden-Kommandolimit ohne vorherigen Testfehler und belegt keinen vollständigen Gesamtdurchlauf. Die unabhängige Originalbytes-Prüfung fand eine Windows-Zeilenendenabweichung; der Referenzfall bindet die tatsächlichen unveränderten Originalbytes. Eine gesonderte Benutzer-/Fachfreigabe und neue Modul-/Paketaktivierung sind nicht enthalten. Nächster Schritt: NaC integriert die gebundene API und prüft den durchgängigen synthetischen Dokument-/Bestätigungs-/Szenariofluss; produktive Speicherung und Authentisierung bleiben bei NaC. P0–P6 behalten ihren bisherigen Status.

## Referenzprüfer und Lebenswelt vom 30.10.2026

Auftrag: Den Hessen-Piloten ausführen und um Bank-/IBAN-Prüfung, Organisations-/Adressquellen, Dokumentprüfung, Kommunen mit Historie, Familie/Lebenslauf, Vermögensnachweise, Genogramm/Beteiligungsgraph und Gerichts-/Berufsregister erweitern. [Referenzprüfer-Spec](d52fc657b13a-referenzpruefer-pilot.md), [Lebenswelt-/Dokument-Spec](ac6e3044076b-lebenswelt-und-dokumentpruefung.md), [Register-/Gerichts-Spec](87f12a5542bd-berufsregister-und-gerichte.md) und [Benutzung](674613048d69-referenzpruefer-benutzung.md) beschreiben Umfang, ACs, Risiken und interne Reviews. Status: lokaler Entwicklungsstand mit neun Bereichen ausführbar. 199 vollständige Offline-Tests einschließlich 44 neuer Pilotfälle, JSON/Turtle/JSON-LD-Rückwege, lokale Windows-OCR und Live-/HTTP-Prüfungen bestanden. 13.760 öffentliche Bankstammdatensätze und 421 hessische Gemeinden/Städte werden aus privaten Referenzständen gelesen; Echtdaten stehen nicht in synthetischen Schema-Beispielen. Familien-, Beteiligungs- und Vermögensansichten verwenden einen vollständig synthetischen, bitemporalen Vertrag. Rechtsregeln sind erweiterbare Quellen-/Entwurfsprofile; keine vollständige Rechtskodierung. beA/beN bleiben nicht angebunden. Pilot 0.1.0 ist mit 42 Dateien per Download/Hash in SaC8 geprüft. Die Unicode-/Anzeigekorrektur 0.1.1 läuft lokal; ihr separater 43-Dateien-Upload ist wegen fehlgeschlagener Microsoft-Anmeldung offen. Der bestätigte Umfang wird nicht erweitert. Der zunächst automatisch abgelehnte Benutzeradress-Test wurde nach ausdrücklicher Freigabe am 30.10.2026 ausgeführt und amtlich bestätigt. Umlaute und ß bleiben korrekt erhalten; der zusätzliche ALKIS-Katalog stimmt im Gemeinde-/Lageschlüssel überein. Die amtliche PLZ-Bestätigung und historische Gültigkeit bleiben offen; vier räumliche Flurstückskandidaten ergeben keine eindeutige Zuordnung. Oberfläche 0.1.2 trennt jetzt Vorschlags-PLZ, Vergleich mit der Eingabe und amtliche PLZ-Bestätigung; ein leeres PLZ-Feld wird bei Auswahl aus einem eindeutigen Vorschlagswert gefüllt. Vier zusätzliche Testmethoden (44 gezielte Pilottests) und sechs synthetische Browserfälle bestehen. Der freigegebene Adressfall bestätigt die Vorschlags-PLZ und ihre Gleichheit mit der Eingabe; eine amtliche PLZ-Bestätigung wird daraus nicht abgeleitet. Der lokal geprüfte Stand 0.1.2 ist noch nicht nach SharePoint übertragen. Detaillierte Adressbelege bleiben privat, im Schema steht nur der anonymisierte Prüfnachweis. Zusammengefasster Nachweis (historical local source: `../../nachweise/referenzpilot-20261030/pruefbericht.json`). Die anschließende tatsächliche Browserprüfung bedient 13 Hauptabläufe in allen neun Bereichen; reale JSON-/Turtle-Downloads sind inhaltsgleich. Eine Benutzerabnahme bleibt offen: Photon-Vorschlagsbeleg im Export fehlt, OCR blendet erkannte Zeilen aus und Eingabe-/Detailanzeigen brauchen Korrekturen. Ein gemeinsamer speicherbarer Fall ist noch nicht vorhanden. Priorisierte Browserbefunde (historical local source: `../../nachweise/referenzpilot-20261030/browserpruefung.json`) dokumentieren BP-01 bis BP-12. Korrektur 0.1.3: Der sichtbare Benutzer-Edge wurde am gleichen lokalen Einstieg geprüft. Vollständiger OCR-Text, Eingabe-/Auswahlführung, Ergebnis-Sichtbarkeit, lesbare Kandidatennamen und ehrliche Bereichsnamen sind umgesetzt. Der Gerichtslink ist nach Betreiberabgleich berichtigt; externe Zugangshürden bleiben sichtbar. 40 tatsächliche Browserfälle bestehen, neun Downloadpaare sind nach RDF-Rückweg vollständig inhaltsgleich. Funktionsmatrix und Nachprüfung (historical local source: `../../nachweise/referenzpilot-20261030/funktionspruefung-013.json`) halten nutzbare Teilfunktionen, begrenzte LEI-Suche, reine Beispielbereiche und Rechercheverweise getrennt. Oberfläche 0.1.3 läuft lokal und wurde nicht nach SharePoint übertragen. Allgemeine Firmensuche, eigene Familien-/Vermögenspflege, gemeinsame Fallakte und ursprüngliche Vorschlagsbelegbindung bleiben offen. Nächster Schritt: einen speicherbaren Arbeitsfall mit eigener Person/Organisation, übernommener Adresse und vollständig gebundenen Belegen spezifizieren und unabhängig abnehmen. P0 bis P6 behalten ihren bisherigen Status.

## SaC8-Ablagestruktur vom 30.10.2026

Auftrag: Zwei Bibliotheken fuer Modelle/Freigaben und zwei kleine Listen fuer Modulregister/aktive Staende im bestaetigten Projektmandanten einrichten. Spec mit Alternativen, Risiko, SA-01 bis SA-06, Plan und Designreview (historical local source: `architektur/sharepoint-ablagestruktur.md`). Der deklarative Strukturvertrag 0.1.0 und ein begrenztes Einrichtungswerkzeug erhalten neutrale Modulordner und Pflicht-/Indexdefinitionen. Status: eingerichtet und geprueft. Nach ausdruecklicher Scope-Freigabe wurden Modelle/Freigaben als Bibliotheken und Modulregister/AktiveStaende als Listen angelegt. 13 Spalten, sechs Indizes, zwei eindeutige Schluessel, zwoelf neutrale Ordner und zwei Hinweistexte sind serverseitig geprueft; beide Listen sind leer. 14 lokale Python-Schutztests sowie zwei gueltige und fuenf negative PowerShell-Prueffaelle bestanden. Die zweite vollstaendige Graph-SDK-Pruefung war technisch schreibgesperrt und erfolgreich. Abschlussnachweis (historical local source: `../../nachweise/sharepoint-struktur-20261030/pruefbericht.json`). Fruehere Azure-CLI-Fehler sind in der Spec abgegrenzt; keine produktiven Freigaben oder Aktivierungen. Keine produktiven Daten, aktiven Pakete oder Hintergrundlaeufe. Fachmodell- und Paketversionen sowie P0 bis P6 behalten ihren Status.

## SaC8 als Arbeitsraum vom 30.10.2026

Ergaenzender Auftrag: Vorhandene Modelle und oeffentliche Quellen in SaC8 verfuegbar machen; den gemeinsamen Kern im Standardkanal und Branchen als sichtbare Kanaele erschliessen. [Spec mit Umfang, Abnahme, Risiken und internem Designreview](b96d92c14611-sac8-arbeitsbereiche.md). Status: eingerichtet und technisch geprueft. Sieben Standardkanaele einschliesslich General, sieben Dateibereiche und acht Registerkarten sind serverseitig bestaetigt. Alle 72 Dateien mit 5.826.970 Bytes wurden nach Uebertragung erneut heruntergeladen und per SHA-256/Laenge geprueft. Paket 0.1.1 besitzt fuenf gepruefte Module, fuenf synthetische Profile und 29 Begriffe mit Modulzustaendigkeit; der neutrale Modellkern bleibt branchenunabhaengig. Modulregister enthaelt fuenf Entwuerfe; AktiveStaende bleibt leer. Quellen und Referenzdaten sind getrennte Bibliotheken; der BKG-Startimport mit Stand 01.01.2026 ist samt Lizenz und Herkunft vorhanden, vier weitere Quellen sind nur katalogisiert. Abschlussnachweis (historical local source: `../../nachweise/sac8-arbeitsraum-20261030/pruefbericht.json`). Keine produktive Aktivierung oder unabhaengige juristische Freigabe; Teams-Client-Darstellung nicht visuell geprueft. Naechster fachlicher Schritt: einen begrenzten Hessen-Piloten fuer Adresse, Verwaltungsbezug und moeglichen Flurstuecksbezug spezifizieren. P0 bis P6 behalten ihren bisherigen Status.

## Diskussionsnotiz zu Autofill und Referenzdaten vom 30.10.2026

Auftrag: Idee für eine spätere Diskussion erhalten und öffentliche Datensätze recherchieren. Die [Diskussionsnotiz](aaea6eec72c8-autofill-referenzdaten-und-adresshistorie-20261030.md) behandelt validierbare Vorschläge, Adresse/Gebäude/Flurstück/Verwaltungsbezug, Quellen- und Versionsbindung, Echtzeitabfragen sowie historische Änderungen. DN-01 bis DN-04 beschreiben die Dokumentationsziele; Scope, Risiko, Plan und Review stehen in der Notiz. Deutschland ist der erste Rahmen, Hessen ist vertieft recherchiert; die übrigen Länder bleiben zu inventarisieren. Status: Brainstorm und erste Quellenrecherche dokumentiert; gemeinsame Diskussion und Pilotentscheidung offen. Keine neue Implementierung oder Hintergrundprüfung; P0–P6 behalten ihren Status.

## Rechtsregelpilot: Designauftrag vom 19.10.2026

Auftrag: Den empfohlenen Law-as-Code-Piloten als prüfbare Design-Spec konkretisieren. Scope: Grundfristzweig nach § 1944 Abs. 1 und 3 BGB, Beleg-/Merkmalsübergang, historische Wissensstände und NaC-/Kanzleiübergabe. [Spec mit Alternativen, Risiken, AC-34 bis AC-38, Review und fünfzehn synthetischen Erwartungen](16aa74c60fc8-rechtsregelpilot-erbausschlagung.md). Kein neuer Auswerter, keine Fristende-/Wirksamkeitsberechnung, keine externe Produktintegration. Plan: Quellen prüfen, Spec und Erwartungen dokumentieren, intern reviewen, RDF-Ansichten erzeugen und lokal validieren. Status: Design dokumentiert und intern geprüft; unabhängige juristische Prüfung und Ausführung der neuen Erwartungsfälle offen. P0–P6 behalten ihren bisherigen Status.

## Zentraler Fallkatalog vom 18.10.2026

Auftrag: Vorhandene Fach- und Prüfprofile einmalig erfassen und für Spezialisten über Ressorts, Rollen und Aufgaben erschließen. Scope, Alternativen, Risiko, AC-29 bis AC-33 sowie Designreview und lokaler Prüfplan stehen in der [Spezifikation](752e275fc555-fallkatalog-und-navigation.md). Neue Fachverfahren und produktive Eignung werden nicht behauptet. Ergebnis: Sechs einmalig geführte Einträge (vier fachliche Referenzfälle, zwei Prüfprofile), sieben Teilfälle, je sechs Ressorts/Rollen/Aufgaben und 29 erzeugte Ansichten umgesetzt. Alle 138 Tests einschließlich 26 neuer Katalogtests sowie bestehende Piloten und beide Paketstände bestanden. Der aktuelle lokale Prüfbericht (historical local source: `../../nachweise/fallkatalog-20261018/pruefbericht.json`) bindet Katalogdaten und 71 Dateien; fachliche Freigabe bleibt nicht belegt. Status: lokal abgeschlossen.

## Quellenbefunde und Prüfnachweise vom 18.10.2026

Auftrag: Eigenständiger versionierter Prüfvertrag für Quellenbefunde, getrennte Prüfarten und drei synthetische Fortsetzungsfälle. Scope, Alternativen, Risiko, Designreview, AC-24 bis AC-28 und lokaler Prüfplan stehen in der [Spezifikation](87ca1cc3a709-quellenbefunde-und-pruefnachweise.md). Bestehende Kern-, Fach- und Paketverträge bleiben unverändert. Ergebnis: Drei Fallfragen, acht historische Abfragen, strukturierte Turtle-/JSON-LD-Rückwege und 26 neue Testmethoden umgesetzt. Alle 112 Tests sowie bestehende Piloten und Paketstände 0.1.0/0.1.1 bestanden. Ein tatsächlicher lokaler Prüfnachweis (historical local source: `../../nachweise/pruefnachweise-20261018/nachweis.json`) bindet 69 Dateien; juristische Modellqualität und fachliche Freigabe werden daraus nicht abgeleitet. Status: lokal abgeschlossen.

## Einzelne RDF-Projektregeln vom 18.10.2026

Auftrag und Scope: Die abschnittsweisen Regelressourcen durch einzeln benannte Vorgaben mit stabilen IDs ersetzen. Die Strukturmigration umfasst Regeln, Darstellung, Workflow-Verweise, Herkunft und lokale Prüfungen. Fachmodell, Paketstände und Fachroadmap bleiben unverändert.

Plan, Alternativen, Risiken und Designreview sind in der [Werkzeugspezifikation](32545c1c1bcf-regelstruktur-design.md) dokumentiert. RS-01 bis RS-05 bilden die Pflegeprüfziele; die fachlichen AC-IDs bleiben unverändert. Ergebnis: 44 Einzelregeln, Überschriften im Dokumenttemplate und eigene Strukturentscheidungen mit Herkunftsbezügen. Die AGENTS-Ausgabe bleibt bytegleich. Alle 86 Tests einschließlich acht gezielter Strukturprüfungen bestanden. Der Projektstarter prüft Regelbeziehungen vor Validierung, Vorschau und Übernahme; zentrale Engine und Prüfsummen bleiben unverändert. Status: umgesetzt und lokal geprüft.

## Pflegeabgleich mit pc-setup vom 18.10.2026

Auftrag und Scope: Den aktuellen RDF-Studio-Bearbeitungsweg dokumentieren und die lokale Arbeitseinheit im Einstieg als Projekt bezeichnen. Fachmodell, Paketstände und Fachroadmap bleiben unverändert.

Prüfziele: PF-01 beschreibt RDF Studio als direkten RDF-Editor und den Browsereditor als früheren Pilot. PF-02 verwendet im Einstieg die Bezeichnung Projekt. PF-03 verlangt gültige lokale Dokumentationslinks und deckungsgleiche RDF-Ausgaben. Diese Pflegeziele ergänzen keine fachlichen AC-IDs.

Risiko und Plan: Veraltete Editorhinweise könnten Entwürfe mit aktiven Änderungen verwechseln. Zuerst den Auftrag festhalten, dann die RDF-Quelle und Werkzeugdokumentation korrigieren, Inhalte reviewen, RDF validieren und die Vorschau prüfen; anschließend die Ansichten erzeugen und Projektvalidator sowie erneute RDF-Validierung/Vorschau ausführen.

Ergebnis: PF-01 bis PF-03 erfüllt. Der Einstieg bezeichnet die Arbeitseinheit als Projekt. Die Werkzeugdokumentation beschreibt RDF Studio, die Auswahl der github-Ablage und den getrennten Erzeugungsschritt; der Browsereditor ist als früherer Pilot eingeordnet. Projektvalidator und RDF-Validierung bestanden, Vorschau ohne ausstehende Änderungen. Der Desktop-Editor wurde für diesen Dokumentationsabgleich nicht gestartet. Status: abgeschlossen.

## Versionskontrolliertes Projektboard

| Arbeitspaket | Scope | Status | Abhängigkeit |
| --- | --- | --- | --- |
| P0 | Weltmodell, Modellgrenzen, Zeit und Versionierungsvertrag | Pilot, Erbausschlagung und allgemeiner Fachmodul-/Versionsvertrag geliefert; weitere Fachdefinitionen und Migrationen offen | — |
| P1 | Personen, Familie, Organisationen und zeitabhängige Rollen | Backlog | P0 |
| P2 | JSON-Referenzdataset, Import-/Exportvertrag und 10.000er-Prüfung | Backlog | P1 |
| P3 | Genogramm-Projektion und Exportvertrag | Backlog | P2 |
| P4 | Vermögen, Beteiligungen, Verpflichtungen und Übertragungen | Backlog | P1/P2 |
| P5 | Zeitliche Szenarien und geprüfte Nachlassregeln | Backlog | P3/P4 |
| P6 | Anwendungsschnittstellen, Ansichten und Backend-Benchmark | Backlog | P1–P5 |

Die Arbeitspakete werden in diesem Board geführt. [Akzeptanzkriterien](../../docs/de/akzeptanz.md) definieren die fachlichen Prüfziele.

## P0-Zwischenschritt: mehrsprachige Werte

Auftrag: Die Projektpflege bleibt in Phase 1 vollständig deutsch. Das Schema muss sprachabhängige Werte von Beginn an mehrsprachig modellieren können, ohne eine spätere Änderung ihrer Grundstruktur zu benötigen. Echtdaten bleiben ausgeschlossen.

Scope: Sprachkennzeichen am Textwert, Trennung von Sprache/Land/Rechtsraum, stabile Begriffsidentitäten, JSON-/RDF-Abbildung und eigenständige Dokumentfassungen. Keine Übersetzungen, fremdsprachigen Parallelfassungen, Domänenschemas oder Speicheranbindungen implementieren. AC-10 bis AC-13 ergänzen die bisherigen Prüfziele.

Risiko: Ein einzelner Text ohne Sprachkennzeichen, ein ausschließlich auf `de` begrenzter Kerntyp oder Sprachfelder wie `titel_de` würden die spätere Erweiterung erschweren. Eine Sprachmap allein verliert bei dokumentierten Fassungen Quellen, Status und Versionen.

Plan und Validierung: Standards zu BCP 47, RDF und JSON-LD prüfen; die [Designvorgabe](../../docs/de/architektur/mehrsprachige-werte.md) mit Alternativen und Prüfpfaden festhalten; Agentenregeln, Einstieg und Roadmap daran ausrichten; Inhalt und vollständigen Git-Diff reviewen; Projektvalidator und Remote-CI prüfen. Dieser Zwischenschritt liefert die Designvorgabe, keine laufende Mehrsprachigkeitsfunktion. Die Vorgabe ist geliefert; P0 wird durch den aktuellen Architekturauftrag fortgeführt.

## Nächster Schritt

Weitere Fachdefinitionen im allgemeinen Modulvertrag ergänzen; bei einem tatsächlichen Versionswechsel einen gerichteten Migrationsvertrag mit unabhängigen Erwartungen erstellen.

## Aktueller Auftrag: allgemeiner Fachmodul- und Versionsvertrag

Auftrag: Auto, Aktien, Kleidung und Erbausschlagung gemeinsam für den allgemeinen Fachmodul-/Versionsvertrag nutzen. AC-21 bis AC-23 ergänzen die bestehenden Prüfziele. Scope, Alternativen, Risiko, Plan und Designreview vor Code stehen in der [Spezifikation](../../docs/de/architektur/fachmodule-und-versionen.md).

Scope: Geschlossene gemeinsame Modul-/Profil-/Paket-/Übernahmemetadaten, eindeutige Begriffsverantwortung, exakte Abhängigkeiten, fünf Fallprofile, SHA-256-Artefaktbindung und eine portable offline geprüfte Kopie mit benanntem Speicherziel. Die vorhandenen Datenverträge und Referenzfälle bleiben erhalten; die beiden Datensatzformen werden ausdrücklich unterschieden.

Plan und Review: Profilgrenzen zusätzlich zur bestehenden fachlichen Validierung prüfen; Abhängigkeiten und bereitgestellte Begriffe geschlossen auflösen; Einzelproben gegen unabhängige Fragen und tatsächliche RDF-Rückwege prüfen; Identitätsverletzungen und Export-/Versionsfehler zurückweisen. Eine unterschiedliche Versionsnummer allein beweist keine Kompatibilität. Ein Paketgenerator erstellt nur neue Stände und prüft sie vor Veröffentlichung in einer separaten Kopie.

Ergebnis: Fünf versionierte Module, fünf Profile, 29 Begriffszuständigkeiten und drei zusätzliche Einzelproben mit 17 unabhängigen Fragen. Der aktuelle Paketstand 0.1.1 bindet 50 Artefakte einschließlich der vollständigen Lizenzzuordnung; 0.1.0 bleibt unverändert erhalten. Die 78 Testmethoden einschließlich 24 zusätzlicher Versions-/Profil-/Übernahmeprüfungen bestehen. Portable CLI und lokale Dokumentabhängigkeiten werden außerhalb ihrer bisherigen Ablage geprüft. Anbieterbetrieb, produktive Rechtsdatenschemata und gerichtete Migrationen sind weiterhin eigene Aufgaben.

## Aktueller Auftrag: erster Schema- und RDF-Pilot

Ergänzung vom 2026-10-13: Auf ausdrücklichen Auftrag werden vier Erbausschlagungs-Modellproben aus einem festgehaltenen `ontology`-Quellstand aufgenommen. Scope, Alternativen, AC-20, Risiken und Plan vor Umsetzung stehen im [Prüfvertrag](../../docs/de/anwendungsfaelle/erbausschlagung.md). Ein eigenes Prüfprofil verwendet gemeinsame Kerntext-/Zeittypen; ein allgemeines Rechtsfachmodul und Rechtsfolgenrechnung bleiben spätere Aufgaben. Quelle und synthetische Zeitwerte sind getrennt; der Quellentwurf ist noch nicht notariell freigegeben.

Ergebnis: Vier frei erfundene Fälle mit neun Personen und 17 Nachweisen, fünf unabhängige historische Erwartungsabfragen, eigene JSON-/Turtle-/JSON-LD-Abbildung und 18 ergänzende positive/negative Testmethoden. Die CI prüft beide Verträge. Die Pflege bleibt deutsch und die Ausführung vollständig offline; das Quellprojekt dient der Herkunftszuordnung. Der bestehende Pilotvertrag bleibt unverändert.

Auftrag: Den geprüften Entwurf in konkrete Schemaartefakte überführen und JSON/RDF einschließlich mehrsprachiger Werte und zeitlicher Revisionen ausführbar prüfen. AC-03/04/10/11/12 und AC-14 bis AC-19 bilden den Umfang.

Scope: Versionierter kleiner JSON-Schema-Vertrag, Modul-/Begriffsregister, synthetischer Auto-/Aktien-/Bekleidungspilot, semantische Validierung, RDF-Hin-/Rückweg und historische Abfragen mit unabhängigen Erwartungen. Deutsch bleibt Pflegesprache; andere Sprachkennzeichen werden nur als technische Testparameter mit deutschen synthetischen Texten verwendet.

Risiko: RDF könnte bei ungeprüfter Konvertierung Reihenfolge, Zahlenbedeutung, Sprachkennzeichen oder zeitlichen Kontext verlieren. JSON Schema allein prüft keine referenzierten Entitäten, Revisionsketten oder konkurrierenden Zuordnungen. Diese Prüfungen werden getrennt implementiert und getestet.

Plan und Review: JSON-first für diesen Pilot mit expliziten Aussagen-/Revisionsressourcen vergleichen und als überprüfbare Umsetzung festlegen; die [Implementierungsspezifikation](../../docs/de/architektur/p0-schema-pilot.md) vor dem Code ausarbeiten und gegen den bisherigen Entwurf reviewen. Danach Schema, Daten und Abbildung umsetzen, unabhängige positive/negative Erwartungen und Hin-/Rückweg prüfen, Befunde korrigieren und CI erweitern. Ausführbare Banken-/Rechts-/Steuerlogik und produktive Speicheranbindungen gehören nicht zu dieser Lieferung.

Ergebnis: JSON-first-Vertrag 0.1.0 mit Schema, semantischer Validierung, drei Modulmanifesten, Pilotprofil, 17 synthetischen Entitäten, 26 Revisionen und vier Szenarien implementiert. Turtle-/JSON-LD-Rückweg erhält die kanonische Modellbedeutung; unabhängige historische und numerische Erwartungen sowie negative Fälle sind ausführbar. Die [Benutzung](../../docs/de/architektur/p0-pilot-benutzung.md) nennt Befehle und Grenzen. P0 bleibt für weitere Fach-/Detailprofile und externe Übernahmeverträge in Bearbeitung.

## Aktueller Auftrag: P0-Entwurf mit Zeitmodell

Auftrag: Den freigegebenen Architekturweg ausarbeiten und Zeit als gemeinsamen Bestandteil für Ereignisse, Beziehungen, Beobachtungen, Bewertungen und Szenarien aufnehmen.

Scope: Ordner- und Modulstruktur als Zielbild, Modellgrenzen, Schemaübernahme in externe Anwendungen, JSON-/RDF-Alternativen, zeitliche Gültigkeit und Erfassungsrevisionen, Kauf/Bestand/Bewertung, externe Bewertungsmodelle und Prognosen. Kleine vollständig synthetische Fälle für Auto, Aktien und Kleidung prüfen das Design. AC-14 bis AC-19 ergänzen die bestehenden Kriterien.

Risiko: Überschreiben eines Wertes würde Historie verlieren; eine Erfassungszeit könnte mit fachlicher Wirkung verwechselt werden; Kaufpreis, Marktwert und Prognose könnten unbemerkt zusammenfallen. Ein ungeprüftes zeitliches RDF-Mapping oder eine automatische Auswahl der neuesten Bewertung könnte falsche Ergebnisse erzeugen.

Plan: [Architekturentwurf](../../docs/de/architektur/p0-weltmodell.md) und [Zeitvertrag](../../docs/de/architektur/zeit-und-bewertungen.md) mit Alternativen erstellen, [synthetische Eingaben und unabhängig festgelegte Erwartungsergebnisse](../../docs/de/anwendungsfaelle/zeitliche-referenzfaelle.md) gegenüberstellen, Entwurf gegen die Anforderungen reviewen und korrigieren. Anschließend Struktur-/Linkvalidator, vollständigen Git-Diff und CI prüfen, committen und über PR liefern. Umfang dieser Lieferung ist der geprüfte Entwurf; ausführbare Fachschemata, zeitliche Abfragen und Bewertungsprogramme folgen in der Umsetzung.
