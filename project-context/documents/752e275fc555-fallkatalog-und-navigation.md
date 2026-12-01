<!-- Generated from rdf/knowledge.ttl; edit RDF, not this file. -->
# Fallkatalog und fachliche Navigation

Stand: 18.10.2026 · Lizenz: CC-BY-4.0

## Auftrag und Umfang

Die vorhandenen Fälle erhalten einen zentralen Katalog mit Ressort-, Rollen- und Aufgabenübersichten. Ein Fall wird einmal definiert und über seine stabile ID in beliebig vielen passenden Übersichten gefunden. Der Ausgangsbestand umfasst fünf versionierte Anwendungsfallprofile und das ergänzende Prüfnachweisprofil. Fachliche Referenzfälle und übergreifende Prüfprofile werden ausdrücklich unterschieden. EA-A bis EA-D und QP-A/QP-C/QP-D bleiben untergeordnete Modellproben ihrer vorhandenen Profile, keine zusätzlichen unabhängigen Fachverfahren.

Nur tatsächlich vorhandene Profile, Dokumentationen, Beispiele und Erwartungen werden aufgenommen. Gesellschaftsgründung, weitere Nachlassverfahren und Steuerberechnung erhalten keine fingierten Einträge. Fachliche Zuordnungen sind redaktionelle Navigationshilfen, keine amtliche Berufsklassifikation, Zuständigkeit oder Aussage über produktive Eignung. Branchenübersichten sind außerhalb dieses Auftrags.

## Alternativen und Entscheidung

Eine flache Markdown-Tabelle wäre einfach, müsste aber für jede Sicht kopiert werden. Ein eigener Fallbestand je Berufsrolle würde Identitäten und Prüfstände vervielfachen. Gewählt wird ein einmaliger strukturierter RDF-Bestand in `rdf/knowledge.ttl` mit abgeleitetem JSON-Katalog, Fallseiten und Markdown-Indizes. Bestehende Profil-IDs und Versionen werden referenziert, nicht ersetzt. Die Fachprofile und historischen Paketstände bleiben unverändert.

Die neue Familie erzeugter Übersichten besitzt einen eigenen lokalen Generator. Regeln und bestehende Dokumentationsansichten werden weiter durch `scripts/rdf_project.py` erzeugt; beide lesen dieselbe RDF-Pflegequelle. Der neue Generator installiert nichts, greift nicht auf das Netz zu und verändert keine globale pc-setup-Engine.

## Daten und Navigation

Ein Katalogeintrag enthält eine stabile Fall-ID, einen sprechenden Slug, sprachgekennzeichnete Bezeichnungen/Beschreibung, die Art des Eintrags, das exakte Profil mit Pfad/ID/Version und Verweise auf Dokumentation, Beispiele und Erwartungen. Ressorts, Rollen und Aufgaben sind eigenständige Ressourcen mit stabilen IDs. Ein Eintrag darf mehreren Ressourcen derselben Dimension zugeordnet werden. Ressorts dürfen eine erhaltene Ober-/Unterordnung besitzen; Zyklen sind ungültig. Elternübersichten schließen die darunterliegenden Ressorts ein.

Einstieg ist `anwendungsfaelle/README.md`. Von dort führen drei getrennte Wege über Ressorts, Rollen und Aufgaben auf dieselben Fallseiten. Jede Fallseite zeigt die Rückwege, den begrenzten Modellumfang, das vorhandene Profil und die zugeordneten Unterfälle. Alle Links bleiben lokal und relativ; die Struktur ist ohne Git und ohne Server nutzbar.

## Prüfstände und Grenzen

Technischer Prüfstand und fachliche Freigabe werden getrennt angezeigt. Ein vorhandenes Profil oder eine Rollenzuordnung ist kein bestandener Prüflauf. Ein tatsächlicher lokaler Prüfbericht bindet die semantischen Katalogdaten sowie die aufgeführten Eingabedateien an Prüfsummen und nennt die tatsächlich ausgeführten Befehle samt Exitcodes. Ein fehlender Bericht bleibt nicht belegt; geänderte gebundene Daten machen den Stand veraltet. Die Anzeige behauptet keine juristische Ergebnisqualität. Eine fachliche Freigabe wird ohne eigenen belastbaren Nachweis als nicht belegt angezeigt.

Die semantische Katalogbindung verwendet nur die Katalogressourcen. Eine reine Änderung am Projektboard verändert daher nicht die Identität des Katalogbestands. Prüfberichte beweisen nicht automatisch die Wahrheit ihrer Inhalte oder die tatsächliche menschliche Prüfung; sie sind lokal nachvollziehbare Ausführungsaufzeichnungen. Fachliche Zuordnungen bleiben redaktionell und können nach Spezialistenfeedback korrigiert werden.

## Akzeptanz und Risiken

| ID | Prüfziel |
| --- | --- |
| AC-29 | Jeder vorhandene aufzunehmende Profilstand besitzt genau einen Katalogeintrag mit stabiler Fall-ID und gültigen lokalen Referenzen. Fachliche Fälle und Prüfprofile bleiben getrennt. |
| AC-30 | Ressort-, Rollen- und Aufgabenübersichten werden aus denselben Einträgen erzeugt, erlauben Mehrfachzuordnung und besitzen funktionierende Hin-/Rückwege. |
| AC-31 | Hierarchien sind zyklenfrei; doppelte IDs/Slugs, unbekannte Zuordnungen, unzulässige Pfade, falsche Profilstände und verwaiste Gruppen werden zurückgewiesen. |
| AC-32 | Fehlende oder veraltete technische Nachweise erzeugen keine positive Prüfanzeige; fachliche Freigabe wird daraus nicht abgeleitet. |
| AC-33 | Erzeugte JSON-/Markdown-Ansichten sind reproduzierbar; Vorschau erkennt Änderungen. Bestehende Profile, Pakete und lokale Dokumentverweise bleiben prüfbar. |

Risiko: Rollen könnten als Berechtigung oder Freigabe missverstanden, technische Gesamtprofile als neue Rechtsverfahren gezählt oder manuell gepflegte Indizes inkonsistent werden. Getrennte Arten, ein führender Bestand, explizite Nachweisgrenzen und generierte Sichten begrenzen diese Risiken.

## Plan und Designreview vor Umsetzung

1. Profile, Eingaben und Erwartungen inventarisieren; nur diesen Bestand als Katalogressourcen erfassen.
2. Parser, geschlossenen JSON-Vertrag und semantische Prüfung implementieren; Navigationsseiten deterministisch erzeugen.
3. Unabhängige Zuordnungsfragen und Fehlerproben für Hierarchie, Referenzen, Profilstände, Nachweisalter und Ausgabedrift testen.
4. Inhalt und Navigation reviewen, korrigieren und bestehende Verträge/Tests lokal prüfen. Einen tatsächlichen Prüfbericht speichern und alle Ansichten abschließend validieren.

Designreview: Die getrennten Sichten lösen die Orientierung ohne Fallkopien. Korrektur gegenüber bloßen Ordnern: Hierarchie und Mehrfachzuordnungen sind explizite Daten, keine aus Dateipfaden geratenen Fachbeziehungen. Korrektur gegenüber pauschal grünem Status: Technischer Nachweis ist an Inhalte gebunden; eine Fachfreigabe entsteht nicht durch Generieren des Katalogs. Neue Fachfälle oder globale Regeln sind nicht erforderlich.

## Benutzung und Ergebnis

Der [fachliche Einstieg](ff30bf676a1e-README.md) führt zu den drei Übersichten und den sechs Fallseiten. Die JSON-Ansicht (historical local source: `../../../anwendungsfaelle/katalog/faelle.json`) verwendet den geschlossenen Katalogvertrag (historical local source: `../../../vertraege/fallkatalog/0.1.0/vertrag.schema.json`). Generator und Validator (historical local source: `../../../scripts/fallkatalog.py`) lesen die strukturierten Katalogressourcen aus der RDF-Pflegequelle.

Im Projektordner mit der geprüften Projektumgebung ausführen:

```powershell
.\.venv\Scripts\python.exe scripts/fallkatalog.py preview
.\.venv\Scripts\python.exe scripts/fallkatalog.py apply
.\.venv\Scripts\python.exe scripts/fallkatalog.py validate
.\.venv\Scripts\python.exe scripts/validate_project.py
```

Regel- und Spezifikationsänderungen zusätzlich wie bisher über `scripts/rdf_project.py validate`, `preview`, `apply` übernehmen. Der Kataloggenerator sichert bisherige eigene Ausgaben lokal unter `out/fallkatalog-sicherungen/`. Er ersetzt einzelne Dateien atomar; mehrere Dateien sind keine atomare Transaktion. Manuelle Dateien werden nicht überschrieben, überzählige eigene Ansichten werden zur geprüften Bereinigung gemeldet. Ein erneutes Apply gleicht aktuelle Ansichten ab.

Umsetzungsreview: Der Bestand enthält sechs Ressorts einschließlich Recht/Erbrecht, sechs Rollen und sechs Aufgaben. Alle vier fachlichen Referenzfälle und die beiden Prüfprofile sind einmalig erfasst. Auch Rollenübersichten verlinken die Ressorts direkt. Der lokale Projektvalidator prüft Profilinventar, Referenzen und den Gleichstand der Katalogansichten. Die semantische Bindung des technischen Prüfberichts erfasst Zuordnungen und Inhalte; der erforderliche Befehlsumfang und die gebundenen Dateien werden ausdrücklich geprüft. Kein beliebiger erfolgreicher Befehl genügt als Nachweis.


## Pflege und Abschlussnachweis

Die Ressourcen `kat:Fall`, `kat:Ressort`, `kat:Rolle`, `kat:Aufgabe` und `kat:Teilfall` werden in `rdf/knowledge.ttl` gepflegt. Dafür einen Texteditor oder den Turtle-Modus von RDF Studio verwenden; eigene Katalogformulare wurden nicht implementiert. Zuordnungen am vorhandenen Fall ändern, keine Fallkopie je Rolle anlegen. Für neue Versionen den expliziten Profilumfang und dessen Referenzen prüfen. Neue fachliche Verfahren benötigen ihre eigenen Modell- und Prüfartefakte, bevor sie in den Katalog aufgenommen werden.

Alle 138 Tests bestanden, darunter 26 neue Katalogtests. Die unabhängigen Navigationsfragen prüfen unter anderem Notariat, das Oberressort Recht und die ressortübergreifende Bewertungsaufgabe. Fehlerproben prüfen unbekannte Zuordnungen, Zyklen, falsche Profilstände, fehlende Teilfälle, veraltete Nachweise und Ausgabedrift. Die vollständige Prüfung umfasst die bisherigen Piloten, Quellenbefunde, beide Paketstände und den portablen Dokumentexport.

Der tatsächliche lokale Prüfbericht (historical local source: `../../../nachweise/fallkatalog-20261018/pruefbericht.json`) bindet die semantischen Katalogdaten und 71 Dateien. Er enthält die ausgeführten Befehle und ihre Ausgaben. Frühere Nachweise bleiben historische Aufzeichnungen ihres damaligen Stands; eine spätere Änderung gebundener Dateien ist keine rückwirkende Änderung dieser Läufe. Fachliche Freigaben oder juristische Modellqualität werden durch den aktuellen technischen Prüflauf nicht nachgewiesen.

Reviewkorrekturen: Sicherungsdateien erhalten die Endung `.bak`, damit die Linkprüfung aktive Dokumente und historische Sicherungen nicht verwechselt. Ein entsprechender Regressionstest erhält die vollständige Prüfung der aktiven Links. Der reservierte Slug `readme` wird zurückgewiesen, damit auf Windows keine Kollision mit Indexdateien entsteht. Die sieben Teilfälle besitzen lesbare Bezeichnungen statt bloßer Codes.

Nächster Schritt: Die redaktionellen Rollen- und Ressortzuordnungen mit den jeweiligen Fachvertretern durchgehen. Korrekturen können am gemeinsamen Bestand vorgenommen und in allen Sichten erneut erzeugt werden.
