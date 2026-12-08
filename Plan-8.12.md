# Plan 8.12 – Codex-Arbeitsweise für das Redaktionsnetzwerk

**Stand:** 08.12.2026  
**Zweck:** Einen verlässlichen und effizienten Arbeitsablauf für die Weiterentwicklung des Redaktionsnetzwerks mit Codex auf dem Laptop aufbauen.  
**Status:** Arbeitsplan; einzelne Regeln und Schritte werden gemeinsam konkretisiert.

## Ausgangslage

Die bisherige Arbeit fand überwiegend auf dem iPad statt. Der GitHub-Zugriff über ChatGPT erlaubte dabei das Lesen, aber nicht das direkte Schreiben ins Repository. Projekt-Handoffs wurden deshalb manuell in Git kopiert und bei der Fortsetzung wieder eingelesen.

Mit Codex auf dem Laptop stehen nun zusätzlich ein lokaler Repository-Checkout, direkte Dateiarbeit und ein geordneter Git-Workflow zur Verfügung. Die bisherige Handoff-Arbeitsweise war eine sinnvolle Lösung für die damaligen technischen Bedingungen. Dieser Plan beschreibt den Übergang zu einer dauerhaften Arbeitsumgebung.

## Geplante Schritte

### 1. Repository lokal als Codex-Projekt öffnen

- Das Repository `Jojo1312-s/redaktionsnetzwerk` lokal auf dem Laptop klonen.
- Den Repository-Ordner in Codex als Projekt beziehungsweise Workspace öffnen.
- Prüfen, dass der lokale Checkout auf dem aktuellen Stand von `main` ist und GitHub als Remote verwendet.
- Änderungen künftig direkt im lokalen Checkout vornehmen und ihren Weg nach GitHub über Git nachvollziehbar machen.

**Ergebnis:** Codex kann im Projektordner lesen und schreiben; die Änderungen sind mit dem GitHub-Repository verbunden.

### 2. Einen schlanken Git- und Arbeitsablauf festlegen

- `main` ist der gemeinsame stabile Stand.
- Inhaltliche Änderungen beginnen auf einem thematisch benannten Arbeitsbranch.
- Vor Änderungen werden Branch und Arbeitsbaum geprüft.
- Änderungen werden in passenden, nachvollziehbaren Einheiten erstellt und als Diff geprüft.
- Geprüfte Änderungen werden committed, gepusht und über einen Pull Request nach `main` übernommen.
- Festlegen, welche Arbeitsschritte Codex selbstständig erledigen darf und wann es vor Änderungen, Commits, Pushes oder Merges Rücksprache hält.

**Ergebnis:** Änderungen lassen sich nachvollziehen und prüfen, bevor sie in `main` landen.

### 3. Eine kurze `AGENTS.md` im Repository anlegen

Die Datei soll die dauerhaften Arbeitsregeln für Codex im Projekt enthalten, darunter:

- bestätigte Projektentscheidungen nicht stillschweigend ändern;
- Beschlüsse, Vorschläge, offene Fragen und Umsetzungsnachweise klar unterscheiden;
- Widersprüche zwischen Dokumenten benennen und nicht eigenmächtig auflösen;
- die Zuständigkeit der jeweiligen Handbücher beachten und Doppelungen vermeiden;
- den vereinbarten Git- und Freigabeablauf einhalten;
- nur die für die konkrete Aufgabe relevanten Dateien und Prüfungen heranziehen.

Die Anweisungen sollen kurz bleiben und auf vorhandene Projektunterlagen verweisen, statt deren Inhalte zu duplizieren.

**Ergebnis:** Die wichtigsten Regeln gelten dauerhaft für Codex-Arbeit im Repository.

### 4. Konzeptstand und offene Fragen vervollständigen

- Die offenen Konzeptfragen aus den zuständigen Handbüchern zusammentragen und priorisieren.
- Für jedes Thema festhalten, was bereits entschieden ist, was noch offen ist und welches Dokument maßgeblich ist.
- Gemeinsam überprüfbare Kriterien festlegen, wann das Konzept vollständig genug ist, um die technische Umsetzung des Testlaunchs zu planen.
- Den Handoff aktualisieren, sobald ausdrücklich darum gebeten wird, damit er den aktuellen Stand und den nächsten Schritt wiedergibt.

**Ergebnis:** Ein priorisierter, nachvollziehbarer Weg vom aktuellen Konzeptstand bis zur Umsetzungsplanung.

### 5. Die Masterprompt-Arbeit vorbereiten

Vor der Erstellung des eigentlichen Masterprompts für das Redaktionsnetzwerk:

- den Zweck und Einsatzbereich des Prompts definieren;
- festlegen, welche Projektunterlagen als verbindliche Quellen gelten;
- klären, wie bestätigte Regeln, offene Fragen und Plattformbesonderheiten behandelt werden;
- festlegen, welche Aufgaben die Agenten ausführen dürfen und wo menschliche Prüfung oder Freigabe nötig ist;
- Kriterien bestimmen, anhand derer der Masterprompt geprüft und verbessert wird.

Anschließend kann ein eigener Prompt erstellt werden, der aus diesen abgestimmten Grundlagen den Masterprompt für das Redaktionsnetzwerk entwickelt. Die Ausgabe muss an den bestätigten Projektentscheidungen ausgerichtet sein und offene Konflikte sichtbar machen, statt sie selbst aufzulösen.

**Ergebnis:** Ein nachvollziehbarer Entwurf des Masterprompts mit klaren Quellen und Prüfkriterien.

### 6. Wiederkehrende Abläufe als Skills festhalten

Skills werden ergänzt, wenn sich ein klarer Ablauf als wiederkehrend erweist, zum Beispiel eine strukturierte Konzeptprüfung oder ein Widerspruchscheck. Dauerhafte Projektregeln gehören in `AGENTS.md`; spezialisierte, wiederverwendbare Abläufe können in einem Skill beschrieben werden.

**Ergebnis:** Wiederkehrende Arbeit wird schrittweise standardisiert, ohne vorab unnötige Regeln oder Werkzeuge einzuführen.

## Empfohlene Reihenfolge

1. Lokalen Checkout einrichten und in Codex öffnen.
2. Git-Ablauf und Freigabegrenzen konkretisieren.
3. `AGENTS.md` erstellen.
4. Offene Konzeptfragen und Abschlusskriterien bearbeiten.
5. Zweck, Quellen und Prüfkriterien des Masterprompts festlegen.
6. Masterprompt entwerfen und anhand der Kriterien prüfen.
7. Bewährte wiederkehrende Abläufe bei Bedarf in Skills überführen.

## Leitprinzip

Projektentscheidungen bleiben beim Nutzer. Codex hilft beim Ordnen, Prüfen, Ausarbeiten und Umsetzen; es kennzeichnet Unsicherheit und macht relevante Widersprüche sichtbar. Geplante oder beschriebene Funktionen gelten nicht als technisch umgesetzt, solange dafür kein Nachweis vorliegt.
