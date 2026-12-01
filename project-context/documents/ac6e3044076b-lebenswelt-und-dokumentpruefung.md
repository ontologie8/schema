# Lebenswelt, Eigentumsnachweise und Dokumentprüfung

Stand: 30.10.2026 · Entwicklungsprofil 0.1.0 · CC-BY-4.0

## Auftrag vor Implementierung

Die ergänzenden Benutzeraufträge erweitern den Referenzprüfer um Dokumentprüfung, Kommunen mit Zeitstrahl, Familie und Lebensverlauf sowie finanzielle und körperliche Vermögensgegenstände mit Nachweisen. Diese Lieferung ergänzt einen neutralen, erweiterbaren Ereignis-/Aussagenvertrag und ausführbare synthetische Abfragen. Ein allgemeines Rechtsentscheidungs- oder Betrugserkennungssystem ist nicht Teil dieses technischen Piloten. Der frühere Kern-/Finanzmodul- und Paketstand bleibt unverändert.

Umfang: RDF-Begriffe und JSON-Vertrag für Entitäten, belegte Aussagen, Ereignisse, Rechtsquellenprofile und zwei Zeitdimensionen. Personen behalten ihre interne Identität unabhängig von Namen, Dokumenten und Geschlechtseintrag. Familie, Organisationen, Konten, Depots, Fonds, Aktien, Kryptowerte, Wallets, Fahrzeuge, Schmuck, Kunst, Gold, Immobilien, Rechte und Verbindlichkeiten lassen sich verknüpfen. Neue Typen werden über stabile URIs ergänzt. Keine Echtdaten in lokalen Schema-Beispielen.

## Aussagen und Ereignisse

Ehe, Partnerschaft, Trennung, Scheidung, rechtliche/biologische/soziale Elternschaft, Adoption, Sorge, Vormundschaft, Unterhalt, Unterstützung, Namensänderung und Geschlechtseintrag sind getrennte Arten. Trennung beendet nicht automatisch die Ehe; Adoption oder Änderung eines Geschlechtseintrags überschreibt keine Personenidentität oder belegte Elternbeziehung. Lebensereignis, Behauptung und Rechtswirkung bleiben unterscheidbar. Die technische Prüfung trifft keine Entscheidung über Wirksamkeit oder Familienstatus.

Für Rechtsfragen führt das Profil Rechtsraum, Quellenfassung, Geltungsintervall, zulässigen Anwendungsbereich und offenen Prüfstatus. Heutige Regeln werden nicht auf frühere Sachverhalte projiziert. Frühere Staaten, Gebietsstände, Verwaltungsgrenzen und unbekannte Übergangsregeln werden nicht durch ein heutiges Deutschland-Kennzeichen ersetzt. Die ersten Quellenprofile verweisen unter anderem auf BGB § 1754 und SBGG § 11; sie sind keine vollständige Kodierung des Familienrechts.

Eigentum, Besitz, Verwahrung, Nutzungsrecht, wirtschaftliche Zuordnung, Pfand, Eigentumsvorbehalt, Leasing, Darlehen und Vertretung sind eigene Aussagen. Konto und Depot sind nicht das enthaltene Instrument; ein Fondsanteil ist nicht identisch mit dessen Anlagen. Wallet-Adresse, Fahrzeugzulassung oder Rechnung sind allein kein Eigentumsbeweis. Kaufvertrag, Zahlung, Übergabe, Schenkungs-/Nachlassbeleg und weitere Rechtsnachweise stützen jeweils bezeichnete Behauptungen. Widersprüche und bestrittene Zuordnungen bleiben erhalten.

Zeitstrahlen unterscheiden Sachereignisse von Bewertungen und Quellenkorrekturen. Eine Bewertung nennt Menge, Einheit, Währung, Methode, Quelle und Stichtag; ohne diese Angaben gibt es keinen automatischen Gesamtvermögenswert. Ein Vermögensobjekt darf über mehrere Ansichten nicht doppelt gezählt werden. Echtes Bank-, Depot- oder Blockchain-Tracking sowie Schlüssel-/Seed-Verwaltung werden nicht eingerichtet.

## Dokumentprüfung und Grenzen

Ein Scan kann lesbare Felder und Maschinenlesezonen liefern. Der Pilot prüft ICAO-MRZ-Formate TD1 und TD3, dokumentierte Prüfziffern, Kalenderdaten und den Abgleich mit separat angegebenen sichtbaren Feldern. Unbekannte Jahrhundertzuordnung bleibt offen. Deutsche Personalausweis-Seriennummern werden nach dem Zeichenbestand der PAuswV Anlage 3 geprüft; andere Dokumenttypen erhalten eigene Profile. Prüfziffern werden nie als Dokumentechtheit ausgegeben.

OCR liefert unsichere Beobachtungen: keine stillen Ersetzungen wie O→0, I→1 oder B→8. Eine nummerische Abweichung kann auch ein Lesefehler sein. Ein Foto-/Scan kann UV-, Hologramm-, Material-, Chip- oder Signaturprüfung nicht ersetzen. Echtheit, Sperrstatus, Inhaberschaft, Liveness und rechtliche Identifizierung bleiben unausgeführt. Führerschein-Dokument, Gültigkeit der Karte, einzelne Fahrerlaubnisklassen, Beschränkungen und Entziehung sind getrennte Aussagen; ohne verifizierte Methode wird keine nationale Prüfzifferberechnung behauptet. Lokale OCR-Anbindung wird als begrenzter Adapter vorbereitet, nicht mit einer ungeprüften Cloud-OCR ersetzt.

Adressabweichungen ergeben einen Prüfpunkt mit Quellen-/Dokumentdatum; Umzug, Nebenwohnsitz, Auslandsanschrift oder veralteter Beleg können unterschiedliche Anschriften erklären. Der Pilot erstellt kein pauschales Betrugsrating über Familienverlauf, Geschlecht, Herkunft oder andere persönliche Merkmale.

## Kommune und Zuständigkeit

Eine Kommune hat interne Identität, datierte amtliche Kennungen, Namen, Gebiet und Beziehungen zu Vorgängern/Nachfolgern. Fusion, Eingemeindung, Teilung, Umbenennung und Gebietswechsel sind unterschiedliche Ereignisse. Rechtsträger, Ortsteil, Postort und zuständige Behörde sind getrennt. Die aktuelle Übersicht basiert auf dem bereits vorhandenen BKG-Stand 01.01.2026. Der Zusammenschluss zu Oberzent zum 01.01.2018 wird als begrenzter amtlich belegter Beispiel-Zeitstrahl außerhalb der synthetischen Schema-Beispiele geführt. Eine vollständige kommunale Historie Deutschlands wird nicht behauptet.

Bürgerbüro, Meldebehörde, Standesamt, Registergericht und andere Stellen erhalten eigene fachliche und zeitliche Zuständigkeitsnachweise. Aus dem Kommunennamen wird keine vollständige heutige Behördenzuständigkeit abgeleitet. Die Übersicht bietet einen Quellen-/Rechercheweg und kennzeichnet fehlende Zuständigkeitsnachweise.

## Akzeptanz und Review vor Code

LW-01: Referenzen und Quellen müssen existieren; interne Identitäten bleiben von Namen, Typen und Kennungen unabhängig. Stabile URI-Typen erlauben Erweiterung.

LW-02: Eine Abfrage trennt fachlichen Stichtag und Wissensstichtag, berücksichtigt spätere Korrekturen erst ab Erfassung und erhält widersprechende Aussagen. Unbekannte Gültigkeit wird separat offen geführt.

LW-03: Synthetische Familie zeigt Trennung ohne automatische Ehebeendigung, Scheidung mit eigener Aussage, unterschiedliche Elternrollen, Adoption und Personenstandänderung ohne Identitätswechsel.

LW-04: Synthetisches Vermögen zeigt Konto, Depot, Aktie, Fonds, Kryptowert, Wallet, Fahrzeug, Schmuck, Kunst und Gold. Zahlung, Übergabe, Besitz, Eigentumsbehauptung, Belastung und Bewertung bleiben getrennt und aus Quellen rekonstruierbar. Keine automatische Rechtsbestätigung oder Kursabfrage.

LW-05: MRZ-Prüfungen besitzen unabhängige ICAO-Erwartungen, Zeichen-/Prüfziffer-/Datumsfehler und Nichtwissen. Scans werden nicht an externe Dienste gesendet. Kein Echtheits- oder Betrugsurteil aus Syntax.

LW-06: Aktuelle Kommunenliste und ein belegtes historisches Beispiel sind vom vollständig synthetischen Modell getrennt. Fehlende Zuständigkeiten bleiben offen.

LW-07: Neue Artefakte werden lokal geprüft und als Entwicklungsstand nach SaC8 übernommen; keine Produktivaktivierung oder echte privaten Daten.

Plan und internes Review: Zuerst diese fachlichen Grenzen und Primärquellen festhalten; dann den zusätzlichen Vertrag und synthetische Beispiele bauen, Abfragen und MRZ-Prüfungen testen, Quellenstände getrennt aufbereiten und die Benutzeransicht erweitern. Alternative eines einzigen Personen-/Eigentümerstatus wird verworfen, weil sie Zeit, Rolle und Beweisgrenze vermischt. Wesentliche Risiken sind falsche Identitätszusammenführung, rückwirkende Rechtsanwendung und rechnerisch plausible gefälschte Daten. Getrennte Prüfungen und explizite Nichtausführung reduzieren diese Risiken, ersetzen aber kein fachliches Review.

## Ergänzter Auftrag: Genogramm und Beteiligungsgraph

Darstellungskonvention: Grundsymbole nach der geschlechtsinklusiven NSGC-Pedigree-Nomenklatur 2022 (Kreis für Frau/Mädchen, Quadrat für Mann/Junge, Raute bei nicht festgelegtem Darstellungsmerkmal). Das Darstellungsmerkmal wird ausdrücklich erfasst und nicht aus Namen, Geburtsgeschlecht, Rechtsgeschlecht oder Beziehungen abgeleitet. Die nichtmedizinischen Beziehungs- und Belegmarkierungen sind als eigene Profilerweiterung mit Legende ausgewiesen; vollständige klinische NSGC-Konformität wird nicht behauptet. Quelle: https://pubmed.ncbi.nlm.nih.gov/36106433/ und die veröffentlichte NSGC-Fassung.

LW-08: Interaktiver Zeitfilter erzeugt ein Genogramm und einen separaten Beteiligungs-/Organisationsgraphen aus demselben ausgewählten fachlichen und Wissensstand. Offene Darstellungsmerkmale und bestrittene Beziehungen bleiben erkennbar; Namens- oder Geschlechtseintragsänderung erzeugt keine neue Personenidentität.

LW-09: GmbH, AG, OHG, Verein und weitere Rechtsformen bleiben Typ-/Rechtsformangaben von Organisationen. Beteiligung, Mitgliedschaft, Stimmrecht, Geschäftsführung und Vertretung sind getrennte Kanten. Anteilskauf, Formwechsel, Verschmelzung, Spaltung, Auflösung, Liquidation, Insolvenzantrag und Verfahrenseröffnung sind getrennte Ereignisarten.

LW-10: Sichere deklarative Regelauswertung verwendet dreiwertige Logik (wahr/falsch/unbekannt), Zeit-/Rechtsraumfilter und unabhängige Erwartungen. Sie erzeugt lediglich einen Vorschlag mit Prüfgrenze. Der erste eng begrenzte Formwechsel-Regelentwurf bindet § 202 Abs. 1 Nr. 1 UmwG und verlangt einen belegten, im Anwendungsbereich liegenden Formwechsel sowie eine bestätigte Registereintragung. Fehlende Angaben sind unbekannt; sämtliche sonstigen Voraussetzungen, Ausnahmen, Steuerfolgen und Fachfreigaben bleiben offen. § 191 und § 272 UmwG sowie § 27 InsO werden als zusätzliche Quellenprofile geführt, nicht als vollständige ausführbare Regelwerke.

Review: Keine allgemeine Alles-ist-erlaubt/Alles-ist-verboten-Matrix und keine pauschale Insolvenzfolge. Ein Regelprofil muss Rechtsfassung, Geltung und offenen Reviewstatus ausweisen. Die aktuellen Normtexte belegen keine historischen Fassungen. Das System ist für weitere geprüfte Regeln erweiterbar; eine vollständige Kodierung aller Gesetze wird nicht behauptet.
