# Autofill und prüfbare Referenzdaten für Adressen und Flurstücke

Stand: 30.10.2026 · Diskussionsnotiz und erste Quellenrecherche · CC-BY-4.0

## Anlass und Arbeitsauftrag

USER-CONFIRMED: Die Idee soll für eine spätere gemeinsame Diskussion erhalten bleiben: Ist eine validierbare Autofill-Logik als Teil des Schemas sinnvoll? Woher kommen öffentlich zugängliche Referenzinformationen im Alltag, etwa Adressen, Flurstücke, Bodenrichtwerte und Bankleitzahlen? Wie lassen sich Änderungen über die Lebenszeit, Gebietsreformen, Krieg, Krise, Abriss und historische Staats- und Verwaltungszugehörigkeiten belegen und abfragen? Erster räumlicher Fokus sind Deutschland und die Bundesländer.

Umfang dieser Lieferung: Brainstorm, Quellenübersicht, Prüfbedarf und ein möglicher erster Pilot. Keine Implementierungsentscheidung, kein Datenimport, keine Dienstinstallation und kein automatisches Monitoring. Plan: vorhandenen Zeitvertrag abgleichen, primäre Datenanbieter recherchieren, Begriffe und Zugangsgrenzen trennen, Diskussionsfragen speichern und lokale Dokumentverweise prüfen. Risiko ist vor allem scheinbare Gewissheit aus einer passenden Zeichenfolge oder einer aktuellen Karte.

Prüfziele dieser Notiz: DN-01 erhält den Diskussionswunsch und die historischen Fragen; DN-02 benennt Quellen mit unterschiedlichem Zweck und Zugang; DN-03 beschreibt Identität, Zeit und Prüfbarkeit; DN-04 trennt Recherche, Entwurf und tatsächliche Datenvalidierung. Diese Dokumentationsziele ersetzen keine fachlichen AC-IDs.

## Erste Einschätzung

Ergänzende Architekturprüfung vom 30.10.2026: Versionierte Freigaben und schnelle Datenabfragen mit SharePoint (historical local source: `sharepoint-freigaben-und-performance-20261030.md`) konkretisiert die gewünschte Arbeitsweise nach GitOps-Prinzipien, die 5.000er-Schwelle, Paketfreigaben und einen aus freigegebenen Daten aufgebauten Suchindex. Die Struktur ist ein Vorschlag, keine bereits implementierte Cloud-Bereitstellung.

INFERENCE: Ein gemeinsamer Vertrag für Referenzdaten, Vorschläge, Quellenbindung und Validierung ist hilfreich. Die konkrete Bedienung, externe Abfrage und Speicherung gehören zur nutzenden Anwendung. Das Schema kann definieren, welche Informationen ein Vorschlag und seine Prüfung enthalten müssen; ein Schema allein führt keine Netzabfrage aus und bestätigt keine Tatsache.

Die bisherigen [Zeit- und Herkunftsstrukturen](../../docs/de/architektur/zeit-und-bewertungen.md) und [Quellenbefunde](87ca1cc3a709-quellenbefunde-und-pruefnachweise.md) bieten dafür eine Grundlage. Die fachliche Erweiterung wäre ein wiederverwendbares Referenzdatenprofil mit eigenständigen Adress-, Gebäude-, Kataster-, Verwaltungs- und Bankprofilen. Es wäre weder ein vollständiges Register der Welt noch bereits eine produktive Historisierung.

Vorgeschlagener Ablauf: Eingabe erhalten → Kandidaten suchen → Quellen und Stände anzeigen → Mehrdeutigkeit und Widersprüche prüfen → Auswahl beziehungsweise fachliche Bestätigung dokumentieren → verwendeten Stand nachvollziehbar binden. Ein bestehender bestätigter Wert wird durch einen neuen Vorschlag nicht still überschrieben.

## Die Gegenstände getrennt halten

| Gegenstand | Modellidee und Grenze |
| --- | --- |
| Adresse | Strukturierte Lage- oder Zustellbezeichnung mit zeitabhängigem Namen, Hausnummer und Verwaltungsbezug. Zeichenfolge ist kein universeller Primärschlüssel. |
| Standort | Räumlicher Bezug mit Geometrie, Koordinatenreferenzsystem und Genauigkeit; bleibt von postalischer Schreibweise getrennt. |
| Gebäude | Physisches Objekt mit Bau-, Änderungs-, Abriss- oder Zerstörungsereignissen. Ein Neubau an derselben Adresse braucht eine eigene Identität. |
| Flurstück | Katasterobjekt mit Herkunftskennung und fachlicher Historie. Teilung oder Vereinigung kann neue Identitäten und mehrere Vorgänger/Nachfolger erzeugen. |
| Grundstück und Rechte | Eigener rechtlicher Bezug; keine automatische Gleichsetzung mit einem Flurstück. Der Adress- oder Geometrietreffer beweist weder Eigentum noch eine Belastung. |
| Verwaltungseinheit | Staat, Land, Kreis, Gemeinde oder anderer Gebietstyp mit zeitabhängiger Bezeichnung, Kennung, Grenze und Zugehörigkeit. |
| Postleitzahlgebiet | Postalische Gliederung; nicht als Gemeindegebiet oder stabiler Gemeindeschlüssel behandeln. |
| Referenzkennung | Anbieter, Namensraum, Kennungswert, Gültigkeit und gegebenenfalls Versionsstand zusammen speichern. Interne Identität und externe Kennung trennen. |

INFERENCE: Adresse ↔ Gebäude ↔ Flurstück ↔ rechtliches Grundstück sind Beziehungen mit möglicher Mehrfachzuordnung. Eine Adresse kann mehrere Objekte erschließen; ein Objekt kann mehrere Adressen besitzen. Ein Punkt im Flurstück ist ein räumlicher Kandidat, noch kein belastbarer rechtlicher Zuordnungsnachweis. Eingangskoordinaten, Grenzlagen und Lagegenauigkeit beeinflussen das Ergebnis.

## Öffentliche Quellen und Datensätze

VERIFIED bezeichnet hier den gelesenen Produkttext oder Metadatensatz. Es bezeichnet keinen getesteten Datenimport, keine Vollständigkeitsprüfung und keine Garantie für aktuelle Erreichbarkeit einer API. Lizenz und Zugangsbedingungen sind je konkretem Produkt, Stand und Dienst zu prüfen. Sichtbarkeit im Web, kostenloser Bezug und offene Weiterverwendung sind unterschiedliche Eigenschaften.

| Bereich | Quelle | Gelesener Befund und geplanter Nutzen |
| --- | --- | --- |
| Gebäudeadressen Hessen | [HVBG Open Data](https://hvbg.hessen.de/geoinformation/open-data) | VERIFIED: georeferenzierte Gebäudeadressen, Hausumringe, Verwaltungsgrenzen und Katasterdaten ohne Eigentümer werden über verschiedene Bezugswege angeboten. Geeignet als amtlicher Ausgangspunkt für den Hessen-Piloten. |
| Flurstücke Hessen | [INSPIRE-WFS HE Flurstücke/Grundstücke ALKIS](https://www.geoportal.hessen.de/spatial-objects/710) | VERIFIED: Metadaten nennen Flurstücke und Katasterbezirke, eine API-Beschreibung und einen WFS; ausgewiesene Lizenz dl-de/zero-2-0. Dienstsemantik und vollständiger Datenumfang bleiben vor Integration zu prüfen. |
| Bodenrichtwerte Hessen | [WFS HE BORIS 2024](https://www.geoportal.hessen.de/spatial-objects/864/collections/) | VERIFIED: ausdrücklich Stichtag 01.01.2024, unter anderem zonale Bodenrichtwerte, ausgewiesen dl-de/zero-2-0. Als datiertes Beispiel gefunden; keine Behauptung, dies sei der neueste Stand. Der passende Bewertungsstichtag muss gewählt werden. |
| Verwaltungsgebiete Deutschland | [BKG VG250](https://gdz.bkg.bund.de/index.php/default/open-data/verwaltungsgebiete-1-250-000-stand-01-01-vg250-01-01.html) | VERIFIED: hierarchische Verwaltungseinheiten und Grenzen, stichtagsbezogene Ausgaben und Archiv; Lizenzhinweise dl-de/by-2-0. Generalisierter Maßstab 1:250.000: für Verwaltungsübersichten, nicht zur Flurstücksgrenzbestimmung. |
| Gemeindeidentifikation und Änderungen | [Destatis GV-ISys](https://www.destatis.de/DE/Themen/Laender-Regionen/Regionales/Gemeindeverzeichnis/_inhalt.html) | VERIFIED: AGS/ARS, Namen und zeitbezogene Ausgaben; Namens-/Gebietsänderungen und Archivbestände. Die angegebene Postleitzahl bezieht sich auf den Verwaltungssitz und ist kein vollständiges Postleitzahlverzeichnis. |
| Deutschlandweite amtliche Geokodierung | [BKG Geokodierungsdienst Bund](https://gdz.bkg.bund.de/index.php/default/webdienste/funktionale-geodatendienste/geokodierungsdienst-opensearch-fur-adressen-und-geonamen-bund-gdz-geokodierung-bund.html) | VERIFIED: Produkt und Nutzungsbedingungen vorhanden. OPEN: Verfügbarkeit und Nutzungsberechtigung für unsere konkrete Anwendung. Ein Dienst für Bundesnutzer ist nicht automatisch ein frei verwendbarer öffentlicher Autofill-Endpunkt. |
| OSM und Geokodierung | [Nominatim-Nutzungsrichtlinie](https://operations.osmfoundation.org/policies/nominatim/) | VERIFIED: öffentliche Instanz begrenzt auf höchstens eine Anfrage pro Sekunde, Attribution und weitere Bedingungen; clientseitiges Autocomplete ist untersagt. Das gilt für diese öffentliche Instanz. Eigener Betrieb oder Anbieter benötigen eigene Prüfung. |
| Bankleitzahlen und BIC | [Deutsche Bundesbank](https://www.bundesbank.de/de/aufgaben/unbarer-zahlungsverkehr/serviceangebot/bankleitzahlen) | VERIFIED: herunterladbare Bankleitzahlendatei, quartalsweise Gültigkeitsstände und BIC-Ableitung. Als Beispiel nennt die Seite am Lesetag den Stand 07.09.–06.12.2026. Ein Banktreffer bestätigt kein Konto und keinen Kontoinhaber. |
| Historische Karten Hessen | [Geoportal Hessen, Anwendungen](https://www.geoportal.hessen.de/apps/) | VERIFIED: historische topografische Karten, Zeitschnitte unter anderem 1900/1945/1970/1990 und historische Katasterkarten hessischer Städte werden beschrieben. Räumlicher/zeitlicher Umfang und Rechte sind pro Sammlung zu prüfen. |
| Suche nach weiteren öffentlichen Daten | [GovData FAQ](https://data.gov.de/informationen/faq) | VERIFIED: übergreifender Einstieg; auch eingeschränkt nutzbare Daten können enthalten sein. Ein Katalogeintrag erteilt keine pauschale offene Lizenz. |
| Wetter und Klima als spätere Ergänzung | [DWD Open Data](https://opendata.dwd.de/) | VERIFIED: öffentliche Verzeichnisse für Wetter sowie Klima/Umwelt. OPEN: Auswahl passender Produkte, Lizenz, Beobachtungszeit, Auflösung und Qualitätskennzeichen. Keine Ableitung eines Gebäudeschadens allein aus einem Wetterdatensatz. |

BORIS ist ein Bodenrichtwertsystem. Für aktuelle und historische Werte müssen Zone, Wertstichtag, Merkmale und Quelle zusammenpassen; eine räumliche Zuordnung ist keine individuelle Immobilienbewertung. Kataster beschreibt eine andere Sache als Grundbuch und BORIS.

VERIFIED: Die [hessische Justiz](https://ordentliche-gerichtsbarkeit.hessen.de/themen-der-ordentlichen-gerichtsbarkeit/haus-und-wohnung) beschreibt Eigentum und Rechte als Grundbuchinhalte und verlangt für die Einsicht ein berechtigtes Interesse. Für elektronischen Zugang nennt das [Justizministerium Hessen](https://justizministerium.hessen.de/buergerservice/online-dienstleistungen/elektronisches-grundbuch) berechtigte Nutzer. Eigentümer und Belastungen sind daher kein öffentlicher Autofill-Datensatz. Geschützte Daten gehören gegebenenfalls in die autorisierte Fachanwendung, nicht in dieses Forschungsprojekt.

## Deutschland und die Bundesländer

ASSUMPTION für einen späteren Pilot: Deutschlandweiter Verwaltungsbezug über Destatis/BKG, vertiefte Adress-/Katasteranbindung zunächst in Hessen. Andere Länder werden über denselben Vertrag, aber eigene Quellenprofile angeschlossen. Ein gemeinsames Fachmodell begründet keine bundesweit identische Dienstverfügbarkeit.

Die erste Länderinventur soll Baden-Württemberg, Bayern, Berlin, Brandenburg, Bremen, Hamburg, Hessen, Mecklenburg-Vorpommern, Niedersachsen, Nordrhein-Westfalen, Rheinland-Pfalz, Saarland, Sachsen, Sachsen-Anhalt, Schleswig-Holstein und Thüringen getrennt führen. Nur Hessen ist hier inhaltlich vertieft recherchiert. Für die anderen 15 Länder bleiben Anbieter, konkretes Produkt, Datenlizenz, Adress-/Flurstücksabdeckung, Schnittstelle, Historientiefe und Aktualisierung offen.

Der [GDI-DE-Einstieg zu Ländergeoportalen](https://www.geoportal.de/apps/land) wurde in der Suche gefunden; der direkte Abruf scheiterte. Er ist ein Recherchehinweis, kein verifizierter Adapterkatalog. Vorhandene Landesarchive und kommunale Bekanntmachungen sind besonders für Umbenennungen, Gebietsreformen und ältere Katasterstände zu ergänzen.

Historische Staatsbezeichnung, Staatsidentität, Staatsgebiet, Verwaltungsstruktur und Rechtsraum benötigen getrennte Aussagen. Als historische Bezugspunkte stehen Grundgesetz/Bundesrepublik 1949 und deutsche Einheit am 03.10.1990 im Raum; für den zweiten Bezug siehe [Deutscher Bundestag](https://www.bundestag.de/dokumente/textarchiv/wahlperioden-11-201814). Daraus folgt keine einzige universelle Lebensdauer eines Objekts „Deutschland“. Vor- und Nachkriegszuordnungen, BRD/DDR, Besatzungsgebiete und spätere Grenz-/Gebietsänderungen müssen quellenbezogen modelliert werden. Eine heutige Deutschland- oder Bundeslandkennung darf nicht still rückwirkend auf historische Urkunden übertragen werden. Die Frage nach völkerrechtlicher Kontinuität bleibt von diesem Adressmodell getrennt.

## Lebenszyklus und Zeitachsen

INFERENCE: Nicht für jede Adresse muss sofort eine lückenlose historische Biografie entstehen. Nötig ist ein Vertrag, der die belegte Historie erhalten, unbekannte Abschnitte zeigen und bei Bedarf vertieft werden kann. Umfang und Beweistiefe folgen dem Anwendungszweck.

Der vorhandene Zeitvertrag unterscheidet fachliche Gültigkeit und Wissenszeit. Für externe Referenzen kommen Datenstand des Anbieters, Veröffentlichungszeit, Abrufzeit und gegebenenfalls juristisches versus statistisches Wirkungsdatum als eigene Angaben hinzu. Diese Zeitpunkte werden nicht automatisch gleichgesetzt. Eine Datenbankversionszeit beweist keinen Bau-, Abriss- oder Rechtsänderungstermin.

| Ereignis | Vorgeschlagene Modellwirkung | Erforderlicher Prüfpunkt |
| --- | --- | --- |
| Straße umbenannt oder Hausnummer geändert | Bisherige Bezeichnung beenden und neue Bezeichnung zuordnen; Objektidentität gesondert beurteilen | Amtliche Bekanntmachung, Wirksamkeitsdatum, betroffene Objekte |
| Gemeinde eingegliedert oder Gebiet geändert | Verwaltungsbeziehung und Kennungszuordnung mit Gültigkeit fortschreiben | Rechtsgrundlage, alter/neuer Gebietsstand, Geometrie |
| Flurstück geteilt oder vereinigt | Vorgänger/Nachfolger und neue Objektidentitäten führen | Katasterfortführung, Kennungen, Datum, Grenzen; Flächensummen nur mit Toleranz und Kontext |
| Gebäude abgerissen und später neu gebaut | Ende des alten Gebäudes, neue Gebäudeidentität; Adressfortdauer separat | Ereignisnachweis; kein Abriss allein aus fehlendem Karteneintrag |
| Krieg oder Katastrophe | Ereignis und mögliche Auswirkungen getrennt belegen | Betroffenheit des konkreten Objekts, Quellenlage, ungenaue Zeiträume |
| Quelle korrigiert eine ältere Angabe | Neue Wissensrevision mit Korrekturbezug | Unterschied zwischen Quellenkorrektur und realem Änderungsereignis |
| Eintrag nicht mehr auffindbar | Zunächst unbekannte Abdeckung oder fehlender Treffer | Dienstfehler, Filter, veraltete Kennung oder tatsächlicher Untergang unterscheiden |

Zeitintervalle verwenden die bestehende Konvention mit eingeschlossenem Beginn und ausgeschlossenem Ende, soweit die Grenzen tatsächlich bekannt sind. Unbekannte Enden, ungefähre Daten und widersprechende Quellen bleiben ausdrücklich erhalten. Zusammenlegung, Trennung, Namensgleichheit und rechtliche Nachfolge sind keine automatische Identitätsgleichheit.

## Autofill und Validierung als möglicher Vertrag

Ein Quellenprofil könnte enthalten: Quelle und Anbieter, fachlicher Zweck, Gebiet und Zeitabdeckung, Version der Schnittstelle, Produkt-/Releasekennung, externe Identitätsregeln, Lizenz mit Attribution, Zugangsart, Aktualisierung, Cache- und Archivierungsbedingungen sowie bekannte Grenzen. Priorität wird je Merkmal und Zweck festgelegt; „amtlich“ ist kein pauschaler Vorrang für jede Aussage.

Ein Kandidat könnte enthalten: ursprüngliche Eingabe, normalisierte Suchform, vorgeschlagene Werte, externe Objektkennung, Zuordnungsart, Geometrie und Genauigkeit, Quelle/Datenstand/Abrufzeit, Regelversion und Begründung, Prüfstatus, offene Konflikte sowie Übernahmeentscheidung. Ein numerischer Suchscore ist keine rechtliche Verlässlichkeit. Nutzereingabe und externer Vorschlag bleiben erkennbar.

| Prüfung | Was sie bestätigen kann | Was sie nicht bestätigt |
| --- | --- | --- |
| Syntax und Schema | Felder, Typen, erlaubte Zustände, notwendige Referenzen | Existenz oder Wahrheit |
| Kennung und Bestand | Kennung im gewählten Datenstand vorhanden, gegebenenfalls Nachfolger | Gültigkeit zu jedem anderen Zeitpunkt |
| Semantik | Straße/Hausnummer/Ort passend; AGS und PLZ nicht verwechselt | Zustellbarkeit oder rechtliche Objektgleichheit |
| Raumbezug | Kandidatenlage bei bekanntem Koordinatensystem und Toleranz | Vermessene Grenzsicherheit oder Eigentum |
| Zeitbezug | Datenstand und behauptete Gültigkeit passend, Wissen historisch auswählbar | Vollständige Geschichte eines Objekts |
| Quellen und Widersprüche | Herkunft, unabhängige Aussagen und Korrekturen nachvollziehbar | Wahrheit allein durch Mehrheit; Spiegel derselben Quelle zählen nicht unabhängig |
| Bankbezug | BLZ/BIC im datierten Verzeichnis; gesonderte formale IBAN-Prüfung als mögliche Erweiterung | Existenz, Deckung oder Inhaberschaft eines Kontos |
| Nutzung und Nachweis | Lizenz, Zugriff, Aufbewahrung und Verwendung dokumentiert | Allgemeine Weiterverwendungsfreigabe allein durch Webzugänglichkeit |

Mögliche getrennte Statuswerte: Kandidat, mehrdeutig, strukturell geprüft, quellenbezogen bestätigt, widersprüchlich, veraltet, fachlich übernommen. Das ist ein Entwurf für mehrere Prüfdimensionen, kein bereits beschlossenes lineares Freigabeverfahren. Offline, kein Treffer und aktuell unbekannt bleiben unterschiedliche Zustände.

## Live Lookup oder versionierte Datenbestände

INFERENCE: Eine Kombination ist voraussichtlich am sinnvollsten. Kleine, regelmäßig veröffentlichte Verzeichnisse wie BLZ und Verwaltungsschlüssel eignen sich für versionierte lokale Referenzstände. Adress-/Flurstückssuche kann bei Bedarf einen zugelassenen aktuellen Dienst nutzen. Für jede übernommene Aussage muss die verwendete Quelle rekonstruierbar bleiben. Ein Live-Ergebnis ist nur so aktuell wie der Datenbestand hinter dem Dienst.

Für die Nachweisbindung kommen Anfrageparameter, Provider/Endpoint, Abrufzeit, Release, Antwort-/Belegreferenz und Hash in Betracht; Rohantworten nur soweit rechtlich und technisch zulässig aufbewahren. Ein Hash beweist die Identität vorhandener Bytes, nicht deren Wahrheit; ohne erhaltenen oder reproduzierbaren Quellstand reicht er nicht für eine inhaltliche Nachprüfung. Spätere Stände werden als neue Kandidaten beziehungsweise Revisionen angeboten.

Das Schema definiert Frischeanforderungen und Fehlerzustände; die Anwendung organisiert Abfragen, Cache und zulässige Aufbewahrung. Kein automatischer Hintergrundabruf oder öffentlicher Dienst wird durch diese Notiz eingerichtet. Mandats- oder Personenkontext wird nicht als Suchzusatz an öffentliche Dienste gesendet.

## Synthetische Diskussionsbeispiele und Abfragen

Beispiel, vollständig erfunden: Ein Standort im „Musterweg 8“ gehört bis zu einem dokumentierten Termin zur Gemeinde A. Eine Gebietsreform ordnet ihn Gemeinde B zu, später wird die Straße umbenannt. Das Flurstück F-alt wird in F-neu-1 und F-neu-2 geteilt. Das alte Gebäude wird abgerissen; ein Neubau nutzt dieselbe Hausnummer. Jeder Wechsel besitzt eigene Quellen und Zeiten; die erneute Hausnummer macht den Neubau nicht zum alten Gebäude.

Beispiel einer verspäteten Erfassung: Die Reform gilt laut synthetischem Beleg ab 01.07.2000; die Anwendung erfasst ihn erst am 15.08.2000. Eine Abfrage „Gebietszugehörigkeit am 01.08.2000 nach heutigem Wissen“ kann B liefern. Für „bekannter Stand am 01.08.2000“ muss der damalige offene oder alte Kenntnisstand erhalten bleiben. Ohne tatsächlich gespeicherte ältere Revision ist dieser Stand nicht rekonstruierbar und darf nicht erfunden werden.

Später zu beantwortende Abfragen:

- Welche amtlichen Adresskandidaten passten zur Eingabe am gewählten Stichtag?
- Welche Flurstücke sind über explizite Beziehung beziehungsweise räumliche Näherung zugeordnet, und wie belastbar ist das?
- Welches Gebäude stand damals dort und welche Nachweise gibt es für Abriss oder Neubau?
- Wie lautete die damalige Gemeindezuordnung und welcher aktuelle Nachfolger ist belegt?
- Welche Aussage galt nach heutigem Wissen damals und welche kannten wir damals tatsächlich?
- Welcher Bodenrichtwertstand und welche Zone wurden verwendet?
- Welche BLZ-/BIC-Information war zum Zahlungsstichtag gültig?
- Welche Abschnitte sind nicht belegt, widersprüchlich oder nur grob zeitlich bestimmt?

## Offene Diskussionsfragen und möglicher erster Pilot

OPEN: Welche Bearbeitungsfälle brauchen nur bequeme Eingabe, welche eine belastbare Objektidentifikation und welche rechtliche Nachweise? Wie viel Historie soll bei einer neuen Adresse verlangt werden? Wer bestätigt Zuordnungen und wer darf spätere Korrekturen übernehmen? Welche Quellen dürfen wir speichern? Welche Daten werden projektspezifisch statt zentral gepflegt? Wie lassen sich Quelle und algorithmische Ableitung im Ergebnis sichtbar halten?

Vorschlag für später: Ein Hessen-Pilot mit synthetischen Eingaben, einem festgehaltenen Verwaltungsstand und einem zulässigen ALKIS-Produkt. Zunächst Kandidaten und Unsicherheit abbilden; danach Umbenennung, Gemeindewechsel, Flurstücksteilung, Abriss/Neubau und verspätete Quellenkorrektur als unabhängige Erwartungsfälle ergänzen. Ein kleiner BLZ-Pilot könnte den allgemeinen Quellen-/Versionsvertrag unabhängig vom komplexeren Raumbezug prüfen. Historische Staaten und alle 16 Länder sind Erweiterungsdimensionen, keine Voraussetzung für diesen ersten Versuch.

Review dieser Notiz: Adresszeichenfolge und Identität getrennt; Kataster/BORIS/Grundbuch getrennt; Mehrfachzuordnung und Nachfolge berücksichtigt; Quelle und Datenstand neben Live-Abruf erhalten; keine vollständige Historie behauptet. Die Recherche prüft Quellenbeschreibungen und Metadaten, keine produktiven Daten oder API-Ausgaben. Nächster Schritt: Die Idee gemeinsam diskutieren und erst danach den gewünschten Pilotumfang entscheiden.
