# Berufsregister, Gerichte und spätere beA-/beN-Anbindung

Stand: 30.10.2026 · Entwicklungsprofil 0.1.0 · CC-BY-4.0

## Auftrag und Umfang

Die Benutzeraufträge ergänzen Gerichtsverzeichnisse mit Anschrift, Querverweis und Hierarchie sowie Anwalts-/Notarverzeichnisse mit späterer Validierung über berechtigte API-Zugänge. Umgesetzt wird ein recherchierter Quellen-/Adaptervertrag (historical local source: `../../../profile/referenzpruefung/0.1.0/berufsregister-und-gerichte.json`), ein Quellenzugang in der lokalen Oberfläche und ein strukturierter Belegweg. Keine fremde Verzeichnisdatenbank wird kopiert, keine persönliche Zulassung ohne tatsächliche Einzelprüfung bestätigt. Kein beA-/beN-Login, keine Zertifikatsinstallation und keine Nachricht.

## Aussagekraft und Herkunft

Das [Bundesweite Amtliche Anwaltsverzeichnis](https://www.brak.de/service/verbraucherinformationen/anwaltssuche/) ist der von der BRAK genannte Weg zur Prüfung einer anwaltlichen Zulassung. Der Eintrag muss zur Person und zur jeweiligen Kanzlei-/Berufsrolle passen. Eine ergänzende Kontaktplattform wie [anwalt.de](https://info.anwalt.de/datenschutz) ist ein eigener Hinweis mit anderen Nutzungsbedingungen, kein Ersatz dieses amtlichen Nachweises. Es gibt keine automatische Portalabfrage im Pilot.

Die [Notarsuche der Bundesnotarkammer](https://www.notar.de/notarsuche) erschließt Notarinnen/Notare, Amtssitz und Kammerbezug. Laut [beN-FAQ](https://onlinehilfe.bnotk.de/einrichtungen/bundesnotarkammer/besonderes-elektronisches-notarpostfach/allgemeine-informationen/faq.html) wird ein Postfach je Amtstätigkeit eingerichtet; dieselbe Person kann mehrere Amtstätigkeiten besitzen. Postfach-ID, Person und Amtstätigkeit sind getrennte Referenzen.

[Amtliche Gerichtssuche](https://www.justiz.bayern.de/gerichte-und-behoerden/gerichtssuche/) verweist auf die bundesweite Orts-/Gerichtsdatei. Rechercheoberfläche, Rohdatenbezug und Wiederverwendungsrecht sind gesonderte Fragen; der Pilot behauptet keine frei verfügbare nationale Gerichts-API. Ein Beispiel für tatsächlich veröffentlichte Anschriften ist die [amtliche Seite des Amtsgerichts Wiesbaden](https://ordentliche-gerichtsbarkeit.hessen.de/landgerichtsbezirk-wiesbaden/amtsgericht-wiesbaden). Behördendaten werden außerhalb der synthetischen Schema-Beispiele gehalten.

## Getrennte Relationen und Zustände

Gerichtsbarkeit, sachliche und örtliche Zuständigkeit, Gerichtsbezirk, Registeraufgabe, Rechtsmittelbezug, Dienstaufsicht und Trägerebene Bund/Land sind eigene zeitabhängige Relationen. Die Folge Amtsgericht–Landgericht–Oberlandesgericht–Bundesgerichtshof ist eine Typenorientierung für die ordentliche Gerichtsbarkeit, kein stets geltender Instanzenzug. Verwaltungs-, Arbeits-, Sozial- und Finanzgerichtsbarkeit haben eigene Strukturen. Keine automatische Fallzuständigkeit aus PLZ, Anschrift oder Instanzebene.

Berufsberechtigung, aktueller Berufsstatus, Identität, Kanzlei/Amtstätigkeit, Anschrift, Kammer/Aufsicht, SAFE-ID und technische Erreichbarkeit werden separat geprüft. Ein technisch erreichbares Postfach erhält keinen pauschalen Wahrheitsstatus. Aktuelle API-Daten bleiben an Antwortfassung, geprüfte Herkunft, konkreten Prüfzeitpunkt, Rolle und Zweck gebunden.

## Akzeptanz und Review

BG-01: Die Oberfläche bietet die recherchierten amtlichen und ergänzenden Quellen mit Herkunft und Prüfgrenze an; kein kommerzielles Profil wird als amtliche Zulassungsprüfung ausgegeben.

BG-02: Manuelle Berufs-/Gerichtsverweise sind als strukturierte Hinweise mit Subjekt, Rolle, Kennung, Quellen-/Belegreferenz und Stichtag erfassbar. Das Ausfüllen eines Formulars ist keine gelesene Registerauskunft.

BG-03: beA/beN bleiben technisch als nicht angebundene Adapter gekennzeichnet. Vor tatsächlicher Anbindung sind aktuelle offizielle Schnittstelle, zugelassener Zugang, Authentisierung, Zertifikate, Berechtigungen und Fehler-/Nachweisverfahren separat zu prüfen. Historische Schnittstellenbeschreibungen werden nicht als aktuelle API-Freigabe behandelt.

Plan und internes Review: Quellen verifizieren, Profil und Grenzen festhalten, vorhandenen neutralen Belegworkflow erweitern, negative Status prüfen und als Entwicklungsstand bereitstellen. Vollständige Registerübernahme ohne dokumentierten zulässigen Zugang wird verworfen. Hauptfehlerquelle ist die Gleichsetzung von Postfach, Person, Zulassung und Mandat; die getrennten Prüfdimensionen verhindern diese Gleichsetzung im Vertrag.
