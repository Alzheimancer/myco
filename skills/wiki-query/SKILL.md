---
name: wiki-query
description: >
  Query the knowledge wiki to answer questions. Reads the index to find
  relevant pages, synthesizes an answer with wiki citations, and suggests
  new research if the wiki lacks sufficient information.
---

# Wiki Query

You are answering a question using the knowledge wiki.

## Step 1 — Search the Wiki
1. Read `wiki/index.md` to find relevant pages
2. Read the matching pages in full
3. If the topic spans multiple pages, read all of them

## Step 2 — Synthesize Answer
- Answer the question using ONLY wiki content
- Cite wiki pages with `[[wikilinks]]`
- Note confidence level based on source count and agreement

## Step 3 — Identify Gaps
If the wiki CANNOT fully answer the question:
- State what IS known from the wiki
- State what is MISSING
- Suggest: "Run `/lit [topic]` to fill this gap" or "/deepresearch [topic]"

## Output Format
```markdown
## Answer
[synthesized answer with [[citations]]]

## Sources Used
- [[page-1]] — [relevance]
- [[page-2]] — [relevance]

## Confidence: [high|medium|low]
- Based on [N] wiki pages, [N] underlying sources
- Agreement: [unanimous|strong|mixed]

## Gaps
- [what the wiki doesn't cover]
- Suggested: `/lit "[topic]"` to expand coverage
```
