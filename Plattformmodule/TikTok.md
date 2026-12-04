Plattformmodul: TikTok

Version: 1.2
Stand: 04.12.2026
Status: Überarbeitet – gemeinsame Regeln auf Hauptquellen zurückgeführt; technische Prüfung offen
Dateipfad: Plattformmodule/TikTok.md

⸻

1. Zweck dieses Moduls

Dieses Modul beschreibt die geplante Integration von TikTok in das Redaktionsnetzwerk.

Es dokumentiert:

* die vorgesehene TikTok-Präsenz der sechs redaktionellen Identitäten,
* die redaktionelle Nutzung der Plattform,
* die Anforderungen an Videoformate und Veröffentlichungen,
* die plattformbezogenen Interaktionsregeln,
* die technische Anbindung,
* die verfügbaren Analyse- und Leistungsdaten,
* Datenschutz und Sicherheit,
* offene technische und organisatorische Entscheidungen.

Dieses Dokument ist eine eigenständige Übergabe- und Arbeitsgrundlage.

Es beschreibt den bisherigen Planungsstand. Nicht abschließend geprüfte Funktionen oder technische Möglichkeiten werden ausdrücklich als offen gekennzeichnet.

2. Abhängigkeiten zu anderen Handbüchern

Handbuch	Relevanz
Projektgrundlage.md	Projektziele, politische Grundlagen und Netzwerkstruktur
Redaktionshandbuch.md	Sechs Identitäten und redaktionelle Zuständigkeiten
Plattformhandbuch.md	Gemeinsame Regeln für Plattformen und Interaktionen
Technische-Architektur.md	Infrastruktur, Medienproduktion und Schnittstellen
Betriebs-und-Sicherheitskonzept.md	Berechtigungen, Freigaben, Datenschutz und Not-Aus
Entwicklungsstatus.md	Implementierungsstand und offene Entscheidungen

Die gemeinsamen Netzwerkregeln gelten auch für TikTok. Dieses Modul konkretisiert sie, sobald die plattformspezifischen Anforderungen geprüft und festgelegt sind.

3. Grundstruktur der TikTok-Präsenz

Das Netzwerk besitzt sechs eigenständige redaktionelle Identitäten.

Die geplante TikTok-Präsenz soll diese Identitäten getrennt abbilden.

Damit sind grundsätzlich sechs redaktionelle TikTok-Auftritte vorgesehen:

1. Bewegungsmedium
2. Protestmedium
3. Aktivistische Community
4. Satiremedium
5. Jugendkulturmedium
6. Dokumentation & Trends

Jeder Auftritt repräsentiert ausschließlich die jeweilige redaktionelle Identität.

Die genaue Einrichtung der Accounts, ihre Namen und ihre organisatorische Verwaltung sind noch festzulegen.

4. Redaktionelle Nutzung

Die Aufgaben, Schwerpunkte und allgemeinen Grenzen der sechs redaktionellen Identitäten stehen im Redaktionshandbuch.md. Die folgenden Listen enthalten nur mögliche Formatadaptionen für TikTok; sie ergänzen die Profile und beschließen keine neuen redaktionellen Regeln.

4.1 Bewegungsmedium

Mögliche TikTok-Formate:

* kurze dokumentarische Videos,
* Porträts von Initiativen und Bewegungen,
* Ausschnitte aus Reportagen,
* Hintergrundinformationen zu sozialen Bewegungen,
* visuelle Dokumentationen von Veranstaltungen.

4.2 Protestmedium

Mögliche TikTok-Formate:

* aktuelle Protestdokumentationen,
* kurze Demonstrationsberichte,
* dokumentarische Ereigniszusammenfassungen,
* Informationen zu Protesten und gesellschaftlichen Konflikten,
* visuelle Einordnung aktueller Ereignisse.

4.3 Aktivistische Community

Mögliche TikTok-Formate:

* Hinweise auf öffentliche Veranstaltungen,
* Informationen zu Initiativen,
* niedrigschwellige politische Bildung,
* Rückblicke auf gemeinschaftliche Aktivitäten,
* Informationen zu öffentlichen Beteiligungsmöglichkeiten.

4.4 Satiremedium

Mögliche TikTok-Formate:

* satirische Kurzvideos,
* visuelle Parodien,
* politische Pointen,
* humoristische Reaktionen auf aktuelle Ereignisse,
* Adaptionen geeigneter Internetformate.

4.5 Jugendkulturmedium

Mögliche TikTok-Formate:

* Musik- und Kulturberichte,
* Beiträge über Jugendkultur,
* Trends und kulturelle Ausdrucksformen,
* Streetwear und Subkulturen,
* Einordnung aktueller Internetkultur.

4.6 Dokumentation & Trends

Mögliche TikTok-Formate:

* dokumentarische Kurzvideos,
* spontane Beobachtungen,
* Alltagssituationen,
* visuelle Momentaufnahmen,
* Adaptionen aktueller Trendformate,
* dokumentarische Kurzkommentare.


5. Video- und Medienproduktion

TikTok ist für die Veröffentlichung von Videoinhalten vorgesehen.

Die zentrale Medienproduktion des Netzwerks soll die erforderlichen Inhalte bereitstellen.

Dafür sind insbesondere folgende Werkzeuge vorgesehen:

* FFmpeg für Videoschnitt und Formatkonvertierung,
* Python für automatisierte Verarbeitung,
* Whisper für Transkription und Audioverarbeitung,
* Pillow, SVG und ImageMagick für ergänzende Grafiken.

Die technische Produktionsarchitektur wird im Technische-Architektur.md beschrieben.

5.1 Plattformadaption

Die allgemeinen Anforderungen an die Plattformadaption stehen in Plattformhandbuch.md, Abschnitt 5. TikTok-spezifische Grenzwerte für Seitenverhältnis, Auflösung, Videolänge, Format, Größe, Bildrate, Ton und Untertitel sind anhand der offiziellen Dokumentation noch zu prüfen und werden erst danach als konkrete Vorgaben ergänzt.

5.2 Materialverwendung

Die verbindliche Materialreihenfolge und die Regeln zu Quellen, Urheberschaft und Nutzungsrechten stehen in Projektgrundlage.md, Abschnitt 6, sowie Plattformhandbuch.md, Abschnitt 15. TikTok-spezifische Rechtefragen, insbesondere zu Musik und Sounds, werden in Abschnitt 6 dieses Moduls festgehalten. Ungeklärte Rechte verhindern eine Veröffentlichung.

6. Trends und Plattformkultur

TikTok ist für die Beobachtung und Nutzung aktueller digitaler Trends vorgesehen.

Dazu gehören insbesondere:

* populäre Videoformate,
* Sounds und Musik,
* Hashtags,
* visuelle Trends,
* wiederkehrende Erzählweisen,
* virale Themen,
* kulturelle und gesellschaftliche Diskussionen.

Die Redaktionsagenten dürfen geeignete Trends entsprechend ihrem Profil aufgreifen.

Die Verwendung eines Trends ist kein Selbstzweck.

Ein Trend muss zum Inhalt und zur redaktionellen Identität passen.

6.1 Gesellschaftliche Relevanz und Reichweite

Gesellschaftliche Relevanz und Reichweitenpotenzial werden getrennt bewertet.

Ein virales Format ist nicht automatisch gesellschaftlich relevant.

Ein gesellschaftlich wichtiges Thema muss nicht zwangsläufig eine hohe Reichweite erzielen.

Die Gewichtung richtet sich nach dem jeweiligen redaktionellen Profil.

6.2 Sounds und Musik

Die Nutzung von Musik und Sounds muss hinsichtlich Nutzungsrechten und Plattformbedingungen geprüft werden.

Es darf nicht vorausgesetzt werden, dass ein auf TikTok verfügbarer Sound automatisch außerhalb der Plattform verwendet werden darf.

Die konkrete Nutzung kommerzieller und nichtkommerzieller Musik sowie die entsprechenden Rechtebedingungen sind noch zu prüfen.

7. Veröffentlichungsstrategie

Die gemeinsame Kalenderplanung, Priorisierung und Verschiebung von Beiträgen sind in Plattformhandbuch.md, Abschnitt 7, geregelt. Dieses Modul ergänzt nur TikTok-spezifische Planungsgrenzen; die technische Terminplanung ist noch zu prüfen.

8. Interaktionen

Die netzwerkweiten Interaktionsregeln stehen in Plattformhandbuch.md, Abschnitt 9. Sie regeln Kommentare, Direktnachrichten, Transparenz, Quellen aus öffentlichen Diskussionen und den Schutz kommentierender Personen.

8.2 Kommentare

Die inhaltlichen Regeln und die Begrenzung auf zwei eigene Antworten sind in Plattformhandbuch.md, Abschnitt 9.2, festgelegt. Ob und in welchem Umfang TikTok diese Aktionen über offizielle Schnittstellen unterstützt, ist noch zu prüfen.

8.3 Direktnachrichten

Die standardisierte Antwort, Weiterleitung und Grenze gegen automatische Privatgespräche stehen in Plattformhandbuch.md, Abschnitt 9.3. Verfügbarkeit und Berechtigungen bei TikTok sind noch zu prüfen; es wird keine nicht bestätigte Funktion vorausgesetzt.

8.4 Öffentliche Kommentare als Themenquelle

Die netzwerkweite Regel steht in Plattformhandbuch.md, Abschnitt 9.4. TikTok-spezifische technische Möglichkeiten werden erst nach Prüfung offizieller Funktionen ergänzt.

9. Account- und Rechteverwaltung

Die Accounts gehören organisatorisch zum Projektbetreiber.

Die alleinige uneingeschränkte administrative Kontrolle bleibt beim Projektbetreiber.

Technische Zugänge und Berechtigungen müssen auf die erforderlichen Funktionen begrenzt werden.

Vor der Einrichtung ist zu prüfen:

* welche Account-Rollen TikTok bereitstellt,
* welche Rechte für Veröffentlichungen erforderlich sind,
* welche Berechtigungen für Analysefunktionen erforderlich sind,
* welche offiziellen API-Zugänge verfügbar sind,
* welche Voraussetzungen für eine automatisierte Verwaltung gelten.

Die endgültige Rechtevergabe ist noch offen.

10. TikTok API und technische Anbindung

Die Integration darf ausschließlich über offizielle TikTok-Schnittstellen und ausdrücklich unterstützte Funktionen erfolgen.

Vor der Implementierung müssen die aktuellen offiziellen Dokumentationen und Zulassungsvoraussetzungen geprüft werden.

Insbesondere sind folgende Bereiche zu untersuchen:

* Authentifizierung und OAuth,
* Account-Verknüpfung,
* Videoveröffentlichung,
* Upload- und Veröffentlichungsstatus,
* Medienanforderungen,
* Kommentare und Antworten,
* Direktnachrichten,
* Account- und Leistungsdaten,
* Berechtigungen und Freigaben,
* Einschränkungen für automatisierte Anwendungen.

Nicht unterstützte Funktionen dürfen nicht durch inoffizielle technische Umwege nachgebildet werden.

10.1 Plattformadapter

Die TikTok-Anbindung wird als eigener Plattformadapter in die gemeinsame technische Infrastruktur integriert.

Der Adapter verarbeitet die zentralen Aufträge der Redaktionen und übersetzt sie in die offiziell unterstützten TikTok-Funktionen.

Die redaktionelle Logik bleibt von der technischen Plattformanbindung getrennt.

10.2 Fehlerbehandlung

Fehlerprotokollierung, Wiederholungsversuche und Schutz vor Doppelveröffentlichungen folgen Technische-Architektur.md, Abschnitt 12. Eine endgültig fehlgeschlagene Veröffentlichung nach ausgeschöpften Wiederholungsversuchen löst die sofortige kritische Benachrichtigung nach Betriebs-und-Sicherheitskonzept.md, Abschnitte 10.2–10.3, aus. Dieses Modul ergänzt nur TikTok-spezifische API-Fehler und technische Besonderheiten.

11. Leistungsanalyse

Die Redaktionen analysieren die Leistung ihrer eigenen TikTok-Veröffentlichungen.

Der Koordinationsagent erhält den übergreifenden Überblick über die Leistungsdaten des Netzwerks.

Mögliche Kennzahlen sind, sofern TikTok sie bereitstellt:

* Videoaufrufe,
* Reichweite,
* Wiedergabezeit,
* durchschnittliche Wiedergabedauer,
* Abschlussrate,
* Likes,
* Kommentare,
* Shares,
* Profilaufrufe,
* Followerentwicklung.

Nicht verfügbare Daten werden als nicht verfügbar gekennzeichnet.

Fehlende Werte dürfen nicht geschätzt und als tatsächliche Messwerte ausgegeben werden.

11.1 Experimente

Die Redaktionen dürfen unterschiedliche Videoformate, Einstiege, Längen und Veröffentlichungsweisen testen.

Experimente werden nach den gemeinsamen Netzwerkregeln dokumentiert.

Der Koordinationsagent kann Ergebnisse auswerten und anderen Redaktionen Empfehlungen geben.

Die Übernahme eines Experiments bleibt eine redaktionelle Entscheidung.

12. Hashtag-System

TikTok verwendet das gemeinsame Hashtag-System des Netzwerks.

Es umfasst:

* netzwerkweite Hashtags,
* redaktionsspezifische Hashtags,
* situative Hashtags.

Der Koordinationsagent kann gemeinsame Hashtags empfehlen.

Die jeweilige Redaktion entscheidet über ihre Verwendung.

Hashtags sollen der thematischen Einordnung und Auffindbarkeit dienen und nicht wahllos zur künstlichen Reichweitensteigerung eingesetzt werden.

13. Transparenz und Kennzeichnung

Die gemeinsamen Regeln für Transparenz und Kennzeichnung stehen in Plattformhandbuch.md, Abschnitt 14. Für TikTok/Instagram sind die jeweils aktuellen Kennzeichnungspflichten für KI-generierte oder synthetische Inhalte vor der technischen Umsetzung anhand offizieller Vorgaben zu prüfen.

14. Datenschutz und Sicherheit

Die verbindlichen Regeln zu Datenminimierung, Direktnachrichten, Kommentar- und Moderationsdaten, Aufbewahrung und Zugriff stehen im Betriebs-und-Sicherheitskonzept.md, Abschnitte 11–12. Technische Datenhaltung folgt Technische-Architektur.md. Dieses Modul ergänzt nur TikTok-spezifische API-Daten und Plattformgrenzen, sobald diese geprüft sind.

15. TikTok-Not-Aus

Der TikTok-Not-Aus soll ausschließlich die TikTok-Integration stoppen.

Andere Plattformen und deren Agenten arbeiten weiter.

Der TikTok-Not-Aus soll insbesondere stoppen:

* TikTok-Veröffentlichungen,
* automatisierte Kommentare und Antworten,
* automatisierte Interaktionen,
* automatische Nachrichten,
* geplante TikTok-Veröffentlichungen,
* neue Produktionsaufträge für TikTok.

Accounts, gespeicherte Inhalte, Archive und Zugangsdaten bleiben zunächst erhalten.

Nur der Projektbetreiber darf den TikTok-Not-Aus aufheben.

Vor dem Wiederanlauf müssen aufgelaufene Aufgaben auf Aktualität, Konflikte und mögliche Doppelveröffentlichungen geprüft werden.

Status: Die grundsätzliche Anforderung folgt aus dem Netzwerk-Not-Aus-Konzept. Die konkrete technische Umsetzung für TikTok ist noch festzulegen.

16. Offene Entscheidungen und Prüfaufgaben

Folgende TikTok-spezifische Punkte sind noch nicht abschließend festgelegt:

16.1 Organisatorisch

* endgültige Accountnamen,
* Einrichtung und Verifizierung der sechs Accounts,
* konkrete Account-Verwaltung,
* organisatorische Zuordnung der Zugänge.

16.2 Redaktionell

* verbindliche TikTok-Formatbibliothek,
* wiederkehrende Formate der einzelnen Identitäten,
* konkrete Videolängen und Gestaltungsrichtlinien,
* Umgang mit plattformspezifischen Trends und Sounds.

16.3 Technisch

* Verfügbarkeit und Zulassung der benötigten API-Funktionen,
* Voraussetzungen für automatisierte Veröffentlichungen,
* technische Möglichkeiten zur Kommentarverarbeitung,
* technische Möglichkeiten zur DM-Verarbeitung,
* verfügbare Leistungsdaten,
* Upload- und Veröffentlichungsgrenzen,
* Fehlerbehandlung und Wiederholungsmechanismen,
* technische Umsetzung des TikTok-Not-Aus.

16.4 Rechtlich und sicherheitsbezogen

* aktuelle Kennzeichnungspflichten für KI-Inhalte,
* Musik- und Soundrechte,
* Datenschutzanforderungen,
* Aufbewahrung und Löschung personenbezogener Daten,
* plattformspezifische Automatisierungsbedingungen.

Diese Punkte müssen vor der technischen Umsetzung geprüft und dokumentiert werden.

17. Aktueller Stand

Status: TikTok-Grundkonzept vorhanden; plattformspezifische Ausarbeitung und technische Prüfung offen. Gemeinsame redaktionelle und plattformübergreifende Regeln sind in den jeweiligen Hauptquellen festgelegt und werden hier nicht erneut aufgelistet.

18. Weiteres Vorgehen

Die aktuelle Dokumentationsarbeit besteht darin, dieses Modul mit den gemeinsamen Hauptquellen abzugleichen und nur plattformspezifische Aussagen zu behalten. Offizielle API-, Berechtigungs- und Veröffentlichungsfunktionen werden nach Abschluss des Konzepts geprüft.

19. Änderungsprotokoll

Version	Datum	Änderung
1.0	04.11.2026	Erstfassung des TikTok-Plattformmoduls auf Basis der gemeinsamen Netzwerkregeln
1.1	04.12.2026	Gemeinsame Profile und Regeln auf Hauptquellen zurückgeführt; veraltete Git-Aufgabe entfernt
1.2	04.12.2026	Fehlereskalation auf die gemeinsame technische und betriebliche Regel zurückgeführt

Ende des Plattformmoduls
