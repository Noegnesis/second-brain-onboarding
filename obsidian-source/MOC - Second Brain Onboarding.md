---
title: Second Brain Onboarding — Start Here
type: moc
tags:
  - setup
  - onboarding
  - second-brain
audience: anyone building a second brain from scratch
status: living-document
---

# Second Brain Onboarding

> [!abstract] What this is
> A complete, branching guide to building a **second brain** — a trusted external system for everything you'd otherwise try (and fail) to hold in your head — and wiring an **AI agent layer** on top of it so the system does work *for* you, not just *with* you.
>
> It is written so you can build a useful version in a weekend and a deep one over months. You do **not** read it front to back. You answer a few questions, pick a path, and skip everything else until you need it.

This guide is **tool-specific where it counts**: the worked example throughout is a real, battle-tested stack — [Obsidian](https://obsidian.md) for the notes, [Claude Code](https://claude.com/claude-code) as the agent layer, plus a handful of command-line tools. But the *principles* in each doc are portable. If you'd rather use Logseq, Notion, or plain text files, the philosophy still holds — only the buttons change.

---

## Read this first: the 60-second mental model

A second brain has four jobs. Every tool, folder, and automation in this guide exists to serve one of them:

```mermaid
graph LR
    A[CAPTURE<br/>get it out of your head fast] --> B[TRIAGE<br/>sort it later, not now]
    B --> C[RETRIEVE<br/>find it when it matters]
    C --> D[REFLECT<br/>turn information into judgment]
    D -.feeds back.-> A
```

If a tool doesn't make one of those four jobs *easier*, it's decoration. Cut it. The whole system is downstream of this loop. → Full treatment in [[01 - Foundations & Philosophy]].

---

## The router: where do *you* start?

Answer these four questions, then jump to the matching **path** below.

| # | Question | If yes / mostly… |
|---|---|---|
| 1 | Do you just want a working notes system **this weekend**, with automation later? | → **The Weekend Minimalist** |
| 2 | Are you a **student or researcher** drowning in papers, courses, and deadlines? | → **The Researcher** |
| 3 | Do you struggle with **avoidance, lost deadlines, or executive-function fog** (ADHD-style)? | → **The ADHD-First Builder** |
| 4 | Do you want the **full agent-native stack** — CLI tools, voice capture, cross-device, local models? | → **The Power User** |

```mermaid
graph TD
    START([Start here]) --> Q1{Want it working<br/>this weekend?}
    Q1 -->|Yes, keep it small| MIN[The Weekend Minimalist]
    Q1 -->|No, I'll go deeper| Q2{Student or<br/>researcher?}
    Q2 -->|Yes| RES[The Researcher]
    Q2 -->|No| Q3{Executive-function<br/>struggles?}
    Q3 -->|Yes| ADHD[The ADHD-First Builder]
    Q3 -->|No| Q4{Want the full<br/>agent stack?}
    Q4 -->|Yes| POW[The Power User]
    Q4 -->|Not sure| MIN

    class MIN,RES,ADHD,POW internal-link;
```

> [!tip] Not sure? Start as **The Weekend Minimalist.** Every other path is a superset of it. You can always layer more on — that's the whole point of the tiered design.

---

## The paths

Each path is a **reading order**. Read the listed docs in sequence; ignore the rest until you want them.

### 🟢 The Weekend Minimalist
*Goal: a trusted capture-and-retrieve system, no automation yet.*
1. [[01 - Foundations & Philosophy]] — the four jobs, capture-fast-sort-slow
2. [[02 - Obsidian Vault Setup]] — install, the **3-folder minimum** branch (skip the full taxonomy)
3. *(stop here for the weekend.)* When ready: [[05 - Skills & Automation]] for your first slash command.

### 🔵 The Researcher
*Goal: tame papers, courses, deadlines; build retrieval that scales.*
1. [[01 - Foundations & Philosophy]]
2. [[02 - Obsidian Vault Setup]] — full taxonomy + **MOCs / routing** sections
3. [[03 - The Agent Layer (Claude Code)]] — so the agent can read your vault
4. [[04 - Connectors & Tools (CLI to API to MCP)]] — file processing, web extraction, the knowledge-graph tool
5. [[07 - Sync, Devices & Maintenance]] — freshness + drift so old notes don't lie to you

### 🟣 The ADHD-First Builder
*Goal: the system carries the executive function you can't always supply.*
1. [[01 - Foundations & Philosophy]] — read the "externalized executive function" section closely
2. [[06 - ADHD Empowerment System]] — **read this before the Obsidian doc.** It's the why.
3. [[02 - Obsidian Vault Setup]] — build only what §"3-folder minimum" needs
4. [[03 - The Agent Layer (Claude Code)]] — the daily-briefing + smallest-next-step loop
5. [[05 - Skills & Automation]] — the daily / weekly / capture skills that run the loop

### 🔴 The Power User / Tinkerer
*Goal: the whole agent-native operating system.*
Read **everything**, in order, 01 → 08. Pay special attention to:
- [[04 - Connectors & Tools (CLI to API to MCP)]] — the CLI → API → MCP doctrine (this is the load-bearing idea)
- [[07 - Sync, Devices & Maintenance]] — the canonical-device pattern + self-audit
- [[08 - Going Further (Advanced)]] — local LLMs, mobile/remote control, the CLI factory

---

## Full index

| Doc | What it gives you | Effort to act on |
|---|---|---|
| [[01 - Foundations & Philosophy]] | Why second brains work; the four jobs; the three-layer voice model concept | Read, ~15 min |
| [[02 - Obsidian Vault Setup]] | Install, folder taxonomy, frontmatter, MOCs, plugins, periodic notes | 30 min – 2 hr |
| [[03 - The Agent Layer (Claude Code)]] | Install, the dual-CLAUDE.md pattern, settings, memory, context discipline | 1 hr |
| [[04 - Connectors & Tools (CLI to API to MCP)]] | The integration doctrine + the CLI toolbelt | Ongoing |
| [[05 - Skills & Automation]] | Skills, slash commands, authoring your own, hooks, scheduling | Ongoing |
| [[06 - ADHD Empowerment System]] | Executive-function scaffolding patterns | Read + adopt |
| [[07 - Sync, Devices & Maintenance]] | Multi-device parity, drift audits, backup, hygiene | As needed |
| [[08 - Going Further (Advanced)]] | Local LLMs, multi-provider, mobile, knowledge graph, CLI factory | Optional |

---

## Glossary

> [!info]- Terms used throughout (click to expand)
> - **Second brain** — a trusted external system that holds what your biological memory shouldn't have to.
> - **Vault** — Obsidian's name for a folder of Markdown files that *is* your knowledge base. Plain files, no lock-in.
> - **MOC (Map of Content)** — a hub note that links out to related notes; a hand-curated index. The opposite of relying on search alone.
> - **Frontmatter / properties** — the `---`-fenced YAML at the top of a note holding structured metadata (tags, dates, status).
> - **Agent layer** — an AI (here, Claude Code) that can read, write, and act on your vault and connected services.
> - **CLAUDE.md** — the instruction file that tells the agent who you are and how to behave. The agent's "operating manual."
> - **Skill** — a reusable, packaged workflow the agent can invoke (often via a `/slash-command`).
> - **MCP (Model Context Protocol)** — a standard for connecting an agent to external services (Gmail, Calendar, etc.).
> - **CLI** — a command-line tool. In this guide, the *preferred* way to connect an agent to a service (cheaper and more reliable than MCP — see [[04 - Connectors & Tools (CLI to API to MCP)]]).
> - **Capture-fast-sort-slow** — drop everything into one inbox instantly; organize on your own schedule, never at capture time.
> - **Three-layer voice model** — keeping *operational* notes (AI-assisted), *journal* (your raw voice, never edited by AI), and *reflection* (curated) in separate layers so authorship is never ambiguous.

---

> [!note] About this guide
> Anonymized and self-contained — every link points within this `Onboarding/` folder, nothing reaches into a personal vault. Built to be shared. The stack it documents is real and in daily use; names, institutions, and personal details have been generalized out.
