<!-- Generated from rdf/knowledge.ttl; edit RDF, not this file. -->
# Rechtsregelpilot Erbausschlagung: Auswahl des Fristzweigs

Stand: 19.10.2026 · Entwurf 0.1.0 · Lizenz: CC-BY-4.0

## Auftrag, Status und Umfang vor Umsetzung

Auftrag: Einen begrenzten Law-as-Code-Piloten für NaC, Notariat und Anwaltskanzlei entwerfen. Diese Lieferung enthält Design, Quellenprüfung, Entscheidungsmodell, fünf Akzeptanzkriterien und fünfzehn synthetische Erwartungsfälle. Sie enthält keinen neuen Rechtsregelauswerter, keine Fristberechnung, keine externe Produktintegration und keine fachliche Freigabe. Status: Design dokumentiert und intern redaktionell/architektonisch geprüft; unabhängige juristische Prüfung offen.

Die konkrete Frage lautet: Welcher gesetzliche Grundfristzweig ist nach § 1944 Abs. 1 und 3 BGB anzusetzen: sechs Wochen oder sechs Monate? Vorausgesetzt wird ein ausdrücklich dokumentierter Prüfungskontext für deutsches Erbrecht. Anwendbarkeit und Erbenstellung werden nicht aus Wohnsitz, Staatsangehörigkeit oder Familienbeziehungen abgeleitet. Ergebnis ist ein Teilprüfergebnis, keine Ausschlagungsfrist mit Enddatum und kein Wirksamkeitsurteil.

Der bestehende [Erbausschlagungs-Prüfvertrag](../../docs/de/anwendungsfaelle/erbausschlagung.md), die [Quellenbefunde](87ca1cc3a709-quellenbefunde-und-pruefnachweise.md), der [Versionsvertrag](../../docs/de/architektur/fachmodule-und-versionen.md) und der [Fallkatalog](ff30bf676a1e-README.md) bleiben erhalten. Die neue Spec ist eine geplante Vertiefung des vorhandenen Falls; sie erzeugt keinen siebten Katalogeintrag und ändert keine Paketversion. P0 bleibt in Bearbeitung, P1–P6 bleiben Backlog.

## Quellen und Aussagegrenzen

Lesestand: 19.10.2026. Die Online-Einzelnormen wurden als Primärtexte für diesen Entwurf geprüft. Der Lesetag bezeichnet keine Rechtsfassung und belegt keine historische Geltung. Eine produktive Regelversion benötigt zusätzlich eine exakt gebundene Textfassung, Herkunft, SHA-256, Geltungsbereich, Änderungsprüfung und fachlichen Prüfvermerk. Solche Normartefakte wurden in dieser Designlieferung noch nicht archiviert.

| ID | Quelle und gelesener Umfang | Verwendung und Grenze |
| --- | --- | --- |
| N-1944 | [§ 1944 BGB, Abs. 1–3](https://www.gesetze-im-internet.de/bgb/__1944.html) | Sechs Wochen als Grundfrist; sechs Monate bei den beiden Auslandstatbeständen. Abs. 2 begrenzt die Ableitung des Fristbeginns und verweist auf §§ 206, 210. |
| N-1943 | [§ 1943 BGB](https://www.gesetze-im-internet.de/bgb/__1943.html) | Annahme und Fristablauf sind weitere Wirksamkeitsfragen außerhalb dieses Teilmodells. |
| N-1945 | [§ 1945 BGB, Abs. 1–3](https://www.gesetze-im-internet.de/bgb/__1945.html) | Form, Erklärung und Vollmacht sind gesonderte Prüfgegenstände. Ein Fristzweig bestätigt sie nicht. |
| N-210 | [§ 210 BGB, Abs. 1–2](https://www.gesetze-im-internet.de/bgb/__210.html) | Die entsprechende Anwendung über § 1944 Abs. 2 verhindert, Grundfristwahl und vollständigen Fristlauf gleichzusetzen. Keine Hemmungsberechnung im Piloten. |
| N-206 | [§ 206 BGB](https://www.gesetze-im-internet.de/bgb/__206.html) | Der Normtext zur höheren Gewalt wurde im Suchauszug des Primärangebots gelesen; der direkte Seitenabruf schlug fehl. Begrenzter Quellenbefund; kein freigegebener Regelbaustein hierzu. |

Fachliche Ableitung dieses Entwurfs: Die beiden Auslandstatbestände werden als alternative Bedingungen für denselben Sechsmonatszweig modelliert. Die genaue Würdigung von Wohnsitz, Aufenthalt, Kenntnis, Berufungsgrund und Bekanntgabe bleibt menschlich zu prüfen. Insbesondere sind Ausland und Staatsangehörigkeit keine austauschbaren Merkmale. Ein Todesdatum ersetzt keine Kenntnisfeststellung. Es wird keine pauschale Annahme getroffen, dass eine Testamentseröffnung allein sämtliche Kenntnisvoraussetzungen erfüllt.

## Alternativen und Architekturentscheidung

Alternative A wäre eine vollständige Frist- und Wirksamkeitsmaschine. Sie würde zu früh Kalenderarithmetik, Rechtsanwendung, Hemmung, Vertretung, Form und Annahme verbinden. Alternative B wäre eine reine Checkliste ohne auswertbare Semantik; damit könnten wir Regelmodell und erwartetes Verhalten nicht ausreichend vergleichen. Gewählt wird Alternative C: eine kleine, formal beschriebene Fristzweigauswahl mit explizitem Nichtwissen und dokumentierter Übergabe.

Zunächst wird ein werkzeugunabhängiger Vertrag spezifiziert. Für eine spätere Umsetzung ist ein kleiner lokaler Referenzauswerter die Vergleichsbasis; keine allgemeine Rechtsregelplattform. DMN und Rulemapping/RUML bleiben Kandidaten für eine zweite Darstellung desselben Modells. Eine tatsächliche Auswahl benötigt Prüfung von Semantik, Export, Laufzeit, Lizenz und Versionsbindung. Der [Rulemapping-Anbieter](https://rulemapping.org/) beschreibt RUML als JSON-basiert und die Veröffentlichung der Spezifikation teilweise im Futur. Nutzbarkeit, Lizenz und Gleichwertigkeit sind hier nicht verifiziert. [DMN](https://www.omg.org/spec/DMN/) und [LegalRuleML](https://docs.oasis-open.org/legalruleml/legalruleml-core-spec/v1.0/os/legalruleml-core-spec-v1.0-os.html) werden als Vergleichsformate benannt, nicht als bereits implementierte Abhängigkeiten.

Die methodischen Bezugspunkte sind [BMDS Law as Code](https://bmds.bund.de/themen/staatsmodernisierung/law-as-code) und [SPRIND Rulemapping](https://www.sprind.org/taten/projekte/rulemapping). Sie begründen weder unsere juristische Freigabe noch die Richtigkeit einzelner Ergebnisse.

## Norm → Merkmale → Belege → Ergebnis

| Schicht | Verbindliche Aufgabe im geplanten Piloten |
| --- | --- |
| Normfassung | Unveränderliche Normartefakte und Regelpaket-ID/-Version; Quellenstelle pro Regel. Geltungszeit der Norm und Erfassungszeit des Artefakts getrennt. |
| Sachverhalt | Person und Nachlass explizit referenzieren. U: letzter Wohnsitz des Erblassers nur im Ausland. V: Aufenthalt des Erben im Ausland beim rechtlich maßgeblichen Fristbeginn. |
| Beleg | Behauptung, positive/negative Belegzuordnung, exakte Quelle, Lektüreumfang, fachlicher Zeitpunkt, Erfassungszeit, Korrektur und menschliche Merkmalsbewertung verbinden. |
| Rechtsregel | Ausschließlich den Grundfristzweig aus den akzeptierten Merkmalen bestimmen; keine Kalenderarithmetik und keine Form-/Wirksamkeitsentscheidung. |
| Ablauf | Teilprüfergebnis und offene Punkte in NaC beziehungsweise einen eigenen Kanzleiablauf übergeben; fachliche Bewertung und Freigabe gesondert erfassen. |

Eine vom bestehenden Auswerter gelieferte Beleglage `gestuetzt` wird nicht automatisch zu einem rechtlich erfüllten Merkmal. Dazwischen steht eine aufgezeichnete Merkmalsbewertung mit Person/Rolle, Zeitpunkt, Begründung und verwendeten Belegen. Eine LLM-Extraktion kann einen Entwurf vorbereiten; sie erfüllt diesen fachlichen Übergang nicht selbst.

Für V benötigt die Merkmalsbewertung einen geprüften Bezug zum maßgeblichen Fristbeginn. Fehlt dieser oder ist er unklar, bleibt V unbekannt. Ein heutiger Auslandsaufenthalt und ein Versandbeleg ersetzen diesen Bezug nicht. U kann unabhängig davon geprüft werden. Bei U = ja lässt sich der Sechsmonatszweig daher bereits bestimmen, während Beginn und Fristende weiterhin offen bleiben.

## Geplanter Daten- und Ergebnisvertrag

Das geplante Regelpaket erhält eine eigene stabile ID und Version; die konkrete Ablage und das JSON Schema werden erst im Umsetzungsplan festgelegt. Der Kernvertrag und historische Pakete werden nicht überschrieben.

Jedes Eingabemerkmal besitzt ID, Person-/Fallbezug, sprachgekennzeichnete Bezeichnung, Zustand, Belegreferenzen, Bewertungsreferenz und Zeitbezug. Zustände: `ja`, `nein`, `unbekannt`, `widerspruechlich`. Eine fehlende Angabe ist unbekannt; `nein` benötigt eine nachvollziehbare negative Bewertung. Die technische Formvalidierung ersetzt weder diese Bewertung noch die Fachfreigabe.

Jede Auswertung nennt mindestens: Auswertungs-ID, Regelpaket-ID/-Version/-Hash, Normartefakte, fachlichen und Wissensstichtag, verwendete Merkmalsrevisionen und Bewertungen, angewandte Regel-IDs, nicht abgearbeitete Voraussetzungen, Ergebnisstatus und Grenzen. Historische Abfragen wählen nur bis zum Wissensstichtag erfasste, für den fachlichen Bezug passende Revisionen. Korrekturen überschreiben keine frühere Auswertung. Die alten Paketstände besitzen diese Funktion noch nicht für Rechtsregeln.

Der Ausgang besitzt getrennte Felder: `fristzweig` = `sechs_wochen`, `sechs_monate` oder kein Wert; `status` = `bestimmt`, `unbestimmt`, `widerspruechlich`, `ausserhalb_scope` oder `nicht_auswertbar`; außerdem `offene_punkte`, `regelspur`, `fristende = nicht_berechnet`, `wirksamkeit = nicht_berechnet` und `fachfreigabe = nicht_erteilt`. Dieses letzte Feld ist eine Grenze des Auswerters; eine spätere menschliche Freigabe liegt als eigener Nachweis daneben. Es gibt keinen pauschalen grünen Gesamtstatus.

Ungültige Referenzen, unpassende Regelversionen, fehlende Normbindung und ungültige Merkmalszustände führen zu `nicht_auswertbar`. Ein nicht bestätigter deutscher Prüfungskontext bleibt offen (`unbestimmt`); ausdrücklich anderer Anwendungsbereich ergibt `ausserhalb_scope`. Ein formal gültiger negativer fachlicher Sachverhalt ist kein technischer Fehler.

## Regelentwurf und Auswertungsreihenfolge

| Regel | Voraussetzung | Ergebnis |
| --- | --- | --- |
| R-00 | Eingabevertrag, Identitäten oder gebundene Regel-/Normversion ungültig | Nicht auswertbar; kein Fristzweig. |
| R-01 | Anwendungsbereich ausdrücklich abweichend beziehungsweise ungeklärt | Außerhalb Scope beziehungsweise unbestimmt; kein Fristzweig. |
| R-02 | U oder V widersprüchlich | Widersprüchlich; kein Fristzweig. Die konservative Konfliktsperre ist unsere Entwurfsentscheidung, keine Aussage des Gesetzes. |
| R-03 | U = ja oder V = ja, nachdem R-00 bis R-02 ausgeschlossen sind | Sechs Monate. Ein unbekanntes anderes Merkmal bleibt als offener Punkt sichtbar. |
| R-04 | U = nein und V = nein | Sechs Wochen. |
| R-05 | Kein früherer Zweig greift | Unbestimmt; keine voreingestellte Sechswochenfrist. |

Die Reihenfolge ist Teil des Vertrags. Insbesondere überstimmt ein `ja` die Konfliktsperre nicht. Ein unbekanntes Merkmal wird hingegen bei feststehender anderer Auslandsalternative nicht zur künstlichen Ergebnissperre. Diese Unterscheidung muss ein späterer Fremdformat-Export erhalten.

## Fünfzehn synthetische Erwartungsfälle

Alle Fälle sind frei erfunden und enthalten keine echten Personen oder Mandate. Wenn nicht anders angegeben, sind Anwendungsbereich und Norm-/Regelbindung für den Test ausdrücklich gesetzt, fachlicher Bezug und Wissensstichtag eindeutig sowie Merkmalsbewertungen vorhanden. Es sind vorab formulierte Erwartungen dieses Entwurfs, keine ausgeführten Tests und keine unabhängig juristisch bestätigten Ergebnisse.

| ID | Eingaben beziehungsweise Variante | Erwartetes Teilprüfergebnis und Begründung |
| --- | --- | --- |
| LA-EA-01 | U nein, V nein | Bestimmt: sechs Wochen, R-04. |
| LA-EA-02 | U ja, V nein | Bestimmt: sechs Monate, R-03 wegen U. |
| LA-EA-03 | U nein, V ja | Bestimmt: sechs Monate, R-03 wegen V. |
| LA-EA-04 | U ja, V ja | Bestimmt: sechs Monate; beide Alternativen dokumentiert. |
| LA-EA-05 | U unbekannt, V nein | Unbestimmt, kein Fristzweig; R-05. |
| LA-EA-06 | U nein, V unbekannt; Auslandsreise bekannt, maßgeblicher Beginn ungeklärt | Unbestimmt; heutiger Aufenthalt ersetzt keinen Bezug zum Fristbeginn. |
| LA-EA-07 | U ja, V unbekannt | Bestimmt: sechs Monate; fehlender V-Bezug und offener Beginn bleiben sichtbar. |
| LA-EA-08 | U unbekannt, V ja | Bestimmt: sechs Monate; U bleibt offen. |
| LA-EA-09 | U unbekannt, V unbekannt | Unbestimmt; weder Todestag noch Staatsangehörigkeit erzeugen Ersatzwerte. |
| LA-EA-10 | U widersprüchlich, V nein | Widersprüchlich, kein Fristzweig; R-02. |
| LA-EA-11 | U ja, V widersprüchlich | Widersprüchlich trotz U ja; Entwurfsentscheidung R-02. |
| LA-EA-12 | U nein; V-Beleg erst am 12.10.2026 erfasst; Wissensstichtag 10.10.2026 | V unbekannt und Ergebnis unbestimmt; kein Zukunftswissen. |
| LA-EA-13 | Derselbe synthetische Fall wie 12; geprüfter V-Beleg und Bewertung ab 12.10.2026, Abfrage 13.10.2026 | V ja, sechs Monate; erneute Abfrage zum 10.10. bleibt unbestimmt. Fachlicher Bezugszeitpunkt ist unverändert. |
| LA-EA-14 | U nein, V nein; gesonderter Prüfpunkt zur entsprechenden Anwendung von § 210 offen | Grundfristzweig sechs Wochen; Hemmungsprüfung offen, kein Enddatum und keine Freigabe. |
| LA-EA-15 | U ja, V nein; Regelpaket referenziert eine andere als die tatsächlich gebundene Normfassung | Nicht auswertbar; eine plausible Dauer umgeht R-00 nicht. |

Für alle fünfzehn Erwartungen gilt zusätzlich: keine Aussage zur Rechtzeitigkeit, zum Fristende, zur Erbenstellung oder zur wirksamen Ausschlagung. Bei einer späteren Umsetzung kommen technische Fehlerproben für Referenzen und Zustände sowie eine Prüfung der übrigen Scope-Zweige hinzu. Die synthetischen LA-EA-IDs ersetzen EA-A bis EA-D und QP-A/QP-C/QP-D nicht.

## NaC, Notariat und Kanzlei

Gemeinsamer Kern sind Normfassung, Person-/Nachlassbezug, Merkmale, Belege und Auswertungsspur. Die Rolle ist keine Berechtigung und keine fachliche Freigabe. NaC behält seinen eigenen Prozessvertrag; ein Mermaid-Bild oder eine Rulemap ersetzt BPMN nicht automatisch.

Im Notariat geht das Teilprüfergebnis an die Vorbereitung und fachliche Prüfung. Auftrag, Erklärung, Form, Vollmacht, Genehmigungsfragen und Eingang werden unabhängig weitergeführt. In einer Kanzlei erhält dasselbe Ergebnis eine eigene Bearbeitungssicht: eigene Behauptung, gegnerische Behauptung und fachlich zugrunde gelegtes Merkmal bleiben unterscheidbar. Strittige Tatsachen werden nicht durch eine Parteirolle zu Tatsachen. Alternative Auslegungen wären eigene geprüfte Regelvarianten, keine verdeckten Änderungen des gleichen Regelstands.

## Akzeptanzkriterien und Risiken

| ID | Akzeptanzziel für den geplanten Piloten |
| --- | --- |
| AC-34 | Rechtsquelle, gebundene Fassung, fachlicher Geltungsbereich und Merkmalsbewertung sind getrennt; eine gestützte Beleglage erzeugt kein automatisch erfülltes Rechtsmerkmal. |
| AC-35 | Fristzweigwahl bildet Auslandstatbestände, Nichtwissen und konservative Konfliktsperre nachvollziehbar ab; Fristende und Wirksamkeit bleiben ausdrücklich unberechnet. |
| AC-36 | Fünfzehn vorab erklärte synthetische Erwartungen umfassen Normalfälle, Ausnahmen, Nichtwissen, Widerspruch, historische Belege und Versionsfehler; spätere Ausführung und unabhängige Fachprüfung erhalten eigene Status. |
| AC-37 | Jede spätere Auswertung bindet Regel-/Normfassung, Eingaberevisionen, Zeitbezug und Entscheidungsweg; Korrekturen erhalten frühere Ergebnisse und erklären offene Punkte. |
| AC-38 | Ein Vergleich lokales Modell/DMN/Rulemap verwendet denselben geprüften Vertrag und dieselben Erwartungen; unbewiesene Export-, Laufzeit-, Lizenz- oder Semantikeigenschaften bleiben offen. |

Die Kriterien sind mit dieser Spec definiert, nicht als implementiert oder juristisch bestanden markiert. Risiken: verkürzte Normübersetzung, automatische Gleichsetzung von Beleg und Rechtsmerkmal, ungeprüfter Fristbeginn, Versionsdrift und Überinterpretation einer technisch bestimmten Dauer. Begrenzter Scope, getrennte Übergänge, explizite Sperren und unabhängiges fachliches Review sollen diese Risiken adressieren.

## Plan, Review und Freigabestufen

1. Diese Spec, Quellenumfang und Erwartungen lokal dokumentieren; Verweise und RDF-Ansichten prüfen.
2. Unabhängiges juristisches Review insbesondere zu Prüfungskontext, Auslandstatbeständen, Beginnbezug und Ergebnisgrenzen durchführen. Nachweis mit konkreter Fassung und Korrekturen ablegen. Offen; der interne Review ersetzt dies nicht.
3. Vor Code einen konkreten Umsetzungsplan samt Datenvertrag und Normartefakten reviewen. Erwartungen separat von Implementierung und Auswertungscode pflegen.
4. Den begrenzten Referenzauswerter implementieren, Erwartungen ausführen, Fehler korrigieren und Norm-/Eingabe-/Ergebnisbindungen prüfen. Der Code darf keine fehlende Fachfreigabe behaupten.
5. Optional dieselbe Semantik in einem zweiten Format abbilden. Import/Export, Konflikt- und Unbekanntbehandlung, Versionsbindung und reale Ausgaben vergleichen. Eine statische Tabelle beweist keine lauffähige Rulemapping-Integration.

Internes Designreview vom 19.10.2026: Die ursprüngliche breite Idee wurde auf die Grundfristzweigauswahl begrenzt. Korrekturen: Beginn und Grundfrist trennen; Beleglage nicht als erfülltes Merkmal importieren; Konfliktsperre als eigene Entscheidung kennzeichnen; positive Auslandsalternative bei sonstigem Nichtwissen erhalten; Vorher-/Nachher-Abfragen explizit formulieren; fachliche Freigabe und Auswertergebnis trennen. Dieses Review wurde vom erstellenden Agenten ausgeführt und ist weder ein unabhängiges juristisches Review noch ein Ausführungstest.

Lokaler Prüfplan für diese Dokumentlieferung: RDF-Validierung → Vorschau → inhaltlicher Review → Ansichten erzeugen → erneute Validierung/Vorschau; Projektvalidator für Struktur, lokale Links und Roadmap. Keine produktive Datenverarbeitung und keine externe Übertragung. Ein separater Abschlussnachweis zeichnet die tatsächlich ausgeführten Prüfungen auf; die fünfzehn Rechtsregelfälle bleiben bis zur Implementierung `nicht_ausgefuehrt`.

Nächster Schritt: Die abgegrenzte Rechtsfrage und fünfzehn Erwartungen unabhängig juristisch prüfen lassen; anschließend den konkreten lokalen Umsetzungsplan erstellen. Eine vollständige Fristberechnung braucht eine eigene Spec einschließlich Kalenderregeln, Zeitpräzision, Hemmung und Sonderkonstellationen.
