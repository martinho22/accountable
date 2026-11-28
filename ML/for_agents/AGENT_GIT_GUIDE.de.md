# Git-Leitfaden für den Coding-Agenten

> Deutsche Übersetzung von `course/for_agents/AGENT_GIT_GUIDE.md`.

Wie du dem Studenten hilfst, seine Arbeit in einem Pull Request (PR) zu teilen, Commits zu ordnen, die der Agent gemacht hat, und Eds neueste Änderungen zu holen. Der Student kann ihm ebenfalls folgen.

Der Student arbeitet eventuell unter Windows (PowerShell) oder auf einem Mac; jeder Befehl hier funktioniert auf beiden.

Der Kurs verwendet `git checkout` zum Wechseln von Branches, nie `git switch`, also verwende du ebenfalls `git checkout`.

## Wie der Kurs Branches verwendet

Das eigene `main` des Studenten enthält seinen Build für den gesamten Kurs. Jede Änderung bekommt einen eigenen Branch, etwa `mvp` an Woche 1, Tag 3, den er beim Deploy in `main` mergt und dann löscht. Eds Branches, etwa `week1day2-end`, enthalten seine Version am Ende jedes Tages, zum Aufholen. `README.md` erklärt, wie man `main` auf einen davon verschiebt.

## Wenn der Agent committet hat

Der Kurs überlässt Commits dem Studenten: Am Ende jeder Phase führt er `git add .` und `git commit -m` mit der Nachricht von der Folie aus. Ein Agent committet trotzdem manchmal zwischendurch, zum Beispiel nach jeder Phase von `docs/plan.md`. Dabei geht nichts verloren.

1. Wenn `git commit` „nothing to commit, working tree clean“ meldet, hat der Agent bereits alles committet. `git log --oneline` zeigt seine Commits, die neuesten zuerst.
2. `git branch` markiert den aktuellen Branch mit `*`. Prüfe, dass es der Branch der Phase ist, etwa `mvp`, und nicht `main`.
3. Behalte die Commits und mach weiter. Wenn `git status` noch Änderungen zeigt, committe sie mit der Nachricht von der Folie.

Für einen Commit pro Phase, wie auf den Folien, fasse die Commits des Agenten vor dem Mergen zusammen. Suche in `git log --oneline` den letzten Commit von vor der Phase und verwende seinen Hash:

```
git reset --soft <hash>
git add .
git commit -m "Build: the MVP"
```

`--soft` behält jede Änderung und ersetzt nur die Commits. Mach das nur mit Commits, die noch nicht gepusht wurden.

Wenn die Commits auf `main` gelandet sind, weil der Branch nicht zuerst angelegt wurde, verschiebe sie auf den Branch. Mit sauberem `git status` und `<hash>` als letztem Commit von vor der Phase:

```
git branch mvp
git reset --hard <hash>
git checkout mvp
```

`git branch mvp` behält die Commits des Agenten auf `mvp`, und `git reset --hard` setzt `main` auf den Stand vor der Phase zurück.

## Arbeit in einem Pull Request teilen

Ed ermutigt Studierende, ihre Arbeit mit einem PR zu teilen, der sie zu `community_contributions/` hinzufügt. Andere Studierende lernen daraus, und der Student wird auf GitHub als Contributor des Repos genannt. Eds Überblick über die Schritte steht unter https://edwarddonner.com/pr.

### 1. Das Repo forken und die Remotes setzen

Ein PR braucht einen eigenen Fork des Repos. Der Kurs legt ihn zu Beginn von Woche 1, Tag 3 an.

Der Student hat `ed-donner/accountable` geklont, also ist `origin` Eds Repo. Behalte es als `origin`: Der Kurs liest Eds Branches als `origin/<branch>`. Füge den Fork des Studenten als zweites Remote hinzu, um dorthin zu pushen.

1. Auf GitHub forkt der Student https://github.com/ed-donner/accountable in sein eigenes Konto und lässt **Copy the main branch only** angehakt.
2. Den Fork hinzufügen: `git remote add fork https://github.com/<username>/accountable.git`
3. Mit `git remote -v` prüfen: `origin` ist `ed-donner/accountable` und `fork` ist der des Studenten.

Wenn `origin` bereits der Fork des Studenten ist, weil er den Fork geklont hat, füge Eds Repo mit `git remote add upstream https://github.com/ed-donner/accountable.git` hinzu. Lies dann `upstream`, wo dieser Leitfaden `origin` sagt, und `origin`, wo er `fork` sagt.

Wenn der Student nicht weiterkommt:

- **Kein GitHub-Konto:** Er registriert sich zuerst kostenlos auf https://github.com.
- **Welcher Button:** **Fork** oben rechts auf Eds Repo-Seite, dann **Create fork** auf der folgenden Seite.
- **Der Benutzername:** Frag den Studenten nach seinem GitHub-Benutzernamen. Er steht in der Adresse seines Forks, `https://github.com/<username>/accountable`.
- **Ein Tippfehler im Remote:** `git remote set-url fork https://github.com/<username>/accountable.git` ersetzt ihn.
- **Anmelden beim ersten Push:** git fordert den Studenten auf, sich bei GitHub anzumelden, und sein GitHub-Passwort funktioniert dabei nicht. Im Terminal von VS Code bietet VS Code an, sich über den Browser anzumelden, und Git for Windows macht dasselbe. Andernfalls erstellt der Student auf GitHub ein Personal Access Token (Settings, Developer settings, Personal access tokens) mit Zugriff auf seinen Fork und fügt es selbst ein, wenn git nach einem Passwort fragt. Es kommt nie in eine Datei oder in den Chat.
- **`RPC failed; HTTP 400` bei einem großen Push:** Der Upload-Puffer von git ist für den Push zu klein. Führe `git config http.postBuffer 157286400` aus und pushe erneut. Die Einstellung gilt nur für dieses Repo.
- **GitHub verweigert einen Push, der eine Workflow-Datei hinzufügt:** Der Anmeldung des Studenten fehlt der Scope `workflow`. Bei einem Personal Access Token muss dieser Scope hinzugefügt werden. Mit der GitHub CLI fügt `gh auth refresh -s workflow` ihn hinzu.

### 2. Die Dateien in einen eigenen Ordner des Studenten legen

Die Dateien kommen nach `community_contributions/<folder>/`, wobei `<folder>` ein beliebiger Name ist, den der Student wählt. Nur Markdown kommt hinein. Screenshots, Code und Konfigurationsdateien bleiben im Fork des Studenten, was das Kurs-Repo klein hält; ein kurzes Skript kann stattdessen in einen Codeblock. Die Prüfungen des Kurses linten Code- und Konfigurationsdateien überall im Repo, sodass eine solche Datei in `community_contributions/` die CI auf Eds Branches scheitern lässt und auch die eigenen Prüfungen des Studenten scheitern lassen kann, sobald er Eds Änderungen holt.

- **Die Dokumente des Tages:** Am Ende von Woche 1, Tag 3 teilt der Student, was er an diesem Tag geschrieben hat: `docs/intent.md`, `docs/spec.md`, `docs/plan.md` und `docs/REVIEW.md`, mit einer kurzen `README.md`, die sagt, was er gebaut hat, und auf seinen Build in seinem Fork verlinkt. Pushe zuerst sein `main` zum Fork, mit `git push -u fork main`, damit der Link funktioniert: `https://github.com/<username>/accountable`.
- **Die Standards des Tages:** Am Ende von Woche 1, Tag 4 teilt der Student `docs/STANDARDS.md` und `docs/IMPROVE.md`, ohne README.
- **Die Subagenten des Tages:** Am Ende von Woche 1, Tag 5 teilt der Student seine beiden Subagenten-Dateien, `reviewer.md` und `ui-check.md` aus `.claude/agents/` in Claude Code (oder wo auch immer sein Coding-Agent seine Subagenten ablegt), ohne README. Wenn die Datei eines Subagenten ein Hook-Skript ausführt, zeige das Skript in einem Codeblock in einer kurzen `README.md` oder verlinke es im Fork.
- **Ein kleines, in sich geschlossenes Stück:** ein Skill, ein Hook, ein Subagent, ein CI-Workflow oder eine Anleitung für einen Coding-Agenten, den der Kurs nicht abdeckt, etwa `community_contributions/<folder>/skills/release-notes/SKILL.md`. Ein Hook oder CI-Workflow wird als Beschreibung geteilt, mit seinem Skript oder YAML in einem Codeblock oder im Fork verlinkt.

Das `main` des Studenten enthält seinen gesamten Build, daher kommt der PR stattdessen von einem neuen Branch, der bei Eds neuestem `main` beginnt. Er enthält nichts anderes aus der Arbeit des Studenten:

1. Kopiere die Dateien nach `community_contributions/<folder>/`.
2. Committe oder stashe alles andere, sodass `git status` nur den neuen Ordner zeigt.
3. Lege den Branch an, mit beliebigem Namen, etwa `share-day3`. Der neue Ordner kommt mit, da git nicht getrackte Dateien in Ruhe lässt:
   ```
   git fetch origin
   git checkout --no-track -b <branch> origin/main
   ```

### 3. Committen, prüfen und einreichen

```
git add community_contributions/<folder>
git commit -m "<what it is>"
git diff --numstat origin/main...HEAD
```

`--numstat` listet jede Datei im PR mit ihren hinzugefügten und gelöschten Zeilen auf. Prüfe vor dem Einreichen alle diese Punkte:

- Nicht mehr als 5 Dateien
- Insgesamt unter 2.000 geänderte Zeilen, außer bei den Dokumenten des Tages, die beliebig lang sein können
- Keine Datei außerhalb von `community_contributions/` geändert
- Keine gelöschten Zeilen
- Keine API-Schlüssel oder `.env`-Inhalte, keine unnötigen Testdateien, keine weitschweifige README oder `.env.example` und keine Emojis oder andere LLM-Artefakte

Wenn der PR eine Prüfung nicht besteht, behebe das oder teile stattdessen eine Beschreibung (Schritt 4). Pushe dann den Branch zum Fork:

```
git push -u fork <branch>
```

Auf GitHub bietet die Seite des Forks **Compare & pull request** an. Das Basis-Repository ist `ed-donner/accountable` und der Basis-Branch `main`. Gib dem PR einen kurzen Titel und ein, zwei Zeilen dazu, worum es geht. Mit der GitHub CLI macht `gh pr create --repo ed-donner/accountable --base main --head <username>:<branch>` dasselbe.

Gehe danach mit `git checkout main` (oder dem Branch, auf dem er war) zurück auf den eigenen Branch des Studenten und führe `git stash pop` aus, falls er gestasht hat.

### 4. Ein größeres Stück: eine Beschreibung teilen

Der eigene Build von Accountable des Studenten ist zu groß zum Mergen, daher teilt er stattdessen eine Beschreibung: eine Markdown-Datei in `community_contributions/<folder>/` mit dem, was er gebaut hat, seinen Erkenntnissen und einem Link zu seinem Build in seinem Fork. Screenshots kommen in den Fork, und die Beschreibung kann auf sie verlinken.

1. Pushe sein `main` zum Fork: `git push -u fork main`. Der Link ist `https://github.com/<username>/accountable`.
2. Erstelle den PR nur mit der Markdown-Datei und folge dabei den Schritten 2 und 3.

### 5. Eine Fehlerbehebung im Repo

Eine Korrektur an Eds Code oder an einer Anleitung ist als PR außerhalb von `community_contributions/` willkommen. Sofern die Korrektur nicht offensichtlich ist, spricht der Student zuerst mit Ed, im Q&A des Kurses auf Udemy oder per E-Mail an ed@edwarddonner.com.

Erstelle den Branch von dem Branch mit dem Fehler: `origin/main` für eine Anleitung oder ein Dokument in `docs/` oder den Tages-Branch für einen Fehler in Eds Build. Nimm die kleinste Änderung vor, die ihn behebt, und öffne den PR gegen diesen Branch mit einer Beschreibung, was falsch war.

## Einen Branch pushen, um CI auszuführen

An Woche 1, Tag 4 pusht der Student jeden der beiden Branches des Tages zu seinem Fork, damit GitHub Actions auf jedem läuft: `git push fork harness`, dann `git push fork dark-mode`. Merges passieren weiterhin auf dem Rechner des Studenten. Nach dem Push bietet GitHub an, einen Pull Request zu öffnen, mit einem **Compare & pull request**-Button auf der Seite des Forks und einem Link in der Ausgabe von git. Der Student kann beides ignorieren: Der Pull Request würde in Eds Repo gehen, und es wird keiner gebraucht. Workflows laufen auf einem Fork erst, wenn der Student dessen Tab **Actions** öffnet und sie aktiviert.

An Woche 1, Tag 5 pusht der Student `multi-user` auf dieselbe Weise. Nach dem Mergen pusht er sein eigenes `main` mit `git push fork main`, weil Render das `main` des Forks deployt, sobald CI darauf erfolgreich ist. Wenn git diesen Push verweigert, weil das `main` des Forks Commits hat, die seines nicht hat – das passiert, wenn Eds `main` sich zwischen seinem Klonen und seinem Forken weiterentwickelt hat –, holt er zuerst Eds neueste Änderungen (unten) und pusht dann erneut.

## Eds neueste Änderungen holen

Ed fügt dem Kurs im Lauf der Zeit Verbesserungen hinzu, auf seinem `main`. Um sie in den Build des Studenten zu übernehmen:

1. `git status` zeigt die lokalen Änderungen des Studenten.
2. Lege sie beiseite, auf eine von zwei Arten:
   - Wenn der Student sie nicht braucht: `git stash`. Sie bleiben im Stash, wo `git stash pop` sie zurückholt und `git stash drop` sie löscht.
   - Um sie zu behalten: `git add -A`, dann `git commit -m "My changes"`.
3. Auf seinem `main` mergt `git pull --no-rebase origin main` Eds neuesten Stand in seinen Build.
4. Wenn git Konflikte meldet, listet `git status` die Dateien auf. Bei einem Dokument, das der Student während des Kurses geändert hat, etwa `docs/intent.md`, behält man meist die Version des Studenten: `git checkout --ours <file>`. Andernfalls behalte die richtigen Zeilen und lösche die Konfliktmarkierungen. Dann `git add` für jede Datei, und `git commit` schließt den Merge ab. `git merge --abort` kehrt zum Stand vor dem Pull zurück.
5. Führe `npm install` und `uv sync` aus, falls sich die Abhängigkeiten geändert haben.
