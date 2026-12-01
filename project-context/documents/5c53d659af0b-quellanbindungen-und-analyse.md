# Quellanbindungen und nachvollziehbare Analyse in Bronze

Stand: 03.11.2026. Auftrag: Die bestätigte Eingangsverwaltung vollständig im lokalen Human Editor umsetzen. Lizenz: CC-BY-4.0.

## Entscheidung vor Implementierung

Bronze beginnt mit der unverändert erhaltenen Originalfassung. Quellanbindung, Analyseprofil, zugelassener Endpunkt, Verarbeitungslauf und Ergebnis sind eigenständige RDF-Ressourcen. Native Graphen durchlaufen einen RDF-Parser; Dokumente erhalten Text-/OCR-/Vision-Verarbeitung und optional eine schemaorientierte LLM-Extraktion. Ein fehlgeschlagener Eingang bleibt mit Original und Fehler sichtbar. Der Quellenstatus ist von Bearbeitungsstatus, technischer Prüfung und Fachfreigabe des Graphen getrennt.

Alternativen: Ein Dateiauswahldialog allein stellt keine dauerhafte Verbindung her. Eine gemeinsame, veränderliche Konfigurationsdatei verliert frühere Verarbeitungsgrundlagen. Unkontrolliertes Ersetzen des Arbeitsgraphen zerstört Handarbeit. Gewählt werden versionierte RDF-Konfigurationen, unveränderliche Eingänge und Läufe sowie ein ausdrücklicher Dreiwegevergleich. Ein Hintergrundlauf erstellt Vorschläge; Übernahme und Freigabe bleiben eigene Schritte. Zugangsdaten werden über Umgebungsreferenzen oder den geschützten lokalen Setup-Speicher aufgelöst, niemals als RDF oder Laufprotokoll gespeichert.

Der zusätzliche neutrale Vertrag liegt unter `vertraege/eingangsverwaltung/1.0.0`. Der bestehende Lebenszyklusvertrag 1.0.0 bleibt unverändert. Anwendungen führen Speicher, Rechte, Dateibeobachtung und Endpunktzugriff. Die eigentliche Konfiguration wird mit dem Datum exportiert; importierte Verbindungen sind nicht automatisch zum lokalen Dateizugriff oder Netzbetrieb aktiviert.

Nutzerpräzisierung vor Code: OpenAI-kompatible Endpunkte gehören in einen eigenen editierbaren Editor-Setup-Bereich außerhalb von Bronze. Dieser führt Anbietername, Basis-URL, Modellkennung, Text-/Vision-Fähigkeiten, Protokolloptionen und geschützten Zugang. Bronze-Analyseprofile wählen daraus einen Endpunkt. Ein Lauf archiviert einen zugangsdatenfreien Schnappschuss der verwendeten Setup-Fassung. Im lokalen Windowsbetrieb werden direkt eingegebene API-Schlüssel mit benutzergebundenem Windows-DPAPI geschützt; alternativ kann eine Umgebungsreferenz verwendet werden. Historische Zugangsdaten werden nicht in Graphen oder Arbeitsraumsicherungen exportiert. Endpunktprüfung und Modellauflistung erfolgen nur auf Bedienhandlung.

## Abnahmekriterien

- EA-01: Benannte, erklärte Quellanbindungen besitzen eine stabile Identität; Dateipfad oder HTTP-Adresse, Eingangsformat, Profil und Änderungsübernahme sind editierbar und versioniert. Frühere Pfade und Ergebnisse bleiben nachvollziehbar.
- EA-02: Native RDF-Dateien, HTTP-Eingänge und authentisierte App-Übergaben können unveränderte Originalfassungen aufnehmen. Inhaltshash und Quellkennung vermeiden unbeabsichtigte Doppelverarbeitung; ein neues Profil oder ein ausdrücklicher Neulauf bleibt möglich.
- EA-03: Die ausdrücklich aktivierte lokale Dateibeobachtung erfasst Änderungen ausschließlich der benannten Dateien. Sie erzeugt Originalfassungen und Analysevorschläge ohne automatische fachliche Übernahme. Pausieren und geänderte Konfiguration wirken auf die Beobachtung.
- EA-04: Analyseprofile und Endpunkte sind getrennt, benannt, erklärt und versioniert. Unterstützte Fähigkeiten, fehlende Werkzeuge und fehlende Zugangskonfiguration bleiben sichtbar. Keine erfundenen produktiven Endpunkte.
- EA-05: Digitale PDF, Scan-PDF und Bilder können mit vorhandenen lokalen Werkzeugen Text/OCR und Seitenbezüge liefern. OCR- oder Seitenfehler bleiben als offene Befunde sichtbar. Originale werden erhalten. Keine Installation wird aus einer fehlenden Fähigkeit abgeleitet.
- EA-06: Ein konfigurierter kompatibler LLM-Endpunkt kann Text oder gerenderte Seiten verarbeiten. Strukturierte Extraktion verwendet ein dokumentiertes Ausgabeformat, Quellenbelege und eine kontrollierte RDF-Abbildung. Fehlende oder ungültige Angaben werden nicht erfunden.
- EA-07: Jeder Lauf bindet genaue Eingangs-, Konfigurations-, Profil-, Endpunkt- und Schemafassungen, Zeit, Ausführenden, verwendete Werkzeuge und Ergebnis beziehungsweise Fehler. Zwischenstände und rohe Modellausgaben bleiben prüfbar. Ein Endpunktname allein beweist keine unveränderliche Modellversion.
- EA-08: Verarbeitungszustände unterscheiden Eingang, Warten, laufende Verarbeitung, Erfolg, Befunde, Fehler und Unterbrechung. Leser dürfen keine Verarbeitung starten oder Konfiguration ändern.
- EA-09: Neue Läufe überschreiben keine bereits übernommenen menschlichen Änderungen. Der Vergleich verwendet letzte übernommene Analyse, eigenen Arbeitsstand und neues Ergebnis. Konflikte verlangen eine Entscheidung; konkurrierende Graph- oder Konfigurationsänderungen verhindern veraltete Übernahmen.
- EA-10: Ein anderes Modell oder Profil erstellt einen eigenen Lauf mit Vergleich. Quellenbelege, Fragen und manuelle Klärungen bleiben in der Historie erhalten. LLM-Ausgaben sind Vorschläge ohne automatische Fachfreigabe.
- EA-11: Export, Paket und Sicherung führen erforderliche Konfigurationen, Originale, Läufe, Analysegraphen und Nachweise mit. Wiederimport aktiviert weder lokale Beobachtung noch Netzaufrufe oder historische Freigabeberechtigungen.
- EA-12: Die Oberfläche führt durch Quellanbindung, Analyseprofil, Endpunkt, Lauf, Vergleich und Übernahme. Namen und Erklärungen sind lesbar; Hintergrundverarbeitung zerstört keine offenen Eingaben. Handbuch und Training werden mitgepflegt.
- EA-13: Tatsächliche pc-setup-Regelquelle und Prüfquelle sind getrennt und eindeutig an ihre eigenen Bronze-Bestände angebunden. Aktive Quelle und Arbeitsentwurf werden unterschieden. Führende Dateien und aktivierte Regelstände werden nicht geändert.
- EA-14: Synthetische Prüfungen decken native Eingänge, PDF/OCR, LLM-Protokoll, Neuverarbeitung, Fehler, Rollen, Konflikte, Quellenänderungen und portablen Rückweg ab. Reale Integrationsnachweise bleiben im getrennten Arbeitsdatenordner.

## Plan und interner Designreview

1. Neutrales RDF-Vokabular und SHACL-Profil erstellen.
2. Appendierende Eingangsverwaltung an die atomare Revisionsspeicherung und den Export anbinden.
3. Datei-/HTTP-/App-Eingänge und native RDF-/JSON-/Dokument-/Modelladapter umsetzen.
4. Explizite Verarbeitungsläufe, Dateibeobachtung, Vergleich und sichere Übernahme implementieren.
5. Desktop-Oberfläche, Hilfe und Training anschließen und synthetisch prüfen.
6. Tatsächlichen Arbeitsbestand sichern, pc-setup anbinden und in Edge überprüfen.

Interner Designreview vor Code: Originalbytes werden vor Verarbeitung gespeichert. Konfigurationsänderungen erhalten die logische Quellenidentität und werden vor Verwendung gebunden. Ein Lauf arbeitet außerhalb der Schreibtransaktion; Ergebnisse werden als eigener Nachweis angehängt und benötigen eine explizite Übernahme in den Fachgraphen. Ein laufender Job oder beobachteter Dateieingang besitzt keine Freigabeberechtigung. Zugangsdaten, willkürliche ausführbare Adapter und automatische Regelaktivierung gehören nicht zum Vertrag. Importierte Konfigurationen sind Daten; ihre lokale Aktivierung verlangt eine ausdrückliche Bedienhandlung. Das ist ein interner Review, keine unabhängige fachliche Abnahme.

## Risiken und Prüfgrenzen

Ein Modell kann Beziehungen falsch erkennen. OCR und Modellsicherheit beweisen keine fachliche Wahrheit. Jede extrahierte Aussage braucht einen überprüfbaren Quellenbezug. Ein unversionierter externer Endpunkt ermöglicht keine Zusicherung identischer Wiederholung; die tatsächlich gemeldete Modellkennung und Antwort werden dokumentiert. Eine Dateibeobachtung kann nur tatsächlich beobachtete vollständige Dateistände archivieren; garantierte sämtliche Zwischenstände verlangen versionierte Übergaben der Quelle. Bei verschlüsselten oder beschädigten PDFs bleibt die Verarbeitung blockiert. Neue Endpunkte werden erst nach vorhandener beziehungsweise ausdrücklich eingerichteter Berechtigung genutzt.

## Implementierung und interner Abschlussreview

Die lokale Implementierung besteht aus neutralem Vertrag, appendierender RDF-Eingangsverwaltung, Datei-/HTTP-/App-Adaptern, PDF-/OCR-Verarbeitung, OpenAI-kompatiblem Chat-Completions-Client und getrennten Oberflächen für Editor-Setup und Bronze. Die Dokumentation des Editors beschreibt Betrieb und API unter `editor8/docs/development/ingestion.md`. Handbuch und Training wurden ergänzt und im Browser geprüft.

Der interne Review hat folgende konkrete Fehler vor Lieferung korrigiert:

- Anonyme RDF-Strukturen erhalten quellenbezogene kanonische Kennungen. Derselbe erneut gelesene SHACL-Graph erzeugt keine scheinbaren Änderungen; benannte Graphen und lexikalische Literalwerte bleiben erhalten.
- Ein zeitgleich abgeschlossener Lauf wird nicht anhand eines älteren Leseschnappschusses als unterbrochen bezeichnet. Eine echte Unterbrechung erhält beim nächsten Serverstart einen eigenen dauerhaften Nachweis.
- Rein technische Lauf- und Nachweisrevisionen dürfen eine ansonsten unveränderte Konfigurationsaktion fortsetzen. Änderungen an Fachinhalt, konkreter Quellkonfiguration, Profil oder Prüfgrundlage bleiben konfliktpflichtig.
- Die Übernahme einer Analysebasis allein löst keine Doppelverarbeitung aus. Nach einem Serverstart wird jede ausdrücklich aktivierte Datei einmal auf einen neuen Stand geprüft; die Inhalts- und Konfigurationsprüfung verwirft identische Eingänge.
- Ein nicht lesbarer Eingang und ein Fehler der Dateibeobachtung bleiben als gesonderte Nachweise erhalten. Datenbankverbindungen des globalen Setups werden zuverlässig geschlossen.
- Der lokale Startbefehl funktioniert auch unter Windows PowerShell 5.1. Die beiden tatsächlichen Editordienste wurden mit der ausdrücklich genehmigten aktuellen Fassung gestartet.

Dies ist ein interner Implementierungsreview und keine unabhängige Fachabnahme.

## Abnahmenachweis vom 03.11.2026

| Kriterium | Geprüfte Umsetzung |
| --- | --- |
| EA-01 | Stabile Identitäten und erhaltene Fassungen von Pfad, Quellart und Profil; Bearbeitung über die Oberfläche. |
| EA-02 | Dateieingang, tatsächlicher lokaler HTTP-JSON-Eingang und App-Übergabe; Originalhash, Quellenfassung und explizite Neuverarbeitung. |
| EA-03 | Reale Dateibeobachtung einer synthetischen Quelle einschließlich externer Änderung; drei getrennte tatsächliche pc-setup-Dateien ausdrücklich aktiviert. |
| EA-04 | Eigenes Editor-Setup mit editierbaren Anbietervorlagen, Modellwahl und versioniertem geschütztem Zugang; im Browser bearbeitet und getestet. |
| EA-05 | Digitale PDF und gerenderte Scan-PDF mit tatsächlicher Windows-OCR; Text, Bild und Seitenbezug erhalten. |
| EA-06 | Tatsächliche HTTP-Anfragen an einen lokalen kompatiblen Text-/Bild-Prüfdienst; gültige und ungültige strukturierte Antworten sowie Quellenbelege geprüft. |
| EA-07 | Original, Profil, Konfigurationsstände, tatsächliche Modellkennung, Werkzeuge, Anfrage, Antwort und Seiten im exportierbaren Laufnachweis. |
| EA-08 | Warten, Verarbeitung, Erfolg, Befund, Fehler und Neustartunterbrechung; direkte unberechtigte Rollenaufrufe abgewiesen. |
| EA-09 | Externe Änderung und menschliche Ergänzung im selben Feld: ausdrückliche Konfliktentscheidung erhält die gewählte menschliche Fassung. |
| EA-10 | Erneute Analyse desselben Originals mit anderem Profil; getrennte Läufe und belegte Ergebnisübernahme ohne Fachfreigabe. |
| EA-11 | Tatsächlichen Arbeitsraum konsistent gesichert und in getrennten Ordner wiederhergestellt; alle drei Modellstände identisch. RDF-Export mit genauer Prüfgrundlage wieder importiert: Inhalt und Originale erhalten, lokaler Zugriff deaktiviert, keine übernommene Fachfreigabe. |
| EA-12 | Quellenverwaltung und globales Setup im echten Edge geprüft; Handbuch und sämtliche Trainingsfolien im synthetischen Browser geprüft. |
| EA-13 | Aktivierte Regeln: Fassung 17, geprüft. Arbeitsentwurf: Fassung 11, geprüft. Separate Prüfquelle: Fassung 11, blockiert durch 32 fehlende Bezeichnungen/Erklärungen ihrer referenzierten Begriffe. Alle Quellen unverändert, keine Regelaktivierung und keine Fachfreigabe. |
| EA-14 | 150 Pythonprüfungen, 39 Workbench-Browserprüfungen, vier Rollen-Browserprüfungen und eine vollständige Handbuch-/Trainingsprüfung erfolgreich. Syntax der 16 Oberflächenmodule und des Dateibeobachters, Lernmaterialgleichstand, beide RDF-Projektansichten und Schema-Projektvalidator ebenfalls erfolgreich geprüft. |

Tatsächliche Originale, Screenshots, Sicherung und maschinenlesbare Integrationsnachweise liegen ausschließlich im getrennten Arbeitsdatenordner `C:\of\srv\editor8-arbeitsdaten\pc-setup`. Der Softwarebestand enthält nur synthetische Prüfdaten. Die 32 Lesbarkeitsbefunde der separaten Prüfquelle werden nicht mit einer fachlichen Freigabe oder einer sauberen Fassung übergangen.

## Konkrete Betriebsgrenzen

Die eingerichteten NVIDIA- und OpenAI-Vorlagen sind deaktiviert, solange Modell und eigener Zugang fehlen. Das gemeinsame Text-/Bildprotokoll ist mit einem tatsächlichen lokalen HTTP-Dienst geprüft; ein produktiver NVIDIA- oder OpenAI-Aufruf wird damit nicht behauptet. Unterstützt werden kompatible Chat-Completions-Endpunkte. Ein Anbieter muss die gewählten Anfrageoptionen und gegebenenfalls Bildinhalte tatsächlich unterstützen.

Originale sind auf 8 MiB begrenzt. Ein Dokumentprofil verarbeitet standardmäßig 20, höchstens 50 Seiten; ausgelassene Seiten bleiben als Befund sichtbar. Lokale Texterfassung ohne gewähltes Extraktionsmodell erzeugt einen Dokument-/Seitengraphen. Fachliche Beziehungen verlangen eine ausdrücklich gewählte Zielstruktur und die anschließende Quellenprüfung. Eine Dateibeobachtung archiviert beobachtete Stände; eine lückenlose Folge sämtlicher Schreibzwischenstände verlangt versionierte App-Übergaben. Globale Endpunkte und DPAPI-Zugänge benötigen eine eigene Betriebssicherung außerhalb der exportierbaren Arbeitsraumsicherung.

Nächster Schritt: Im eingerichteten pc-setup-Bronze-Arbeitsraum die dokumentierten Quellenstände bearbeiten; die 32 Lesbarkeitsbefunde der Prüfquelle über Bezeichnungen beziehungsweise passende Begriffsdefinitionen klären oder an die Quelle nachfordern. Für Dokumentextraktion im Editor-Setup eigenen Zugang und Modell wählen und anschließend im Bronze-Profil die zugelassenen Zielbegriffe festlegen.
