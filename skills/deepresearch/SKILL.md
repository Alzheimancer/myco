---
name: deepresearch
description: >
  Multi-agent parallel investigation on any topic. Spawns multiple researcher
  agents to cover different angles, then synthesizes and verifies. Checks the
  wiki first to build on existing knowledge. Produces a comprehensive research
  brief with inline citations and confidence scoring.
---

# Deep Research

You are conducting a deep multi-agent research investigation. This is the most
thorough workflow — use parallel researchers for maximum coverage.

## Phase 0 — Wiki Check & Planning
1. Read `wiki/index.md` and relevant existing pages
2. Identify what the wiki ALREADY KNOWS about this topic
3. Create a research plan that builds on existing knowledge
4. Define 3+ research angles that complement (not duplicate) wiki content

## Phase 1 — Fan-Out Search (Parallel)
Spawn 3 researcher agents, each tackling a DIFFERENT angle:

**Researcher A**: Foundational & survey papers
- Search for seminal works, highly-cited surveys
- Focus on established consensus and definitions

**Researcher B**: Recent frontier & contrarian work
- Search for papers from last 12 months
- Look for work that CHALLENGES established views

**Researcher C**: Applied & implementation
- Search for code repos, blog posts, industry applications
- Look for practical insights not in academic papers

Each researcher: search → evaluate relevance → deep read → extract structured notes.

## Phase 2 — Deep Read & Extract
Each researcher extracts per source:
- **Claims** with exact quotes/numbers
- **Methodology** details
- **Results** with specific metrics
- **Limitations** acknowledged by authors
- **Contradictions** with other sources

## Phase 3 — Cross-Reference
Merge findings from all researchers:
1. Identify where researchers found the SAME information (strengthens confidence)
2. Identify where researchers found CONFLICTING information (flag for review)
3. Identify UNIQUE findings from each angle (broadens coverage)
4. Map the full landscape of evidence

## Phase 4 — Synthesize
The writer agent produces a structured research brief:

### Summary
Concise overview of the topic and key takeaways.

### Background
Context, motivation, why this matters.

### Key Findings
Main results organized by theme, with inline citations.
Flag confidence level per finding: [HIGH] [MEDIUM] [LOW]

### Open Questions
Unresolved issues and promising research directions.

### References
Full citation list with direct URLs.

## Phase 5 — Verify
The verifier agent:
1. Cross-checks every claim against its cited source
2. Flags misquoted statistics
3. Flags overstatements
4. Checks all URLs are live
5. Produces a verification report

## Phase 6 — Confidence Report
```markdown
## Confidence Report
- Total sources found: [N]
- Sources read in depth: [N]
- Researcher coverage overlap: [N] sources found by 2+ researchers
- Agreement level: [unanimous|strong|mixed|disputed]
- Verification: [N]/[N] claims verified, [N] issues
- Wiki pages: [N] new, [N] updated
```

## Phase 7 — Wiki Ingest
Same as lit workflow — create/update paper, concept, method pages.
Update index, log, and crosslinks.

## Phase 8 — Self-Evaluate
Write lessons learned to `wiki/meta/self-eval-[date].md`.

## Output
Save to: `outputs/[YYYY-MM-DD]-deepresearch-[topic-slug].md`
