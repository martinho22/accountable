# Git-Lernstand (kompakt)

Kurzfassung von `Chat.md`. Claude liest bei Sitzungsstart nur diese Datei.
Zuletzt aktualisiert: 27.11.2026 (Sitzung 2)

## Über den Lernenden

- Anfänger bei Git, GitHub und Git in VS Code.
- Möchte Schritt für Schritt auf Deutsch lernen und alles nachvollziehen können.
- **Langsam vorgehen:** jeden Befehl vorher erklären, nichts ohne Zustimmung ändern, Lernender tippt gern selbst (Bash-Modus).
- **Datenschutz:** Echte E-Mail-Adresse und Passwort/Token **nie** in Chat oder Protokolldateien. Der GitHub-Benutzername `martinho22` ist öffentlich wie eine Visitenkarte und darf drinstehen (Frage 18, Baustein B entfällt).

## Bisher erledigt / gelernt

- Sitzung 1: Lern-Setup (`Chat.md`, diese Datei, Regel in `AGENTS.md`), `/clear`, Screenshots (`Cmd+Ctrl+Shift+4`, `Ctrl+V`; Bilder nach `images/`, nächste Nummer 03), Git Graph lesen, Explorer-Farben (U/A/M), Weg Working Directory → Staging → Commit → Push, markdownlint, `git add .` vs. `-A`.
- **Übung 1:** erster eigener Commit „Git-Lernprotokoll angelegt“ (`git add -A && git commit -m …`).
- Bash-Modus: `!` muss das **erste Zeichen** sein, der Befehl steht in einer Zeile (Frage 15). Keine Ausgabe bedeutet bei Git meist Erfolg.
- Frage 10: `course/for_agents/AGENT_GIT_GUIDE.md` gesichtet. Kursregeln: `origin` bleibt Eds Repo, eigener Fork als Remote **`fork`**, Push mit `git push -u fork main`. PRs nur aus einem neuen Branch ab `origin/main` mit Dateien in `community_contributions/`. Updates mit `git pull --no-rebase origin main`. Der Kurs nutzt `git checkout`.
- Frage 12: Ein Fork existiert nur auf GitHub, nie lokal (Missverständnis geklärt). Datenschutz-Konzept: A Passwort → Schlüsselbund (`osxkeychain`), B Benutzername in Dateien → `<username>`, C E-Mail in Commits → noreply, D `ML/gitLEARN/` nur lokal oder privates Repo.
- **Baustein C erledigt (Fragen 13–17):** GitHub-Einstellungen „Keep my email addresses private“ und „Block command line pushes…“ sind gesetzt. Die berufliche Adresse ist nicht im GitHub-Konto, die Push-Sperre schützt sie also nicht. noreply-Adresse **lokal** gesetzt (`.git/config`, „lokal schlägt global“). Die 2 ungepushten Commits per `git rebase origin/main --autostash --exec "git commit --amend --no-edit --reset-author"` umgeschrieben: `a19ba07` → `845b726`, `72dbd94` → `2d39387`. Verstanden: Ein Commit wird nie geändert, nur ersetzt (neuer Hash). `git reflog` ist das Sicherheitsnetz. Frage 19: Auch die **globale** `~/.gitconfig` hat jetzt die noreply-Adresse (vom Lernenden selbst gesetzt).

## Bekannte Begriffe

`/clear`, Kontext, `AGENTS.md`, Commit, Hash, Branch, Merge, Pull Request, Fork, Remote, `origin`, `origin/main`, `origin/main..main`, Working Directory, Staging Area, `.gitignore`, `git status/add/diff/restore/commit/log/fetch/pull/push/grep/reflog`, `git config` (global/lokal, `--show-origin`), `git rebase`, `--exec`, `--amend`, `--reset-author`, `--autostash`, `detached HEAD`, Credential Helper, Token, noreply-Adresse

## Repo-Situation

- `origin` = `github.com/ed-donner/accountable` (Eds Repo, kein Push möglich). Fork `github.com/martinho22/accountable` angelegt (Frage 22), Remote `fork` eingetragen. Erster Push abgelehnt (`fetch first`): Ed hat 15 neue Commits, Fork = Eds aktuelles `main` (`75e4482`). Keine Überschneidung der Dateien.
- Lokales `main` ist 2 Commits vor `origin/main` (`845b726` „Day 2 setup by ML“, `2d39387` „Git-Lernprotokoll angelegt“), beide mit noreply-Adresse, nicht gepusht.
- Lokales `main` zusätzlich mit `3024930` „Lernprotokoll: Sitzung 2 …“ (3 Commits vor `origin/main`).

## Offene Punkte

- Frage 20: D entschieden → **Option 1**: `ML/gitLEARN/` bleibt im öffentlichen Fork. Merksatz: „Was gepusht ist, ist veröffentlicht.“
- Später als Übung 3 möglich: Option 3 (eigenes privates Repo mit `git init`, Ablauf in `Chat.md` Frage 20).
- `AGENTS.md`-Änderung nicht in einen PR ans Kurs-Repo mitschicken.

## Nächste Schritte

1. **Als Nächstes:** Committet (`3024930`, Frage 21, alle 3 lokalen Commits mit noreply) → Fork ✓ → Remote `fork` ✓ → Push abgelehnt (Frage 23) → Lernender: commit → `git pull --no-rebase --no-edit origin main` → `git push -u fork main`. Nächste Frage: 24.
2. Git vs. GitHub (Unterschied)
3. Commit auch einmal über die VS-Code-Oberfläche machen (+ und ✓)
4. Push / Pull, eigene Branches
