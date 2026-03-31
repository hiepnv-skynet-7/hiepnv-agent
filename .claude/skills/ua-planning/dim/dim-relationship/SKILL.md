---
name: dim-relationship
description: "(20) Extract relationship and action dimensions from user segments."
argument-hint: "<project code>"
---

## Step 20: Dim Relationship of Character

Extract relationship and action dimensions for UA creative targeting.

---

## Input Requirements

- `projects/{project}/plan/research/user-research.md` — (1) Geographic/Demographic/Psycho
- `projects/{project}/plan/research/product-research.md` — (3) User segments & target countries

---

## Output

Appends to:
```
projects/{project}/plan/ua-planning/dimension-analysis.md
```

Section: `## (20) Relationship Dimensions`

---

## Extraction Logic

| Source | Output |
|--------|--------|
| (3) User segments | Target relationships (parent-child, couple, etc.) |
| (1) Psychographic | Emotional triggers |
| (1) Use case | Relevant actions |

---

## Relationship Types

Common relationship dimensions to consider:

| Category | Examples |
|----------|----------|
| Family | Parent-child, Grandparent-grandchild, Siblings |
| Romantic | Couple, Newlyweds, Long-term partners |
| Social | Friends, Best friends, Group |
| Professional | Colleagues, Mentor-mentee |
| Self | Self-care, Solo |

---

## Action Types

Common action dimensions to consider:

| Category | Examples |
|----------|----------|
| Celebration | Gifting, Surprising, Celebrating |
| Memory | Remembering, Honoring, Preserving |
| Communication | Sharing, Connecting, Expressing |
| Creation | Making, Designing, Transforming |

---

## Output Template

```markdown
## (20) Relationship Dimensions

### Relationships
| Priority | Relationship | Target Demo | Emotional Trigger |
|----------|--------------|-------------|-------------------|
| 1 | [e.g., Parent-child] | [segment] | [e.g., Love, Pride] |
| 2 | [e.g., Couple] | [segment] | [e.g., Romance, Nostalgia] |
| 3 | [e.g., Friends] | [segment] | [e.g., Fun, Bonding] |

### Actions
| Priority | Action | Pair With | Emotion |
|----------|--------|-----------|---------|
| 1 | [e.g., Gifting] | [relationship] | [emotion] |
| 2 | [e.g., Surprising] | [relationship] | [emotion] |
| 3 | [e.g., Celebrating] | [relationship] | [emotion] |

### Interaction Patterns
| Interaction | Relationship Match | Use Case |
|-------------|-------------------|----------|
| [pattern] | [relationship] | [use case from (1)] |
```

---

## Emotional Trigger Reference

| Emotion | Best For | Creative Hook |
|---------|----------|---------------|
| Nostalgia | Memory preservation | "Remember when..." |
| Pride | Achievement/milestones | "Look how far..." |
| Love | Family/romantic | "Show them you care..." |
| Fun | Friends/social | "Make memories..." |
| Surprise | Gifting | "Imagine their face..." |

---

## Rules

- Relationships must align with target user segments
- Each relationship needs an emotional trigger
- Actions should pair naturally with relationships
- Prioritize based on segment size and conversion potential
- Label all data with source color code
