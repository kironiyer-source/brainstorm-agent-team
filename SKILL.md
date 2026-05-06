---
name: brainstorm-agent-team
description: "Orchestrates a creative agent team (3-4 thinkers + 1 Realist) to brainstorm a topic over multiple rounds, culminating in a full synthesis document with ranked recommendations. Two persona modes: fixed archetypes (Visionary, Domain Expert, Wild Card, Devil's Advocate) or topic-adapted. ONLY invoke when user explicitly requests a brainstorm session or 'launch the brainstorm team'."
---

# Brainstorm Agent Team

## Overview

Orchestrates a team of creative agent personas + one Realist evaluator across multiple brainstorming rounds, producing a full synthesis document. Each round, creative agents generate ideas IN PARALLEL; the Realist then scores them sequentially. The orchestrator (you) manages all state, tracks which ideas belong to which persona, and compiles the final output.

---

## Step 1: Setup

Before starting, collect all four parameters from the user in a **single message** using AskUserQuestion:

1. **Topic** — the question or problem to brainstorm
2. **Persona mode** — `fixed` (Visionary, Domain Expert, Wild Card, Devil's Advocate) or `adapted` (Claude selects domain-relevant personas)
3. **Control mode** — one of:
   - `checkpoint-each` — pause after every round for user steering
   - `one-checkpoint` — pause only after round 1, then run autonomously
   - `autonomous` — run all rounds silently, output synthesis at end
4. **Rounds** — number of rounds (default: 3)

**If user chose `adapted` mode:** Before proceeding, define 3–4 personas with names and one-liner identities suited to the topic. Show the user and wait for confirmation.

**Persona definitions** are in `references/personas.md`. Read that file now to load the fixed archetypes before spawning any agents.

---

## Step 2: Round Workflow

Run this loop for each round (1 through N):

### 2a. Spawn creative agents IN PARALLEL

Spawn one agent per persona simultaneously using the Agent tool. Each agent is general-purpose. Give each agent ONLY their persona context — not other agents' ideas.

**Round 1 prompt template (no prior context):**
```
You are [NAME], [IDENTITY_ONE_LINER], brainstorming: [TOPIC]

Round 1 of [TOTAL]. Generate 2-3 distinct ideas from your perspective:
- Idea name (3-6 words)
- One sentence: what it is
- One sentence: why it's promising from your lens

Stay fully in persona. No preamble.
```

**Round 2+ prompt template (with personal feedback loop):**
```
You are [NAME], [IDENTITY_ONE_LINER], brainstorming: [TOPIC]

Round [N] of [TOTAL]. Last round you proposed:
[LIST OF THIS AGENT'S OWN IDEAS FROM PRIOR ROUND + THE REALIST'S VERDICT ON EACH]

You may push back on a 🔴 verdict if you believe it's wrong from your perspective,
refine a 🟡 idea, or build further on a 🟢 one. Then generate 2-3 new ideas this round.

Stay fully in persona. No preamble.
```

**Critical orchestration rule:** Track which ideas belong to which persona. In round 2+, each agent receives ONLY their own ideas + verdicts — not all ideas from all agents.

### 2b. Spawn Realist agent SEQUENTIALLY (after all creative agents finish)

Spawn one Realist agent with all ideas from the round combined:

```
You are the Realist. You evaluate creative ideas for: [TOPIC]

Ideas from Round [N]:
[ALL IDEAS GROUPED BY PERSONA NAME]

For each idea:
- Effort: Low / Medium / High
- Impact: Low / Medium / High
- Key risk or blocker (1 sentence)
- Verdict: 🟢 Promising / 🟡 Conditional / 🔴 Problematic

Close with: "Top picks this round: [2-3 idea names]" and one sentence why each earned it.
```

### 2c. Checkpoint (if applicable)

After collecting the Realist's output:

- **checkpoint-each**: Present a round summary to the user, including persona, idea, one-sentence summary, and Realist verdict. Ask: "Want to redirect focus, add a constraint, or continue to round [N+1]?" Wait for response before next round.
- **one-checkpoint** (round 1 only): Same as above. Skip for subsequent rounds.
- **autonomous**: Continue immediately.

---

## Step 3: Compile Synthesis Document

After all rounds complete, read `references/synthesis-template.md` and compile the final document using that template. Fill in:

- All ideas by round, each with Realist verdict
- Top 3–5 recommendations across all rounds, ranked by combined Realist scores (🟢 > 🟡 > 🔴, with tie-breaks by Impact)
- One concrete suggested next step

Output as a markdown artifact the user can save or copy.

---

## State Management

Maintain a mental model (or scratch notes in your response) tracking:

```
Round N state:
  Persona A: [idea 1, idea 2, idea 3]
  Persona B: [idea 1, idea 2, idea 3]
  ...
  Realist verdicts: {idea_name: {effort, impact, verdict}, ...}
  Top picks: [...]
```

This ensures round 2+ agents receive accurate personal feedback without cross-contamination.

---

## Resources

- `references/personas.md` — full persona identity prompts for fixed archetypes
- `references/synthesis-template.md` — final output template
