# Anweisungen Woche 2, Tag 3

> Deutsche Übersetzung von `course/instructions/week2day3.md`. Befehle und Prompts in Codeblöcken sind im englischen Original belassen, damit du sie unverändert kopieren kannst; unter jedem Prompt steht eine deutsche Übersetzung.

Heute baut ein größeres Team drei Features gleichzeitig, danach fünf weitere Arbeitspakete nebeneinander. Die Teamleitung bereitet zuerst `main` vor. Drei Entwickler bauen jeweils ein Feature mit ihrem eigenen Coding-Agenten in ihrem eigenen Worktree, und die Integrationsleitung mergt sie und spürt dabei einen Bug auf, der unterwegs gefunden wurde. Dann erstellt die Teamleitung einen gemeinsamen Bereich „Money“, während vier Entwickler am gemergten Code arbeiten, und der Tag endet mit einem ersten Blick auf die ganze App. Ich empfehle, statt genau dieselben Coding-Agent-Läufe wie ich auszuführen, einfach anhand meiner Checkpoints mitzumachen. Am Ende habe ich jeden Zwischenschritt aufgeführt, falls du es lieber selbst bauen möchtest.

## Mitmachen anhand meiner Checkpoints

Meine Checkpoints sind Branches, wie meine Versionen der Tage aus Woche 1. Im Ordner `accountable`:

### Die drei Intents

```
git checkout week2day3-intents
```

Lies die drei Intents, die die Entwickler mit ihren Agenten abgestimmt haben, in `docs/changes/quotes/`, `docs/changes/invoices/` und `docs/changes/bills/`. Um zu sehen, was die Teamleitung vorbereitet hat, bevor sie angefangen haben, liste die Prepare-main-Commits der Teamleitung auf. Die zwei oben sind die von heute, die zwei darunter sind von Tag 2:

```
git log --oneline --grep "^Prepare:"
```

### Die drei Features gemergt

```
git checkout week2day3-merged
npm run seed
npm run dev
```

`npm run seed` installiert alles Neue, was die App braucht, bringt deine lokale Datenbank auf den neuesten Stand und spielt die Beispieldaten wieder ein, mit den neuen Angeboten, Ausgangs- und Eingangsrechnungen. Es fragt vorher nach, weil es ersetzt, was in deiner lokalen Kopie ist: Tippe `yes`.

Öffne die App und sieh dir Quotes, Invoices und Bills in der oberen Leiste an sowie den Bereich „Money“ unten im Dashboard. In `docs/changes/` hat jedes Feature seinen Plan und sein unabhängiges Review. Stoppe die App mit Strg+C, wenn du fertig bist.

### Das Ende des Tages

```
git checkout week2day3-end
npm run seed
npm run dev
```

Das Cashflow-Diagramm führt jetzt den Bereich „Money“ an. Sieh dir an, was nach den Merges gemacht wurde: ein gemeinsamer Bereich „Money“, das Review der drei zusammen, Angebote, die nach dem Refactoring jetzt die Rechnungsdesigns verwenden, und eine Geschichte in den Beispieldaten. `docs/STATUS.md` erzählt die Geschichte jeder Phase. Stoppe die App mit Strg+C, wenn du fertig bist.

## Optionales Extra: eine große Codebasis

In der optionalen letzten Lektion des Tages verwende ich Claude Code, um eine kleine Änderung an Odoo vorzunehmen, einer Suite von Business-Apps mit etwa 3 Millionen Codezeilen. Zuerst schreibt Claude Code Dokumentation für Coding-Agenten. Dann führt es eine Änderung durch den AI SDLC, für einen Shop, der generalüberholte Laptops und Handys verkauft. Das Repo ist mein Fork von Odoo: [ed-donner/ownership](https://github.com/ed-donner/ownership). Jeder Schritt und Prompt steht in dessen README.

## Falls du es lieber selbst bauen möchtest

Das sind die Schritte und Prompts hinter meinen Checkpoints. Sie brauchen viele Stunden Agentenzeit, und allein das Cashflow-Diagramm ist ein vollständiges Feature.

### Von main starten

Dein `main` enthält deinen Build von Tag 2, mit gemergten Produkten und Firmeneinstellungen.

Oder um auf meiner Version von Tag 2 aufzubauen – das sichert deine eigene Arbeit auf einem Branch namens `my-week2day2` und setzt dein `main` auf meinen Branch:

```
git checkout main
git branch my-week2day2
git checkout --no-track -B main origin/week2day2-end
```

### main für drei Entwickler vorbereiten

Wie an Tag 2 geht die Teamleitung voran. Angebote, Ausgangs- und Eingangsrechnungen werden jeweils einige derselben Änderungen am gemeinsamen Code brauchen, also finde sie und mach sie einmal, bevor die drei Entwickler starten.

```
git checkout -b prepare
```

Starte eine frische Sitzung (`/clear` in Claude Code), dann:

```
Today three developers will build quotes, invoices and bills at the same time, each in its own worktree. Their intents are in course/instructions/week2day3.md. Read them with docs/spec.md and the code, and list what two or more of the three would each have to build or change in code they share, so I can make those changes once, first. For each, say which features need it and what you'd change, keeping what the app does the same. Don't change anything yet.
```

> Übersetzung: Heute werden drei Entwickler gleichzeitig Angebote, Ausgangsrechnungen und Eingangsrechnungen bauen, jeder in seinem eigenen Worktree. Ihre Intents stehen in course/instructions/week2day3.md. Lies sie zusammen mit docs/spec.md und dem Code und liste auf, was zwei oder mehr der drei jeweils in gemeinsam genutztem Code bauen oder ändern müssten, damit ich diese Änderungen einmal, vorab, machen kann. Sag bei jedem, welche Features es brauchen und was du ändern würdest, wobei das Verhalten der App gleich bleibt. Ändere noch nichts.

Lies die Liste. Zwei Überschneidungen bleiben absichtlich bei den Features: Angebote und Rechnungen erzeugen jeweils ihr eigenes PDF, und Ausgangs- und Eingangsrechnungen ergänzen jeweils einen Bereich „Money“ im Dashboard. Nach den Merges führt das Team diese zusammen; das ist das heutige Refactoring. Wenn die Liste dich bittet, etwas zu entscheiden, etwa wie die obere Leiste die neuen Bereiche aufnimmt, schreibe deine Antworten an den Anfang derselben Nachricht, dann:

```
Make those changes on this branch, except anything for the PDFs or the Money section, which we'll bring together after the merges. Don't change what the app does. Update the spec and the layout tests to match, and run npm run check. Leave the commits to me.
```

> Übersetzung: Nimm diese Änderungen auf diesem Branch vor, außer allem für die PDFs oder den Bereich „Money“, die wir nach den Merges zusammenführen. Ändere nicht, was die App tut. Passe die Spezifikation und die Layout-Tests an und führe npm run check aus. Überlass die Commits mir.

```
git add .
git commit -m "Prepare: shared code for quotes, invoices and bills"
```

Heute arbeiten drei Agenten, später vier, auf diesem einen Computer, und jeder führt die Tests aus, wenn er ein Arbeitspaket abschließt. Starte eine frische Sitzung, dann:

```
Three or four agents will work on this computer at once, each in its own worktree, and each runs npm run check or npm run check:quick when it finishes a piece of work. More than two test runs at once overload the computer, and tests time out. Make test runs take turns, so that no more than two run at once and the rest wait, saying they're waiting. Keep the speed tests reliable. Prove it by running npm run check in three worktrees at once. Leave the commits to me.
```

> Übersetzung: Drei oder vier Agenten werden gleichzeitig auf diesem Computer arbeiten, jeder in seinem eigenen Worktree, und jeder führt npm run check oder npm run check:quick aus, wenn er ein Arbeitspaket abschließt. Mehr als zwei gleichzeitige Testläufe überlasten den Computer, und Tests laufen in Timeouts. Sorge dafür, dass sich Testläufe abwechseln, sodass nicht mehr als zwei gleichzeitig laufen und der Rest wartet und sagt, dass er wartet. Halte die Geschwindigkeitstests zuverlässig. Beweise es, indem du npm run check in drei Worktrees gleichzeitig ausführst. Überlass die Commits mir.

```
git add .
git commit -m "Prepare: test runs take turns"
```

In einem echten Team hat jeder Entwickler seinen eigenen Computer, sodass niemand auf die Tests eines anderen wartet. Hier spielst du das ganze Team auf einem.

Merge es dann in `main`:

```
git checkout main
git merge --no-ff prepare
git branch -d prepare
```

### Drei Entwickler, drei Worktrees

Aus dem Ordner `accountable`, auf `main`:

```
git worktree add ../accountable-quotes -b quotes
git worktree add ../accountable-invoices -b invoices
git worktree add ../accountable-bills -b bills
```

Öffne jeden in einem eigenen VS-Code-Fenster und im Terminal jedes Fensters:

```
npm install
uv sync
```

Starte dann Claude Code in jedem Fenster und gib allen dreien gleichzeitig ihre Prompts. Seit Prepare main wechseln sich ihre Testläufe ab.

### Die drei Features

Jedes Feature durchläuft dieselben Phasen wie an Tag 2, mit denselben Prompts und Commits, in seinem eigenen Fenster. Nur der Plan-Prompt und der Commit des Builds unterscheiden sich.

#### Angebote, in accountable-quotes

````
Create docs/changes/quotes/intent.md with the text below. Then read it with docs/spec.md and ask me about anything unclear, at most three questions. Update the intent with my answers.

# Intent: quotes

## Problem

We agree prices with customers in emails and spreadsheets. Nothing ties a quote to its deal, and nobody can see what was offered or whether the customer accepted.

## Proposed outcome

On any open deal, you can create a quote: pick products, set quantities, and adjust each line's description or price. The quote adds up its lines, applies the tax from Settings and shows the total. While you edit, a live preview beside the form shows the quote exactly as the customer will see it. When it's ready, you mark it sent and download it as a PDF that looks like the preview, with the company's details from Settings, in Accountable's brand. When the customer says yes, you mark it accepted, and the deal moves to Won with the quote's value. A Quotes section lists every quote with its status, with the total value of quotes in each status at the top, and each deal and organization shows its quotes.

## Constraints

- Amounts are stored as whole cents. A line's amount is its quantity times its unit price. Tax is worked out once, on the subtotal, and rounded to the nearest cent, with halves rounding up.
- A quote's number is the quote prefix from Settings followed by a sequence, such as QT-0001, given when the quote is created, with no gaps or repeats.
- A quote is valid for 30 days from when it's created, unless you change the date.
- A quote is draft, sent, accepted or declined. A sent quote shows as expired once its valid-until date has passed. Only a draft can be changed. To change a sent quote, you copy it to a new draft.
- A line keeps the product's name and price as they were when it was added, so a later change to the product doesn't change the quote. The quote keeps the tax label and rate as they were when it was sent.
- Only active products can be added to a quote.
- Accepting a quote moves its deal to Won by the same rules as dragging it on the board, with the timeline entry and who moved it, and sets the deal's value to the quote's subtotal, before tax, rounded to the nearest dollar. A deal can have only one accepted quote.
- The backend works out every amount. It never trusts totals sent from the browser.
- The PDF is made when you download it. Anything typed into the quote appears on the PDF as plain text, never as markup.
- Any PDF library must install with uv and run on Render's native Python runtime with no system packages.
- The sample data includes quotes, built from the sample products, on the deals in Proposal and Negotiation: some drafts, some sent, one or two expired and one declined. Every won deal from the last three months has an accepted quote that matches its value. Lists and panels look full from the first visit.
- Every unit test, old and new, runs in under a second on this computer, because CI runs on a much slower machine.
- No new dependencies unless the plan makes the case for one.

## Not in this change

- Emailing quotes, or a page where the customer accepts online.
- Discounts, or more than one tax rate.
- Turning a quote into an invoice.

## Success criteria

1. npm run check passes.
2. A quote with three lines adds up exactly, tax included, in the app and on the PDF.
3. A sent quote can't be changed, through the page or the API.
4. Accepting a quote moves the deal to Won with the quote's value, and the deal's timeline shows who moved it.
5. The PDF downloads, looks like the preview, and shows the company's details, the lines and the totals.
6. On a fresh copy with the sample data, the Quotes section and the deal pages are full of realistic quotes.
````

> Übersetzung: Erstelle docs/changes/quotes/intent.md mit dem folgenden Text. Lies ihn dann zusammen mit docs/spec.md und frag mich zu allem Unklaren, höchstens drei Fragen. Aktualisiere den Intent mit meinen Antworten.
>
> **Intent: Angebote**
>
> **Problem:** Wir vereinbaren Preise mit Kunden in E-Mails und Tabellen. Nichts verknüpft ein Angebot mit seinem Deal, und niemand kann sehen, was angeboten wurde oder ob der Kunde angenommen hat.
>
> **Angestrebtes Ergebnis:** Bei jedem offenen Deal kannst du ein Angebot erstellen: Produkte auswählen, Mengen festlegen und Beschreibung oder Preis jeder Zeile anpassen. Das Angebot summiert seine Zeilen, wendet die Steuer aus Settings an und zeigt die Gesamtsumme. Während du bearbeitest, zeigt eine Live-Vorschau neben dem Formular das Angebot genau so, wie der Kunde es sehen wird. Wenn es fertig ist, markierst du es als versendet und lädst es als PDF herunter, das wie die Vorschau aussieht, mit den Firmenangaben aus Settings, im Markenstil von Accountable. Wenn der Kunde Ja sagt, markierst du es als angenommen, und der Deal wandert mit dem Wert des Angebots auf Won. Ein Bereich Quotes listet jedes Angebot mit seinem Status auf, oben mit dem Gesamtwert der Angebote pro Status, und jeder Deal und jede Organisation zeigt ihre Angebote.
>
> **Einschränkungen:**
>
> - Beträge werden als ganze Cent gespeichert. Der Betrag einer Zeile ist Menge mal Stückpreis. Die Steuer wird einmal auf die Zwischensumme berechnet und auf den nächsten Cent gerundet, wobei Hälften aufgerundet werden.
> - Die Nummer eines Angebots ist das Angebotspräfix aus Settings, gefolgt von einer laufenden Nummer, etwa QT-0001, vergeben beim Erstellen des Angebots, ohne Lücken oder Wiederholungen.
> - Ein Angebot ist ab Erstellung 30 Tage gültig, sofern du das Datum nicht änderst.
> - Ein Angebot ist Entwurf, versendet, angenommen oder abgelehnt. Ein versendetes Angebot wird als abgelaufen angezeigt, sobald sein Gültig-bis-Datum vorbei ist. Nur ein Entwurf kann geändert werden. Um ein versendetes Angebot zu ändern, kopierst du es in einen neuen Entwurf.
> - Eine Zeile behält Name und Preis des Produkts so, wie sie beim Hinzufügen waren, sodass eine spätere Änderung am Produkt das Angebot nicht ändert. Das Angebot behält Steuerbezeichnung und -satz so, wie sie beim Versenden waren.
> - Nur aktive Produkte können zu einem Angebot hinzugefügt werden.
> - Das Annehmen eines Angebots verschiebt seinen Deal nach denselben Regeln auf Won wie das Ziehen auf dem Board, mit dem Eintrag in der Zeitleiste und wer ihn verschoben hat, und setzt den Wert des Deals auf die Zwischensumme des Angebots vor Steuern, auf den nächsten Dollar gerundet. Ein Deal kann nur ein angenommenes Angebot haben.
> - Das Backend berechnet jeden Betrag. Es vertraut nie Summen, die vom Browser gesendet werden.
> - Das PDF wird beim Herunterladen erzeugt. Alles, was in das Angebot eingetippt wird, erscheint auf dem PDF als reiner Text, nie als Markup.
> - Jede PDF-Bibliothek muss sich mit uv installieren lassen und auf der nativen Python-Laufzeit von Render ohne Systempakete laufen.
> - Die Beispieldaten enthalten Angebote, gebaut aus den Beispielprodukten, für die Deals in Proposal und Negotiation: einige Entwürfe, einige versendet, ein oder zwei abgelaufen und eines abgelehnt. Jeder gewonnene Deal der letzten drei Monate hat ein angenommenes Angebot, das zu seinem Wert passt. Listen und Panels sehen vom ersten Besuch an gefüllt aus.
> - Jeder Unit-Test, alt und neu, läuft auf diesem Computer in unter einer Sekunde, weil CI auf einem viel langsameren Rechner läuft.
> - Keine neuen Abhängigkeiten, es sei denn, der Plan begründet eine.
>
> **Nicht Teil dieser Änderung:**
>
> - Angebote per E-Mail versenden oder eine Seite, auf der der Kunde online annimmt.
> - Rabatte oder mehr als ein Steuersatz.
> - Ein Angebot in eine Rechnung umwandeln.
>
> **Erfolgskriterien:**
>
> 1. npm run check läuft durch.
> 2. Ein Angebot mit drei Zeilen summiert sich exakt, inklusive Steuer, in der App und auf dem PDF.
> 3. Ein versendetes Angebot kann nicht geändert werden, weder über die Seite noch über die API.
> 4. Das Annehmen eines Angebots verschiebt den Deal mit dem Wert des Angebots auf Won, und die Zeitleiste des Deals zeigt, wer ihn verschoben hat.
> 5. Das PDF lässt sich herunterladen, sieht wie die Vorschau aus und zeigt die Firmenangaben, die Zeilen und die Summen.
> 6. In einer frischen Kopie mit den Beispieldaten sind der Bereich Quotes und die Deal-Seiten voller realistischer Angebote.

Der Commit des Builds ist `git commit -m "Build: quotes"`.

#### Ausgangsrechnungen, in accountable-invoices

````
Create docs/changes/invoices/intent.md with the text below. Then read it with docs/spec.md and ask me about anything unclear, at most three questions. Update the intent with my answers.

# Intent: invoices and payments

## Problem

Once a deal is won, billing happens outside Accountable. Nobody can see what customers owe, which invoices are overdue or who has paid.

## Proposed outcome

For a won deal, you can create an invoice: pick products, set quantities, and adjust each line's description or price. The invoice adds up its lines and applies the tax from Settings. While you edit, a live preview beside the form shows the invoice exactly as the customer will see it. When it's ready, you issue it: it gets its number, its due date comes from the payment terms in Settings, and you can download it as a PDF that looks like the preview. You record payments against an issued invoice as they arrive, in full or in part, and the invoice shows a bar of how much is paid and what's still owed. Paid, overdue and void invoices carry a clear mark on the preview and the PDF.

The invoices look the way the business wants. In Settings, a new Documents section lets you choose one of three invoice designs, pick an accent color and upload the company's logo, with a preview of a sample invoice that updates as you choose.

An Invoices section lists every invoice with its status and balance, each deal and organization shows its invoices, and a new Money section on the dashboard, below the sales charts, shows what customers owe, how much of it is overdue and how late (not yet due, 1 to 30, 31 to 60, 61 to 90 and over 90 days), and the payments received each month over the last 12 months.

## Constraints

- Amounts are stored as whole cents. A line's amount is its quantity times its unit price. Tax is worked out once, on the subtotal, and rounded to the nearest cent, with halves rounding up.
- An invoice gets its number when it's issued, never as a draft: the invoice prefix from Settings followed by a sequence, such as INV-0001, with no gaps or repeats, even when two people issue invoices at the same moment.
- The due date is the issue date plus the payment terms in Settings.
- An invoice is draft, issued, paid or void. An issued invoice shows as part paid when some of it is paid, and as overdue when money is still owed after its due date.
- Only a draft can be changed or deleted. An issued invoice never changes. A mistake is fixed by voiding the invoice, which keeps its number and marks the PDF VOID. An invoice with payments can't be voided.
- A line keeps the product's name and price as they were when it was added. The invoice keeps the tax label and rate as they were when it was issued.
- A payment has a date, an amount, a method (bank transfer, card, check, cash or other) and an optional reference. It must be more than zero and no more than what's still owed. A payment entered by mistake can be deleted, and the balance goes back up.
- The backend works out every amount and balance. It never trusts totals sent from the browser.
- The PDF is made when you download it. Anything typed into the invoice appears on the PDF as plain text, never as markup.
- Any PDF library must install with uv and run on Render's native Python runtime with no system packages.
- The three designs are distinct, professional and readable in print. The accent color is checked for contrast against white, and the page refuses one that would make text hard to read.
- The logo is a PNG or JPEG of up to 1 MB, kept in the database, since Render's disk doesn't keep files. The backend checks that the file really is an image of that type, whatever its name says, and refuses anything else, including SVG.
- The sample data includes invoices for the won deals of the last 12 months, each matching its deal's value: most paid, some part paid, some overdue by different amounts, and a few drafts, so every panel and chart looks full from the first visit. The sample company has a logo and a design chosen.
- Every unit test, old and new, runs in under a second on this computer, because CI runs on a much slower machine.
- No new dependencies unless the plan makes the case for one.

## Not in this change

- Credit notes or refunds.
- Emailing invoices, payment reminders, online payment or recurring invoices.
- Creating an invoice from a quote.
- Accounting entries.

## Success criteria

1. npm run check passes.
2. An invoice with three lines adds up exactly, tax included, in the app and on the PDF.
3. An issued invoice can't be changed, through the page or the API, and its number never changes.
4. Payments bring the balance down to zero and the invoice becomes paid. A payment for more than the balance is refused.
5. An issued invoice past its due date shows as overdue on its page, in the list and on the dashboard.
6. Invoice numbers have no gaps or repeats, even when two invoices are issued at the same moment.
7. Each of the three designs, with any accepted accent color and a logo, gives a PDF that looks like its preview.
8. A file that isn't a PNG or JPEG is refused as a logo, even when it's renamed to end in .png.
9. On a fresh copy with the sample data, the Invoices section, the deal pages and the dashboard's Money section are full of realistic figures.
````

> Übersetzung: Erstelle docs/changes/invoices/intent.md mit dem folgenden Text. Lies ihn dann zusammen mit docs/spec.md und frag mich zu allem Unklaren, höchstens drei Fragen. Aktualisiere den Intent mit meinen Antworten.
>
> **Intent: Ausgangsrechnungen und Zahlungen**
>
> **Problem:** Sobald ein Deal gewonnen ist, findet die Rechnungsstellung außerhalb von Accountable statt. Niemand kann sehen, was Kunden schulden, welche Rechnungen überfällig sind oder wer bezahlt hat.
>
> **Angestrebtes Ergebnis:** Für einen gewonnenen Deal kannst du eine Rechnung erstellen: Produkte auswählen, Mengen festlegen und Beschreibung oder Preis jeder Zeile anpassen. Die Rechnung summiert ihre Zeilen und wendet die Steuer aus Settings an. Während du bearbeitest, zeigt eine Live-Vorschau neben dem Formular die Rechnung genau so, wie der Kunde sie sehen wird. Wenn sie fertig ist, stellst du sie aus: Sie bekommt ihre Nummer, ihr Fälligkeitsdatum ergibt sich aus der Zahlungsfrist in Settings, und du kannst sie als PDF herunterladen, das wie die Vorschau aussieht. Du erfasst Zahlungen zu einer ausgestellten Rechnung, sobald sie eingehen, vollständig oder teilweise, und die Rechnung zeigt einen Balken, wie viel bezahlt ist und was noch offen ist. Bezahlte, überfällige und stornierte Rechnungen tragen eine deutliche Markierung in der Vorschau und auf dem PDF.
>
> Die Rechnungen sehen so aus, wie das Unternehmen es möchte. In Settings lässt dich ein neuer Bereich Documents eines von drei Rechnungsdesigns wählen, eine Akzentfarbe aussuchen und das Firmenlogo hochladen, mit einer Vorschau einer Beispielrechnung, die sich mit deiner Auswahl aktualisiert.
>
> Ein Bereich Invoices listet jede Rechnung mit Status und offenem Betrag auf, jeder Deal und jede Organisation zeigt ihre Rechnungen, und ein neuer Bereich „Money“ im Dashboard, unter den Vertriebsdiagrammen, zeigt, was Kunden schulden, wie viel davon überfällig ist und wie lange (noch nicht fällig, 1 bis 30, 31 bis 60, 61 bis 90 und über 90 Tage), sowie die monatlich eingegangenen Zahlungen der letzten 12 Monate.
>
> **Einschränkungen:**
>
> - Beträge werden als ganze Cent gespeichert. Der Betrag einer Zeile ist Menge mal Stückpreis. Die Steuer wird einmal auf die Zwischensumme berechnet und auf den nächsten Cent gerundet, wobei Hälften aufgerundet werden.
> - Eine Rechnung bekommt ihre Nummer beim Ausstellen, nie als Entwurf: das Rechnungspräfix aus Settings, gefolgt von einer laufenden Nummer, etwa INV-0001, ohne Lücken oder Wiederholungen, selbst wenn zwei Personen im selben Moment Rechnungen ausstellen.
> - Das Fälligkeitsdatum ist das Ausstellungsdatum plus die Zahlungsfrist aus Settings.
> - Eine Rechnung ist Entwurf, ausgestellt, bezahlt oder storniert. Eine ausgestellte Rechnung wird als teilweise bezahlt angezeigt, wenn ein Teil bezahlt ist, und als überfällig, wenn nach dem Fälligkeitsdatum noch Geld offen ist.
> - Nur ein Entwurf kann geändert oder gelöscht werden. Eine ausgestellte Rechnung ändert sich nie. Ein Fehler wird durch Stornieren der Rechnung behoben, die ihre Nummer behält und auf dem PDF als VOID markiert wird. Eine Rechnung mit Zahlungen kann nicht storniert werden.
> - Eine Zeile behält Name und Preis des Produkts so, wie sie beim Hinzufügen waren. Die Rechnung behält Steuerbezeichnung und -satz so, wie sie beim Ausstellen waren.
> - Eine Zahlung hat ein Datum, einen Betrag, eine Zahlungsart (Banküberweisung, Karte, Scheck, Bargeld oder Sonstiges) und eine optionale Referenz. Sie muss größer als null und nicht größer als der noch offene Betrag sein. Eine versehentlich erfasste Zahlung kann gelöscht werden, und der offene Betrag steigt wieder.
> - Das Backend berechnet jeden Betrag und offenen Betrag. Es vertraut nie Summen, die vom Browser gesendet werden.
> - Das PDF wird beim Herunterladen erzeugt. Alles, was in die Rechnung eingetippt wird, erscheint auf dem PDF als reiner Text, nie als Markup.
> - Jede PDF-Bibliothek muss sich mit uv installieren lassen und auf der nativen Python-Laufzeit von Render ohne Systempakete laufen.
> - Die drei Designs sind unterschiedlich, professionell und im Druck gut lesbar. Die Akzentfarbe wird auf Kontrast gegen Weiß geprüft, und die Seite lehnt eine ab, die Text schwer lesbar machen würde.
> - Das Logo ist ein PNG oder JPEG bis 1 MB, gespeichert in der Datenbank, da die Festplatte von Render keine Dateien behält. Das Backend prüft, ob die Datei wirklich ein Bild dieses Typs ist, egal was ihr Name sagt, und lehnt alles andere ab, auch SVG.
> - Die Beispieldaten enthalten Rechnungen für die gewonnenen Deals der letzten 12 Monate, jeweils passend zum Wert des Deals: die meisten bezahlt, einige teilweise bezahlt, einige unterschiedlich lange überfällig und ein paar Entwürfe, damit jedes Panel und Diagramm vom ersten Besuch an gefüllt aussieht. Die Beispielfirma hat ein Logo und ein gewähltes Design.
> - Jeder Unit-Test, alt und neu, läuft auf diesem Computer in unter einer Sekunde, weil CI auf einem viel langsameren Rechner läuft.
> - Keine neuen Abhängigkeiten, es sei denn, der Plan begründet eine.
>
> **Nicht Teil dieser Änderung:**
>
> - Gutschriften oder Erstattungen.
> - Rechnungen per E-Mail, Zahlungserinnerungen, Online-Zahlung oder wiederkehrende Rechnungen.
> - Eine Rechnung aus einem Angebot erstellen.
> - Buchhaltungsbuchungen.
>
> **Erfolgskriterien:**
>
> 1. npm run check läuft durch.
> 2. Eine Rechnung mit drei Zeilen summiert sich exakt, inklusive Steuer, in der App und auf dem PDF.
> 3. Eine ausgestellte Rechnung kann nicht geändert werden, weder über die Seite noch über die API, und ihre Nummer ändert sich nie.
> 4. Zahlungen bringen den offenen Betrag auf null, und die Rechnung wird bezahlt. Eine Zahlung über den offenen Betrag hinaus wird abgelehnt.
> 5. Eine ausgestellte Rechnung nach ihrem Fälligkeitsdatum wird auf ihrer Seite, in der Liste und im Dashboard als überfällig angezeigt.
> 6. Rechnungsnummern haben keine Lücken oder Wiederholungen, selbst wenn zwei Rechnungen im selben Moment ausgestellt werden.
> 7. Jedes der drei Designs ergibt mit jeder akzeptierten Akzentfarbe und einem Logo ein PDF, das wie seine Vorschau aussieht.
> 8. Eine Datei, die kein PNG oder JPEG ist, wird als Logo abgelehnt, auch wenn sie so umbenannt wurde, dass sie auf .png endet.
> 9. In einer frischen Kopie mit den Beispieldaten sind der Bereich Invoices, die Deal-Seiten und der Bereich „Money“ im Dashboard voller realistischer Zahlen.

Der Commit des Builds ist `git commit -m "Build: invoices and payments"`.

#### Eingangsrechnungen, in accountable-bills

````
Create docs/changes/bills/intent.md with the text below. Then read it with docs/spec.md and ask me about anything unclear, at most three questions. Update the intent with my answers.

# Intent: bills

## Problem

Accountable tracks the money customers owe us but not the money we owe. Nobody can see which supplier bills are unpaid or when they're due.

## Proposed outcome

A Bills section records the bills the business receives: the supplier, the supplier's own bill number, the bill date, the due date, the amount before tax, the tax, a category and notes. You mark a bill paid when you pay it. The list shows what's unpaid, what's overdue and what's been paid, with each category in its own color, and each organization shows its bills.

A new Money section on the dashboard, below the sales charts, shows what we owe and how much of it is overdue, a timeline of the bills due in the next 30 days, and spending by category for each of the last 12 months.

## Constraints

- A bill's supplier is an organization, so an organization can be a customer, a supplier or both.
- Amounts are stored as whole cents. The tax is entered as it appears on the bill, since a supplier's tax can differ from ours. The total is the amount plus the tax, worked out by the backend.
- The due date starts as 30 days after the bill date, and can be changed.
- Categories are a fixed list: Software, Contractors, Travel, Office, Marketing and Other.
- A bill is unpaid or paid, with the date it was paid. An unpaid bill shows as overdue when its due date has passed. Marking a bill paid can be undone.
- The same supplier can't have two bills with the same bill number.
- Each bill records who added it and who last changed it, like every other record.
- The sample data includes bills over the last 12 months from a handful of supplier organizations added for the purpose, such as a software vendor, a contractor and an office landlord, with regular monthly bills and occasional large ones: most paid, some unpaid and a few overdue, so every panel and chart looks full from the first visit.
- Every unit test, old and new, runs in under a second on this computer, because CI runs on a much slower machine.
- No new dependencies unless the plan makes the case for one.

## Not in this change

- Purchase orders, receipts, or approving bills before they're paid.
- Paying part of a bill.
- Attaching a scan of the bill.
- Recurring bills.
- Accounting entries.

## Success criteria

1. npm run check passes.
2. A bill can be added, edited, marked paid and marked unpaid again.
3. The dashboard's figures for what we owe, what's overdue and what's due in the next 30 days match the unpaid bills, and the spending chart matches the bills by month and category.
4. A bill number used twice for the same supplier is refused, through the page or the API.
5. An unpaid bill past its due date shows as overdue in the list and on the dashboard.
6. On a fresh copy with the sample data, the Bills section and the dashboard's Money section are full of realistic figures.
````

> Übersetzung: Erstelle docs/changes/bills/intent.md mit dem folgenden Text. Lies ihn dann zusammen mit docs/spec.md und frag mich zu allem Unklaren, höchstens drei Fragen. Aktualisiere den Intent mit meinen Antworten.
>
> **Intent: Eingangsrechnungen**
>
> **Problem:** Accountable verfolgt das Geld, das Kunden uns schulden, aber nicht das Geld, das wir schulden. Niemand kann sehen, welche Lieferantenrechnungen unbezahlt sind oder wann sie fällig sind.
>
> **Angestrebtes Ergebnis:** Ein Bereich Bills erfasst die Rechnungen, die das Unternehmen erhält: den Lieferanten, die eigene Rechnungsnummer des Lieferanten, das Rechnungsdatum, das Fälligkeitsdatum, den Betrag vor Steuern, die Steuer, eine Kategorie und Notizen. Du markierst eine Rechnung als bezahlt, wenn du sie bezahlst. Die Liste zeigt, was unbezahlt, was überfällig und was bezahlt ist, mit jeder Kategorie in eigener Farbe, und jede Organisation zeigt ihre Rechnungen.
>
> Ein neuer Bereich „Money“ im Dashboard, unter den Vertriebsdiagrammen, zeigt, was wir schulden und wie viel davon überfällig ist, eine Zeitleiste der in den nächsten 30 Tagen fälligen Rechnungen und die Ausgaben nach Kategorie für jeden der letzten 12 Monate.
>
> **Einschränkungen:**
>
> - Der Lieferant einer Rechnung ist eine Organisation, sodass eine Organisation Kunde, Lieferant oder beides sein kann.
> - Beträge werden als ganze Cent gespeichert. Die Steuer wird so eingegeben, wie sie auf der Rechnung steht, da die Steuer eines Lieferanten von unserer abweichen kann. Die Gesamtsumme ist Betrag plus Steuer, berechnet vom Backend.
> - Das Fälligkeitsdatum beginnt 30 Tage nach dem Rechnungsdatum und kann geändert werden.
> - Kategorien sind eine feste Liste: Software, Contractors, Travel, Office, Marketing und Other.
> - Eine Rechnung ist unbezahlt oder bezahlt, mit dem Datum der Zahlung. Eine unbezahlte Rechnung wird als überfällig angezeigt, wenn ihr Fälligkeitsdatum vorbei ist. Das Markieren als bezahlt kann rückgängig gemacht werden.
> - Derselbe Lieferant kann keine zwei Rechnungen mit derselben Rechnungsnummer haben.
> - Jede Rechnung hält fest, wer sie hinzugefügt und wer sie zuletzt geändert hat, wie jeder andere Datensatz.
> - Die Beispieldaten enthalten Rechnungen der letzten 12 Monate von einer Handvoll eigens hinzugefügter Lieferanten-Organisationen, etwa einem Softwareanbieter, einem Auftragnehmer und einem Büro-Vermieter, mit regelmäßigen monatlichen Rechnungen und gelegentlich großen: die meisten bezahlt, einige unbezahlt und ein paar überfällig, damit jedes Panel und Diagramm vom ersten Besuch an gefüllt aussieht.
> - Jeder Unit-Test, alt und neu, läuft auf diesem Computer in unter einer Sekunde, weil CI auf einem viel langsameren Rechner läuft.
> - Keine neuen Abhängigkeiten, es sei denn, der Plan begründet eine.
>
> **Nicht Teil dieser Änderung:**
>
> - Bestellungen, Belege oder Freigabe von Rechnungen vor der Zahlung.
> - Teilzahlung einer Rechnung.
> - Anhängen eines Scans der Rechnung.
> - Wiederkehrende Rechnungen.
> - Buchhaltungsbuchungen.
>
> **Erfolgskriterien:**
>
> 1. npm run check läuft durch.
> 2. Eine Rechnung kann hinzugefügt, bearbeitet, als bezahlt und wieder als unbezahlt markiert werden.
> 3. Die Dashboard-Zahlen dafür, was wir schulden, was überfällig ist und was in den nächsten 30 Tagen fällig ist, stimmen mit den unbezahlten Rechnungen überein, und das Ausgabendiagramm stimmt mit den Rechnungen nach Monat und Kategorie überein.
> 4. Eine Rechnungsnummer, die für denselben Lieferanten zweimal verwendet wird, wird abgelehnt, über die Seite oder die API.
> 5. Eine unbezahlte Rechnung nach ihrem Fälligkeitsdatum wird in der Liste und im Dashboard als überfällig angezeigt.
> 6. In einer frischen Kopie mit den Beispieldaten sind der Bereich Bills und der Bereich „Money“ im Dashboard voller realistischer Zahlen.

Der Commit des Builds ist `git commit -m "Build: bills"`.

#### Die Phasen, in jedem Fenster

Nach jedem Plan:

```
git add .
git commit -m "Plan: intent.md agreed"
```

Design:

```
Read the intent for this branch, in docs/changes/, and update docs/spec.md and the area files in docs/specs/ so they describe the product with this change, as it will be once it's merged. Add an area file if the change needs one. Use the brand skill. List any concerns at the top of your reply.
```

> Übersetzung: Lies den Intent für diesen Branch in docs/changes/ und aktualisiere docs/spec.md und die Bereichsdateien in docs/specs/ so, dass sie das Produkt mit dieser Änderung beschreiben, wie es sein wird, sobald sie gemergt ist. Füge eine Bereichsdatei hinzu, falls die Änderung eine braucht. Verwende den Brand-Skill. Liste etwaige Bedenken oben in deiner Antwort auf.

```
git add .
git commit -m "Design: the spec"
```

Build:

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

Dann der Commit des Builds, wie oben.

Test:

```
Run npm run check and fix failures until it passes. Then use the ui-check subagent to check the pages this change adds or changes, signed in, and show me its report and the screenshots.
```

> Übersetzung: Führe npm run check aus und behebe Fehler, bis es durchläuft. Verwende dann den ui-check-Subagenten, um die Seiten, die diese Änderung hinzufügt oder ändert, im angemeldeten Zustand zu prüfen, und zeig mir seinen Bericht und die Screenshots.

```
Fix the problems ui-check found that this change caused, then run npm run check.
```

> Übersetzung: Behebe die von ui-check gefundenen Probleme, die diese Änderung verursacht hat, und führe dann npm run check aus.

```
git add .
git commit -m "Test: checks and ui-check"
```

Deploy, in einer frischen Sitzung:

```
Use the reviewer subagent to review this branch against main. Report only, skip style.
```

> Übersetzung: Verwende den reviewer-Subagenten, um diesen Branch im Vergleich zu main zu reviewen. Nur berichten, Stil auslassen.

```
Fix the Important findings from the review. Run npm run check when you're done. Leave the commits to me.
```

> Übersetzung: Behebe die Important-Befunde aus dem Review. Führe npm run check aus, wenn du fertig bist. Überlass die Commits mir.

```
git add .
git commit -m "Deploy: review fixes"
```

```
Follow docs/IMPROVE.md for this change. Leave the commits to me.
```

> Übersetzung: Folge docs/IMPROVE.md für diese Änderung. Überlass die Commits mir.

```
git add .
git commit -m "Deploy: harness improved"
```

Mit Codex, in einem zweiten Terminal im selben Ordner:

```
Review this branch against main with docs/REVIEW.md. Write your findings to independent-review.md in this branch's folder in docs/changes/, and don't change anything else. Skip style.
```

> Übersetzung: Reviewe diesen Branch im Vergleich zu main anhand von docs/REVIEW.md. Schreibe deine Befunde nach independent-review.md im Ordner dieses Branches in docs/changes/ und ändere sonst nichts. Stil auslassen.

```
Fix the Important findings in this branch's independent-review.md, in docs/changes/. Run npm run check when you're done. Leave the commits to me.
```

> Übersetzung: Behebe die Important-Befunde in der independent-review.md dieses Branches in docs/changes/. Führe npm run check aus, wenn du fertig bist. Überlass die Commits mir.

```
git add .
git commit -m "Deploy: independent review"
```

### Alle drei mergen

Merge sie in der Reihenfolge, in der sie fertig werden, damit niemand wartet. In meinem Build war das bills, dann quotes, dann invoices. Halte vor dem ersten Merge fest, wo `main` steht, damit du die drei danach zusammen reviewen kannst:

```
git tag before-erp main
```

#### Bills mergen

Im Fenster `accountable`:

```
git merge --no-ff bills
```

#### Quotes auf den neuesten Stand bringen und mergen

Im Fenster `accountable-quotes`:

```
git merge main
```

Starte eine frische Sitzung (`/clear`), dann:

```
Merging main into this branch stopped with conflicts. Resolve each one so that both changes keep working, keeping what each side added. Leave the commits to me.
```

> Übersetzung: Das Mergen von main in diesen Branch ist mit Konflikten angehalten. Löse jeden so, dass beide Änderungen weiter funktionieren, und behalte, was jede Seite hinzugefügt hat. Überlass die Commits mir.

```
git add .
git commit --no-edit
npm run check:quick
```

Wenn es fehlschlägt:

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
git merge --no-ff quotes
```

#### Invoices auf den neuesten Stand bringen und mergen

Dieselben Schritte im Fenster `accountable-invoices`: `git merge main`, der Merge-Prompt in einer frischen Sitzung, `git add .`, `git commit --no-edit` und `npm run check:quick`.

#### Ein Bug, der nur manchmal auftritt

In meinem Build lief `check:quick` hier durch, aber `npm run check` ließ einen Test scheitern, der Minuten zuvor noch bestanden hatte:

```
FAIL  src/company/SettingsPage.test.tsx > saving > saves once, however quickly Save settings is pressed, says so and shows who saved
AssertionError: expected '8.875' to be '8.5'
```

Allein ausgeführt bestand er 15 von 15 Mal. Ein Test, der nur manchmal scheitert, ist trotzdem ein Bug, den man finden muss, also starte eine frische Sitzung und beschreibe, was du gesehen hast:

```
After merging main into this branch, npm run check failed one frontend test that had passed in npm run check:quick a few minutes before: "saves once, however quickly Save settings is pressed, says so and shows who saved" in frontend/src/company/SettingsPage.test.tsx, with "AssertionError: expected '8.875' to be '8.5'" at line 272. Run on its own, it passed 15 times out of 15, so it seems to fail only when the computer is busy. Find the root cause and show me the evidence before you fix anything. Then write a test that fails without the fix, fix it and run npm run check. Leave the commits to me.
```

> Übersetzung: Nach dem Mergen von main in diesen Branch ließ npm run check einen Frontend-Test scheitern, der wenige Minuten zuvor in npm run check:quick bestanden hatte: „saves once, however quickly Save settings is pressed, says so and shows who saved“ in frontend/src/company/SettingsPage.test.tsx, mit „AssertionError: expected '8.875' to be '8.5'“ in Zeile 272. Allein ausgeführt bestand er 15 von 15 Mal, er scheint also nur zu scheitern, wenn der Computer ausgelastet ist. Finde die eigentliche Ursache und zeig mir die Belege, bevor du etwas behebst. Schreibe dann einen Test, der ohne die Korrektur scheitert, behebe es und führe npm run check aus. Überlass die Commits mir.

Lies seine Belege, bevor du ihn etwas beheben lässt. In meinem Build fand er heraus, dass das Einstellungsformular nach jedem Speichern für einen Moment zu den alten Einstellungen zurücksprang, und zeigte das mit einer Aufzeichnung des Formulars über Hunderte von Läufen. Dann:

```
git add .
git commit -m "Fix: the settings form went back to the old settings after a save"
```

Wenn dein Build auf andere Weise scheitert oder gar nicht, verwende denselben Prompt mit dem, was du gesehen hast, anstelle der ersten drei Sätze.

Führe `npm run check` aus und merge es dann, im Fenster `accountable`:

```
git merge --no-ff invoices
```

### Fünf gleichzeitig

Mit den drei Features in `main` laufen fünf Arbeitspakete nebeneinander: der gemeinsame Bereich „Money“ der Integrationsleitung, ein Review der drei Features zusammen, das Refactoring, eine Geschichte in den Beispieldaten und das Cashflow-Diagramm, das Finale des Tages. Der Build von Cashflow braucht den gemeinsamen Bereich „Money“, daher plant er zuerst und baut erst, wenn der Bereich „Money“ gemergt ist. Aus dem Ordner `accountable`, auf `main`:

```
git worktree add ../accountable-review -b review
git worktree add ../accountable-refactor -b refactor
git worktree add ../accountable-sample-story -b sample-story
git worktree add ../accountable-cash-flow -b cash-flow
```

Öffne jeden in einem eigenen VS-Code-Fenster, führe in jedem `npm install` und `uv sync` aus, starte Claude Code und gib allen vieren ihre ersten Prompts. Starte dann den Bereich „Money“ im Fenster `accountable`.

#### Ein gemeinsamer Bereich „Money“, in accountable

Arbeite auf einem eigenen Branch, im Fenster `accountable`:

```
git checkout -b money
```

Ausgangs- und Eingangsrechnungen haben jeweils einen Bereich „Money“ zum Dashboard hinzugefügt, und das Cashflow-Diagramm kommt später oben hinein. Starte eine frische Sitzung, dann:

```
Invoices and bills each added to the Money section of the dashboard, on their own. Make it one section designed as a whole, with what customers owe us and what we owe suppliers side by side, in the brand's style. Update the spec to match. Run npm run check when you're done. Leave the commits to me.
```

> Übersetzung: Invoices und bills haben jeweils unabhängig voneinander etwas zum Bereich „Money“ im Dashboard hinzugefügt. Mach daraus einen Bereich, der als Ganzes gestaltet ist, mit dem, was Kunden uns schulden, und dem, was wir Lieferanten schulden, nebeneinander, im Stil der Marke. Passe die Spezifikation an. Führe npm run check aus, wenn du fertig bist. Überlass die Commits mir.

```
git add .
git commit -m "Integrate: one Money section"
```

Merge es dann:

```
git checkout main
git merge --no-ff money
git branch -d money
```

#### Die drei zusammen reviewen, in accountable-review

Starte eine frische Sitzung, dann:

```
Use the reviewer subagent to review what quotes, invoices and bills changed, together, from the tag before-erp to this branch. Look most for code that does the same job twice and for bugs where the three features meet. Report only, skip style.
```

> Übersetzung: Verwende den reviewer-Subagenten, um zu reviewen, was quotes, invoices und bills zusammen geändert haben, vom Tag before-erp bis zu diesem Branch. Achte vor allem auf Code, der dieselbe Aufgabe doppelt erledigt, und auf Bugs an den Stellen, wo die drei Features aufeinandertreffen. Nur berichten, Stil auslassen.

```
Fix the Important findings from the review that aren't about code doing the same job twice. Run npm run check when you're done. Leave the commits to me.
```

> Übersetzung: Behebe die Important-Befunde aus dem Review, die nicht Code betreffen, der dieselbe Aufgabe doppelt erledigt. Führe npm run check aus, wenn du fertig bist. Überlass die Commits mir.

```
git add .
git commit -m "Integrate: review fixes"
```

#### Refactoring, in accountable-refactor

Zuerst Tests, die festhalten, was der Code heute tut:

```
Before we refactor quotes and invoices, write characterization tests for what they do today: each line's amount, the subtotal, the tax and the total, the numbering, and what their PDFs contain. Change only test files. Run npm run check when you're done. Leave the commits to me.
```

> Übersetzung: Bevor wir quotes und invoices refaktorieren, schreibe Charakterisierungstests für das, was sie heute tun: den Betrag jeder Zeile, die Zwischensumme, die Steuer und die Gesamtsumme, die Nummerierung und was ihre PDFs enthalten. Ändere nur Testdateien. Führe npm run check aus, wenn du fertig bist. Überlass die Commits mir.

```
git add .
git commit -m "Refactor: characterization tests"
```

Dann das Refactoring selbst:

```
Quotes and invoices each have their own code for line items, totals and the PDF. Bring it together so both use the same code, and so quotes also use the invoice design, accent color and logo chosen in Settings. If they use two PDF libraries, keep the one invoices use. Change nothing else: not the database, the API's routes or what the pages do. Work in small steps, and run the characterization tests after each one, keeping every one passing without changing it. Update the spec to match. Run npm run check when you're done. Leave the commits to me.
```

> Übersetzung: Quotes und invoices haben jeweils eigenen Code für Rechnungsposten, Summen und das PDF. Führe ihn zusammen, sodass beide denselben Code verwenden und Angebote ebenfalls das in Settings gewählte Rechnungsdesign, die Akzentfarbe und das Logo verwenden. Wenn sie zwei PDF-Bibliotheken verwenden, behalte die, die invoices verwendet. Ändere sonst nichts: nicht die Datenbank, nicht die Routen der API und nicht, was die Seiten tun. Arbeite in kleinen Schritten und führe nach jedem die Charakterisierungstests aus, wobei jeder bestanden bleibt, ohne ihn zu ändern. Passe die Spezifikation an. Führe npm run check aus, wenn du fertig bist. Überlass die Commits mir.

```
git add .
git commit -m "Refactor: one document renderer"
```

#### Eine Geschichte in den Beispieldaten, in accountable-sample-story

```
The sample data for quotes and invoices was written separately. Make it tell one story: every won deal from the last three months has an accepted quote and an invoice with the same lines and the same value as the deal, and the dashboard's figures agree with each other. Run npm run check when you're done. Leave the commits to me.
```

> Übersetzung: Die Beispieldaten für quotes und invoices wurden getrennt geschrieben. Sorge dafür, dass sie eine einzige Geschichte erzählen: Jeder gewonnene Deal der letzten drei Monate hat ein angenommenes Angebot und eine Rechnung mit denselben Zeilen und demselben Wert wie der Deal, und die Zahlen im Dashboard stimmen miteinander überein. Führe npm run check aus, wenn du fertig bist. Überlass die Commits mir.

```
git add .
git commit -m "Integrate: one story in the sample data"
```

#### Cashflow, in accountable-cash-flow

Das Finale: ein neues Feature, das auf allen dreien aufbaut, mit denselben Phasen wie die Features von heute Morgen, beginnend mit:

````
Create docs/changes/cash-flow/intent.md with the text below. Then read it with docs/spec.md and ask me about anything unclear, at most three questions. Update the intent with my answers.

# Intent: cash flow

## Problem

The dashboard shows what customers owe us and what we owe suppliers, but not the question a small business asks every week: how much cash will we have, and when?

## Proposed outcome

A cash flow chart at the top of the dashboard's Money section. For each of the last 12 months it shows the money that came in from customers' payments and the money that went out on paid bills, and a line for the cash balance at the end of each month. From today, the line continues as a dashed forecast for the next 3 months, built from the open invoices and the unpaid bills. A switch adds the likely deals as a lighter band on top of the forecast. Hovering a month shows its figures, and clicking a forecast month lists the invoices, bills and deals behind it.

## Constraints

- The balance starts from an opening cash balance and the date it applies to, entered once in Settings. Without one, the chart shows money in and out with no balance line.
- Money in is the payments received, by payment date. Money out is the paid bills, by the date they were paid.
- In the forecast, each open invoice's unpaid balance is expected on its due date plus that customer's average days late on the invoices they've paid before, or the average for all customers if they have no history, and never before tomorrow. Each unpaid bill is expected on its due date, and never before tomorrow.
- Likely deals are the open deals' value times their probability, expected on the close date plus the payment terms in Settings. They're off by default and drawn apart from the forecast, so the forecast stays what the invoices and bills say.
- The backend works out every figure when the dashboard loads. Nothing is stored, and the chart only draws what the backend sends.
- The chart matches the dashboard's other charts: the same chart library, the brand's colors in light and dark mode, and the same tooltips.
- The sample company has an opening balance, so the chart shows a full year of history and three months of forecast from the first visit.
- Every unit test, old and new, runs in under a second on this computer, because CI runs on a much slower machine.
- No new dependencies unless the plan makes the case for one.

## Not in this change

- Bank feeds or reconciling with a bank statement.
- Scenarios, such as what happens if a big customer pays late.
- Predicting recurring bills that haven't arrived yet.

## Success criteria

1. npm run check passes.
2. Each past month's money in and money out match the payments and paid bills exactly.
3. Tests with fixed dates prove where each open invoice and unpaid bill lands in the forecast, including overdue ones and customers with and without a payment history.
4. The balance line starts from the opening balance in Settings, and turning likely deals on or off doesn't change the forecast line.
5. On a fresh copy with the sample data, the chart shows a year of history and three months of forecast, and looks like it belongs on the dashboard.
````

> Übersetzung: Erstelle docs/changes/cash-flow/intent.md mit dem folgenden Text. Lies ihn dann zusammen mit docs/spec.md und frag mich zu allem Unklaren, höchstens drei Fragen. Aktualisiere den Intent mit meinen Antworten.
>
> **Intent: Cashflow**
>
> **Problem:** Das Dashboard zeigt, was Kunden uns schulden und was wir Lieferanten schulden, aber nicht die Frage, die sich ein kleines Unternehmen jede Woche stellt: Wie viel Geld werden wir haben, und wann?
>
> **Angestrebtes Ergebnis:** Ein Cashflow-Diagramm oben im Bereich „Money“ des Dashboards. Für jeden der letzten 12 Monate zeigt es das Geld, das durch Kundenzahlungen hereinkam, und das Geld, das für bezahlte Eingangsrechnungen hinausging, sowie eine Linie für den Kassenbestand am Ende jedes Monats. Ab heute setzt sich die Linie gestrichelt als Prognose für die nächsten 3 Monate fort, gebildet aus den offenen Ausgangsrechnungen und den unbezahlten Eingangsrechnungen. Ein Schalter fügt die wahrscheinlichen Deals als hellere Fläche über der Prognose hinzu. Beim Überfahren eines Monats werden seine Zahlen angezeigt, und ein Klick auf einen Prognosemonat listet die Rechnungen und Deals dahinter auf.
>
> **Einschränkungen:**
>
> - Der Bestand beginnt mit einem Anfangskassenbestand und dem Datum, für das er gilt, einmal in Settings eingegeben. Ohne diesen zeigt das Diagramm Ein- und Ausgänge ohne Bestandslinie.
> - Eingänge sind die erhaltenen Zahlungen, nach Zahlungsdatum. Ausgänge sind die bezahlten Eingangsrechnungen, nach dem Datum ihrer Bezahlung.
> - In der Prognose wird der offene Betrag jeder offenen Ausgangsrechnung an ihrem Fälligkeitsdatum plus der durchschnittlichen Verspätung dieses Kunden bei früher bezahlten Rechnungen erwartet, oder dem Durchschnitt aller Kunden, wenn er keine Historie hat, und nie vor morgen. Jede unbezahlte Eingangsrechnung wird an ihrem Fälligkeitsdatum erwartet, und nie vor morgen.
> - Wahrscheinliche Deals sind der Wert der offenen Deals mal ihre Wahrscheinlichkeit, erwartet am Abschlussdatum plus der Zahlungsfrist aus Settings. Sie sind standardmäßig ausgeschaltet und getrennt von der Prognose dargestellt, sodass die Prognose bei dem bleibt, was die Rechnungen sagen.
> - Das Backend berechnet jede Zahl beim Laden des Dashboards. Nichts wird gespeichert, und das Diagramm zeichnet nur, was das Backend sendet.
> - Das Diagramm passt zu den anderen Diagrammen des Dashboards: dieselbe Diagrammbibliothek, die Markenfarben im hellen und dunklen Modus und dieselben Tooltips.
> - Die Beispielfirma hat einen Anfangsbestand, sodass das Diagramm vom ersten Besuch an ein volles Jahr Historie und drei Monate Prognose zeigt.
> - Jeder Unit-Test, alt und neu, läuft auf diesem Computer in unter einer Sekunde, weil CI auf einem viel langsameren Rechner läuft.
> - Keine neuen Abhängigkeiten, es sei denn, der Plan begründet eine.
>
> **Nicht Teil dieser Änderung:**
>
> - Bankanbindungen oder Abgleich mit einem Kontoauszug.
> - Szenarien, etwa was passiert, wenn ein großer Kunde spät zahlt.
> - Vorhersage wiederkehrender Rechnungen, die noch nicht eingegangen sind.
>
> **Erfolgskriterien:**
>
> 1. npm run check läuft durch.
> 2. Die Ein- und Ausgänge jedes vergangenen Monats stimmen exakt mit den Zahlungen und bezahlten Eingangsrechnungen überein.
> 3. Tests mit festen Daten beweisen, wo jede offene Ausgangsrechnung und unbezahlte Eingangsrechnung in der Prognose landet, einschließlich überfälliger und Kunden mit und ohne Zahlungshistorie.
> 4. Die Bestandslinie beginnt mit dem Anfangsbestand aus Settings, und das Ein- oder Ausschalten wahrscheinlicher Deals ändert die Prognoselinie nicht.
> 5. In einer frischen Kopie mit den Beispieldaten zeigt das Diagramm ein Jahr Historie und drei Monate Prognose und sieht aus, als gehöre es ins Dashboard.

Dann der Commit von Plan, Design und plan.md mit seinem Commit, mit denselben Prompts wie bei den drei Features. Diese schreiben nur Dokumente. Sobald der Bereich „Money“ gemergt ist, bring den Branch auf den neuesten Stand, damit er ihn enthält:

```
git merge main
```

Wenn git mit Konflikten anhält, starte eine frische Sitzung und verwende den Merge-Prompt von heute Morgen, dann `git add .` und `git commit --no-edit`. Dann Build und Test mit denselben Prompts und Commits wie bei den drei Features. Der Commit des Builds ist `git commit -m "Build: cash flow"`.

Deploy geht schneller als heute Morgen, ohne IMPROVE-Schritt und mit Codex, der gleichzeitig mit dem reviewer liest. Starte eine frische Sitzung mit dem Review-Prompt und starte gleichzeitig Codex in einem zweiten Terminal mit seinem Prompt. Wenn der reviewer berichtet, schick den Prompt zum Beheben der Review-Befunde und committe mit `git commit -m "Deploy: review fixes"`. Wenn Claude Code erwähnt, dass `docs/changes/cash-flow/independent-review.md` aufgetaucht ist, während es arbeitete, ist das das Review von Codex, und es wird im nächsten Schritt gelesen. Wenn Codex `independent-review.md` geschrieben hat, schick den Codex-Korrektur-Prompt in derselben Claude-Code-Sitzung und committe mit `git commit -m "Deploy: independent review"`.

#### Die anderen mergen

Der Bereich „Money“ wird zuerst gemergt, wie oben. Merge die anderen vier in der Reihenfolge, in der sie fertig werden, jeweils mit `git merge --no-ff <branch>` im Fenster `accountable`. Bring jeden vorher in seinem Fenster auf den neuesten Stand:

```
git merge main
```

Wenn git mit Konflikten anhält, starte eine frische Sitzung und verwende denselben Prompt wie heute Morgen:

```
Merging main into this branch stopped with conflicts. Resolve each one so that both changes keep working, keeping what each side added. Leave the commits to me.
```

> Übersetzung: Das Mergen von main in diesen Branch ist mit Konflikten angehalten. Löse jeden so, dass beide Änderungen weiter funktionieren, und behalte, was jede Seite hinzugefügt hat. Überlass die Commits mir.

Dann `git add .`, `git commit --no-edit` und `npm run check:quick`, mit demselben Korrektur-Prompt, falls es fehlschlägt. Merge es dann in `main`.

### Gemeinsam abschließen

Zurück im Fenster `accountable`, auf einem eigenen Branch:

```
git checkout -b finish
```

#### Der erste Eindruck

```
Use the ui-check subagent to check every page on a fresh copy of the app with the sample data, signed in, in light and dark mode, and show me its report and the screenshots.
```

> Übersetzung: Verwende den ui-check-Subagenten, um jede Seite einer frischen Kopie der App mit den Beispieldaten zu prüfen, angemeldet, im hellen und dunklen Modus, und zeig mir seinen Bericht und die Screenshots.

Behebe, was er findet, mit demselben Korrektur-Prompt wie zuvor, und merge es dann:

```
git checkout main
git merge --no-ff finish
```

### Aufräumen

Schließe die Worktree-Fenster, dann im Fenster `accountable`:

```
git worktree remove ../accountable-quotes
git worktree remove ../accountable-invoices
git worktree remove ../accountable-bills
git worktree remove ../accountable-review
git worktree remove ../accountable-refactor
git worktree remove ../accountable-sample-story
git worktree remove ../accountable-cash-flow
git branch -d quotes invoices bills review refactor sample-story cash-flow finish
git tag -d before-erp
```
