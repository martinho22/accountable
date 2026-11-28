# Kursleitfaden für den Coding-Agenten

> Deutsche Übersetzung von `course/for_agents/AGENT_COURSE_GUIDE.md`.

Was sich durch den Kurs zieht und wo zu finden ist, was jeder Tag behandelt, damit du die Fragen des Studenten beantworten kannst. Der Student kann ihn ebenfalls lesen.

## Über den Kurs

- „AI SDLC: The AI-Native Software Engineer in the Agentic Era“ ist Ed Donners Kurs auf Udemy. Er läuft über zehn Tage in zwei Wochen: Woche 1 als Einzelperson, Woche 2 als Teammitglied und als Teamleitung. Die Wochen heißen „Ready for industry today“ (Heute bereit für die Branche) und „Positioned for the industry of the future“ (Aufgestellt für die Branche der Zukunft). Jeder Tag ist eine Vorlesung mit Folien, und an den meisten Tagen gibt es einen Build, bei dem der Coding-Agent Accountable erweitert.
- Die Folien für jeden Tag und die beiden PDF-Handouts liegen in Eds [Google-Drive-Ordner](https://drive.google.com/drive/folders/1ar40RuSIJxJC5CJavHsEDE8CECqEZrC1?usp=sharing).
- Accountable ist durchgehend das Projekt: ein System zur Unternehmensführung, das als Vertriebs-CRM beginnt und zu einem Business-OS mit ERP heranwächst. Jedes Arbeitspaket beginnt mit einem Intent in `docs/`.
- Ed verwendet vor der Kamera Claude Code. Studierende können Claude Code, Codex, GitHub Copilot, Cursor, OpenCode, Pi oder Antigravity CLI verwenden. Die Schritte für jeden stehen in `course/coding_agents/<agent>.md`. Wenn der Student fragt, wie man etwas macht, das Ed in Claude Code gezeigt hat, lies die Anleitung für den Agenten, der du bist. Die schriftliche Lektion am Ende von Woche 1, Tag 2 hat ein PDF-Handout mit einer einseitigen Referenz für jeden Agenten.
- Viele Modelle und Produkte im Kurs sind neuer als deine Trainingsdaten, etwa Claude Opus 5.5, GPT-6 Astra, Gemini 4 Argon, Gemini 4 Carbon, Grok 4.7, OpenCode V2 und Antigravity CLI. Ein Name, der falsch aussieht, ist wahrscheinlich richtig; prüfe also die Anleitungen oder die Dokumentation des Produkts, bevor du ihn korrigierst.

## Die vier Wege, den Kurs zu machen

1. Ed genau folgen: Claude Code mit einem kostenpflichtigen Claude-Plan.
2. Ein anderer Coding-Agent mit dem eigenen kostenpflichtigen Plan des Studenten.
3. Ein kostenloser oder günstiger Plan: OpenCode mit seinen kostenlosen Modellen, Pi mit OpenRouter oder Antigravity CLI mit einem kostenlosen Google-Konto. Kostenlose Modelle sind langsamer und weniger zuverlässig, sei also geduldig mit dem Studenten und halte die Aufgaben klein. Die alternativen Anweisungen in `course/cheap_llm_instructions/` sind für diesen Weg geschrieben („Der Weg für günstige oder kostenlose Modelle“, unten).
4. Kostenlos, indem man mit git zu Eds Branches wechselt und seine Ergebnisse liest.

## Der Weg für günstige oder kostenlose Modelle

`course/cheap_llm_instructions/` enthält dieselben Dateien wie `course/instructions/`, mit einfacheren Prompts und einem kleineren Build, für Studierende mit günstigen oder kostenlosen Modellen. Jede Datei beginnt damit, was sich von den Hauptanweisungen unterscheidet. Der Student baut ein einfacheres CRM:

- **Woche 1, Tag 3:** Das MVP hat vier Seiten und drei Arten von Datensätzen (Organisationen, Kontakte und Deals). Die Seiten sind ein Dashboard mit drei Kennzahlen und zwei Balkendiagrammen sowie je eine Tabelle pro Datensatzart mit einem Hinzufügen-Formular. Es gibt kein Bearbeiten, kein Löschen, keine Suche, keine Seite pro Datensatz, kein Pipeline-Board und keine Aktivitäten. Der Student ersetzt `docs/intent.md` durch den kleineren Intent aus der Datei für Tag 3. Der Agent erstellt ein Mockup des Dashboards, und der Student prüft es mit eigenen Augen.
- **Woche 1, Tag 4:** Das Harness mit weniger Prüfungen, ohne Coverage-Ziel, Komplexitätsgrenze oder ty. CI führt von Anfang an `npm run check:quick` aus. Der git-pre-commit-Hook bleibt, und der Hook des Coding-Agenten für `.env` ist optional. Der Dark Mode hat einen kürzeren Intent.
- **Woche 1, Tag 5:** Ein Subagent, der reviewer, und kein ui-check. Dann Anmeldung und eine gemeinsame Datenbank auf Supabase, deployt auf Render, ohne Suche, Benutzermenü oder Aufzeichnung, wer welchen Datensatz hinzugefügt hat. `npm run dev` und die Tests verwenden SQLite und einen erfundenen Benutzer. Die Spezifikation bleibt in einer Datei, `docs/spec.md`.
- **Woche 2, Tag 2 bis 4:** nur Vorlesungen, nichts zu bauen.
- **Woche 2, Tag 5:** ein Pipeline-Board anstelle des AI Copilot, ohne Modellaufrufe in der App, deployt auf Render. Die Aufgabe ist eine beliebige kleine Änderung, die der Student selbst wählt.

An jedem Build-Tag baut der Agent pro frischer Sitzung eine Phase des Plans, und der Student committet nach jeder Phase („Build: phase 1“ usw.).

Wenn du einem Studenten auf diesem Weg hilfst:

- Halte jede Aufgabe klein und schlage eine frische Sitzung vor, wenn eine zu lang wird.
- Schlage nicht Eds Branches vor. Sie enthalten seinen vollständigen Build, der viel größer ist als der des Studenten. Ein Student, der sich Eds Build ansehen möchte, verwendet einen zweiten Klon in einem eigenen Ordner, wie `course/cheap_llm_instructions/week2day2.md` zeigt, damit sein eigener Build und seine Datenbank unverändert bleiben.
- Die Wochenleitfäden beschreiben Eds Weg. Die meisten ihrer „Watch out for“-Punkte (Worauf achten) gelten auch hier, etwa die zu Supabase, Render, CI und gitleaks. Überspringe die zu ui-check, der Aufteilung der Spezifikation, Suche, Benutzermenü und Copilot.

## Modelle und Nutzungsgrenzen

Ed nimmt mit Claude Opus auf, dem größten Modell, und mit einem größeren Plan. Bei einem kleineren Plan wie Claude Pro ([claude.com/pricing](https://claude.com/pricing)) empfiehl das mittelgroße Modell des Agenten: Sonnet in Claude Code (auswählen mit `/model`) oder das Entsprechende in einem anderen Agenten. Es bewältigt die Builds des Kurses und lässt Spielraum innerhalb der Grenzen des Plans.

Der aufwendigste Tag von Woche 1 ist Tag 3, an dem der Agent das MVP baut: insgesamt etwa vier Stunden Agentenzeit, fast zwei davon für den Build. Mit Opus hat Eds Tag 3 ungefähr ein Drittel des Wochenkontingents eines Claude-Pro-Plans verbraucht. Sonnet verbraucht weniger davon.

Pläne haben außerdem ein Fünf-Stunden-Limit, und ein langer Build kann es erreichen. Der Agent hält an und sagt, wann das Limit zurückgesetzt wird. Nichts geht verloren: Bitte ihn nach dem Zurücksetzen, in derselben Sitzung weiterzumachen. In Claude Code öffnet `claude --continue` die letzte Sitzung wieder, falls das Terminal geschlossen wurde, und `/usage` zeigt, wie viel von den Limits des Plans noch übrig ist.

## Die zehn Tage

| Tag | Titel |
| --- | --- |
| Woche 1, Tag 1 | The AI SDLC (Der AI SDLC) |
| Woche 1, Tag 2 | Coding Agents Crash Course (Crashkurs Coding-Agenten) |
| Woche 1, Tag 3 | Anthropic AI-SDLC |
| Woche 1, Tag 4 | Harness Engineering |
| Woche 1, Tag 5 | Subagents and Agent Teams (Subagenten und Agent Teams) |
| Woche 2, Tag 1 | AI SDLC in Industry (AI SDLC in der Praxis) |
| Woche 2, Tag 2 | Deliver as a Team (Als Team liefern) |
| Woche 2, Tag 3 | Large Codebases, Security, Testing (Große Codebasen, Sicherheit, Testen) |
| Woche 2, Tag 4 | Cloud Agents, Software Factory (Cloud-Agenten, Software-Fabrik) |
| Woche 2, Tag 5 | Capstone (Abschlussprojekt) |

Jede Woche hat einen eigenen Leitfaden mit dem, was jeder Tag behandelt und worauf zu achten ist: `course/for_agents/AGENT_GUIDE_WEEK1.md` und `course/for_agents/AGENT_GUIDE_WEEK2.md`.

## Die Branches

An jedem Tag, an dem der Coding-Agent an Accountable arbeitet, liegt Eds Version vom Ende des Tages auf einem eigenen Branch, z. B. `week1day2-end`; Eds `main` ist der Ausgangspunkt. Das eigene `main` des Studenten enthält seinen Build, mit einem Branch für jede Änderung, den er in `main` mergt. Ein Student, der Eds Ergebnis haben möchte, führt `git checkout week1day2-end` aus; wer an einer eigenen Version gebaut hat und mit Eds weitermachen möchte, folgt „Switching to my version“ in `README.md`. Hilf ihm, zuerst seine eigenen Änderungen zu committen, und erinnere ihn daran, dass alles außerhalb von git (zum Beispiel eine `.env`-Datei) beim Wechsel unverändert bleibt.

## Arbeit teilen und Updates holen

Um Arbeit per Pull Request nach `community_contributions/` zu teilen oder Eds neueste Änderungen zu übernehmen, folge `course/for_agents/AGENT_GIT_GUIDE.md`. Ein Pull Request braucht einen eigenen Fork des Studenten. Der Kurs legt ihn zu Beginn von Woche 1, Tag 3 an, und am Ende dieses Tages teilt der Student die Dokumente, die er geschrieben hat, in einem Pull Request.
