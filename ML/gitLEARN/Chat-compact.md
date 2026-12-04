# Git-Lernstand (kompakt)

Kurzfassung von `Chat.md`. Claude liest bei Sitzungsstart nur diese Datei.
Zuletzt aktualisiert: 04.12.2026 (Sitzung 4 läuft, nächste Frage: 48)

## Über den Lernenden

- Anfänger bei Git, GitHub und Git in VS Code. Lernt Schritt für Schritt auf Deutsch.
- **Langsam vorgehen:** jeden Befehl vorher erklären, nichts ohne Zustimmung ändern. Lernender tippt Befehle gern selbst im Bash-Modus (`!` als erstes Zeichen, eine Zeile).
- **Datenschutz:** Echte E-Mail-Adresse und Passwort/Token **nie** in Chat oder Protokolldateien. GitHub-Benutzername `martinho22` ist öffentlich (Visitenkarte) und darf drinstehen.

## Bisher erledigt / gelernt

- **Sitzung 1:** Lern-Setup (`Chat.md`, diese Datei, Regel in `AGENTS.md`), Screenshots (nach `images/`, nächste Nummer 10), Git Graph, Explorer-Farben, Working Directory → Staging → Commit → Push, `git add -A`. **Übung 1:** erster Commit.
- **Sitzung 2 (Fragen 10–26):**
  - `course/for_agents/AGENT_GIT_GUIDE.md` gesichtet: `origin` = Ed, Remote `fork` = eigener Fork; PRs nur aus neuem Branch ab `origin/main` mit Dateien in `community_contributions/`; Updates mit `git pull --no-rebase origin main`; Kurs nutzt `git checkout`.
  - Datenschutz: noreply-Adresse auf GitHub aktiviert, **global und lokal** in `git config user.email` gesetzt („lokal schlägt global“). Alte Commits mit `git rebase origin/main --autostash --exec "git commit --amend --no-edit --reset-author"` umgeschrieben. Anmeldedaten liegen im macOS-Schlüsselbund (`osxkeychain`), Browser-Anmeldung über VS Code (`GIT_ASKPASS`).
  - `git commit --amend -m` zum Korrigieren der letzten Nachricht.
  - Baustein D: `ML/gitLEARN/` bleibt öffentlich im Fork. Merksatz: „Was gepusht ist, ist veröffentlicht.“
  - **Übung 2 abgeschlossen:** Fork angelegt, `git remote add fork …`, erster Push zuerst abgelehnt (`fetch first`, Ed hatte 15 neue Commits) → `git pull --no-rebase --no-edit origin main` (Merge ohne Konflikte) → `git push -u fork main` erfolgreich.

- **Sitzung 3 (Fragen 29–46):**
  - Routine: `git status -sb` lesen (` M`, `??`, `[ahead 1]`), `git add -A && git commit`, `--amend -m` (nur vor Push), `git push`. Ohne `!` landet ein Befehl im Chat statt im Terminal. Pfade im Status sind relativ zum Ordner; `git add -A` erfasst trotzdem das ganze Repo.
  - Fork im Browser erkundet (7 Commits ahead = `git log --oneline origin/main..main`, History, Preview/Code/Blame). `.claude/settings.json`/`.mcp.json` öffentlich, aber ohne Geheimnisse. Übersetzungen (`ML/README.de.md`, `ML/for_agents/`, `ML/instructions/`) bewusst veröffentlicht.
  - Git (Programm, lokal) vs. GitHub (Webseite, Forks/PRs) per Quiz geklärt. `git blame -L`, `git show` (Diff, Hunk `@@`, `--stat`, `-- <pfad>`) selbst geübt; Autor-E-Mail steht in jedem Commit (→ noreply).
  - **Übung 3:** Commit und Push über VS Code Source Control (+, ✓, „Sync Changes“). IDE-Anzeige „In <Datei>“ = Claude sieht die offene Datei. Integriertes VS-Code-Terminal ist gleichwertig zu `!`.
  - **Branches (Übung 4, läuft):** Branch = beweglicher Zettel auf einen Commit, `HEAD` = aktiver Branch. `git branch (-a)` zeigt nur an; `git checkout -b uebung` angelegt; `branch-uebung.md` gezielt gestagt und auf `uebung` committet (`9932cb1`); `git checkout main` → Datei verschwindet (Zauber bestätigt). Merge per Fast-forward erledigt (Sitzung 4).

- **Sitzung 4 (ab Frage 47):** `-sb` = `--short --branch`. Übung 4 abgeschlossen: `git merge uebung` (Fast-forward), `git log --oneline --decorate` gelesen, `git branch -d uebung`. **VS-Code-Speicherkonflikt:** Claude schreibt direkt auf die Festplatte; ist der Tab „dirty“ (weißer Punkt), fragt VS Code „Resolve save conflict“. Richtig: **Revert** (nicht Overwrite, nicht `Cmd+S`). Compare-Ansichten: „File: Compare Active File with Saved“, „Select for Compare“, Source Control, Timeline.

## Bekannte Begriffe

Commit, Hash, Branch, Merge, Merge-Commit, Pull Request, Fork, Remote, `origin`, `fork`, `origin/main`, `origin/main..main`, upstream (`-u`), `FETCH_HEAD`, Working Directory, Staging Area, `.gitignore`, `detached HEAD`, `git status (-sb)/add/diff/restore/commit (--amend)/log (--format)/fetch/pull (--no-rebase)/push/grep/reflog/rebase/remote (add, -v)/config (--global, --show-origin)`, Credential Helper, Token, noreply-Adresse, `&&`, `create mode 100644`, `[ahead 1]`, `!`-Präfix (Bash-Modus), `git log A..B`, History, Blame, `git blame -L`, `git show (--stat, -- <pfad>)`, Diff, Hunk, Source Control, Sync Changes, IDE-Kontext, Branch, `HEAD`, `git branch (-a, <name>, -d)`, `git checkout -b`, Publish Branch, `branch*`, `git log --decorate`, `git merge`, Fast-forward, `-s`/`--short`, `-b`/`--branch`, zusammengesetzte Optionen (`-sb`), Save Conflict, Dirty, Revert/Overwrite/Compare, Timeline

## Repo-Situation

- `origin` = `github.com/ed-donner/accountable` (Ed, nur holen).
- `fork` = `github.com/martinho22/accountable` (eigener Fork, öffentlich).
- Lokales `main` verfolgt `fork/main` (`-u`). Letzter Push: `e2b96f9` (Fork auf dem Stand von `main`). Branch `uebung` ist gemergt und gelöscht. Uncommittet: Protokolländerungen (Fragen 51–53).

## Offene Punkte

- `AGENTS.md`-Änderung nicht in einen PR ans Kurs-Repo mitschicken.
- PRs ans Kurs-Repo: in `community_contributions/` nur Markdown (Eds Git-Guide, Frage 51); Button „Compare & pull request“ nach Push ignorieren.

## Nächste Schritte (Sitzung 4)

Start: Der Lernende sagt „Ich möchte meine Git-Lernsession fortsetzen“. Nächste Frage: 57 (Frage 55: `HEAD -> main` wiederholt; Frage 56: `git branch -a`, `gabel` gelöscht). Gabel-Übung gemacht (Frage 54: echter Merge `0b875a0`); Push steht aus. Lokal nur noch `main`. Sitzung 4 (Push `e2b96f9` erledigt, Eds Git-Guide-Diff = Frage 51, Hash-Paare = Frage 52, `fetch` + `A..B` in beide Richtungen = Frage 53: Ed hat nichts Neues, wir haben 12 eigene Commits): Frage 47 (`-sb`), `git merge uebung` als Fast-forward, `git log --decorate` gelesen, `git branch -d uebung` erledigt (Übung 4 fertig), Frage 50 (VS-Code-Speicherkonflikt gelöst). Offen: Protokoll committen und pushen (Fragen 51–53).

1. ~~Aufwärmen~~ erledigt (Commit, `--amend`, Push).
2. ~~Fork im Browser erkunden~~ erledigt: `github.com/martinho22/accountable` („X commits ahead of ed-donner/accountable:main“, Commits, Ordner `ML/`).
3. ~~Git vs. GitHub~~ erledigt.
4. ~~VS-Code-Oberfläche~~ erledigt (Frage 37/38).
5. **Branch-Übung zu Ende:** auf `main` `git merge uebung` (erwartet **Fast-forward**, kein Merge-Commit; Unterschied zu echtem Merge mit Ed erklären) → `git branch -d uebung` → Protokoll committen → Push per VS Code „Sync Changes“. Danach evtl. Gabelung mit echtem Merge-Commit üben und Eds `*-end`-Branches ansehen.
6. Eds Änderung am Git-Guide ansehen (`git diff`, siehe Offene Punkte).
7. Später als Übung 4: eigenes privates Repo mit `git init` (Ablauf in `Chat.md` Frage 20).
