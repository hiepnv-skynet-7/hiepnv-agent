---
name: update-dims
description: "(29) Add new dimensions discovered from social listening creatives."
argument-hint: "<project code>"
---

## Step 29: Update Dims from Social Listening

Add new relationship and action dimensions discovered from top-performing creatives.

---

## Input Requirements

- `projects/{project}/plan/ua-planning/social-listening/choice-creative.md` — (25)
- `projects/{project}/plan/ua-planning/dimension-analysis.md` — Current dims
- `.claude/skills/ua-planning/dim/references/dimension-taxonomy.md` — Master taxonomy

---

## Output

Updates:
```
projects/{project}/plan/ua-planning/dimension-analysis.md
```

Section: `## (29) Social Listening Updates`

---

## Process

### 1. Extract Dimensions from Top Creatives

From (25) Choice Creative output:
- Identify all relationship types used in top performers
- Identify all actions depicted in top performers
- Note character combinations not in current taxonomy

### 2. Compare Against Current Taxonomy

```
For each creative dimension:
  IF dimension NOT IN current_taxonomy:
    Mark as NEW
    Record source creative
    Record performance metrics
  ELSE:
    Skip (already tracked)
```

### 3. Validate New Dimensions

| Check | Criteria | Action |
|-------|----------|--------|
| Performance | CTR > baseline? | Include if yes |
| Frequency | Appears in 2+ creatives? | Higher confidence |
| Fit | Matches target segments? | Include if yes |

### 4. Add to Taxonomy

For validated new dimensions:
- Assign Dim ID (RL-NEW-xx, AC-NEW-xx)
- Document source creative
- Record performance data

---

## Output Template

```markdown
## (29) Social Listening Updates

**Update Date:** [date]
**Source:** Social Listening Session [date]
**Creatives Analyzed:** [count]

---

### New Relationships Discovered

| Dim ID | Relationship | Source Creative | Performance | Status |
|--------|--------------|-----------------|-------------|--------|
| RL-NEW-01 | [e.g., Pet-owner] | [creative link] | CTR: x.x% | Added |
| RL-NEW-02 | [e.g., Roommates] | [creative link] | CTR: x.x% | Added |

### New Actions Discovered

| Dim ID | Action | Source Creative | Performance | Status |
|--------|--------|-----------------|-------------|--------|
| AC-NEW-01 | [e.g., Unboxing] | [creative link] | CTR: x.x% | Added |
| AC-NEW-02 | [e.g., Reacting] | [creative link] | CTR: x.x% | Added |

### New Character Combinations

| Combo | Source Creative | Performance | Status |
|-------|-----------------|-------------|--------|
| [e.g., Gen Z + Pet] | [link] | CTR: x.x% | Added |

---

### Rejected Dimensions

| Dimension | Reason | Creative |
|-----------|--------|----------|
| [dim] | [low performance / poor fit] | [link] |

---

### Taxonomy Update Log

| Action | Before | After | Date |
|--------|--------|-------|------|
| Added RL-NEW-01 | - | Pet-owner | [date] |
| Added AC-NEW-01 | - | Unboxing | [date] |
```

---

## Integration Checklist

- [ ] New dims added to `dimension-analysis.md`
- [ ] Master taxonomy updated (`references/dimension-taxonomy.md`)
- [ ] Creative matrix updated with new combinations
- [ ] Production team notified of new dims

---

## Rules

- Only add dimensions from top-performing creatives (CTR > baseline)
- Require at least 2 creative examples for high-confidence additions
- Always record source creative and performance data
- Update master taxonomy after adding new dims
- Label source: 🔵 Social Listening
