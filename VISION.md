# AI Katas

> A structured skill-building system for human-AI collaborative software engineering.

## The Thesis

Writing code is no longer the bottleneck. **Directing, verifying, and orchestrating
code generation is.**

The developers who thrive decompose problems into AI-tractable pieces, curate context
with surgical precision, verify output at the speed of reading, and know exactly when
to trust and when to doubt. These are learnable skills. Nobody teaches them
systematically. We will.

## What This Is / Is Not

| This IS | This is NOT |
|---------|-------------|
| Progressive skill-building with automated assessment | A prompt engineering cookbook |
| Organized by collaboration mode, not language | "Learn to code with AI help" |
| Tool-agnostic (skills transfer across all AI tools) | Tool-specific tutorials |
| AI-native: exercises generated and evolved by AI | AI/ML education (no model training) |

---

## Tracks (Collaboration Modes)

Each track represents a fundamentally different mode of working with AI.
A developer progresses through multiple tracks simultaneously — they're
parallel paths, not sequential levels.

**How tracks, concepts, and layers intersect**: Every exercise lives at an
intersection: it belongs to a **track** (collaboration mode), trains one or more
**concepts** (skills), and sits at a **difficulty layer** (1-8). A learner's
progress is tracked per-concept across tracks — mastering `context-curation`
in the Exploration track also counts toward unlocking advanced concepts in
the Delegation track.

### Track 1: Dictation
*You know exactly what you want. The AI types it.*

The simplest mode — but not trivial. The skill is in **specification precision**.
Vague specifications produce vague code. Expert dictators provide type signatures,
constraints, edge cases, and anti-patterns in a single prompt that produces
correct code on the first try.

**Core concepts**: Constraint specification, type-driven generation, negative constraints,
test-driven prompting, anti-pattern examples

### Track 2: Exploration
*You don't know the codebase. The AI helps you navigate.*

The skill is in **asking the right questions in the right order**. Which files
matter? What's the data flow? Where are the boundaries? Expert explorers build
mental models fast by directing AI to read strategically rather than dumping
the entire repo.

**Core concepts**: Context loading, progressive narrowing, codebase cartography,
dependency tracing, architecture inference

### Track 3: Dialogue
*Iterative refinement through conversation.*

The skill is in **steering**. Knowing when to be more specific, when to start over,
when to show an example instead of explaining. Expert dialoguers recognize when the
AI is stuck in a local optimum and break out efficiently.

**Core concepts**: Iteration strategy, progressive disclosure, rubber-duck prompting,
failure-first debugging, course correction

### Track 4: Verification
*The AI wrote it. Is it correct?*

The skill is in **calibrated trust**. Not paranoid line-by-line checking. Not blind
acceptance. Pattern-matching for correctness at the speed of reading. Spotting the
"plausible but wrong" — code that looks right, follows conventions, has good names,
and is subtly broken.

**Core concepts**: Hallucination detection, edge case generation, security audit,
test-oracle construction, semantic vs. syntactic correctness

### Track 5: Delegation
*Hand off a task and review the result.*

The skill is in **task decomposition and acceptance criteria**. What makes a task
AI-completable? How do you write a specification tight enough that the result
is predictable? Expert delegators think about verifiability before they think
about implementation.

**Core concepts**: Decomposition, acceptance criteria design, context curation,
scaffolding, review efficiency

### Track 6: Orchestration
*Multiple AI agents. Complex workflows. You're the conductor.*

The skill is in **coordination and recovery**. Breaking work across agents,
managing shared state, handling failures, integrating results. This is where
individual skills compound into system-level capability.

**Core concepts**: Multi-agent decomposition, context partitioning, conflict resolution,
pipeline construction, error recovery, backtracking

### Track 7: Meta
*Building AI tools, not just using them.*

The skill is in **tool design**. Writing system prompts, designing tool interfaces,
creating evaluation harnesses. Understanding what makes an AI tool good from the
builder's perspective.

**Core concepts**: System prompt engineering, tool interface design, evaluation design,
feedback loop construction, agent architecture

---

## Concepts (Cross-Cutting Skills)

Concepts are the atomic skills that appear across tracks. Each concept has:
- A definition and rationale
- Prerequisite concepts (forming a learning DAG)
- Learning exercises (structured, scaffolded)
- Practice exercises (open-ended reinforcement)

### Foundation Tier
| Concept | Description | Prerequisites |
|---------|-------------|---------------|
| `constraint-specification` | Expressing what you want precisely enough for AI to implement | none |
| `context-loading` | Choosing what to show the AI | none |
| `output-verification` | Reading AI output critically | none |
| `iteration-basics` | The edit-test-refine loop with AI | none |
| `tool-fluency` | Mechanical comfort with AI coding tools | none |

### Intermediate Tier
| Concept | Description | Prerequisites |
|---------|-------------|---------------|
| `decomposition` | Breaking problems into AI-tractable pieces | `constraint-specification` |
| `negative-constraints` | Telling AI what NOT to do | `constraint-specification` |
| `context-curation` | Minimal context for maximum accuracy | `context-loading`, `tool-fluency` |
| `codebase-cartography` | Building mental models of unknown codebases via AI | `context-loading`, `tool-fluency` |
| `hallucination-detection` | Spotting invented APIs, impossible patterns | `output-verification` |
| `progressive-disclosure` | Adding complexity in steps | `iteration-basics` |
| `test-driven-prompting` | Tests as specification | `constraint-specification`, `output-verification` |
| `failure-first-debugging` | Enumerate causes before fixing | `iteration-basics` |
| `session-management` | Knowing when to start fresh vs. continue (output quality degrades at ~60% context utilization) | `tool-fluency`, `iteration-basics` |

### Advanced Tier
| Concept | Description | Prerequisites |
|---------|-------------|---------------|
| `calibrated-trust` | When to verify vs. when to ship | `hallucination-detection`, `output-verification` |
| `context-partitioning` | Splitting work across context windows | `context-curation`, `decomposition` |
| `scaffolding` | Setting up structure for AI to fill | `decomposition`, `context-curation` |
| `recovery` | When AI goes off the rails | `progressive-disclosure`, `failure-first-debugging`, `session-management` |
| `acceptance-criteria-design` | Specifying done-ness | `test-driven-prompting`, `decomposition` |
| `architecture-for-ai` | Designing systems AI can implement | `scaffolding`, `calibrated-trust` |
| `security-review` | Catching AI-introduced vulnerabilities | `hallucination-detection`, `calibrated-trust` |

### Expert Tier
| Concept | Description | Prerequisites |
|---------|-------------|---------------|
| `multi-agent-decomposition` | Breaking work across agents | `context-partitioning`, `acceptance-criteria-design` |
| `pipeline-construction` | Generate → test → fix → optimize | `multi-agent-decomposition` |
| `conflict-resolution` | Reconciling contradictory AI outputs | `calibrated-trust`, `multi-agent-decomposition` |
| `tool-design` | Building AI tools and interfaces | `architecture-for-ai`, `pipeline-construction` |
| `evaluation-design` | How do you know if AI collaboration worked? | `acceptance-criteria-design`, `calibrated-trust` |

---

## Difficulty Layers

Eight layers, named for what the AI does at that level:

| Layer | Name | AI Role | Human Role | Example |
|-------|------|---------|------------|---------|
| 1 | **Echo** | Repeats what you describe | Full specification | "Write this exact function" |
| 2 | **Mirror** | Matches patterns you show | Show the pattern, name the targets | "Do this for the other 5 cases" |
| 3 | **Lens** | Reads and explains | Ask the right questions | "What does this code do?" |
| 4 | **Chisel** | Makes targeted edits | Identify what to change | "Refactor this to use DI" |
| 5 | **Compass** | Explores and recommends | Evaluate recommendations | "Find the performance bottleneck" |
| 6 | **Blueprint** | Plans multi-step work | Review and approve plans | "Design this feature" |
| 7 | **Engine** | Executes plans end-to-end | Monitor and correct | "Build this from spec" |
| 8 | **Fleet** | Multiple agents coordinating | Orchestrate and integrate | "Ship this feature across 3 services" |

**Accessibility note**: Layers 1-6 require only a single AI coding tool (free tiers
exist for all major tools). Layer 7 requires an AI tool with autonomous/agentic mode.
Layer 8 requires multi-agent infrastructure — exercises at this layer provide a
lightweight simulation environment for learners without access to production
multi-agent systems, plus integration guides for those who do (Gas Town, custom setups).

---

## Exercise Anatomy

Every exercise has these components:

### Required
- **Briefing**: What the human knows going in. Situational context, not instructions.
- **Starter**: Repository state at exercise start (generated or template).
- **Acceptance criteria**: Automated — tests, lints, benchmarks, static analysis.
  The exercise passes or it doesn't. No subjective grading.
- **Concepts**: Which concepts this exercise trains.
- **Difficulty**: Layer (1-8) and fine-grained difficulty within layer.

### Optional
- **Constraints**: Token budget, max back-and-forth turns, time limit, tool restrictions.
- **Scoring dimensions**: Beyond pass/fail — context efficiency (tokens used),
  autonomy (corrections needed), speed, code quality.
- **Reflection prompts**: "What worked? What would you do differently?"
- **Mentor notes**: Optimal approach, common pitfalls, alternative strategies.
- **Dig deeper**: Links to research, blog posts, technique deep-dives.

---

## Exercise Formats

### Standard Formats (across all tracks)

**1. Specification Challenge**
Write the prompt/spec that produces correct code. Evaluated by running the generated
code against hidden tests. Measures specification precision.

**2. Verification Challenge**
AI-generated code with planted bugs. Find and fix them. Measures review skill.

**3. Context Puzzle**
Large codebase, specific task. Construct the minimal context that lets AI solve it.
Measured by context size (smaller is better) and correctness.

**4. Decomposition Challenge**
Complex task. Break it into subtasks. Each subtask is executed by AI. Final result
must pass acceptance criteria. Measured by number of corrections needed.

**5. Test-Oracle Duel**
You write tests against a spec. AI writes implementation. If AI's implementation
passes your tests but violates the spec (checked by hidden oracle tests), you lose —
your tests weren't thorough enough. If your tests catch the violation, you win.
The spec is designed to have non-obvious edge cases that naive tests miss.

**6. Recovery Exercise**
Start with an AI session that has gone wrong (polluted context, wrong approach,
hallucinated dependencies). Recover the session and complete the task. Measured
by efficiency of recovery.

**7. Architecture Kata**
Design a system. AI implements it. Score based on implementation correctness
with zero human intervention during implementation.

**8. Review Exercise**
AI-generated PR. Write review comments. Scored against expert review.

### Adversarial Formats (advanced)

**9. Poisoned Context**
Context includes deliberately misleading files. Strip them to get correct output.

**10. Hallucination Minefield**
Code that uses a mix of real and hallucinated APIs. Identify which are which.

**11. Scope Creep PR**
AI PR that solves the issue but smuggles in extra changes. Catch the extras.

**12. Time Bomb**
Code that passes all current tests but will break under specific future conditions.
Write the tests that expose the time bomb.

---

## Infrastructure: AI-Native by Design

### Exercise Generation
Exercises aren't hand-authored (except seeds). The system generates exercises:
1. **Template + parameters** → AI generates starter code + planted bugs/challenges
2. **Validation** → Generated exercise is tested for solvability and difficulty calibration
3. **Difficulty estimation** → AI attempts the exercise; human-calibrated difficulty score based on how the AI performs

### Adaptive Difficulty
- If a learner aces an exercise, the system generates a harder variant
- If a learner struggles, it generates a bridging exercise targeting the specific gap
- Concept graph narrows the space of what to generate next

### Test Runner Architecture (Exercism-inspired)
Each exercise runs in a sandboxed environment:
- **Input**: Learner's solution + exercise context
- **Runner**: Language-specific test executor (Docker, 3GB RAM, 20s timeout)
- **Output**: `results.json` with per-test pass/fail and scoring dimensions
- **Analyzer**: AST-based analysis for common anti-patterns and AI-collaboration quality
- **Representer**: Normalizes solutions to canonical form so mentor/AI feedback can be reused across structurally identical solutions
- **Transcript analyzer** (novel): Optionally evaluates the interaction transcript — did you decompose the problem? Provide good context? Catch the AI's error? No existing platform does this.

### Scoring Beyond Pass/Fail

| Dimension | What it measures | How |
|-----------|-----------------|-----|
| **Correctness** | Did it work? | Automated tests |
| **Efficiency** | How much context did you provide? | Learner-submitted interaction log (opt-in) or self-reported |
| **Autonomy** | How many corrections? | Self-reported turn count, or tool-specific integration |
| **Speed** | Wall-clock time | Timer (honor system or CLI-tracked) |
| **Quality** | Beyond "works" | Linters, complexity analysis, peer review |
| **Resilience** | Did you handle AI failures gracefully? | Recovery from planted failures |

**Prior art on assessment**: Meta's AI-enabled coding interview (2025) evaluates
candidates on four axes: Problem Solving (including AI tool use), Technical
Competency, Verification, and Communication. CodePanion's framework weights:
Prompt Engineering Proficiency (25%), AI Agent Collaboration (25%), Output
Validation & Debugging (25%), Strategic Thinking (20%). Our scoring dimensions
align with and extend these validated frameworks.

**Note on scoring**: Not all dimensions require tool instrumentation. The core
experience (correctness) is fully automated. Efficiency and autonomy scoring
work best with tool-specific integrations (Claude Code can export conversation
logs) but degrade gracefully to self-reporting for other tools. This preserves
tool-agnosticism while rewarding deeper integration.

---

## The Innovation Stack

What exists today and where we sit:

| Layer | What | Example |
|-------|------|---------|
| 0 — Current | Tool-specific tutorials | "Getting started with Copilot" |
| 1 — Bleeding edge | Prompt engineering courses | Blog posts, workshops, cookbooks |
| 2 — One past | Structured AI-collaboration curricula | Exercism-for-AI-tools (concept graphs + tests) |
| **3 — Two past (us)** | **Self-teaching, self-evolving system** | **See below** |

### What makes Layer 3 different

The system teaches itself and its students simultaneously:

- **AI-generated exercises**: Templates + parameters → AI creates the exercise, AI validates solvability, AI calibrates difficulty by attempting it
- **Meta-recursive**: The exercise generator uses the same skills the exercises teach
- **Evolving concept graph**: Which concepts correlate with success? The graph adapts based on learner data
- **Bootstrapping**: Advanced exercises involve building parts of the platform itself
- **Real infrastructure**: Multi-agent exercises use actual multi-agent systems, not simulations
- **The final exam**: Contributing a new exercise that passes the platform's validation pipeline

**The platform IS the curriculum.** Its git history teaches the Meta track. Its
infrastructure demonstrates every concept it covers.

### Market Validation

Comprehensive research confirms: **no platform applies proven exercise-based
pedagogy to AI-assisted development skills.** 84% of developers use or plan to
use AI tools (Stack Overflow 2025), but the learning path is entirely
unstructured. Courses exist (Anthropic, Scrimba, Udemy). Exercises don't.
The pieces are all there — Exercism's pedagogy, Meta's assessment rubric,
multi-agent orchestration patterns, context management research — nobody has
assembled them.

---

## A Learner's First Week

**Day 1** — Track Zero. Install Claude Code. Complete `echo-hello` (Layer 1:
tell AI to write a hello world function). Complete `echo-fizzbuzz` (Layer 1:
tell AI to write fizzbuzz with specific constraints). Unlock Foundation concepts.

**Day 2** — Choose Dictation track. Work through `constraint-specification`
exercises: write increasingly precise specs. Discover that "write a sort function"
produces garbage but "write a stable sort for structs by .priority (u8), breaking
ties by .created_at (ascending), returning a new Vec" produces correct code first try.

**Day 3** — Start Exploration track in parallel. Given an unfamiliar 50-file
codebase, find where authentication happens using only AI-assisted navigation.
Learn `context-loading` and `codebase-cartography`.

**Day 4** — Dialogue track opens. An exercise gives you a failing test and a
vague error message. Use iterative conversation with AI to diagnose and fix.
Learn `failure-first-debugging` and `progressive-disclosure`.

**Day 5** — Verification track. The Phantom Import exercise (above). First
exposure to `hallucination-detection`. The lesson sticks because you experienced
the failure mode, not just read about it.

**Week 2+** — Intermediate concepts unlock. Exercises combine skills across
tracks. By week 4, you're in Layer 5-6 territory: designing systems, reviewing
AI-generated PRs, managing context budgets. By month 2, you're building
exercises for the platform.

---

## Track Zero: The Onramp

Before tracks, before concepts — the first 10 minutes. **Claude Code native.**

1. **Clone the repo**: `git clone github.com/ericfode/ai-katas && cd ai-katas`
2. **Open first exercise**: `cd exercises/track-zero/echo-hello`
3. **Start Claude Code**: The directory's `CLAUDE.md` sets up the exercise context, briefs the learner, and guides them through their first AI-assisted task
4. **See feedback**: `npm test` runs acceptance criteria. Session export enables scoring.
5. **Choose your path**: `cd exercises/dictation/` or `cd exercises/verification/`

No custom CLI. No signup. Each exercise directory IS the exercise — CLAUDE.md
provides context, starter code provides the challenge, tests provide the grade,
and the exported Claude Code session provides collaboration quality feedback.

---

## A Concrete Exercise: "The Phantom Import"

To make this tangible, here's a complete exercise at Layer 4 (Chisel) in the
Verification track, training the `hallucination-detection` concept:

```yaml
# exercises/verification/phantom-import/config.yaml
slug: phantom-import
title: "The Phantom Import"
track: verification
concepts: [hallucination-detection, output-verification]
layer: 4
difficulty: 3  # out of 5 within layer

briefing: |
  Your teammate used an AI tool to add CSV export functionality to the user
  dashboard. The code looks clean, passes the linter, and the teammate says
  "it works on my machine." But something is wrong.

  The AI hallucinated a dependency. One of the imports doesn't exist as a
  real package. Find it, determine what it was supposed to do, and replace
  it with a real solution.

constraints:
  max_turns: 5          # You can ask your AI tool 5 questions max
  time_limit: 15m

acceptance:
  - tests_pass: true
  - no_hallucinated_deps: true  # Checked against known-real package list
  - original_functionality: preserved

scoring:
  correctness: pass/fail
  efficiency: turns_used / max_turns
  quality: solution_complexity_delta  # Did you over-engineer the fix?

reflection:
  - "How did you identify the hallucinated package?"
  - "What verification steps would catch this in a real code review?"
  - "Could you have caught this without running the code?"

mentor_notes: |
  The hallucinated package is `csv-transform-utils`. It looks real — it has
  a plausible name, the import pattern matches npm conventions, and the API
  surface is coherent. But it doesn't exist on npm.

  Optimal approach: Check package.json, run npm install, notice the 404.
  Or: search npm registry. Advanced: recognize the API surface is suspiciously
  convenient (it does exactly what's needed with no configuration).
```

**What the learner experiences**: They open a working-looking codebase, need to
figure out something is wrong, identify which part is hallucinated (not obvious —
the code is well-written), and fix it using their AI tool within 5 turns. They
learn to distrust "looks correct" and develop a verification reflex.

---

## Edge Cases & Failure Modes

### Skill Decay
AI tools evolve fast. An exercise testing "provide context manually" becomes
irrelevant when tools auto-discover context. **Mitigation**: Exercises test
transferable skills (decomposition, verification), not tool-specific mechanics.
The concept graph tags concepts as `stable` (decomposition — will always matter)
vs. `evolving` (context-loading — techniques change). Evolving concepts get
regenerated exercises quarterly.

### Gaming / Bypassing AI
A learner could just write the code themselves and skip the AI. That's fine —
the exercises where this matters (Context Puzzle, Specification Challenge) are
designed so the manual approach is prohibitively slow or impossible at scale.
For layer 1-3 exercises, manually solving is a valid strategy and still teaches
the underlying concept.

### Model Variance
The same exercise with Claude vs. GPT vs. Gemini produces different results.
**Mitigation**: Acceptance criteria test the final artifact (code, tests, design),
not the AI interaction. Exercises are validated against multiple models during
generation. Scoring dimensions like "efficiency" are normalized per-model when
tool-specific integrations are available.

### Beginner Cold Start
Someone who has never used an AI coding tool. Track Zero handles this explicitly —
10-minute onramp, no prerequisites, instant feedback. The first exercises are
designed to produce "wow, that worked" moments that motivate continued learning.

### Expert Plateau
Advanced users who've mastered all concepts. **Mitigation**: The Meta track is
infinite — contributing new exercises, improving the generator, building new
exercise formats. Expert users become contributors, not just consumers. The
platform's own development is an endless source of expert-level challenges.

### Exercise Convergence
AI-generated exercises could become repetitive. **Mitigation**: Exercise templates
include randomized parameters (language, domain, bug type, codebase structure).
The validation pipeline rejects exercises too similar to existing ones (embedding
similarity check). Community-contributed exercises inject diversity.

---

## Decisions (Resolved)

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Starting language | **TypeScript** | Widest AI tool support, npm ecosystem |
| Tool integration | **Claude Code native** | CLAUDE.md per exercise, session export for grading |
| Onramp mechanism | **CLAUDE.md per directory** | No custom CLI needed. Exercise IS the directory. |
| Session grading | **Claude Code conversation export** | Grader analyzes transcript for collaboration quality |
| Launch scope | **3 tracks, ~20 exercises** | Dictation + Verification + Exploration, Layers 1-4 |
| Exercise storage | **Monorepo, pre-committed** | `exercises/<track>/<slug>/` — versionable, forkable |
| Target user | **Devs already using AI tools** | Know the basics, want structured leveling up |
| Scoring | **Full scoring from day one** | Correctness + efficiency + autonomy + speed + quality |

## Open Questions

| Question | Status |
|----------|--------|
| Community contribution flow | Deferred to post-launch |
| Business model | Open source core, TBD on paid features |
| Name | "AI Katas" working title |
