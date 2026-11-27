# Git-Lernstand (kompakt)

Kurzfassung von `Chat.md`. Claude liest bei Sitzungsstart nur diese Datei.
Zuletzt aktualisiert: 27.11.2026 (Ende Sitzung 2)

## Über den Lernenden

- Anfänger bei Git, GitHub und Git in VS Code. Lernt Schritt für Schritt auf Deutsch.
- **Langsam vorgehen:** jeden Befehl vorher erklären, nichts ohne Zustimmung ändern. Lernender tippt Befehle gern selbst im Bash-Modus (`!` als erstes Zeichen, eine Zeile).
- **Datenschutz:** Echte E-Mail-Adresse und Passwort/Token **nie** in Chat oder Protokolldateien. GitHub-Benutzername `martinho22` ist öffentlich (Visitenkarte) und darf drinstehen.

## Bisher erledigt / gelernt

- **Sitzung 1:** Lern-Setup (`Chat.md`, diese Datei, Regel in `AGENTS.md`), Screenshots (nach `images/`, nächste Nummer 03), Git Graph, Explorer-Farben, Working Directory → Staging → Commit → Push, `git add -A`. **Übung 1:** erster Commit.
- **Sitzung 2 (Fragen 10–26):**
  - `course/for_agents/AGENT_GIT_GUIDE.md` gesichtet: `origin` = Ed, Remote `fork` = eigener Fork; PRs nur aus neuem Branch ab `origin/main` mit Dateien in `community_contributions/`; Updates mit `git pull --no-rebase origin main`; Kurs nutzt `git checkout`.
  - Datenschutz: noreply-Adresse auf GitHub aktiviert, **global und lokal** in `git config user.email` gesetzt („lokal schlägt global“). Alte Commits mit `git rebase origin/main --autostash --exec "git commit --amend --no-edit --reset-author"` umgeschrieben. Anmeldedaten liegen im macOS-Schlüsselbund (`osxkeychain`), Browser-Anmeldung über VS Code (`GIT_ASKPASS`).
  - `git commit --amend -m` zum Korrigieren der letzten Nachricht.
  - Baustein D: `ML/gitLEARN/` bleibt öffentlich im Fork. Merksatz: „Was gepusht ist, ist veröffentlicht.“
  - **Übung 2 abgeschlossen:** Fork angelegt, `git remote add fork …`, erster Push zuerst abgelehnt (`fetch first`, Ed hatte 15 neue Commits) → `git pull --no-rebase --no-edit origin main` (Merge ohne Konflikte) → `git push -u fork main` erfolgreich.

## Bekannte Begriffe

Commit, Hash, Branch, Merge, Merge-Commit, Pull Request, Fork, Remote, `origin`, `fork`, `origin/main`, `origin/main..main`, upstream (`-u`), `FETCH_HEAD`, Working Directory, Staging Area, `.gitignore`, `detached HEAD`, `git status (-sb)/add/diff/restore/commit (--amend)/log (--format)/fetch/pull (--no-rebase)/push/grep/reflog/rebase/remote (add, -v)/config (--global, --show-origin)`, Credential Helper, Token, noreply-Adresse

## Repo-Situation

- `origin` = `github.com/ed-donner/accountable` (Ed, nur holen).
- `fork` = `github.com/martinho22/accountable` (eigener Fork, öffentlich).
- Lokales `main` verfolgt `fork/main`. Beim Push stand es auf `5fc2a2a` (Merge-Commit), synchron mit dem Fork.
- Protokolldateien sind wie immer einen Schritt weiter als der letzte Commit (nach Fragen 24–26 noch nicht committet).

## Offene Punkte

- `AGENTS.md`-Änderung nicht in einen PR ans Kurs-Repo mitschicken.
- Eds Änderung an `course/for_agents/AGENT_GIT_GUIDE.md` (8 Zeilen) ansehen: `git diff 3024930 5fc2a2a -- course/for_agents/AGENT_GIT_GUIDE.md`.

## Nächste Schritte

1. Protokoll committen und pushen (jetzt reicht `git push`, weil `-u` gesetzt ist). Nächste Frage: 27.
2. Fork im Browser ansehen („5 commits ahead of ed-donner/accountable:main“).
3. Git vs. GitHub (Unterschied)
4. Commit über die VS-Code-Oberfläche (+ und ✓, „Sync Changes“)
5. Eigene Branches (`git checkout -b`), wie im Kurs ab Tag 3
6. Später als Übung 3: eigenes privates Repo mit `git init` (Ablauf in `Chat.md` Frage 20)
