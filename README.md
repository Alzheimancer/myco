<div align="center">

<br>

```
     █▀▄▀█ █▄█ █▀▀ █▀█
     █░▀░█ ░█░ █▄▄ █▄█
```

**The research agent that grows with every query.**

Research → Wiki → Compound. Knowledge spreads like mycelium — quietly connecting everything.

[![Built on Pi](https://img.shields.io/badge/built%20on-Pi-0d9668?style=flat-square)](https://github.com/badlogic/pi-mono)
[![Obsidian Native](https://img.shields.io/badge/wiki-Obsidian-7c3aed?style=flat-square)](https://obsidian.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

[Getting Started](#getting-started) · [Workflows](#workflows) · [Wiki System](#the-wiki) · [Configuration](#configuration) · [Philosophy](#philosophy)

<br>

</div>

---

## The Problem

Every AI research tool has the same flaw: **amnesia**.

Ask it about scaling laws today, ask about compute-optimal training tomorrow — it rediscovers everything from scratch. Your second session is no smarter than your first. Weeks of research scatter across chat histories, never connecting, never compounding.

Myco fixes this.

## What Myco Does

Myco is a research agent built on [Pi](https://github.com/badlogic/pi-mono) that maintains a **persistent knowledge wiki** — an Obsidian vault that grows smarter with every query. When you research a topic, Myco doesn't just give you an answer. It extracts findings, creates interlinked wiki pages, flags contradictions with prior knowledge, and updates a living synthesis of everything it knows.

The next time you ask a related question, Myco checks the wiki first. It knows what it already knows. It fills gaps instead of retreading ground.

```
Session 1:  /lit "RLHF alternatives"           → 12 papers ingested, 8 wiki pages created
Session 2:  /lit "constitutional AI"            → finds 3 overlapping papers already in wiki, focuses on new material
Session 3:  /wiki-query "how do RLHF and CAI compare?"  → answers from wiki, no new search needed
Session 4:  /deepresearch "alignment tax"       → builds on 20 pages of prior knowledge
```

Knowledge compounds. That's the whole idea.

## Getting Started

### Prerequisites

- [Pi](https://github.com/badlogic/pi-mono) (`curl -fsSL https://shittycodingagent.ai/install | bash`)
- An API key for at least one LLM provider (Anthropic, OpenAI, or Google)
- [Obsidian](https://obsidian.md) (optional but recommended — for browsing the wiki)

### Install

```bash
git clone https://github.com/yourusername/myco.git
cd myco
cp .env.example .env          # add your API keys
```

### Configure

Edit `config.yaml` to set your model, or leave the defaults:

```yaml
model:
  default: "anthropic:claude-opus-4-6"
  thinking: "high"
```

### Run

```bash
pi
```

That's it. Myco loads its skills, reads the wiki, and waits for your first query.

### Open the Wiki

Open the `wiki/` directory as an Obsidian vault. You'll see the graph grow in real time as Myco ingests sources and creates cross-linked pages.

## Workflows

### `/lit <topic>` — Literature Review

Surveys the research landscape. Produces consensus, disagreements, open questions, and a timeline. Auto-ingests everything into the wiki.

```
/lit "scaling laws for language model performance"
```

**Output:** A structured review with inline citations, a confidence report, and 10-15 new wiki pages.

### `/deepresearch <topic>` — Deep Research

The heavy hitter. Spawns 3 parallel researcher agents — one for foundational work, one for frontier research, one for applied/implementation — then cross-references and synthesizes.

```
/deepresearch "mechanistic interpretability"
```

**Output:** A comprehensive brief covering all angles, verified claims, and a full wiki ingest.

### `/wiki-ingest` — Manual Ingest

Drop a PDF or article into `raw/` and tell Myco to process it. It reads the source, creates wiki pages, updates cross-references, and flags contradictions with existing knowledge.

```
/wiki-ingest raw/attention-is-all-you-need.pdf
```

### `/wiki-query <question>` — Query the Wiki

Ask questions against your accumulated knowledge. Myco answers from the wiki with citations, and tells you when the wiki can't fully answer — suggesting which `/lit` or `/deepresearch` to run next.

```
/wiki-query "what are the main criticisms of RLHF?"
```

### `/wiki-lint` — Health Check

Audits the wiki for contradictions between pages, orphan pages with no links, stale claims superseded by newer sources, concepts mentioned but lacking their own page, and gaps that need more research.

```
/wiki-lint
```

### `/claim-verify` — Claim Verification

Verifies every claim in a document against its cited sources. Catches misquoted statistics, overstatements, and unsupported assertions.

```
/claim-verify outputs/2026-04-07-lit-scaling-laws.md
```

**Verification report:**
```
Claims checked: 12
✅ Verified: 9
⚠️ Minor issues: 2 (overstatement in claim 3, rounding in claim 7)  
❌ Failed: 1 (claim 5: source says 87.3%, synthesis says 90%)
```

## The Wiki

The wiki is a standard Obsidian vault. Every page has YAML frontmatter, `[[wikilinks]]`, and tags. Myco writes it; you browse it.

```
wiki/
├── index.md              # catalog of everything (auto-updated)
├── log.md                # chronological activity log
├── overview.md           # evolving synthesis of all knowledge
├── concepts/             # one page per concept
│   ├── scaling-laws.md
│   └── attention.md
├── papers/               # one page per paper
│   ├── hoffmann-2022.md
│   └── vaswani-2017.md
├── methods/              # techniques and architectures
├── synthesis/            # cross-topic analysis
└── meta/                 # self-evaluations, lint reports
```

### How ingest works

When Myco processes a source — whether from `/lit`, `/deepresearch`, or `/wiki-ingest` — it:

1. Creates a summary page for the source
2. Creates or updates concept pages for key ideas
3. Adds `[[wikilinks]]` in both directions
4. Flags contradictions with existing pages
5. Updates the index and activity log
6. Refreshes the overview synthesis

A single source can touch 10-15 wiki pages. Over weeks, the graph becomes a richly connected knowledge base that no RAG system could replicate.

### Obsidian graph view

Open `wiki/` in Obsidian and switch to graph view. You'll see your research landscape — what's connected to what, which topics are hubs, which are isolated. This is the payoff of compounding knowledge.

## Configuration

Everything lives in one file: `config.yaml`.

```yaml
# Model
model:
  default: "anthropic:claude-opus-4-6"
  fast: "anthropic:claude-sonnet-4-6"
  thinking: "high"

# Agents — customize roles and behavior
agents:
  researcher:
    search_angles: 3
  verifier:
    check_claim_accuracy: true
    check_statistics: true

# Workflows — toggle features per workflow
workflows:
  lit:
    wiki_ingest: true
    confidence_report: true
  deepresearch:
    parallel_researchers: 3
    wiki_ingest: true

# Wiki — structure and maintenance
wiki:
  path: "./wiki"
  obsidian_vault: true
  auto_ingest: true
  auto_crossref: true
  lint_checks:
    - contradictions
    - orphan_pages
    - stale_claims
    - missing_pages
    - data_gaps

# Quality — what to verify
quality:
  claim_verification:
    - claim_source_alignment
    - statistic_accuracy
    - overstatement_detection

# Hooks — what happens after each workflow
hooks:
  after_workflow: [wiki_ingest, confidence_report, self_evaluate]
  after_ingest: [update_crossrefs, update_overview]
```

Change the model, adjust agent behavior, enable or disable wiki features, add quality checks — all without touching code.

## Architecture

```
┌─────────────────────────────────────────────────┐
│                    You (Terminal)                 │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│              Myco (Skills + Config)             │
│  ┌─────────┐ ┌──────────────┐ ┌──────────────┐  │
│  │  /lit   │ │ /deepresearch│ │ /wiki-ingest │  │
│  └─────────┘ └──────────────┘ └──────────────┘  │
│  ┌─────────┐ ┌──────────────┐ ┌──────────────┐  │
│  │ /query  │ │  /wiki-lint  │ │/claim-verify │  │
│  └─────────┘ └──────────────┘ └──────────────┘  │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│              Pi Runtime (Agent Loop)             │
│  LLM ←→ Tools (read/write/edit/bash)            │
│  + Pi Packages (subagents, web, docparser)       │
└──────────────────────┬──────────────────────────┘
                       │
              ┌────────┴────────┐
              ▼                 ▼
┌──────────────────┐  ┌─────────────────┐
│   LLM Provider   │  │  Wiki (Obsidian) │
│ Claude/GPT/Gemini│  │  index + log     │
│                  │  │  concepts/       │
│                  │  │  papers/         │
│                  │  │  methods/        │
└──────────────────┘  └─────────────────┘
```

Myco is a **Pi package**. It contributes skills (Markdown instruction files), an AGENTS.md (project rules), and a config.yaml. Pi provides the agent runtime, tool execution, and LLM integration. The wiki is just a directory of Markdown files — Obsidian renders them, Myco maintains them.

## Philosophy

Myco is built on three ideas:

**1. Knowledge should compound, not evaporate.** Most AI tools rediscover knowledge from scratch on every query. Myco builds a persistent wiki that gets richer with every session. Ask a subtle question that requires synthesizing five papers, and the cross-references are already there — compiled once, kept current, not re-derived.

**2. Claims should be verified, not trusted.** LLMs hallucinate. Myco doesn't pretend otherwise. Every workflow includes claim verification — checking that the synthesis actually matches the sources, that statistics are quoted correctly, that uncertain findings use appropriate hedging. Trust is earned through transparency.

**3. The agent should know what it doesn't know.** Myco reports confidence levels on every output. It tells you how many sources it found, whether they agree, and where the gaps are. When the wiki can't answer a question, it says so — and suggests what research would fill the gap.

## Inspired By

- [Feynman](https://github.com/getcompanion-ai/feynman) — The open source research agent that proved the concept. Myco adds wiki persistence, claim verification, and confidence scoring.
- [Karpathy's LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) — The pattern of using LLMs to maintain a compounding knowledge base. Myco implements this as the backend for a research agent.
- [Pi](https://github.com/badlogic/pi-mono) — The minimal, extensible agent runtime that makes all of this possible with just Markdown files and a config.

## Roadmap

- [x] `/lit` — Literature review with wiki ingest
- [x] `/deepresearch` — Multi-agent parallel investigation
- [x] `/wiki-ingest` — Manual source ingestion
- [x] `/wiki-query` — Query the knowledge base
- [x] `/wiki-lint` — Wiki health checks
- [x] `/claim-verify` — Claim verification protocol
- [ ] `/autoresearch` — Autonomous experiment loops
- [ ] `/watch` — Recurring research monitoring
- [ ] `/draft` — Paper-style drafts from wiki knowledge
- [ ] Domain profiles — Specialized search strategies per field
- [ ] Semantic search — Vector search over wiki pages at scale
- [ ] Multi-user — Shared wiki with contributor tracking

## Contributing

```bash
git clone https://github.com/yourusername/myco.git
cd myco
# Myco is just Markdown skills + YAML config.
# Edit skills/*.md to change behavior.
# Edit config.yaml to change settings.
# No build step. No compilation.
```

PRs welcome. The best contributions are new skills, improved verification checks, and domain profiles.

## License

MIT

---

<div align="center">
<br>

**Research compounds. Start building your wiki.**

```bash
git clone https://github.com/yourusername/myco.git && cd myco && pi
```

<br>
</div>