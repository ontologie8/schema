<!-- Erzeugt aus vertraege/sdlc/0.1.1/vertrag.ttl und register/integrationsrelease-2026-11-05.ttl durch scripts/sdlc.py; RDF-Quellen bearbeiten. -->
# Gemeinsamer Entwicklungs- und Releasevertrag

Version 0.1.1 · Vorbereitet; Freigabe durch den Projektowner offen · CC-BY-4.0

Führender RDF-Vertrag (historical local source: `../../../vertraege/sdlc/0.1.1/vertrag.ttl`) · Change-Datensatz (historical local source: `../../../register/integrationsrelease-2026-11-05.ttl`) · Erzeugtes Ist-Manifest (historical local source: `../../../nachweise/sdlc-2026-11-03/ist-manifest.json`)

Präzisierung des gemeinsamen lokalen Vertrags nach Nutzerentscheidung vom 5. November 2026: Einpersonenbetrieb mit menschlicher Owner-Freigabe; kein verpflichtendes Vier-Augen-Prinzip. Technische und Securitynachweise bleiben erforderlich.

## Auftrag und Design vor weiterer Implementierung

Eine gemeinsame Modell- und Versionskette, ein Change-/Release-Datensatz und ein Integrationsverantwortlicher pro Änderung. Chats sind Arbeitskanäle; führend sind dieser Vertrag und der gebundene Change-Datensatz.

Dieser Schritt liefert ausschließlich lokale Vertrags- und Releaseplanung mit erzeugten Ansichten. Keine produktive Registrierung, Migration, Aktivierung, Dienst- oder Berechtigungsumstellung.

Ein weiterer Workflowserver oder getrennte SDLC-Handbücher je Projekt würden konkurrierende Pflegequellen schaffen. Gewählt wird ein kleiner gemeinsamer RDF-Vertrag über den vorhandenen Komponenten und Verträgen.

Komponentenlieferung kann mit Gesamtabnahme verwechselt werden; Codeaktivierung kann ältere noch nicht aktivierte Regeländerungen mitnehmen; ein gültiger Transporttest beweist keine Last- und Recoveryfähigkeit des großen Bestands.

## Gemeinsame Festlegungen

**Eine Führung und exklusive Dateizuständigkeit.** editor8 führt Integration und Autorenbackend; schema führt die gemeinsamen Verträge; pc-setup liefert DB-Betrieb, Releaseadapter und lesenden Regel-MCP. Pro Change genau ein Integrationsverantwortlicher und ein Gesamtstatus. Komponenten dürfen nach gebundenem Vertrag parallel liefern; jede zu ändernde Datei hat genau einen Schreibverantwortlichen. Zwei Agenten schreiben niemals gleichzeitig dieselbe Quelle. Schnittstellenänderungen werden vor Implementierung gemeinsam abgestimmt.

**Vertrag und Abnahme vor Implementierung.** Vor Implementierung werden Ziel, Scope, Owner, AC-IDs, Risiken, Alternativen, Abhängigkeiten und Prüfplan festgehalten und fachlich geprüft. Vertragsänderungen erhalten zuerst eine neue Version mit Kompatibilitätsentscheidung; bestehende veröffentlichte Fassungen bleiben unverändert. Der Change bindet exakte Versionen, Artefakte und Prüfsummen; kein latest und kein beweglicher Zweig als Inhaltsnachweis.

**Getrennte Releasezustände.** Vorbereitet bezeichnet lokal prüfbare Artefakte und Plan; veröffentlicht einen nachgewiesenen unveränderlichen Ablagestand; scan-verifiziert einen dem richtigen Asset, Repository und Artefakt zugeordneten Securitynachweis; aktiviert einen überprüften Laufzeitbeleg; abgenommen den gemeinsamen Ende-zu-Ende-Nachweis mit dokumentierter menschlicher Entscheidung des Projektowners. Veröffentlichung, Scan, Aktivierung und Abnahme sind eigene Gates. Ein veröffentlichter Bestandteil setzt keinen anderen Zustand automatisch.

**Freigaben im konkreten Umfang erhalten.** Der Change hält Erteilenden, Zeitpunkt beziehungsweise Beleg, Zielartefakt und konkreten Umfang einer Freigabe fest. Eine bereits erteilte Freigabe wird für denselben Umfang nicht wiederholt angefordert. Ein Pushauftrag aktiviert keine Regeln und erlaubt keine anderen Modelle, Identitäten oder Repositories. Offene Freigaben bleiben als offene Gates sichtbar; unabhängige Planung geht weiter. Agenten und automatische Tests erteilen sich keine eigene fachliche, Security- oder Betriebsfreigabe.

**Lokaler Betrieb und bestehende Releaseautorität.** editor8 und schema haben derzeit kein .git; lokale Versionen und Datei-/Inhaltshashes binden ihre Artefakte. Keine Git-Initialisierung oder Veröffentlichung wird daraus abgeleitet. Ein später ausdrücklich gewählter Provider bleibt projektspezifisch. Für genehmigte pc-setup-Releases gilt weiterhin GitLab origin/main und für wirksame Regeln der ausdrücklich aktivierte genehmigte Stand. Arbeitsfassung, Analysevorschlag und aktive Fassung sind getrennte Zustandsbezüge derselben nachweisbaren Modellkette.

**Gemeinsame Integration und Security.** Ein Change verwendet eine gemeinsam benannte isolierte Integrationsumgebung mit gebundenen Software-/Vertragsständen und geschütztem Datenpfad. Schwere CPU-, DB- und Browserläufe werden zeitlich abgestimmt; Fristen werden nicht stillschweigend verlängert. AIVO wird ausschließlich über den vorhandenen MCP-Zugang genutzt. Das AIVO-Sicherheitsportal darf weder mit Edge noch mit einem anderen Browser geöffnet oder bedient werden; auch MCP-Fehler erlauben keinen Browser-Fallback. Das Öffnen und Prüfen des Editors im Browser ist im Rahmen eines beauftragten Security-Audits erlaubt. Die Einschränkung betrifft das AIVO-Sicherheitsportal und begründet kein allgemeines Browser-Verbot für Security-Audits. Falsche Asset-/Repositoryzuordnung sperrt scan-verifiziert und Securityabschluss. Technische Prüfungen und ein artefaktgebundener Securitynachweis bleiben erforderlich. Die menschliche Freigabe erteilt der Projektowner; ein zweiter Mensch wird nicht verlangt. Bereits beauftragte Scans dürfen nach korrekter Assetzuordnung über MCP im vorhandenen Nutzerkontext laufen. Assetreparatur benötigt passende Berechtigung; zusätzliche formale Unternehmensfreigaben gelten nur, soweit bestehende Richtlinien sie tatsächlich verlangen.

**Bestandsschutz und sichere Umschaltung.** Ein Releasekoordinator führt Manifestprüfung, Schreibpause, konsistente Sicherung, Wiederherstellungsprobe, abgestimmten Komponenten-/Bindungswechsel und Rücklesen aus. Backup umfasst Graphbestand, aktive Regelbelege, Konfiguration und gerätegebundene Metadaten; Schlüsselwerte werden nicht ins Manifest aufgenommen. CLI-Backup oder Dateikopie neben einem schreibenden Store ist kein stillschweigend zulässiger Sicherungsweg. Ohne nachgewiesenen sicheren Rückweg bleibt das Gate offen. Kein automatischer Rückfall auf einen ungeschützten DB-Port; bei unklarem Zustand Autorenbetrieb anhalten und Bestand erhalten.

**Vertrag ist noch keine technische Durchsetzung.** Diese erste Fassung erzeugt und prüft Dokument- und Manifestansichten. Projektstarter, Regeldienst, CI und Releasewerkzeuge erzwingen diesen SDLC noch nicht automatisch. Fehlende Bindungen werden als eigene Gates geführt. Technischer HMAC-Cutover und Migration/SingleWriter sind getrennte Changes; Architekturannahmen werden nicht durch einen Transporttest abgenommen. Abschluss erst nach gemeinsamem Ende-zu-Ende-Beleg.

**Menschliche Freigabe im Einpersonenprojekt.** Verbindliche Nutzerentscheidung vom 5. November 2026: In diesem Einpersonenprojekt darf der Projektowner eigene und durch Codex unter seinem Konto erstellte Änderungen selbst prüfen und freigeben. Autor-, Committer-, Prüfer- und Übernehmerrollen dürfen von derselben berechtigten Person wahrgenommen werden. Es gibt kein verpflichtendes Vier-Augen-Prinzip und keine daraus abgeleitete Pflicht zur Aufnahme einer weiteren Person. Bots, Agenten und automatische Tests ersetzen die menschliche Freigabe nicht. CI, AIVO, exakte Artefaktbindung, Begründung und Audit bleiben erhalten. Bereits erteilte Freigaben bleiben im ausdrücklich bestätigten Umfang gültig.

## Phasenvertrag

| Phase | Verantwortlich | Eingang | Ergebnis | Sperrgrund |
| --- | --- | --- | --- | --- |
| 1. Auftrag und Change | Integrationsführung editor8 | Nutzerauftrag und aktueller Bestand | Ein Change mit Ziel, Scope, Owner, ACs und Dateizuständigkeit | Unklarer Umfang oder konkurrierende Zuständigkeit |
| 2. Vertrag und Planreview | schema; technischer Komponentenreview durch pc-setup | Change und betroffene Verträge | Versionierter Vertrag, Ist-/Zielmanifest und vorab reviewter Prüfplan | Unaufgelöster Versionskonflikt oder fehlender technischer Prüfbeleg |
| 3. Abgegrenzte Komponentenlieferung | Je Dateisatz der benannte Komponentenverantwortliche | Reviewter Vertrag und exklusive Dateizuordnung | Lokal vorbereitete Artefakte, Prüfsummen und passende Tests | Schnittstellendrift, gleichzeitiger Quellenzugriff oder fehlender Nachweis |
| 4. Gemeinsame Integration | Releasekoordinator editor8; pc-setup liefert Betrieb | Genau gebundene Komponenten und isolierte Umgebung | Kompatibilitäts-, Last-, Konflikt- und Recoverybelege | Protokollabweichung, unbekanntes DB-Format oder ungeprüfter großer Bestand |
| 5. Veröffentlichung | Komponentenverantwortlicher mit konkretem Nutzerauftrag | Geprüfter Artefaktstand und Veröffentlichungserlaubnis | Hashgebundener lokaler Stand oder beauftragter Providerbeleg | Fehlende Erlaubnis oder abweichender Inhalt; kein Hostingzwang |
| 6. Unabhängiger Securitynachweis | Vorhandener berechtigter MCP-Nutzerkontext; unabhängiger Scan-/Reviewnachweis | Artefakt, korrektes Asset/Repository und Reviewbelege | Explizit scan-verifiziert mit Commit-/Hashbezug | Falsche Assetzuordnung, fehlender Scan oder offener Sperrbefund |
| 7. Geordneter Cutover | Ein Releasekoordinator; Ausführung pc-setup und editor8 nach Plan | Geklärte Gates, konkrete Freigabe, Backup und sicherer Rückweg | Gepaarter Gateway-/Clientwechsel mit überprüftem Laufzeitmanifest | Ungeklärter Regelinhaltwechsel, fehlende Sicherung oder fehlende Freigabe |
| 8. Gemeinsame Abnahme | Projektowner; Koordinator sammelt technische Belege | Aktivierungsbeleg und vollständiger Ende-zu-Ende-Nachweis | Gemeinsamer Abnahmebeleg für genau dieses Manifest | Offene Security-/Bestands-/Rechtegates oder fehlende dokumentierte Owner-Entscheidung |

## Gebundene bestehende Verträge

- Lebenszyklus 1.0.0 (historical local source: `../../../vertraege/lebenszyklus/1.0.0/vertrag.json`)
- Eingangsverwaltung 1.0.0 (historical local source: `../../../vertraege/eingangsverwaltung/1.0.0/vertrag.json`)
- [Module und Versionen 0.1.0](../../vertraege/module/0.1.0/vertrag.schema.json)
- Prüfnachweise 0.1.0 (historical local source: `../../../vertraege/pruefnachweise/0.1.0/vertrag.schema.json`)

## Aktueller Change INT-2026-11-03-01

Geschützten DB-Transport und Editor-Client gemeinsam umstellen, vorhandene Modellköpfe, Rollen und die aktive pc-setup-Regelfassung unverändert erhalten.

Gesamtstatus: **Vorbereitet**. Owner/Releasekoordinator: editor8-Integrationsführung. Lokaler Vertrag/Releaseplan jetzt; technischer Cutover erst nach geklärten Gates. Kein SingleWriter-/Migrationsausbau in diesem Change.

Beobachtungsstand: 2026-11-03; technische Lesebelege und pc-setup-Abstimmung, kein neuer Providerabruf. Technischer Review: pc-setup-Komponentenreview: keine Widersprüche zum Betriebs-/Freigabevertrag; technischer Dokumentreview, keine Produktiv-, Fach- oder Unternehmensfreigabe.

**Manifesttyp:** Datierter Ist-/Planstand; noch kein eingefrorener vollständiger Releasekandidat. Vor Cutover müssen die gewählten Pakete und Abhängigkeiten vollständig hashgebunden und eingefroren sein.

| Owner | Exklusiver Dateisatz |
| --- | --- |
| editor8-Integrationsführung | schema/vertraege/sdlc/0.1.1/vertrag.ttl; schema/register/integrationsrelease-2026-11-05.ttl; zugehörige Ansichterzeugung; schema-Projekteinstiege; editor8-SDLC-Referenz |
| pc-setup | pc-setup/docs/editor8-coordination-2026-11-03.md: ausschließlich Zuständigkeit und Referenz; pc-setup-Betriebs-/Releasekomponenten nach getrennt zugeordnetem Arbeitspaket |

## Ist- und Komponentenmanifest

| Komponente | Stand / Hash | Status | Beleg |
| --- | --- | --- | --- |
| pc-setup-software | 7df0cb65193e5bc6fe89e84ab5ea686f313a5d63 | veröffentlicht | pc-setup meldet ausdrückliche Pushfreigabe, frischen Abgleich und GitLab-MCP-Bestätigung; keine Aktivierung |
| editor8-hmac-client | ca13769099c823a0a1933191bfa7f0cd273ed6a4560a3ba9d7f574b094f80ad9 | vorbereitet | editor8/.runtime/graph-auth-client-readiness.json; 20 Transportfälle, nativer isolierter Gatewaytest und zusätzlicher Proxytest |
| schema-sdlc | 0.1.1 | vorbereitet | Dieser lokale RDF-Vertrag und sein geprüfter Change-Datensatz; kein Remote eingerichtet |

| Bezug | Wert | Nachweis / Grenze |
| --- | --- | --- |
| aktiver_pc_setup_commit | 4dddb34dfe6056c7d14d62461f49955b53fba731 | Regel-MCP-Lesestand |
| aktiver_regel_dateihash | 46e6fa09a752bd80a61577cf4794881747fccebb26866395ba5087efea0e5051 | Regel-MCP sourceHashes/rdf/knowledge.ttl |
| neuer_nicht_aktivierter_regel_dateihash | c8fdc3bf2b704bb9c70873d6c10a57986487c02f17c9f4c2aa80bff14329fc5d | genehmigter neuerer Commit; Bronze-Eingang analysiert, nicht übernommen |
| editor_modell | 126837b543122d9a1a971b9625e10f91 | pc-setup · Entwurf · Bronze |
| editor_modellrevision | 17 | letzter schreibfreier Bestandsvergleich |
| editor_inhaltshash | 7f4b17dbbef2e81bcc494cb8832a131e4012ba24ac668fbaf87f9dcd2f427043 | workbench_lifecycle.content_hash: Aussagen und gebundene Abhängigkeiten, ohne Lifecycle-Kopfzeiger |
| editor_graphkopf | urn:editor8:repository:bc03124f06c5c31e3947f3c7ce934e34:commit:4d1f9fa019b213b5ac078d1450a33f4b5f175cb4 | vorher/nachher identisch |
| db_engine_format | Oxigraph 0.5.13 / persistenter RocksDB-Store; kein Formatwechsel geplant | Physischer Formatmarker nicht gesondert erhoben; Recovery-Nachweis bleibt Gate |
| lokale_projektion | SQLite; Graphbindung schemaVersion 1; aus Oxigraph wiederherstellbar | Anwendungs-Tabellenstand vor Cutover exakt zu binden |
| transport | pc-hmac-v1; pc-request-v1 / pc-response-v1; 64 MiB Anfrage, 512 MiB Antwort | isolierte Kompatibilitätsprüfung bestanden; produktive Bindung weiterhin Legacy |
| hashverfahren | Dateibytes: SHA-256. Modell: workbench_lifecycle.content_hash (Aussagen plus Abhängigkeiten). Graphkopf: atomare Commitkennung. Kein Gleichsetzen dieser Nachweise. | Hashverfahren und Implementierungsartefakt im Kandidaten unveränderlich binden |

## Nicht aktivierte Regeländerungen

Aktiv: `46e6fa09a752bd80a61577cf4794881747fccebb26866395ba5087efea0e5051`. Neuer Eingang: `c8fdc3bf2b704bb9c70873d6c10a57986487c02f17c9f4c2aa80bff14329fc5d`.

Lokaler Vergleich der unveränderlichen Git-Blobs 4dddb34:rdf/knowledge.ttl und 7df0cb6:rdf/knowledge.ttl: 2010 gemeinsame, 5 entfernte und 15 hinzugefügte RDF-Aussagen. Betroffen sind die Regel „GitLab-main mit fehlerfreiem AIVO-Scan abschließen“, ihr neuer Entscheidungs-/Auftragsbeleg und das Provider-Playbook. Inhaltlich neu sind commitgebundener AIVO-Scan nach beauftragtem finalem Main-Push/Merge, Prüfung der aktuellen Asset-/Projektzuordnung und die Sperre des Abschlusses bei fehlendem, fehlerhaftem oder widersprüchlichem Scan. Das ist eine echte Regeländerung; sie bleibt in diesem technischen Change unaktiviert.

Die neuere Fassung bleibt analysierter, nicht übernommener und nicht aktivierter Eingang. Technischer Cutover erhält 46e... und den aktiven Versionsbezug. Ein normaler Code-/Regelrelease auf 7df... könnte c8f... mitaktivieren und ist deshalb nicht pauschal zulässig.

PC-setup muss vor Umschaltung eine geprüfte Trennung von Softwarestand 7df... und Autoritätsstand 4dd... nachweisen oder einen gesondert reviewten Sicherheitskandidaten mit exakt altem Regelinhalt liefern. Eine beabsichtigte Aktivierung von c8f... braucht einen eigenen fachlichen Change und konkreten Auftrag.

## Offene Abnahmegates

| Gate | Owner | Status | Benötigtes Ergebnis | Sperrgrund |
| --- | --- | --- | --- | --- |
| G-VERTRAG | schema / technischer pc-setup-Review | offen | Vertrag und Plan auf Widersprüche geprüft; ACs vor weiterer Implementierung bestätigt | pc-setup-Komponentenreview liegt vor; konkrete menschliche Plan-/Abnahmeentscheidung des Projektowners ist nicht durch einen Agentenreview ersetzt. |
| G-KANDIDAT-MANIFEST | Integrationsführung editor8 mit Komponentenverantwortlichen | offen | Tatsächlich gewählte schema-/Vertrags-/Editorpakete und transitive Abhängigkeiten vollständig durch überprüfbare Artefakthashes gebunden; Manifest danach eingefroren | Der datierte Ist-/Planstand enthält noch keinen vollständigen unveränderlichen Editor-/Schema-Releasekandidaten; Versionsnamen oder bewegliche Pfade allein reichen vor Cutover nicht. |
| G-REGELPIN | pc-setup Releaseadapter | blockiert | Securitysoftware ohne unbeabsichtigten Wechsel von Regelhash 46e... und aktivem Versionsbezug | Bisheriger Releasepfad koppelt Code und Regelquelle; sichere Trennung nicht abgenommen |
| G-AIVO | pc-setup über AIVO-MCP; Assetreparatur durch passend Berechtigten | blockiert | Scan für richtiges Repository und genau gelieferten Commit | Assetquelle GitLab 545835 statt aktueller Projekt-ID 660113; kein scan-verifiziert und kein Securityabschluss |
| G-LAST-RECOVERY | Integrationsführung editor8 mit pc-setup-Betrieb | offen | Großer Autorenbestand, Fristen, Parallelzugriffe und Wiederanlauf im isolierten gemeinsamen Aufbau geprüft | Kleine Gatewaytests ersetzen weder reale Last noch Recovery des großen Bestands |
| G-BACKUP-ROLLBACK | pc-setup-Betrieb | offen | Konsistente Sicherung und getesteter sicherer Rückweg zu genau gebundenen Beständen | Aktuelle gemeinsame Sicherung/Wiederherstellungsprobe für Cutover fehlt; kein automatischer ungeschützter Listener als Rückweg |
| G-CUTOVER-AUFTRAG | Releasekoordinator mit Nutzer | offen | Konkreter autorisierter Gateway-/Client-/Bindungswechsel | Main-Pushfreigabe deckt keine produktive Aktivierung oder anderen Regelinhalt ab |
| G-E2E | Projektowner | offen | Ein gemeinsamer Abnahmebeleg für Manifest, Bestandsschutz, Rechte und tatsächlich aktivierten Laufzeitstand | Produktiver gemeinsamer Ende-zu-Ende-Nachweis fehlt |
| G-DURCHSETZUNG | Integrationsführung / pc-setup-Regeldienst | offen | Projekt-Einstiege und Releasewerkzeuge lesen beziehungsweise prüfen den versionierten Vertrag | Heute Dokument-/Modellvertrag mit lokalem Validator; keine technische Start- oder Release-Gatebindung installiert |

## Vorhandene Freigaben und Grenzen

| Umfang | Stand | Beleg |
| --- | --- | --- |
| Lokale SDLC-Vertragsfassung, Change und Referenzen | beauftragt | Nutzerauftrag über pc-setup-Abstimmung |
| pc-setup Main-Push des Commits 7df0cb6... | erteilt und ausgeführt | Explizite Nutzerfreigabe und pc-setup-Veröffentlichungsmeldung; nicht erneut anfordern |
| Gemeinsame produktive Umschaltung, Modellübernahme oder Aktivierung anderer Regeln | nicht durch diese Lieferung freigegeben | G-CUTOVER-AUFTRAG und G-REGELPIN bleiben offen |
| Bereits beauftragter AIVO-Scan über vorhandenes MCP nach korrekter Assetzuordnung | Auftrag bleibt im konkreten Umfang gültig | Kein neuer pauschaler persönlicher Security-Freigabeprozess. Assetreparatur braucht passende Rechte; zusätzliche formale Freigabe nur soweit eine bestehende Richtlinie sie tatsächlich verlangt. |

## Geordneter Cutover und ein Ende-zu-Ende-Nachweis

1. Istmanifest und Regeldiff reviewen; Scope und Dateizuständigkeit festhalten. Noch keine Regelübernahme.
2. Gemeinsame isolierte Integration mit gebundenen Komponenten, großem kontrolliertem Bestand und abgestimmtem Lastfenster prüfen; vorab Fristen und Erfolgskriterien festlegen.
3. Asset-/Securitygate, Regelpin, technische Prüfbelege und konkrete Owner-Umschaltfreigabe klären. Bestehende passende Freigaben weiterverwenden.
4. Schreibpause; konsistente Sicherung von DB, Bindungen, aktiven Regelbelegen und lokalen Metadaten erzeugen und Wiederherstellung prüfen. Keine Hot-Kopie eines schreibenden Stores.
5. Nach genehmigtem Plan alten DB-Eigentümer kontrolliert beenden, geschützten Transport am gleichen Datenpfad starten, bestehende Arbeitsraumkennungen erhalten und Editorbindung/-client passend laden.
6. Aktiven Regelhash 46e..., aktiven Versionsbezug 4dd..., Modellrevisionen und Graphköpfe zurücklesen; Editor und MCP auf identische Bestände prüfen. Unklarer Zustand hält Autorenbetrieb an.
7. Gemeinsamen Abnahmebeleg durch Projektowner festhalten; offene Security- oder Bestandsfragen bleiben offen. Kein automatischer Rückfall auf ungeschütztes HTTP.

Ein Szenario verfolgt dieselbe Manifestfassung: parallele Mensch-/MCP-Bearbeitung, Konflikt und Rechteprüfung in der isolierten Kopie; vollständiger großer Wiederaufbau/Recovery; anschließend ausdrücklich genehmigter technischer Produktivcutover mit ausschließlich lesender Bestandsabnahme und unverändertem aktiven Regelinhalt. Das ist keine Produktiv-Testregel und keine Abnahme des späteren SingleWriter-Ausbaus.

## Abnahmekriterien

- **SDLC-01**: Eine führende RDF-Vertragsfassung und ein gemeinsamer Change; Ansichten reproduzierbar
- **SDLC-02**: Komponenten, Verträge, Hashverfahren, Modellrevision, DB-Format und aktive Regeln im Manifest gebunden
- **SDLC-03**: Technischer Review, exklusive Dateizuständigkeit und konkrete Freigabeumfänge dokumentiert
- **SDLC-04**: Veröffentlichung, Securityscan, Aktivierung und Gesamtabnahme getrennt nachgewiesen
- **SDLC-05**: Großer Bestand und sicherer Backup-/Rollbackweg in gemeinsamer Integration geprüft
- **SDLC-06**: Technischer Cutover bewahrt alte Regelbytes, aktive Modellbezüge und Datenköpfe
- **SDLC-07**: Ein gemeinsamer Ende-zu-Ende-Beleg bindet genau das aktivierte Manifest
- **SDLC-08**: Dokumentierter Prozess und tatsächlich installierte Gatebindung werden getrennt ausgewiesen

## Nächster Schritt

Der pc-setup-Komponentenreview liegt vor. Als nächster begrenzter Change hat die ausführbare Manifestprüfung und Projekt-/Regeldienst-Einstiegsbindung Vorrang vor weiteren produktiven Integrationsänderungen. Regelpin, Assetzuordnung, großer Last-/Recovery-Nachweis, Backup und konkreter Cutoverauftrag bleiben offen.

- Priorität 1 · INT-2026-11-03-03: Technische Bindung des reviewten SDLC-Vertrags an Projekt-Einstiege und Releaseprüfungen. Stand: begrenzt nach Vertragsreview zu planen; noch nicht installiert.
- Priorität 2 · INT-2026-11-03-02: Migration und exklusive fachliche Schreibhoheit des Editorbackends mit eigener Agentenidentität und allgemeiner Änderungsbenachrichtigung. Stand: separat zu planen; nicht in dieser Lieferung umgesetzt.

Lokale Prüfung/Ansichten: `python scripts/sdlc.py --check` beziehungsweise `--apply`. Dieser Befehl führt keine Gates oder Releases aus.
