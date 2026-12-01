# Versionierter Lebenszyklus von Quellen, Aussagen und Graphfassungen

Stand: 02.11.2026 · Auftrag: gemeinsamer RDF-Vertrag und nutzbarer pc-setup-Bronze-Arbeitsraum für den 03.11.2026. Lizenz: CC-BY-4.0.

## Umfang und Entscheidung vor Implementierung

Der Graph ist das bearbeitete Datum. Bronze sammelt Quellen und unterstützt deren Prüfung, Anreicherung, Rückfragen und dokumentierte Korrektur. Silber und Gold übernehmen ausdrücklich ausgewählte Fassungen und bleiben unabhängig weiterbearbeitbar. Neue Bronze-Fassungen verändern nachgelagerte Grundlagen nicht stillschweigend. Quellen, Aussagen, Graphfassungen, Befunde und Vorgänge führen ihre Metadaten als RDF mit. Benutzeroberfläche, Speicher und Durchsetzung der Rechte liegen beim Editor.

Alternativen: Eine ausschließlich lokale JSON-Historie verliert Metadaten beim RDF-Export. Vollständige Kopien der Historie bei jedem Feldaufruf verursachen unnötig große Browserzustände. Gewählt wird ein gemeinsamer RDF-Vertrag mit einem geschützten, appendierenden RDF-Nachweisbestand. Die Arbeitsfassung bindet diesen Bestand durch RDF-Verweise; Export und Paketbildung liefern die vollständige benötigte RDF-Abhängigkeit mit. Die physische Speicherung darf normalisiert sein. Die Historie ist kein zweites fachliches JSON-Modell.

Das eigenständige Vertragsmodul 1.0.0 ergänzt die vorhandenen Quellenbefunde und Prüfnachweise. Bestehende Kern-, Fach- und Paketversionen bleiben erhalten. Es werden keine echten Familien- oder Nachlassdaten in diesem Projekt abgelegt. Die erste reale Nutzung betrifft die ausdrücklich beauftragte separate pc-setup-Arbeitskopie; deren führende Regelquelle wird nicht verändert oder aktiviert.

## Abnahmekriterien

- LZ-01: Jede geführte Graphfassung bindet Vertragsversion, Stufe, Bearbeitungs-, Prüf- und Freigabestatus, Verantwortlichkeit, Vorgänger und Inhalt. Letzte geprüfte und letzte freigegebene Fassungen sind getrennt bezeichnet.
- LZ-02: Quellen binden konkrete Fassungen und Herkunft. Fehlende erwartete Quellen können als Befund und Nachforderung dokumentiert werden. Unbekannte Angaben bleiben unbekannt.
- LZ-03: Aussagen besitzen eigene stabile Referenzen mit Subjekt, Prädikat, Objekt und Graphkontext. Belege, Befunde und Bearbeitungen können auf einzelne Aussagen zeigen.
- LZ-04: Manuelle Änderungen binden Vorher/Nachher, Grund, Beleg, Automatikstatus, fehlende Voraussetzung, Ausführenden und Verantwortung. Die tatsächliche Sitzung bestimmt den Ausführenden; angegebene Verantwortung ist davon getrennt.
- LZ-05: Änderung und Nachweis werden gemeinsam gespeichert. Frühere Ereignisse und Fassungen dürfen durch einen normalen Schreibaufruf nicht umgeschrieben werden. Konkurrierende Änderungen überschreiben sich nicht.
- LZ-06: Offen, in Bearbeitung, blockiert und freigegeben sind im RDF und im Editor erkennbar. Eine technische Prüfung ist keine Fachfreigabe. Offene blockierende Befunde verhindern eine saubere Basis und Freigabe.
- LZ-07: RDF-Export und Paket-Rückweg erhalten Quellen, Aussagen, Befunde, Audit und feste Grundlagen. Historische Inhalte bleiben daraus rekonstruierbar. Ein importierter Nachweis erzeugt keine zusätzliche lokale Freigabeberechtigung.
- LZ-08: Ableitung nach Silber/Gold bindet eine genaue Vorfassung und führt deren Metadaten mit. Spätere Änderungen der Quelle werden als verfügbare Aktualisierung angezeigt. Eigene Ergänzungen bleiben beim Abgleich erhalten; Konflikte verlangen eine Entscheidung.
- LZ-09: Namen und Erklärungen der sichtbaren Vertragsbegriffe sind deutsch und werden im Modell gepflegt. Struktur-Blank-Nodes erhalten keine erfundenen Personen- oder Fachidentitäten.
- LZ-10: Der pc-setup-Arbeitsraum ist sichtbar als Bronze bezeichnet, öffnet sich wieder und bietet Quellen, Befunde, Aufgaben, Verantwortung, Prüfung und Audit. Originaldateien bleiben unverändert.
- LZ-11: Leser können keine Änderungen oder Freigaben erzwingen. Eine Freigabe verlangt die vorgesehene Rolle und bindet den tatsächlich geprüften Stand. Der lokale Autorenmodus wird als solcher ausgewiesen und beweist keine persönliche Anmeldung.

## Plan und Designreview

1. RDF-Vokabular und SHACL-Profile erstellen und unabhängig positive und negative Erwartungen prüfen.
2. Normalisierten RDF-Nachweisbestand mit atomaren Revisionsänderungen, Quellen- und Aussagenbezug implementieren.
3. Bearbeitung, Befunde, Rückfragen, Prüfung, Freigaben, Ableitungen und Aktualisierungsabgleich durchsetzen.
4. Objektbezogene Editorbedienung, Export und Paketbildung anbinden; Produkthilfe und Training aktualisieren.
5. Aktuelle pc-setup-Arbeitskopie sichern, als Bronze übernehmen und in Edge mit Erhalt der vorhandenen Fassungen prüfen.

Interner Designreview vor Code: Stufe und Freigabe sind getrennte Dimensionen. Der überprüfte Inhalt wird ohne veränderliche Laufzeitzeiger gebunden. Rollen und Identitätsnachweis werden nicht durch frei eingegebene Namen ersetzt. Audit ist appendierend; aktuelle Kopfzeiger sind kontrollierte Zustandsangaben. Nur der Export enthält die vollständige Nachweishülle, normale Feldaufrufe laden keinen endlos wachsenden Verlauf. Die anschließende Prüfung muss insbesondere Manipulation der Nachweise, veraltete Kopfstände, Exportverlust, unberechtigte Freigabe und den Dreiwegeabgleich abdecken. Dies ist ein interner Review und keine unabhängige fachliche Freigabe.

## Risiken und Grenzen

Ein Quellenhash belegt einen Dateistand, keine inhaltliche Wahrheit. Eine SHACL-Prüfung prüft nur die gebundenen Bedingungen. Ein lokaler Autorenname ist keine verifizierte natürliche Person. Datenbankadministratoren werden durch einen Anwendungs-Audit-Trail nicht technisch ausgeschlossen; eine externe Signatur oder unabhängige Archivierung ist ein eigener Betriebsvertrag. Historische Befunde werden erhalten, ohne frühere Annahmen als heute bestätigt auszugeben.

## Implementierungsreview und lokale Abnahme vom 02.11.2026

Der interne Implementierungsreview prüfte die tatsächliche Revisionsspeicherung einschließlich Sammeloperation und Wiederherstellung, den portablen Rückweg, Statuswechsel und Rechte. Zwei zusätzliche Prüfungen deckten eine Testisolierungslücke bei RDF-Literalnormalisierung und einen verlorenen aktuellen Belegbezug nach Ableitung auf. Die Testumgebung stellt den Normalisierungszustand wieder her; Belegzuordnungen werden bei Ableitung auf die identische Aussage des neuen Arbeitsraums bezogen und erhalten ihre ursprüngliche Zuordnung als Herkunft. Beide Fälle wurden korrigiert und erneut geprüft. Dies ist keine unabhängige fachliche Freigabe.

| Kriterien | Ergebnis und Nachweis |
| --- | --- |
| LZ-01, LZ-06, LZ-09 | RDF-Kopf und unveränderliche Fassungen führen Stufe, Status, technischen Prüfstand, Objektstände sowie getrennte saubere und fachlich freigegebene Basis. Der gemeinsame Vertrag enthält deutsche Namen und Erklärungen. |
| LZ-02, LZ-03 | Originalbytes mit SHA-256, Quelle, genaue Aussage mit Graphkontext sowie versionierte Fundstellenzuordnung. Synthetischer Browserfall und portabler Rückweg geprüft. |
| LZ-04, LZ-05 | Ausführende Sitzung, getrennt angegebene Verantwortung, Grund, Automatikstand, fehlende Voraussetzung, Beleg und tatsächliche Änderungen. CAS-, Manipulations-, Rückroll- und gemeinsame Wiederherstellungsfälle bestanden. |
| LZ-07 | Vollständiger Nachweisexport und Paketweg erhalten Quellen, geführte Fassungen und Belege. Wiederimport erzeugt einen neuen offenen Arbeitsraum. Historische Inhaltsrekonstruktion und fest gebundene Schemapakete geprüft. |
| LZ-08 | Unabhängige Stufen, Änderungsanzeige der Vorstufe, Dreiwegeabgleich, ausdrückliche Konfliktwahl und Ablehnung veralteter Übernahmen geprüft. |
| LZ-10 | Getrennter tatsächlicher pc-setup-Bestand in Edge: Bronze, Fassung 9, technisch geprüft, saubere Basis 9, keine Fachfreigabe, zwei Originalquellen, keine offenen Prüfbefunde. Originalquellen unverändert. |
| LZ-11 | Drei Rollenbrowserfälle einschließlich unabhängiger Bronze-Fachfreigabe, abgelehnter Eigenfreigabe und gesperrtem Prüfer-Schreibzugriff. Der tatsächliche Arbeitsraum bleibt ausdrücklich lokaler Autorenmodus. |

Prüfumfang: 134 Python-Tests des Editors, 33 allgemeine Browserfälle, drei Lifecycle-Browserfälle, drei Rollenbrowserfälle, eine Browserprüfung sämtlicher Trainingsfolien, 14 JavaScript-Module sowie Handbuch-/Trainingsgleichstand. Das gemeinsame SHACL-Profil wurde mit positivem und negativem Erwartungsfall geprüft; die Schema-Projektstruktur und RDF-Ansichten bestehen ihre eigenen Validatoren. Der gemeinsame RDF-Vertrag liegt unter `vertraege/lebenszyklus/1.0.0`; bestehende veröffentlichte Verträge wurden nicht verändert.

Der tatsächliche Bronze-Bestand wurde vollständig gesichert und in einen getrennten leeren Arbeitsraum wiederhergestellt: neun Modellrevisionen unverändert, Originalbytes beider Quellen anhand ihrer Prüfsummen geprüft. Der zusätzliche RDF-Wiederimport erhält den Inhalt und übernimmt keine lokale Freigabe. Auch der vollständige Export einschließlich Nachweisschicht besteht SHACL. Die ausführlichen Daten- und Wiederherstellungsnachweise liegen außerhalb des Softwareprojekts im getrennten Arbeitsdatenordner. Die ursprünglichen Editorrevisionen vor Aktivierung der neuen Nachweisführung bleiben in der vollständigen Arbeitsraumsicherung; rückwirkende persönliche Bearbeiteridentitäten werden nicht erfunden.

## Verbindliche Betriebsgrenzen

Bronze speichert eine Nachforderung und ihre Antwort, versendet jedoch keine Nachricht ohne eigenen Auftrag. Originaldateien werden im lokalen Vertrag bis 8 MiB aufgenommen; vollständige Bündelanfragen sind bis 64 MiB möglich. Die geführte RDF-Historie wird kompakt mit expliziten Literalwerten exportiert. PDF-Aufnahme und Quellenbeleg sind verfügbar; automatische PDF-/Testamentextraktion wird durch diesen Vertrag nicht implementiert. Fachliche Vollständigkeit über die ausdrücklich erfassten und geprüften Quellen hinaus wird nicht behauptet.

Nächster Schritt: Am 03.11.2026 den tatsächlichen pc-setup-Bronze-Bestand fachlich bearbeiten, Rückfragen oder fehlende Belege am betroffenen Objekt dokumentieren und nach Klärung die Fassung erneut prüfen. Eine Fachfreigabe erfolgt über ein gesondert eingerichtetes unabhängiges Prüferkonto.
