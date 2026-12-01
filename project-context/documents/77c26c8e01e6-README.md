# schema: lokale RDF-Pflege

Quelle: [knowledge.ttl](e65a48390d9e-knowledge.ttl). Feste Ansichten: output-paths.json (historical local source: `output-paths.json`). Ursprüngliche Prüfsummen: migration-baseline.json (historical local source: `migration-baseline.json`).

Die aktiven Projektregeln besitzen einzelne sprechende IDs. Überschriften und Listenformatierung liegen im AGENTS-Template, die Regeltexte ausschließlich an den jeweiligen RDF-Regeln. Neue Regeln im Template und im lokalen Workflow-Skill referenzieren; zur Regel passende Entscheidungs- und Herkunftsbezüge erhalten. Der Projektstarter prüft diese Beziehungen vor `validate`, `preview` und `apply`. [Design und Prüfziele](32545c1c1bcf-regelstruktur-design.md) sowie historischer Aufteilungsnachweis (historical local source: `regelaufteilung-20261018.json`) dokumentieren die Strukturmigration.

## RDF bearbeiten und Ansichten erzeugen

Aktueller grafischer Bearbeitungsweg ist RDF Studio im zentralen lokalen pc-setup-Projekt. Dort `RDF Studio.cmd` starten und über „Ablage öffnen“ den Projektordner `github/ofunk/ontologie8/schema` innerhalb des gemeinsamen Projektstamms auswählen. Die Standardablage des Editors ist `gitlab/ofunk`; dieses Projekt liegt in der anderen Ablage `github/ofunk`.

RDF Studio bearbeitet und speichert die ausgewählte `rdf/knowledge.ttl` direkt. Die Prüfung im Editor ersetzt die projektspezifischen Validatoren nicht. Das Speichern erzeugt noch keine abgeleiteten Markdown-Ansichten. Alternativ kann die Turtle-Datei direkt mit einem Texteditor gepflegt werden.

Nach einer Änderung mit der geprüften Python-Laufzeit im schema-Projektordner `scripts/rdf_project.py validate`, dann `preview` ausführen. Die Validierung zeigt neben Strukturfehlern auch noch nicht übernommene Ansichten an. Vor der Übernahme Strukturfehler korrigieren und die Vorschau inhaltlich reviewen. Danach mit `apply` die Ansichten ausdrücklich erzeugen. Abschließend erneut validieren, eine leere Änderungsliste in der Vorschau und `scripts/validate_project.py` prüfen. Eine erforderliche, geprüfte Projektumgebung hat Vorrang vor der gebündelten Laufzeit.

Der frühere Browser-Pilot bleibt optional über `scripts/rdf_project.py serve --port 8785` verfügbar. Er bindet nur an Loopback und speichert separate Entwürfe. Diese Entwürfe ändern weder die aktive RDF-Quelle noch die daraus erzeugten Anweisungen.

Gemeinsame Engine, Editor, vorhandene Laufzeit und Sicherungen der Originaldateien liegen zentral im lokalen pc-setup-Projekt. project.json (historical local source: `project.json`) enthält relative Pfade und SHA-256-Bindungen der Engine. Beim Start laufen weder Installation noch Netzwerkzugriff. Dies ist eine lokale Workspace-Abhängigkeit, kein portables Veröffentlichungspaket.

Nativer Code, fachliches Turtle/JSON, BPMN, private Laufzeitdaten, Binärdateien, historische Nachweise und bestehende Generatoren behalten ihre eigene Pflegequelle. Generierte Produkthandbücher und archivierte Recherche sind ausgenommen. Veröffentlichung benötigt einen gesonderten Auftrag.
