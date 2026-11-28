# Anweisungen Woche 1, Tag 3

> Deutsche Übersetzung von `course/instructions/week1day3.md`. Befehle und Prompts in Codeblöcken sind im englischen Original belassen, damit du sie unverändert kopieren kannst; unter jedem Prompt steht eine deutsche Übersetzung.

Alle Prompts, um das MVP von Accountable durch die sechs Phasen zu führen und dann deine Dokumente in einem Pull Request zu teilen.

## Das Repo forken

Du teilst die heutigen Dokumente am Ende des Tages in einem Pull Request, und dafür brauchst du einen eigenen Fork:

1. Öffne https://github.com/ed-donner/accountable und klicke auf **Fork**, dann auf **Create fork**.
2. Füge deinen Fork als zweites Remote hinzu, mit deinem GitHub-Benutzernamen anstelle von `<username>`:

```
git remote add fork https://github.com/<username>/accountable.git
```

Dein Coding-Agent kann jeden Schritt erklären.

## Den Branch starten

Von deinem eigenen `main`, mit dem committeten Setup von gestern:

```
git checkout main
git checkout -b mvp
```

Oder um von meinem Setup von Tag 2 zu starten. Das sichert deine eigene Arbeit auf einem Branch namens `my-day2` und setzt dein `main` auf meinen Branch:

```
git branch my-day2
git checkout --no-track -B main origin/week1day2-end
git checkout -b mvp
```

## Phase 1: Plan

```
Read docs/intent.md and interview me about anything unclear or missing: scope, users, constraints and what success looks like. Then update intent.md with my answers.
```

> Übersetzung: Lies docs/intent.md und interviewe mich zu allem, was unklar ist oder fehlt: Umfang, Benutzer, Einschränkungen und wie Erfolg aussieht. Aktualisiere dann intent.md mit meinen Antworten.

Beantworte seine Fragen. Claude Code stellt Multiple-Choice-Fragen, und du kannst deine eigene Antwort eintippen.

Lies die Änderungen in der Ansicht Source Control von VS Code und korrigiere alles, was der Agent falsch verstanden hat.

```
git add .
git commit -m "Plan: intent.md agreed"
```

## Phase 2: Design

### Die Spezifikation

```
Read docs/intent.md and write docs/spec.md with the requirements and the design for the MVP. Use the brand skill. List any concerns at the top.
```

> Übersetzung: Lies docs/intent.md und schreibe docs/spec.md mit den Anforderungen und dem Design für das MVP. Verwende den Brand-Skill. Liste etwaige Bedenken oben auf.

Beantworte jedes Bedenken und bitte deinen Agenten, `docs/spec.md` zu aktualisieren. Prüfe dann die Spezifikation gegen das Problem und die offenen Fragen in `docs/intent.md`.

```
git add .
git commit -m "Design: spec.md"
```

### Das Aussehen wählen

```
Make three different mockups of the MVP's dashboard and pipeline as HTML files in docs/mockups/, following spec.md and the brand skill. Take a screenshot of each with Playwright and save it beside the HTML.
```

> Übersetzung: Erstelle drei verschiedene Mockups des Dashboards und der Pipeline des MVP als HTML-Dateien in docs/mockups/, gemäß spec.md und dem Brand-Skill. Mache von jedem mit Playwright einen Screenshot und speichere ihn neben der HTML-Datei.

Öffne die Screenshots in VS Code und wähle den aus, der dir am besten gefällt. Bitte dann deinen Agenten, deine Wahl und deine Gründe in `docs/spec.md` festzuhalten.

```
git add .
git commit -m "Design: chosen mockup"
```

## Phase 3: Build

### Den Plan schreiben

```
Read docs/intent.md and docs/spec.md and write docs/plan.md with four sections: Files that change, Order of work, Risks and Proof. Order the work in phases. Proof lists the unit and end-to-end tests. Don't write any code yet.
```

> Übersetzung: Lies docs/intent.md und docs/spec.md und schreibe docs/plan.md mit vier Abschnitten: Files that change (geänderte Dateien), Order of work (Reihenfolge der Arbeit), Risks (Risiken) und Proof (Nachweis). Ordne die Arbeit in Phasen. Proof listet die Unit- und End-to-End-Tests auf. Schreibe noch keinen Code.

Hinterfrage dann den Plan. Zum Beispiel: Was könnte das kaputt machen? Welcher Schritt ist am riskantesten? Wogegen hast du dich entschieden? Überarbeite ihn so lange, bis ein anderer Engineer allein anhand von `docs/plan.md` bauen könnte.

```
git add .
git commit -m "Build: plan.md"
```

### Das MVP bauen

Prüfe, dass du auf dem Branch bist: `git branch` zeigt `* mvp`. Starte dann eine frische Sitzung mit sauberem Kontext (`/clear` in Claude Code) und:

```
Implement docs/plan.md, following its order of work. Write the tests in its Proof section and run them as you go. Leave the commits to me.
```

> Übersetzung: Setze docs/plan.md um und folge dabei seiner Reihenfolge der Arbeit. Schreibe die Tests aus seinem Abschnitt Proof und führe sie unterwegs aus. Überlass die Commits mir.

Das ist der längste Schritt des Tages. Wenn ein Nutzungslimit den Build stoppt, warte, bis das Limit zurückgesetzt wird, und mach in derselben Sitzung weiter.

```
git add .
git commit -m "Build: the MVP"
```

## Phase 4: Test

### Ein Befehl führt alle Tests aus

```
Make sure npm test runs all the unit and end-to-end tests and fails if any fail. Add it to AGENTS.md, run it, fix failures until it passes, and show me the output.
```

> Übersetzung: Stelle sicher, dass npm test alle Unit- und End-to-End-Tests ausführt und fehlschlägt, wenn einer fehlschlägt. Füge es zu AGENTS.md hinzu, führe es aus, behebe Fehler, bis es durchläuft, und zeig mir die Ausgabe.

### Das Aussehen prüfen

```
Start the app, use Playwright to compare it with the chosen mockup, and fix what differs. Show me the screenshots.
```

> Übersetzung: Starte die App, vergleiche sie mit Playwright mit dem gewählten Mockup und behebe, was abweicht. Zeig mir die Screenshots.

### Selbst prüfen

Führe `npm test` selbst aus. Starte dann die App so, wie `docs/STATUS.md` es beschreibt, öffne sie in deinem Browser und prüfe die Erfolgskriterien in `docs/intent.md`.

```
git add .
git commit -m "Test: check command"
```

## Phase 5: Deploy

### Die Review-Richtlinie schreiben

Eine Review-Richtlinie ist dein Urteil darüber, was in diesem Projekt wichtig ist, daher schreibst du diese Datei selbst. Lege eine neue Datei `docs/REVIEW.md` mit dem folgenden Inhalt an. Ändere alles, was du anders beurteilen würdest.

```markdown
# Review policy

Every change is reviewed against this policy before it merges. The reviewer reports its findings and doesn't change any code.

## Passes

Make a separate pass over every change for each of these:

- **Bugs:** the code does what it's meant to, including when something goes wrong.
- **Security:** no secrets or personal data are exposed, and nobody can do what they shouldn't.
- **Matches spec.md and plan.md:** the change does what those documents say, with nothing missing and nothing extra.

## Important

An Important finding must be fixed before the change merges. A finding is Important if the change breaks behavior that should work, leaks data or breaks a rule in AGENTS.md.

## Nits

A nit is a small point, such as style or naming, that doesn't block the merge. Report at most five per review.
```

Übersetzung des Inhalts zum Verständnis:

```markdown
# Review-Richtlinie

Jede Änderung wird vor dem Merge anhand dieser Richtlinie reviewt. Der Reviewer meldet seine Befunde und ändert keinen Code.

## Durchgänge

Mache für jeden dieser Punkte einen eigenen Durchgang über jede Änderung:

- **Bugs:** Der Code tut, was er soll, auch wenn etwas schiefgeht.
- **Sicherheit:** Keine Geheimnisse oder personenbezogenen Daten werden offengelegt, und niemand kann tun, was er nicht darf.
- **Entspricht spec.md und plan.md:** Die Änderung tut, was diese Dokumente sagen, ohne dass etwas fehlt und ohne Zusätzliches.

## Important (Wichtig)

Ein Important-Befund muss behoben werden, bevor die Änderung gemergt wird. Ein Befund ist Important, wenn die Änderung Verhalten kaputt macht, das funktionieren sollte, Daten preisgibt oder eine Regel in AGENTS.md verletzt.

## Nits (Kleinigkeiten)

Ein Nit ist ein kleiner Punkt, etwa Stil oder Benennung, der den Merge nicht blockiert. Melde höchstens fünf pro Review.
```

### Den Branch reviewen

Starte eine frische Sitzung (`/clear` in Claude Code), dann:

```
Review this branch against main with docs/REVIEW.md. Report only, skip style.
```

> Übersetzung: Reviewe diesen Branch im Vergleich zu main anhand von docs/REVIEW.md. Nur berichten, Stil auslassen.

Bitte deinen Agenten, die Important-Befunde zu beheben, und prüfe die Korrekturen dann nach eigenem Urteil stichprobenartig.

```
git add .
git commit -m "Deploy: review fixes"
```

### Mergen

Führe `npm test` aus und prüfe, dass es nach den Korrekturen durchläuft. Merge dann den Branch in dein `main` und lösche ihn:

```
git checkout main
git merge mvp
git branch -d mvp
```

`git log --oneline` zeigt jetzt deine Commits von Plan bis Deploy, die neuesten oben.

## Phase 6: Maintain

Starte Accountable so, wie `docs/STATUS.md` es beschreibt, und benutze es so, wie es ein Vertriebsmitarbeiter tun würde: Lege einen Deal an, schiebe ihn durch die Pipeline und erfasse ein Follow-up. Notiere, was fehlt oder falsch ist, dann:

```
Here's what I noticed using the app: [your notes]. Add these to docs/STATUS.md under Ideas for later, one line each.
```

> Übersetzung: Das ist mir bei der Nutzung der App aufgefallen: [deine Notizen]. Füge diese in docs/STATUS.md unter Ideas for later hinzu, jeweils eine Zeile.

```
git add .
git commit -m "Maintain: ideas for later"
```

## Deine Dokumente teilen

```
Share today's documents in a pull request to community_contributions, following course/for_agents/AGENT_GIT_GUIDE.md.
```

> Übersetzung: Teile die heutigen Dokumente in einem Pull Request nach community_contributions und folge dabei course/for_agents/AGENT_GIT_GUIDE.md.

Genehmige den Push, wenn dein Agent fragt. Prüfe dann den Pull Request auf GitHub. Sein Tab Files changed listet fünf Dateien auf, alle in `community_contributions/<your folder>/`: `intent.md`, `spec.md`, `plan.md`, `REVIEW.md` und `README.md`.
