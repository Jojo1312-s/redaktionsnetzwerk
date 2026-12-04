Plattformmodul: Instagram

Version: 1.2
Stand: 04.12.2026
Status: Überarbeitet – gemeinsame Regeln auf Hauptquellen zurückgeführt; technische Prüfung offen
Dateipfad: Plattformmodule/Instagram.md

⸻

1. Zweck dieses Moduls

Dieses Modul beschreibt die geplante Integration von Instagram in das Redaktionsnetzwerk.

Es dokumentiert:

* die vorgesehene Instagram-Präsenz der sechs redaktionellen Identitäten,
* die redaktionelle Nutzung der Plattform,
* mögliche Inhalts- und Veröffentlichungsformate,
* die plattformbezogenen Interaktionsregeln,
* die technische Anbindung,
* die Leistungsanalyse,
* Datenschutz und Sicherheit,
* offene technische und organisatorische Entscheidungen.

Dieses Dokument ist eine eigenständige Übergabe- und Arbeitsgrundlage.

Es beschreibt den bisherigen Planungsstand. Nicht geprüfte Funktionen und technische Möglichkeiten werden ausdrücklich als offen gekennzeichnet.

2. Abhängigkeiten zu anderen Handbüchern

Handbuch	Relevanz
Projektgrundlage.md	Projektziele, politische Grundlagen und Netzwerkstruktur
Redaktionshandbuch.md	Sechs Identitäten und redaktionelle Zuständigkeiten
Plattformhandbuch.md	Gemeinsame Plattform- und Interaktionsregeln
Technische-Architektur.md	Infrastruktur, Medienproduktion und Schnittstellen
Betriebs-und-Sicherheitskonzept.md	Berechtigungen, Freigaben, Datenschutz und Not-Aus
Entwicklungsstatus.md	Implementierungsstand und offene Entscheidungen

Die gemeinsamen Netzwerkregeln gelten auch für Instagram. Dieses Modul konkretisiert sie, sobald die plattformspezifischen Anforderungen geprüft und festgelegt sind.

3. Grundstruktur der Instagram-Präsenz

Die sechs redaktionellen Identitäten sollen jeweils einen eigenen Instagram-Auftritt erhalten.

Vorgesehen sind:

1. Bewegungsmedium
2. Protestmedium
3. Aktivistische Community
4. Satiremedium
5. Jugendkulturmedium
6. Dokumentation & Trends

Jeder Auftritt repräsentiert ausschließlich die jeweilige redaktionelle Identität.

Die Accounts sollen organisatorisch zum Projektbetreiber gehören. Die alleinige uneingeschränkte administrative Kontrolle bleibt beim Projektbetreiber.

Die konkreten Accountnamen, Kontotypen und Einrichtungsschritte sind noch festzulegen.

4. Redaktionelle Nutzung

Die Aufgaben, Schwerpunkte und allgemeinen Grenzen der sechs redaktionellen Identitäten stehen im Redaktionshandbuch.md. Die folgenden Listen enthalten nur mögliche Formatadaptionen für Instagram; sie ergänzen die Profile und beschließen keine neuen redaktionellen Regeln.

4.1 Bewegungsmedium

Mögliche Formate:

* dokumentarische Fotostrecken,
* kurze Reportagevideos,
* Porträts von Initiativen und Bewegungen,
* Hintergrundbeiträge,
* visuelle Dokumentationen von Veranstaltungen,
* Beiträge über soziale Bewegungen und Arbeitskämpfe.

4.2 Protestmedium

Mögliche Formate:

* aktuelle Protestdokumentationen,
* Demonstrationsberichte,
* Fotostrecken,
* kurze Ereigniszusammenfassungen,
* dokumentarische Videos,
* Informationen zu Protesten und gesellschaftlichen Konflikten.

4.3 Aktivistische Community

Mögliche Formate:

* Veranstaltungshinweise,
* Informationen zu Initiativen,
* visuelle Veranstaltungskalender,
* politische Bildungsbeiträge,
* Rückblicke auf gemeinschaftliche Aktivitäten,
* Informationen zu öffentlichen Beteiligungsmöglichkeiten.

4.4 Satiremedium

Mögliche Formate:

* politische Memes,
* satirische Bildbeiträge,
* Collagen,
* Parodien,
* kurze satirische Videos,
* visuelle Kommentare zu aktuellen Ereignissen.

4.5 Jugendkulturmedium

Mögliche Formate:

* Musik- und Kulturberichte,
* Beiträge über Jugendkultur,
* Streetwear und Subkulturen,
* visuelle Trendbeobachtungen,
* Einordnung aktueller Internetkultur,
* kulturelle Kurzformate.

4.6 Dokumentation & Trends

Mögliche Formate:

* dokumentarische Kurzvideos,
* spontane Momentaufnahmen,
* Fotostrecken,
* Alltagssituationen,
* Adaptionen aktueller Trendformate,
* visuelle Beobachtungen gesellschaftlicher Entwicklungen.


5. Medienproduktion und Plattformadaption

Die zentrale Medienproduktion des Netzwerks stellt die benötigten Inhalte bereit.

Vorgesehene Werkzeuge sind insbesondere:

* FFmpeg für Videobearbeitung,
* Python für automatisierte Verarbeitung,
* Whisper für Transkription und Audioverarbeitung,
* Pillow, SVG und ImageMagick für Grafiken und Bildbearbeitung.

Die technische Produktionsarchitektur wird in Technische-Architektur.md beschrieben.

5.1 Mögliche Medienformate

Für Instagram sind insbesondere folgende Darstellungsformen vorgesehen:

* Einzelbilder,
* Bildserien und Karussellbeiträge,
* Kurzvideos,
* Stories,
* visuelle Infografiken.

Die tatsächliche Automatisierbarkeit der jeweiligen Formate muss geprüft werden.

5.2 Formatadaption

Die allgemeinen Anforderungen an die Plattformadaption stehen in Plattformhandbuch.md, Abschnitt 5. Instagram-spezifische Grenzwerte für Bild- und Videoformate, Größe, Dauer, Ton, Untertitel, Texte und Verlinkungen sind anhand der offiziellen Dokumentation noch zu prüfen und werden erst danach als konkrete Vorgaben ergänzt.

5.3 Materialverwendung

Die verbindliche Materialreihenfolge und die Regeln zu Quellen, Urheberschaft und Nutzungsrechten stehen in Projektgrundlage.md, Abschnitt 6, sowie Plattformhandbuch.md, Abschnitt 15. Instagram-spezifische Rechtefragen, insbesondere zu Musik und Sounds, werden in Abschnitt 6 dieses Moduls festgehalten. Ungeklärte Rechte verhindern eine Veröffentlichung.

6. Trends und Instagram-Kultur

Das Netzwerk beobachtet aktuelle Instagram-Trends und berücksichtigt sie bei der redaktionellen Planung.

Dazu gehören insbesondere:

* visuelle Trends,
* Kurzvideoformate,
* populäre Sounds und Musik,
* Hashtags,
* wiederkehrende Gestaltungsweisen,
* virale Themen,
* kulturelle und gesellschaftliche Diskussionen.

Die Redaktionen dürfen geeignete Trends entsprechend ihrem Profil aufgreifen.

Ein Trend ist jedoch kein Selbstzweck. Er muss zum Inhalt und zur redaktionellen Identität passen.

6.1 Gesellschaftliche Relevanz und Reichweite

Gesellschaftliche Relevanz und Reichweitenpotenzial werden getrennt bewertet.

Ein Trend ist nicht automatisch gesellschaftlich relevant.

Ein gesellschaftlich wichtiges Thema besitzt nicht automatisch ein hohes Reichweitenpotenzial.

Die Gewichtung richtet sich nach dem jeweiligen redaktionellen Profil.

6.2 Musik und Sounds

Die Nutzung von Musik und Sounds muss hinsichtlich Nutzungsrechten und Plattformbedingungen geprüft werden.

Ein auf Instagram verfügbarer Sound darf nicht automatisch außerhalb der Plattform verwendet werden.

Die konkreten Rechtebedingungen und Möglichkeiten zur automatisierten Verwendung von Musik sind noch zu prüfen.

7. Veröffentlichungsstrategie

Die gemeinsame Kalenderplanung, Priorisierung und Verschiebung von Beiträgen sind in Plattformhandbuch.md, Abschnitt 7, geregelt. Dieses Modul ergänzt nur Instagram-spezifische Planungsgrenzen; die technische Terminplanung ist noch zu prüfen.

8. Interaktionen

Die netzwerkweiten Interaktionsregeln stehen in Plattformhandbuch.md, Abschnitt 9. Sie regeln Kommentare, Direktnachrichten, Transparenz, Quellen aus öffentlichen Diskussionen und den Schutz kommentierender Personen.

8.2 Kommentare und Antworten

Die inhaltlichen Regeln und die Begrenzung auf zwei eigene Antworten sind in Plattformhandbuch.md, Abschnitt 9.2, festgelegt. Ob und in welchem Umfang Instagram diese Aktionen über offizielle Schnittstellen unterstützt, ist noch zu prüfen.

8.3 Direktnachrichten

Die standardisierte Antwort, Weiterleitung und Grenze gegen automatische Privatgespräche stehen in Plattformhandbuch.md, Abschnitt 9.3. Verfügbarkeit und Berechtigungen bei Instagram sind noch zu prüfen; es wird keine nicht bestätigte Funktion vorausgesetzt.

8.4 Öffentliche Kommentare als Themenquelle

Die netzwerkweite Regel steht in Plattformhandbuch.md, Abschnitt 9.4. Instagram-spezifische technische Möglichkeiten werden erst nach Prüfung offizieller Funktionen ergänzt.

9. Account- und Rechteverwaltung

Die Accounts gehören organisatorisch zum Projektbetreiber.

Die alleinige uneingeschränkte administrative Kontrolle bleibt beim Projektbetreiber.

Technische Zugänge und Berechtigungen müssen auf die tatsächlich benötigten Funktionen begrenzt werden.

Vor der Einrichtung ist zu prüfen:

* welche Kontotypen für die geplante Nutzung erforderlich sind,
* welche Account-Rollen Instagram bereitstellt,
* welche Rechte für Veröffentlichungen benötigt werden,
* welche Berechtigungen für Analysefunktionen erforderlich sind,
* welche offiziellen API-Zugänge verfügbar sind,
* welche Voraussetzungen für automatisierte Anwendungen gelten.

Die endgültige Rechtevergabe ist noch offen.

10. Instagram API und technische Anbindung

Die Integration darf ausschließlich über offizielle Instagram-Schnittstellen und ausdrücklich unterstützte Funktionen erfolgen.

Vor der Implementierung müssen die aktuellen offiziellen Dokumentationen und Zulassungsvoraussetzungen geprüft werden.

Insbesondere sind folgende Bereiche zu untersuchen:

* Authentifizierung und OAuth,
* Account-Verknüpfung,
* Veröffentlichungen von Bildern,
* Veröffentlichungen von Karussells,
* Video- und Reel-Veröffentlichungen,
* Story-Veröffentlichungen,
* Kommentare und Antworten,
* Direktnachrichten,
* Account- und Leistungsdaten,
* Berechtigungen und Freigaben,
* Einschränkungen für automatisierte Anwendungen.

Nicht unterstützte Funktionen dürfen nicht durch inoffizielle technische Umwege nachgebildet werden.

10.1 Plattformadapter

Die Instagram-Anbindung wird als eigener Plattformadapter in die gemeinsame technische Infrastruktur integriert.

Der Adapter verarbeitet die zentralen Veröffentlichungs- und Interaktionsaufträge und übersetzt sie in die offiziell unterstützten Instagram-Funktionen.

Die redaktionelle Logik bleibt von der technischen Plattformanbindung getrennt.

10.2 Fehlerbehandlung

Fehlerprotokollierung, Wiederholungsversuche und Schutz vor Doppelveröffentlichungen folgen Technische-Architektur.md, Abschnitt 12. Eine endgültig fehlgeschlagene Veröffentlichung nach ausgeschöpften Wiederholungsversuchen löst die sofortige kritische Benachrichtigung nach Betriebs-und-Sicherheitskonzept.md, Abschnitte 10.2–10.3, aus. Dieses Modul ergänzt nur Instagram-spezifische API-Fehler und technische Besonderheiten.

11. Leistungsanalyse

Die Redaktionen analysieren die Leistung ihrer eigenen Instagram-Veröffentlichungen.

Der Koordinationsagent erhält den übergreifenden Überblick über die Leistungsdaten des Netzwerks.

Mögliche Kennzahlen sind, sofern Instagram sie bereitstellt:

* Reichweite,
* Impressionen,
* Aufrufe,
* Wiedergabezeit,
* Likes,
* Kommentare,
* Shares,
* gespeicherte Beiträge,
* Profilaufrufe,
* Followerentwicklung,
* Interaktionen.

Nicht verfügbare Daten werden als nicht verfügbar gekennzeichnet.

Fehlende Werte dürfen nicht geschätzt und als tatsächliche Messwerte ausgegeben werden.

11.1 Experimente

Die Redaktionen dürfen unterschiedliche Formate, Bildgestaltungen, Videoeinstiege, Längen und Veröffentlichungsweisen testen.

Experimente werden nach den gemeinsamen Netzwerkregeln dokumentiert.

Der Koordinationsagent kann Ergebnisse auswerten und anderen Redaktionen Empfehlungen geben.

Die Übernahme eines Experiments bleibt eine redaktionelle Entscheidung.

12. Hashtag-System

Instagram verwendet das gemeinsame Hashtag-System des Netzwerks.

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

Die verbindlichen Regeln zu Datenminimierung, Direktnachrichten, Kommentar- und Moderationsdaten, Aufbewahrung und Zugriff stehen im Betriebs-und-Sicherheitskonzept.md, Abschnitte 11–12. Technische Datenhaltung folgt Technische-Architektur.md. Dieses Modul ergänzt nur Instagram-spezifische API-Daten und Plattformgrenzen, sobald diese geprüft sind.

15. Instagram-Not-Aus

Der Instagram-Not-Aus soll ausschließlich die Instagram-Integration stoppen.

Andere Plattformen und deren Agenten arbeiten weiter.

Der Instagram-Not-Aus soll insbesondere stoppen:

* Instagram-Veröffentlichungen,
* automatisierte Kommentare und Antworten,
* automatisierte Interaktionen,
* automatische Nachrichten,
* geplante Instagram-Veröffentlichungen,
* neue Produktionsaufträge für Instagram.

Accounts, gespeicherte Inhalte, Archive und Zugangsdaten bleiben zunächst erhalten.

Nur der Projektbetreiber darf den Instagram-Not-Aus aufheben.

Vor dem Wiederanlauf müssen aufgelaufene Aufgaben auf Aktualität, Konflikte und mögliche Doppelveröffentlichungen geprüft werden.

Status: Die grundsätzliche Anforderung folgt aus dem Netzwerk-Not-Aus-Konzept. Die konkrete technische Umsetzung für Instagram ist noch festzulegen.

16. Offene Entscheidungen und Prüfaufgaben

16.1 Organisatorisch

* endgültige Accountnamen,
* Einrichtung und Verifizierung der sechs Accounts,
* Auswahl der geeigneten Kontotypen,
* organisatorische Verwaltung der Zugänge.

16.2 Redaktionell

* verbindliche Instagram-Formatbibliothek,
* wiederkehrende Formate der einzelnen Identitäten,
* konkrete Bild- und Videorichtlinien,
* Umgang mit plattformspezifischen Trends und Sounds.

16.3 Technisch

* Verfügbarkeit und Zulassung der benötigten API-Funktionen,
* Voraussetzungen für automatisierte Veröffentlichungen,
* technische Möglichkeiten für Bilder, Karussells, Reels und Stories,
* Kommentarverarbeitung,
* DM-Verarbeitung,
* verfügbare Leistungsdaten,
* Upload- und Veröffentlichungsgrenzen,
* Fehlerbehandlung und Wiederholungsmechanismen,
* technische Umsetzung des Instagram-Not-Aus.

16.4 Rechtlich und sicherheitsbezogen

* aktuelle Kennzeichnungspflichten für KI-Inhalte,
* Musik- und Soundrechte,
* Datenschutzanforderungen,
* Aufbewahrung und Löschung personenbezogener Daten,
* plattformspezifische Automatisierungsbedingungen.

Diese Punkte müssen vor der technischen Umsetzung geprüft und dokumentiert werden.

17. Aktueller Stand

Status: Instagram-Grundkonzept vorhanden; plattformspezifische Ausarbeitung und technische Prüfung offen. Gemeinsame redaktionelle und plattformübergreifende Regeln sind in den jeweiligen Hauptquellen festgelegt und werden hier nicht erneut aufgelistet.

18. Weiteres Vorgehen

Die aktuelle Dokumentationsarbeit besteht darin, dieses Modul mit den gemeinsamen Hauptquellen abzugleichen und nur plattformspezifische Aussagen zu behalten. Offizielle API-, Berechtigungs- und Veröffentlichungsfunktionen werden nach Abschluss des Konzepts geprüft.

19. Änderungsprotokoll

Version	Datum	Änderung
1.0	04.11.2026	Erstfassung des Instagram-Plattformmoduls auf Basis der gemeinsamen Netzwerkregeln
1.1	04.12.2026	Gemeinsame Profile und Regeln auf Hauptquellen zurückgeführt; veraltete Git-Aufgabe entfernt
1.2	04.12.2026	Fehlereskalation auf die gemeinsame technische und betriebliche Regel zurückgeführt

Ende des Plattformmoduls
