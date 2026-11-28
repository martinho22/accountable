# Anweisungen Woche 2, Tag 2

> Deutsche Übersetzung von `course/instructions/week2day2.md`. Befehle und Prompts in Codeblöcken sind im englischen Original belassen, damit du sie unverändert kopieren kannst; unter jedem Prompt steht eine deutsche Übersetzung.

Heute baut ein Team zwei Features gleichzeitig. Die Teamleitung bereitet zuerst `main` vor, dann baut jeder von zwei Entwicklern ein Feature mit seinem eigenen Coding-Agenten in seinem eigenen Worktree, und die Person, die mergt, führt beides zusammen. Ich empfehle, statt genau dieselben Coding-Agent-Läufe wie ich auszuführen, einfach anhand meiner Checkpoints mitzumachen. Am Ende habe ich jeden Zwischenschritt aufgeführt, falls du es lieber selbst bauen möchtest.

## Mitmachen anhand meiner Checkpoints

Meine Checkpoints sind Branches, wie meine Versionen der Tage aus Woche 1. Im Ordner `accountable`:

### Die zwei Intents

```
git checkout week2day2-intents
```

Lies die zwei Intents, die die Entwickler mit ihren Agenten abgestimmt haben: `docs/changes/products/intent.md` und `docs/changes/company-settings/intent.md`. Um zu sehen, was die Teamleitung vorbereitet hat, bevor sie angefangen haben, liste die Prepare-main-Commits der Teamleitung auf:

```
git log --oneline --grep "^Prepare:"
```

`git show --stat` gefolgt von der ID eines Commits zeigt die Dateien, die er geändert hat.

### Die Ergebnisse

```
git checkout week2day2-end
npm run seed
npm run dev
```

`npm run seed` installiert alles Neue, was die App braucht, bringt deine lokale Datenbank auf den neuesten Stand und spielt die Beispieldaten wieder ein, mit den heutigen Beispielprodukten und der Beispielfirma. Es fragt vorher nach, weil es ersetzt, was in deiner lokalen Kopie ist: Tippe `yes`.

Öffne die App und sieh dir Products in der oberen Leiste und Company settings im Menü unter deinen Initialen an. Sieh dir dann an, wie jedes Feature entstanden ist, in `docs/changes/products/` und `docs/changes/company-settings/`: der Intent, der Plan und das unabhängige Review. `docs/STATUS.md` erzählt die Geschichte jeder Phase. Stoppe die App mit Strg+C, wenn du fertig bist.

## Optionales Extra: AWS AI-DLC

In der optionalen letzten Lektion des Tages verwende ich Claude Code und AWS' AI-DLC v2, um Accountable Status zu bauen, eine Statusseite für Accountable. Es hat ein eigenes Repo: [ed-donner/accountable-status](https://github.com/ed-donner/accountable-status). Jeder Schritt und Prompt steht in dessen [course/instructions.md](https://github.com/ed-donner/accountable-status/blob/main/course/instructions.md).

## Falls du es lieber selbst bauen möchtest

Das sind die Schritte und Prompts hinter meinen Checkpoints. Sie brauchen mehrere Stunden Agentenzeit: Mein Durchlauf dieser zwei Features hat etwa sieben gedauert.

### Von main starten

Baue auf deinem eigenen `main` von Tag 5 auf oder auf meiner Version von Tag 5. Um meine zu verwenden – das sichert deine eigene Arbeit auf einem Branch namens `my-day5` und setzt dein `main` auf meinen Branch:

```
git checkout main
git branch my-day5
git checkout --no-track -B main origin/week1day5-end
```

### main für zwei Entwickler vorbereiten

Zwei Änderungen, die jedes Feature ab heute braucht, zuerst gemacht, auf einem eigenen Branch, damit die zwei Entwickler sie nicht jeder auf seine eigene Weise machen:

```
git checkout -b prepare
```

Starte eine frische Sitzung (`/clear` in Claude Code), dann:

```
The features from today on add business areas beside the CRM, such as products, settings and invoices. Each needs code that lives in crm/ today, such as who added and last changed a record, the checks on what's sent, and showing a save's errors beside its fields. Move the code that any area would need out of crm/ to the top level of the backend and the frontend, so that a new area never imports crm/. Don't change what the app does. Update the spec and the layout tests to match, and run npm run check. Leave the commits to me.
```

> Übersetzung: Die Features ab heute fügen neben dem CRM Geschäftsbereiche hinzu, etwa Produkte, Einstellungen und Rechnungen. Jeder braucht Code, der heute in crm/ liegt, etwa wer einen Datensatz hinzugefügt und zuletzt geändert hat, die Prüfungen dessen, was gesendet wird, und das Anzeigen von Speicherfehlern neben ihren Feldern. Verschiebe den Code, den jeder Bereich brauchen würde, aus crm/ auf die oberste Ebene von Backend und Frontend, sodass ein neuer Bereich nie crm/ importiert. Ändere nicht, was die App tut. Passe die Spezifikation und die Layout-Tests an und führe npm run check aus. Überlass die Commits mir.

```
git add .
git commit -m "Prepare: shared code out of crm"
```

Starte eine frische Sitzung, dann:

```
Each agent runs npm run check when it finishes a piece of work, and the end-to-end tests use the same ports in every worktree, so two worktrees running it at the same time fail each other. Change the test setup so that each worktree's tests use ports no other worktree is using, with nothing to set by hand, and two worktrees on this computer can run npm run check at the same time and both pass. They share its cores and memory, so keep the speed tests reliable when that happens. Prove it by running npm run check in two worktrees at once. Leave the commits to me.
```

> Übersetzung: Jeder Agent führt npm run check aus, wenn er ein Arbeitspaket abschließt, und die End-to-End-Tests verwenden in jedem Worktree dieselben Ports, sodass zwei Worktrees, die es gleichzeitig ausführen, sich gegenseitig scheitern lassen. Ändere das Test-Setup so, dass die Tests jedes Worktrees Ports verwenden, die kein anderer Worktree verwendet, ohne dass etwas von Hand eingestellt werden muss, und zwei Worktrees auf diesem Computer gleichzeitig npm run check ausführen können und beide durchlaufen. Sie teilen sich dessen Kerne und Arbeitsspeicher, also halte die Geschwindigkeitstests auch dann zuverlässig. Beweise es, indem du npm run check in zwei Worktrees gleichzeitig ausführst. Überlass die Commits mir.

```
git add .
git commit -m "Prepare: tests that run side by side"
git checkout main
git merge prepare
git branch -d prepare
```

### Zwei Entwickler, zwei Worktrees

Heute spielst du zwei Entwickler, die jeweils ein Feature in ihrem eigenen Ordner mit ihrem eigenen Coding-Agenten bauen, und dann die Person, die beides mergt.

Aus dem Ordner `accountable`, auf `main`:

```
git worktree add ../accountable-products -b products
git worktree add ../accountable-company-settings -b company-settings
```

Öffne jeden neuen Ordner in einem eigenen VS-Code-Fenster (File > New Window, dann File > Open Folder). Ein neuer Worktree hat jede Datei, die git trackt, aber nichts, was git ignoriert, also installiere im Terminal jedes Fensters, was die App braucht:

```
npm install
uv sync
```

Deine `.env` bleibt in `accountable`. Die Worktrees brauchen sie nicht, weil `npm run dev` und die Tests die lokale Kopie verwenden.

Starte Claude Code in jedem Fenster (`claude`). Claude Code behandelt einen Worktree als Teil desselben Projekts und behält daher deine Entscheidungen aus Woche 1: Es fragt nicht erneut, ob du dem Ordner vertraust, und der Playwright-MCP-Server und das frontend-design-Plugin sind bereits aktiv.

**Beide Agenten können die Tests gleichzeitig ausführen,** nach der obigen Änderung. `npm run dev` verwendet weiterhin feste Ports, daher bricht es in einem zweiten Ordner mit „Port 5173 is in use“ ab; `ACCOUNTABLE_WEB_PORT` und `ACCOUNTABLE_API_PORT` verschieben es.

### Produkte

Im Fenster `accountable-products`.

#### Plan

````
Create docs/changes/products/intent.md with the text below. Then read it with docs/spec.md and ask me about anything unclear, at most three questions. Update the intent with my answers.

# Intent: products

## Problem

Accountable knows our deals but not what we sell. Prices live in people's heads and old emails, so the same thing gets quoted at different prices.

## Proposed outcome

A Products section lists what the business sells. Each product has a name, a description, a unit price and whether it's active. Anyone on the team can add, edit, search for and archive products. This is the price list that quotes and invoices will use later.

## Constraints

- Prices are in US dollars and cents, such as $49.50, and are stored as whole cents, never as decimals.
- A product's name is required and unique, ignoring case.
- Products are archived rather than deleted. Archived products are hidden unless you choose to see them, and archiving can be undone.
- Each product records who added it and who last changed it, like every other record.
- The sample data includes about a dozen products with realistic prices that fit the sample deals, such as licenses, support plans and training days, with one or two archived, so the section looks full from the first visit.
- The search box in the top bar finds products too.
- Every unit test, old and new, runs in under a second on this computer, because CI runs on a much slower machine.
- No new dependencies unless the plan makes the case for one.

## Not in this change

- Using products on deals, quotes or invoices.
- Stock levels, categories, units of measure or variants.
- Price lists per customer, or discounts.

## Success criteria

1. npm run check passes.
2. A product can be added, edited, found with the search box, archived and restored.
3. Prices show in dollars and cents everywhere they appear.
4. Two products can't share a name, whatever the case, through the page or the API.
5. The sample data has products, and npm run empty clears them.
````

> Übersetzung: Erstelle docs/changes/products/intent.md mit dem folgenden Text. Lies ihn dann zusammen mit docs/spec.md und frag mich zu allem Unklaren, höchstens drei Fragen. Aktualisiere den Intent mit meinen Antworten.
>
> **Intent: Produkte**
>
> **Problem:** Accountable kennt unsere Deals, aber nicht, was wir verkaufen. Preise stecken in den Köpfen der Leute und in alten E-Mails, sodass dasselbe zu unterschiedlichen Preisen angeboten wird.
>
> **Angestrebtes Ergebnis:** Ein Bereich Products listet auf, was das Unternehmen verkauft. Jedes Produkt hat einen Namen, eine Beschreibung, einen Stückpreis und die Angabe, ob es aktiv ist. Jeder im Team kann Produkte hinzufügen, bearbeiten, suchen und archivieren. Das ist die Preisliste, die Angebote und Rechnungen später verwenden werden.
>
> **Einschränkungen:**
>
> - Preise sind in US-Dollar und Cent, etwa 49,50 $, und werden als ganze Cent gespeichert, nie als Dezimalzahlen.
> - Der Name eines Produkts ist Pflicht und eindeutig, ohne Berücksichtigung von Groß-/Kleinschreibung.
> - Produkte werden archiviert statt gelöscht. Archivierte Produkte sind ausgeblendet, sofern man sie nicht anzeigen lässt, und das Archivieren lässt sich rückgängig machen.
> - Jedes Produkt hält fest, wer es hinzugefügt und wer es zuletzt geändert hat, wie jeder andere Datensatz.
> - Die Beispieldaten enthalten etwa ein Dutzend Produkte mit realistischen Preisen, die zu den Beispiel-Deals passen, etwa Lizenzen, Supportpläne und Schulungstage, davon ein oder zwei archiviert, damit der Bereich vom ersten Besuch an gefüllt aussieht.
> - Das Suchfeld in der oberen Leiste findet auch Produkte.
> - Jeder Unit-Test, alt und neu, läuft auf diesem Computer in unter einer Sekunde, weil CI auf einem viel langsameren Rechner läuft.
> - Keine neuen Abhängigkeiten, es sei denn, der Plan begründet eine.
>
> **Nicht Teil dieser Änderung:**
>
> - Produkte in Deals, Angeboten oder Rechnungen verwenden.
> - Lagerbestände, Kategorien, Maßeinheiten oder Varianten.
> - Preislisten pro Kunde oder Rabatte.
>
> **Erfolgskriterien:**
>
> 1. npm run check läuft durch.
> 2. Ein Produkt kann hinzugefügt, bearbeitet, mit dem Suchfeld gefunden, archiviert und wiederhergestellt werden.
> 3. Preise werden überall, wo sie erscheinen, in Dollar und Cent angezeigt.
> 4. Zwei Produkte können sich keinen Namen teilen, unabhängig von der Schreibweise, weder über die Seite noch über die API.
> 5. Die Beispieldaten enthalten Produkte, und npm run empty löscht sie.

```
git add .
git commit -m "Plan: intent.md agreed"
```

#### Design

```
Read the intent for this branch, in docs/changes/, and update docs/spec.md and the area files in docs/specs/ so they describe the product with this change, as it will be once it's merged. Add an area file if the change needs one. Use the brand skill. List any concerns at the top of your reply.
```

> Übersetzung: Lies den Intent für diesen Branch in docs/changes/ und aktualisiere docs/spec.md und die Bereichsdateien in docs/specs/ so, dass sie das Produkt mit dieser Änderung beschreiben, wie es sein wird, sobald sie gemergt ist. Füge eine Bereichsdatei hinzu, falls die Änderung eine braucht. Verwende den Brand-Skill. Liste etwaige Bedenken oben in deiner Antwort auf.

Kläre die Bedenken und lies dann die Änderungen in der Ansicht Source Control von VS Code. Dieser Diff ist dein Design.

```
git add .
git commit -m "Design: the spec"
```

#### Build

```
Read the intent for this branch, in docs/changes/, with docs/spec.md, and write plan.md beside the intent with four sections: Files that change, Order of work, Risks and Proof. Proof lists the unit and end-to-end tests. The plan ends with the build, since ui-check, the review and docs/IMPROVE.md come later. Don't write any code yet.
```

> Übersetzung: Lies den Intent für diesen Branch in docs/changes/ zusammen mit docs/spec.md und schreibe plan.md neben den Intent mit vier Abschnitten: Files that change, Order of work, Risks und Proof. Proof listet die Unit- und End-to-End-Tests auf. Der Plan endet mit dem Build, da ui-check, das Review und docs/IMPROVE.md später kommen. Schreibe noch keinen Code.

```
git add .
git commit -m "Build: plan.md"
```

Starte eine frische Sitzung (`/clear` in Claude Code), dann:

```
Implement the plan.md for this branch, in docs/changes/, following its order of work. Write the tests in its Proof section and run them as you go. Leave the commits to me.
```

> Übersetzung: Setze die plan.md für diesen Branch in docs/changes/ um und folge dabei ihrer Reihenfolge der Arbeit. Schreibe die Tests aus ihrem Abschnitt Proof und führe sie unterwegs aus. Überlass die Commits mir.

```
git add .
git commit -m "Build: products"
```

#### Test

```
Run npm run check and fix failures until it passes. Then use the ui-check subagent to check the pages this change adds or changes, signed in, and show me its report and the screenshots.
```

> Übersetzung: Führe npm run check aus und behebe Fehler, bis es durchläuft. Verwende dann den ui-check-Subagenten, um die Seiten, die diese Änderung hinzufügt oder ändert, im angemeldeten Zustand zu prüfen, und zeig mir seinen Bericht und die Screenshots.

Wenn ui-check Probleme gefunden hat, die diese Änderung verursacht hat, lass deinen Agenten sie beheben:

```
Fix the problems ui-check found that this change caused, then run npm run check.
```

> Übersetzung: Behebe die von ui-check gefundenen Probleme, die diese Änderung verursacht hat, und führe dann npm run check aus.

Führe `npm run check` selbst aus, dann `npm run dev`, und geh die Erfolgskriterien im Intent durch. Drücke Strg+C, um es zu stoppen.

```
git add .
git commit -m "Test: checks and ui-check"
```

Wenn git sagt, dass es nichts zu committen gibt, mach einfach weiter.

#### Deploy

Starte eine frische Sitzung, dann:

```
Use the reviewer subagent to review this branch against main. Report only, skip style.
```

> Übersetzung: Verwende den reviewer-Subagenten, um diesen Branch im Vergleich zu main zu reviewen. Nur berichten, Stil auslassen.

Dann, in derselben Sitzung:

```
Fix the Important findings from the review. Run npm run check when you're done. Leave the commits to me.
```

> Übersetzung: Behebe die Important-Befunde aus dem Review. Führe npm run check aus, wenn du fertig bist. Überlass die Commits mir.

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

Wenn du auch Codex hast, öffne ein zweites Terminal im selben Ordner, führe `codex` aus und gib ihm diesen Prompt, zu einem Zeitpunkt, an dem nichts anderes die Tests ausführt:

```
Review this branch against main with docs/REVIEW.md. Write your findings to independent-review.md in this branch's folder in docs/changes/, and don't change anything else. Skip style.
```

> Übersetzung: Reviewe diesen Branch im Vergleich zu main anhand von docs/REVIEW.md. Schreibe deine Befunde nach independent-review.md im Ordner dieses Branches in docs/changes/ und ändere sonst nichts. Stil auslassen.

Dann, zurück in der Sitzung deines Coding-Agenten:

```
Fix the Important findings in this branch's independent-review.md, in docs/changes/. Run npm run check when you're done. Leave the commits to me.
```

> Übersetzung: Behebe die Important-Befunde in der independent-review.md dieses Branches in docs/changes/. Führe npm run check aus, wenn du fertig bist. Überlass die Commits mir.

```
git add .
git commit -m "Deploy: independent review"
```

### Firmeneinstellungen

Im Fenster `accountable-company-settings`, gleichzeitig mit products.

#### Plan

````
Create docs/changes/company-settings/intent.md with the text below. Then read it with docs/spec.md and ask me about anything unclear, at most three questions. Update the intent with my answers.

# Intent: company settings

## Problem

Quotes and invoices will need the business's own details: its name and address, its sales tax, how long customers have to pay and how documents are numbered. Accountable has nowhere to keep them.

## Proposed outcome

A Settings page, opened from the menu under your initials, holds the company's details for its documents: the company name, address, email and phone, a tax label and rate, the payment terms in days, and the prefixes for quote and invoice numbers. Anyone on the team can change them, and the page shows who changed them last and when.

## Constraints

- There's one set of settings for the whole team, kept in the database, not in .env.
- The tax rate is a percentage with up to three decimal places, such as 8.875%, and can be zero. The tax label is free text, such as Sales tax or VAT.
- Payment terms are a whole number of days from 0 to 365.
- Number prefixes are short, such as QT- and INV-, and use only letters, digits and hyphens.
- The company name is required. The other details can be blank.
- A new database starts with settings filled in for a made-up company that fits the sample deals.
- The backend checks every value, as well as the page.
- Every unit test, old and new, runs in under a second on this computer, because CI runs on a much slower machine.
- No new dependencies unless the plan makes the case for one.

## Not in this change

- Using the settings on documents. Quotes and invoices come later.
- Currencies other than US dollars, or more than one tax rate.
- A logo.
- Personal preferences. The theme stays where it is.

## Success criteria

1. npm run check passes.
2. The settings can be changed and saved, and everyone who signs in sees the same ones.
3. Values out of range, such as a tax rate of 150% or payment terms of 400 days, are refused with a clear message, through the page or the API.
4. The page shows who last changed the settings and when.
````

> Übersetzung: Erstelle docs/changes/company-settings/intent.md mit dem folgenden Text. Lies ihn dann zusammen mit docs/spec.md und frag mich zu allem Unklaren, höchstens drei Fragen. Aktualisiere den Intent mit meinen Antworten.
>
> **Intent: Firmeneinstellungen**
>
> **Problem:** Angebote und Rechnungen werden die eigenen Angaben des Unternehmens brauchen: Name und Adresse, Umsatzsteuer, wie lange Kunden Zeit zum Bezahlen haben und wie Dokumente nummeriert werden. Accountable hat keinen Ort, um sie aufzubewahren.
>
> **Angestrebtes Ergebnis:** Eine Seite Settings, geöffnet über das Menü unter deinen Initialen, enthält die Angaben des Unternehmens für seine Dokumente: Firmenname, Adresse, E-Mail und Telefon, eine Steuerbezeichnung und einen Steuersatz, die Zahlungsfrist in Tagen und die Präfixe für Angebots- und Rechnungsnummern. Jeder im Team kann sie ändern, und die Seite zeigt, wer sie zuletzt wann geändert hat.
>
> **Einschränkungen:**
>
> - Es gibt einen Satz Einstellungen für das ganze Team, gespeichert in der Datenbank, nicht in .env.
> - Der Steuersatz ist ein Prozentsatz mit bis zu drei Nachkommastellen, etwa 8,875 %, und kann null sein. Die Steuerbezeichnung ist Freitext, etwa Sales tax oder VAT.
> - Die Zahlungsfrist ist eine ganze Zahl von Tagen von 0 bis 365.
> - Nummernpräfixe sind kurz, etwa QT- und INV-, und verwenden nur Buchstaben, Ziffern und Bindestriche.
> - Der Firmenname ist Pflicht. Die anderen Angaben können leer sein.
> - Eine neue Datenbank startet mit ausgefüllten Einstellungen für eine erfundene Firma, die zu den Beispiel-Deals passt.
> - Das Backend prüft jeden Wert, ebenso wie die Seite.
> - Jeder Unit-Test, alt und neu, läuft auf diesem Computer in unter einer Sekunde, weil CI auf einem viel langsameren Rechner läuft.
> - Keine neuen Abhängigkeiten, es sei denn, der Plan begründet eine.
>
> **Nicht Teil dieser Änderung:**
>
> - Die Einstellungen in Dokumenten verwenden. Angebote und Rechnungen kommen später.
> - Andere Währungen als US-Dollar oder mehr als ein Steuersatz.
> - Ein Logo.
> - Persönliche Vorlieben. Das Theme bleibt, wo es ist.
>
> **Erfolgskriterien:**
>
> 1. npm run check läuft durch.
> 2. Die Einstellungen können geändert und gespeichert werden, und jeder, der sich anmeldet, sieht dieselben.
> 3. Werte außerhalb des Bereichs, etwa ein Steuersatz von 150 % oder eine Zahlungsfrist von 400 Tagen, werden mit einer klaren Meldung abgelehnt, über die Seite oder die API.
> 4. Die Seite zeigt, wer die Einstellungen zuletzt wann geändert hat.

```
git add .
git commit -m "Plan: intent.md agreed"
```

#### Design, Build, Test und Deploy

Dieselben Prompts und Commits wie bei products, in diesem Fenster. Der einzige Unterschied ist der Commit des Builds:

```
git add .
git commit -m "Build: company settings"
```

### Beide mergen

Du bist jetzt die Person, die mergt. Products kommt zuerst.

#### Products mergen

Im Fenster `accountable`:

```
git merge --no-ff products
```

#### Company settings auf den neuesten Stand bringen

Company settings wurde gebaut, bevor products gemergt war, also bring es zuerst auf den neuesten Stand. Im Fenster `accountable-company-settings`:

```
git merge main
```

Git hält an und listet die Dateien auf, in denen beide Branches dieselben Zeilen geändert haben. Starte eine frische Sitzung (`/clear`) und lass deinen Agenten sie dann lösen:

```
Merging main into this branch stopped with conflicts. Resolve each one so that both changes keep working, keeping what each side added. Leave the commits to me.
```

> Übersetzung: Das Mergen von main in diesen Branch ist mit Konflikten angehalten. Löse jeden so, dass beide Änderungen weiter funktionieren, und behalte, was jede Seite hinzugefügt hat. Überlass die Commits mir.

Lies, was er geändert hat, und schließe dann den Merge ab:

```
git add .
git commit --no-edit
```

Git hat jeden Konflikt im Text gefunden. Prüfe jetzt, ob der gemergte Code funktioniert:

```
npm run check:quick
```

Wenn es fehlschlägt, lass deinen Agenten es beheben:

```
npm run check:quick failed after merging main with this error: [paste the error]. Find the root cause, fix it and run npm run check. Leave the commits to me.
```

> Übersetzung: npm run check:quick ist nach dem Mergen von main mit diesem Fehler gescheitert: [Fehler einfügen]. Finde die eigentliche Ursache, behebe sie und führe npm run check aus. Überlass die Commits mir.

```
git add .
git commit -m "Merge: fix after merging main"
```

Führe `npm run check` aus und merge es dann, im Fenster `accountable`:

```
git merge --no-ff company-settings
```

#### Aufräumen

Im Fenster `accountable`, sobald beide gemergt sind. Schließe zuerst die beiden Worktree-Fenster.

```
git worktree remove ../accountable-products
git worktree remove ../accountable-company-settings
git branch -d products
git branch -d company-settings
```

Führe dann noch einmal `npm run check` auf `main` aus.
