# SaC8 als sichtbarer Arbeitsraum

Stand: 30.10.2026 · CC-BY-4.0

## Auftrag und Entscheidung vor Umsetzung

SaC8 erhält vorhandene Modelle, eine nachvollziehbare Bestandsaufnahme und einen begrenzten Anfang öffentlicher Referenzdaten. Der ergänzende Benutzerauftrag gliedert Teams nach Kernmodell und Branchen. Die Kanäle sind Zugänge zu gemeinsamen Modulen; sie erzeugen keine branchenabhängigen Kopien von Personen, Organisationen oder Immobilien.

Der vorhandene Standardkanal General (in deutschen Oberflächen gegebenenfalls Allgemein) bleibt erhalten und dient dem Kernmodell. Hinzu kommen sechs Standardkanäle: Notariat, Rechtsanwaltskanzlei, Steuerkanzlei, Hausverwaltung, Unternehmen sowie Quellen und Referenzdaten. Unternehmen umfasst insbesondere die GmbH, ohne das gemeinsame Modell auf diese Rechtsform zu begrenzen. Standardkanäle nutzen die bestehende Teammitgliedschaft. Keine Gäste, separaten Mandatsbereiche oder neuen Berechtigungsgruppen.

Modelle enthält einen datierten, unveränderten Export des vorhandenen Pakets 0.1.1 als Entwicklungsstand und lesbare Branchen-Einstiege. Modulregister erhält ausschließlich die fünf tatsächlich gebundenen Modulversionen als Entwurf. Die Modulversion des Kerns 0.2.0 ist von der weiter gebundenen Datenschemafassung 0.1.0 zu unterscheiden. Freigaben und AktiveStaende werden nicht aktiviert oder befüllt.

Zwei weitere Bibliotheken trennen Quellenbeschreibungen von heruntergeladenen Referenzdaten: Quellen für Katalog, Herkunft, Lizenz und Prüfgrenzen; Referenzdaten für datierte Originaldateien einschließlich Hashmanifest. Der Startimport beschränkt sich auf BKG-Verwaltungsgebiete als kleine tabellarische Ausgabe. Weitere Quellen wie BORIS Hessen, ALKIS, Bundesbank und OpenStreetMap werden zunächst mit fachlicher Eignung und offenen Prüfungen katalogisiert. Kein Vollarchiv Deutschlands, keine Eigentümer- oder Mandantendaten und keine laufende Synchronisierung.

## Umsetzung und Prüfziele

1. Kanalbestand und SharePoint-Bereiche unter dem bestätigten funktion8-Konto lesen. Bestehende Namen mit anderer Bedeutung oder Typkollisionen sperren.
2. Vorhandenes Paket mit dem bestehenden Modulprüfer validieren und unverändert portabel exportieren. Lizenzen, Herkunft und synthetische Beispiele mitnehmen.
3. Begrenzte öffentliche Datei laden, ZIP-Integrität prüfen, Zeitpunkt, Umfang und SHA-256 erfassen. Rohdaten außerhalb des Schema-Projekts bereitstellen.
4. Fehlende Standardkanäle und Bibliotheken anlegen. Dateien ausschließlich ergänzen; vorhandene abweichende Inhalte niemals überschreiben.
5. Hochgeladene Bytes erneut lesen und vergleichen; die fünf Registereinträge mit ihren Modulmanifesten und Entwicklungsstand verknüpfen. Abschließend den Bestand neu lesen.

Abnahme: sechs zusätzliche Standardkanäle; gemeinsamer Kern im bestehenden Kanal; fünf Branchen-Einstiege mit präzisem Implementierungsstatus; Quellenkatalog; ein tatsächlicher öffentlicher Download mit Herkunft/Lizenz/Hash; geprüftes Schema-Paket mit fünf Modulen und fünf Profilen; keine aktive Freigabe. Der private Betriebsbericht enthält Provider-IDs, der lokale Nachweis nur zusammengefasste Ergebnisse. Abweichungen und Teilfortschritt werden ausdrücklich ausgewiesen.

## Alternativen und internes Designreview

Eine Bibliothek pro Branche würde gemeinsame Begriffe mehrfach führen. Gewählt werden gemeinsame Bibliotheken und thematische Kanäle mit Beschreibungen und Einstiegsdateien. Die vorhandenen Bibliotheksordner bleiben erhalten. Die zusätzlichen Kanäle sind keine Sicherheitsgrenzen für spätere Mandantenakten.

Für die unmittelbare Navigation werden vorhandene Microsoft-Registerkarten verwendet: Bibliothekstyp für Kernmodell im Standardkanal und Quellen/Referenzdaten im Quellenkanal; Website-Typ für Branchenprofil in den fünf Branchenkanälen. Der Bibliothekstyp wurde für die tatsächlichen Branchen-Unterordner mit NotFound abgewiesen; der Website-Typ konnte denselben vorhandenen Ordner erfolgreich verknüpfen. Sie zeigen auf den zentralen Bestand. Die Einrichtung nutzt ausschließlich vorhandene Teams-Berechtigungen und fordert keine zusätzlichen Scopes an. Die API-Konfiguration wird nach Anlage erneut gelesen; die Darstellung im Teams-Client bedarf einer gesonderten Sichtprüfung.

Risiken sind falsche Identität, Überschreiben vorhandener Dateien, scheinbare Fachfreigaben und Verwechslung von Verwaltungsgebieten mit Flurstücken. Dagegen stehen Zielprüfung, nur ergänzende Schreibzugriffe, expliziter Entwicklungsstatus und Quellenhinweise. Verwaltungsgebiete begründen weder eine Adresse-Flurstück-Zuordnung noch einen Eigentumsnachweis. Historische Quellenstände ersetzen keine vollständige Lebenszyklus-Historie.

Internes Review: Der Entwurf passt zum erweiterbaren Weltschema. Branchen bleiben Ansichten auf Module. Die vorhandenen Referenzfälle werden nicht als vollständige Branchenlösungen ausgegeben. Paketprüfung ist technische Evidenz, keine unabhängige juristische Prüfung. Für Teams wird zunächst die bestehende autorisierte Anmeldung genutzt; zusätzliche Berechtigungen werden nicht automatisch angefordert.

## Pflegequellen und tatsächlicher Übertragungsstand

Der Arbeitsbereichsvertrag (historical local source: `../../../profile/speicherziele/sharepoint/arbeitsbereiche-0.1.0.json`) beschreibt Kanäle, erste Quellen und Branchengrenzen. Der Vorbereiter (historical local source: `../../../scripts/sac8_arbeitsstand.py`) verwendet den vorhandenen Modulprüfer, erzeugt einen portablen Arbeitsstand und bindet den echten öffentlichen Download. Der Graph-Publisher (historical local source: `../../../scripts/sac8_arbeitsstand_graph.ps1`) prüft Manifest, Zielidentität, Datei-Hashes und Registereinträge; das Teams-Werkzeug (historical local source: `../../../scripts/sac8_kanaele.py`) ergänzt Kanäle und Registerkarten mit der bestehenden Anmeldung. Drei neue Schutztests (historical local source: `../../../tests/test_sac8_kanaele.py`) sperren falsche Identität, private Namenskollision und unvollständigen Kanalbestand vor jeglicher Anlage.

Übertragungsstand: 72 Dateien mit insgesamt 5.826.970 Bytes wurden in SaC8 nach erneutem Download per SHA-256 und Länge geprüft. Fünf Modulversionen stehen im Modulregister als Entwurf; AktiveStaende besitzt null Einträge. Der BKG-Download umfasst 5.512.627 Bytes; dessen eingebettete Aktualitätsdatei bestätigt 01.01.2026. Original-ZIP, Lizenztexte des Anbieters und separates Herkunftsmanifest sind vorhanden. Vier weitere Quellen sind katalogisiert, ohne einen erfolgten Datenimport zu behaupten. Zusammengefasster Nachweis (historical local source: `../../../nachweise/sac8-arbeitsraum-20261030/pruefbericht.json`).

Ausführungsabweichungen: Eine Windows-App-Pfadumleitung wurde vor Cloudzugriff durch die lokale Pfadprüfung erkannt; der reale private Manifestpfad wurde verwendet. Ein erster Teilupload endete beim SDK-Abruf einer Textdatei; die Nachprüfung verwendet anschließend den Dateidownload statt die vom SDK uneinheitlich zurückgegebene HttpResponseMessage. Ein nur ergänzender Fortsetzungslauf hat sämtliche 72 Inhalte einschließlich der zuvor vorhandenen Dateien geprüft. Vorhandene abweichende Inhalte wurden nicht überschrieben. Diese technische Prüfung begründet weder eine Leistungszusage noch eine produktive Fachfreigabe.

Abschluss: Sieben Standardkanäle, sieben zugehörige Dateibereiche und acht Registerkarten sind serverseitig geprüft. Für jede Registerkarte wurden Titel und Zieladresse nach der Anlage einzeln erneut gelesen. Im Standardkanal liegt der Kern-Einstieg; jede Branche besitzt eine eigene Einstiegsdatei und eine Registerkarte auf ihre zentrale Branchensicht. Der Quellenkanal bietet zwei getrennte Registerkarten für Quellen und Referenzdaten. Es wurden keine Kanalnachrichten versendet. Die Darstellung im Teams-Client ist nicht visuell geprüft. Die Abnahme dieses begrenzten Struktur- und Übertragungsauftrags ist bestanden; produktive Branchenabläufe und fachliche Referenzdaten-Lookups sind weiterhin offen.

Nächster Schritt: Einen kleinen Hessen-Piloten für Adresse, Verwaltungsgebiet und möglichen Flurstücksbezug definieren. Eingabe, Vorschlag, amtlicher Nachweis, Datenstand, fachliche Gültigkeit und Prüfentscheidung müssen sichtbar getrennt bleiben. Erst nach Dienst-/Lizenzprüfung und einem konkreten Referenzfall entsteht ein ausführbarer Import-/Lookup-Vertrag.
