# PRD: AI Katas — Progressive Exercise Platform for AI-Augmented Programming

## Problem Statement

Developers are rapidly adopting AI coding tools (Claude Code, Copilot, Cursor) but learning to use them effectively through trial-and-error. There is no structured curriculum for the **collaboration skills** that determine whether AI tools make you 10x more productive or just 1.1x. Existing resources are tool-specific tutorials, prompt engineering cookbooks, or blog posts — none offer progressive, assessed skill-building with automated feedback.

**Who**: Developers at all levels who use (or want to use) AI coding tools daily.
**Why now**: AI coding tools have crossed the adoption threshold. The bottleneck has shifted from "can I use this tool?" to "am I using it well?" The skill gap between expert and novice AI-augmented developers is widening and becoming career-defining.

## Goals

1. **Structured skill taxonomy**: Define the atomic skills (concepts) of human-AI collaboration, organized into a learning DAG with prerequisites and progression.
2. **Automated assessment**: Every exercise has machine-checkable acceptance criteria — tests pass or they don't. No subjective grading.
3. **Progressive difficulty**: 8 difficulty layers (Echo through Fleet) that map to increasing AI autonomy and human orchestration skill.
4. **Tool-agnostic core**: Skills transfer across AI tools. Claude Code as reference integration, but exercises work with any tool.
5. **AI-native exercise generation**: Exercises generated from templates + parameters, validated for solvability, difficulty-calibrated by AI self-attempt.
6. **Zero-friction onramp**: Clone repo, run command, start learning in under 10 minutes (Track Zero).
7. **Measurable progress**: Learners can see concept mastery across tracks, with scoring beyond pass/fail (efficiency, autonomy, speed, quality).

## Non-Goals

- **Not an AI/ML course**: No model training, fine-tuning, or ML theory.
- **Not a prompt engineering cookbook**: Skills are about collaboration patterns, not magic phrases.
- **Not tool-specific tutorials**: No "Getting started with Copilot" — transferable skills only.
- **Not a code learning platform**: Assumes the learner can already program. This teaches *how to work with AI*, not how to code.
- **Not a certification program**: No formal credentials (at least not in v1).
- **Not multi-language from day one**: Start with TypeScript, expand later.

## User Stories / Scenarios

### Beginner Developer (Cold Start)
> "I installed Claude Code yesterday. I don't know what to ask it or when to trust the output."

Starts at Track Zero. Within 10 minutes, completes `echo-hello` and `echo-fizzbuzz`. Discovers that precise specs produce better code. Unlocks Foundation concepts and chooses a track.

### Intermediate Developer (Skill Plateau)
> "I use Copilot daily but I feel like I'm only scratching the surface. I accept suggestions without really evaluating them."

Enters Verification track at Layer 4. The Phantom Import exercise reveals their blind spot — they trusted well-formatted code that contained a hallucinated dependency. Develops a verification reflex. Cross-tracks to Exploration to learn systematic codebase navigation.

### Senior Developer (Orchestration)
> "I manage a team adopting AI tools. I need to understand multi-agent workflows and design systems that AI can implement reliably."

Enters Delegation and Orchestration tracks at Layers 6-8. Designs architecture that AI agents can implement without human intervention. Practices multi-agent decomposition, conflict resolution, pipeline construction.

### Expert / Contributor
> "I've mastered the exercises. I want to contribute."

Meta track: builds new exercise formats, improves the generation pipeline, contributes exercises that pass the platform's validation. The platform's own development is an infinite source of expert challenges.

## Constraints

### Technical
- **Docker-based test runners**: Each exercise runs in a sandboxed environment (language-specific Docker container). Must support at least TypeScript at launch.
- **Git-native**: Exercises are repos. Starter code, acceptance criteria, and scoring all live in version control.
- **CLI-first**: Primary interface is a CLI tool (`ai-katas`). Web dashboard is a future nice-to-have, not launch-critical.
- **Exercism architecture inspiration**: Test runner produces `results.json` with per-test pass/fail and scoring dimensions. Analyzer runs post-test for style/quality.

### Business / Scope
- **Open source exercises**: Core exercise library is free and open.
- **TypeScript first**: Single language at launch. Multi-language support is architecture concern (must not paint ourselves into a corner) but not v1 deliverable.
- **Incremental buildability**: Track Zero onramp first, then expand track by track. Must be usable (and valuable) with only a subset of tracks implemented.

### Resource
- **Built in Gas Town**: Rig-based development with autonomous agents. Must be compatible with the merge queue workflow.
- **Repo**: `github.com/ericfode/ai-katas`

## Open Questions

1. **Exercise storage format**: Flat files in a monorepo? Separate repos per exercise? How do generated exercises get persisted and versioned?
2. **CLI architecture**: Custom CLI or extend an existing framework (oclif, commander)? What's the minimal CLI surface for Track Zero?
3. **Scoring data persistence**: Where do learner scores live? Local SQLite? Remote service? How does cross-device progress sync work (if at all in v1)?
4. **Exercise generation pipeline**: How does template-to-exercise generation work in practice? What validates "solvability"? How is difficulty calibrated?
5. **Concept graph data model**: How is the learning DAG stored? How does the adaptive difficulty engine query it to select next exercises?
6. **Multi-model validation**: VISION.md says exercises are "validated against multiple models during generation." What does this mean concretely? Which models? What's the failure threshold?
7. **Community contribution flow**: How do external contributors submit exercises? What's the validation pipeline for contributed exercises?
8. **Interaction logging**: Scoring dimensions like "efficiency" and "autonomy" benefit from AI tool integration. What's the privacy model? How opt-in is this?
9. **Name**: "AI Katas" works but is it the final name?
10. **Minimum viable track set**: Do we need all 7 tracks for a meaningful launch, or can we ship with 2-3 (e.g., Dictation, Verification, Exploration)?

## Rough Approach

### Phase 1: Track Zero + Foundation (MVP)
- Build the CLI scaffolding (`ai-katas start`, `ai-katas submit`, `ai-katas status`)
- Implement Docker-based test runner for TypeScript
- Hand-author 5-10 seed exercises across Layers 1-3 (Echo, Mirror, Lens)
- Implement `results.json` output format with pass/fail scoring
- Track Zero onramp: install tool, run first exercise, see feedback, choose track
- Concept graph: static YAML/JSON, no adaptive engine yet

### Phase 2: Core Tracks + Exercise Generation
- Implement 3 core tracks: Dictation, Verification, Exploration
- Build exercise generation pipeline: templates + parameters + AI generation + validation
- Add scoring beyond pass/fail (efficiency, autonomy)
- Implement concept prerequisite enforcement (DAG-based unlocking)
- Expand to Layers 4-5 (Chisel, Compass)

### Phase 3: Advanced Tracks + Adaptive Difficulty
- Add Dialogue, Delegation tracks
- Adaptive difficulty engine (generate harder/easier variants based on performance)
- Layers 6-7 (Blueprint, Engine)
- Analyzer for post-test quality/style feedback

### Phase 4: Orchestration + Meta
- Orchestration track with multi-agent exercises
- Meta track: contributing exercises, building platform components
- Layer 8 (Fleet) with simulation environment
- Community contribution pipeline

**Key architectural bet**: Start with the test runner and exercise format. If those are right, everything else (CLI, generation, scoring, adaptive difficulty) layers on top. If the exercise format is wrong, everything built on it has to change.
