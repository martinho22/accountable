# Anweisungen Woche 1, Tag 4

> Deutsche Übersetzung von `course/instructions/week1day4.md`. Befehle und Prompts in Codeblöcken sind im englischen Original belassen, damit du sie unverändert kopieren kannst; unter jedem Prompt steht eine deutsche Übersetzung.

Alle Prompts, um dein Harness zu bauen und das heutige Feature umzusetzen.

## Teil 1: Das Harness

### Den Branch starten

Von deinem eigenen `main`:

```
git checkout main
git checkout -b harness
```

Oder um mit meiner Version von Tag 3 weiterzumachen. Das sichert deine eigene Arbeit auf einem Branch namens `my-version` und setzt dein `main` auf meinen Branch:

```
git branch my-version
git checkout --no-track -B main origin/week1day3-end
git checkout -b harness
```

Installiere gitleaks einmalig.

Mac:

```
brew install gitleaks
```

Windows:

```
winget install -e --id Gitleaks.Gitleaks
```

### Das Repo als Gedächtnis: die Dokumente neu ordnen

```
Please reorganize the docs, ready for future changes. Move docs/intent.md and docs/plan.md into docs/changes/mvp/. Rewrite docs/spec.md so it describes the whole product as it stands today, bringing in the problem statement from the intent and removing anything that makes the intent the authority. Update AGENTS.md: spec.md is the first thing to read, each change has a folder docs/changes/<branch name>/ with its intent.md and plan.md, and only the current change's folder gets read. Add a line to docs/REVIEW.md to flag code that spec.md doesn't describe. Don't change any code.
```

> Übersetzung: Bitte ordne die Dokumente neu, bereit für künftige Änderungen. Verschiebe docs/intent.md und docs/plan.md nach docs/changes/mvp/. Schreibe docs/spec.md so um, dass es das ganze Produkt beschreibt, wie es heute dasteht, übernimm die Problembeschreibung aus dem Intent und entferne alles, was den Intent zur maßgeblichen Quelle macht. Aktualisiere AGENTS.md: spec.md wird als Erstes gelesen, jede Änderung hat einen Ordner docs/changes/<branch name>/ mit ihrer intent.md und plan.md, und nur der Ordner der aktuellen Änderung wird gelesen. Füge docs/REVIEW.md eine Zeile hinzu, die Code markiert, den spec.md nicht beschreibt. Ändere keinen Code.

```
git add .
git commit -m "Harness: reorganize the docs"
```

### Durchgesetzte Standards: deine Standards schreiben

Schreibe `docs/STANDARDS.md` selbst. Sag, wie Code in diesem Repo geschrieben werden soll: was du magst, was du nicht akzeptierst und wie gut für dich aussieht. Eine kurze Datei in deinen eigenen Worten genügt.

Dann:

```
Point to docs/STANDARDS.md from AGENTS.md, and add a line to docs/REVIEW.md to check changes against it. Don't change docs/STANDARDS.md.
```

> Übersetzung: Verweise in AGENTS.md auf docs/STANDARDS.md und füge docs/REVIEW.md eine Zeile hinzu, die Änderungen dagegen prüft. Ändere docs/STANDARDS.md nicht.

```
git add .
git commit -m "Harness: coding standards"
```

### Durchgesetzte Standards: die Prüfungen hinzufügen

Das ist der längste Schritt des Tages. Der Prompt verlangt 80 % Coverage durch Unit-Tests, was ich verwende, und das zu erreichen kann bedeuten, viele neue Tests zu schreiben. Du kannst 80 % auf eine niedrigere Zahl ändern oder `, with unit test coverage of at least 80%` löschen, um Coverage wegzulassen.

Optional, nur in Claude Code: Beginne den Prompt mit „Use a dynamic workflow to“ und schreibe das folgende „Add“ klein. Claude Code verteilt die Arbeit dann gleichzeitig auf mehrere Agenten, was schneller sein kann, aber mehr von den Limits deines Plans verbraucht.

```
Add npm run check, which runs all of these and fails if any of them fails:
- Prettier and ESLint for the frontend, using the recommended TypeScript, React Hooks and accessibility rules
- ruff format and ruff check for the backend
- A maximum cyclomatic complexity of 15 per function, using ESLint's complexity rule and ruff's C901 rule
- tsc for the frontend and ty for the backend
- gitleaks across the repo, allowing the git-ignored .env
- npm test, with unit test coverage of at least 80%
Add npm run check:quick, which runs the same checks without the end-to-end tests. Add npm run format to fix the formatting. Fix what the checks find, without weakening any rule. If a rule doesn't suit this project, ask me first. Add npm run check to AGENTS.md, run it and show me the output.
```

> Übersetzung: Füge npm run check hinzu, das all dies ausführt und fehlschlägt, wenn eines davon fehlschlägt:
>
> - Prettier und ESLint für das Frontend, mit den empfohlenen Regeln für TypeScript, React Hooks und Barrierefreiheit
> - ruff format und ruff check für das Backend
> - eine maximale zyklomatische Komplexität von 15 pro Funktion, mit der complexity-Regel von ESLint und der Regel C901 von ruff
> - tsc für das Frontend und ty für das Backend
> - gitleaks über das ganze Repo, wobei die von git ignorierte .env erlaubt ist
> - npm test, mit einer Unit-Test-Coverage von mindestens 80 %
>
> Füge npm run check:quick hinzu, das dieselben Prüfungen ohne die End-to-End-Tests ausführt. Füge npm run format hinzu, um die Formatierung zu korrigieren. Behebe, was die Prüfungen finden, ohne eine Regel abzuschwächen. Wenn eine Regel nicht zu diesem Projekt passt, frag mich zuerst. Füge npm run check zu AGENTS.md hinzu, führe es aus und zeig mir die Ausgabe.

```
git add .
git commit -m "Harness: npm run check"
```

### Feedback in der Schleife: die Hooks hinzufügen

```
Add three hooks:
- A lefthook pre-commit hook that formats the staged files, then runs lint, types and gitleaks. Skip the tests, so that it stays quick.
- A hook for this coding agent that runs npm run check:quick when you finish a turn and sends any failure back to you to fix. It should block once and then let you stop, so it can't loop forever.
- A hook for this coding agent that blocks any edit to .env.
Test each one and tell me how you tested it. If this coding agent doesn't support one of these hooks, tell me.
```

> Übersetzung: Füge drei Hooks hinzu:
>
> - Einen lefthook-pre-commit-Hook, der die gestagten Dateien formatiert und dann Lint, Typen und gitleaks ausführt. Lass die Tests weg, damit er schnell bleibt.
> - Einen Hook für diesen Coding-Agenten, der npm run check:quick ausführt, wenn du einen Durchgang beendest, und jeden Fehler zur Behebung an dich zurückschickt. Er soll einmal blockieren und dich dann aufhören lassen, damit er nicht endlos in einer Schleife läuft.
> - Einen Hook für diesen Coding-Agenten, der jede Bearbeitung von .env blockiert.
>
> Teste jeden und sag mir, wie du ihn getestet hast. Wenn dieser Coding-Agent einen dieser Hooks nicht unterstützt, sag es mir.

```
git add .
git commit -m "Harness: hooks"
```

### Feedback in der Schleife: CI hinzufügen

Öffne deinen Fork auf GitHub und klicke auf den Tab **Actions**. Wenn GitHub fragt, aktiviere Workflows. Dann:

```
Add .github/workflows/ci.yml with one job named check that runs on every push to any branch. It installs gitleaks and runs it across the repo first, so a leaked secret fails the run straight away. Then it installs Node and uv, and runs npm run check with the Google Chrome already on GitHub's runner. If it fails, upload the Playwright report. Add no secrets. astral-sh/setup-uv has no major version tags like v10, so use the full version number of its latest release, and let it install the latest uv.
```

> Übersetzung: Füge .github/workflows/ci.yml mit einem Job namens check hinzu, der bei jedem Push auf einen beliebigen Branch läuft. Er installiert gitleaks und führt es zuerst über das ganze Repo aus, damit ein geleaktes Geheimnis den Lauf sofort scheitern lässt. Dann installiert er Node und uv und führt npm run check mit dem Google Chrome aus, das bereits auf GitHubs Runner vorhanden ist. Wenn er fehlschlägt, lade den Playwright-Report hoch. Füge keine Secrets hinzu. astral-sh/setup-uv hat keine Major-Version-Tags wie v10, also verwende die volle Versionsnummer des neuesten Releases und lass es das neueste uv installieren.

```
git add .
git commit -m "Harness: CI"
git push fork harness
```

Beobachte den Lauf im Tab **Actions**, bis er erfolgreich ist. Meiner hat etwa 15 Minuten gedauert. Wenn er fehlschlägt, öffne den Lauf, kopiere den Fehler und bitte deinen Agenten, die eigentliche Ursache zu finden und zu beheben. Committe und pushe dann erneut.

### Sicherheit: es scheitern lassen

Starte einen Branch, den du wegwerfen wirst:

```
git checkout -b make-it-fail
```

Füge diese Zeile oben in `frontend/src/main.tsx` ein und ersetze die spitzen Klammern durch 32 zufällige Buchstaben und Ziffern, die du dir ausdenkst:

```
// const apiKey = "<32 random letters and digits>";
```

Versuche, es zu committen. Der pre-commit-Hook sollte dich stoppen:

```
git add .
git commit -m "Fake key"
```

Überspringe jetzt den Hook, was jeder kann, und pushe:

```
git commit --no-verify -m "Fake key"
git push fork make-it-fail
```

Der Tab **Actions** zeigt, wie der Lauf innerhalb einer Minute beim Secret-Scan scheitert. Aufräumen:

```
git checkout harness
git branch -D make-it-fail
git push fork --delete make-it-fail
```

### Harness-Disziplin: den Verbesserungsschritt hinzufügen

````
Create docs/IMPROVE.md with exactly this text, and add a line to AGENTS.md to follow it at Deploy, after the review fixes and before the merge.

# Improve the harness

Run this at Deploy, after the review fixes and before the merge.

1. Look at what went wrong on this change: the review's findings, what the person corrected and what the checks caught.
2. For a mistake that has happened twice, add the correction to AGENTS.md or docs/REVIEW.md, or suggest a change to docs/STANDARDS.md for the person to make. If a tool can catch it, add it to the checks instead.
3. Remove anything out of date.
4. Improve this file, so that the next round makes a better change. Keep this as the last step.
````

> Übersetzung: Erstelle docs/IMPROVE.md mit genau diesem Text und füge AGENTS.md eine Zeile hinzu, ihm beim Deploy zu folgen, nach den Korrekturen aus dem Review und vor dem Merge.
>
> **Das Harness verbessern** – Führe dies beim Deploy aus, nach den Korrekturen aus dem Review und vor dem Merge.
>
> 1. Sieh dir an, was bei dieser Änderung schiefgelaufen ist: die Befunde des Reviews, was die Person korrigiert hat und was die Prüfungen gefunden haben.
> 2. Bei einem Fehler, der zweimal passiert ist, füge die Korrektur zu AGENTS.md oder docs/REVIEW.md hinzu oder schlage der Person eine Änderung an docs/STANDARDS.md vor. Wenn ein Tool ihn finden kann, füge ihn stattdessen zu den Prüfungen hinzu.
> 3. Entferne alles Veraltete.
> 4. Verbessere diese Datei, damit die nächste Runde eine bessere Änderung hervorbringt. Behalte dies als letzten Schritt.

```
git add .
git commit -m "Harness: improve"
```

Merge das Harness in `main`:

```
git checkout main
git merge harness
git branch -d harness
```

## Teil 2: Dark Mode

```
git checkout -b dark-mode
```

### Plan

Starte eine frische Sitzung (`/clear` in Claude Code), dann:

````
Create docs/changes/dark-mode/intent.md with the text below. Then read it with docs/spec.md and ask me about anything unclear, at most three questions. Update the intent with my answers.

# Intent: dark mode

## Problem

Accountable only has a light mode, and some people prefer a dark screen.

## Proposed outcome

A dark mode with a toggle on every page, across every section.

## Constraints

- Light mode stays the default, and the app remembers the choice.
- Light mode looks exactly as it does today, apart from the toggle.
- Colors stay in one place, as tokens, with no scattered overrides.
- Text in dark mode meets the same contrast rules as spec.md.
- Charts, dialogs and messages follow the mode too.
- No new dependencies unless the plan makes the case for one.

## Not in this change

- Following the device's own dark mode setting.
- A layout for phones.

## Success criteria

1. npm run check passes.
2. A new end-to-end test proves that the toggle works and is remembered after a reload.
3. Screenshots of the dashboard and the pipeline in both modes are saved in docs/changes/dark-mode/.
````

> Übersetzung: Erstelle docs/changes/dark-mode/intent.md mit dem folgenden Text. Lies ihn dann zusammen mit docs/spec.md und frag mich zu allem Unklaren, höchstens drei Fragen. Aktualisiere den Intent mit meinen Antworten.
>
> **Intent: Dark Mode**
>
> **Problem:** Accountable hat nur einen hellen Modus, und manche Menschen bevorzugen einen dunklen Bildschirm.
>
> **Angestrebtes Ergebnis:** Ein Dark Mode mit einem Umschalter auf jeder Seite, über alle Bereiche hinweg.
>
> **Einschränkungen:**
>
> - Der helle Modus bleibt Standard, und die App merkt sich die Wahl.
> - Der helle Modus sieht genau so aus wie heute, abgesehen vom Umschalter.
> - Farben bleiben an einer Stelle, als Tokens, ohne verstreute Überschreibungen.
> - Text im Dark Mode erfüllt dieselben Kontrastregeln wie in spec.md.
> - Diagramme, Dialoge und Meldungen folgen ebenfalls dem Modus.
> - Keine neuen Abhängigkeiten, es sei denn, der Plan begründet eine.
>
> **Nicht Teil dieser Änderung:**
>
> - Der Dark-Mode-Einstellung des Geräts folgen.
> - Ein Layout für Handys.
>
> **Erfolgskriterien:**
>
> 1. npm run check läuft durch.
> 2. Ein neuer End-to-End-Test beweist, dass der Umschalter funktioniert und nach einem Neuladen gemerkt wird.
> 3. Screenshots des Dashboards und der Pipeline in beiden Modi sind in docs/changes/dark-mode/ gespeichert.

```
git add .
git commit -m "Plan: intent.md agreed"
```

### Design

```
Read docs/changes/dark-mode/intent.md and update docs/spec.md so it describes the product with dark mode, as it will be once this change is merged. Use the brand skill. List any concerns at the top of your reply.
```

> Übersetzung: Lies docs/changes/dark-mode/intent.md und aktualisiere docs/spec.md so, dass es das Produkt mit Dark Mode beschreibt, wie es sein wird, sobald diese Änderung gemergt ist. Verwende den Brand-Skill. Liste etwaige Bedenken oben in deiner Antwort auf.

Kläre die Bedenken und lies dann die Änderungen an `docs/spec.md` in der Ansicht Source Control von VS Code. Dieser Diff ist dein Design.

```
git add .
git commit -m "Design: spec.md"
```

### Build

```
Read docs/changes/dark-mode/intent.md and docs/spec.md and write docs/changes/dark-mode/plan.md with four sections: Files that change, Order of work, Risks and Proof. Order the work in phases. Proof lists the unit and end-to-end tests. Don't write any code yet.
```

> Übersetzung: Lies docs/changes/dark-mode/intent.md und docs/spec.md und schreibe docs/changes/dark-mode/plan.md mit vier Abschnitten: Files that change, Order of work, Risks und Proof. Ordne die Arbeit in Phasen. Proof listet die Unit- und End-to-End-Tests auf. Schreibe noch keinen Code.

```
git add .
git commit -m "Build: plan.md"
```

Starte eine frische Sitzung (`/clear` in Claude Code), dann:

```
Implement docs/changes/dark-mode/plan.md, following its order of work. Write the tests in its Proof section and run them as you go. Leave the commits to me.
```

> Übersetzung: Setze docs/changes/dark-mode/plan.md um und folge dabei seiner Reihenfolge der Arbeit. Schreibe die Tests aus seinem Abschnitt Proof und führe sie unterwegs aus. Überlass die Commits mir.

```
git add .
git commit -m "Build: dark mode"
```

### Test

```
Run npm run check and fix failures until it passes. Then take the screenshots in the intent's success criteria with Playwright, and show me the output and the screenshots.
```

> Übersetzung: Führe npm run check aus und behebe Fehler, bis es durchläuft. Mache dann mit Playwright die Screenshots aus den Erfolgskriterien des Intents und zeig mir die Ausgabe und die Screenshots.

Führe `npm run check` selbst aus, öffne die App und geh die Erfolgskriterien im Intent durch.

```
git add .
git commit -m "Test: checks and screenshots"
```

Wenn git sagt, dass es nichts zu committen gibt, hat dein Agent die Screenshots schon beim Build gemacht, also mach einfach weiter.

### Deploy

Starte eine frische Sitzung, dann:

```
Review this branch against main with docs/REVIEW.md. Report only, skip style.
```

> Übersetzung: Reviewe diesen Branch im Vergleich zu main anhand von docs/REVIEW.md. Nur berichten, Stil auslassen.

Behebe die Important-Befunde, dann:

```
git add .
git commit -m "Deploy: review fixes"
```

In derselben Sitzung:

```
Follow docs/IMPROVE.md for this change. Leave the commits to me.
```

> Übersetzung: Folge docs/IMPROVE.md für diese Änderung. Überlass die Commits mir.

```
git add .
git commit -m "Deploy: harness improved"
git push fork dark-mode
```

Warte auf den Tab **Actions**. Dieser Lauf dauert etwa 20 Minuten. GitHub läuft unter Linux, daher kann er an etwas scheitern, das dein eigener Rechner nicht zeigt. Wenn er fehlschlägt, öffne den Lauf und kopiere den Fehler:

```
The CI run failed with this error: [paste the error]. Find the root cause, fix it and run npm run check. Leave the commits to me.
```

> Übersetzung: Der CI-Lauf ist mit diesem Fehler gescheitert: [Fehler einfügen]. Finde die eigentliche Ursache, behebe sie und führe npm run check aus. Überlass die Commits mir.

```
git add .
git commit -m "Deploy: CI fix"
git push fork dark-mode
```

Wenn der Lauf erfolgreich ist, lies die Folie „Would you merge it?“ (Würdest du es mergen?), und wenn ja:

```
git checkout main
git merge dark-mode
git branch -d dark-mode
```

### Maintain

Starte die App und probiere sie in beiden Modi aus. Dann:

```
Here's what I noticed using the app: [your notes]. Add these to docs/STATUS.md under Ideas for later, one line each.
```

> Übersetzung: Das ist mir bei der Nutzung der App aufgefallen: [deine Notizen]. Füge diese in docs/STATUS.md unter Ideas for later hinzu, jeweils eine Zeile.

```
git add .
git commit -m "Maintain: ideas for later"
```
