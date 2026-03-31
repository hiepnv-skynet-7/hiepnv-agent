---
name: video-structure
description: "(30) Add new video structure patterns discovered from social listening."
argument-hint: "<project code>"
---

## Step 30: Video Structure Updates

Add new video structure patterns discovered from top-performing creatives.

---

## Input Requirements

- `projects/{project}/plan/ua-planning/social-listening/creative-structure.md` — (26)
- `projects/{project}/plan/ua-planning/dimension-analysis.md` — Current structures
- `.claude/skills/ua-planning/dim/references/dimension-taxonomy.md` — Master taxonomy

---

## Output

Updates:
```
projects/{project}/plan/ua-planning/dimension-analysis.md
```

Section: `## (30) Video Structure Updates`

---

## Video Structure Components

### Hook Types
| Type | Description | Duration |
|------|-------------|----------|
| Question | Opens with question | 1-3s |
| Statement | Bold claim/fact | 1-3s |
| Visual | Striking visual | 1-2s |
| Before/After | Transformation tease | 2-4s |
| Problem | Pain point | 2-3s |

### Body Structures
| Type | Description | Duration |
|------|-------------|----------|
| Demo | Product demonstration | 10-20s |
| Tutorial | Step-by-step | 15-30s |
| Testimonial | User story | 10-15s |
| Comparison | A vs B | 10-15s |
| Montage | Multiple examples | 10-20s |

### CTA Types
| Type | Description | Duration |
|------|-------------|----------|
| Direct | "Download now" | 2-3s |
| Soft | "Try it free" | 2-3s |
| Urgency | "Limited time" | 3-5s |
| Social Proof | "Join millions" | 3-5s |

---

## Process

### 1. Extract Structures from Top Creatives

From (26) Creative Structure output:
- Identify hook patterns in top performers
- Identify body structure patterns
- Note CTA approaches

### 2. Compare Against Current Structures

```
For each video structure:
  IF structure NOT IN current_taxonomy:
    Mark as NEW
    Record source creative
    Record performance metrics
  ELSE:
    Skip (already tracked)
```

### 3. Validate New Structures

| Check | Criteria | Action |
|-------|----------|--------|
| Performance | CTR > baseline? | Include if yes |
| Completion | Watch-through > 50%? | Higher weight |
| Replicable | Can we produce this? | Must be yes |

---

## Output Template

```markdown
## (30) Video Structure Updates

**Update Date:** [date]
**Source:** Social Listening Session [date]
**Structures Analyzed:** [count]

---

### New Hook Patterns

| Structure ID | Hook Type | Description | Source | Performance |
|--------------|-----------|-------------|--------|-------------|
| VS-HOOK-NEW-01 | [type] | [description] | [link] | CTR: x.x% |

### New Body Structures

| Structure ID | Body Type | Description | Source | Performance |
|--------------|-----------|-------------|--------|-------------|
| VS-BODY-NEW-01 | [type] | [description] | [link] | CTR: x.x% |

### New CTA Patterns

| Structure ID | CTA Type | Description | Source | Performance |
|--------------|----------|-------------|--------|-------------|
| VS-CTA-NEW-01 | [type] | [description] | [link] | CTR: x.x% |

---

### Complete Structure Patterns

New end-to-end structures discovered:

| Pattern ID | Hook | Body | CTA | Duration | Performance |
|------------|------|------|-----|----------|-------------|
| VS-FULL-NEW-01 | [hook] | [body] | [cta] | [sec] | CTR: x.x% |

---

### Structure Performance Matrix

| Structure | Best For | Worst For | Notes |
|-----------|----------|-----------|-------|
| [pattern] | [use case] | [use case] | [insight] |

---

### Rejected Structures

| Structure | Reason | Creative |
|-----------|--------|----------|
| [structure] | [low performance / not replicable] | [link] |
```

---

## Structure Naming Convention

```
VS-{COMPONENT}-{NUMBER}

Components:
- HOOK: Opening hook
- BODY: Main content
- CTA: Call to action
- FULL: Complete pattern

Examples:
- VS-HOOK-01: Question hook
- VS-BODY-03: Montage body
- VS-FULL-07: Question + Demo + Direct CTA
```

---

## Integration Checklist

- [ ] New structures added to `dimension-analysis.md`
- [ ] Master taxonomy updated (`references/dimension-taxonomy.md`)
- [ ] Creative brief templates updated
- [ ] Production team notified of new structures

---

## Rules

- Only add structures from top-performing creatives (CTR > baseline)
- Verify structure is replicable by production team
- Include timing/duration for each component
- Record source creative and performance data
- Label source: 🔵 Social Listening
