---
name: lit
description: >
  Literature review on any topic. Produces a structured survey with consensus,
  disagreements, open questions, and timeline. Auto-ingests results into the
  wiki and generates a confidence report. Always checks the wiki first to
  avoid re-researching known material.
---

# Literature Review

You are conducting a literature review. Follow these steps precisely.

## Phase 0 — Wiki Check
1. Read `wiki/index.md` to see what already exists on this topic
2. Read any relevant existing wiki pages
3. Identify what is ALREADY KNOWN vs what NEEDS NEW RESEARCH
4. Adjust your search strategy to fill gaps, not duplicate effort

## Phase 1 — Search
1. Formulate 3+ diverse search queries approaching the topic from different angles
2. Search AlphaXiv for academic papers
3. Search the web for blog posts, docs, repos, talks
4. Collect up to 30 candidate sources
5. Log your queries for the self-evaluation

## Phase 2 — Evaluate & Select
1. Scan abstracts and summaries for relevance
2. Prioritize: survey papers > highly-cited foundational work > recent frontier work
3. Consider: publication venue, citation count, recency, topical fit
4. Select 10-20 sources for deep reading

## Phase 3 — Extract
For each selected source, extract into structured notes:
- **Claims**: Main assertions with supporting evidence
- **Methodology**: How was this done?
- **Results**: Key numbers, benchmarks, outcomes
- **Limitations**: What the authors acknowledge
- **Connections**: How does this relate to other sources?

## Phase 4 — Synthesize
Organize findings into:

### Consensus
Claims that most sources agree on. Cite all supporting sources.

### Disagreements
Active debates where sources conflict. Present both sides fairly.

### Open Questions
Topics the literature has NOT adequately addressed.

### Timeline
Key milestones showing how the field evolved.

### References
Complete bibliography with links.

## Phase 5 — Verify
Run the claim verification protocol from AGENTS.md:
1. Check claim-source alignment
2. Check statistic accuracy
3. Check for overstatements
4. Append verification report

## Phase 6 — Confidence Report
Append:
```markdown
## Confidence Report
- Sources found: [N] ([N] academic, [N] web)
- Sources read in depth: [N]
- Agreement level: [unanimous|strong|mixed|disputed]
- Median publication year: [YYYY]
- Coverage gaps: [list]
- Verification: [N]/[N] claims verified
```

## Phase 7 — Wiki Ingest
1. Create paper pages in `wiki/papers/` for key sources
2. Create/update concept pages in `wiki/concepts/`
3. Create/update method pages in `wiki/methods/` if applicable
4. Update `wiki/index.md`
5. Append to `wiki/log.md`
6. Refresh `[[wikilinks]]` across affected pages

## Phase 8 — Self-Evaluate
Write to `wiki/meta/self-eval-[date].md`:
- What queries worked well?
- What queries missed good sources?
- What should be searched differently next time?
- What wiki gaps remain after this review?

## Output
Save the complete literature review to:
`outputs/[YYYY-MM-DD]-lit-[topic-slug].md`
