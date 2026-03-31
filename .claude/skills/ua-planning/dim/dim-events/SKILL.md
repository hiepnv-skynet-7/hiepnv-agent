---
name: dim-events
description: "(21) Extract event dimensions (holidays, cultural events) from target countries."
argument-hint: "<project code>"
---

## Step 21: Main Event of Countries

Extract event dimensions based on target countries for seasonal UA campaigns.

---

## Input Requirements

- `projects/{project}/plan/research/market-research.md` — (2) Top paid countries
- `projects/{project}/plan/research/product-research.md` — (3) Target countries

---

## Output

Appends to:
```
projects/{project}/plan/ua-planning/dimension-analysis.md
```

Section: `## (21) Event Dimensions`

---

## Extraction Logic

| Source | Output |
|--------|--------|
| (3) Target countries | Country-specific holidays |
| (3) Target countries | Cultural events |
| (2) Market data | Seasonal trends |

---

## Event Categories

### Global Events (All Markets)
| Event | Period | Priority |
|-------|--------|----------|
| New Year | Dec 31 - Jan 1 | High |
| Valentine's Day | Feb 14 | High |
| Mother's Day | May (varies) | High |
| Father's Day | June (varies) | Medium |
| Halloween | Oct 31 | Medium |
| Christmas | Dec 25 | High |

### Regional Events

**US:**
| Event | Period | Priority |
|-------|--------|----------|
| Independence Day | Jul 4 | Medium |
| Thanksgiving | Nov (4th Thu) | High |
| Memorial Day | May (last Mon) | Low |

**SEA:**
| Event | Period | Priority |
|-------|--------|----------|
| Lunar New Year | Jan-Feb | High |
| Songkran | Apr 13-15 | High (TH) |
| Eid | Varies | High (MY, ID) |

**Europe:**
| Event | Period | Priority |
|-------|--------|----------|
| Easter | Mar-Apr | Medium |
| Summer Holidays | Jul-Aug | Medium |

---

## Output Template

```markdown
## (21) Event Dimensions

### By Country
| Country | Q1 Events | Q2 Events | Q3 Events | Q4 Events |
|---------|-----------|-----------|-----------|-----------|
| US | Valentine's, Presidents' Day | Easter, Mother's Day, Memorial Day | Independence Day, Labor Day | Halloween, Thanksgiving, Christmas |
| SEA | Lunar New Year, Valentine's | Songkran, Mother's Day | [varies] | Christmas, Year End |

### Life Milestones (Evergreen)
| Event | Relationship Match | Priority |
|-------|-------------------|----------|
| Birthday | All | High |
| Wedding | Couple | High |
| Graduation | Parent-child, Self | Medium |
| Anniversary | Couple, Family | Medium |
| Baby Shower | Family, Friends | Medium |

### Event Calendar
| Month | Primary Event | Secondary Events | Campaign Focus |
|-------|---------------|------------------|----------------|
| Jan | New Year | Lunar New Year (SEA) | Fresh start, Memories |
| Feb | Valentine's Day | | Romance, Love |
| ... | | | |

### Seasonal Trends
| Season | Theme | Best Relationships | Best Actions |
|--------|-------|-------------------|--------------|
| Spring | Renewal | Family | Celebrating |
| Summer | Fun | Friends | Adventure |
| Fall | Gratitude | Family | Remembering |
| Winter | Giving | All | Gifting |
```

---

## Campaign Planning Matrix

| Event | Lead Time | Creative Theme | CTA Focus |
|-------|-----------|----------------|-----------|
| Major Holiday | 2-3 weeks | Gift/Memory | "Give the gift of..." |
| Minor Event | 1 week | Timely | "Celebrate with..." |
| Life Milestone | Evergreen | Personal | "Capture the moment..." |

---

## Rules

- Prioritize events based on target country revenue potential
- Include both cultural and life milestone events
- Plan lead time for creative production
- Cross-reference with relationship dims for best pairings
- Label all data with source color code
