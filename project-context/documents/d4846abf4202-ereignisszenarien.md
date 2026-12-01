# Quellengebundene Ereignisszenarien 0.1.0

Stand: 31.10.2026 · SM-01/SM-02/SM-03 · AGPL-3.0-or-later für Code und Vertrag, CC-BY-4.0 für Dokumentation.

## Auftrag und Scope vor Implementierung

Die in NaC abgestimmte Zielbeschreibung und der ausdrückliche Auftrag „dann leg los“ autorisieren einen kleinen lokalen MVP-Schnitt. schema führt das neutrale Fachmodell; NaC führt Akten, Speicher, Bedienung und Berechtigung. Dieser Vertrag ergänzt die bestehende Lebenswelt 0.1.0 (historical local source: `../../../profile/lebenswelt/0.1.0/vertrag.schema.json`), ohne ihre Entitäten, Aussagen oder bisherigen Finanzszenarien zu ersetzen. Nur künstliche Referenzdaten, keine Installation, Providerabfrage, Git-Aktion oder Veröffentlichung.

SM-01 verbindet unveränderte Lebenswelt-Aussagen mit Dokumentrevision, Original-SHA-256, Fundstelle, Extraktionsart und menschlichen Bestätigungsrevisionen. Die Bestätigung einer Aussage ist keine rechtliche Interpretation oder notarielle Freigabe. SM-02 ergänzt isolierte Szenarien mit benannter Baseline, expliziten Annahmeaussagen und partiell geordneten Ereignissen. SM-03 bindet deterministische Projektionen an alle Eingaben, fachlichen und Wissensstichtag sowie genaue Vertrags-, Lebenswelt-, Modul-, Workflow-, Auswerter- und Rechtsstandsangaben. Es gibt keine Erbquoten, automatische Eigentumsfolgen, Kursannahmen oder steuerliche Regeln.

## Prüfbarer Vertrag

JSON-Schema (historical local source: `../../../vertraege/ereignisszenarien/0.1.0/vertrag.schema.json`) und synthetischer Fall (historical local source: `../../../beispiele/synthetisch/ereignisszenarien/fall.json`) bilden den Austauschvertrag. Die Python-Schnittstelle in ereignisszenarien.py (historical local source: `../../../scripts/ereignisszenarien.py`) verwendet nur die Standardbibliothek:

```python
validate_case(payload: dict) -> list[str]
project_scenario(payload: dict, scenario_id: str, effective_at: str, known_at: str) -> dict
sha256_json(value) -> str
```

Eine leere Fehlerliste bedeutet technische Vertragsgültigkeit. Ungültige Projektionseingaben führen zu ValueError. Das Modul liest nur lokale, mitgelieferte Vertragsdateien und schreibt weder Daten noch Zustand. Die JSON-Kanonisierung verwendet UTF-8, sortierte Objektschlüssel, keine zusätzlichen Leerzeichen und keine NaN-/Infinity-Werte. Listenreihenfolgen bleiben Teil des Eingabedokuments. Der Ergebnis-Hash umfasst die gesamte Projektion ohne sein eigenes Hashfeld.

Der Umschlag enthält `version`, `id`, `revision`, `lebenswelt`, `dokumentrevisionen`, `quellenbefunde`, `aussagebindungen`, `bestaetigungen`, `baselines`, `szenarien` und `versionen`. Eine Baseline nennt `id`, `revision`, `lebenswelt_sha256`; ihr Hash bindet die vollständige vorhandene Lebenswelt. Szenarien nennen die Baseline-ID, eigene Revision/Erfassungszeit, explizite Annahmeaussagen nach dem Lebensweltvertrag und Ereignisse mit bestehenden Typ-/Personenreferenzen, Tages-/Jahres-/unbekannter Zeit und Aussage-IDs. Annehmen bleibt ein eigener Modus; bestehende Fakten werden weder geändert noch ersetzt.

Jede Bestätigung nennt Aussage-ID, bestätigte Quellenbefund-IDs, menschliche Prüferreferenz, Wissenszeit und optional ersetzte Bestätigungs-ID. Pro Aussage entsteht eine unverzweigte zeitlich fortschreitende Revisionskette mit Status `bestaetigt`, `verworfen`, `offen` oder `bestritten`. Eine spätere Rücknahme wirkt erst ab ihrer Erfassung. Maschinenextraktion erzeugt selbst keine Bestätigung. Bestätigungen müssen die vollständige aktuelle Befundbindung der Aussage nennen. Quellenbefunde binden Dokumentrevision und Fundstelle; die Originalbytes bleiben in der nutzenden Anwendung. Der technische Vertrag prüft Hashform und Referenzen, keine Echtheit oder Originalbytes, die ihm nicht vorliegen.

Ereigniszeit ist `{praezision: tag, wert: YYYY-MM-DD}`, `{praezision: jahr, wert: YYYY}` oder `{praezision: unbekannt, wert: null}`. Ein genaues Datum vor einem anderen begründet zeitliche Ordnung. Gleicher Tag und überlappende Jahresintervalle begründen keine Ordnung. Explizite Kanten `vor`/`nach` sind streng und müssen zeitlich erfüllbar sein; Zyklen und unvereinbare Intervalle werden zurückgewiesen. Eine ID-Sortierung dient nur stabiler Ausgabe. Das Ergebnis nennt ungeordnete Paare ausdrücklich. Ohne Fachregel bleibt ein Konflikt mehrerer Aussagen erhalten. Ein nach sicher früherem Tod liegendes Ereignis mit derselben beteiligten Person erzeugt den neutralen offenen Prüfpunkt `lebensereignis_nach_tod` (`fachlich_zu_pruefen`, Personen-/Ereignisreferenzen und Modus). Dies ist keine automatische Unmöglichkeits- oder Rechtsbehauptung: Geburt nach Tod eines Elternteils bleibt zulässig. Überlappende Jahresintervalle begründen keine Todespriorität. Bestehende Todesereignisse werden nur mit eigens menschlich bestätigten Todesaussagen berücksichtigt.

Die fachliche Projektion enthält bestehende Aussagen nur mit am Wissensstichtag sichtbarer menschlicher Bestätigung. Bestätigte Aussagen mit unbekannter fachlicher Gültigkeit erscheinen gesondert. Später erfasste Aussagen, Quellenbefunde, Bestätigungen, Szenarien und Annahmen werden nicht als früheres Wissen ausgegeben. Ein Jahresereignis ist vor seinem Jahresbeginn zukünftig, innerhalb des Jahres zeitlich offen und ab Jahresende sicher eingetreten; ein unbekanntes Datum bleibt offen. Die resultierenden Annahmen bleiben hypothetisch. Explizite Reihenfolge kann eine offene Ereigniswirkung begrenzen; sie erzeugt kein erfundenes Datum.

## Alternativen und Designreview

Ein zweites NaC-Personen-/Vermögensmodell wird verworfen: bestehende stabile IDs und Lebenswelt-Aussagen werden direkt übernommen. Die Erweiterung der bestehenden P0-Wertfaktor-/Kursannahmenszenarien wird verworfen, weil deren Rechenvertrag einen anderen Umfang hat. Eine totale Sortierung nach ID, gleichem Jahr oder Eingabereihenfolge wird verworfen; partielle Ordnung erhält Nichtwissen. Rückschreiben von Szenarien in den Baseline-Bestand wird verworfen, weil es Historie und A/B-Isolation verletzt.

Plan → internes Review → Korrektur: Zunächst diese Spec und eine konkrete Fixture an die NaC-Koordination geben, insbesondere Wissenszeit, Quellenbindung und partielle Ordnung reviewen. Danach Vertrag, reine Python-API und unabhängige positive/negative Erwartungsfälle implementieren. Implementierung → Review → Korrektur: Historie, unklare Reihenfolge, fehlerhafte Referenzen, Zyklen, Isolation und Reproduzierbarkeit gezielt prüfen; anschließend bestehende Lebenswelt-/Finanztests und Projekt-/RDF-Validatoren ausführen. Der interne technische Review ist keine unabhängige juristische Fachfreigabe.

Risiken: Hashbindung ist kein Authentizitätsbeweis; eine Prüferreferenz ist keine Authentifizierung. Eine Anwendung muss Zugriff, menschliche Bestätigungsaktion und revisionssichere Speicherung selbst durchsetzen. Rechtsstand und Versionen sind gebundene Angaben und lösen keine Rechtsprüfung aus. Unbekannt, bestritten, widersprüchlich, nicht ausgewertet und hypothetisch werden getrennt ausgegeben. Produktive Freigabe und neue Branchenprofile sind außerhalb des Umfangs.

## Abnahme

| ID | Erwartung |
| --- | --- |
| ES-01 / SM-01 | Dokument-, Befund-, Aussagen- und Prüferreferenzen sowie Hashbindung schließen; falsche Referenzen ablehnen. |
| ES-02 / SM-01 | Bestätigung/Rücknahme historisch am Wissensstichtag auswerten; spätere Korrektur ändert frühere Abfrage nicht. |
| ES-03 / SM-02 | Tod, Heirat, Nachkommen, Insolvenz und Börsengang als neutrale Typen; keine daraus abgeleiteten Rechts- oder Zahlenfolgen. |
| ES-04 / SM-02 | Gleicher Tag/Jahr und unbekannte Reihenfolge bleiben offen; gerichtete Zyklen und zeitlich unmögliche Abhängigkeiten ablehnen. |
| ES-05 / SM-02 | Änderung an Szenario B ändert Projektion A und ursprüngliche Lebenswelt nicht; Ergebnisse sind unabhängige Kopien. |
| ES-06 / SM-03 | Dokument-/Aussagen-/Baseline-/Szenario- und Versionsbindung sowie beide Stichtage erscheinen am Ergebnis; gleiche Eingabe ergibt gleichen Hash. |
| ES-07 | Bestehende P0-Finanz- und Lebensweltfälle bestehen unverändert; lokale Struktur-/Link- und RDF-Prüfungen bestehen. |

## Ergebnis und nächster Schritt

Status: Vertrag, Standardbibliotheks-API und synthetischer Referenzfall sind lokal implementiert und technisch geprüft. 52 neue Testmethoden bestehen; zusätzlich bestehen 36 bestehende P0-Finanz-/RDF-Pilottests, 44 Lebenswelt-/Referenzpilottests und 26 Quellen-/Prüfnachweistests (158 gezielte Tests). Ein erster vollständiger Discover-Lauf überschritt das 60-Sekunden-Kommandolimit ohne vorherigen Fehler; dies ist kein Beleg eines vollständigen Gesamtdurchlaufs. RDF-Validierung und Vorschau stimmen überein; die Projekt-/Linkprüfung besteht.

Implementierungsreview → Korrektur: Der unabhängige Originalbytes-Vergleich fand eine Windows-Zeilenendenabweichung im synthetisch vorab berechneten Dokumenthash; die Fixture bindet nun die tatsächlichen unveränderten Dateibytes. Ein Randfallreview fand, dass ein unbestätigter Korrekturvorschlag eine bestätigte Aussage verdrängen könnte. Drei zusätzliche historische Tests sichern die Korrektur: Erst menschliche Bestätigung supersediert Vorgänger; die spätere Rücknahme einer Korrektur reaktiviert Vorgänger nicht automatisch. Erhaltene gültige Sprachkennzeichen des bestehenden Lebensweltvertrags sind zusätzlich geprüft. Gleiches Datum mit ausdrücklich bekannter Reihenfolge ist innerhalb des Tages zulässig; daraus wird kein genauerer Zeitpunkt erfunden.

Die Standardbibliotheksprüfung deckt die im fest gebundenen Vertrag verwendeten Strukturregeln und semantischen Querverweise ab. Sprachkennzeichen werden syntaktisch einschließlich bestehender grandfathered Kennzeichen geprüft; eine vollständige dynamische IANA-Registerprüfung führt sie nicht aus. Der unabhängige Test prüft Fixture und Rückwege zusätzlich mit den bereits vorhandenen JSON-Schema-/Lebensweltbibliotheken. Original-SHA-256 und Prüferreferenzen sind Bindungen, keine Signatur-, Identitäts- oder Authentizitätsprüfung.

Lokaler Prüfnachweis (historical local source: `../../../nachweise/ereignisszenarien-20261031/pruefbericht.json`) sowie erhaltene Projektion A (historical local source: `../../../nachweise/ereignisszenarien-20261031/projektion-A.json`) und Projektion B (historical local source: `../../../nachweise/ereignisszenarien-20261031/projektion-B.json`) binden Code, Verträge, Fixture und erwartete Ergebnisse. Zum Wiederholen:

```powershell
.\.venv\Scripts\python.exe -B -m unittest discover -s tests -p test_ereignisszenarien.py
.\.venv\Scripts\python.exe -B scripts/validate_project.py
.\.venv\Scripts\python.exe -B scripts/rdf_project.py validate
.\.venv\Scripts\python.exe -B scripts/rdf_project.py preview
```

Nächster Schritt: NaC konsumiert diesen neutralen Vertrag im durchgängigen synthetischen Dokument-/Bestätigungs-/Szenariofluss. Echte Dokumentaufnahme, Authentisierung, revisionssichere Speicherung, Anwendungsfreigaben und eine neue Modul-/Paketaktivierung bleiben eigene Anwendungsschritte.
