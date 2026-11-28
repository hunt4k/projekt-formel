<div align="center">

# 🧪 Projekt-Formel

**From a half-baked idea to a hand-off-ready Claude Code project — in fixed phases, with exactly one round of questions.**

[![Claude Skill](https://img.shields.io/badge/Claude-Skill-D97757?logo=anthropic&logoColor=white)](skills/projekt-formel/SKILL.md)
[![Claude Code Plugin](https://img.shields.io/badge/Claude%20Code-Plugin-6B4FBB)](#-installation)
[![Version](https://img.shields.io/github/v/release/hunt4k/projekt-formel?label=Version&color=2ea44f)](https://github.com/hunt4k/projekt-formel/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[Deutsch](README.md)

</div>

---

## What it is

**Projekt-Formel** ("the project formula") is a Claude skill that takes any new project
idea — a tool, app, dashboard, bot or script — down the same path every time and always
produces the same result: **a ZIP with a ready project scaffold** that you unzip,
double-click, and let Claude Code build.

> **Thinking happens here, building happens in Claude Code.**

The skill talks to you in **German**; every artifact it produces (brief, master prompt,
architecture, agent files, code) is written in **English** so it stays reusable.

## Highlights

- 🎯 **One single round of questions** — uncertainty is collected, not voiced immediately, and resolved in *one* bundled dialog (max. 4 questions, each with a recommendation and its consequence).
- 🏗️ **Autonomous architecture** — designed without asking back; guiding principle: *the most boring solution that meets the success criterion.*
- 📚 **Project-scoped knowledge base** — every fact with source, date and confidence level in `knowledge/`.
- 🧩 **Skills & MCPs** — a scout searches [skills.sh](https://www.skills.sh) and MCP registries, audits candidates and pins them to a commit SHA.
- 🤖 **Subagents with dosed effort** — effort per task by *difficulty × importance*; `xhigh` only where mistakes are expensive.
- 📦 **ZIP hand-off** — `CLAUDE.md`, brief, master prompt, knowledge base, 10 standard subagents, 3–5 project experts, `start.bat` / `start.sh`.

## 🚀 Installation

**Claude Code plugin (recommended)**

```text
/plugin marketplace add hunt4k/projekt-formel
/plugin install projekt-formel@projekt-formel
```

**skills CLI**

```bash
npx skills add https://github.com/hunt4k/projekt-formel --skill projekt-formel
```

**Claude.ai / Claude Desktop** — download `projekt-formel.zip` from the
[latest release](https://github.com/hunt4k/projekt-formel/releases/latest) and upload it under
**Settings → Capabilities → Skills**.

**Manual**

```bash
git clone https://github.com/hunt4k/projekt-formel.git
cp -r projekt-formel/skills/projekt-formel ~/.claude/skills/
```

## ⚙️ The phases

| Phase | What happens | Questions |
|:---:|---|:---:|
| **0** | Sharpen the idea: *what · for whom · success · out of scope · domains* | ❌ |
| **1** | Find skills & MCP connectors, security check, select | ❌ |
| **2** | Write the master prompt, then a stress test by an agent that knows nothing else | ❌ |
| **2b** | Build a project-scoped knowledge base with sources | ❌ |
| **3** | Design and justify the architecture (optional red team) | ❌ |
| **4** | Answer the open-items catalog with defaults, ask only what is expensive or a matter of taste | ✅ |
| **5** | Design the agent team, scaffold, `CLAUDE.md`, scripts, pack & deliver the ZIP | ❌ |

See the [German README](README.md) for the full package layout, agent team and FAQ.

## 📄 License

[MIT](LICENSE)
