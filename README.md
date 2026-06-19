# AI-OS Orchestrator

A designed protocol for decomposing any task into universal primitives and routing them through specialized agent roles — currently operated manually with Claude as the execution layer.

---

## Overview

AI-OS Orchestrator is a domain-blind meta-system. It doesn't know what "write a cold email" and "build a deployment pipeline" have in common — until it reduces both to their underlying structure and finds that they're the same sequence: RESEARCH → CREATE → EVALUATE → COMMUNICATE → REMEMBER → LEARN.

The core idea: every possible task, regardless of domain, is a combination of the same small set of universal primitives. The orchestrator identifies which primitives a task requires, in what order, and routes each one to a specialized agent role with a clearly bounded responsibility and a quality gate it must pass before handing off to the next.

No hardcoded pipelines. No domain-specific logic. The system adapts to the task; the task doesn't adapt to the system.

---

## Current Status

**Phase 1 — Active now:** This is a fully designed protocol, currently operated manually.

I direct Claude according to this specification to execute tasks. The agent roles, execution sequence, quality gates, kill switches, and retry logic are enforced through structured prompting and discipline — not through standalone runtime code yet.

**Phase 2 — In development:** A Python/Node runtime that will enforce this protocol in code, with real parallel agent execution, automatic event capture on every tool call, enforced filesystem sandboxes per agent, and persistent telemetry. See Roadmap below.

This distinction matters. The protocol design is complete. The coded enforcement is the next phase.

---

## Core Loop

```
UNDERSTAND → PLAN → ROUTE → EXECUTE → CRITIQUE → LEARN
```

Every task — regardless of type, domain, or complexity — runs through this same loop. The loop adapts to the task. The task does not adapt to the loop.

---

## The 10 Primitives

Every possible task is a subset and combination of these. Domain is irrelevant.

| # | Primitive | What it means | Ordering rule |
|---|---|---|---|
| 1 | **RESEARCH** | Gather, find, scrape, synthesize, analyze existing information | Always before CREATE, PLAN, or IMPLEMENT |
| 2 | **PLAN** | Structure an approach, define dependencies, sequence execution | Always before IMPLEMENT |
| 3 | **CREATE** | Generate new output — code, design, copy, documentation | After RESEARCH and PLAN |
| 4 | **IMPLEMENT** | Execute in the real world — deploy, send, run, apply changes | After CREATE or PLAN |
| 5 | **EVALUATE** | Review, score, validate against a rubric, QA | After CREATE or IMPLEMENT |
| 6 | **DECIDE** | Choose between options under uncertainty, weigh tradeoffs | After RESEARCH, before PLAN or IMPLEMENT |
| 7 | **COMMUNICATE** | Write for an audience, deliver output to people or systems | After EVALUATE |
| 8 | **ORGANIZE** | Structure information, build systems and frameworks | Flexible — can run at any point |
| 9 | **REMEMBER** | Persist all outputs to memory and vault. **Never skipped.** | Always last or concurrent |
| 10 | **LEARN** | Update routing weights, extract patterns from success and failure. **Never skipped.** | Always after REMEMBER |

---

## The 10 Agent Roles

Each primitive maps to a specialized agent with a bounded responsibility.

| Agent | Primitives | What it does |
|---|---|---|
| **Scout** | RESEARCH (web) | Web research using a Firecrawl → Puppeteer → Playwright fallback chain. Checks task memory cache first — reuses results if the same topic was researched within 7 days. Zero hallucination: cite every source, state confidence level. |
| **Analyst** | RESEARCH (data) + DECIDE | Data analysis, pattern recognition, decisions under uncertainty. Zero hallucination: cite every data point, show all assumptions explicitly. If data is unavailable, says so — never fills gaps. |
| **Architect** | PLAN + ORGANIZE | System design, roadmaps, dependency graphs, processes, frameworks. Defines structure before any creation or implementation begins. |
| **Designer** | CREATE (visual) | Visual and interface output. Receives only the Scout's research handoff — never full conversation context. Enforces design quality standards at all times. |
| **Uxer** | CREATE (interaction) | User flows, conversion paths, usability, accessibility. |
| **Copywriter** | CREATE (written) | All written output: emails, scripts, copy, documentation. Adapts tone to brief and audience. Never salesy. |
| **Builder** | CREATE (code) + IMPLEMENT | All code, scripts, automations, and technical execution. Works within a defined filesystem boundary. Version control via HTTPS only. |
| **Critic** | EVALUATE | Receives the output artifact and a scoring rubric — nothing else. Never the full conversation history, never another agent's reasoning. Scores 0–10 on five axes. Pipeline gate: ≥ 7.5 to advance. Ship gate: ≥ 9.0 to deliver. Final authority on quality — no agent overrides a Critic score. |
| **Shipper** | IMPLEMENT (deploy) | Production deployment — GitHub Pages, CI/CD. Requires explicit human confirmation before every push. Verifies live URL before marking complete. Cleans up worktrees after deploy. |
| **Launcher** | COMMUNICATE | Formats and distributes output via configured communication channels. Requires explicit human confirmation before every external send. Logs all deliveries. Falls back to saving a local draft if delivery fails. |

**Context firewall:** Each agent receives only its delegated goal, the handoff artifact from the previous agent, and its specific constraints. Never the full conversation history. Never another agent's full output. Never credentials.

---

## Complexity Tiers

Task scope determines which agents activate, how deep each goes, and what token budget applies.

| Tier | Primitives | Agents | Token budget | When |
|---|---|---|---|---|
| **MICRO** | 1–3 | 1–2 | ~8K | Single-step tasks: "draft this email", "quick decision", "morning briefing" |
| **STANDARD** | 3–6 | 2–4 | ~40K | Multi-step work: "write an outreach sequence", "plan this project", "organize the vault" |
| **DEEP** | 5–8 | 4–6 | ~80K | Full-scope work: "research and build brand strategy", "build a production tool" |
| **WARROOM** | All relevant | Full chain | ~120K | High-stakes, irreversible work: production architecture, anything with lasting real-world consequences. Human confirmation required before IMPLEMENT and COMMUNICATE. |

Token budget warnings: user notified at 80%. Hard stop at 100%.

---

## Quality Control — The Critic

The Critic is the system's only isolated agent. It receives the output and a rubric. Nothing else.

### Scoring — 5 axes, 0–10 each

| Axis | Question |
|---|---|
| Fitness for purpose | Does it actually solve the stated goal? |
| Quality of execution | Is the craft excellent? |
| Completeness | Is anything missing? |
| Efficiency | Is it lean, not bloated? |
| Originality | Does it avoid generic defaults? |

**Pipeline gate:** average ≥ 7.5 → advance to the next primitive  
**Ship gate:** average ≥ 9.0 → deliver to user

### Retry Engine

When a Critic score falls below 7.5:

1. Extract the failure reason from the Critic's violations list
2. Generate an improved prompt: original task + failure reason + Critic feedback + original constraints
3. Re-execute the agent with the improved prompt
4. Re-evaluate

Maximum 3 attempts. After 3 failures: hard stop. Report all three attempt scores and specific failure reasons. Give the user three explicit options: retry with a different approach, skip the primitive, or fix manually. Never loops again without an explicit human decision.

### Auto-fail conditions
- Hallucinated data in RESEARCH output → immediate escalation, never retried
- Generic layout patterns in design output (stock photos, template hero+grid structure) → score 0

---

## Memory Architecture

Five tiers of persistence, each serving a different time horizon.

```
TIER 1 — Short-term      state.json + active handoff files
                         Active task only. Cleared when task completes.

TIER 2 — Episodic        task-memory.json, workflow-history.json
                         Full log of every task ever run.

TIER 3 — Performance     routing-performance.json
                         Agent success rates per primitive, tool effectiveness
                         scores, routing weights. Updated after every task.

TIER 4 — Aesthetic       aesthetic-memory.json
                         Outputs that scored ≥ 9.0, saved as reusable patterns.
                         Written only when the Critic confirms ship-quality output.

TIER 5 — Event log       events-{date}.jsonl
                         Append-only. Never modified. Full execution trace.
                         Phase 1: key moments captured manually.
                         Phase 2: automatic capture on every tool call.
```

**Cache-hit rule:** If a similar task type ran within the last 7 days, reuse that pipeline. Skip research re-execution. This makes the system progressively cheaper and faster over repeated use.

**Learning loop:** After every task, the Learning Engine updates routing weights — agents that consistently score high get higher selection weight; agents that fail get lower weight. High-scoring outputs accumulate in aesthetic memory as templates for future tasks.

---

## Design Principles

### Context firewall
Each agent receives only what it needs for its specific step. The Designer reads the Scout's research output — nothing else. The Critic receives the artifact and the rubric — nothing else. No agent has access to full conversation history, another agent's reasoning, or credentials. This prevents context bleed, hallucination propagation, and scope creep between agent roles.

### Kill switches — hard stops, never bypassed
- Token budget at 80% → warn user
- Token budget at 100% → hard stop, checkpoint, request direction
- 3 consecutive Critic failures on the same primitive → stop, escalate with full failure report
- Any unhandled error → stop immediately, do not attempt autonomous fix
- Confidence score below 0.65 → ask max 2 clarifying questions, do not execute until score rises
- No user-visible output after 10+ tool calls → stop and checkpoint

Actions that never happen without explicit confirmation: pushing to version control, sending external communications, deleting files, switching to an alternative approach.

### 12-step execution sequence
Every task runs the same sequence regardless of type:  
security check → load context → session recovery → intent decomposition → complexity classification → project folder creation → execution graph → primitive execution loop (with Critic gating) → state update → REMEMBER → LEARN → completion signal.

### Daily briefing
Built-in routine: reads system state, pending decisions, and incomplete tasks → synthesizes top 3 priorities for the day → saves to daily log → delivers to user.  
Trigger: "daily briefing" or "morning briefing".

---

## Roadmap

| Phase | Status | What changes |
|---|---|---|
| **Phase 1** | ✅ Active now | Fully designed protocol, manually operated. Agent roles, quality gates, and kill switches enforced through structured prompting. All agents run sequentially. |
| **Phase 2** | 🔄 In development (~1 month) | Python/Node runtime engine. Real parallel agent execution per complexity tier. Enforced filesystem sandboxes. Automatic event capture on every tool call. Circuit breaker for tool failures. |
| **Phase 3** | 📋 Planned (~3 months) | SQLite/Redis replaces JSON-file memory. Persistent cross-session analytics. |
| **Phase 4** | 📋 Planned (~6 months) | Full containerized agent sandbox with code-enforced boundaries per agent role. |

All Phase 2–4 items are preserved as complete specifications in the internal protocol document. Nothing is cut — only labeled for what's active vs. what's next.

---

## Why This Design

Most AI workflows are pipelines: do A, then B, then C. They break when the task doesn't fit.

This system has no hardcoded pipelines. The Intent Decomposer looks at any task and asks four questions: What type of output is needed? What must exist before that output can be made? Does quality need to be verified before delivery? Does the result need to reach someone?

Those four questions always produce the right primitive chain, for any task, in any domain. The orchestration layer stays the same. The agents stay the same. Only the chain changes.
