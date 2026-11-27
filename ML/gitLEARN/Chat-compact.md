# Git-Lernstand (kompakt)

Kurzfassung von `Chat.md`. Claude liest bei Sitzungsstart nur diese Datei.
Zuletzt aktualisiert: 27.11.2026 (Sitzung 1)

## Über den Lernenden

- Anfänger bei Git, GitHub und Git in VS Code.
- Möchte Schritt für Schritt auf Deutsch lernen und alles nachvollziehen können.

## Bisher erledigt / gelernt

- Lern-Setup gebaut: `ML/gitLEARN/Chat.md` (volles Protokoll) + diese Kompaktdatei; Regel in `AGENTS.md`.
- Verstanden: `/clear` löscht Claudes Gesprächsgedächtnis; `AGENTS.md` wird bei jedem Start geladen und dient als „Merkzettel“.
- Screenshots an Claude im Terminal: `Cmd+Ctrl+Shift+4` → im Claude-Eingabefeld `Ctrl+V`; alternativ Datei per Drag & Drop (im VS-Code-Terminal mit `Shift`) oder Pfad nennen. Screenshots für das Protokoll werden in `ML/gitLEARN/images/` abgelegt.
- Git Graph in VS Code gelesen (Frage 4): Punkte = Commits, Linien = Branches, Merge-Commits, Pull Requests, `main` vs. `origin/main`, Statusleiste (`main*`, `0↓ 1↑`).
- Explorer-Farben (Frage 5): U = untracked (neu), A = added, M = modified, grau = ignoriert; Zahl hinter Dateiname = Anzahl Probleme (nicht Git). Weg Working Directory → `git add` → Staging → `git commit` → `git push`; Befehlstabelle in `Chat.md` Frage 5. Noch nicht praktisch geübt.
- Jedes Bild des Lernenden kommt nach `images/` und wird in `Chat.md` eingebunden (nächste Nummer: 03).
- markdownlint verstanden (Frage 6): Warnungen = Stilregeln, keine Fehler. `Chat.md` und `~/.claude/CLAUDE.md` bereinigt; Einstellungen in `ML/gitLEARN/.markdownlint.json`; Formatregeln in `AGENTS.md`.
- Bash-Modus (Frage 7): `! <befehl>` führt einen Befehl direkt aus; `pwd` zeigt den aktuellen Ordner.
- `git add .` vs. `git add -A` (Frage 8): beide stagen neu/geändert/gelöscht; `.` = nur aktueller Ordner abwärts, `-A` = ganzes Repo. Im Hauptordner identisch.
- **Laufende Übung 1 (erster Commit):** Schritte 1–3 erledigt (`status`, `add -A`, `status`). Verstanden: Datei kann gestaged **und** geändert sein (Stagen = Schnappschuss). Als Nächstes: erneut `git add -A` → sofort `git commit -m "Git-Lernprotokoll angelegt"` (Claude ändert dazwischen nichts) → `git status`/`git log --oneline -3` prüfen.

## Bekannte Begriffe

`/clear`, `/compact`, Kontext, `AGENTS.md`, Commit, Branch, Merge, Pull Request, `origin`, `origin/main`, Push/Pull, Fork (nur grob), Untracked/Modified, Working Directory, Staging Area, `.gitignore`, `git status/add/diff/restore/commit/log/fetch/pull/push`

## Repo-Situation

- `origin` = `github.com/ed-donner/accountable` (Ed Donners Repo, **kein eigener Fork**, also kein Push möglich).
- Lokales `main` ist 1 Commit vor `origin/main` („Day 2 setup by ML“, nicht gepusht).

## Offene Punkte

- `ML/gitLEARN/*` und die Änderung an `AGENTS.md` sind **noch nicht committet**. Das ist als erster eigener Commit geplant.
- Später beachten: `AGENTS.md`-Änderung nicht in einen Pull Request ans Kurs-Repo (Ed Donner) mitschicken.
- Klären: eigenen Fork anlegen, um Arbeit auf GitHub zu sichern?

## Nächste Schritte

1. Thema Ed Donners Repo / Fork (vom Lernenden angekündigt)
2. Git vs. GitHub (Unterschied)
3. Erster eigener Commit in VS Code (gitLEARN-Dateien + `AGENTS.md`)
4. Fork und Remotes (eigenes GitHub-Repo)
5. Push / Pull, eigene Branches
