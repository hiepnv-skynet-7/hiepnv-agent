---
name: dim
description: "Dimension analysis for UA creative targeting. Two workflows: (1) Create from user-research, (2) Update from social-listening. Generates character dims, relationship dims, event dims, and video structure dims."
argument-hint: "<project code> [--workflow create|update]"
sub-skills:
  dim-character:
    description: "(19) Extract character dimensions (Age, Gender, Ethnicity)"
    argument-hint: "<project code>"
  dim-relationship:
    description: "(20) Extract relationship and action dimensions"
    argument-hint: "<project code>"
  dim-events:
    description: "(21) Extract event dimensions from target countries"
    argument-hint: "<project code>"
  update-dims:
    description: "(29) Add new dimensions from social listening"
    argument-hint: "<project code>"
  video-structure:
    description: "(30) Add new video structure patterns"
    argument-hint: "<project code>"
---

## Before Starting

Read `../../../rules/operating-model.md` for shared runtime policies.
Read `references/dimension-taxonomy.md` for the full dimension catalog.

---

## Your Mission

Analyze and select targeting dimensions for UA creatives:
<project>
$ARGUMENTS
</project>

---

## Input Requirements

**Workflow 1 (Create):**
- `projects/{project}/plan/research/user-research.md` — (1) Geographic/Demographic/Psycho
- `projects/{project}/plan/research/market-research.md` — (2) Top paid countries
- `projects/{project}/plan/research/product-research.md` — (3) User segments & target countries

**Workflow 2 (Update):**
- `projects/{project}/plan/ua-planning/social-listening/choice-creative.md` — (25)
- `projects/{project}/plan/ua-planning/social-listening/creative-structure.md` — (26)
- Existing `dimension-analysis.md` — Current dims to update

---

## Output Structure

```
projects/{project}/plan/ua-planning/dimension-analysis.md
```

---

## Workflow Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    WORKFLOW 1: CREATE FROM RESEARCH             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  (3) Product Research                                           │
│         │                                                       │
│         ├──► (19) dim-character ──► Age, Gender, Ethnicity     │
│         │                                                       │
│         ├──► (20) dim-relationship ──► Relationships, Actions   │
│         │                                                       │
│         └──► (21) dim-events ──► Country Events, Milestones     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    [dimension-analysis.md]
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    WORKFLOW 2: UPDATE FROM SOCIAL LISTENING     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  (25) Choice Creative ──► (29) update-dims ──► New Dims         │
│                                                                 │
│  (26) Creative Structure ──► (30) video-structure ──► New Patterns │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Workflow 1: Create from Research

Run after product discovery completes. Executes steps 19-21 sequentially.

```bash
# Run all create steps
/dim <project> --workflow create

# Or run individual steps
/dim:dim-character <project>
/dim:dim-relationship <project>
/dim:dim-events <project>
```

| Step | Sub-skill | Input | Output |
|------|-----------|-------|--------|
| (19) | dim-character | (3) User segments | Character dims |
| (20) | dim-relationship | (3) User segments, (1) Psycho | Relationship dims |
| (21) | dim-events | (3) Target countries | Event dims |

---

## Workflow 2: Update from Social Listening

Run after social listening identifies new creative patterns. Executes steps 29-30.

```bash
# Run all update steps
/dim <project> --workflow update

# Or run individual steps
/dim:update-dims <project>
/dim:video-structure <project>
```

| Step | Sub-skill | Input | Output |
|------|-----------|-------|--------|
| (29) | update-dims | (25) Choice Creative | New dims |
| (30) | video-structure | (26) Creative Structure | New patterns |

---

## Output Template

```markdown
# Dimension Analysis — {Project}

## Metadata
- **Created:** [date]
- **Last Updated:** [date]
- **Workflow:** [Create / Update]
- **Data Sources:** [list]

---

## Executive Summary
[2-3 lines on dimension strategy]

---

## Input References
- (1) User Research: `plan/research/user-research.md`
- (2) Market Research: `plan/research/market-research.md`
- (3) Product Research: `plan/research/product-research.md`
- (25) Social Listening Choice: [if Workflow 2]
- (26) Social Listening Structure: [if Workflow 2]

---

## (19) Character Dimensions
[See dim-character/SKILL.md for details]

---

## (20) Relationship Dimensions
[See dim-relationship/SKILL.md for details]

---

## (21) Event Dimensions
[See dim-events/SKILL.md for details]

---

## (29) Social Listening Updates [if applicable]
[See update-dims/SKILL.md for details]

---

## (30) Video Structure Updates [if applicable]
[See video-structure/SKILL.md for details]

---

## Creative Matrix

### Tier 1 Combinations (Must Have)
| Combo ID | Character | Relationship | Action | Event |
|----------|-----------|--------------|--------|-------|
| C01 | | | | |

### Production Volume
| Dimension Type | # Variations |
|----------------|--------------|
| Characters | |
| Relationships | |
| Actions | |
| Events | |
| **Total Combos** | |

---

## Next Steps
- [ ] Generate creative briefs
- [ ] Hand off to creative team
- [ ] Schedule social listening review for updates
```

---

## Data Sources Legend

| Color | Source | Description |
|-------|--------|-------------|
| 🔴 Red | ChatGPT / AI | Summarized content from AI |
| 🔵 Blue | Yourself | Manual analysis |
| 🟢 Green | AppSpy / SensorTower | Data tools |

---

## Rules

- **Workflow 1** runs after product research is complete
- **Workflow 2** runs after social listening identifies new patterns
- Always trace dimensions back to source (1), (2), (3), (25), (26)
- Label data source with color code (Red/Blue/Green)
- Update dimension-taxonomy.md when adding new dims
- Cross-reference with competitor creatives
