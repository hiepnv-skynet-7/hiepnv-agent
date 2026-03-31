# hiepnv-agent

UA Planning dimension analysis sub-skills for Claude Code.

## Structure

```
.claude/skills/ua-planning/dim/
├── SKILL.md                      # Parent orchestrator
├── dim-character/
│   └── SKILL.md                  # (19) Age, Gender, Ethnicity
├── dim-relationship/
│   └── SKILL.md                  # (20) Relationships, Actions
├── dim-events/
│   └── SKILL.md                  # (21) Country events, Milestones
├── update-dims/
│   └── SKILL.md                  # (29) New dims from social listening
└── video-structure/
    └── SKILL.md                  # (30) New video patterns
```

## Usage

```bash
# Run full workflow
/dim <project> --workflow create   # Steps 19-21
/dim <project> --workflow update   # Steps 29-30

# Run individual steps
/dim:dim-character <project>       # (19)
/dim:dim-relationship <project>    # (20)
/dim:dim-events <project>          # (21)
/dim:update-dims <project>         # (29)
/dim:video-structure <project>     # (30)
```

## Sub-skills

| Step | Sub-skill | Description |
|------|-----------|-------------|
| 19 | dim-character | Extract character dimensions (Age, Gender, Ethnicity) |
| 20 | dim-relationship | Extract relationship and action dimensions |
| 21 | dim-events | Extract event dimensions from target countries |
| 29 | update-dims | Add new dimensions from social listening |
| 30 | video-structure | Add new video structure patterns |
