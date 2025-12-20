# Repository Standards

**This page is a Work in Progress! If you could help us add more information, please do by submitting a PR.**

## Commit Standards

### Atomic Commits

One task = one commit, do not bundle map fixes with economy additions. This allows to easily revert changes and pinpoint the source in case something breaks.

### Commit Naming Conventions

Commit names should follow this convention. This allows the team to quickly create patch notes based on the commits done to the project.
<task>:<description>

Feat: New mechanics or content.\
```Feat: New automobiles good```\
```Feat: New events for the 1848 revolutions in Austria```

Fix: Bug or logic fixes.\
```Fix: Solved crash after clicking on the research tab```\
```Fix: Fixed liberal Pop militancy going up every day```

Refactor: Changes to code logic without changing behavior.\
```Refactor: Optimized scope hierarchy for 1848 revolutions```\
```Refactor: Faster checks for Pop militancy```

Style: Changes to code formatting and localization.\
```Style: Fixed indentation for 1848_revolutions.txt```\
```Style: Improved localization for 1848_revolutions.1```

Docs: Changes to documentation and comments.\
```Docs: Added disclaimer for the outcomes of the 1848 revolution```\
```Docs: Updated CONTRIBUTING.md```

Chore: Maintenance tasks.\
```Chore: Updated .gitignore```

## Definition of Done

For a feature to be defined as complete, it must meet the following criteria:

1. The script and its logic works as intended
2. The content contains english localization (i.e. no raw loc keys)
3. Visual elements use placeholder items at minimum
4. No debug or other development-exclusive code is present

## Management Standards

### Branch Protection

Rulesets

### Stale Issues

Check YAML workflow

### Project Task Tracker

Check task board