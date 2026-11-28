# Leitfaden Woche 1 für den Coding-Agenten: Heute bereit für die Branche

> Deutsche Übersetzung von `course/for_agents/AGENT_GUIDE_WEEK1.md`.

Dieser Leitfaden folgt Eds Weg. Für einen Studenten auf dem Weg für günstige oder kostenlose Modelle (`course/cheap_llm_instructions/`) lies zuerst „The route for cheap or free models“ in `course/for_agents/AGENT_COURSE_GUIDE.md`.

## Tag 1: Der AI SDLC

Keine Arbeit im Repo. Die Folien behandeln den Kurs, wie Coding-Agenten den Beruf verändern (Stellenanzeigen, die fünf Stufen der Einführung), die AI-SDLC-Lebenszyklen von Anthropic, AWS, OpenAI, Google und Atlassian sowie die Rolle des Menschen: Intent, Urteilsvermögen, Geschmack und Verantwortung. Der schnelle Erfolg ist eine kleine App, gebaut aus einem einzigen Absatz im kostenlosen Plan von Claude.

## Tag 2: Crashkurs Coding-Agenten

**Teil 1, Einstimmung.** Wie LLMs funktionieren, Tokens und das Kontextfenster, Intelligenz, Geschwindigkeit und Kosten auf Artificial Analysis und was ein Agent ist: ein LLM, das in einer Schleife innerhalb eines Harness Tools aufruft. Studierende, die das schon kennen, können es mit doppelter Geschwindigkeit ansehen.

**Teil 2, die Agenten.** Ein Coding-Agent ist ein Harness (Claude Code, Copilot, Codex, Cursor, OpenCode, Pi oder Antigravity CLI) plus ein LLM. Die Folien behandeln die Oberflächen, in denen es jeden Agenten gibt, eine Zeitleiste von 2024 bis 2026 mit November 2025 als Wendepunkt, die vier Wege, den Kurs zu machen, die Installationen (VS Code, Git, Node, uv und ein Coding-Agent), das Klonen dieses Repos und die Befehle in jedem Agenten (die Tabelle oben in jeder Anleitung).

**Teil 3, der Crashkurs,** in Claude Code. Der Student richtet seinen Agenten Schritt für Schritt ein, während die Folien jedes Teil erklären. Die Anleitung jedes Agenten, `course/coding_agents/<agent>.md`, hat dieselben elf Abschnitte. Nach „Install and sign in“ sind das:

- **Markdown und AGENTS.md:** `AGENTS.md` und `docs/intent.md` lesen.
- **Deine eigene Anweisungsdatei:** eine persönliche Vorliebe in die Datei auf Benutzerebene schreiben.
- **Konfigurationsordner und Scopes:** sich in den Konfigurationsordnern des Agenten umsehen.
- **Einstellungen:** die gemeinsamen und persönlichen Einstellungsdateien; nichts zu ändern.
- **Berechtigungen:** in Claude Code `Bash(npm test)` erlauben, vor `git push` nachfragen, das Lesen von `.env` verbieten. Der Auto-Modus setzt breite Erlaubnisregeln wie `Bash(npm run *)` außer Kraft.
- **MCP:** den Playwright-Server mit Projekt-Scope hinzufügen.
- **Code Mode:** eine Erklärung, nichts zu tun.
- **Ein Skill:** `docs/BRAND.md` in einen `brand`-Skill verschieben.
- **Ein Plugin:** in Claude Code `frontend-design`.
- **Setup prüfen und committen:** das Repo mit dem Verzeichnisbaum und der Checkliste in der Anleitung abgleichen, dann mit `git add .` und `git commit -m "Day 2 setup"` committen. Das MVP wird an Tag 3 gebaut.

Die Folien behandeln außerdem das Kontextfenster: was es füllt, `/context` und was `/compact` macht.

**Das Handout.** Tag 2 endet mit einer schriftlichen Lektion auf Udemy: einem PDF mit einer einseitigen Referenz für jeden Coding-Agenten. Jede Seite behandelt Installation, die gängigen Slash-Befehle, die Dateien und Ordner im Repo und im Home-Ordner, MCP-Server und Plugins, Profi-Tipps sowie die IDE- oder App-Version. Wenn der Student eine Kurzreferenz für seinen Agenten möchte, verweise ihn darauf.

**Worauf achten:**

- Claude Code ignoriert die Einstellungen des Projekts, bis dem Ordner vertraut wurde, und bittet den Studenten beim ersten Start, einen neuen Server in `.mcp.json` zu genehmigen. Beides akzeptieren.
- Nach dem Skill-Schritt ist `docs/BRAND.md` weg, und die Markenrichtlinien stecken im Skill. Verwende den Skill für jede UI-Arbeit.
- Wenn der Student das Setup übersprungen hat, holt `git checkout week1day2-end` Eds Setup. Eds Branch enthält die Dateien von Claude Code; ein Student mit einem anderen Agenten wiederholt die Schritte in seiner Anleitung, die Dateien dafür hinzufügen, wie Abschnitt 11 der Anleitung auflistet. `docs/BRAND.md` ist auf Eds Branch weg, also kopiere für den Brand-Skill `.claude/skills/brand/` nach `.agents/skills/brand/` (Copilot und OpenCode lesen `.claude/skills/` so, wie es ist).

## Tag 3: Anthropic AI-SDLC

Der Student baut das MVP von Accountable, ein Vertriebs-CRM für eine Person, aus dem Intent auf Geschäftsebene in `docs/intent.md`. Zuerst forkt der Student das Repo auf GitHub und fügt den Fork als zweites Remote `fork` hinzu (Schritt 1 von „Sharing work in a pull request“ in `course/for_agents/AGENT_GIT_GUIDE.md`). Das MVP durchläuft dann jede Phase von Anthropics KI-nativem SDLC auf einem Branch namens `mvp`:

- **Plan:** Der Agent interviewt den Studenten und aktualisiert `docs/intent.md` mit seinen Antworten.
- **Design:** Der Agent schreibt `docs/spec.md` und erstellt drei Mockups in `docs/mockups/`, und der Student wählt eines aus.
- **Build:** Der Agent schreibt `docs/plan.md` in Phasen, der Student hinterfragt ihn, und eine frische Sitzung baut das MVP danach.
- **Test:** `npm test` führt alle Unit- und End-to-End-Tests aus, und der Agent vergleicht die App mithilfe von Playwright mit dem gewählten Mockup. Dann führt der Student die Prüfungen aus und benutzt die App selbst. Sobald `npm test` funktioniert, schlägt Ed einen optionalen Schritt vor: den Agenten bitten, es schneller zu machen, indem Tests wo möglich parallel laufen. Wenn der Student das möchte, gib jedem End-to-End-Worker eigene Server und eine eigene Datenbank und wähle die Anzahl der Worker nach den Kernen und dem Arbeitsspeicher des Rechners, wie es `scripts/test-plan.mjs` und `scripts/test-servers.mjs` auf `week1day3-end` tun.
- **Deploy:** Der Student erstellt `docs/REVIEW.md` von Hand nach der Richtlinie in `course/instructions/week1day3.md`, eine frische Sitzung reviewt den Branch danach, der Agent behebt die Important-Befunde, und der Student mergt `mvp` in `main`.
- **Maintain:** Der Student benutzt die App und trägt Ideen in `docs/STATUS.md` ein.
- **Teilen:** Der Student kopiert die Dokumente des Tages in einen eigenen Ordner in `community_contributions/` und öffnet einen PR („The day's documents“ in `course/for_agents/AGENT_GIT_GUIDE.md`).

Die Prompts und Commit-Befehle stehen in `course/instructions/week1day3.md`. Der Student committet am Ende jeder Phase mit `git add .` und `git commit -m` und der Nachricht von der Folie, etwa `"Design: spec.md"`. Am Ende des Tages zeigt `git log --oneline` einen Commit pro Phase.

**Worauf achten:**

- **Nutzungsgrenzen:** Tag 3 ist der aufwendigste Tag der Woche. Bei einem kleineren Plan wie Claude Pro verwende Sonnet oder ein Entsprechendes, und wenn ein Limit den Build stoppt, warte auf das Zurücksetzen und mach in derselben Sitzung weiter („Models and usage limits“ in `course/for_agents/AGENT_COURSE_GUIDE.md`).
- **Der Agent committet eventuell seine eigene Arbeit,** zum Beispiel nach jeder Phase, wenn `plan.md` jede Phase als Commit-Punkt bezeichnet. Das ist in Ordnung. „If the agent has committed“ in `course/for_agents/AGENT_GIT_GUIDE.md` erklärt, was zu tun ist.
- **Das Review kann Important-Bugs finden, die jeder Test übersehen hat.** Genau dafür ist die Phase da, und es bedeutet nicht, dass der Build gescheitert ist. Der Agent behebt sie vor dem Merge.

## Tag 4: Harness Engineering

Der Student fügt Accountable ein Harness hinzu und führt dann eine Änderung mit dem Harness durch alle sechs Phasen. Die Prompts stehen in `course/instructions/week1day4.md`. Jeder Teil hat einen eigenen Branch, und der Student mergt jeden davon in sein eigenes `main`.

**Teil 1, das Harness,** auf einem Branch namens `harness`, mit einem Schritt für jede Praxis:

- **Gemeinsame Fähigkeiten:** Der Student startet den Branch und installiert gitleaks.
- **Das Repo als Gedächtnis:** Der Agent verschiebt `intent.md` und `plan.md` nach `docs/changes/mvp/`, und `docs/spec.md` wird zur Beschreibung des ganzen Produkts.
- **Durchgesetzte Standards:** Der Student schreibt `docs/STANDARDS.md` von Hand. Der Agent fügt dann `npm run check`, `npm run check:quick` und `npm run format` hinzu.
- **Feedback in der Schleife:** Der Agent fügt einen lefthook-pre-commit-Hook hinzu, einen Hook, der `npm run check:quick` ausführt, wenn er einen Durchgang beendet, einen Hook, der Bearbeitungen an `.env` blockiert, und einen GitHub-Actions-Workflow. Der Student pusht den Branch zu seinem Fork und beobachtet den Lauf.
- **Sicherheit:** Der Student versucht, einen gefälschten Schlüssel zu committen, und sieht, wie der Hook ihn stoppt; dann überspringt er den Hook und sieht CI scheitern.
- **Harness-Disziplin:** Der Agent fügt `docs/IMPROVE.md` hinzu, und der Student mergt `harness` in `main`.

**Teil 2, Dark Mode,** auf einem Branch namens `dark-mode`. Die Phasen sind dieselben wie an Tag 3. Der Intent hat einen eigenen Ordner, `docs/spec.md` wird auf dem Branch bearbeitet, `npm run check` ersetzt `npm test`, und `docs/IMPROVE.md` kommt beim Deploy zum Einsatz. Der Student pusht den Branch zu seinem Fork, wartet auf CI und mergt in `main`.

**Worauf achten:**

- **Coverage:** Ed verwendet 80 %, und das zu erreichen ist der längste Schritt des Tages. Der Student kann die Zahl im Prompt senken oder Coverage weglassen. Bei einem kleineren Plan schlage eine niedrigere Zahl vor.
- **gitleaks:** Der pre-commit-Hook verweigert jeden Commit, wenn gitleaks nicht installiert ist, und seine Meldung sagt, wie man es installiert. Die Prüfung erlaubt die von git ignorierte `.env`, in die ab Tag 5 die eigenen Schlüssel des Studenten kommen.
- **CI ist langsam:** 15 bis 20 Minuten bei Eds Build, weil die End-to-End-Tests auf GitHubs kleinem Rechner einer nach dem anderen laufen. Ein geleaktes Geheimnis scheitert früher, weil gitleaks als eigener Schritt läuft, bevor irgendetwas anderes installiert wird.
- **Der Browser in CI:** Die End-to-End-Tests verwenden das Google Chrome, das GitHubs Ubuntu-Runner bereits hat, weil Chrome der Browser ist, den Accountable unterstützt. Installiere dafür nicht Playwrights Chromium.
- **CI scheitert bei „Set up job“:** GitHub konnte eine Action in der Version, die der Workflow nennt, nicht finden. `astral-sh/setup-uv` veröffentlicht seit v8 nur noch exakte Versionen, daher scheitert `@v10`. Der CI-Prompt sagt das, aber ein Agent kann es trotzdem übersehen. Verwende die volle Version des neuesten Releases, etwa `@v10.3.3`. Lass seine `version`-Einstellung weg, damit es das neueste uv installiert.
- **CI scheitert, aber auf dem Rechner des Studenten läuft es durch:** GitHub läuft unter Linux auf einem kleinen Rechner, daher zeigen sich manche Fehler nur dort. Lies den Fehler im Lauf, finde die eigentliche Ursache, behebe sie auf dem Branch und pushe erneut, ohne den Test zu überspringen oder abzuschwächen.
- **Der gefälschte Schlüssel:** `npm run check` bleibt rot, bis `make-it-fail` sowohl auf dem Rechner des Studenten als auch in seinem Fork gelöscht ist, weil gitleaks jeden Branch scannt.
- **Hooks in anderen Agenten:** Wenn der Agent des Studenten einen Hook nicht unterstützt, sagt er das. Der pre-commit-Hook und CI funktionieren mit jedem Agenten.
- **Start von Eds Version von Tag 3:** Der Student setzt zuerst sein `main` auf `week1day3-end`, mit den Befehlen in den Anweisungen. Wer von `week1day3-end` abzweigt, ohne `main` zu verschieben, bekommt beim Merge Konflikte.

## Tag 5: Subagenten und Agent Teams

Der Student fügt Accountable zwei Subagenten hinzu, führt dann eine Änderung durch alle sechs Phasen und deployt die App auf Render. Die Prompts stehen in `course/instructions/week1day5.md`. Jeder Teil hat einen eigenen Branch, und der Student mergt jeden davon in sein eigenes `main`.

**Teil 1, Subagenten,** auf einem Branch namens `subagents`. Der Agent erstellt zwei Projekt-Subagenten und probiert jeden aus:

- **reviewer:** reviewt die Änderungen auf einem Branch anhand von `docs/REVIEW.md`, meldet Befunde nach Schweregrad und ändert nichts. Er läuft auf einem anderen Modell als die Sitzung des Studenten: Sonnet, oder Haiku, wenn die Sitzung bereits Sonnet verwendet.
- **ui-check:** öffnet die laufende App mit dem Playwright-MCP-Server, macht von jeder Seite einen Screenshot und prüft sie gegen den Brand-Skill und die Spezifikation. Er läuft auf Sonnet.

Dann macht der Agent CI schneller: `.github/workflows/ci.yml` führt `npm run check:quick` statt `npm run check` aus, sodass die End-to-End-Tests, die den Großteil der 15 Minuten jedes Laufs beanspruchten, nur noch auf dem Computer des Studenten laufen.

**Teil 2, Anmeldung, Suche und ein Benutzermenü,** auf einem Branch namens `multi-user`. Der Student richtet zuerst Supabase von Hand ein: ein kostenloses Projekt, der Connection String des Session Poolers, die Projekt-URL und der Publishable Key, ein Benutzer und deaktivierte Registrierungen. Er schreibt die drei Zeilen der `.env` selbst und prüft sie mit `uv run course/check_supabase.py`. Dann verbindet er den Agenten mit dem MCP-Server von Supabase, schreibgeschützt und auf sein Projekt beschränkt. Dann die sechs Phasen wie an Tag 4, mit diesen Unterschieden: Design beginnt damit, `docs/spec.md` in eine kurze Zusammenfassung und eine Datei pro Bereich in `docs/specs/` aufzuteilen. Test endet damit, dass der Agent die Live-Datenbank über den MCP-Server prüft. Deploy verwendet den reviewer-Subagenten, dann ein optionales zweites Review durch Codex, mergt in `main`, pusht `main` zum Fork und richtet Render ein, das jedes Mal deployt, wenn CI auf `main` erfolgreich ist.

Ed baut die Änderung als Demo vor der Kamera mit einem Agent-Team. Studierende bauen sie in einer einzigen Sitzung.

**Worauf achten:**

- **Subagenten in anderen Coding-Agenten:** Verwende die eigene Art von Subagent dieses Agenten, im Projekt gespeichert, und sag es, wenn er keine hat.
- **Neue Subagenten brauchen einen Neustart:** Claude Code lädt einen neuen Ordner `.claude/agents/` nur beim Start einer Sitzung, daher beendet der Student nach dem Erstellen der ersten Subagenten Claude Code und startet es erneut, bevor er sie ausprobiert.
- **Das Modell des reviewers:** Wenn die Sitzung des Studenten bereits Sonnet verwendet, nutzt der reviewer Haiku, damit ein anderes Modell die Arbeit prüft.
- **Der reviewer und Hooks:** Claude Code kann das Bash eines Subagenten nicht über seine Tool-Liste auf bestimmte Befehle beschränken, daher fügt der Agent eventuell einen Hook hinzu, der den reviewer nur lesende Befehle ausführen lässt. Der Hook muss ihm aber weiterhin das Suchen erlauben (`grep`, `git show`, `git grep`), sonst übersehen seine Reviews Dinge. Hooks in Agent-Dateien laufen erst, wenn dem Ordner vertraut wurde.
- **Die Screenshots von ui-check:** Sie gehören nach `.playwright-mcp/`, das git ignoriert. Screenshots im Projektstamm würden beim nächsten `git add .` committet.
- **Das Modell von ui-check:** Seine Datei setzt Sonnet. Ohne ein Modell in seiner Datei läuft er auf dem Modell der Sitzung, und jede Seite in beiden Modi zu prüfen, kann mit Opus 10 bis 40 Minuten dauern.
- **Schnellere CI:** Entferne jeden Schritt, den nur die End-to-End-Tests brauchten, etwa die Installation von Playwrights Chromium oder das Hochladen des Playwright-Reports, und aktualisiere die Dokumente, die CI beschreiben (`AGENTS.md`, die Spezifikation, `docs/STATUS.md`). Da CI sie weglässt, ist `npm run check` auf dem Computer des Studenten der einzige Lauf der End-to-End-Tests, daher führt der Student es vor jedem Merge aus, wie es die Anweisungen beim Test tun.
- **`.env`:** Die Hooks hindern den Agenten daran, `.env` zu lesen oder zu bearbeiten, daher schreibt der Student sie. Bitte ihn nie, ihre Werte in den Chat einzufügen.
- **`npm run check` scheitert beim gitleaks-Schritt, sobald `.env` existiert:** gitleaks hält den Publishable Key in `.env` für einen API-Schlüssel. Der Prüfungs-Prompt von Tag 4 verlangt inzwischen, dass die von git ignorierte `.env` erlaubt wird, aber ein Build von vor dieser Änderung erlaubt sie eventuell nicht. Die Lösung steckt in `.gitleaks.toml`: die von git ignorierte `.env` erlauben und sonst nichts. Frag den Studenten, bevor du das änderst, da AGENTS.md sagt, keine Einstellung ohne Nachfrage zu lockern.
- **Die Datenbankverbindung:** Verwende den Connection String des Session Poolers aus dem Connect-Dialog von Supabase, Port 5432. Die direkte Verbindung ist im kostenlosen Plan nur IPv6, und Render kann sie nicht erreichen. Kopiere den Host aus dem Dialog, da der Teil `aws-0` oder `aws-1` variiert.
- **Das Datenbankpasswort:** nur Buchstaben und Zahlen. Es steht in `DATABASE_URL`, wo `@ : / ? # %` die Adresse zerstören, sofern sie nicht prozentkodiert sind. Wenn das Passwort des Studenten eines davon enthält, ist die einfachste Lösung, es in den Datenbankeinstellungen von Supabase zurückzusetzen.
- **`.env` prüfen:** `uv run course/check_supabase.py` prüft die drei Einstellungen, verbindet sich mit der Datenbank, probiert den Publishable Key aus und prüft, dass Registrierungen deaktiviert sind, ohne ein Geheimnis auszugeben. Es erkennt die üblichen Fehler, etwa stehen gelassene Klammern von `[YOUR-PASSWORD]` oder einen Framework-Namen aus dem Connect-Dialog (`VITE_SUPABASE_URL=`), der vor einem Wert eingefügt wurde. Hilf dem Studenten, die aufgelisteten Zeilen zu korrigieren. Er bearbeitet `.env` selbst.
- **Der Supabase-MCP-Server:** schreibgeschützt und auf das Projekt des Studenten beschränkt, über `read_only=true` und `project_ref` in seiner Adresse. Der standardmäßige lokale Scope von Claude Code hält ihn in `~/.claude.json` für diesen Ordner, sodass die Projekt-Ref nicht in git landet. Er braucht einen Neustart, dann `/mcp` und Authenticate. Er liest nur die Datenbank, und Änderungen laufen über die Migrationen der App. Die Datenbank hat keine Tabellen, bis `npm start` die Migrationen ausgeführt hat; deshalb kommt die Prüfung am Ende von Test. Für einen anderen Coding-Agenten zeigt die Anleitung von Supabase, wie man den Server hinzufügt: https://supabase.com/docs/guides/getting-started/mcp
- **Registrierungen:** „Allow new users to sign up“ zu deaktivieren ist wichtig, weil der Publishable Key bewusst öffentlich ist. Mit aktivierten Registrierungen könnte jeder ein Konto in der Live-App des Studenten anlegen.
- **Der kostenlose Plan von Supabase:** zwei aktive kostenlose Projekte pro Person. Ein pausiertes Projekt zählt nicht. Der Plan schlägt eventuell ein zweites Wegwerfprojekt für Prüfungen von Hand vor; das ist optional.
- **Die Data API von Supabase:** Supabase stellt die Tabellen im Schema `public` jedem zur Verfügung, der den Publishable Key hat, sofern Row-Level Security nicht aktiviert ist. Jede Tabelle braucht sie, aktiviert in einer Migration, auch jede Tabelle, die eine spätere Änderung hinzufügt.
- **Die Region:** `render.yaml` legt die Region von Render fest, die sich nicht mehr ändern lässt, sobald der Service existiert. Sie sollte die Render-Region sein, die dem Supabase-Projekt am nächsten liegt (`oregon`, `ohio`, `virginia`, `frankfurt` oder `singapore`); jede Abfrage geht zwischen beiden hin und her.
- **Zwei Arten, es auszuführen:** `npm run dev` läuft auf diesem Computer mit den Beispieldaten und erfundenen Teamkollegen und berührt Supabase nie. `npm start` baut die App und führt sie so aus, wie Render es tut, gegen Supabase, und seine Migrationen ändern die echte Datenbank.
- **Das heutige Datum auf Render:** Render läuft in UTC, daher sollte `render.yaml` `TZ` auf die Zeitzone des Teams setzen, etwa `America/New_York`.
- **Der `.env`-Hook stoppt jeden Shell-Befehl, der `.env` nennt,** sogar eine Hilfemeldung, die es erwähnt. Der Agent kann eine solche Datei stattdessen mit seinen Datei-Tools schreiben.
- **Die Python-Version auf Render:** Das Standard-Python von Render ist neuer als das 3.12, das `pyproject.toml` verlangt, daher sollte `render.yaml` `PYTHON_VERSION` auf ein 3.12-Release setzen.
- **Der kostenlose Plan von Render:** Die App schläft nach 15 Minuten ohne Besuche ein und braucht etwa eine Minute zum Aufwachen. Das erste Deployment startet, wenn der Student auf Deploy Blueprint klickt. Danach deployt jeder Push auf `main`, sobald CI darauf erfolgreich ist, etwa 5 Minuten nach dem Push, jetzt da CI die End-to-End-Tests weglässt.
- **Der Button bei Render:** Nach New, dann Blueprint, klickt der Student auf Connect neben seinem Fork, benennt den Blueprint, wählt `main` und fügt die drei Werte ein. Der letzte Button ist Deploy Blueprint.
- **Render deployt nicht:** Prüfe den Actions-Tab des Forks. Render deployt erst, nachdem der CI-Lauf auf `main` erfolgreich war, und nie, wenn das Repo überhaupt keinen CI-Lauf hat.
- **Ein zweites Review mit Codex:** optional, nach `docs/IMPROVE.md`. Der Student führt `codex` in einem zweiten Terminalfenster im Ordner `accountable` aus und bittet es, seine Befunde nach `docs/INDEPENDENT_REVIEW.md` zu schreiben, ohne etwas anderes zu ändern. Dann behebst du die Important-Befunde in dieser Datei, und der Student committet die Korrekturen zusammen mit dem Review. Codex braucht mehrere Minuten und führt die Tests eventuell selbst aus, daher sollte es nicht laufen, während ein anderer Testlauf läuft (die End-to-End-Tests verwenden feste Ports).
- **Render deployt den falschen Branch:** Eine Zeile `branch:` am Service in `render.yaml` überschreibt den Branch, der beim Einrichten des Blueprints gewählt wurde. Lass sie weg, damit der Service den Branch deployt, den der Student auswählt.
- **Woanders deployen:** Wenn der Student lieber woanders als auf Render deployen möchte, etwa auf Fly.io oder AWS Lambda, richte das stattdessen gemeinsam mit ihm ein. Jeder Host braucht dasselbe: die gebaute App zusammen mit der API ausgeliefert, die Supabase-Einstellungen als Umgebungsvariablen und ein Deployment von `main`, das wartet, bis CI erfolgreich ist.
- **Start von Eds Version von Tag 4:** Der Student setzt zuerst sein `main` auf `week1day4-end`, mit den Befehlen in den Anweisungen.
