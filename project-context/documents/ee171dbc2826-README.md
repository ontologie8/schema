<!-- Generated from rdf/knowledge.ttl; edit RDF, not this file. -->
# ontologie8/schema

## Verbindlicher lokaler Projektbetrieb (17.10.2026)

Der aktuelle Projektordner unter `C:\of\srv` ist der maßgebliche Arbeitsstand. Entwicklung, Prüfung und lokale Bereitstellung benötigen weder Git noch ein `.git`-Verzeichnis. Der Projektstamm liegt außerhalb von OneDrive; automatische Cloud-Synchronisierung und OneDrive-Dateiversionen sind für neue Änderungen nicht eingerichtet. Eine unabhängige Sicherung und Wiederherstellbarkeit sind noch nicht nachgewiesen.

Gespeicherte Ergebnisse und passende lokale Prüfungen schließen lokale Arbeit vollständig ab. Commit, Branch, Push, Pull Request, Remote-Parität, CI und Cloud-Deployment sind keine allgemeine Abschlussbedingung. GitHub/GitLab-Zugänge bleiben benutzerbezogen erhalten; Fetch, Pull, Push, PR/MR und Veröffentlichung erfolgen ausschließlich auf ausdrücklichen Auftrag. Bei einer beauftragten Veröffentlichung gelten zusätzlich die jeweiligen Sicherheits-, Fach-, Lizenz- und Providerprüfungen.

Diese Betriebsregel ersetzt frühere GitOps-, GitHub-first-, Commit-/Push- und obligatorische Hosting-Vorgaben in diesem Projekt. Historische Git-Hashes, Quellen-URLs und befristete Release-Nachweise bleiben Herkunftsnachweise; sie sind keine Voraussetzung für normale lokale Entwicklung. Fachliche und rechtliche Freigaben bleiben erhalten. Vorhandene Release-/Cloudwerkzeuge sind optionale Veröffentlichungspfade; ihre Git-gebundenen Sicherheitsprüfungen dürfen nicht als lokale Entwicklungsfreigabe umgangen werden.

Eigenständiges Projekt für ein erweiterbares Weltmodell mit versionierten Fachmodulen, Schemas und Ontologie-Projektionen. Personen, Organisationen, Gegenstände, Rollen, Vermögen und zeitliche Aussagen nutzen einen gemeinsamen Kern. Dieses Projekt führt das Fachmodell und seine Roadmap unabhängig von einer konkreten Anwendung oder Speicherplattform.

Status: Erster ausführbarer Schema-/RDF-Pilot 0.1.0; P0 weiterhin in Bearbeitung. Synthetische Auto-, Aktien- und Bekleidungsfälle prüfen denselben Modellvertrag. Es bestehen keine produktiven Speicheranbindungen.

Der allgemeine [Fachmodul-/Versionsvertrag](../../docs/de/architektur/fachmodule-und-versionen.md) bindet fünf Module und fünf Fallprofile einschließlich Erbausschlagung in ein geprüftes [Schema-/Prüfpaket 0.1.1](../../pakete/0.1.1/README.md). Exakte Versionen, Begriffsverantwortung und kanonische Prüfsummen werden offline geprüft. GitHub, SharePoint und S3 sind als Zielkennzeichen für eine portable lokale Schemaübernahme möglich.

| Einstieg | Dokument |
| --- | --- |
| Fachlicher Einstieg nach Ressort, Rolle und Aufgabe | [Zentraler Fallkatalog](ff30bf676a1e-README.md) |
| Gemeinsamer Entwicklungs- und Releaseablauf | [SDLC-Vertrag und aktueller Integrationschange](d077a150af80-gemeinsamer-sdlc.md) |
| Projekt und Board | [Projekt](../../docs/de/projekt.md) |
| Ausführbarer Pilot und lokale Prüfung | [Benutzung](../../docs/de/architektur/p0-pilot-benutzung.md) |
| Führender JSON-Vertrag | [Kernschema](../../modelle/kern/modell.schema.json) |
| Implementierung, Alternativen und Prüfplan | [Pilotspezifikation](../../docs/de/architektur/p0-schema-pilot.md) |
| Weltmodell und geplante Ordnerstruktur | [P0-Architekturentwurf](../../docs/de/architektur/p0-weltmodell.md) |
| Zeit, Historie, Bewertungen und Prognosen | [P0-Zeitvertrag](../../docs/de/architektur/zeit-und-bewertungen.md) |
| Auto, Aktien und Kleidung | [Synthetische Referenzfälle und Prüfmatrix](../../docs/de/anwendungsfaelle/zeitliche-referenzfaelle.md) |
| Erbausschlagung aus `ontology` | [Vier synthetische Fälle mit eigenem Prüfvertrag](../../docs/de/anwendungsfaelle/erbausschlagung.md) |
| Fachmodule, Profile, Versionen und Übernahme | [Allgemeiner Vertrag](../../docs/de/architektur/fachmodule-und-versionen.md) |
| Quellenbefunde, Prüfnachweise und Fortsetzung | [Ergänzender Prüfvertrag 0.1.0](87ca1cc3a709-quellenbefunde-und-pruefnachweise.md) |
| Vollständige Roadmap | [Roadmap](../../roadmap/de/personen-nachlass-roadmap.md) |
| Mehrsprachige Werte bei deutscher Pflege | [P0-Designvorgabe](../../docs/de/architektur/mehrsprachige-werte.md) |

[Agentenregeln](../../AGENTS.md), [Gantt-Index](../../roadmap/GANTT.md) und [Lizenzzuordnung](../../LICENSES/README.md).

Start: [P0 — Weltmodell und Modellgrenzen](../../docs/de/architektur/p0-weltmodell.md). Die bisherige Personen-/Nachlassplanung bleibt ein erhaltener Fachpfad.

## Dokumentationsstruktur

Die Fachdokumentation liegt unter `docs/de/`, die Fachroadmap unter `roadmap/de/`. Sprachkürzel nach ISO 639 trennen die Inhalte; gemeinsame Einstiegs- und Metadatendateien bleiben an ihren bestehenden Orten.

Bei später beauftragter Mehrsprachigkeit können zusätzliche Sprachordner mit derselben relativen Dateistruktur ergänzt werden. Aktuell wird ausschließlich Deutsch gepflegt; weitere Sprachfassungen werden nicht angelegt.

Die Sprache der Projektpflege begrenzt nicht die Datenwerte späterer Anwendungen. Sprachabhängige Werte werden von Beginn an mit BCP-47-Sprachkennzeichen und einer erweiterbaren Sammlung entworfen. Sprachunabhängige IDs, Zahlen und Codes bleiben davon getrennt; `de` bezeichnet die Sprache Deutsch, `DE` als Ländercode Deutschland. [Modellierung, Alternativen und Prüfpfade](../../docs/de/architektur/mehrsprachige-werte.md).

Prüfung mit dem verifizierten Projekt-Python: `scripts/validate_project.py`, `scripts/pruefe_pilot.py`, `scripts/pruefe_erbausschlagung.py`, `scripts/pruefe_module.py` und `python -m unittest discover -s tests -v`. [Umgebung und vollständige Befehle](../../docs/de/architektur/p0-pilot-benutzung.md).

Keine produktiven Personen-, Mandats- oder Unternehmensdaten und keine Secrets.
