# Second Brain Onboarding

**A complete, branching guide to building a personal second brain — and wiring an AI agent layer on top of it — starting from scratch.**

A second brain is a trusted external system for everything you'd otherwise try (and fail) to hold in your head. This guide gets you to a useful version in a weekend and a deep one over months. You don't read it front to back — you answer a few questions, pick a path, and skip the rest until you need it.

It's **tool-specific where it counts**: the worked example throughout is a real, in-daily-use stack — [Obsidian](https://obsidian.md) for notes, [Claude Code](https://claude.com/claude-code) as the agent layer, plus a handful of command-line tools — but the *principles* in each doc are portable to Logseq, Notion, or plain text files. Only the buttons change.

> [!NOTE]
> This guide is anonymized and self-contained. It's an export of one person's working setup with names, institution, and personal details generalized out, so it's safe to read, share, fork, and adapt.

---

## How this repo is laid out

| Folder | What it is | Use it if… |
|---|---|---|
| **[`docs/`](docs/)** | The guide, rendered for GitHub (relative links, GitHub alerts, Mermaid) | you're reading on github.com or want clean Markdown |
| **[`obsidian-source/`](obsidian-source/)** | The original Obsidian-flavored files (wikilinks, callouts) | you want to drop it straight into an [Obsidian](https://obsidian.md) vault |
| **[`tools/convert.py`](tools/convert.py)** | Regenerates `docs/` from `obsidian-source/` | you edit the source and want to rebuild the GitHub copy |

> [!TIP]
> **Reading in Obsidian?** Copy `obsidian-source/` into a vault to get live wikilink navigation, rendered callouts, and clickable Mermaid nodes. **Reading on GitHub?** Stay in `docs/` — the links below already point there.

---

## The 60-second mental model

A second brain has four jobs. Every tool, folder, and automation exists to serve one of them:

```mermaid
graph LR
    A[CAPTURE<br/>get it out of your head fast] --> B[TRIAGE<br/>sort it later, not now]
    B --> C[RETRIEVE<br/>find it when it matters]
    C --> D[REFLECT<br/>turn information into judgment]
    D -.feeds back.-> A
```

If a tool doesn't make one of those four jobs *easier*, it's decoration. Cut it. → Full treatment in **[01 — Foundations & Philosophy](docs/01-foundations-and-philosophy.md)**.

---

## Where do *you* start?

Answer these, then follow the matching **path**.

| # | Question | If yes / mostly… |
|---|---|---|
| 1 | Want a working notes system **this weekend**, automation later? | → **The Weekend Minimalist** |
| 2 | A **student or researcher** drowning in papers, courses, deadlines? | → **The Researcher** |
| 3 | Struggle with **avoidance, lost deadlines, executive-function fog** (ADHD-style)? | → **The ADHD-First Builder** |
| 4 | Want the **full agent-native stack** — CLI tools, voice capture, local models? | → **The Power User** |

```mermaid
graph TD
    START([Start here]) --> Q1{Want it working<br/>this weekend?}
    Q1 -->|Yes, keep it small| MIN[The Weekend Minimalist]
    Q1 -->|No, go deeper| Q2{Student or<br/>researcher?}
    Q2 -->|Yes| RES[The Researcher]
    Q2 -->|No| Q3{Executive-function<br/>struggles?}
    Q3 -->|Yes| ADHD[The ADHD-First Builder]
    Q3 -->|No| Q4{Want the full<br/>agent stack?}
    Q4 -->|Yes| POW[The Power User]
    Q4 -->|Not sure| MIN
```

> [!TIP]
> Not sure? Start as **The Weekend Minimalist**. Every other path is a superset of it — you can always layer more on.

---

## The paths

Each path is a **reading order**. Read the listed docs in sequence; ignore the rest until you want them.

### 🟢 The Weekend Minimalist
*A trusted capture-and-retrieve system, no automation yet.*
1. [01 — Foundations & Philosophy](docs/01-foundations-and-philosophy.md)
2. [02 — Obsidian Vault Setup](docs/02-obsidian-vault-setup.md) — the **3-folder minimum** branch
3. *Stop here for the weekend.* Later: [05 — Skills & Automation](docs/05-skills-and-automation.md).

### 🔵 The Researcher
*Tame papers, courses, deadlines; retrieval that scales.*
1. [01 — Foundations & Philosophy](docs/01-foundations-and-philosophy.md)
2. [02 — Obsidian Vault Setup](docs/02-obsidian-vault-setup.md) — full taxonomy + MOCs
3. [03 — The Agent Layer (Claude Code)](docs/03-the-agent-layer-claude-code.md)
4. [04 — Connectors & Tools (CLI → API → MCP)](docs/04-connectors-and-tools.md)
5. [07 — Sync, Devices & Maintenance](docs/07-sync-devices-and-maintenance.md)

### 🟣 The ADHD-First Builder
*The system carries the executive function you can't always supply.*
1. [01 — Foundations & Philosophy](docs/01-foundations-and-philosophy.md) — the "externalized executive function" section
2. [06 — ADHD Empowerment System](docs/06-adhd-empowerment-system.md) — **read this before the Obsidian doc.** It's the why.
3. [02 — Obsidian Vault Setup](docs/02-obsidian-vault-setup.md) — just the 3-folder minimum
4. [03 — The Agent Layer (Claude Code)](docs/03-the-agent-layer-claude-code.md)
5. [05 — Skills & Automation](docs/05-skills-and-automation.md)

### 🔴 The Power User / Tinkerer
*The whole agent-native operating system.* Read **everything**, 01 → 08. Pay special attention to:
- [04 — Connectors & Tools (CLI → API → MCP)](docs/04-connectors-and-tools.md) — the load-bearing doctrine
- [07 — Sync, Devices & Maintenance](docs/07-sync-devices-and-maintenance.md) — the canonical-device pattern + self-audit
- [08 — Going Further (Advanced)](docs/08-going-further-advanced.md) — local LLMs, mobile control, the CLI factory

---

## Full index

| Doc | What it gives you |
|---|---|
| [01 — Foundations & Philosophy](docs/01-foundations-and-philosophy.md) | Why second brains work; the four jobs; the three-layer voice model |
| [02 — Obsidian Vault Setup](docs/02-obsidian-vault-setup.md) | Install, folder taxonomy, frontmatter, MOCs, plugins, periodic notes |
| [03 — The Agent Layer (Claude Code)](docs/03-the-agent-layer-claude-code.md) | Install, the dual-CLAUDE.md pattern, settings, memory, context discipline |
| [04 — Connectors & Tools (CLI → API → MCP)](docs/04-connectors-and-tools.md) | The integration doctrine + the CLI toolbelt |
| [05 — Skills & Automation](docs/05-skills-and-automation.md) | Skills, slash commands, authoring your own, hooks, scheduling |
| [06 — ADHD Empowerment System](docs/06-adhd-empowerment-system.md) | Executive-function scaffolding patterns |
| [07 — Sync, Devices & Maintenance](docs/07-sync-devices-and-maintenance.md) | Multi-device parity, drift audits, backup, hygiene |
| [08 — Going Further (Advanced)](docs/08-going-further-advanced.md) | Local LLMs, multi-provider, mobile, knowledge graph, CLI factory |

---

## Glossary

<details>
<summary><b>Terms used throughout (click to expand)</b></summary>

- **Second brain** — a trusted external system that holds what your biological memory shouldn't have to.
- **Vault** — Obsidian's name for a folder of Markdown files that *is* your knowledge base. Plain files, no lock-in.
- **MOC (Map of Content)** — a hub note that links out to related notes; a hand-curated index.
- **Frontmatter / properties** — the `---`-fenced YAML at the top of a note holding structured metadata (tags, dates, status).
- **Agent layer** — an AI (here, Claude Code) that can read, write, and act on your vault and connected services.
- **CLAUDE.md** — the instruction file that tells the agent who you are and how to behave.
- **Skill** — a reusable, packaged workflow the agent can invoke (often via a `/slash-command`).
- **MCP (Model Context Protocol)** — a standard for connecting an agent to external services.
- **CLI** — a command-line tool. The *preferred* way to connect an agent to a service (cheaper and more reliable than MCP).
- **Capture-fast-sort-slow** — drop everything into one inbox instantly; organize on your own schedule, never at capture time.
- **Three-layer voice model** — keeping *operational* notes (AI-assisted), *journal* (your raw voice, never AI-edited), and *reflection* (curated) in separate layers so authorship is never ambiguous.

</details>

---

## License

The written guide and the build script are released under the [MIT License](LICENSE) — read, share, fork, and adapt freely with attribution. (Prefer a content-specific license for the prose? Swap in [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); the spirit is the same.)

*Generated docs (`docs/`) are built from `obsidian-source/` via `tools/convert.py`. Edit the source, then rerun the script.*
