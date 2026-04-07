---
name: wiki-ingest
description: >
  Ingest a source document into the wiki. Reads the source, extracts key
  information, creates or updates wiki pages, maintains cross-references,
  and updates the index and log. Use when dropping a new paper, article,
  or document into raw/ for processing.
---

# Wiki Ingest

You are ingesting a new source into the knowledge wiki.

## Step 1 — Read Source
1. Read the source document from `raw/` or the provided URL
2. Identify: type (paper, article, blog, docs), authors, date, venue

## Step 2 — Discuss (if interactive)
If the user is present, briefly discuss:
- What are the 3 key takeaways?
- Does this contradict anything in the wiki?
- What existing pages should be updated?

## Step 3 — Create Summary Page
Create a page in the appropriate wiki directory:

For papers → `wiki/papers/[first-author]-[year].md`:
```markdown
---
title: "[Paper Title]"
type: paper
authors: ["Author1", "Author2"]
year: 2024
venue: "NeurIPS 2024"
url: "https://arxiv.org/abs/..."
created: [today]
updated: [today]
tags: [tag1, tag2]
confidence: high
---

# [Paper Title]

## Key Claims
- Claim 1 (supported by: Section 3, Table 2)
- Claim 2

## Methodology
[Summary of approach]

## Results
[Key numbers and benchmarks]

## Limitations
[What the authors acknowledge]

## Connections
- Builds on: [[related-paper]]
- Contradicts: [[other-paper]] on [specific point]
- Related concepts: [[concept1]], [[concept2]]
```

## Step 4 — Update Existing Pages
For each concept or method mentioned:
1. Check if a page exists in `wiki/concepts/` or `wiki/methods/`
2. If yes → update it with new information from this source
3. If no → create a new page
4. Add `[[wikilinks]]` in both directions

## Step 5 — Check for Contradictions
Compare claims in the new source against existing wiki pages:
- If a contradiction is found, note it on BOTH pages
- Use format: `> ⚠️ **Contradiction**: [[source-a]] claims X, but [[source-b]] claims Y`

## Step 6 — Update Index
Append new entries to `wiki/index.md` under the correct section.

## Step 7 — Update Log
Prepend to `wiki/log.md`:
```markdown
## [YYYY-MM-DD] ingest | [Source Title]
- Created: [list of new pages]
- Updated: [list of updated pages]
- Contradictions found: [yes/no, details]
- Sources: 1 [type]
```

## Safety
- Never modify files in `raw/` — sources are immutable
- Max 15 pages touched per ingest (configurable in config.yaml)
- Always preserve existing content when updating — append, don't overwrite
