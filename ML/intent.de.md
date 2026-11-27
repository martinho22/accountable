# Intent: das Accountable-MVP

## Problem

Ein kleines Unternehmen verwaltet seine Kunden und Verkäufe in Tabellen, Posteingängen und in den Köpfen der Leute. Niemand kann auf einen Blick sehen, mit welchen Firmen wir zusammenarbeiten, wer unsere Ansprechpartner sind, was in der Sales-Pipeline steckt, was zuletzt mit einem Kunden passiert ist oder was als Nächstes zu tun ist.

## Angestrebtes Ergebnis

Accountable ist ein Business-Management-System: ein Vertriebs-CRM, das zu einem vollständigen Business OS inklusive ERP heranwachsen wird. Diese erste Version, das MVP, ist ein vollständiges Vertriebs-CRM für eine Person, das auf dem eigenen Computer läuft. Man kann es sich als privates Salesforce vorstellen, das die alltäglichen CRM-Grundlagen wirklich gut beherrscht. Es soll sich scharf, modern und professionell anfühlen und eine Freude in der Bedienung sein.

### Fünf Bereiche

- **Dashboard**, die Startseite: wie der Vertrieb läuft, auf einen Blick. Gewonnene Deals und gewonnener Umsatz Monat für Monat, die offene Pipeline und ihr erwarteter Umsatz (Wert jedes Deals mal seine Abschlusswahrscheinlichkeit), ein Verkaufstrichter, der zeigt, wie viel Wert jede Phase erreicht, aktuelle Aktivitäten sowie die anstehenden oder überfälligen Follow-ups. Es soll optisch beeindruckend sein, mit mindestens einem Liniendiagramm, einem Balkendiagramm und einer Visualisierung der Pipeline. Welche Kennzahlen jedes davon zeigt und wie, entscheidet der Designer.
- **Organisationen**: die Firmen, mit denen wir Geschäfte machen. Beim Öffnen sieht man ihre Kontakte und Deals.
- **Kontakte**: die Personen, mit denen wir zu tun haben, einschließlich Leads und Kunden, mit einem Filter nach Status. Beim Öffnen sieht man ihre Organisation und eine Zeitleiste von allem, was mit ihnen passiert ist.
- **Deals**: die potenziellen Verkäufe, jeweils mit Phase, Wert und Abschlussdatum. Beim Öffnen sieht man die Details und die Zeitleiste. Ein Deal, der nach seinem erwarteten Abschlussdatum noch offen ist, fällt auf – in der Tabelle und auf seiner Pipeline-Karte.
- **Pipeline**: die Deals als Karten auf einem Board, eine Spalte pro Phase. Eine Karte in eine andere Spalte ziehen ändert die Phase des Deals, innerhalb einer Spalte ziehen ändert ihre Position; eine Karte kann an beliebiger Stelle in einer Spalte abgelegt werden und bleibt dort. Ein neuer Deal kann direkt in einer Spalte angelegt werden, und zwar in dieser Phase. Das Board zeigt den Gesamtwert und den erwarteten Umsatz der noch offenen Deals, jede Spalte zeigt ihre eigenen Werte, und die Zahlen ändern sich, sobald eine Karte bewegt wird.

Jede Tabelle hat ein Suchfeld, per Klick auf die Spaltenüberschrift sortierbare Spalten, eine Möglichkeit, einen neuen Datensatz anzulegen, sowie Bearbeiten und Löschen in jeder Zeile. So legen wir einen neuen Deal, einen neuen Lead oder einen neuen Kunden an. Beim Löschen wird zuerst nachgefragt, und es wird gesagt, was mit den verknüpften Datensätzen des zu löschenden Datensatzes geschieht.

Von jedem Kontakt und jedem Deal aus kann man eine Aktivität (Notiz, Anruf oder E-Mail) protokollieren und ihr ein Follow-up-Datum geben. Ein Follow-up erscheint auf dem Dashboard als Aufgabe, bis es als erledigt markiert wird. Aktivitäten können ebenfalls bearbeitet und gelöscht werden. Wenn ein Deal in eine andere Phase wechselt, auch zu Won oder Lost, erscheint von selbst ein Eintrag wie „Moved from Proposal to Negotiation" in seiner Zeitleiste und in den aktuellen Aktivitäten des Dashboards.

### Vier Arten von Datensätzen

- **Organisation**: eine Firma, mit der wir Geschäfte machen. Name, Website, Branche und Notizen. Eine Organisation hat viele Kontakte und viele Deals.
- **Kontakt**: eine Person, mit der wir zu tun haben. Name, E-Mail, Telefon, Berufsbezeichnung, die Organisation, zu der sie gehört, und ein Status (Lead, Qualified oder Customer). Ein Lead ist ein Kontakt mit dem Status Lead, es gibt also keine separate Lead-Liste.
- **Deal**: ein potenzieller Verkauf. Name, die Organisation und der Hauptkontakt, mit dem er geführt wird, seine Phase (New, Qualified, Proposal, Negotiation, Won oder Lost), sein Wert in US-Dollar, seine Abschlusswahrscheinlichkeit und sein erwartetes bzw. tatsächliches Abschlussdatum. Jede Phase hat eine übliche Abschlusswahrscheinlichkeit, und ein Deal übernimmt die Wahrscheinlichkeit seiner neuen Phase, wenn er wechselt; eine von Hand gesetzte Wahrscheinlichkeit bleibt erhalten, bis sich die Phase ändert.
- **Aktivität**: etwas, das mit einem Kontakt oder Deal passiert ist oder passieren muss. Typ (Notiz, Anruf oder E-Mail), der zugehörige Kontakt oder Deal, eine Beschreibung und der Zeitpunkt, wann es stattgefunden hat, sowie optional ein Follow-up-Datum und ob es erledigt ist.

### Beispieldaten

Accountable wird mit realistischen Beispieldaten ausgeliefert, damit jeder Bildschirm beim ersten Start lebendig aussieht: Organisationen aus mehreren Branchen, Kontakte in jedem Status, Deals in jeder Phase (einschließlich in den vergangenen Monaten gewonnener und verlorener Deals, Deals, die in den kommenden Monaten abgeschlossen werden sollen, und einiger verspäteter) sowie Aktivitäten mit einigen bald fälligen und einigen überfälligen Follow-ups.

### Look and Feel

Das Aussehen folgt den Markenrichtlinien von Accountable, die Vorrang vor allgemeinen Design-Empfehlungen haben. Das MVP ist im Light Mode gehalten und für einen Laptop- oder Desktop-Bildschirm konzipiert.

## Betroffene Nutzer und Systeme

- Ein Vertriebsmitarbeiter, der Accountable täglich auf dem eigenen Computer nutzt. Der Rest des Vertriebsteams kommt später dazu.
- Es sind noch keine anderen Systeme beteiligt.

## Rahmenbedingungen

- Die Technologie aus `docs/TECH_STACK.md`.
- Es läuft lokal mit einem dokumentierten Befehl, der auf Mac, Linux und Windows funktioniert, und braucht für die Nutzung keine Internetverbindung.
- Jede Änderung bleibt erhalten: Sie ist nach einem Browser-Refresh noch da, und bei jedem Start der App werden alle zuvor vorgenommenen Änderungen angezeigt.
- Ein dokumentierter Befehl setzt die Daten auf die Beispieldaten zurück, um von vorn zu beginnen.
- Nicht Teil des MVP: Anmeldung, Benutzerkonten oder mehrere Benutzer; ein Dark Mode oder ein Layout für Smartphones; KI-Funktionen; Integrationen für E-Mail, Kalender oder Telefon; andere Währungen als US-Dollar; Berichte über das Dashboard hinaus; Tags oder benutzerdefinierte Felder; Änderung der Pipeline-Phasen; Import oder Export von Daten.

## Erfolgskriterien

1. Eine nicht-technische Person kann Accountable mit dem einen dokumentierten Befehl starten, es im Browser öffnen und auf dem Dashboard landen, mit Beispieldaten auf jedem Bildschirm.
2. Organisationen, Kontakte (Leads, qualifizierte Kontakte und Kunden) und Deals können jeweils in ihren Tabellen angelegt, per Suche gefunden, sortiert, bearbeitet und gelöscht werden, und jede Änderung ist nach einem Refresh und nach einem Neustart noch da. Löschen fragt vorher nach. Der Reset-Befehl bringt die Beispieldaten zurück.
3. Kontakte lassen sich nach Status filtern, und die Seite jedes Datensatzes zeigt die Datensätze, mit denen er verknüpft ist.
4. Einen Deal auf der Pipeline in eine andere Spalte zu ziehen ändert seine Phase und seine Abschlusswahrscheinlichkeit, und die Deal-Liste zeigt beides. Eine Karte, die irgendwo in einer Spalte abgelegt wird, auch weiter oben oder unten in ihrer eigenen Spalte, bleibt dort auch nach einem Refresh. Die Summen und der erwartete Umsatz des Boards und der Spalten ändern sich, sobald die Karte bewegt wird. Ein in einer Spalte angelegter Deal startet in dieser Phase, und verspätete Deals fallen auf.
5. Eine bei einem Kontakt oder Deal protokollierte Aktivität oder ein Follow-up erscheint in dessen Zeitleiste, neueste zuerst, und ebenso ein Eintrag für jeden Phasenwechsel. Follow-ups erscheinen auf dem Dashboard als anstehend oder überfällig, bis sie als erledigt markiert werden.
6. Die Kennzahlen des Dashboards stimmen mit den Daten überein und spiegeln einen als gewonnen markierten Deal oder ein neues Follow-up wider.
7. Jeder Bildschirm ist scharf, modern und professionell und folgt der Marke. Das Dashboard ist optisch beeindruckend, mit einem Liniendiagramm, einem Balkendiagramm und einer Visualisierung der Pipeline.
8. Bevor es als fertig gilt, hat jemand es in einem echten Browser durchgängig so benutzt, wie es ein Vertriebsmitarbeiter tun würde: jeden Bereich und jede oben genannte Aktion, jeden Bildschirm per Augenschein geprüft, ohne Fehler in der Browser-Konsole. Bestandene Tests sind notwendig, aber nicht ausreichend.

## Offene Fragen

- Anmeldung, mehrere Personen, die dieselben Daten teilen, und ein Protokoll darüber, wer was getan hat, sind Thema eines späteren Intents.
- Accountable auch für Personen außerhalb des Computers verfügbar zu machen, ist ebenfalls Thema für später.
