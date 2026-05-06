# Brainstorm Agent Team — Design Notes

> A Claude Code skill that runs structured multi-agent brainstorming: four parallel creative personas evaluated by a dedicated Realist agent across configurable rounds — demonstrating deliberate orchestration of parallel LLM agents with per-agent context isolation.

## What This Skill Does

When triggered, the skill collects four parameters from the user: the brainstorm topic, a persona mode (fixed archetypes or topic-adapted), a control mode (checkpoint-each, one-checkpoint, or autonomous), and a round count. It then runs this loop for each round: spawn all creative persona agents in parallel, wait for their outputs, spawn a Realist agent sequentially with all ideas combined, optionally pause for user steering, then continue. After all rounds, it compiles a ranked synthesis document — every idea annotated with the Realist's effort/impact/risk assessment and a 🟢🟡🔴 verdict.

The fixed persona set is: Visionary (ignores constraints, asks what's 10x better), Domain Expert (draws on precedent and proven patterns), Wild Card (cross-domain connector, says things nobody else would), and Devil's Advocate (challenges assumptions, stress-tests ideas). In adapted mode, Claude selects domain-relevant personas before round 1 and asks for confirmation.

## Why This Format

A Python script could run a brainstorming loop, but it can't hold a persona. The Visionary's job is to stay in a specific cognitive stance across three rounds, push back on a 🔴 verdict from the Realist if it conflicts with their long-horizon framing, and produce ideas that are genuinely different from what the Domain Expert would produce. That requires language model judgment — not deterministic logic.

The skill format is also right here because the orchestration is stateful in ways that are natural for an LLM context: tracking which ideas belong to which persona, feeding each agent only their own prior ideas (not everyone's), and adapting checkpoint behavior to the user's control mode. A script would need to serialize all of this explicitly; the skill maintains it in working context.

## Prompt Engineering Decisions

### Parallel creative agents, sequential Realist

Creative agents spawn simultaneously using parallel Agent tool calls. The Realist spawns only after all creative agents have returned. This isn't just an efficiency choice — it models the right epistemic structure. Creative agents should generate without being anchored to each other's framing. The Realist needs to see all ideas to make comparative verdicts and pick round top picks. Sequential creative agents would anchor on each other; a Realist running after each agent would evaluate in partial information.

### Per-agent context isolation in round 2+

Each creative agent's round 2+ prompt includes only that agent's own ideas from the prior round plus the Realist's verdicts on those ideas specifically — not all ideas from all agents. Sharing all context with all agents causes convergence: by round 3 the "four perspectives" become one perspective with minor variations. Isolation preserves genuine divergence. The cost is orchestration complexity — the skill explicitly tracks per-persona idea attribution across rounds.

### Realist as a structured first-class agent

The Realist isn't a prompt modifier — it's a separate agent with a defined identity, a specific output schema (Effort / Impact / Key risk / Verdict), and a required closing move ("Top picks this round"). Making it a distinct agent means it can't anchor on having participated in ideation, and its structured output feeds directly into the synthesis document.

### Three control modes as explicit parameters

`checkpoint-each` pauses after every round. `one-checkpoint` pauses after round 1 then runs autonomously. `autonomous` produces the full synthesis without interruption. Different sessions have different stakes. Hardcoding one behavior optimizes for one use case and breaks the others.

## Workflow Design

```
User trigger
    ↓
Setup: collect topic, persona mode, control mode, rounds
    ↓
[if adapted mode] Define personas → user confirmation
    ↓
Round loop (N times):
    ├── Spawn creative agents IN PARALLEL (one per persona)
    │       Each agent: persona prompt + [round 2+: own prior ideas + verdicts]
    ↓
    ├── Collect all creative outputs
    ↓
    ├── Spawn Realist SEQUENTIALLY with all ideas
    │       Output: effort / impact / risk / verdict per idea + top picks
    ↓
    └── Checkpoint? (per control mode)
            checkpoint-each → present summary, wait for steering
            one-checkpoint → pause after round 1 only
            autonomous → continue immediately
    ↓
Compile synthesis document
    ↓
Output ranked recommendations + one concrete next step
```

State the orchestrator maintains: per-persona idea lists, Realist verdicts keyed by idea name, round number, top picks per round. This lives in the orchestrator's working context.

## What This Demonstrates

**Multi-agent orchestration with deliberate parallelism.** Parallel Agent tool calls are straightforward in Claude Code, but using them correctly requires reasoning about when parallelism helps (independent ideation) vs. when it breaks things (comparative evaluation). This skill makes that distinction explicit.

**Context isolation as a design choice.** Most multi-agent examples share all context with all agents. Per-agent isolation is a specific architectural decision with a specific reason: preventing convergence. It's the kind of choice that looks like unnecessary complexity until you've seen what happens without it.

**Structured evaluation as a first-class agent role.** The Realist pattern — a separate agent with a fixed output schema that evaluates after ideation — is reusable beyond brainstorming. The same pattern applies to code review agents, proposal review workflows, or any process where evaluation needs to be decoupled from generation.

**UX design for agentic control.** The three control modes are a user-facing interface decision. Giving users a choice between full autonomy and granular checkpoints respects that different sessions have different stakes.

## Install

```bash
# Clone and install as a Claude Code skill
git clone https://github.com/kironiyer-source/brainstorm-agent-team ~/.claude/skills/brainstorm-agent-team
```

Then use `/brainstorm-agent-team` in Claude Code.

## Files

```
brainstorm-agent-team/
├── SKILL.md                        # orchestration logic
└── references/
    ├── personas.md                 # full persona identity prompts
    └── synthesis-template.md      # output document structure
```

## License

MIT
