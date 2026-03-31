---
name: dim-character
description: "(19) Extract character dimensions (Age, Gender, Ethnicity, Archetype) from user segments."
argument-hint: "<project code>"
---

## Step 19: Dim Character in Creative

Extract character dimensions from user segments for UA creative targeting.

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

Section: `## (19) Character Dimensions`

---

## Extraction Logic

| Source | Output |
|--------|--------|
| (3) User segments | Age bands for characters |
| (3) User segments | Gender distribution |
| (3) Target countries | Ethnicity/Race selection |
| (1) Demographics | Character archetypes |

---

## Output Template

```markdown
## (19) Character Dimensions

### Age Bands
| Priority | Age Range | Target Segment | % Allocation |
|----------|-----------|----------------|--------------|
| 1 | [e.g., 25-34] | [segment name] | [%] |
| 2 | [e.g., 18-24] | [segment name] | [%] |
| 3 | [e.g., 35-44] | [segment name] | [%] |

### Gender Distribution
| Gender | Target Segment | % Allocation |
|--------|----------------|--------------|
| Female | [segment] | [%] |
| Male | [segment] | [%] |

### Ethnicity by Market
| Market | Primary | Secondary | Rationale |
|--------|---------|-----------|-----------|
| US | [ethnicity] | [ethnicity] | [from demo data] |
| SEA | [ethnicity] | [ethnicity] | [from demo data] |

### Character Archetypes
| Archetype | Description | Target Segment | Priority |
|-----------|-------------|----------------|----------|
| [type] | [description] | [segment] | H/M/L |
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

- Extract age bands directly from user segment definitions
- Gender distribution must match target segment proportions
- Ethnicity selection based on target countries from (3)
- Always trace back to source document
- Label all data with source color code
