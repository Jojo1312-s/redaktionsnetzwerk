# Handoff: Redaktionsnetzwerk

**Stand:** 04.12.2026  
**Repository:** [Jojo1312-s/redaktionsnetzwerk](https://github.com/Jojo1312-s/redaktionsnetzwerk)  
**Standardbranch:** `main`  
**Arbeitsbranch:** [`docs/concept-cleanup`](https://github.com/Jojo1312-s/redaktionsnetzwerk/tree/docs/concept-cleanup)  
**Status:** Bereinigungen liegen auf dem Arbeitsbranch und sind noch nicht in `main` übernommen.

## Ziel der Zusammenarbeit

Das Konzept soll gemeinsam und Schritt für Schritt fertiggestellt werden, bevor die technische Umsetzung beginnt. Ziel ist ein Testlaunch. Als Erfolg gelten:

1. Eine funktionierende Interface-App, mit der die KI-Agenten gesteuert werden.
2. Social-Media-Aktivität der Agenten.

## Bestätigte Arbeitsregeln und Entscheidungen

- Zuerst bestehende Dokumente bereinigen, danach offene Konzeptfragen klären und Abschlusskriterien festlegen. Erst dann beginnt die Umsetzung.
- Die sechs Redaktionen sind der aktuelle Ausgangsbestand. Der Nutzer kann Redaktionen hinzufügen oder entfernen; die Zahl begrenzt den übrigen Konzeptumfang nicht.
- Handoffs werden nur auf ausdrücklichen Aufruf von `/handoff` aktualisiert. `/weiter` liest den letzten Handoff. `/clear` ist für das Löschen des aktuellen Chats vorgesehen.
- Direktnachrichtenregeln gelten nur auf Plattformen, die DMs unterstützen. Wenn eine Plattform keine DMs ermöglicht, entfällt die Regel dort. Die technische Verfügbarkeit wird später geprüft.

## Aktueller Arbeitsstand

Die jüngste Bereinigung und Konsistenzprüfung erfolgte auf `docs/concept-cleanup`. Die geänderten Handbücher dort tragen Version 1.2; der Entwicklungsstatus trägt Version 1.3. Es wurde kein PR erstellt und nichts nach `main` gemergt.

Auf dem Arbeitsbranch wurden:

- die Benachrichtigung nach Veröffentlichungsfehlern vereinheitlicht: Nach ausgeschöpften Wiederholungsversuchen gilt die Veröffentlichung als endgültig fehlgeschlagen und löst sofort eine kritische Benachrichtigung aus;
- die doppelte Budgetaufteilung aus der technischen Architektur entfernt; maßgeblich ist das Betriebs- und Sicherheitskonzept;
- Telegram-Querverweise korrigiert;
- Interviewformate als von Menschen geführte Formate präzisiert und die doppelte Einschränkung zusammengeführt;
- Direktnachrichtenregeln auf Plattformen mit DM-Funktion begrenzt.

Bei der letzten Prüfung des Arbeitsbranchs wurden keine weiteren eindeutigen Widersprüche gefunden. Das Konzept bleibt unvollständig: Unter anderem sind die Risikokriterien und die überprüfbaren Abschlusskriterien für das Gesamtkonzept noch festzulegen. Die technische Prüfung der DM-Funktionen und Plattform-APIs ist für später vorgesehen. Eine Interface-App oder Plattformintegration ist im Repository nicht als implementiert nachgewiesen.

## Stand von `main`

`main` enthält noch den älteren Entwicklungsstatus unter dem Dateinamen `Entwicklungsstatus.md.` (mit abschließendem Punkt) sowie die noch nicht übernommenen Konzeptstände. Der aktuelle Entwicklungsstatus und die bereinigten Handbücher stehen auf dem Arbeitsbranch unter `Entwicklungsstatus.md` ohne Punkt.

## Nächster konkreter Schritt

Den Arbeitsbranch [`docs/concept-cleanup`](https://github.com/Jojo1312-s/redaktionsnetzwerk/tree/docs/concept-cleanup) prüfen und gemeinsam entscheiden, ob die Bereinigungen nach `main` übernommen werden. Danach die offenen Konzeptfragen priorisieren und als nächstes überprüfbare Abschlusskriterien für das Konzept festlegen.

**Erledigt, wenn:** die Branch-Änderungen geprüft und eine Übernahmeentscheidung getroffen wurde; anschließend ist der nächste Konzeptschritt klar benannt.
