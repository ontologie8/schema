# Referenzprüfer: Adresse, Bankverbindung und Organisation

Stand: 30.10.2026 · Version 0.1.0 · CC-BY-4.0

## Auftrag und Scope vor Implementierung

Der Benutzer beauftragt den Hessen-Piloten und ergänzt Bank-/IBAN-Prüfungen, einen Adress-Checker mit Autovervollständigung und historischem Prüfbedarf sowie Adressquellen für Unternehmen und gegebenenfalls Privatpersonen. Die Umsetzung ist ein begrenzter lokaler Referenzprüfer mit gemeinsamem RDF-Vertrag und dokumentierten Quellenprofilen. Vorhandene Kern-, Finanzmodul- und Paketversionen bleiben unverändert. Der Prüfer ist ein zusätzlicher Entwicklungsstand, keine produktive Fachanwendung.

Umfang: öffentliches Adress-Autocomplete als Vorschlag; amtliche Hessen-Hauskoordinaten und räumliche Flurstückskandidaten; lokale deutsche IBAN-Format-/MOD-97-Prüfung und stichtagsgebundener Bankstammabgleich; Organisationssuche über einen offenen LEI-Dienst; manuelle Belegwege zu offiziellen Registern und Kontaktquellen. Kein automatisches Zusammenführen von Personen oder Unternehmen, keine Privatpersonensuche, Kontoinhaberabfrage, Zahlung, Registeranmeldung oder vollständige historische Adressdatenbank. Eine nicht gefundene Adresse wird nicht als erfunden bewertet.

## Gemeinsamer Vertrag

Quelle, Quellenstand, Anfrage, Kandidat, Kennungszuordnung, Prüfart, Ergebnis und Übernahmeentscheidung sind getrennte Gegenstände. Stabile interne IDs sind unabhängig von Namen, Postleitzahlen, BLZ, IBAN und Fachgebiet. Fachliche Gültigkeit, Quellenstand und Abrufzeit bleiben getrennt; unbekannte Gültigkeit wird nicht aus dem heutigen Abruf erfunden. Branchen konsumieren dieselben Begriffe.

RDF/Turtle beschreibt Begriffe, Beziehungen und die Profile. Ein enger JSON-Vertrag und Python-Prüfungen sichern ausführbare Ergebnisse; RDF-Ausgaben werden tatsächlich serialisiert und rückgelesen. SHACL ist eine spätere alternative Validierung, keine vorgetäuschte bereits ausgeführte Prüfung. Die RDF-Struktur führt selbst keine Webabfrage aus. Bankstammdaten sind öffentliche Referenzdaten; echte Kontoreferenzen und Inhabernachweise gehören in den geschützten Anwendungsspeicher.

Jedes Ergebnis hat getrennte Prüfungen mit Status `bestanden`, `abweichend`, `unbekannt`, `nicht_ausgefuehrt`, `nicht_unterstuetzt` oder `mehrdeutig`. Ein positiver Struktur-/Prüfziffertest aktiviert kein Profil und erteilt keine Fachfreigabe.

## Quellen und Grenzen

- Adressvorschläge: Photon/OSM ist für kleine Suchvorschläge geeignet; Begrenzung, Zwischenspeicher und OSM-Attribution sind erforderlich. Keine Nutzung des öffentlichen Nominatim für Autocomplete. Nur die eingegebenen öffentlichen Adressbestandteile werden übertragen; keine Namen oder Mandatsinformationen. Ein OSM-Vorschlag ist kein amtlicher Nachweis.
- Hessen: INSPIRE-Dienst Adressen/Hauskoordinaten (Geoportal 706) und ALKIS-Flurstücke (710), jeweils veröffentlichte Metadaten mit dl-de/zero-2-0. Live-Stichprobe: Adress-Gültigkeitsfelder sind unbefüllt; PLZ wird im geprüften Adressbestand nicht geliefert. Beides bleibt offen. Ein Abrufzeitpunkt ist kein fachlicher Datenstand und eine Kataster-Versionszeit kein Gebäude-Lebensbeginn.
- Banken: Bundesbank-BLZ-Datei mit eigener Gültigkeit, Hauptstellenmerkmal, Änderungskennzeichen, BIC, nationaler Prüfmethode und Nachfolge-BLZ. Format und IBAN-Prüfziffer werden lokal geprüft. Nationale Kontoprüfmethoden und bankspezifische IBAN-Erzeugungsregeln sind gesonderte Aufgaben; ohne implementierte Methode bleibt die Prüfung offen. Keine Umrechnung von BLZ/Kontonummer in eine angeblich bestätigte IBAN. Kontenexistenz und Empfängerabgleich brauchen separate Nachweise des zuständigen Zahlungsdienstleisters.
- Organisationen: GLEIF/LEI als offene Kandidatenquelle mit eingeschränkter Abdeckung; Handels- und Unternehmensregister als direkte manuelle Belegwege. LEI-Kandidaten sind keine aktuellen Handelsregisterauszüge. Registergericht, Registernummer und Rechtsform sind neben dem Namen relevant. Registeranschrift, Verwaltungssitz, Betriebsstätte und Kontaktanschrift bleiben getrennt.
- Privatpersonen: Telefonbuch oder freiwillig veröffentlichte Kontaktangaben liefern höchstens Hinweise. Keine automatische Personenidentifikation oder Zuordnung einer Wohnadresse allein über Namen. Eine Melderegisterauskunft ist ein gesonderter geregelter Antragsweg, keine frei durchsuchbare API. Unbekannte oder gesperrte Angaben bleiben unbekannt.

## Bedienung und Ausnahmefälle

Eine lokale Oberfläche zeigt Adresse, Bankprüfung und Organisationen getrennt. Autocomplete schlägt bei ausreichend Eingabe Kandidaten vor; Auswahl und Prüfung sind eigene Schritte. Sie zeigt stets Quelle, Prüfzeit und Grenzen. Technische Fehler, kein Treffer, unvollständiger Bestand, postalischer Widerspruch und Mehrdeutigkeit bleiben unterscheidbar. Vor einer Änderung der Eingabe berechnete Ergebnisse werden verworfen.

Historische Fälle werden zunächst anhand ausdrücklich synthetischer Quellenstände geprüft: früher gefunden/heute nicht gefunden begründet nur eine geänderte Trefferlage. Erst ein separater Beleg für Umbenennung oder sonstige Änderung erlaubt `historisch_belegt`. Frühere Wissensstände sind nur aus damals gespeicherten Belegen rekonstruierbar. Fehlende Geschichte wird nicht ergänzt.

## Akzeptanzkriterien und Plan

RP-01: Neutrale RDF-Begriffe und Quellenprofile decken Adresse, Bank und Organisation ab, ohne einen notariellen Modellkern zu erzeugen.

RP-02: Die Oberfläche bietet Autovervollständigung und getrennte Kandidaten-/Prüfergebnisse. Dienstausfall und kein Treffer sind unterschiedliche Zustände. Auswahl wird bei neuer Eingabe ungültig.

RP-03: Amtliche Hessen-Prüfung bindet tatsächliche Adresskomponenten; PLZ, Datenstand und historische Gültigkeit werden nur bei geliefertem Nachweis bestätigt. Räumliche Flurstückskandidaten bleiben als Näherung mit möglicher Mehrfachzuordnung gekennzeichnet.

RP-04: Deutsche IBAN-Länge, ASCII-Zeichen und MOD-97 werden unabhängig geprüft. Unbekannte BLZ, abgelaufener Quellenstand, gelöschte Hauptstelle und mehrdeutige Hauptstelle erzeugen keine positive Bankstammprüfung. Kontenexistenz und Inhaberschaft bleiben unausgeführt.

RP-05: Organisationssuche liefert begrenzte LEI-Kandidaten mit Quellenbezug. Manuelle Register-/Kontaktbelege halten Anschriftstyp und Identitätsprüfung getrennt; kein Personenmerge.

RP-06: Synthetische historische Fälle, Fehler-/Mehrdeutigkeitsfälle und Gegenproben bestehen; RDF-Rückweg und Strukturprüfung sind tatsächlich ausgeführt. Live-Rohdaten und betriebliche IDs werden außerhalb des Schema-Projekts gehalten.

RP-07: Der Entwicklungsstand und lesbare Hinweise werden ergänzend in SaC8 bereitgestellt und erneut gehasht. Keine Aktivierung, zusätzlichen Berechtigungen oder geplanten Dauerabfragen.

Plan: Primärquellen und kleine Dienststichproben prüfen; diese Spec intern reviewen; neutralen Vertrag, begrenzte Adapter und lokale Oberfläche bauen; unabhängige Erwartungen und Fehlerfälle ausführen; Live-Referenzfall prüfen; Ergebnisse und Grenzen dokumentieren und nur ergänzend nach SaC8 übernehmen.

## Alternativen und internes Designreview

Nur eine Liste von Links erfüllt den Eingabe-/Prüfwunsch nicht. Eine vollständige Kopie aller Hessen-Adressen oder weltweiten Bank-/Unternehmensdaten wäre für diesen Versuch unnötig. Gewählt werden kleine versionierte Referenzstände für Bankdaten, begrenzte Live-Anfragen für räumliche und Organisationskandidaten und ausdrückliche Belegwege für nicht offen automatisierbare Register.

Risiken: Suchähnlichkeit als Identität, rechnerische IBAN-Gültigkeit als Existenz, PLZ als Gemeinde, Abruf als Historie und Browsertreffer als amtliche Bestätigung. Dagegen stehen getrennte Prüfarten, explizite Quellenbindung und offene Ergebnisse. API-Felder dürfen keine willkürlichen URLs oder Dateipfade auslösen. Der lokale Server bindet ausschließlich Loopback, protokolliert keine Such-/Bankdaten und akzeptiert keine fremden Browserursprünge.

Internes Review vor Code: Die drei Fachpfade teilen einen Prüfvertrag, ohne ihre Aussagekraft gleichzusetzen. Live-Anfragen sind begrenzt; bei unvollständigen Antworten wird keine negative Existenzbehauptung erzeugt. Änderungen an veröffentlichten Paketständen oder bestehenden Fachverträgen sind für diesen eigenständigen Versuch nicht nötig. Das Review ist technisch und ersetzt keine unabhängige fachliche Freigabe.

## Korrektur 0.1.1 nach Benutzerprüfung

Der Benutzer meldet technische Statusbezeichner, schlecht geschriebene deutsche Anzeigetexte und einen wegen beschädigter Quellenzeichen offenen Adressfall. Die Oberfläche erhält redaktionelle Anzeigenamen; stabile Maschinenkennungen und originale Anbieterwerte bleiben erhalten. Ein separater UTF-8-Test prüft ÄÖÜäöüß und typische deutsche Wörter über JSON, Turtle und JSON-LD.

Der Originalbytevergleich belegt U+FFFD bereits in GML-/GeoJSON-Antworten des INSPIRE-Straßendienstes. Ergänzend wird der amtliche ALKIS-NAS-Straßenkatalog abgefragt. Voraussetzung für eine Übernahme sind eindeutig ein Katalogeintrag, identischer zusammengesetzter Gemeindeschlüssel, identischer numerischer Lageschlüssel, identischer Gesamtschlüssel, keine beendete Katalogfassung und eine lesbare Bezeichnung. Die beschädigte Ausgangsantwort bleibt als Beleg erhalten. Mehrdeutige oder abweichende Schlüssel führen weiterhin zu einer offenen Prüfung. Die öffentlich dokumentierte Behördenanschrift wurde damit tatsächlich positiv geprüft.

RP-08: Redaktionelle Texte zeigen Umlaute korrekt; Quelldaten werden nicht durch Umlautersetzungen verändert. Die Oberfläche zeigt weder rohe Statuscodes noch Python-Wahrheitswerte als fachliche Benutzeraussage. Ein Quellenfehler erklärt Ursache und verbleibende Prüfung.

RP-09: Der ergänzende amtliche Katalogabgleich besteht den positiven Unicode-Fall und sperrt einen Katalogeintrag mit abweichendem Gemeindeschlüssel. Der konkrete Benutzeradressfall wird durch den Agenten nur nach gesonderter Zustimmung extern abgefragt; die allgemeine technische Prüfung nutzt öffentlich veröffentlichte Behördenanschriften.

## PLZ-Korrektur 0.1.2 nach Benutzerprüfung

Auftrag: Eine vorhandene Vorschlags-PLZ verständlich anzeigen und bei Auswahl in ein leeres Eingabefeld übernehmen. Umfang: lokale Oberfläche und drei getrennte Prüfungen im bestehenden Ergebnisvertrag. Vorhandene Modellpakete und der vorbereitete SharePoint-Stand bleiben eigenständige Herkunftsstände.

RP-10: `plz_vorschlag` prüft ausschließlich, ob der ausgewählte Photon-/OSM-Vorschlag eine einzelne fünfstellige ASCII-PLZ enthält. `plz_eingabeabgleich` vergleicht diese mit der Eingabe; fehlende Vergleichswerte lassen den Vergleich unausgeführt. `postleitzahl` bezeichnet weiterhin die amtliche Bestätigung und bleibt beim bisherigen amtlichen Dienst offen. Ein eigener Kandidat hält Vorschlagswert und Eingabe für den JSON-/RDF-Rückweg fest. Er dokumentiert übergebene Werte, keinen erneuten Abruf des Vorschlagsdienstes.

RP-11: Die Auswahl übernimmt eine einzelne gültig formatierte Vorschlags-PLZ nur in ein leeres Feld. Eine vorhandene Eingabe bleibt erhalten, damit Abweichungen sichtbar sind. Nach automatischer Übernahme weist die Oberfläche auf die Herkunft hin. Änderungen an Straße, Hausnummer oder PLZ verwerfen Auswahl und Ergebnis; ein zweiter Vorschlag kann nach dem Leeren des Feldes wieder gewählt werden.

Alternativen und internes Designreview vor Umsetzung: Eine einzige offene PLZ-Prüfung verschluckt den vorhandenen Wert; eine positive amtliche PLZ-Bestätigung wäre durch den Dienst nicht belegt. Gewählt werden drei getrennte Prüfarten mit lesbaren Beschriftungen. Risiko ist eine als unabhängige Bestätigung missverstandene Gleichheit nach Autofill; deshalb benennen Vergleich und Hinweis ausdrücklich Eingabe und Vorschlag. Ungültige und mehrwertige Quellangaben werden weder automatisch übernommen noch positiv verglichen. Plan: Logik und Anzeige anpassen, synthetische Gleichheits-/Abweichungs-/Fehlwertfälle einschließlich RDF-Rückweg und UI-Auswahl prüfen, laufenden lokalen Dienst erneuern und den bereits freigegebenen Adressfall gezielt nachprüfen. Keine neue Anmeldung oder Veröffentlichung erforderlich.

Umsetzungsreview: Vier zusätzliche unabhängige Testmethoden prüfen Widerspruch, fehlende Eingabe, fehlende/mehrwertige/ungültige Vorschlagswerte und die Ablehnung ungültiger Eingaben vor dem Dienstabruf. Der vorhandene positive Fall prüft jetzt beide positiven Vergleichsschritte und die weiterhin offene amtliche PLZ-Bestätigung. Turtle-/JSON-LD-Rückwege erhalten auch widersprechende Werte. Sechs synthetische Browserfälle prüfen Autofill, Erhalt der Eingabe, fehlende und mehrwertige Vorschläge, lesbare Prüfnamen und das Verwerfen alter Ergebnisse. Der aufgrund der bestehenden ausdrücklichen Freigabe erneut geprüfte Benutzeradressfall besteht den Straßen-/Hausnummernabgleich sowie die beiden Vorschlagsprüfungen; die amtliche PLZ-Bestätigung bleibt offen. Private Detailbelege liegen außerhalb des Schema-Projekts.

Abschlussprüfung: Alle 199 Offline-Tests einschließlich 44 Pilottestmethoden bestehen. JavaScript-Syntax und die sechs Browserfälle wurden geprüft; der isolierte Browser meldet keine Laufzeitfehler.

## Browserprüfung auf Benutzerauftrag

Auftrag: Ergebnisse selbst in der laufenden Oberfläche prüfen und fehlende Funktionen beziehungsweise Nachweise klären. RP-12: Den realen, bereits freigegebenen Adressfall mit leerer und vorgegebener PLZ über die sichtbaren Bedienelemente ausführen, tatsächliche JSON-/Turtle-Downloads vergleichen und alle neun Bereiche mit den vorhandenen synthetischen oder öffentlichen Referenzfällen bedienen. Sichtprüfung am Desktop und auf schmalem Bildschirm; Fehler, offene Fachfunktionen und Bedienlücken getrennt erfassen. Plan: isoliertes Edge-Profil verwenden, echte Adressantworten nicht simulieren, übrige Abweichungs-/Ausfallfälle ausdrücklich als synthetische Gegenproben kennzeichnen und Browser-/Downloadbelege privat halten. Das Ergebnis ist eine technische Browserprüfung, keine fachliche Abnahme. Es werden keine neuen Datenquellen, Konten oder Berechtigungen eingerichtet und keine zusätzlichen Echtdaten importiert.

Ergebnis RP-12: 13 Hauptabläufe über alle neun Bereiche tatsächlich bedient; zusätzlich öffentliche Organisationssuche, zwei lokale OCR-Bildfälle sowie synthetische Ausfall-/Abweichungsgegenproben geprüft. Die realen JSON-/Turtle-Browserdownloads sind schemagültig und inhaltsgleich. Die Browserprüfung stellt keine Benutzerabnahme fest: ursprünglicher Photon-Beleg im Adress-Export fehlt, OCR-Zeilen werden ausgeblendet, leere OCR-Ergebnisse und unvollständige Adresseingaben werden unzureichend erklärt. Lesbare Detailansichten, zugängliche Vorschlagsbedienung und ein durchgängiger speicherbarer Fall fehlen. Linien durch Graphbeschriftungen wurden visuell festgestellt; keine geometrische Text-Text-Kollision. Priorisierte Befunde BP-01 bis BP-12 (historical local source: `../../../nachweise/referenzpilot-20261030/browserpruefung.json`) halten Nachweise, Grenzen und Erwartungen fest. Anwendungscode und veröffentlichte Paketstände wurden bei dieser Prüfung nicht geändert. Nächster Schritt: begrenztes Korrekturpaket für OCR, Vorschlagsbelege und Eingabeführung, anschließend erneute Browserprüfung.

## Vollständige Bedienprüfung und Korrektur 0.1.3

Auftrag: Die Benutzerbeobachtung „außer Adressauflösung funktioniert nichts“ am tatsächlich verwendeten Einstieg nachvollziehen und den gebauten Umfang vollständig prüfen. Der sichtbare Benutzer-Edge wurde ausschließlich über passende Fenstertitel und die Adressleiste gelesen: lokaler Port 8767, Oberfläche 0.1.2. Kein Kontowechsel und kein Zugriff auf Cookies oder Profile. Umfang der Korrektur: vorhandene Funktionen verständlich und zuverlässig bedienen; fehlende allgemeine Registersuche, Fallakte, freie Personen-/Vermögenspflege und weitere Datenadapter werden nicht durch Beispieldaten als vorhanden dargestellt.

RP-13: OCR erhält alle vom lokalen Dienst gelieferten Zeilen; eine zufällige Zeilenlänge darf keinen Rohtext ausblenden. Ein leeres OCR-Ergebnis wird ausdrücklich erklärt. Neue Bildauswahl oder Eingabe verwirft eine laufende alte OCR-Antwort; das fiktive Dokumentmuster setzt abgleichbare Zusatzfelder zurück.

RP-14: Unvollständige PLZ wird am Formular erklärt. Ein Straßenvorschlag ohne Hausnummer erlaubt noch keinen amtlichen Prüfaufruf. Nach einer interaktiven Einzelprüfung wird das Ergebnis sichtbar; Graph-/Vermögensbeispiele bleiben bei ihren eigenen Ausgaben. Kandidatennamen und Quellen sind lesbar, technische Originalwerte bleiben in den Details erhalten.

RP-15: Die Navigation nennt den tatsächlichen Umfang: IBAN-Prüfung, LEI-Suche, Dokumentdatenprüfung, Hessen-Kommunen, Beziehungsbeispiel, Vermögensbeispiel und Registerquellen. Eine allgemeine Firmensuche wird nicht behauptet. Ein reproduzierbarer Browserlauf bedient sämtliche vorhandenen Aktionsschaltflächen und Dokumentprofile, positive/negative Bank- und Dokumentfälle, beide historischen Beispiele, Kommunalsuche, Zeit-/Wissensabfragen, dreiwertige Regel und die vorhandenen Ergebnisexporte. Für Falltypen ohne Exportknopf oder Dateneingabe wird diese Grenze dokumentiert. Exportdateien und Bildschirmbelege bleiben außerhalb des Schema-Projekts.

Plan und internes Review vor Umsetzung: Zuerst die nachgewiesenen UI-Fehler korrigieren und bestehende Schaltflächen auf tatsächlichen Umfang beschriften; dann denselben lokalen Dienst neu starten, einen wiederholbaren Browserprüfer mit unabhängigen erwarteten Zuständen ausführen und sichtbare Ergebnisse prüfen. Ein bloßer HTTP-200-Status genügt nicht: Der Test muss den passenden Inhalt oder die erwartete Fehlermeldung und den Export prüfen. Alternative einer sofortigen allgemeinen Register-/Fallanwendung verworfen, weil dafür Quellenzugang, eigene Fachabläufe und ein neuer Datenhaltungsentwurf fehlen. Risiko der reinen Umbenennung: Sie liefert noch keine fehlende Fachfunktion; deshalb bleiben diese im Funktionsbefund offen. Das Korrekturpaket verändert keine veröffentlichten Fachverträge und keine Berechtigungen.

Umsetzungsreview 0.1.3: Alle OCR-Zeilen bleiben erhalten, leere OCR-Ergebnisse werden erklärt und das Musterladen setzt alte Zusatzangaben zurück. PLZ-/Hausnummernführung, Ergebnis-Sichtbarkeit und lesbare Kandidatenüberschriften sind korrigiert. Beispiel-/Quellenbereiche sind ausdrücklich benannt. Die dreiwertige Regel verwendet den gewählten Stichtag und verwirft alte Ausgaben bei geänderten Voraussetzungen. Ein tatsächlich defekter Gerichtslink wurde anhand der offiziellen Betreiberseite ersetzt; gemessene externe Zugangshürden werden angezeigt. Die Quellenprofile behalten ihren Vertrag; die aktuellen Recherche-URLs und Herkunftslinks wurden berichtigt. Alle 40 tatsächlichen Browserfälle bestehen; neun reale Downloadpaare sind schema- und inhaltsgleich. Bloße Beispielanzeige, erklärtes Nichtunterstützen und das Öffnen von Registerstartseiten werden in der Funktionsmatrix ausdrücklich als Grenzen ausgewiesen. Vollständige Firmensuche, eigene Familien-/Vermögenspflege, Fallablage und Vorschlagsbelegbindung bleiben offen. Nachweis und Funktionsmatrix (historical local source: `../../../nachweise/referenzpilot-20261030/funktionspruefung-013.json`).
