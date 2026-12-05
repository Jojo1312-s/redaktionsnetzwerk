Plattformmodul: YouTube

Version: 1.1
Stand: 04.12.2026
Status: Überarbeitet – gemeinsame Regeln auf Hauptquellen zurückgeführt; technische Prüfung offen

⸻

1. Zweck und Einordnung

YouTube ist eine der fünf vorgesehenen Plattformen des Redaktionsnetzwerks.

Die Plattform dient der Veröffentlichung und Verbreitung journalistischer, dokumentarischer, kultureller und satirischer Inhalte in Videoform. Sie soll sowohl eigenständige längere Beiträge als auch kurze, plattformgerecht aufbereitete Formate ermöglichen.

YouTube ist kein übergeordnetes Zentrum des Netzwerks. Die redaktionelle Arbeit entsteht unabhängig von einzelnen Plattformen. YouTube erhält jeweils eine angepasste Fassung der Inhalte.

Zentrale Ziele:

* Dokumentation gesellschaftlicher und politischer Entwicklungen
* Vermittlung von Hintergrundwissen und Zusammenhängen
* Sichtbarmachung von Initiativen, Protesten und sozialen Bewegungen
* Verbreitung kultureller und satirischer Inhalte
* Nutzung aktueller Videoformate und Trends
* Aufbau einer langfristig auffindbaren Videobibliothek

2. Abhängigkeiten und Geltungsbereich

Dieses Modul baut auf folgenden Handbüchern auf:

* Projektgrundlage.md – Zweck, politische und redaktionelle Grundlagen
* Redaktionshandbuch.md – sechs redaktionelle Identitäten und ihre Zuständigkeiten
* Plattformhandbuch.md – gemeinsame Plattformregeln
* Technische-Architektur.md – technische Infrastruktur und Medienproduktion
* Betriebs-und-Sicherheitskonzept.md – Autonomie, Freigaben, Sicherheit und Not-Aus

Die dort festgelegten Regeln gelten auch für YouTube. Dieses Modul ergänzt sie um YouTube-spezifische Anforderungen.

Es ersetzt keine bestehenden Dokumente und verändert keine bereits beschlossenen Netzwerkregeln.

3. Kanalstruktur

Vorgesehen ist eine eigene YouTube-Präsenz für jede der sechs redaktionellen Identitäten.

Damit entstehen sechs eigenständige Kanäle:

1. Bewegungsmedium
2. Protestmedium
3. Aktivistische Community
4. Satiremedium
5. Jugendkulturmedium
6. Dokumentation & Trends

Jeder Kanal besitzt ein eigenes redaktionelles Profil, eine eigene Veröffentlichungsplanung und eine eigene inhaltliche Ausrichtung.

Die technische Verwaltung kann zentral erfolgen. Die redaktionelle Eigenständigkeit der Kanäle bleibt erhalten.

Noch offen:

* konkrete Kanalnamen und Handles
* Gestaltung der Kanalprofile
* gemeinsame oder getrennte Kontoverwaltung
* Berechtigungsstruktur
* technische Zuordnung der Kanäle zur zentralen Infrastruktur

4. Redaktionelle Nutzung der sechs Kanäle

Die Aufgaben, Schwerpunkte und allgemeinen Grenzen der sechs redaktionellen Identitäten stehen im Redaktionshandbuch.md. Die folgenden Listen enthalten nur mögliche Formatadaptionen für YouTube; sie ergänzen die Profile und beschließen keine neuen redaktionellen Regeln.

4.1 Bewegungsmedium

Mögliche YouTube-Formate:

* längere Dokumentationen
* Porträts von Initiativen und Organisationen
* Hintergrundberichte
* Reportagen
* Zusammenfassungen öffentlicher Veranstaltungen
* kurze Videoausschnitte aus längeren Beiträgen

4.2 Protestmedium

Mögliche Formate:

* Demonstrationsberichte
* dokumentarische Kurzvideos
* Zusammenfassungen von Protestereignissen
* Einordnung politischer Entwicklungen
* Videozusammenstellungen öffentlicher Ereignisse
* kurze aktuelle Berichte

4.3 Aktivistische Community

Mögliche Formate:

* Veranstaltungshinweise
* Erklärvideos
* Vorstellung lokaler Initiativen
* Rückblicke auf öffentliche Veranstaltungen
* niedrigschwellige Informationsvideos
* Zusammenfassungen von Beteiligungsmöglichkeiten

4.4 Satiremedium

Mögliche Formate:

* satirische Kurzvideos
* Videomontagen
* Parodien
* visuelle Kommentare
* humoristische Erklärformate
* Adaptionen aktueller Internetformate

4.5 Jugendkulturmedium

Mögliche Formate:

* Kulturberichte
* Trendanalysen
* Musik- und Szenebeiträge
* kurze Videoformate
* Einordnungen aktueller Internetphänomene
* visuelle Kulturporträts

4.6 Dokumentation & Trends

Mögliche Formate:

* dokumentarische Kurzvideos
* spontane Beobachtungen
* Trendadaptionen
* visuelle Momentaufnahmen
* kurze Straßen- und Alltagsdokumentationen
* dokumentarische Zusammenstellungen


5. Videoformate und Produktionsweise

YouTube soll unterschiedliche Videolängen und Darstellungsformen ermöglichen.

Vorgesehen sind insbesondere:

* längere Videos
* kurze vertikale Videos
* dokumentarische Beiträge
* Erklär- und Hintergrundvideos
* Interviews und Gespräche, sofern sie von Menschen geführt werden
* Videozusammenstellungen
* satirische und experimentelle Formate

Die konkrete Formatstrategie wird von den jeweiligen redaktionellen Profilen bestimmt.

Die technische Infrastruktur soll eine gemeinsame Produktion ermöglichen. Ein Beitrag kann aus einem zentralen Medienbestand heraus für mehrere Plattformen angepasst werden.

Dabei gilt:

* Ein Inhalt muss nicht auf jeder Plattform erscheinen.
* Jede Veröffentlichung erhält eine plattformgerechte Fassung.
* Bildformat, Länge, Untertitel, Titel und Beschreibung werden angepasst.
* Die redaktionelle Aussage darf durch die Anpassung nicht verfälscht werden.

6. Medienproduktion

Die gemeinsame technische Produktionsinfrastruktur soll auch für YouTube verwendet werden.

Vorgesehene Werkzeuge und Verfahren aus der technischen Architektur:

* FFmpeg für Videobearbeitung und Formatkonvertierung
* Python für automatisierte Verarbeitung
* Whisper für Transkription und Untertitelvorbereitung
* Pillow, SVG und ImageMagick für Grafiken und visuelle Elemente
* OpenAI API für unterstützende Text- und Produktionsaufgaben

Diese Werkzeuge sind Teil der vorgesehenen technischen Architektur. Ihre konkrete Integration in den YouTube-Veröffentlichungsprozess ist noch festzulegen.

6.1 Untertitel und Transkripte

Untertitel sollen nach Möglichkeit für veröffentlichte Videos bereitgestellt werden.

Automatisch erzeugte Transkriptionen müssen vor der Veröffentlichung auf erkennbare Fehler geprüft werden. Eigennamen, politische Begriffe und Zahlenangaben sind besonders fehleranfällig.

Ob Untertitel automatisiert über die YouTube-Schnittstelle hochgeladen und nachträglich bearbeitet werden können, muss anhand der offiziellen API-Funktionen geprüft werden.

6.2 Vorschaubilder

Für jedes Video soll ein geeignetes Vorschaubild erstellt werden.

Dabei gelten die gemeinsamen Gestaltungs- und Wahrheitsgrundsätze:

* keine irreführenden Darstellungen
* keine falschen Ereignisbehauptungen
* klare Unterscheidung zwischen Dokumentation, Illustration und Satire
* keine Verwendung fremder Bilder ohne geklärte Rechte

Die Gestaltung darf Aufmerksamkeit erzeugen, aber nicht durch eine falsche Darstellung des Inhalts.

7. Veröffentlichungsplanung

Die plattformübergreifende Kalenderplanung, Priorisierung und Verschiebung von Beiträgen sind in Plattformhandbuch.md, Abschnitt 7, festgelegt. Autonomie- und Freigabegrenzen stehen im Betriebs-und-Sicherheitskonzept.md, Abschnitt 4. Dieses Modul ergänzt nur YouTube-spezifische Planungsfunktionen; die Terminplanung über offizielle YouTube-Funktionen ist noch zu prüfen.

8. Interaktion und Kommentare

Die gemeinsamen Regeln für Transparenz, Kommentare, Direktnachrichten und öffentliche Fragen stehen in Plattformhandbuch.md, Abschnitt 9.

8.1 Grundsatz

Für alle Interaktionen gilt das Prinzip „Keine menschliche Nachahmung“ aus Plattformhandbuch.md, Abschnitt 9.1.

8.2 Kommentare unter eigenen Videos

Antworten unter eigenen Videos folgen Plattformhandbuch.md, Abschnitt 9.2. Verfügbarkeit und Bearbeitungsrechte über offizielle YouTube-Schnittstellen sind noch zu prüfen.

8.3 Kommentare unter fremden Beiträgen

Öffentliche Kommentare folgen ebenfalls Plattformhandbuch.md, Abschnitt 9.2. Ob YouTube die vorgesehene Nutzung technisch unterstützt, ist noch offen.

8.4 Private Nachrichten

Die gemeinsame Direktnachrichtenregel steht in Plattformhandbuch.md, Abschnitt 9.3. YouTube-Funktionen für private Nachrichten oder vergleichbare Kontakte sind nicht bestätigt und werden nicht vorausgesetzt.

9. Moderation

Die Zuständigkeiten und Grenzen der Moderation stehen im Betriebs-und-Sicherheitskonzept.md und Plattformhandbuch.md, Abschnitt 9. Dieses Modul dokumentiert nur, welche Moderationsaktionen die offizielle YouTube API tatsächlich unterstützt; diese Funktionen sind in Abschnitt 10 zu prüfen.

10. YouTube API und technische Integration

Für YouTube dürfen ausschließlich offizielle Schnittstellen und erlaubte Plattformfunktionen verwendet werden.

Die technische Integration soll über einen zentralen YouTube-Adapter erfolgen. Dieser wird an die gemeinsame Infrastruktur angebunden.

Mögliche Aufgaben des Adapters:

* Verwaltung der sechs Kanäle
* Übermittlung freigegebener Videos
* Übermittlung von Titeln, Beschreibungen und Metadaten
* Übermittlung von Vorschaubildern
* Verwaltung von Veröffentlichungsstatus
* Abruf verfügbarer Leistungsdaten
* Verarbeitung verfügbarer Kommentare
* Protokollierung von Fehlern und API-Antworten

Die tatsächliche Verfügbarkeit jeder Funktion muss anhand der aktuellen offiziellen YouTube-Dokumentation und der erteilten API-Berechtigungen geprüft werden.

10.1 Noch zu prüfende technische Punkte

* YouTube Data API: verfügbare Funktionen und Quoten
* Authentifizierung und OAuth-Berechtigungen
* Verwaltung mehrerer Kanäle über die vorgesehene Kontostruktur
* automatisierter Video-Upload
* Terminplanung und Veröffentlichungsstatus
* Upload und Aktualisierung von Vorschaubildern
* Kommentarabruf und Kommentarbearbeitung
* Moderationsfunktionen
* Abruf von Kanal- und Videostatistiken
* API-Quoten und mögliche Einschränkungen
* Anforderungen an die Verifizierung beziehungsweise Freigabe des API-Projekts

Bis zur Prüfung gelten diese Funktionen als technische Prüfaufträge und nicht als bereits bestätigte Fähigkeiten.

11. Leistungsanalyse und Kennzahlen

Die YouTube-Leistung wird in die gemeinsame Analyse aufgenommen.

Soweit die Plattform die entsprechenden Daten bereitstellt, sollen insbesondere ausgewertet werden:

* Aufrufe
* Impressionen
* Klickrate der Impressionen
* Wiedergabezeit
* durchschnittliche Wiedergabedauer
* Zuschauerbindung
* Interaktionen
* Likes
* Kommentare
* geteilte Videos
* Abonnentenzuwachs
* Entwicklung einzelner Formate

Nicht verfügbare Kennzahlen werden als nicht verfügbar gekennzeichnet. Es werden keine Werte geschätzt oder erfunden.

Die sechs redaktionellen Identitäten erhalten Zugriff auf ihre eigenen Leistungsdaten. Der Koordinator kann die kanalübergreifende Entwicklung vergleichen.

Die Auswertung unterscheidet weiterhin zwischen gesellschaftlicher Relevanz und Reichweitenpotenzial.

12. Urheberrecht und Quellen

Die verbindliche Materialreihenfolge und die Regeln zu Quellen, Urheberschaft und Nutzungsrechten stehen in Projektgrundlage.md, Abschnitt 6, sowie Plattformhandbuch.md, Abschnitt 15. YouTube-spezifische Rechtefragen – insbesondere Musik und fremde Videoausschnitte – sind vor einer Nutzung zu prüfen. Ungeklärte Rechte verhindern eine Veröffentlichung.

13. KI-generierte Inhalte und Kennzeichnung

Die allgemeinen Transparenz-, Quellen- und Kennzeichnungsregeln stehen in Projektgrundlage.md, Abschnitt 6, sowie Plattformhandbuch.md, Abschnitte 14–15. Für YouTube müssen die konkreten geltenden Kennzeichnungspflichten vor der technischen Umsetzung anhand offizieller Vorgaben geprüft werden. Vorgeschriebene Kennzeichnungen sind einzuhalten; synthetisches Material darf nicht als dokumentarisches Original erscheinen.

14. Datenschutz und Archivierung

Datenminimierung, Aufbewahrung, Zugriff und Löschung sind im Betriebs-und-Sicherheitskonzept.md, Abschnitte 11–12, verbindlich geregelt. Technische Speicherung folgt Technische-Architektur.md. Dieses Modul ergänzt nur YouTube-spezifische IDs, Links und verfügbare Kennzahlen, soweit sie für den Betrieb erforderlich sind.

15. Fehlerbehandlung und Ausfallsicherheit

Die gemeinsame Warteschlangen-, Wiederholungs- und Doppelveröffentlichungslogik steht in Technische-Architektur.md, Abschnitt 12. Betriebliche Eskalationen und Benachrichtigungen stehen im Betriebs-und-Sicherheitskonzept.md. Dieses Modul ergänzt nur YouTube-spezifische API-Fehler und Uploadgrenzen.

16. YouTube-spezifischer Not-Aus

Der YouTube-Not-Aus betrifft ausschließlich die YouTube-Kanäle und die zugehörigen Automatisierungen.

Bei Aktivierung werden gestoppt:

* alle sechs YouTube-Agentenaktivitäten
* neue YouTube-Veröffentlichungen
* geplante Veröffentlichungen
* automatisierte Kommentare und Antworten
* sonstige automatisierte Interaktionen
* neue YouTube-spezifische Produktionsaufträge
* Moderationsautomatisierungen

Andere Plattformen des Netzwerks bleiben davon unberührt.

Kanäle, Zugangsdaten, Archive und bereits veröffentlichte Inhalte bleiben bestehen.

Nur der Betreiber darf den YouTube-Not-Aus aufheben.

Vor dem Neustart prüft der Koordinator:

* wartende Veröffentlichungen
* Aktualität der Inhalte
* zwischenzeitlich eingetretene Ereignisse
* mögliche doppelte Veröffentlichungen
* offene Moderationsaufgaben
* technische Funktionsfähigkeit

Der Neustart erfolgt kontrolliert und wird protokolliert.

17. Offene Entscheidungen und Prüfaufträge

Folgende Punkte sind noch nicht abschließend beschlossen oder technisch verifiziert:

1. konkrete Namen und Handles der sechs Kanäle
2. Konten- und Berechtigungsstruktur
3. Einrichtung und Freigabe des API-Projekts
4. genaue Upload- und Terminplanungsfunktionen
5. technische Umsetzung der Kommentarverwaltung
6. verfügbare Moderationsfunktionen
7. technische Verfügbarkeit und Umfang der Kennzahlen
8. Untertitel- und Transkriptionsworkflow
9. Vorschaubild- und Metadatenworkflow
10. Umgang mit YouTube-spezifischen Live-Formaten
11. Umgang mit privaten Nachrichten oder vergleichbaren Kontaktmöglichkeiten
12. konkrete Quoten-, Kosten- und Ressourcenplanung
13. Anforderungen an KI-Kennzeichnungen nach aktuellen Plattformregeln

Diese Punkte werden nicht als bereits beschlossene Funktionen behandelt.

18. Umsetzungsstatus

Status: YouTube-Grundkonzept dokumentiert; technische Integration nicht nachgewiesen. Die offenen plattformspezifischen Fragen stehen in Abschnitt 17. Gemeinsame Regeln werden in den Hauptquellen gepflegt.

19. Nächste Schritte

Die aktuelle Dokumentationsarbeit besteht darin, dieses Modul mit den gemeinsamen Hauptquellen abzugleichen und nur YouTube-spezifische Anforderungen festzuhalten. Die technischen Prüfaufträge aus Abschnitt 17 werden nach Abschluss des Konzepts bearbeitet.

20. Änderungs- und Erweiterungsprotokoll

Version	Datum	Änderung
1.0	04.11.2026	Erstfassung des YouTube-Plattformmoduls
1.1	04.12.2026	Gemeinsame Profile und Regeln auf Hauptquellen zurückgeführt; status- und roadmap-Dopplungen gekürzt

Bestandsschutz: Dieses Dokument ergänzt die bestehenden Projekt- und Plattformgrundlagen. Es verändert keine bestehenden Originaldokumente. Neue Entscheidungen werden als versionierte Ergänzungen dokumentiert. Abweichungen von bereits beschlossenen Netzwerkregeln müssen ausdrücklich begründet und bestätigt werden.

⸻

Ende des YouTube-Plattformmoduls
