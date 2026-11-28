# Anweisungen Woche 2, Tag 1

> Deutsche Übersetzung von `course/instructions/week2day1.md`. Befehle in Codeblöcken sind unverändert.

Meine Demo zu git worktrees vom Ende des Tages, falls du mitmachen möchtest. Sie läuft in einem Wegwerf-Repo und berührt Accountable daher nicht.

## Git worktrees

### Ein Wegwerf-Repo einrichten

Gehe in einem Terminal in deinem Ordner `accountable` eine Ebene nach oben, damit die Demo neben `accountable` liegt und nicht darin:

```
cd ..
git init -b main demo
```

Öffne den Ordner `demo` in VS Code (File > Open Folder) und öffne sein Terminal (Terminal > New Terminal). Klicke im Explorer mit der rechten Maustaste, wähle New File, nenne die Datei `README.md`, tippe `# Demo` hinein und speichere. Dann:

```
git add README.md
git commit -m "First commit"
```

### Einen Worktree hinzufügen

```
git worktree add ../demo-feature -b feature
git worktree list
```

Git gibt „Preparing worktree (new branch 'feature')“ aus, und die Liste zeigt zwei Ordner: `demo` auf `[main]` und `demo-feature` auf `[feature]`.

### Im zweiten Ordner arbeiten

Öffne `demo-feature` in einem zweiten VS-Code-Fenster (File > New Window, dann File > Open Folder). Klicke in dessen Explorer mit der rechten Maustaste und lege eine neue Datei namens `feature.txt` an, tippe eine Zeile hinein und speichere. Dann im Terminal dieses Fensters:

```
git add feature.txt
git commit -m "Add the feature"
```

### Zurück im ersten Ordner

Im Terminal des Fensters `demo`:

```
ls
```

Dort ist nur `README.md`, weil im ersten Ordner noch `main` ausgecheckt ist.

```
git log --oneline feature
```

Der Commit „Add the feature“ ist auch hier. Beide Ordner teilen sich ein Repository, daher gibt es zwischen ihnen nichts zu pushen oder zu pullen.

```
git checkout feature
```

Das scheitert mit „fatal: 'feature' is already checked out at ...“, weil ein Branch immer nur in einem Ordner gleichzeitig ausgecheckt sein kann.

### Mergen und aufräumen

Schließe zuerst das Fenster `demo-feature`, dann im Terminal von `demo`:

```
git merge feature
git worktree remove ../demo-feature
git branch -d feature
```

Der Merge ist ein Fast-Forward, und `feature.txt` ist jetzt in `demo`. Wenn du fertig bist, schließe das Fenster und lösche den Ordner `demo`.
