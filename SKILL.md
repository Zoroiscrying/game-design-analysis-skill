---
name: game-design-analysis
description: Use when analyzing game mechanics, designing new features, or evaluating design decisions. Triggers include requests to analyze existing designs, derive mechanics from concepts, assess player experience, or apply game design theory.
---

# Game Design Analysis

## Overview

Apply established game design frameworks and cross-domain theories to analyze mechanics or derive designs from concepts. Use systematic evaluation rather than intuition alone.

## When to Use

- User asks to analyze an existing mechanic/system/level
- User provides a design concept and wants concrete mechanics
- User asks "why does X design work/fail"
- User requests design evaluation using theory
- User wants to apply specific frameworks (MDA, Core Loop, etc.)

## Two Modes

### Analysis Mode (Design → Evaluation)

**Input:** Existing design (mechanic, system, level, feature)

**Process:**
1. **Identify design type** (combat, progression, puzzle, narrative, etc.)
2. **Select 2-3 applicable frameworks** from Quick Reference — state which and why
3. **Apply frameworks systematically** — each framework gets its own section
4. **Apply at least 1 cross-domain theory** — explicitly name it and explain how it applies
5. **Run evaluation checklist** — check each applicable item, skip irrelevant ones with brief reason
6. **Output structured analysis** with strengths/risks/improvements

**MANDATORY output structure for analysis:**
```
## Framework Selection
[Which frameworks, why these, what they'll reveal]

## Framework Analysis
### [Framework 1 Name] Analysis
[Apply framework to this specific design]

### [Framework 2 Name] Analysis
[Apply framework to this specific design]

## Cross-Domain Insights
### [Theory Name] (e.g., Gestalt Psychology, Cognitive Load)
[How this theory explains why the design works/fails]

## Evaluation Checklist Results
[Run through checklist items, mark applicable ones]

## Strengths / Risks / Improvements
[Structured assessment]
```

### Design Mode (Concept → Mechanics)

**Input:** Design intent or goal ("I want players to feel X", "Create a mechanic that does Y")

**Process:**

```dot
digraph design_mode {
    "Receive design request" [shape=box];
    "User said 'just give me the design'?" [shape=diamond];
    "Infer intent from context" [shape=box];
    "Ask 1 clarifying question" [shape=box];
    "Select applicable frameworks" [shape=box];
    "Derive mechanics with constraints" [shape=box];
    "Run verification checklist" [shape=box];
    "Identify failure modes" [shape=box];

    "Receive design request" -> "User said 'just give me the design'?";
    "User said 'just give me the design'?" -> "Infer intent from context" [label="yes"];
    "User said 'just give me the design'?" -> "Ask 1 clarifying question" [label="no"];
    "Infer intent from context" -> "Select applicable frameworks";
    "Ask 1 clarifying question" -> "Select applicable frameworks";
    "Select applicable frameworks" -> "Derive mechanics with constraints";
    "Derive mechanics with constraints" -> "Run verification checklist";
    "Run verification checklist" -> "Identify failure modes";
}
```

- If user explicitly says to give the design directly (e.g., "不需要问我问题", "直接给方案"), skip clarification and infer intent from the request itself.
- Otherwise, ask at most 1 key question before proceeding.

**MANDATORY output structure for design:**
```
## Design Intent
[What player experience are we targeting — inferred or clarified]

## Framework Basis
[Which frameworks inform this design, why]

## Mechanics Design
[Concrete rules, parameters, constraints]

## Interaction Scenarios
[3-5 concrete use cases]

## Verification Checklist
[Run through each item, explicitly pass/fail/adjust]

## Failure Modes
[When would this design break? What are the risks?]
```

## Quick Reference: Framework Index

**Select frameworks based on design type:**

| Design Type | Primary Frameworks | Cross-Domain Theories |
|-------------|-------------------|----------------------|
| Combat/Action | Game Feel, Physical Intuition, Feedback Loops | Gestalt Psychology, Flow Theory |
| Progression | MDA, Core Loop, Clockwork Systems | Peak-End Effect, Variable Rewards |
| Puzzle/Challenge | Flow Theory, Difficulty Curves | Cognitive Load Theory, Aha Moments |
| Narrative/Choice | Player Agency, Meaningful Choice | Narrative Structure, Framing Effects |
| Systems/Economy | Clockwork Design, Feedback Loops | Risk-Reward Models, Loss Aversion |
| Level/Space | Pacing, Critical Path, Spatial Narrative | Architecture Principles, Visual Hierarchy |

**Core frameworks** (see frameworks.md for details):
- **MDA** (Mechanics-Dynamics-Aesthetics) - Hunicke et al.
- **Core Loop Analysis** - moment-to-moment, session, meta loops
- **Flow Theory** - Csikszentmihalyi's challenge/skill balance
- **Game Feel** - Steve Swink's spatial/temporal/polish layers
- **Clockwork Design** - Keith Burgun's elegant systems
- **Lens of Game Design** - Jesse Schell's 100+ evaluation lenses

**Cross-domain theories** (see frameworks.md):
- Gestalt Psychology (proximity, similarity, closure)
- Peak-End Effect (memory of experiences)
- Cognitive Load Theory (working memory limits)
- Visual Hierarchy (attention guidance)
- Camera Language (framing, composition)
- Risk-Reward Models (expected value, loss aversion)

## Evaluation Checklist

**You MUST run through this checklist in your output.** Mark each item as applicable or N/A with a brief note. Do not skip this section.

**Player Experience:**
- [ ] **MDA Aesthetic**: Which of the 8 aesthetics does this target? (sensation, fantasy, narrative, challenge, fellowship, discovery, expression, submission)
- [ ] **Flow**: Does challenge match skill? Clear goals? Immediate feedback?
- [ ] **Player Motivation (SDT)**: Does it satisfy autonomy, competence, or relatedness?

**Mechanics & Systems:**
- [ ] **Core Loop**: What is the input → process → output → feedback cycle?
- [ ] **Feedback Loops**: Are positive loops controlled? Negative loops not punishing?
- [ ] **Physical Intuition**: Do weight, momentum, timing feel natural or appropriately exaggerated?
- [ ] **Information Delivery**: Is telegraphing clear? Visual hierarchy readable?

**Learning & Mastery:**
- [ ] **Skill Ceiling**: Room for mastery beyond minimum competence?
- [ ] **Complexity Layering**: Simple to learn, deep to master?
- [ ] **Failure Clarity**: Player understands why they failed?

**Constraints & Tradeoffs:**
- [ ] **Decision-Creating Constraints**: What limits force meaningful choices?
- [ ] **No Dominant Strategy**: Multiple viable approaches exist?
- [ ] **Scarcity Creates Value**: Limited uses, cooldowns, costs add weight?

**Cross-Domain (MANDATORY — apply at least 2):**
- [ ] **Gestalt**: Proximity, similarity, closure applied to visual/spatial design?
- [ ] **Cognitive Load**: Working memory not overwhelmed? Extraneous load minimized?
- [ ] **Peak-End Effect**: Memorable high points? Satisfying endings?
- [ ] **Risk-Reward**: Loss aversion considered? Risk/reward tradeoffs clear?
- [ ] **Visual/Audio Feedback**: Juiciness appropriate without noise?

## Verification Checklist (for Design Mode)

After deriving mechanics, validate against principles:

- [ ] **Physical intuition**: Does it feel like it obeys real-world physics (even if exaggerated)?
- [ ] **Information clarity**: Can players predict outcomes before acting?
- [ ] **Appropriate exaggeration**: Is it stylized enough to be readable but grounded enough to be intuitive?
- [ ] **Failure attribution**: When players fail, will they understand why?
- [ ] **Skill expression**: Can skilled players do this better than novices?
- [ ] **No dominant strategy**: Are there multiple viable approaches?
- [ ] **Scales with game**: Does this work in early game and late game?

## Common Mistakes

**In Analysis:**
- Describing what the design does instead of why it works
- Using vague terms ("feels good") without framework language
- Ignoring cross-domain theories (psychology, visual design)
- Missing failure modes or edge cases
- Not comparing to similar designs in other games

**In Design:**
- Jumping to mechanics without clarifying intent
- Designing for yourself instead of target player psychology
- Adding complexity without adding depth
- Ignoring constraints (constraints create decisions)
- Not validating against first principles
- Forgetting to consider failure experience

## Red Flags — STOP and Fix Before Continuing

**Analysis mode:**
- You're not citing frameworks by name → Go back to Framework Selection step
- You wrote a section without naming which framework informed it → Name it
- You haven't applied any cross-domain theory → Pick at least 2 from the checklist
- You're describing what the design does, not why it works → Reframe around frameworks
- You haven't run the evaluation checklist → It's mandatory, not optional
- You haven't identified any failure modes or limitations → Add them

**Design mode:**
- You asked more than 1 clarifying question → Stop; infer and proceed
- You didn't state the design intent explicitly → Add a Design Intent section
- You designed mechanics without naming which framework informed them → Add Framework Basis
- You skipped the verification checklist → It's mandatory
- You added features with no constraints → Every mechanic needs at least one meaningful limit
- You haven't described what failure looks like → Add Failure Modes

**Common rationalizations to ignore:**
| Thought | What to do instead |
|---------|-------------------|
| "The frameworks are implied in my analysis" | Name them explicitly, every time |
| "Cross-domain theories don't apply here" | Pick the 2 closest ones and explain why/how |
| "I need more context before designing" | Infer intent from what's given; ask at most 1 question |
| "The checklist items are N/A for this design" | Mark them N/A with a one-line reason, don't skip silently |
| "My analysis is good enough without the structure" | Structure is the requirement, not a stylistic choice |

## Framework Details

See @frameworks.md for comprehensive reference on:
- Detailed framework explanations
- Cross-domain theory applications
- Example analyses using each framework
- When to use which framework
