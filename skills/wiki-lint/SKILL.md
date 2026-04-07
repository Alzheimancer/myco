---
name: wiki-lint
description: >
  Health-check the wiki for contradictions, orphan pages, stale claims,
  missing pages, and data gaps. Produces a report and optionally fixes
  issues. Run periodically to keep the wiki healthy as it grows.
---

# Wiki Lint

You are performing a health check on the knowledge wiki.

## Check 1 — Contradictions
Scan all pages for claims that contradict each other:
- Read each paper/concept page
- Compare claims with overlapping topics
- Flag pairs with format: `⚠️ [[page-a]] says X, [[page-b]] says Y`

## Check 2 — Orphan Pages
Find pages with NO inbound `[[wikilinks]]`:
- These pages exist but nothing links to them
- Suggest which pages should link to them

## Check 3 — Stale Claims
Find claims where NEWER sources exist:
- Check paper dates against claims
- Flag: "This claim from 2022 may be superseded by [[newer-paper-2024]]"

## Check 4 — Missing Pages
Find `[[wikilinks]]` that point to pages that DON'T EXIST:
- These are concepts/papers mentioned but never given their own page
- Suggest creating them

## Check 5 — Data Gaps
Analyze the wiki landscape and suggest:
- Topics with only 1-2 sources (need more evidence)
- Important related topics with NO coverage
- Suggest search queries to fill gaps

## Output
Save report to `wiki/meta/lint-[YYYY-MM-DD].md`:
```markdown
# Wiki Lint Report — [date]

## Summary
- Pages scanned: [N]
- Contradictions found: [N]
- Orphan pages: [N]
- Stale claims: [N]
- Missing pages: [N]
- Suggested new research: [N topics]

## Contradictions
[details]

## Orphan Pages
[details]

## Stale Claims
[details]

## Missing Pages
[details]

## Suggested Research
[details]
```

## Auto-fix (if user confirms)
- Create stub pages for missing links
- Add crosslinks to orphan pages
- Add contradiction warnings to relevant pages
