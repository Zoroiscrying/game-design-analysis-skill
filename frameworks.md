# Game Design Frameworks Reference

Comprehensive reference of game design frameworks and cross-domain theories. Use this to select appropriate analytical tools for specific design problems.

---

## Core Game Design Frameworks

### 1. MDA Framework (Mechanics-Dynamics-Aesthetics)

**Source:** Hunicke, LeBlanc, Zubek (2004)

**Core Concept:** Games are experienced in opposite directions by designers and players.
- Designer perspective: Mechanics → Dynamics → Aesthetics
- Player perspective: Aesthetics → Dynamics → Mechanics

**The Three Layers:**

**Mechanics** - Rules and systems at the data/algorithm level
- What verbs can the player perform?
- What resources exist?
- What are the mathematical relationships?

**Dynamics** - Runtime behavior of mechanics acting on player input over time
- How do mechanics combine during play?
- What emergent patterns arise?
- What is the moment-to-moment experience?

**Aesthetics** - Emotional responses evoked in the player

The 8 aesthetic categories:
1. **Sensation** - Game as sense-pleasure (visual/audio beauty)
2. **Fantasy** - Game as make-believe (role-playing, immersion)
3. **Narrative** - Game as drama (story unfolding)
4. **Challenge** - Game as obstacle course (mastery, achievement)
5. **Fellowship** - Game as social framework (cooperation, community)
6. **Discovery** - Game as uncharted territory (exploration, learning)
7. **Expression** - Game as self-discovery (creativity, identity)
8. **Submission** - Game as pastime (relaxation, flow state)

**When to Use:**
- Analyzing why a mechanic succeeds or fails (trace M→D→A)
- Designing for specific emotional response (start with A, work backward)
- Debugging player complaints (which aesthetic is violated?)

**Example Application:**
"Why does Dark Souls' death mechanic work?"
- Mechanics: Death drops souls at death location, one chance to retrieve
- Dynamics: Creates risk/reward tension, encourages cautious exploration
- Aesthetics: Serves Challenge (mastery) and Submission (flow through repetition)

---

### 2. Core Loop Analysis

**Source:** Industry practice, formalized in "Advanced Game Design: A Systems Approach"

**Core Concept:** Games are nested loops of action at different time scales.

**Three Loop Levels:**

**Moment-to-Moment Loop** (seconds)
- The atomic action cycle
- Example (shooter): See enemy → Aim → Shoot → Hit feedback → Repeat
- Must feel good in isolation (this is "game feel")

**Session Loop** (minutes to hours)
- The progression arc within one play session
- Example (roguelite): Start run → Explore → Get upgrades → Face boss → Die/Win
- Creates sense of accomplishment per session

**Meta Loop** (across sessions)
- Long-term progression and retention
- Example (RPG): Level up → Unlock new area → Get better gear → Face harder challenges
- Keeps players returning

**When to Use:**
- Designing retention mechanics (what brings players back?)
- Debugging pacing issues (which loop is broken?)
- Evaluating if a mechanic fits the game (does it serve any loop?)

**Key Principle:** Each loop must be satisfying independently. A great meta loop can't save a boring moment-to-moment loop.

---

### 3. Flow Theory (Csikszentmihalyi)

**Source:** "Flow: The Psychology of Optimal Experience" (1990)

**Core Concept:** Optimal experience occurs when challenge perfectly matches skill level.

**The Flow Channel:**
```
High Challenge + Low Skill = Anxiety
Low Challenge + High Skill = Boredom
Challenge ≈ Skill = Flow
```

**Conditions for Flow:**
1. Clear goals at each moment
2. Immediate feedback on actions
3. Balance between challenge and skill
4. Merging of action and awareness (no self-consciousness)
5. Loss of time awareness

**When to Use:**
- Designing difficulty curves
- Debugging "too hard" or "too easy" complaints
- Evaluating tutorial pacing
- Designing skill-based matchmaking

**Application to Game Design:**
- Early game: Challenges slightly below skill (build confidence)
- Mid game: Challenges match skill (flow state)
- Late game: Challenges slightly above skill (mastery push)
- Provide difficulty options for different skill levels

**Common Violation:**
Difficulty spikes that break flow (sudden jump in challenge without skill growth opportunity)

---

### 4. Game Feel (Steve Swink)

**Source:** "Game Feel: A Game Designer's Guide to Virtual Sensation" (2008)

**Core Concept:** Game feel is the tactile, kinesthetic sensation of manipulating a virtual object.

**Three Layers of Game Feel:**

**1. Real-Time Control**
- Input responsiveness (latency < 100ms ideal)
- Predictable physics
- Tight coupling between input and output

**2. Simulated Space**
- Spatial relationships feel correct
- Weight and momentum are readable
- Collision feedback is immediate and clear

**3. Polish**
- Particle effects, screen shake, sound effects
- Exaggeration of physical principles
- "Juiciness" - more output than input

**Key Principles:**

**Physical Intuition:**
Players have unconscious expectations from real-world physics. Violate them carefully.
- Heavy objects should accelerate slowly
- Light objects should respond instantly
- Momentum should be conserved (or exaggerated, not ignored)

**Appropriate Exaggeration:**
Real physics often feels wrong in games. Exaggerate for readability.
- Jump height in platformers (real humans jump ~0.5m, game characters jump 2-3x their height)
- Weapon impact (real bullets don't knock people back, game bullets do)
- Speed (real running is ~6m/s, game running is 10-15m/s)

**When to Use:**
- Designing character movement
- Debugging "feels floaty" or "feels sluggish" feedback
- Evaluating combat impact
- Polishing any player-controlled action

---

### 5. Clockwork Game Design (Keith Burgun)

**Source:** "Clockwork Game Design" 2nd Edition (2020)

**Core Concept:** Great games are elegant systems - minimal rules generating maximal interesting decisions.

**Four Pillars of Elegant Design:**

**1. Ambiguity**
- Unclear optimal strategy forces experimentation
- Information asymmetry creates discovery
- Randomness introduces uncertainty (but not chaos)

**2. Meaningful Decisions**
- No dominant strategy
- Tradeoffs with non-obvious outcomes
- Decisions have lasting consequences

**3. Skill Testing**
- System rewards understanding, not memorization
- Mastery comes from pattern recognition
- Execution difficulty is secondary to decision difficulty

**4. Modularity**
- Mechanics combine in interesting ways
- Adding content doesn't break existing balance
- Systems are understandable in isolation

**When to Use:**
- Designing strategy/tactics games
- Evaluating if a mechanic adds depth or just complexity
- Debugging "solved" games (dominant strategy found)
- Deciding what to cut (does this mechanic create decisions?)

**Key Question:** "Does this rule create interesting decisions, or just more stuff?"

---

### 6. Lens of Game Design (Jesse Schell)

**Source:** "The Art of Game Design: A Book of Lenses" (2008, 3rd ed. 2019)

**Core Concept:** 100+ "lenses" (perspectives) to evaluate designs from different angles.

**Selected High-Value Lenses:**

**Lens #1: Essential Experience**
- What experience do I want the player to have?
- What is essential to that experience?
- How can my game capture that essence?

**Lens #8: Problem Solving**
- What problems does my game ask the player to solve?
- Are there hidden problems to discover?
- How do problems generate new problems?

**Lens #12: The Elemental Tetrad**
- Mechanics: Rules and systems
- Story: Sequence of events
- Aesthetics: How it looks/sounds/smells/tastes/feels
- Technology: Medium and platform
(All four must harmonize)

**Lens #31: Challenge**
- What are the challenges in my game?
- Are they too easy, too hard, or just right?
- Can my challenges accommodate a wide variety of skill levels?

**Lens #34: Skill**
- What skills does my game require?
- Are there categories of skill that this game is missing?
- Which skills are dominant?

**Lens #43: Simplicity/Complexity**
- What elements of my game are too complex?
- What elements are too simple?
- Can I simplify without losing depth?

**Lens #55: Visible Progress**
- What does it mean to make progress in my game?
- Is progress visible to the player?
- If not, how can I make it visible?

**When to Use:**
- Stuck on a design problem (pick relevant lens)
- Comprehensive design review (cycle through multiple lenses)
- Team discussion (lenses provide shared vocabulary)

---

## Cross-Domain Theories

### Gestalt Psychology

**Source:** Wertheimer, Koffka, Köhler (early 20th century)

**Core Concept:** The mind perceives wholes before parts. "The whole is other than the sum of its parts."

**Key Principles for Game Design:**

**Proximity:** Objects close together are perceived as a group
- UI elements that belong together should be spatially grouped
- Enemy formations communicate threat level through spacing
- Collectibles clustered together feel like "a reward" not "three rewards"

**Similarity:** Similar objects are perceived as related
- Consistent visual language (all enemies of a type share color/shape)
- UI consistency (all interactive objects have same highlight)
- Audio cues (same sound family for related actions)

**Closure:** Mind fills in missing information
- Partial visibility creates mystery (fog of war)
- Incomplete patterns drive exploration (map with blank spaces)
- Interrupted animations feel "wrong" (don't cut attack animations mid-swing)

**Continuity:** Elements arranged on a line or curve are perceived as related
- Level design: smooth curves guide player movement
- UI: aligned elements feel organized
- Animation: smooth arcs feel natural, jagged paths feel broken

**Figure-Ground:** Mind separates objects (figure) from background (ground)
- Player character must contrast with environment
- Important objects need visual separation
- Depth cues (parallax, blur) establish hierarchy

**When to Use:**
- Designing UI layouts
- Creating readable combat scenarios
- Evaluating visual clarity
- Debugging "I didn't see that" player complaints

---

### Peak-End Rule (Kahneman)

**Source:** Kahneman & Tversky, "Thinking, Fast and Slow" (2011)

**Core Concept:** People judge experiences based on two moments: the peak (most intense) and the end. Duration and average intensity matter less than you'd think.

**Implications for Game Design:**

**Design for Memorable Peaks:**
- Boss fights as intensity peaks
- "Wow" moments in level design (vista reveals, set pieces)
- Power spikes in progression (getting a new ability)
- Clutch moments in multiplayer (comeback victories)

**Design for Satisfying Endings:**
- Session endings should feel complete (roguelite: even failed runs have closure)
- Level endings should have payoff (reward, story beat, new unlock)
- Game endings matter more than middle hours

**Avoid Negative Peaks at End:**
- Don't put hardest challenge right before ending (frustration becomes final memory)
- Don't end on grind (final boss shouldn't require farming)
- Don't end abruptly (epilogue/credits provide closure)

**When to Use:**
- Designing progression curves
- Evaluating session structure
- Debugging "game felt longer than it was" feedback
- Planning memorable moments

---

### Cognitive Load Theory (Sweller)

**Source:** John Sweller (1988), educational psychology

**Core Concept:** Working memory has limited capacity (~4 chunks). Overload causes failure.

**Three Types of Cognitive Load:**

**Intrinsic Load:** Inherent complexity of the task
- Can't be reduced without changing the task
- Example: Chess has high intrinsic load (many pieces, complex rules)

**Extraneous Load:** Unnecessary complexity from poor presentation
- CAN and SHOULD be reduced
- Example: Confusing UI, unclear feedback, inconsistent controls

**Germane Load:** Mental effort building understanding/mastery
- GOOD load - this is learning
- Example: Discovering combo timing, learning enemy patterns

**Game Design Applications:**

**Reduce Extraneous Load:**
- Consistent button mappings
- Clear visual hierarchy
- Contextual tutorials (teach when needed, not all at once)
- Offload memory to UI (show cooldowns, don't make players count)

**Manage Intrinsic Load:**
- Layer complexity gradually (don't introduce 5 mechanics at once)
- Provide practice time before combining mechanics
- Difficulty options for different cognitive capacities

**Maximize Germane Load:**
- Challenges that teach transferable skills
- Patterns that reward recognition
- Systems that reward understanding

**When to Use:**
- Designing tutorials
- Evaluating UI clarity
- Debugging "too overwhelming" feedback
- Deciding what information to show/hide

---

### Camera Language & Framing

**Source:** Film theory (Eisenstein, Hitchcock), adapted to games

**Core Concept:** Camera position and movement communicate meaning beyond what's shown.

**Key Techniques:**

**Shot Types:**
- Close-up: Intimacy, detail, emotion
- Medium: Action, interaction
- Wide: Context, scale, exploration
- Over-the-shoulder: Identification, targeting

**Camera Height:**
- Low angle: Subject appears powerful, threatening
- Eye level: Neutral, relatable
- High angle: Subject appears vulnerable, small

**Movement:**
- Static: Stability, observation
- Follow: Identification with character
- Lead: Anticipation, guidance
- Shake: Impact, chaos

**Game-Specific Applications:**

**Combat Camera:**
- Lock-on pulls camera back (see more threats)
- Impact frames zoom in slightly (emphasize hit)
- Death cam pulls out (show consequence)

**Exploration Camera:**
- Wide shots reveal space
- Camera leads toward points of interest
- Slow pan creates anticipation

**Narrative Camera:**
- Cutscene framing borrows from film
- In-engine cinematics maintain player connection
- Camera angle shift signals tone change

**When to Use:**
- Designing third-person camera systems
- Creating cinematic moments
- Evaluating spatial readability
- Debugging "I can't see what's happening"

---

### Risk-Reward Models

**Source:** Economics, behavioral psychology (Kahneman & Tversky)

**Core Concept:** Decisions involve weighing potential gains against potential losses.

**Key Principles:**

**Loss Aversion:**
People feel losses ~2x more strongly than equivalent gains.
- Losing 100 gold feels worse than gaining 100 gold feels good
- Design implication: Losses must be justified, gains can be smaller

**Expected Value:**
Rational choice = (Probability of Success × Reward) - (Probability of Failure × Cost)
- Players often miscalculate probabilities (overestimate rare events)
- Design implication: Make probabilities clear, or embrace the miscalculation

**Risk Tolerance Varies:**
- Winning players become risk-averse (protect lead)
- Losing players become risk-seeking (desperate comeback)
- Design implication: Provide high-risk options for losing players

**Game Design Applications:**

**High Risk, High Reward:**
- Glass cannon builds (high damage, low defense)
- All-in strategies (commit resources for big payoff)
- Risky shortcuts (save time but risk failure)

**Low Risk, Low Reward:**
- Safe strategies (slow but reliable)
- Defensive play (minimize losses)
- Guaranteed small gains

**Perceived vs. Actual Risk:**
- Players overestimate dramatic risks (explosions, boss attacks)
- Players underestimate boring risks (poison damage, resource drain)
- Use this for design: make important risks feel dramatic

**When to Use:**
- Designing economy systems
- Balancing risk/reward in combat
- Creating meaningful choices
- Evaluating if strategies are "too safe" or "too risky"

---

## Framework Selection Guide

**Quick decision tree:**

1. **Analyzing player experience?** → Start with MDA (which aesthetic?)
2. **Designing retention?** → Use Core Loop Analysis
3. **Debugging difficulty?** → Apply Flow Theory
4. **Evaluating "feel"?** → Use Game Feel principles
5. **Assessing depth vs. complexity?** → Apply Clockwork Design
6. **Stuck on any problem?** → Pick relevant Lens from Schell
7. **UI/visual clarity issue?** → Gestalt Psychology
8. **Pacing/memorable moments?** → Peak-End Rule
9. **Tutorial/learning curve?** → Cognitive Load Theory
10. **Camera/spatial issues?** → Camera Language
11. **Economy/choice balance?** → Risk-Reward Models

**Combine frameworks for comprehensive analysis:**
- Combat design: Game Feel + Flow Theory + Gestalt Psychology
- Progression system: Core Loop + Peak-End + Risk-Reward
- Level design: Camera Language + Gestalt + Flow Theory
- Tutorial: Cognitive Load + Flow Theory + Core Loop

---

## Example: Multi-Framework Analysis

**Question:** "Why does Celeste's dash mechanic work so well?"

**MDA Analysis:**
- Mechanics: 8-direction dash, 1 use, ground refresh, i-frames
- Dynamics: Resource management, spatial puzzle-solving, risk/reward decisions
- Aesthetics: Challenge (mastery), Discovery (finding optimal paths), Submission (flow state)

**Game Feel Analysis:**
- Real-time control: Instant response, predictable trajectory
- Simulated space: Fixed distance creates spatial predictability
- Polish: Motion blur, sound, particle trail (juiciness)

**Flow Theory:**
- Clear goal: Reach the end
- Immediate feedback: Success/failure is instant
- Challenge scales with skill: Later levels require advanced dash techniques

**Cognitive Load:**
- Low extraneous load: Simple input (one button + direction)
- Managed intrinsic load: 8 directions (not infinite) keeps it predictable
- High germane load: Mastering dash timing and direction is the core skill

**Gestalt (Proximity):**
- Dash refresh points clustered near difficult sections (visual grouping communicates "safe zone")

**Peak-End:**
- Peaks: Clutch dash through hazards
- End: Each screen ends with satisfying completion

**Conclusion:** Dash works because it serves multiple design goals simultaneously while remaining simple to understand but deep to master.
