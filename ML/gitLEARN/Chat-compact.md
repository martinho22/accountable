# Git-Lernstand (kompakt)

Kurzfassung von `Chat.md`. Claude liest bei Sitzungsstart nur diese Datei.
Zuletzt aktualisiert: 28.11.2026 (Sitzung 3 läuft)

## Über den Lernenden

- Anfänger bei Git, GitHub und Git in VS Code. Lernt Schritt für Schritt auf Deutsch.
- **Langsam vorgehen:** jeden Befehl vorher erklären, nichts ohne Zustimmung ändern. Lernender tippt Befehle gern selbst im Bash-Modus (`!` als erstes Zeichen, eine Zeile).
- **Datenschutz:** Echte E-Mail-Adresse und Passwort/Token **nie** in Chat oder Protokolldateien. GitHub-Benutzername `martinho22` ist öffentlich (Visitenkarte) und darf drinstehen.

## Bisher erledigt / gelernt

- **Sitzung 1:** Lern-Setup (`Chat.md`, diese Datei, Regel in `AGENTS.md`), Screenshots (nach `images/`, nächste Nummer 06), Git Graph, Explorer-Farben, Working Directory → Staging → Commit → Push, `git add -A`. **Übung 1:** erster Commit.
- **Sitzung 2 (Fragen 10–26):**
  - `course/for_agents/AGENT_GIT_GUIDE.md` gesichtet: `origin` = Ed, Remote `fork` = eigener Fork; PRs nur aus neuem Branch ab `origin/main` mit Dateien in `community_contributions/`; Updates mit `git pull --no-rebase origin main`; Kurs nutzt `git checkout`.
  - Datenschutz: noreply-Adresse auf GitHub aktiviert, **global und lokal** in `git config user.email` gesetzt („lokal schlägt global“). Alte Commits mit `git rebase origin/main --autostash --exec "git commit --amend --no-edit --reset-author"` umgeschrieben. Anmeldedaten liegen im macOS-Schlüsselbund (`osxkeychain`), Browser-Anmeldung über VS Code (`GIT_ASKPASS`).
  - `git commit --amend -m` zum Korrigieren der letzten Nachricht.
  - Baustein D: `ML/gitLEARN/` bleibt öffentlich im Fork. Merksatz: „Was gepusht ist, ist veröffentlicht.“
  - **Übung 2 abgeschlossen:** Fork angelegt, `git remote add fork …`, erster Push zuerst abgelehnt (`fetch first`, Ed hatte 15 neue Commits) → `git pull --no-rebase --no-edit origin main` (Merge ohne Konflikte) → `git push -u fork main` erfolgreich.

- **Sitzung 3 (ab Frage 29):** `git status -sb` gelesen (` M`, `??`). Übersetzungen (`ML/README.de.md`, `ML/for_agents/`, `ML/instructions/`) bewusst mit veröffentlicht. Commit `61af78e` hatte alte Nachricht → mit `--amend -m` zu `f78d416` korrigiert (nur vor dem Push!), dann gepusht. Ohne `!` landet ein Befehl im Chat statt im Terminal. `git status` zeigt Pfade relativ zum aktuellen Ordner; `git add -A` erfasst trotzdem das ganze Repo. Fork im Browser erkundet: 7 Commits ahead (= `git log --oneline origin/main..main`), History, Preview/Code/Blame. `.claude/settings.json` und `.mcp.json` sind öffentlich, aber ohne Geheimnisse. Git vs. GitHub per Quiz geklärt (Git = Programm/Geschichte lokal, GitHub = Webseite/Anzeige + Forks/PRs); Blame = Herkunft jeder Zeile (Hash · Autor · Datum · Zeitzone · Zeilennr. · Inhalt), selbst ausprobiert. `git show` gelesen: Diff (`-`/`+`/Kontext), Hunk `@@`, `--stat`, `-- <pfad>`; Autor-E-Mail steht in jedem Commit (→ noreply). **Übung 3 (VS Code Source Control):** stagen mit +, Commit mit ✓, „Sync Changes“ → `3035d8b`. IDE-Anzeige „In <Datei>“ = Claude sieht die offene Datei/Markierung. Lernender nutzt auch das integrierte VS-Code-Terminal (gleichwertig zu `!`).

## Bekannte Begriffe

Commit, Hash, Branch, Merge, Merge-Commit, Pull Request, Fork, Remote, `origin`, `fork`, `origin/main`, `origin/main..main`, upstream (`-u`), `FETCH_HEAD`, Working Directory, Staging Area, `.gitignore`, `detached HEAD`, `git status (-sb)/add/diff/restore/commit (--amend)/log (--format)/fetch/pull (--no-rebase)/push/grep/reflog/rebase/remote (add, -v)/config (--global, --show-origin)`, Credential Helper, Token, noreply-Adresse, `&&`, `create mode 100644`, `[ahead 1]`, `!`-Präfix (Bash-Modus), `git log A..B`, History, Blame, `git blame -L`, `git show (--stat, -- <pfad>)`, Diff, Hunk, Source Control, Sync Changes, IDE-Kontext, Branch, `HEAD`, `git branch (-a, <name>, -d)`, `git checkout -b`

## Repo-Situation

- `origin` = `github.com/ed-donner/accountable` (Ed, nur holen).
- `fork` = `github.com/martinho22/accountable` (eigener Fork, öffentlich).
- Lokales `main` verfolgt `fork/main` (`-u`). Letzter Push: `3035d8b`, synchron mit dem Fork (danach nur neue Protokolländerungen).

## Offene Punkte

- `AGENTS.md`-Änderung nicht in einen PR ans Kurs-Repo mitschicken.
- Eds Änderung an `course/for_agents/AGENT_GIT_GUIDE.md` (8 Zeilen) ansehen: `git diff 3024930 5fc2a2a -- course/for_agents/AGENT_GIT_GUIDE.md`.

## Nächste Schritte (Sitzung 3)

Start: Der Lernende sagt „Ich möchte meine Git-Lernsession fortsetzen“. Nächste Frage: 42.

1. ~~Aufwärmen~~ erledigt (Commit, `--amend`, Push).
2. ~~Fork im Browser erkunden~~ erledigt: `github.com/martinho22/accountable` („X commits ahead of ed-donner/accountable:main“, Commits, Ordner `ML/`).
3. ~~Git vs. GitHub~~ erledigt.
4. ~~VS-Code-Oberfläche~~ erledigt (Frage 37/38).
5. **Eigene Branches (läuft, ab Frage 39):** `git branch`, `git checkout -b <name>`, mergen – so wie der Kurs ab Tag 3 (`mvp`).
6. Eds Änderung am Git-Guide ansehen (`git diff`, siehe Offene Punkte).
7. Später als Übung 4: eigenes privates Repo mit `git init` (Ablauf in `Chat.md` Frage 20).
