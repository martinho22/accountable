# Anweisungen Woche 1, Tag 5

> Deutsche Übersetzung von `course/instructions/week1day5.md`. Befehle und Prompts in Codeblöcken sind im englischen Original belassen, damit du sie unverändert kopieren kannst; unter jedem Prompt steht eine deutsche Übersetzung.

Alle Prompts, um deine Subagenten zu erstellen und die heutige Änderung zu bauen und sie dann auf Render zu deployen.

## Teil 1: Subagenten

### Den Branch starten

Von deinem eigenen `main`:

```
git checkout main
git checkout -b subagents
```

Oder um mit meiner Version von Tag 4 weiterzumachen. Das sichert deine eigene Arbeit auf einem Branch namens `my-day4` und setzt dein `main` auf meinen Branch:

```
git branch my-day4
git checkout --no-track -B main origin/week1day4-end
git checkout -b subagents
```

### Zwei Subagenten erstellen

Der reviewer läuft auf Sonnet, damit ein anderes Modell als das deiner Sitzung die Arbeit prüft. Wenn deine Sitzung bereits Sonnet verwendet, ändere im Prompt „Sonnet“ beim reviewer zu „Haiku“. ui-check läuft ebenfalls auf Sonnet. Mit einem größeren Modell kann die Prüfung jeder Seite bis zu 40 Minuten dauern.

```
Create two project subagents for this coding agent:
- reviewer: reviews the changes on a branch with docs/REVIEW.md and reports its findings by severity. It reads files and runs commands that only read, such as git diff, git log, git show and grep, and it never changes anything. It runs on Sonnet.
- ui-check: checks the running app in the browser with the Playwright MCP server. It opens each page, takes a screenshot, checks it against the brand skill and docs/spec.md, and reports anything off-brand or broken. It saves its screenshots in .playwright-mcp/, which git ignores, and it doesn't change any code. It runs on Sonnet.
Leave the commits to me.
```

> Übersetzung: Erstelle zwei Projekt-Subagenten für diesen Coding-Agenten:
>
> - reviewer: reviewt die Änderungen auf einem Branch anhand von docs/REVIEW.md und meldet seine Befunde nach Schweregrad. Er liest Dateien und führt nur lesende Befehle aus, etwa git diff, git log, git show und grep, und ändert nie etwas. Er läuft auf Sonnet.
> - ui-check: prüft die laufende App im Browser mit dem Playwright-MCP-Server. Er öffnet jede Seite, macht einen Screenshot, prüft ihn gegen den Brand-Skill und docs/spec.md und meldet alles, was nicht zur Marke passt oder kaputt ist. Er speichert seine Screenshots in .playwright-mcp/, das git ignoriert, und ändert keinen Code. Er läuft auf Sonnet.
>
> Überlass die Commits mir.

Dein Coding-Agent lädt neue Subagenten beim Start, also starte ihn neu (in Claude Code `/exit` tippen, dann `claude`). Probiere sie dann aus:

```
Start the app, ask ui-check to look at the dashboard and the pipeline, and ask reviewer to review the commit "Deploy: harness improved". Then stop the app.
```

> Übersetzung: Starte die App, bitte ui-check, sich das Dashboard und die Pipeline anzusehen, und bitte reviewer, den Commit „Deploy: harness improved“ zu reviewen. Stoppe dann die App.

```
git add .
git commit -m "Subagents: reviewer and ui-check"
```

### Schnellere CI

Die End-to-End-Tests beanspruchen den Großteil der 15 Minuten jedes CI-Laufs. Ab heute lässt CI sie weg. Auf deinem Computer laufen sie weiterhin in `npm run check`:

```
Change .github/workflows/ci.yml to run npm run check:quick instead of npm run check, so that CI leaves out the end-to-end tests. Take out any step that only the end-to-end tests need, and update the docs that describe CI. Leave the commits to me.
```

> Übersetzung: Ändere .github/workflows/ci.yml so, dass npm run check:quick statt npm run check ausgeführt wird, damit CI die End-to-End-Tests weglässt. Entferne jeden Schritt, den nur die End-to-End-Tests brauchen, und aktualisiere die Dokumente, die CI beschreiben. Überlass die Commits mir.

```
git add .
git commit -m "CI: leave out the end-to-end tests"
git checkout main
git merge subagents
git branch -d subagents
```

## Teil 2: Anmeldung, Suche und ein Benutzermenü

```
git checkout -b multi-user
```

### Supabase einrichten

Supabase hält die Datenbank und die Anmeldung. Sein kostenloser Plan reicht aus.

1. Registriere dich auf https://supabase.com und erstelle ein neues Projekt. Verwende im Datenbankpasswort nur Buchstaben und Zahlen, da Sonderzeichen wie `@` und `#` den Connection String zerstören. Speichere das Passwort. Wähle die Region, die dir am nächsten liegt. Ich habe East US (North Virginia) gewählt. Lass die **Security options** so, wie sie sind.
2. Klicke oben im Projekt auf **Connect**, wähle **Session pooler** und kopiere den Connection String. Setze dein Datenbankpasswort anstelle von `[YOUR-PASSWORD]` ein, einschließlich der eckigen Klammern.
3. Wähle im selben **Connect**-Dialog unter **App Frameworks** dein Framework, um die **Project URL** und den **publishable key** zu sehen, der mit `sb_publishable_` beginnt, und kopiere beide. Der Schlüssel steht auch unter **Settings**, bei **API Keys**. Kopiere nur die Werte. Die Namen, die der Dialog davorsetzt, etwa `VITE_SUPABASE_URL`, sind nicht die, die `.env` verwendet.
4. Öffne unter **Authentication** den Punkt **Users**, klicke auf **Add user** und dann auf **Create new user**. Gib deine E-Mail-Adresse und ein Passwort ein, lass **Auto confirm user?** angehakt und klicke auf **Create user**.
5. Deaktiviere Registrierungen, damit niemand sonst ein Konto anlegen kann: Öffne unter **Authentication** den Punkt **Sign In / Providers** und deaktiviere **Allow new users to sign up**. Klicke auf **Save changes**.
6. Erstelle im Ordner `accountable` eine Datei namens `.env` mit diesen drei Zeilen und deinen eigenen Werten. Der Hook deines Agenten hindert ihn daran, `.env` anzufassen, daher schreibst du diese Datei selbst. Git ignoriert sie.

```
DATABASE_URL=postgresql://postgres.abcdefghijklmnopqrst:your-database-password@aws-1-us-east-1.pooler.supabase.com:5432/postgres
SUPABASE_URL=https://abcdefghijklmnopqrst.supabase.co
SUPABASE_PUBLISHABLE_KEY=sb_publishable_your-key
```

7. Prüfe deine `.env` mit diesem Skript. Es testet die drei Einstellungen, verbindet sich mit der Datenbank und stellt sicher, dass Registrierungen deaktiviert sind. Es gibt dein Passwort oder deinen Schlüssel nicht aus.

```
uv run course/check_supabase.py
```

Es endet mit „All good. Your .env is ready.“ oder listet auf, was zu korrigieren ist.

### Deinen Agenten mit Supabase verbinden, schreibgeschützt

Der MCP-Server von Supabase lässt deinen Agenten dein Projekt ansehen. Verbinde ihn schreibgeschützt und nur mit diesem einen Projekt, damit dein Agent die Datenbank lesen, aber nicht ändern kann. Änderungen an der Datenbank laufen über die Migrationen der App, die in git sind.

1. Finde die Ref deines Projekts, den Teil von `SUPABASE_URL` vor `.supabase.co`.
2. Führe im Terminal im Ordner `accountable` Folgendes aus, mit deiner eigenen Ref anstelle von `abcdefghijklmnopqrst`. Claude Code speichert den Server für diesen Ordner nur auf deinem Computer, sodass deine Projekt-Ref nicht in git landet.

```
claude mcp add --transport http supabase "https://mcp.supabase.com/mcp?project_ref=abcdefghijklmnopqrst&read_only=true"
```

3. Starte Claude Code neu (`/exit`, dann `claude`). Tippe `/mcp`, wähle **supabase**, dann **Authenticate**, und melde dich im Browser bei Supabase an.

Bei einem anderen Coding-Agenten verwende dieselbe Adresse. Die Anleitung von Supabase zeigt, wie man sie bei jedem hinzufügt: https://supabase.com/docs/guides/getting-started/mcp

### Plan

Starte eine frische Sitzung (`/clear` in Claude Code), dann:

````
Create docs/changes/multi-user/intent.md with the text below. Then read it with docs/spec.md and ask me about anything unclear, at most three questions. Update the intent with my answers.

# Intent: sign-in, search and a user menu

## Problem

Accountable runs on one computer for one person. A team can't share it, nobody signs in, and there's no quick way to find a record.

## Proposed outcome

A small team shares one Accountable on the web. Everyone signs in and works on the same organizations, contacts and deals, and each record shows who added it. A search box in the top bar finds any organization, contact or deal. A menu under your initials holds the theme, light, dark or system, and signing out.

## Constraints

- The data lives in Postgres on Supabase, still through SQLAlchemy Core. The tests keep their own SQLite databases.
- Sign-in uses Supabase Auth with an email and password. The browser holds only the publishable key. The backend checks the token on every request and takes the user from it, never from the request.
- There's no sign-up page. People are added in Supabase's dashboard.
- The settings live in .env as DATABASE_URL, SUPABASE_URL and SUPABASE_PUBLISHABLE_KEY.
- Each organization, contact, deal and activity records who added it and who last changed it.
- The end-to-end tests and ui-check sign in without anyone's real password and never touch Supabase. CI needs no secrets.
- Search ignores case and works the same on SQLite and Postgres.
- The theme moves from the dark mode button into the menu. System follows the device's setting.
- Accountable now needs an internet connection, for Supabase. The tests still run without one.
- The app deploys to Render's free plan as one web service: FastAPI serves the built frontend and the API, migrations run when it starts, and it answers at its onrender.com address. A render.yaml describes it, with the Supabase settings entered in Render, not written in the file.
- Every unit test, old and new, runs in under a second on this computer, because CI runs on a much slower machine.
- No new dependencies unless the plan makes the case for one.

## Not in this change

- Roles and permissions: everyone can do everything.
- Moving the data in the local SQLite file to Supabase. Supabase starts with the sample data.
- Signing in with Google, magic links or a password reset.

## Success criteria

1. npm run check passes and never touches Supabase, with or without the settings in .env.
2. Signed out, every page shows the sign-in screen and every API route refuses. Signed in, everything works as before.
3. Every record and activity shows who added it.
4. Search finds an organization, a contact and a deal by part of a name, in any case.
5. The menu's theme choice is remembered, and System follows the device's setting.
6. The built app runs on this computer the way Render runs it, signed in against Supabase.
````

> Übersetzung: Erstelle docs/changes/multi-user/intent.md mit dem folgenden Text. Lies ihn dann zusammen mit docs/spec.md und frag mich zu allem Unklaren, höchstens drei Fragen. Aktualisiere den Intent mit meinen Antworten.
>
> **Intent: Anmeldung, Suche und ein Benutzermenü**
>
> **Problem:** Accountable läuft auf einem Computer für eine Person. Ein Team kann es nicht gemeinsam nutzen, niemand meldet sich an, und es gibt keinen schnellen Weg, einen Datensatz zu finden.
>
> **Angestrebtes Ergebnis:** Ein kleines Team teilt sich ein Accountable im Web. Jeder meldet sich an und arbeitet an denselben Organisationen, Kontakten und Deals, und jeder Datensatz zeigt, wer ihn hinzugefügt hat. Ein Suchfeld in der oberen Leiste findet jede Organisation, jeden Kontakt und jeden Deal. Ein Menü unter deinen Initialen enthält das Theme (hell, dunkel oder System) und das Abmelden.
>
> **Einschränkungen:**
>
> - Die Daten liegen in Postgres auf Supabase, weiterhin über SQLAlchemy Core. Die Tests behalten ihre eigenen SQLite-Datenbanken.
> - Die Anmeldung verwendet Supabase Auth mit E-Mail und Passwort. Der Browser hält nur den Publishable Key. Das Backend prüft bei jeder Anfrage das Token und entnimmt den Benutzer daraus, nie aus der Anfrage.
> - Es gibt keine Registrierungsseite. Personen werden im Dashboard von Supabase hinzugefügt.
> - Die Einstellungen liegen in .env als DATABASE_URL, SUPABASE_URL und SUPABASE_PUBLISHABLE_KEY.
> - Jede Organisation, jeder Kontakt, Deal und jede Aktivität hält fest, wer sie hinzugefügt und wer sie zuletzt geändert hat.
> - Die End-to-End-Tests und ui-check melden sich ohne das echte Passwort von irgendjemandem an und berühren Supabase nie. CI braucht keine Secrets.
> - Die Suche ignoriert Groß-/Kleinschreibung und funktioniert auf SQLite und Postgres gleich.
> - Das Theme wandert vom Dark-Mode-Button ins Menü. System folgt der Einstellung des Geräts.
> - Accountable braucht jetzt eine Internetverbindung, für Supabase. Die Tests laufen weiterhin ohne.
> - Die App wird als ein Webservice auf den kostenlosen Plan von Render deployt: FastAPI liefert das gebaute Frontend und die API aus, Migrationen laufen beim Start, und sie antwortet unter ihrer onrender.com-Adresse. Eine render.yaml beschreibt sie, wobei die Supabase-Einstellungen in Render eingegeben und nicht in die Datei geschrieben werden.
> - Jeder Unit-Test, alt und neu, läuft auf diesem Computer in unter einer Sekunde, weil CI auf einem viel langsameren Rechner läuft.
> - Keine neuen Abhängigkeiten, es sei denn, der Plan begründet eine.
>
> **Nicht Teil dieser Änderung:**
>
> - Rollen und Berechtigungen: Jeder darf alles.
> - Die Daten aus der lokalen SQLite-Datei nach Supabase zu übertragen. Supabase startet mit den Beispieldaten.
> - Anmeldung mit Google, Magic Links oder Zurücksetzen des Passworts.
>
> **Erfolgskriterien:**
>
> 1. npm run check läuft durch und berührt Supabase nie, mit oder ohne die Einstellungen in .env.
> 2. Abgemeldet zeigt jede Seite den Anmeldebildschirm, und jede API-Route verweigert. Angemeldet funktioniert alles wie bisher.
> 3. Jeder Datensatz und jede Aktivität zeigt, wer sie hinzugefügt hat.
> 4. Die Suche findet eine Organisation, einen Kontakt und einen Deal anhand eines Namensteils, unabhängig von Groß-/Kleinschreibung.
> 5. Die Theme-Wahl im Menü wird gemerkt, und System folgt der Einstellung des Geräts.
> 6. Die gebaute App läuft auf diesem Computer so, wie Render sie ausführt, angemeldet gegen Supabase.

```
git add .
git commit -m "Plan: intent.md agreed"
```

### Design

Die Spezifikation ist auf über 800 Zeilen angewachsen, daher teile sie zuerst nach Produktbereichen auf. Dein Agent liest dann nur die Teile, die jede Änderung braucht.

```
Split docs/spec.md by product area. Keep docs/spec.md at the same path as a short summary of the whole product with an index, and move the detail into one file per area in docs/specs/, such as docs/specs/deals.md. Don't change what the spec says, only where it lives. Update AGENTS.md: read docs/spec.md first, then only the area files the current change touches, and keep the files that a change affects up to date in the same change. Update docs/REVIEW.md so its spec checks cover the area files. Don't change any code.
```

> Übersetzung: Teile docs/spec.md nach Produktbereichen auf. Behalte docs/spec.md am selben Pfad als kurze Zusammenfassung des ganzen Produkts mit einem Index und verschiebe die Details in je eine Datei pro Bereich in docs/specs/, etwa docs/specs/deals.md. Ändere nicht, was die Spezifikation sagt, nur wo es steht. Aktualisiere AGENTS.md: zuerst docs/spec.md lesen, dann nur die Bereichsdateien, die die aktuelle Änderung berührt, und die Dateien, die eine Änderung betrifft, in derselben Änderung aktuell halten. Aktualisiere docs/REVIEW.md, damit seine Spezifikationsprüfungen die Bereichsdateien abdecken. Ändere keinen Code.

```
git add .
git commit -m "Design: split the spec"
```

Jetzt das Design für die Änderung:

```
Read docs/changes/multi-user/intent.md and update docs/spec.md and the area files in docs/specs/ so they describe the product with this change, as it will be once it's merged. Add an area file if the change needs one. Use the brand skill. List any concerns at the top of your reply.
```

> Übersetzung: Lies docs/changes/multi-user/intent.md und aktualisiere docs/spec.md und die Bereichsdateien in docs/specs/ so, dass sie das Produkt mit dieser Änderung beschreiben, wie es sein wird, sobald sie gemergt ist. Füge eine Bereichsdatei hinzu, falls die Änderung eine braucht. Verwende den Brand-Skill. Liste etwaige Bedenken oben in deiner Antwort auf.

Kläre die Bedenken und lies dann die Änderungen in der Ansicht Source Control von VS Code. Dieser Diff ist dein Design.

```
git add .
git commit -m "Design: the spec"
```

### Build

```
Read docs/changes/multi-user/intent.md and docs/spec.md and write docs/changes/multi-user/plan.md with four sections: Files that change, Order of work, Risks and Proof. Order the work in phases: sign-in and the database first, then search, then the user menu. In Files that change, group the files by part, so that each part could be built by a different agent without two of them editing the same file. Proof lists the unit and end-to-end tests. Don't write any code yet.
```

> Übersetzung: Lies docs/changes/multi-user/intent.md und docs/spec.md und schreibe docs/changes/multi-user/plan.md mit vier Abschnitten: Files that change, Order of work, Risks und Proof. Ordne die Arbeit in Phasen: zuerst Anmeldung und Datenbank, dann Suche, dann das Benutzermenü. Gruppiere in Files that change die Dateien nach Teilen, sodass jeder Teil von einem anderen Agenten gebaut werden könnte, ohne dass zwei von ihnen dieselbe Datei bearbeiten. Proof listet die Unit- und End-to-End-Tests auf. Schreibe noch keinen Code.

```
git add .
git commit -m "Build: plan.md"
```

Starte eine frische Sitzung (`/clear` in Claude Code), dann:

```
Implement docs/changes/multi-user/plan.md, following its order of work. Write the tests in its Proof section and run them as you go. Leave the commits to me.
```

> Übersetzung: Setze docs/changes/multi-user/plan.md um und folge dabei seiner Reihenfolge der Arbeit. Schreibe die Tests aus seinem Abschnitt Proof und führe sie unterwegs aus. Überlass die Commits mir.

```
git add .
git commit -m "Build: sign-in, search and the user menu"
```

### Test

```
Run npm run check and fix failures until it passes. Then use the ui-check subagent to check every page signed in, and show me its report and the screenshots.
```

> Übersetzung: Führe npm run check aus und behebe Fehler, bis es durchläuft. Verwende dann den ui-check-Subagenten, um jede Seite im angemeldeten Zustand zu prüfen, und zeig mir seinen Bericht und die Screenshots.

Wenn ui-check Probleme gefunden hat, die diese Änderung verursacht hat, lass deinen Agenten sie beheben:

```
Fix the problems ui-check found that this change caused, then run npm run check.
```

> Übersetzung: Behebe die von ui-check gefundenen Probleme, die diese Änderung verursacht hat, und führe dann npm run check aus.

Führe `npm run check` selbst aus. Probiere die App dann auf zwei Arten aus:

- `npm run dev` führt sie auf diesem Computer mit den Beispieldaten aus, und du meldest dich als einer der erfundenen Teamkollegen an.
- `npm start` führt sie so aus, wie es Render tun wird, gegen dein Supabase-Projekt. Melde dich als der Benutzer an, den du hinzugefügt hast, und geh die Erfolgskriterien im Intent durch. Drücke Strg+C, um sie zu stoppen.

Sobald `npm start` gelaufen ist, sind deine Tabellen in Supabase. Lass deinen Agenten sie prüfen:

```
Use the Supabase MCP server to check the live database: list its tables, confirm that row-level security is on for every table, and run Supabase's security advisors. Report only.
```

> Übersetzung: Verwende den Supabase-MCP-Server, um die Live-Datenbank zu prüfen: Liste ihre Tabellen auf, bestätige, dass Row-Level Security für jede Tabelle aktiviert ist, und führe die Security Advisors von Supabase aus. Nur berichten.

```
git add .
git commit -m "Test: checks and ui-check"
```

Wenn git sagt, dass es nichts zu committen gibt, mach einfach weiter.

### Deploy

Starte eine frische Sitzung, dann:

```
Use the reviewer subagent to review this branch against main. Report only, skip style.
```

> Übersetzung: Verwende den reviewer-Subagenten, um diesen Branch im Vergleich zu main zu reviewen. Nur berichten, Stil auslassen.

Lass dann deinen Agenten in derselben Sitzung die Important-Befunde beheben:

```
Fix the Important findings from the review. Run npm run check when you're done. Leave the commits to me.
```

> Übersetzung: Behebe die Important-Befunde aus dem Review. Führe npm run check aus, wenn du fertig bist. Überlass die Commits mir.

Öffne dann `render.yaml` und prüfe, ob seine `region` die Render-Region ist, die deinem Supabase-Projekt am nächsten liegt: `oregon`, `ohio`, `virginia`, `frankfurt` oder `singapore`. Render kann sie später nicht mehr ändern.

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
```

Wenn du auch Codex hast, kann ein zweites Review durch das Modell einer anderen Firma finden, was das erste übersehen hat. Öffne ein zweites Terminalfenster im Ordner `accountable` und führe `codex` aus. Gib ihm dann diesen Prompt, zu einem Zeitpunkt, an dem nichts anderes die Tests ausführt. Es dauert mehrere Minuten:

```
Review this branch against main with docs/REVIEW.md. Write your findings to docs/INDEPENDENT_REVIEW.md and don't change anything else. Skip style.
```

> Übersetzung: Reviewe diesen Branch im Vergleich zu main anhand von docs/REVIEW.md. Schreibe deine Befunde nach docs/INDEPENDENT_REVIEW.md und ändere sonst nichts. Stil auslassen.

Dann, zurück in der Sitzung deines Coding-Agenten:

```
Fix the Important findings in docs/INDEPENDENT_REVIEW.md. Run npm run check when you're done. Leave the commits to me.
```

> Übersetzung: Behebe die Important-Befunde in docs/INDEPENDENT_REVIEW.md. Führe npm run check aus, wenn du fertig bist. Überlass die Commits mir.

```
git add .
git commit -m "Deploy: independent review"
```

Pushe dann den Branch zu deinem Fork:

```
git push fork multi-user
```

Warte auf den Tab **Actions**. Wenn der Lauf fehlschlägt, öffne ihn und kopiere den Fehler:

```
The CI run failed with this error: [paste the error]. Find the root cause, fix it and run npm run check. Leave the commits to me.
```

> Übersetzung: Der CI-Lauf ist mit diesem Fehler gescheitert: [Fehler einfügen]. Finde die eigentliche Ursache, behebe sie und führe npm run check aus. Überlass die Commits mir.

```
git add .
git commit -m "Deploy: CI fix"
git push fork multi-user
```

Wenn der Lauf erfolgreich ist, merge in `main` und pushe es zu deinem Fork. Render deployt das `main` deines Forks, und CI läuft vorher darauf:

```
git checkout main
git merge multi-user
git branch -d multi-user
git push fork main
```

### Render einrichten

1. Registriere dich auf https://render.com mit deinem GitHub-Konto. Der kostenlose Plan reicht aus.
2. Klicke auf **New**, dann auf **Blueprint**, und verbinde GitHub. Wenn GitHub fragt, welche Repositories Render sehen darf, wähle **Only select repositories** und deinen Fork von `accountable`.
3. Klicke auf **Connect** neben deinem Fork, gib dem Blueprint einen Namen und wähle den Branch `main`. Render liest `render.yaml` und fragt nach den drei Supabase-Werten: Füge dieselben ein wie in deiner `.env`.
4. Klicke auf **Deploy Blueprint**. Render baut die App und deployt sie. Von nun an deployt jeder Push auf das `main` deines Forks, sobald CI erfolgreich ist.

### Live auf Render

Öffne die Adresse, die Render anzeigt und die auf `onrender.com` endet, und melde dich als dein Supabase-Benutzer an. Im kostenlosen Plan schläft die App nach 15 Minuten ohne Besuche ein, und beim nächsten Besuch dauert es etwa eine Minute, bis sie aufwacht.

### Maintain

Benutze die Live-App eine Weile. Dann:

```
Here's what I noticed using the app: [your notes]. Add these to docs/STATUS.md under Ideas for later, one line each.
```

> Übersetzung: Das ist mir bei der Nutzung der App aufgefallen: [deine Notizen]. Füge diese in docs/STATUS.md unter Ideas for later hinzu, jeweils eine Zeile.

```
git add .
git commit -m "Maintain: ideas for later"
```
