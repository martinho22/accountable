# AI SDLC: Der KI-native Software-Engineer im Zeitalter der Agenten

> Deutsche Übersetzung von [README.md](../README.md). Links zeigen auf die englischen Originaldateien.

## Accountable: das Kursprojekt

![Ein Alien hält bei Sonnenaufgang an der Tower Bridge ein Schiffsmodell](../assets/accountable.jpg)

Dies ist das Repo zum Kurs. Accountable ist ein System zur Unternehmensführung: ein Vertriebs-CRM, das zu einem vollständigen Business-OS inklusive ERP heranwächst. In den zwei Wochen baust du es gemeinsam mit deinem Coding-Agenten, und zwar mit den Methoden, die der Kurs vermittelt.

_Wenn du dir das in VS Code oder Cursor ansiehst, klicke links im Explorer mit der rechten Maustaste auf `README.md` und wähle **Open Preview**, um es formatiert zu sehen._

## Was in diesem Repo steckt

- `docs/`: die Dokumente zu Accountable, z. B. was wir bauen und welchen Tech-Stack es verwendet.
- `course/`: deine Anleitungen. [course/SETUP.md](../course/SETUP.md) installiert die Tools, und [course/coding_agents/](../course/coding_agents/) enthält die Schritte für jeden Coding-Agenten.
- `course/for_agents/`: Anleitungen für deinen Coding-Agenten, damit er dir beim Kurs helfen kann.
- `course/instructions/`: zusätzliche Anweisungen für einige Tage, z. B. alle Prompts für Woche 1, Tag 3 bis 5, die Worktree-Demo für Woche 2, Tag 1, meine Checkpoints für Woche 2, Tag 2 bis 4, und alle Prompts für Woche 2, Tag 5.
- `course/cheap_llm_instructions/`: dieselben Tage mit einfacheren Prompts und einem kleineren Build, für günstige oder kostenlose Modelle.
- `AGENTS.md`: die Anweisungen, die dein Coding-Agent zu Beginn jeder Sitzung liest.
- `community_contributions/`: von Studierenden geteilte Arbeiten, hinzugefügt per Pull Request.

## Wichtige Links

- Die Folien für jeden Tag und die beiden PDF-Handouts: [mein Google-Drive-Ordner](https://drive.google.com/drive/folders/1ar40RuSIJxJC5CJavHsEDE8CECqEZrC1?usp=sharing)
- Mein Kursprogramm auf Udemy: [edwarddonner.com/curriculum](https://edwarddonner.com/curriculum)
- Mein digitaler Avatar, der häufige Fragen zu meinen Kursen beantwortet: [edwarddonner.com/avatar](https://edwarddonner.com/avatar)

Und falls du es noch nicht oft genug von mir gehört hast: Ich würde mich sehr freuen, wenn du dich mit mir auf [LinkedIn](https://www.linkedin.com/in/eddonner/) vernetzt oder mir folgst oder meinen Kanal auf [YouTube](https://youtube.com/@edward.donner) abonnierst.

## Vier Wege, den Kurs zu machen

1. **Folge mir genau.** Ich verwende Claude Code im Terminal in VS Code, mit einem kostenpflichtigen Claude-Plan ([claude.com/pricing](https://claude.com/pricing)).
2. **Nutze deinen eigenen kostenpflichtigen Plan** mit einem anderen Coding-Agenten. Die Anleitung für deinen Agenten in [course/coding_agents/](../course/coding_agents/) enthält jeden Schritt.
3. **Nutze einen kostenlosen oder günstigen Plan:** OpenCode mit seinen kostenlosen Modellen, Pi mit OpenRouter oder Antigravity CLI mit einem kostenlosen Google-Konto. Folge der Anleitung für deinen Agenten und stell dich darauf ein, dass kostenlose Modelle viel Geduld erfordern. Die alternativen Anweisungen in [course/cheap_llm_instructions/](../course/cheap_llm_instructions/) geben diesen Modellen eine bessere Erfolgschance. Du baust dabei ein einfacheres CRM durch dieselben Phasen, mit einem Pipeline-Board anstelle des AI Copilot.
4. **Bleib kostenlos und erlebe alles stellvertretend durch mich.** Wechsle jeden Tag mit git zu meinem Code (siehe unten) und erhalte meine Ergebnisse, ohne Tokens oder Zeit aufzuwenden.

Die Anleitungen für die einzelnen Agenten:

- [Claude Code](../course/coding_agents/claude_code.md)
- [Codex](../course/coding_agents/codex.md)
- [GitHub Copilot](../course/coding_agents/github_copilot.md)
- [Cursor](../course/coding_agents/cursor.md)
- [OpenCode](../course/coding_agents/opencode.md)
- [Pi](../course/coding_agents/pi.md)
- [Antigravity CLI](../course/coding_agents/antigravity.md)

## Für sofortige Hilfe

Frag einfach deinen Coding-Agenten. Er weiß, dass er an diesem Kurs arbeitet, und die Anleitungen in `course/for_agents/` sagen ihm, was an jedem Tag behandelt wird.

## Zu meiner Version wechseln

Du kannst den ganzen Kurs mit deinem eigenen Build durchlaufen. An jedem Tag, an dem wir mit einem Coding-Agenten an Accountable arbeiten, liegt meine Version vom Ende des Tages auf einem eigenen Branch:

| Befehl | Was du damit bekommst |
| --- | --- |
| `git checkout main` | Deinen eigenen Build. Beim ersten Klonen ist das der Ausgangspunkt: die Dokumente in `docs/` und noch nichts eingerichtet |
| `git checkout week1day2-end` | Mein Setup aus Woche 1, Tag 2 in Claude Code: Berechtigungen, der Playwright-MCP-Server, der Brand-Skill und das frontend-design-Plugin |
| `git checkout week1day3-end` | Mein Build aus Woche 1, Tag 3 in Claude Code: das MVP des Vertriebs-CRM, mit seinen Dokumenten und Tests |
| `git checkout week1day4-end` | Mein Build aus Woche 1, Tag 4 in Claude Code: das Harness (meine Coding-Standards, `npm run check`, Hooks und CI) und der Dark Mode. Installiere zuerst gitleaks, wie in den Anweisungen zu Tag 4 gezeigt, weil sein Commit-Hook es braucht |
| `git checkout week1day5-end` | Mein Build aus Woche 1, Tag 5 in Claude Code: die Subagenten reviewer und ui-check, dann Anmeldung mit Supabase, Suche und das Benutzermenü, bereit zum Deployment auf Render. Um es mit Supabase zu betreiben oder zu deployen, brauchst du dein eigenes Supabase-Projekt und eine `.env`, wie in den Anweisungen zu Tag 5 gezeigt |
| `git checkout week2day2-end` | Mein Build aus Woche 2, Tag 2: Produkte und Firmeneinstellungen, gebaut als zwei Features gleichzeitig |
| `git checkout week2day3-end` | Mein Build aus Woche 2, Tag 3: Angebote, Ausgangsrechnungen und Eingangsrechnungen, das Cashflow-Diagramm und ein gemeinsamer Bereich „Money“ |
| `git checkout week2day4-end` | Mein Build aus Woche 2, Tag 4, aus einer Software-Fabrik auf GitHub: die doppelte Buchführung, Gewinn- und Verlustrechnung, eine Bilanz, das Journal, Altersstruktur offener Posten und eine Rechnung, die aus einem angenommenen Angebot erstellt wird |
| `git checkout week2day5-end` | Mein Build aus Woche 2, Tag 5: der AI Copilot. Er braucht einen OpenRouter-Schlüssel in deiner `.env`, wie in den Anweisungen zu Tag 5 gezeigt |

Committe deine eigenen Änderungen, bevor du den Branch wechselst. Ab Woche 2, Tag 2 führst du nach dem Wechsel `npm run seed` und dann `npm run dev` aus. `npm run seed` bringt deine lokale Datenbank auf den neuesten Stand und spielt die Beispieldaten wieder ein; vorher fragt es nach: Tippe `yes`.

Dein `main` enthält deinen eigenen Build für den gesamten Kurs, und jede Änderung bekommt einen eigenen Branch, den du in `main` mergst (Woche 1, Tag 3 erklärt das). Wenn du an deiner eigenen Version gebaut hast und stattdessen mit meiner weitermachen möchtest, sichere deine auf einem Branch mit einem noch nicht verwendeten Namen und setze dann dein `main` auf meinen Branch für den gewünschten Tag. Zum Beispiel für mein Setup von Tag 2:

```bash
git branch my-day2
git checkout --no-track -B main origin/week1day2-end
```

Die Anweisungen für jeden Tag enthalten diese Befehle mit dem passenden Branch-Namen für den Tag.

## Teile deine Arbeit

Ich würde sehr gerne sehen, was du baust! Bitte teile es mit einem Pull Request nach `community_contributions`. Für einen Pull Request brauchst du einen eigenen Fork des Repos. Den legen wir zu Beginn von Woche 1, Tag 3 an, und am Ende dieses Tages teilst du die Dokumente, die du geschrieben hast. Die Schritte und wie du meine neuesten Änderungen holst, stehen in [course/for_agents/AGENT_GIT_GUIDE.md](../course/for_agents/AGENT_GIT_GUIDE.md), und dein Coding-Agent kann dich hindurchführen.

## Die Reise

### Woche 1: Heute bereit für die Branche

**Tag 1: Der AI SDLC.** Noch kein Code: der Kurs, der Arbeitsmarkt und der Lebenszyklus, dem wir folgen.

**Tag 2: Crashkurs Coding-Agenten.** Installiere die Tools und deinen Coding-Agenten ([course/SETUP.md](../course/SETUP.md)), richte ihn Stück für Stück ein (Anweisungen, Einstellungen, Berechtigungen, ein MCP-Server, ein Skill, ein Plugin), prüfe dann dein Repo und committe es. Die Schritte für deinen Agenten stehen in [course/coding_agents/](../course/coding_agents/). Mein Setup: `git checkout week1day2-end`.

**Tag 3: Anthropic AI-SDLC.** Baue das MVP von Accountable, ein Vertriebs-CRM für eine Person, und führe es auf einem Branch durch jede Phase von Anthropics KI-nativem SDLC: Plan, Design, Build, Test, Deploy und Maintain. Forke das Repo zu Beginn des Tages und teile am Ende die Dokumente, die du geschrieben hast, in einem Pull Request. Alle Prompts stehen in [course/instructions/week1day3.md](../course/instructions/week1day3.md). Mein Build: `git checkout week1day3-end`, dann `npm run dev`.

**Tag 4: Harness Engineering.** Füge Accountable ein Harness hinzu: deine Coding-Standards, `npm run check`, Hooks für git und deinen Coding-Agenten sowie CI auf GitHub. Füge dann den Dark Mode durch die sechs Phasen hinzu, mit dem Harness an Ort und Stelle. Alle Prompts stehen in [course/instructions/week1day4.md](../course/instructions/week1day4.md). Mein Build: Installiere gitleaks wie in den Anweisungen gezeigt, dann `git checkout week1day4-end` und `npm run dev`.

**Tag 5: Subagenten und Agent Teams.** Füge zwei Subagenten hinzu, einen Code-Reviewer und einen UI-Prüfer. Führe dann eine Änderung durch die sechs Phasen: Anmeldung und eine gemeinsame Datenbank auf Supabase, Suche und ein Benutzermenü, und am Ende ist die App live auf Render. Ich baue das als Demo vor der Kamera mit einem Agent-Team. Alle Prompts stehen in [course/instructions/week1day5.md](../course/instructions/week1day5.md). Mein Build: `git checkout week1day5-end` und `npm run dev`; damit läuft es auf deinem Computer mit Beispieldaten und ohne Supabase. Um es mit Supabase zu betreiben oder zu deployen, richte zuerst dein eigenes Supabase-Projekt ein und schreibe deine `.env`, wie in den Anweisungen zu Tag 5 gezeigt.

### Woche 2: Aufgestellt für die Branche der Zukunft

**Tag 1: AI SDLC in der Praxis.** Heute kein Code: wie die AI-SDLC-Lebenszyklen in Teams funktionieren, am ausführlichsten AWS' AI-DLC v2. Am Ende zeige ich git worktrees in einer Demo; die Schritte stehen in [course/instructions/week2day1.md](../course/instructions/week2day1.md), falls du mitmachen möchtest.

**Tag 2: Als Team liefern.** Ein Team baut zwei Features gleichzeitig: Produkte und Firmeneinstellungen. Die Teamleitung bereitet zuerst `main` vor, dann baut jeder von zwei Entwicklern ein Feature mit seinem eigenen Coding-Agenten in seinem eigenen Worktree, und die Person, die mergt, führt beides zusammen. Mach mit anhand meiner Checkpoints in [course/instructions/week2day2.md](../course/instructions/week2day2.md). Mein Build: `git checkout week2day2-end`, dann `npm run seed` und `npm run dev`.

**Tag 2, optionales Extra: AWS AI-DLC.** Nutze Claude Code und AWS' AI-DLC v2, um Accountable Status zu bauen, eine Statusseite für Accountable. Jeder Schritt steht in dessen Repo: [ed-donner/accountable-status](https://github.com/ed-donner/accountable-status).

**Tag 3: Große Codebasen, Sicherheit, Testen.** Ein größeres Team baut Angebote, Ausgangsrechnungen und Eingangsrechnungen gleichzeitig, und die Integrationsleitung mergt sie und spürt dabei einen Bug auf. Dann erstellt die Teamleitung einen gemeinsamen Bereich „Money“, während vier Entwickler am gemergten Code arbeiten: ein Review, ein Refactoring, die Beispieldaten und ein Cashflow-Diagramm. Mach mit anhand meiner Checkpoints in [course/instructions/week2day3.md](../course/instructions/week2day3.md). Mein Build: `git checkout week2day3-end`, dann `npm run seed` und `npm run dev`.

**Tag 3, optionales Extra: eine große Codebasis.** Nutze Claude Code, um eine kleine Änderung an Odoo vorzunehmen, einer Suite von Business-Apps mit etwa 3 Millionen Zeilen Code. Jeder Schritt steht in meinem Fork von Odoo: [ed-donner/ownership](https://github.com/ed-donner/ownership).

**Tag 4: Cloud-Agenten, Software-Fabrik.** Eine Software-Fabrik baut die Buchhaltungsseite von Accountable. Jedes Issue startet einen Coding-Agenten auf GitHubs eigenen Rechnern, der es durch die sechs Phasen führt und einen Pull Request öffnet. Ein zweiter Agent reviewt jeden davon, und die Teamleitung mergt. Zuerst kommen die Bücher, dann Gewinn- und Verlustrechnung, eine Bilanz, das Journal, Altersstruktur offener Posten und eine Rechnung, die aus einem angenommenen Angebot erstellt wird. Mach mit anhand meiner Checkpoints in [course/instructions/week2day4.md](../course/instructions/week2day4.md). Mein Build: `git checkout week2day4-end`, dann `npm run seed` und `npm run dev`.

**Tag 4, optionales Extra: Claude Code Projects.** Nutze Claude Code Projects, um Accountable Support zu bauen, ein Ticketsystem für das Support-Team hinter Accountable. Jeder Schritt steht in dessen Template-Repo: [ed-donner/accountable-support](https://github.com/ed-donner/accountable-support).

**Tag 5: Abschlussprojekt.** Baue einen AI Copilot in deine eigene Version von Accountable ein: ein Panel, in dem du in einfachem Englisch Fragen zu deinem CRM und deinen Büchern stellst und es Änderungen für dich vornehmen lässt. Du führst ihn von einem einzigen Intent aus durch die sechs Phasen und deployst ihn dann auf Render. Sein Modell kommt von OpenRouter, das kostenlose Modelle anbietet. Alle Prompts stehen in [course/instructions/week2day5.md](../course/instructions/week2day5.md). Dann deine Aufgabe: ein Import aus Salesforce, Pipedrive oder einem anderen CRM deiner Wahl. Mein Build: `git checkout week2day5-end`, dann `npm run seed` und `npm run dev`.
