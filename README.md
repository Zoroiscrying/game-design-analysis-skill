# game-design-analysis-skill

A Claude Code skill for systematic game design analysis using established frameworks and cross-domain theories.

## Overview

This skill helps analyze game mechanics, derive designs from concepts, and evaluate player experience using frameworks such as:

- **MDA** (Mechanics-Dynamics-Aesthetics)
- **Flow Theory** (Csikszentmihalyi)
- **Game Feel** (Steve Swink)
- **Clockwork Game Design** (Keith Burgun)
- **Lens of Game Design** (Jesse Schell)
- **Cognitive Load Theory**
- **Peak-End Rule**
- **Gestalt Psychology**
- **Risk-Reward Models**

## Installation

```bash
claude skill add https://github.com/Zoroiscrying/game-design-analysis-skill
```

Or manually copy the files into your `~/.claude/skills/` directory.

## File Structure

```
.
├── SKILL.md          # Skill definition, workflows, and evaluation checklists
├── frameworks.md     # Detailed reference for all frameworks and cross-domain theories
├── LICENSE
└── README.md
```

## Usage

Once installed, ask Claude to analyze a mechanic or design a new feature:

- *"Analyze why Dark Souls' death mechanic works"*
- *"Design a progression system that keeps players engaged"*
- *"Evaluate the difficulty curve of this level"*

The skill automatically selects appropriate frameworks and runs structured evaluation checklists.

## Modes

- **Analysis Mode**: Evaluate an existing design using 2-3 frameworks + cross-domain theories.
- **Design Mode**: Derive concrete mechanics from a design intent or player experience goal.

## License

See [LICENSE](./LICENSE).
