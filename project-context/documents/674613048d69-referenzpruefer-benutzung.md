# Referenzprüfer 0.1.3 benutzen

Stand: 30.10.2026 · lokaler Entwicklungsstand · CC-BY-4.0

Oberfläche 0.1.1 ergänzt verständliche deutsche Anzeigenamen und korrekt geschriebene Umlaute. Oberfläche 0.1.2 trennt zusätzlich Vorschlags-PLZ, Vergleich mit der Eingabe und amtliche PLZ-Bestätigung. Oberfläche 0.1.3 erhält den vollständigen OCR-Text, erklärt unvollständige Eingaben, macht Einzelprüfergebnisse sichtbar und benennt Beispiel-/Quellenbereiche ausdrücklich. Die zugrunde liegenden JSON-/RDF-Verträge bleiben in Version 0.1.0. Der vorherige SharePoint-Pilotstand 0.1.0 bleibt als Herkunftsstand erhalten.

Die Oberfläche verbindet die beauftragten Themen über gemeinsame Quellen-, Prüf- und Zeitverträge. Der ausführbare lokale Pilot ist keine produktive Kanzlei-/Notariatsanwendung und enthält keine echten privaten Personen oder Vermögenswerte.

## Bereiche und tatsächlicher Funktionsumfang

| Bereich | Bereits ausführbar | Grenze |
| --- | --- | --- |
| Adresse Hessen | Photon-Autovervollständigung; amtlicher Straßen-/Hausnummernabgleich im Punktumfeld; Gemeinde-/AGS-Bezug; Flurstücks-Boundingboxkandidaten | Keine amtliche PLZ-Bestätigung, exakte Grenzzuordnung oder vollständige Adresshistorie. Fehlerhafte Quellentexte bleiben unprüfbar. |
| IBAN prüfen | DE-Format, MOD-97 und stichtagsgebundener Bundesbank-Stammabgleich mit Hauptstellen-/Löschmerkmalen | Nationale Kontoprüfmethoden, Kontenexistenz, Inhaber und Empfängerabgleich unausgeführt. Keine IBAN/Kontonummer an externe Dienste. |
| LEI-Suche | Begrenzte GLEIF-Suche; getrennte Register-/Verwaltungsanschriften, LEI-/Entitätsstatus und Quellenstand | LEI-Bestand ist kein vollständiges Handelsregister; keine automatische Identitätszuordnung. |
| Beleg | Strukturierte Erfassung von Anschriftstyp, Subjekt, Register-/Rollen-/Postfachbezug und Belegreferenz; JSON-/RDF-Ausgabe | Eingabe bestätigt weder gelesenen Beleg noch dessen Inhalt oder Berufsberechtigung. |
| Dokumentdaten prüfen | Lokale Windows-OCR für PNG/JPEG, MRZ TD1/TD3, Prüfziffern, Kalender und sichtbarer Nummern-/Datumsabgleich; PAuswV-Zeichenbestand | Kein Echtheits-/Betrugsurteil, Chip-/Signatur-/Sperrstatus oder Fahrerlaubnisnachweis. Führerscheinnummernverfahren nicht implementiert. |
| Kommunen | 421 hessische Gemeinden/Städte aus BKG-Stand 01.01.2026; Oberzent-Fusion als begrenzter amtlicher Zeitstrahl | Vier gemeindefreie Gebiete sind aus der Kommunenliste ausgeschlossen. Keine vollständige Historie oder automatische Behördenzuständigkeit. |
| Beziehungsbeispiel | Synthetisches Genogramm und Beteiligungsgraph mit fachlichem Stichtag/Wissensstand; Ereigniszeitstrahl und dreiwertiger Regelentwurf | NSGC-2022-Grundsymbole mit gekennzeichneter nichtmedizinischer Erweiterung; keine vollständige klinische Konformität oder vollständigen Rechtsregelwerke. |
| Vermögensbeispiel | Zeitbezogene synthetische Aussagen zu Depot, Aktie, Fonds, Kryptowert, Wallet, Fahrzeug, Schmuck, Kunst und Gold | Besitz, Eigentumsbehauptung, Verwahrung, Belege, Zahlung und Bewertung bleiben getrennt; keine automatische Vermögenssumme. |
| Registerquellen | Recherchierte Verzeichniszugänge, Typenhierarchien, begrenztes amtliches Anschriftenbeispiel, Rollen-/Postfachbelegworkflow | Kein Vollimport, beA-/beN-Zugang oder automatisierter Berufs-/Zuständigkeitsnachweis. |

## Start im Projekt oder portablen Arbeitsstand

Vorhandene native Python-Projektumgebung verwenden. Die Abhängigkeiten stehen in `requirements.txt`; Windows-OCR nutzt die vorhandene Windows-Komponente mit deutschem Sprachmodell. Kein Cloud-OCR und keine neue globale Installation.

```powershell
& .venv/Scripts/python.exe scripts/referenzpruefer_server.py --port 8767
```

Danach im Browser `http://127.0.0.1:8767` öffnen. Ohne private Datenparameter laufen Format-/MRZ-/synthetische Zeitprüfungen; der Bankstamm und die Kommunenliste sind dann ausdrücklich nicht geladen. Live-Vorschläge/Organisationen verwenden die dokumentierten öffentlichen Dienste erst bei einer jeweiligen Eingabe.

Optional vorhandene private Referenzstände über `--bank-csv`, `--bank-metadaten`, `--kommunen` und `--gerichtsdatei` angeben. `scripts/referenzdaten_vorbereiten.py` erschließt die bereits bezogenen Originale außerhalb des Schema-Projekts. Bankdaten müssen zum SHA-256 in ihren Metadaten passen. Die angegebenen Zeitintervalle sind am Ende exklusiv. `--belegablage` speichert tatsächliche Live-Antwortbytes und Quellen-/Hashmetadaten getrennt nach Anbieter in einem privaten Ordner außerhalb des Schemas. Die Rohantworten können Suchparameter enthalten und gehören nicht in eine öffentliche Schemaablage.

Die einmal gestartete Instanz ist nur über Loopback erreichbar. Keine Scheduler- oder Autostart-Einrichtung und kein Hosting für weitere Teammitglieder. Eine SharePoint-Dateikopie führt keinen Python-Server aus. Der Pilot hat keine produktive Benutzer-/Mandantenverwaltung. Für die gemeinsame Nutzung ist später eine separate Anwendung mit passenden Zugriffs- und Betriebsregeln nötig.

## Ergebnisse lesen und erhalten

Autocomplete ist ein Vorschlag. Nach Auswahl muss die amtliche Prüfung gesondert gestartet werden. Die amtliche räumliche Suche ist begrenzt; ein Nichttreffer ist nur die Trefferlage dieses Suchraums. Bei fehlendem Dienst erscheint ein Fehler, kein negativer Existenznachweis. Jeder bestätigte Teilaspekt steht in einer eigenen Prüfung.

Die Oberfläche kann ein Ergebnis als JSON und RDF/Turtle herunterladen. Beide Repräsentationen erhalten dieselben Einzelprüfungen, Kandidaten und Quellenbelege. Ein Hash bindet eine konkrete Antwortdatei, keine rechtliche Wahrheit. OCR-Text wird nicht still von O auf 0 oder von I auf 1 korrigiert; bei Quellen-Ersatzzeichen wird keine stillschweigende Straßenbestätigung erzeugt.

Nachprüfung des Quellenzeichensatzes: Bei der amtlichen Beispiel-Straßenbezeichnung enthält sowohl die GML- als auch die GeoJSON-Originalantwort bereits die UTF-8-Bytes EF BF BD (Unicode-Ersatzzeichen U+FFFD). Beide Bytefolgen sind formal gültiges UTF-8; der fehlende ursprüngliche Buchstabe lässt sich daraus nicht rekonstruieren. Die vereinfachte ALKIS-Gebäudeausgabe liefert keine ersetzende Straßenbezeichnung. Der zusätzlich geprüfte ALKIS-NAS-Straßenkatalog liefert dagegen korrekte Namen. Seit Oberfläche 0.1.1 wird bei beschädigter INSPIRE-Bezeichnung dieser amtliche Katalog über Gemeinde-/Lageschlüssel abgefragt. Nur eine eindeutige, schlüsselgleiche Katalogfassung mit lesbarem Namen wird als zusätzliche Quelle übernommen. Der fehlerhafte INSPIRE-Beleg bleibt erhalten; keine Zeichen werden erraten oder alte Quellen überschrieben. Bleibt der Katalogabgleich offen, zeigt die Oberfläche weiterhin einen Quellenfehler statt einer Bestätigung. Eigene Anzeigetexte werden davon unabhängig redaktionell korrigiert; Anbieterwerte und Kennungen bleiben unverändert.

Die Familien-/Vermögensbeispiele sind vollständig synthetisch. Fachlicher Stichtag und Wissensstand lassen sich getrennt wählen: Die später erfasste Korrektur einer Eigentumsbehauptung ändert keine frühere Wissensabfrage. Eine Trennung beendet die Ehe nicht automatisch; eine Namens-/Personenstandsänderung erzeugt keine neue Person. Organisationsbeispiele unterscheiden Mitgliedschaft, Kapital-/Stimmanteil, Vertretung, Formwechsel und Insolvenzantrag/Eröffnung.

## Postleitzahl im Adressvorschlag

Eine einzelne fünfstellige PLZ im ausgewählten Photon-/OSM-Vorschlag wird in ein noch leeres PLZ-Feld übernommen. Eine bereits eingetragene PLZ bleibt erhalten. So wird eine Abweichung beim Vergleich sichtbar. Fehlt die Vorschlags-PLZ oder enthält sie mehrere Werte, bleibt das leere Feld leer.

Das Ergebnis zeigt drei getrennte Prüfungen: PLZ im ausgewählten Vorschlag, Eingabe mit Vorschlags-PLZ vergleichen und amtliche PLZ-Bestätigung. Die ersten beiden können bestehen, während die amtliche Bestätigung offen bleibt. Eine automatisch übernommene PLZ und deren Gleichheit mit dem Vorschlag sind keine unabhängige Bestätigung. Eingabe und Vorschlagswert bleiben zusammen mit der Quellenangabe im JSON-/RDF-Ergebnis erhalten.

## Tatsächliche Funktionsprüfung 0.1.3

Der vorhandene Benutzer-Edge zeigte denselben lokalen Einstieg wie der Prüfstand. Die wiederholbare Browserprüfung (historical local source: `../../../scripts/pruefe_referenzpruefer_browser.cjs`) bediente 40 Fälle mit echten Antworten der jeweils angebundenen Dienste. Alle neun JSON-/Turtle-Downloadpaare sind schemagültig und nach RDF-Rückweg vollständig inhaltsgleich. Funktionsmatrix, geprüfte Fälle und offene Grenzen (historical local source: `../../../nachweise/referenzpilot-20261030/funktionspruefung-013.json`) unterscheiden nutzbare Teilfunktionen, die begrenzte LEI-Suche, synthetische Demonstrationen und Rechercheverweise. Die 199 Offline-Tests ersetzen diese Browserprüfung nicht.

Der Browserprüfer verwendet den vorhandenen nativen Node-Runtime mit WebSocket-Unterstützung und einen separat gestarteten isolierten Edge mit Debugging-Port 9227. Pro Lauf ist eine neue absolute private Zielablage außerhalb dieses Projekts erforderlich. Keine fremde angemeldete Browsersitzung anschließen. Beispiel nach dem Start des isolierten Browsers: `node scripts/pruefe_referenzpruefer_browser.cjs --ziel=C:/privater-pfad/neuer-browserlauf`. Optional können `--adresse=<privates JSON mit suche, strasse, hausnummer, plz>`, `--blz=<öffentliche Referenz-BLZ>` und `--lei-suche=<öffentlicher Organisationsname>` die entsprechenden Live-Prüffälle ergänzen. Für einen echten Adressfall gilt dessen erforderliche Übermittlungsfreigabe; der Prüfer beschafft keine Freigabe selbst.

OCR übernimmt alle erkannten Zeilen. Für die anschließende MRZ-Prüfung müssen die passenden zwei beziehungsweise drei MRZ-Zeilen im Eingabefeld stehen; erkannter Volltext ist kein automatisch extrahierter und bestätigter Ausweisdatensatz. Das fiktive MRZ-Bild wurde vom lokalen OCR-Modell im Prüflauf nicht erkannt. Dieses leere Ergebnis wird jetzt erklärt. Ein normales synthetisches Textbild wurde mit allen drei Zeilen übernommen.

Die Registereinstiege wurden zusätzlich tatsächlich im Browser geöffnet. Der alte Gerichtslink lieferte HTTP 404 und wurde durch den auf der offiziellen Justizseite verlinkten Einstieg ersetzt; dieser lädt mit HTTP 200. Der Betreiber meldet seit 26.10.2026 [Störungen beim Aufruf und der Suche](https://www.justiz.de/service/aktuelle_meldungen/index.php). BRAV lieferte im isolierten Browser auch mit dem offiziell verlinkten Einstieg HTTP 503; anwalt.de zeigte eine Zugangsprüfung. Die Notarsuche und die hessische Gerichtsstartseite luden mit HTTP 200. Das Öffnen einer Startseite belegt keine erfolgreich ausgeführte fachliche Recherche. Diese Grenzen stehen auch an den Quellen in der Oberfläche.

## Weiterentwicklung

Nächster Schritt ist die fachliche Abnahme eines einzigen konkreten Arbeitsfalls mit unabhängigen Erwartungen. Danach können weitere amtliche Datenstände, gerichtliche Zuständigkeitsnachweise, nationale Bankprüfverfahren und zugelassene Berufsregister-/beA-/beN-Adapter ergänzt werden. Die vier bisher veröffentlichten Fachmodule und der vorhandene Kern bleiben bis zu einer ausdrücklich gebundenen neuen Paketfassung unverändert.
