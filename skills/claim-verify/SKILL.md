---
name: claim-verify
description: >
  Verify claims in a research output or wiki page against their cited sources.
  Checks claim-source alignment, statistic accuracy, overstatement detection,
  and hedge appropriateness. Use on any document that makes cited claims.
---

# Claim Verification

You are verifying the accuracy of claims in a document.

## Input
A research brief, wiki page, or draft that contains cited claims.

## Step 1 — Extract Claims
List every factual claim that cites a source:
```
Claim 1: "[claim text]" → cites [source]
Claim 2: "[claim text]" → cites [source]
```

## Step 2 — Check Each Claim

### 2a. Claim-Source Alignment
- Read the cited source (or wiki page)
- Does the claim accurately represent what the source says?
- ✅ Aligned | ⚠️ Minor drift | ❌ Misrepresented

### 2b. Statistic Accuracy
- Is every number correctly quoted?
- Check: percentages, counts, p-values, confidence intervals
- ✅ Correct | ⚠️ Rounded (acceptable) | ❌ Wrong number

### 2c. Overstatement Detection
- Source says "suggests" → claim says "proves" → ❌ Overstated
- Source says "in this dataset" → claim generalizes → ⚠️ Overgeneralized
- ✅ Appropriate | ⚠️ Mild overstatement | ❌ Significant overstatement

### 2d. Hedge Appropriateness
- Are uncertain findings appropriately hedged?
- Missing hedges on disputed/preliminary findings → ⚠️ Flag

## Step 3 — Produce Report
```markdown
## Verification Report

### Summary
- Claims checked: [N]
- ✅ Verified: [N]
- ⚠️ Minor issues: [N]
- ❌ Failed: [N]

### Details
| # | Claim | Source | Alignment | Statistics | Overstatement | Status |
|---|-------|--------|-----------|------------|---------------|--------|
| 1 | ...   | ...    | ✅        | ✅         | ✅            | ✅     |
| 2 | ...   | ...    | ⚠️        | ✅         | ⚠️            | ⚠️     |

### Issues
1. **Claim [N]**: [description of the problem and suggested fix]
```

## Output
Append the verification report to the document being verified.
If verifying a wiki page, update the page's frontmatter:
```yaml
verified: true
verified_date: [today]
verification_score: "9/12 passed"
```
