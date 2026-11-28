<div align="center">

# 🧪 Projekt-Formel

**Von der halben Idee zum übergabefertigen Claude-Code-Projekt — in festen Phasen, mit genau einer Fragerunde.**

[![Claude Skill](https://img.shields.io/badge/Claude-Skill-D97757?logo=anthropic&logoColor=white)](skills/projekt-formel/SKILL.md)
[![Claude Code Plugin](https://img.shields.io/badge/Claude%20Code-Plugin-6B4FBB)](#-installation)
[![Model](https://img.shields.io/badge/Model-Opus%205.5-1f1f1f)](skills/projekt-formel/references/subagenten.md)
[![Version](https://img.shields.io/github/v/release/hunt4k/projekt-formel?label=Version&color=2ea44f)](https://github.com/hunt4k/projekt-formel/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Sprache](https://img.shields.io/badge/Sprache-Deutsch-black)](#)

[Installation](#-installation) · [So funktioniert's](#-so-funktionierts) · [Das Übergabepaket](#-das-übergabepaket) · [Das Team](#-das-team) · [English](README.en.md)

</div>

---

## Worum es geht

Jedes neue Projekt beginnt gleich chaotisch: zwanzig Rückfragen, halbgare Architektur,
kein gemeinsamer Kontext, und am Ende tippt man den Auftrag dreimal neu in Claude Code.

Die **Projekt-Formel** ist ein Skill für Claude, der jede Projektidee — Tool, App,
Dashboard, Bot, Skript — immer auf demselben Weg abfährt und jedes Mal dasselbe
liefert: **ein ZIP mit fertigem Projektgerüst**, das man entpackt, per Doppelklick
startet und von Claude Code bauen lässt.

> **Hier wird gedacht, in Claude Code wird gebaut.**
> Die Formel liefert Struktur, Entscheidungen und Kontext — den Code schreibt Claude Code
> im Projektordner, wo er ausgeführt, getestet und versioniert werden kann.

### Was sie besonders macht

| | |
|---|---|
| 🎯 **Eine einzige Fragerunde** | Unsicherheit wird gesammelt statt sofort ausgesprochen — und in Phase 4 in *einem* gebündelten Dialog mit max. 4 Fragen aufgelöst. Jede Frage mit Empfehlung und Konsequenz. |
| 🏗️ **Autonome Architektur** | Die Architektur entsteht ohne Rückfragen. Leitprinzip: *die langweiligste Lösung, die das Erfolgskriterium erfüllt.* |
| 📚 **Projektbegrenzte Wissensbasis** | Fachwissen wird recherchiert und mit Quelle, Datum und Konfidenz in `knowledge/` abgelegt — keine Allgemeinbildung, max. 8 Dateien. |
| 🧩 **Skills & MCPs automatisch** | Ein Scout sucht passende Skills auf [skills.sh](https://www.skills.sh) und MCP-Connectoren, prüft sie und pinnt sie auf einen Commit-SHA. |
| 🤖 **Subagenten mit dosiertem Aufwand** | Jede Aufgabe bekommt einen Effort nach *Schwierigkeit × Wichtigkeit* — `xhigh` nur, wo ein Fehler teuer ist. |
| 📦 **Übergabe als ZIP** | `CLAUDE.md`, Brief, Master Prompt, Wissensbasis, 10 Standard-Subagenten, 3–5 Projektexperten, `start.bat` / `start.sh`. |

---

## 🚀 Installation

<details open>
<summary><b>Option A — Claude Code Plugin (empfohlen)</b></summary>

In Claude Code:

```text
/plugin marketplace add hunt4k/projekt-formel
/plugin install projekt-formel@projekt-formel
```

</details>

<details>
<summary><b>Option B — skills CLI</b></summary>

```bash
npx skills add https://github.com/hunt4k/projekt-formel --skill projekt-formel
```

</details>

<details>
<summary><b>Option C — Claude.ai / Claude Desktop (Cowork)</b></summary>

1. Lade `projekt-formel.zip` aus dem [neuesten Release](https://github.com/hunt4k/projekt-formel/releases/latest) herunter.
2. **Einstellungen → Capabilities → Skills → Skill hochladen**, ZIP auswählen.

</details>

<details>
<summary><b>Option D — manuell</b></summary>

```bash
git clone https://github.com/hunt4k/projekt-formel.git
cp -r projekt-formel/skills/projekt-formel ~/.claude/skills/
```

Windows (PowerShell):

```powershell
git clone https://github.com/hunt4k/projekt-formel.git
Copy-Item -Recurse projekt-formel\skills\projekt-formel "$env:USERPROFILE\.claude\skills\"
```

</details>

### Benutzen

Einfach eine Idee beschreiben — der Skill springt von selbst an:

```text
Ich hätte da eine Idee: ein Dashboard, das meine offenen Rechnungen aus
mehreren Mail-Postfächern sammelt und nach Fälligkeit sortiert.
```

Auch Auslöser wie *„lass uns X bauen"*, *„neues Projekt"*, *„die Formel"* oder
*„Übergabe an Claude Code"* funktionieren — auch wenn die Idee erst halb ausformuliert ist.

---

## ⚙️ So funktioniert's

```mermaid
flowchart LR
    I([💡 Idee]) --> P0[Phase 0<br/><b>Ideen-Kern</b>]
    P0 --> P1[Phase 1<br/><b>Skills & MCPs</b>]
    P0 --> P2[Phase 2<br/><b>Master Prompt</b>]
    P0 --> P2b[Phase 2b<br/><b>Wissensbasis</b>]
    P1 --> P3
    P2 --> P3
    P2b --> P3[Phase 3<br/><b>Architektur</b><br/><i>autonom</i>]
    P3 --> P4[Phase 4<br/><b>Kleinigkeiten</b><br/><i>1 Fragerunde</i>]
    P4 --> P5[Phase 5<br/><b>Übergabe</b>]
    P5 --> Z([📦 ZIP für Claude Code])

    classDef ask fill:#fde68a,stroke:#b45309,color:#000
    classDef out fill:#bbf7d0,stroke:#15803d,color:#000
    class P4 ask
    class Z out
```

| Phase | Was passiert | Wer | Rückfragen |
|:---:|---|---|:---:|
| **0** | Idee schärfen: *Was · Für wen · Erfolg · Nicht dabei · Fachgebiete*. Projektordner + Brief §1 anlegen. | Hauptagent | ❌¹ |
| **1** | Skills auf skills.sh und MCP-Connectoren suchen, Sicherheitscheck, auswählen (0–5 Skills, 0–3 MCPs). | Scout-Subagent | ❌ |
| **2** | Master Prompt schreiben — ein Prompt, mit dem sich das Projekt von Null bauen lässt. Danach **Härtetest** durch einen Agenten, der nur den Prompt kennt. | Writer + Härtetest | ❌ |
| **2b** | Projektbegrenzte Wissensbasis: jede Aussage mit Quelle, Datum, Konfidenz. Lücken landen in `open-questions.md`. | Wissens-Researcher | ❌ |
| **3** | Architektur entwerfen und begründen. Bei größeren Projekten ein Red-Team-Durchgang. | Hauptagent (`xhigh`) | ❌ |
| **4** | Katalog offener Punkte selbst beantworten, filtern — nur Teures und echter Geschmack wird gefragt. **Ein** Dialog, max. 4 Fragen. | Hauptagent | ✅ |
| **5** | Team entwerfen, Gerüst bauen, `CLAUDE.md`, Agenten, Skripte, ZIP packen und ausliefern. | Scaffolder, Setup, Packer | ❌ |

<sub>¹ Einzige Ausnahme: Die Idee ist so vage, dass völlig verschiedene Produkte gemeint sein könnten.</sub>

### Effort nach Schwierigkeit × Wichtigkeit

Alle Agenten laufen auf **Claude Opus 5.5** — sie unterscheiden sich nur im Auftrag und im Effort:

| Schwierigkeit ↓ / Wichtigkeit → | niedrig | mittel | hoch |
|---|:---:|:---:|:---:|
| **leicht** | `low` | `medium` | `high` |
| **mittel** | `medium` | `high` | `xhigh` |
| **schwer** | `high` | `xhigh` | `xhigh` |

---

## 📦 Das Übergabepaket

Am Ende liefert die Formel ein ZIP mit dieser Struktur:

```text
mein-projekt/
├── CLAUDE.md              # Projektgedächtnis — Claude Code liest es bei jedem Start
├── PROJECT-BRIEF.md       # Idee, Skills, Architektur, Entscheidungen, Annahmen
├── MASTER-PROMPT.md       # Der eine Bauauftrag, ohne Rückfragen ausführbar
├── knowledge/             # Projektbegrenzte Wissensbasis mit Quellen
│   ├── INDEX.md
│   ├── open-questions.md
│   └── <thema>.md
├── .claude/
│   ├── settings.json      # Hauptmodell claude-opus-5-5, Effort xhigh
│   ├── agents/            # 10 Standard-Subagenten + Researcher + 3–5 Experten
│   └── skills/            # In Phase 1 gewählte Skills (SHA-gepinnt)
├── src/ …                 # Gerüst aus der Architektur, Dateien mit Kopfkommentar
├── start.bat              # Doppelklick → Claude Code startet mit Kickoff-Prompt
└── start.sh
```

**Drei Schritte:** entpacken → `start.bat` doppelklicken → Claude Code baut.

---

## 👥 Das Team

Jedes Übergabepaket bringt **zehn Standard-Subagenten** mit, dazu den `researcher`
für die Wissenspflege und **3–5 projektspezifische Experten**, die ausschließlich
aus der projekteigenen Wissensbasis antworten.

| Agent | Aufgabe |
|---|---|
| `core-implementer` | Kernlogik eines Build Steps umsetzen und beweisen, dass sie läuft |
| `ui-implementer` | Alles, was der Nutzer sieht oder tippt — Screens, CLI, Ausgaben |
| `data-engineer` | Datenmodell, Persistenz, Importe, Exporte, Migrationen |
| `integration-engineer` | APIs, MCP-Server, Dateien, Netzwerk, OS-Features |
| `test-writer` | Tests aus Endzustand und Definition of Done |
| `test-runner` | Tests, Lint, Build ausführen — meldet nur, was fehlschlägt |
| `debugger` | Root Cause finden, wenn der erste Fix nicht reicht |
| `reviewer` | Read-only Review gegen Brief und Definition of Done |
| `security-auditor` | Secrets, Input-Handling, Zugriffe, Abhängigkeiten |
| `release-engineer` | Auslieferungsform (exe, bat, Installer, Container) und End-User-README |
| `expert-<fachgebiet>` | 3–5 Fachexperten, nur für dieses Projekt |

Pool für Sonderfälle: `researcher`, `doc-writer`, `perf-optimizer`, `chore-worker`.

---

## 🗂️ Aufbau des Repos

```text
projekt-formel/
├── .claude-plugin/              # Claude Code Plugin- & Marketplace-Manifest
└── skills/projekt-formel/
    ├── SKILL.md                 # Einstieg: Grundregeln und die sechs Phasen
    ├── references/              # Detailwissen, wird pro Phase nachgeladen
    │   ├── subagenten.md        # Jobs, Effort, Parallelität, Team für Claude Code
    │   ├── skills-suche.md      # Phase 1 — skills.sh, Auswahl, SHA-Pinning
    │   ├── master-prompt.md     # Phase 2 — Vorlage und Härtetest
    │   ├── wissensbasis.md      # Phase 2b — Format, Konfidenz, Sicherheitscheck
    │   ├── architektur.md       # Phase 3 — Bewertungsraster, Doku-Struktur
    │   ├── kleinigkeiten.md     # Phase 4 — Fragenkatalog und Filter
    │   ├── uebergabe-claude-code.md  # Phase 5 — Paketaufbau, CLAUDE.md, Startskripte
    │   ├── experten.md          # Projektexperten: Zuschnitt, Routing, Härtetest
    │   └── werkzeuge.md         # Werkzeugnamen in anderen Umgebungen
    └── assets/                  # Vorlagen: Brief, Wissensbasis, Agentendateien
```

Der Skill nutzt **Progressive Disclosure**: `SKILL.md` bleibt schlank, die Referenzen
werden erst geladen, wenn die jeweilige Phase sie braucht.

---

## ❓ FAQ

<details>
<summary><b>Muss ich jedes Mal alle Phasen durchlaufen?</b></summary>

Nein. Kleine, klar umrissene Aufgaben („bau mir ein Skript, das die CSV umbenennt")
erkennt die Formel selbst und kürzt sie ab — ohne Wissensbasis, ohne Experten, ohne
Subagenten-Overhead. Die Formel ist ein Werkzeug für Projekte, kein Ritual für jede Anfrage.
</details>

<details>
<summary><b>Warum ist der Skill auf Deutsch, die Artefakte aber auf Englisch?</b></summary>

Gespräch und Fragen laufen auf Deutsch. Alle Artefakte — Brief, Master Prompt, Code,
Agentendateien — entstehen auf Englisch, damit sie wiederverwendbar und an beliebige
Tools übergebbar bleiben.
</details>

<details>
<summary><b>Funktioniert das auch außerhalb von Cowork?</b></summary>

Ja. Die Werkzeugnamen im Skill stammen aus Cowork; [`references/werkzeuge.md`](skills/projekt-formel/references/werkzeuge.md)
beschreibt, was in Claude Code, Claude.ai oder der API stattdessen genutzt wird.
</details>

<details>
<summary><b>Und wenn am Ende gar kein Code entstehen soll?</b></summary>

Bei Dokumenten, Analysen oder Tabellen entfallen Paket und Subagenten-Team. Das Ergebnis
wird direkt ausgeliefert, zusammen mit Brief, Master Prompt und — falls nützlich — der Wissensbasis.
</details>

---

## 🤝 Mitmachen

Ideen, Fehler, bessere Formulierungen? [Issue öffnen](https://github.com/hunt4k/projekt-formel/issues/new/choose)
oder Pull Request schicken. Änderungen bitte im [CHANGELOG](CHANGELOG.md) vermerken.

## 📄 Lizenz

[MIT](LICENSE) — frei nutzen, anpassen, weitergeben.

<div align="center">
<sub>Gebaut für <a href="https://claude.com/claude-code">Claude Code</a> · Idee rein, Projekt raus.</sub>
</div>
