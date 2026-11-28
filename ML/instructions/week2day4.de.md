# Anweisungen Woche 2, Tag 4

> Deutsche Übersetzung von `course/instructions/week2day4.md`. Befehle, Prompts und Issue-Texte in Codeblöcken sind im englischen Original belassen, damit du sie unverändert kopieren kannst; darunter steht jeweils eine deutsche Übersetzung.

Heute baut eine Software-Fabrik die Buchhaltungsseite von Accountable. Die Bücher kommen zuerst, weil jeder Bericht sie braucht: Sie durchlaufen die Fabrik für sich allein, und die Teamleitung mergt sie. Dann gehen vier Issues gleichzeitig an die Fabrik, eines für jeden Bericht: Gewinn- und Verlustrechnung, eine Bilanz, das Journal und Altersstruktur offener Posten. Ein fünftes, kleines Issue wandelt ein angenommenes Angebot in eine Rechnung um. Jedes Issue startet einen Agenten in der Cloud, auf GitHubs eigenen Rechnern, der es auf einem eigenen Branch durch die sechs Phasen führt und einen Pull Request öffnet. Ein zweiter Agent reviewt jeden davon, der erste behebt, was das Review gefunden hat, und die Teamleitung reviewt und mergt. Im Kurs machst du anhand meiner Checkpoints mit. Jeder Prompt und jede Datei, die ich verwendet habe, steht am Ende, falls du es lieber selbst bauen möchtest.

## Mitmachen anhand meiner Checkpoints

Meine Checkpoints sind Branches, wie meine Versionen der früheren Tage, sie sind also mit deiner Kopie des Repos mitgekommen. Im Ordner `accountable`:

### Die Bücher und die Fabrik

```
git checkout week2day4-books
```

Die Bücher waren das erste Issue der Fabrik: Lies ihren Intent mit den eigenen Entscheidungen des Agenten und ihren Plan in `docs/changes/books/`. Die Fabrik besteht aus ein paar Dateien: `.github/workflows/factory.yml` führt sie aus, `.github/workflows/merging-agent.yml`, der Merging-Agent, bringt ihre Pull Requests nach jedem Merge auf den neuesten Stand, `.github/workflows/review.yml`, der Review-Agent, reviewt jeden Pull Request, den ein Mensch öffnet, und `.github/factory/` enthält die Prompts, die dieselben sind wie in den Anweisungen der früheren Tage. Die Issues, die ich ihr gegeben habe, stehen unten unter „Die Issues“.

### Das Ende des Tages

```
git checkout week2day4-end
npm run seed
npm run dev
```

`npm run seed` bringt deine lokale Datenbank auf den neuesten Stand und spielt die Beispieldaten wieder ein, mit ihren Journalbuchungen. Es fragt vorher nach, weil es ersetzt, was in deiner lokalen Kopie ist: Tippe `yes`.

Öffne das Menü unter deinen Initialen, wo Accounting die vier Berichte auflistet: das Diagramm der Gewinn- und Verlustrechnung, den Schieberegler der Bilanz, das Journal und die Altersstruktur offener Posten. Öffne eine beliebige Ausgangs- oder Eingangsrechnung, um die Buchungen zu sehen, die sie erzeugt hat, und ein angenommenes Angebot für seinen Button Create invoice. In `docs/changes/` hat jeder Bericht seinen Intent mit den eigenen Entscheidungen des Agenten, seinen Plan, den Bericht von ui-check und das Review. Stoppe die App mit Strg+C, wenn du fertig bist.

## Optionales Extra: Claude Code Projects

In den optionalen letzten zwei Lektionen des Tages verwende ich Claude Code Projects, um Accountable Support zu bauen, ein Ticketsystem für das Support-Team hinter Accountable. Ein Koordinator übergibt jedes Feature an einen Thread, der in der Cloud läuft, und ich reviewe und merge jeden Pull Request. Es hat ein eigenes Template-Repo: [ed-donner/accountable-support](https://github.com/ed-donner/accountable-support). Erstelle deine eigene Kopie mit **Use this template** statt mit einem Fork. Jeder Schritt und die Projektanweisungen stehen in dessen [course/instructions.md](https://github.com/ed-donner/accountable-support/blob/main/course/instructions.md). Projects sind Teil von Claude Code. Wenn du einen anderen Coding-Agenten verwendest, empfehle ich, dir diese beiden Lektionen anzusehen.

## Falls du es lieber selbst bauen möchtest

Das sind die Schritte und Prompts hinter meinen Checkpoints. Sie brauchen viele Stunden Agentenzeit. Die Fabrik läuft auf GitHubs Rechnern mit deinem Claude-Abonnement, daher braucht sie einen Pro-Plan oder höher.

### Von main starten

Dein `main` enthält deinen Build von Tag 3.

Oder um auf meiner Version von Tag 3 aufzubauen – das sichert deine eigene Arbeit auf einem Branch namens `my-week2day3` und setzt dein `main` auf meinen Branch:

```
git checkout main
git branch my-week2day3
git checkout --no-track -B main origin/week2day3-end
```

### Die Fabrik einrichten

Die Dateien der Fabrik sind in meinem Checkpoint. Kopiere sie auf dein `main`:

```
git checkout origin/week2day4-books -- .github/workflows/factory.yml .github/workflows/merging-agent.yml .github/workflows/review.yml .github/factory
git commit -m "The factory"
```

Dann auf GitHub, in deinem Fork:

1. Pushe dein `main`:

   ```
   git push fork main
   ```

   Wenn du dein `main` auf meinen Branch gesetzt hast und GitHub den Push verweigert, enthält das `main` deines Forks noch deine eigene Arbeit. Sichere diese Arbeit als eigenen Branch auf GitHub und ersetze dann das `main` deines Forks:

   ```
   git push fork my-week2day3
   git push --force fork main
   ```

2. Öffne den Tab Actions. Wenn GitHub fragt, aktiviere Workflows, wie in Woche 1, Tag 4.
3. Erstelle ein Token für die Fabrik, in einem Terminal: `claude setup-token`. Es meldet sich über deinen Browser an und gibt ein Token aus, das ein Jahr gilt.
4. Öffne in deinem Fork auf GitHub Settings, dann Secrets and variables, dann Actions, und füge ein Repository-Secret namens `CLAUDE_CODE_OAUTH_TOKEN` mit dem Token als Wert hinzu.
5. Öffne in Settings den Punkt Actions, dann General, hake unter Workflow permissions „Allow GitHub Actions to create and approve pull requests“ an und klicke auf Save. Die Fabrik öffnet ihre Pull Requests als GitHub Actions.
6. Öffne den Tab Issues, aktiviere Issues in Settings, falls sie deaktiviert sind, und füge ein Label namens `factory` hinzu.

### main vorbereiten: die Bücher, über die Fabrik

Jeder Bericht braucht die Bücher, daher gehen sie zuerst an die Fabrik, für sich allein. Der Intent der Bücher deckt auch ab, was die vier Berichte gemeinsam nutzen, damit nicht jeder es auf seine eigene Weise baut: das Menü Accounting mit einem Platz für jeden Bericht und die Abfragen des Backends zu Salden und Buchungen.

Öffne ein Issue mit dem Titel `Books` und dem folgenden Intent als Text und füge das Label `factory` hinzu. Die Checkliste im Issue hakt die Phasen ab, während die Fabrik arbeitet. Wenn sein Pull Request bereit ist, reviewe und merge ihn wie unten unter „Reviewen und mergen“, bevor du die anderen Issues öffnest.

````
# Intent: the books

## Problem

Accountable records invoices, payments and bills, but it keeps no books. Nobody can see whether the business is making a profit, what it owns and owes on a given day, or check that the figures add up the way an accountant would.

## Proposed outcome

Accountable keeps double-entry books in the background. Every event that moves money posts a journal entry: issuing or voiding an invoice, recording or deleting a payment, adding, changing or deleting a bill, marking a bill paid or unpaid, and the opening cash balance in Settings. The records that already exist get their entries too, so the books are complete from the first day.

A new Accounting section in the menu has four pages for the reports to come: Profit and loss, Balance sheet, Journal and Aged balances. For now each says the report is coming soon. The backend gives those reports what they'll need: any account's balance on a given date, each account's totals month by month, and the entries behind any figure, each linking to the invoice, payment or bill it came from.

## Constraints

- A fixed chart of accounts: Cash, Receivable, Payable, Tax payable, Owner's equity, Revenue, and one expense account for each bill category (Software, Contractors, Travel, Office, Marketing and Other).
- Issuing an invoice debits Receivable with its total, and credits Revenue with its subtotal and Tax payable with its tax, on the issue date. A payment debits Cash and credits Receivable, on the payment date.
- A bill debits the expense account for its category with its total, tax included, and credits Payable, on the bill date. Tax on a bill counts as part of the expense, since Accountable doesn't claim tax back. Marking a bill paid debits Payable and credits Cash, on the date it was paid.
- The opening balance in Settings debits Cash and credits Owner's equity, on its date.
- Every entry balances: its debits equal its credits, to the cent. Amounts are whole cents.
- Entries are never changed or deleted. When something is voided, deleted, changed or undone, a reversing entry cancels the old one, dated the same as the entry it reverses, and a changed bill or opening balance then posts a new entry. That way every month's figures still match the records.
- An entry is posted in the same database transaction as the change that causes it, so a record never exists without its entry, or an entry without its record.
- Each entry records which record it came from, what kind of event it was, and who made the change.
- The four checks below run in their own test file, backend/tests/test_books_checks.py, which no later change may edit: every entry balances; the books as a whole balance; Receivable equals what the issued invoices say is still owed; Payable equals the total of the unpaid bills.
- The Accounting pages follow the app's design, in light and dark mode, and each placeholder says plainly what the page will show.
- Every unit test, old and new, runs in under a second on this computer, because CI runs on a much slower machine.
- No new dependencies unless the plan makes the case for one.

## Not in this change

- The reports themselves.
- Entering journal entries by hand, or changing the chart of accounts.
- Closing a year, tax returns, or claiming tax back on bills.
- Bank accounts or reconciling with a bank statement.

## Success criteria

1. npm run check passes.
2. Every invoice issued, payment, void, bill, bill paid and opening balance has exactly the entries above, and a reversal cancels its entry exactly.
3. Receivable matches the invoices, Payable matches the bills, and the books balance, on the sample data and after every kind of change.
4. On a fresh copy with the sample data, the ledger's Cash today equals the cash balance the dashboard's cash flow chart shows for today.
5. The Accounting section appears in the menu with its four pages, each saying what's coming.
````

> Übersetzung:
>
> **Intent: die Bücher**
>
> **Problem:** Accountable erfasst Ausgangsrechnungen, Zahlungen und Eingangsrechnungen, führt aber keine Bücher. Niemand kann sehen, ob das Unternehmen Gewinn macht, was es an einem bestimmten Tag besitzt und schuldet, oder prüfen, ob die Zahlen so aufgehen, wie ein Buchhalter es erwarten würde.
>
> **Angestrebtes Ergebnis:** Accountable führt im Hintergrund eine doppelte Buchführung. Jedes Ereignis, das Geld bewegt, erzeugt eine Journalbuchung: Ausstellen oder Stornieren einer Rechnung, Erfassen oder Löschen einer Zahlung, Hinzufügen, Ändern oder Löschen einer Eingangsrechnung, Markieren einer Eingangsrechnung als bezahlt oder unbezahlt und der Anfangskassenbestand in Settings. Die bereits vorhandenen Datensätze bekommen ebenfalls ihre Buchungen, sodass die Bücher vom ersten Tag an vollständig sind.
>
> Ein neuer Bereich Accounting im Menü hat vier Seiten für die kommenden Berichte: Profit and loss, Balance sheet, Journal und Aged balances. Vorerst sagt jede, dass der Bericht bald kommt. Das Backend liefert diesen Berichten, was sie brauchen werden: den Saldo jedes Kontos an einem bestimmten Datum, die Summen jedes Kontos Monat für Monat und die Buchungen hinter jeder Zahl, jeweils mit Link zur Rechnung oder Zahlung, aus der sie stammen.
>
> **Einschränkungen:**
>
> - Ein fester Kontenplan: Cash (Kasse), Receivable (Forderungen), Payable (Verbindlichkeiten), Tax payable (Steuerverbindlichkeiten), Owner's equity (Eigenkapital), Revenue (Erlöse) und ein Aufwandskonto für jede Kategorie von Eingangsrechnungen (Software, Contractors, Travel, Office, Marketing und Other).
> - Das Ausstellen einer Rechnung bucht Receivable im Soll mit ihrer Gesamtsumme und Revenue im Haben mit ihrer Zwischensumme sowie Tax payable mit ihrer Steuer, zum Ausstellungsdatum. Eine Zahlung bucht Cash im Soll und Receivable im Haben, zum Zahlungsdatum.
> - Eine Eingangsrechnung bucht das Aufwandskonto ihrer Kategorie im Soll mit ihrer Gesamtsumme inklusive Steuer und Payable im Haben, zum Rechnungsdatum. Die Steuer auf einer Eingangsrechnung zählt als Teil des Aufwands, da Accountable keine Vorsteuer zurückfordert. Das Markieren als bezahlt bucht Payable im Soll und Cash im Haben, zum Datum der Bezahlung.
> - Der Anfangsbestand in Settings bucht Cash im Soll und Owner's equity im Haben, zu seinem Datum.
> - Jede Buchung ist ausgeglichen: Soll gleich Haben, auf den Cent genau. Beträge sind ganze Cent.
> - Buchungen werden nie geändert oder gelöscht. Wenn etwas storniert, gelöscht, geändert oder rückgängig gemacht wird, hebt eine Stornobuchung die alte auf, mit demselben Datum wie die stornierte Buchung, und eine geänderte Eingangsrechnung oder ein geänderter Anfangsbestand erzeugt dann eine neue Buchung. So stimmen die Zahlen jedes Monats weiterhin mit den Datensätzen überein.
> - Eine Buchung wird in derselben Datenbanktransaktion erzeugt wie die Änderung, die sie verursacht, sodass es nie einen Datensatz ohne seine Buchung oder eine Buchung ohne ihren Datensatz gibt.
> - Jede Buchung hält fest, aus welchem Datensatz sie stammt, welche Art von Ereignis es war und wer die Änderung vorgenommen hat.
> - Die vier folgenden Prüfungen laufen in einer eigenen Testdatei, backend/tests/test_books_checks.py, die keine spätere Änderung bearbeiten darf: Jede Buchung ist ausgeglichen; die Bücher als Ganzes sind ausgeglichen; Receivable entspricht dem, was laut den ausgestellten Rechnungen noch offen ist; Payable entspricht der Summe der unbezahlten Eingangsrechnungen.
> - Die Accounting-Seiten folgen dem Design der App, im hellen und dunklen Modus, und jeder Platzhalter sagt klar, was die Seite zeigen wird.
> - Jeder Unit-Test, alt und neu, läuft auf diesem Computer in unter einer Sekunde, weil CI auf einem viel langsameren Rechner läuft.
> - Keine neuen Abhängigkeiten, es sei denn, der Plan begründet eine.
>
> **Nicht Teil dieser Änderung:**
>
> - Die Berichte selbst.
> - Journalbuchungen von Hand eingeben oder den Kontenplan ändern.
> - Jahresabschluss, Steuererklärungen oder Vorsteuerabzug bei Eingangsrechnungen.
> - Bankkonten oder Abgleich mit einem Kontoauszug.
>
> **Erfolgskriterien:**
>
> 1. npm run check läuft durch.
> 2. Jede ausgestellte Rechnung, Zahlung, Stornierung, Eingangsrechnung, bezahlte Eingangsrechnung und jeder Anfangsbestand hat genau die obigen Buchungen, und eine Stornobuchung hebt ihre Buchung exakt auf.
> 3. Receivable stimmt mit den Rechnungen überein, Payable mit den Eingangsrechnungen, und die Bücher sind ausgeglichen, mit den Beispieldaten und nach jeder Art von Änderung.
> 4. In einer frischen Kopie mit den Beispieldaten entspricht der heutige Cash-Saldo im Hauptbuch dem Kassenbestand, den das Cashflow-Diagramm im Dashboard für heute zeigt.
> 5. Der Bereich Accounting erscheint im Menü mit seinen vier Seiten, die jeweils sagen, was kommt.

### Die Issues

Öffne für jede der folgenden Änderungen ein Issue, mit dem angegebenen Titel und dem Intent als Text. Wähle dann in der Issue-Liste alle aus und füge allen auf einmal das Label `factory` hinzu. Jedes Label startet einen eigenen Lauf der Fabrik: Beobachte sie im Tab Actions, und die Checkliste in jedem Issue hakt die Phasen ab.

#### Profit and loss (Gewinn- und Verlustrechnung)

````
# Intent: profit and loss

## Problem

The dashboard shows sales and cash, but nobody can see whether the business is making a profit, or where its money goes.

## Proposed outcome

The Profit and loss page under Accounting opens with a chart of the last 12 months: revenue as one bar each month, expenses beside it stacked by category in each category's color, and a bold line for the profit. Below the chart, the statement for a chosen period: revenue, each expense category, total expenses, profit, and the profit margin as a percentage. A switch picks a month, a quarter or a year, with arrows to step back through earlier periods, and each figure shows its change from the period before. Clicking any figure, in the chart or the statement, opens the entries behind it, each linking to its invoice or bill.

## Constraints

- Every figure comes from the books, never worked out again from the invoices and bills.
- Revenue counts when an invoice is issued, and expenses on the bill date, so the page explains in one line that profit isn't the same as cash.
- The expense categories use the same colors as the spending chart in the dashboard's Money section.
- The chart matches the dashboard's other charts: the same chart library, the brand's colors in light and dark mode, and the same tooltips.
- A change from a period with nothing in it shows as new, never as a percentage, and nothing divides by zero.
- Every unit test, old and new, runs in under a second on this computer, because CI runs on a much slower machine.
- No new dependencies unless the plan makes the case for one.

## Not in this change

- Budgets, or comparing against a budget.
- A cash basis view.
- Exporting or printing the statement.

## Success criteria

1. npm run check passes.
2. Each month's revenue and expenses match the books' entries for that month exactly, and the statement adds up.
3. Clicking a figure lists exactly the entries behind it.
4. The month, quarter and year switches and the arrows show the right periods, with the right changes from the period before.
5. On a fresh copy with the sample data, the chart shows a full year and the page looks like it belongs in the app.
````

> Übersetzung:
>
> **Intent: Gewinn- und Verlustrechnung**
>
> **Problem:** Das Dashboard zeigt Umsätze und Kasse, aber niemand kann sehen, ob das Unternehmen Gewinn macht oder wohin sein Geld geht.
>
> **Angestrebtes Ergebnis:** Die Seite Profit and loss unter Accounting öffnet mit einem Diagramm der letzten 12 Monate: Erlöse als ein Balken pro Monat, daneben die Aufwände nach Kategorie gestapelt in der Farbe jeder Kategorie, und eine fette Linie für den Gewinn. Unter dem Diagramm die Aufstellung für einen gewählten Zeitraum: Erlöse, jede Aufwandskategorie, Gesamtaufwand, Gewinn und die Gewinnmarge in Prozent. Ein Schalter wählt Monat, Quartal oder Jahr, mit Pfeilen, um durch frühere Zeiträume zurückzublättern, und jede Zahl zeigt ihre Veränderung gegenüber dem Vorzeitraum. Ein Klick auf eine beliebige Zahl, im Diagramm oder in der Aufstellung, öffnet die Buchungen dahinter, jeweils mit Link zur Rechnung.
>
> **Einschränkungen:**
>
> - Jede Zahl kommt aus den Büchern, nie erneut aus den Rechnungen berechnet.
> - Erlöse zählen beim Ausstellen einer Rechnung und Aufwände zum Rechnungsdatum der Eingangsrechnung, daher erklärt die Seite in einer Zeile, dass Gewinn nicht dasselbe ist wie Kasse.
> - Die Aufwandskategorien verwenden dieselben Farben wie das Ausgabendiagramm im Bereich „Money“ des Dashboards.
> - Das Diagramm passt zu den anderen Diagrammen des Dashboards: dieselbe Diagrammbibliothek, die Markenfarben im hellen und dunklen Modus und dieselben Tooltips.
> - Eine Veränderung gegenüber einem Zeitraum ohne Inhalt wird als neu angezeigt, nie als Prozentsatz, und nichts wird durch null geteilt.
> - Jeder Unit-Test, alt und neu, läuft auf diesem Computer in unter einer Sekunde, weil CI auf einem viel langsameren Rechner läuft.
> - Keine neuen Abhängigkeiten, es sei denn, der Plan begründet eine.
>
> **Nicht Teil dieser Änderung:** Budgets oder Vergleich mit einem Budget; eine Ansicht auf Zahlungsbasis (Einnahmen-Überschuss); Exportieren oder Drucken der Aufstellung.
>
> **Erfolgskriterien:**
>
> 1. npm run check läuft durch.
> 2. Erlöse und Aufwände jedes Monats stimmen exakt mit den Buchungen dieses Monats überein, und die Aufstellung geht auf.
> 3. Ein Klick auf eine Zahl listet genau die Buchungen dahinter auf.
> 4. Die Schalter für Monat, Quartal und Jahr und die Pfeile zeigen die richtigen Zeiträume, mit den richtigen Veränderungen gegenüber dem Vorzeitraum.
> 5. In einer frischen Kopie mit den Beispieldaten zeigt das Diagramm ein volles Jahr, und die Seite sieht aus, als gehöre sie in die App.

#### Balance sheet (Bilanz)

````
# Intent: balance sheet

## Problem

Nobody can see what the business owns and what it owes on a given day, or see for themselves that the books balance.

## Proposed outcome

The Balance sheet page under Accounting shows two columns side by side. On the left, what the business owns: Cash and Receivable. On the right, what it owes and what belongs to the owner: Payable, Tax payable, Owner's equity and the profit to date. Each column's total sits at the bottom, with a clear mark when the two are equal. Above the columns, two stacked bars of the same height, one for each side, are made of the accounts in their own colors. A slider runs across the last 12 months, stopping at each month's end and at today. Moving it redraws the bars and the figures for that date, so you can watch the business change month by month and stay balanced. Clicking any figure opens the entries behind it, up to that date.

## Constraints

- Every figure comes from the books, as they stood at the end of the chosen date.
- The profit to date is all revenue less all expenses up to that date, since the books are never closed.
- If the two sides ever differ, the page says so plainly, with the difference, rather than hiding it.
- The slider works with the keyboard as well as the mouse.
- The bars match the dashboard's charts: the same chart library, the brand's colors in light and dark mode, and the same tooltips.
- Every unit test, old and new, runs in under a second on this computer, because CI runs on a much slower machine.
- No new dependencies unless the plan makes the case for one.

## Not in this change

- Comparing two dates side by side.
- Financial ratios.
- Exporting or printing the statement.

## Success criteria

1. npm run check passes.
2. For every date on the slider, each account's figure matches its balance in the books on that date, and the two sides are equal.
3. Clicking a figure lists exactly the entries behind it up to that date.
4. On a fresh copy with the sample data, the bars and columns are full for every month and the page looks like it belongs in the app.
````

> Übersetzung:
>
> **Intent: Bilanz**
>
> **Problem:** Niemand kann sehen, was das Unternehmen an einem bestimmten Tag besitzt und schuldet, oder selbst sehen, dass die Bücher ausgeglichen sind.
>
> **Angestrebtes Ergebnis:** Die Seite Balance sheet unter Accounting zeigt zwei Spalten nebeneinander. Links, was das Unternehmen besitzt: Cash und Receivable. Rechts, was es schuldet und was dem Eigentümer gehört: Payable, Tax payable, Owner's equity und der bisherige Gewinn. Die Summe jeder Spalte steht unten, mit einer deutlichen Markierung, wenn beide gleich sind. Über den Spalten bestehen zwei gestapelte Balken gleicher Höhe, einer pro Seite, aus den Konten in ihren eigenen Farben. Ein Schieberegler läuft über die letzten 12 Monate und hält an jedem Monatsende und bei heute. Wenn man ihn bewegt, werden Balken und Zahlen für dieses Datum neu gezeichnet, sodass man zusehen kann, wie sich das Unternehmen Monat für Monat verändert und ausgeglichen bleibt. Ein Klick auf eine beliebige Zahl öffnet die Buchungen dahinter bis zu diesem Datum.
>
> **Einschränkungen:**
>
> - Jede Zahl kommt aus den Büchern, wie sie am Ende des gewählten Datums standen.
> - Der bisherige Gewinn ist alle Erlöse minus alle Aufwände bis zu diesem Datum, da die Bücher nie abgeschlossen werden.
> - Wenn die beiden Seiten je voneinander abweichen, sagt die Seite das klar, mit der Differenz, statt es zu verbergen.
> - Der Schieberegler funktioniert mit der Tastatur ebenso wie mit der Maus.
> - Die Balken passen zu den Diagrammen des Dashboards: dieselbe Diagrammbibliothek, die Markenfarben im hellen und dunklen Modus und dieselben Tooltips.
> - Jeder Unit-Test, alt und neu, läuft auf diesem Computer in unter einer Sekunde, weil CI auf einem viel langsameren Rechner läuft.
> - Keine neuen Abhängigkeiten, es sei denn, der Plan begründet eine.
>
> **Nicht Teil dieser Änderung:** zwei Daten nebeneinander vergleichen; Finanzkennzahlen; Exportieren oder Drucken der Aufstellung.
>
> **Erfolgskriterien:**
>
> 1. npm run check läuft durch.
> 2. Für jedes Datum auf dem Schieberegler stimmt die Zahl jedes Kontos mit seinem Saldo in den Büchern an diesem Datum überein, und die beiden Seiten sind gleich.
> 3. Ein Klick auf eine Zahl listet genau die Buchungen dahinter bis zu diesem Datum auf.
> 4. In einer frischen Kopie mit den Beispieldaten sind Balken und Spalten für jeden Monat gefüllt, und die Seite sieht aus, als gehöre sie in die App.

#### Journal

````
# Intent: the journal

## Problem

The books are hidden. Nobody can see the entries an invoice or a bill made, or follow an account's balance over time.

## Proposed outcome

Every invoice, payment and bill shows an Accounting panel with the entries it made: each line's account, debit and credit, with reversals marked. The Journal page under Accounting lists every entry, newest first, with filters for the account and the dates, and a search by description or document number, each entry linking to the record it came from. Clicking an account anywhere opens its ledger: a chart of its balance over the last 12 months, and every line that touched it with a running balance.

## Constraints

- Everything here is read only. Entries can't be changed from these pages.
- Debits and credits are shown the way an accountant expects: in two columns, with each entry's totals equal.
- The Journal and each ledger stay quick with every entry in the sample data, and load more as you scroll or page.
- The chart matches the dashboard's other charts: the same chart library, the brand's colors in light and dark mode, and the same tooltips.
- Every unit test, old and new, runs in under a second on this computer, because CI runs on a much slower machine.
- No new dependencies unless the plan makes the case for one.

## Not in this change

- Entering or editing journal entries.
- Exporting the journal.

## Success criteria

1. npm run check passes.
2. The Accounting panel on an invoice, a payment or a bill shows exactly the entries it made, reversals included.
3. Each ledger's running balance ends at the account's balance in the books.
4. The filters and search find the right entries.
5. On a fresh copy with the sample data, the Journal, the ledgers and the panels are full and look like they belong in the app.
````

> Übersetzung:
>
> **Intent: das Journal**
>
> **Problem:** Die Bücher sind verborgen. Niemand kann die Buchungen sehen, die eine Ausgangs- oder Eingangsrechnung erzeugt hat, oder den Saldo eines Kontos über die Zeit verfolgen.
>
> **Angestrebtes Ergebnis:** Jede Ausgangsrechnung, Zahlung und Eingangsrechnung zeigt ein Panel Accounting mit den Buchungen, die sie erzeugt hat: Konto, Soll und Haben jeder Zeile, mit markierten Stornobuchungen. Die Seite Journal unter Accounting listet jede Buchung auf, die neueste zuerst, mit Filtern für Konto und Datum und einer Suche nach Beschreibung oder Belegnummer, jede Buchung mit Link zu dem Datensatz, aus dem sie stammt. Ein Klick auf ein Konto, egal wo, öffnet sein Hauptbuch: ein Diagramm seines Saldos über die letzten 12 Monate und jede Zeile, die es berührt hat, mit laufendem Saldo.
>
> **Einschränkungen:**
>
> - Alles hier ist schreibgeschützt. Buchungen können von diesen Seiten aus nicht geändert werden.
> - Soll und Haben werden so angezeigt, wie ein Buchhalter es erwartet: in zwei Spalten, wobei die Summen jeder Buchung gleich sind.
> - Das Journal und jedes Hauptbuch bleiben mit allen Buchungen der Beispieldaten schnell und laden beim Scrollen oder Blättern mehr nach.
> - Das Diagramm passt zu den anderen Diagrammen des Dashboards: dieselbe Diagrammbibliothek, die Markenfarben im hellen und dunklen Modus und dieselben Tooltips.
> - Jeder Unit-Test, alt und neu, läuft auf diesem Computer in unter einer Sekunde, weil CI auf einem viel langsameren Rechner läuft.
> - Keine neuen Abhängigkeiten, es sei denn, der Plan begründet eine.
>
> **Nicht Teil dieser Änderung:** Journalbuchungen eingeben oder bearbeiten; das Journal exportieren.
>
> **Erfolgskriterien:**
>
> 1. npm run check läuft durch.
> 2. Das Panel Accounting einer Ausgangsrechnung, Zahlung oder Eingangsrechnung zeigt genau die Buchungen, die sie erzeugt hat, einschließlich Stornobuchungen.
> 3. Der laufende Saldo jedes Hauptbuchs endet beim Saldo des Kontos in den Büchern.
> 4. Die Filter und die Suche finden die richtigen Buchungen.
> 5. In einer frischen Kopie mit den Beispieldaten sind das Journal, die Hauptbücher und die Panels gefüllt und sehen aus, als gehörten sie in die App.

#### Aged balances (Altersstruktur offener Posten)

````
# Intent: aged balances

## Problem

The dashboard shows how much is overdue in total, but not who owes it or for how long. The same goes for what we owe our suppliers.

## Proposed outcome

The Aged balances page under Accounting has two views: what customers owe us, and what we owe suppliers. Each lists the organizations with money outstanding, splitting what each owes into not yet due, 1 to 30, 31 to 60, 61 to 90 and over 90 days past due. Each organization has a horizontal bar made of those parts, in colors that go from calm to alarming, and the list starts with whoever has the oldest money outstanding. A totals row sits at the bottom. Clicking an organization shows its open invoices or bills, and a date picker shows the balances as they stood on an earlier day.

## Constraints

- Money is aged by its due date.
- The totals agree with the books: what customers owe equals Receivable, and what we owe equals Payable, on the chosen date.
- The parts use the same colors as the overdue chart in the dashboard's Money section.
- The bars match the dashboard's charts: the same chart library, the brand's colors in light and dark mode, and the same tooltips.
- Every unit test, old and new, runs in under a second on this computer, because CI runs on a much slower machine.
- No new dependencies unless the plan makes the case for one.

## Not in this change

- Sending statements or reminders.
- Exporting or printing the report.

## Success criteria

1. npm run check passes.
2. Each organization's parts add up to what it owes, and the totals equal Receivable and Payable in the books on the chosen date.
3. Tests with fixed dates prove which part each invoice and bill falls in, including on the boundary days.
4. On a fresh copy with the sample data, both views have customers and suppliers in every part and the page looks like it belongs in the app.
````

> Übersetzung:
>
> **Intent: Altersstruktur offener Posten**
>
> **Problem:** Das Dashboard zeigt, wie viel insgesamt überfällig ist, aber nicht, wer es schuldet oder seit wann. Dasselbe gilt für das, was wir unseren Lieferanten schulden.
>
> **Angestrebtes Ergebnis:** Die Seite Aged balances unter Accounting hat zwei Ansichten: was Kunden uns schulden und was wir Lieferanten schulden. Jede listet die Organisationen mit offenen Beträgen auf und teilt, was jede schuldet, auf in noch nicht fällig, 1 bis 30, 31 bis 60, 61 bis 90 und über 90 Tage überfällig. Jede Organisation hat einen waagerechten Balken aus diesen Teilen, in Farben, die von ruhig bis alarmierend reichen, und die Liste beginnt mit dem, der die ältesten offenen Beträge hat. Unten steht eine Summenzeile. Ein Klick auf eine Organisation zeigt ihre offenen Rechnungen, und eine Datumsauswahl zeigt die Salden, wie sie an einem früheren Tag standen.
>
> **Einschränkungen:**
>
> - Beträge werden nach ihrem Fälligkeitsdatum eingeordnet.
> - Die Summen stimmen mit den Büchern überein: Was Kunden schulden, entspricht Receivable, und was wir schulden, entspricht Payable, zum gewählten Datum.
> - Die Teile verwenden dieselben Farben wie das Überfälligkeitsdiagramm im Bereich „Money“ des Dashboards.
> - Die Balken passen zu den Diagrammen des Dashboards: dieselbe Diagrammbibliothek, die Markenfarben im hellen und dunklen Modus und dieselben Tooltips.
> - Jeder Unit-Test, alt und neu, läuft auf diesem Computer in unter einer Sekunde, weil CI auf einem viel langsameren Rechner läuft.
> - Keine neuen Abhängigkeiten, es sei denn, der Plan begründet eine.
>
> **Nicht Teil dieser Änderung:** Kontoauszüge oder Mahnungen versenden; den Bericht exportieren oder drucken.
>
> **Erfolgskriterien:**
>
> 1. npm run check läuft durch.
> 2. Die Teile jeder Organisation summieren sich zu dem, was sie schuldet, und die Summen entsprechen Receivable und Payable in den Büchern zum gewählten Datum.
> 3. Tests mit festen Daten beweisen, in welchen Teil jede Rechnung fällt, auch an den Grenztagen.
> 4. In einer frischen Kopie mit den Beispieldaten haben beide Ansichten Kunden und Lieferanten in jedem Teil, und die Seite sieht aus, als gehöre sie in die App.

#### Quote to invoice (Angebot zu Rechnung)

Im Video habe ich dieses stattdessen von meinem Handy aus mit Claude Code im Web gestartet. Die Fabrik baut es genauso gut.

````
# Intent: quote to invoice

## Problem

When a customer accepts a quote, someone has to type its lines again into a new invoice, which is slow and invites mistakes.

## Proposed outcome

An accepted quote has a Create invoice button. It makes a draft invoice on the quote's deal with the quote's lines, quantities, prices and Bill to, and opens it. The quote then links to its invoice, and the invoice links back to the quote.

## Constraints

- Only an accepted quote can make an invoice, and only one. After that the button opens the invoice.
- The invoice is an ordinary draft that can be changed until it's issued.
- The lines keep the quote's prices, even if a product's price has changed since.
- The tax comes from Settings, as on every invoice. If the rate has changed since the quote, the draft says so.
- The sample invoices that match an accepted quote are linked to it.
- Every unit test, old and new, runs in under a second on this computer, because CI runs on a much slower machine.
- No new dependencies unless the plan makes the case for one.

## Not in this change

- Invoicing part of a quote, or a deposit.
- One invoice for several quotes.

## Success criteria

1. npm run check passes.
2. The invoice's lines, quantities and prices match the quote's exactly.
3. A second invoice from the same quote is refused, through the page or the API.
4. The quote and the invoice link to each other.
````

> Übersetzung:
>
> **Intent: Angebot zu Rechnung**
>
> **Problem:** Wenn ein Kunde ein Angebot annimmt, muss jemand dessen Zeilen erneut in eine neue Rechnung eintippen, was langsam ist und Fehler begünstigt.
>
> **Angestrebtes Ergebnis:** Ein angenommenes Angebot hat einen Button Create invoice. Er erstellt einen Rechnungsentwurf beim Deal des Angebots mit dessen Zeilen, Mengen, Preisen und Rechnungsempfänger (Bill to) und öffnet ihn. Das Angebot verlinkt dann auf seine Rechnung, und die Rechnung verlinkt zurück auf das Angebot.
>
> **Einschränkungen:**
>
> - Nur ein angenommenes Angebot kann eine Rechnung erzeugen, und nur eine. Danach öffnet der Button die Rechnung.
> - Die Rechnung ist ein gewöhnlicher Entwurf, der bis zum Ausstellen geändert werden kann.
> - Die Zeilen behalten die Preise des Angebots, selbst wenn sich der Preis eines Produkts seitdem geändert hat.
> - Die Steuer kommt aus Settings, wie bei jeder Rechnung. Wenn sich der Satz seit dem Angebot geändert hat, weist der Entwurf darauf hin.
> - Die Beispielrechnungen, die zu einem angenommenen Angebot passen, sind mit ihm verknüpft.
> - Jeder Unit-Test, alt und neu, läuft auf diesem Computer in unter einer Sekunde, weil CI auf einem viel langsameren Rechner läuft.
> - Keine neuen Abhängigkeiten, es sei denn, der Plan begründet eine.
>
> **Nicht Teil dieser Änderung:** einen Teil eines Angebots oder eine Anzahlung in Rechnung stellen; eine Rechnung für mehrere Angebote.
>
> **Erfolgskriterien:**
>
> 1. npm run check läuft durch.
> 2. Zeilen, Mengen und Preise der Rechnung stimmen exakt mit denen des Angebots überein.
> 3. Eine zweite Rechnung aus demselben Angebot wird abgelehnt, über die Seite oder die API.
> 4. Angebot und Rechnung verlinken aufeinander.

### Reviewen und mergen

Jeder Pull Request öffnet sich als Entwurf, während die Fabrik arbeitet, und wird bereit, sobald die Korrekturen aus dem Review drin sind. Lies dann als Teamleitung die Änderung und das Review und führe die vollständigen Prüfungen auf deinem Computer aus, bevor du ihn mergst:

```
git fetch fork
git checkout <the pull request's branch>
npm run check
```

Die Fabrik führt `npm run check:quick` aus, das die End-to-End-Tests überspringt. In meinem Durchlauf scheiterten acht der End-to-End-Tests, die die Fabrik geschrieben hatte, auf meinem Computer, alles Fehler in den Tests, und ich habe sie vor dem Mergen behoben. Merge ihn dann auf GitHub. Nach jedem Merge bringt der Merging-Agent die anderen mit `main` auf den neuesten Stand, löst etwaige Konflikte und führt die Prüfungen erneut aus, also merge den nächsten erst, wenn er fertig ist.

Bring dann dein lokales `main` auf den neuesten Stand:

```
git checkout main
git pull fork main
npm run seed
npm run dev
```
