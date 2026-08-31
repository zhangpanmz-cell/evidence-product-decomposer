# Product decomposition methodology

Apply this after the evidence gate passes. The decomposition is evidence-led and archetype-adaptive.

## Classify before decomposing

Use observed behavior to select a primary and optional secondary archetype.

| Archetype | Behavioral signals | Primary decomposition focus |
|---|---|---|
| AIGC creation tool | prompts, media generation, assets, regenerate, style/model controls | staged creative journey, asset graph, consistency, models, cost/latency, versions, export |
| General execution agent | plans, tools, external actions, long tasks, approvals | plan/execute/verify, authorization, state, idempotency, retries, interruption, audit |
| Conversational companion | persona, ongoing dialogue, memory, relationship framing | persona contract, memory lifecycle, emotional safety, privacy, coherence, boundary recovery |
| Knowledge/research assistant | search, citations, documents, synthesis | retrieval, freshness, source fidelity, uncertainty, reproducibility, permissions |
| Workflow/collaboration product | shared tasks/objects, roles, approvals, notifications | ownership, permissions, concurrency, version conflicts, audit trail |
| Transactional/marketplace product | catalog, eligibility, payment, fulfillment | trust, commit boundary, payment, fraud, fulfillment, refund/dispute, compliance |

For hybrids, state the combination and adjust weighting. A creative tool that autonomously executes external actions is primarily AIGC with execution-agent controls.

## User layer

Reconstruct observable experience before architecture.

### Common questions

- Who are the actors, and what job are they trying to finish?
- Where does the journey enter, and what inputs are required?
- What does the interface ask the user to decide?
- Which decisions spend money, consume credits, publish, overwrite, or trigger irreversible work?
- What feedback is immediate, delayed, ambiguous, or contradictory?
- Where can the user modify, undo, retry, pause, cancel, or return?
- What result is actually visible, not merely claimed?
- What emotion or uncertainty is created by the interface evidence?

### Archetype emphasis

- **AIGC:** brief → plan → asset stages → generation → selection/edit → preview/export; capture style/model/format/cost choices and asset consistency.
- **Execution agent:** request → clarification → plan → authorization → tool execution → verification → handoff; emphasize side effects and recovery.
- **Companion:** onboarding/persona → conversation → memory write/read → sensitive moment → boundary/safety → continuity; emphasize consent and emotional harm.
- **Research:** question → source collection → ranking → synthesis → citation → correction; emphasize freshness and unsupported claims.

### Required outputs

- evidence-backed journey table;
- decision and confirmation map;
- normal, modification, failure, and interruption paths;
- user pain points and opportunity hypotheses, separated from fact;
- a state or journey diagram when sequence is non-trivial.

## Technology layer

Map behavior to capabilities without inventing stack vendors.

### Inspect

- channels and interface modules;
- application/domain modules;
- orchestration or workflow control;
- functional tools/services;
- synchronous vs long-running task behavior;
- state sources and projections;
- integrations and external side effects;
- security, permissions, billing, observability, evaluation, and operations.

### Key tests

- Is there a single authoritative task state?
- Does an agent reply advance state, or only a successful tool/result write?
- Are confirmation and authorization explicit records?
- Can retries duplicate money, messages, assets, or external actions?
- Does cancellation propagate to running work?
- Can a successful asset become orphaned when state writing fails?
- Are failure and partial success represented separately?
- Which components are facts, inferred functions, proposals, or unknown?

Use a component/layer diagram for boundaries and a sequence diagram for a representative action. Edge labels should name inputs, calls, reads/writes, results, confirmations, or errors.

## Model layer

Treat “an AI did it” as insufficient. Identify observable model responsibilities and constraints.

### Inspect

- task categories: planning, extraction, generation, retrieval, classification, ranking, speech, image, video, moderation;
- model names/configurations only when visible;
- prompt/context assembly and upstream references;
- tool selection vs model output;
- model capability limits: context, format, duration, resolution, references, language, latency, cost;
- safety and content policy gates;
- evaluation and user feedback;
- routing, fallback, retries, and partial failure;
- whether model success is independently verified.

### Archetype emphasis

- **AIGC:** model per modality, style/reference conditioning, identity consistency, asset lineage, quality evaluation, cost/latency tiers.
- **Execution agent:** planner/executor separation, tool authorization, structured output validation, hallucinated actions, external result verification.
- **Companion:** persona consistency, memory retrieval, safety classifiers, escalation, refusal quality, emotional dependency risks.
- **Research:** retrieval model, reranking, grounding, citation alignment, freshness, uncertainty calibration.

### Rules

- If only output proves a model capability exists, mark the runtime/function as inference and vendor as unknown.
- UI model selectors are facts; dynamic routing is not proven unless observable.
- Never infer exact prompts or hidden reasoning.
- Put safety, permissions, and billing enforcement in non-bypassable services as recommendation, not prompt-only policy.

## Data layer

Reconstruct objects, ownership, references, versions, and state.

### Inspect

- users, organizations/tenants, roles and permissions;
- projects/conversations/tasks/workflow runs;
- messages, plans, approvals and confirmations;
- domain objects and generated assets;
- model invocations, tool calls, results and errors;
- versions, history, lineage, hashes and stale/invalid states;
- long-term memory and user preferences;
- private/public asset separation;
- billing reservations/ledger entries;
- evaluation and feedback records;
- retention, deletion, export and audit.

### Key questions

- Who produces and consumes each object?
- Is the object read-only, mutable, or versioned?
- What is the stable identifier?
- Which upstream versions produced each downstream asset?
- What becomes stale when an upstream object changes?
- Are chat, task, canvas, asset index, API, and database consistent?
- Are there write-only or read-only fields with no observable consumer or producer?
- Can private memory or assets leak across users or projects?

Use an entity table and ER diagram only when relationships are supported or explicitly marked as proposed.

## Cross-layer synthesis

Pick the most representative user action and trace it across all layers:

| Stage | User layer | Technology layer | Model layer | Data layer |
|---|---|---|---|---|
| Intent | action and goal | UI/API entry | intent understanding | input record/context |
| Decision | confirmation/choice | workflow gate | capability/cost interpretation | confirmation/config version |
| Execution | waiting/progress | tool/service/task | model invocation | task/result/asset write |
| Verification | inspect/accept/modify | validator/state reconciliation | evaluation model or checks | validation/feedback/state |
| Handoff | next action | downstream module/agent | next model/tool | asset refs/context package |

This table prevents four isolated layer descriptions.

## As-Is and To-Be

### As-Is

Only include evidenced or carefully inferred current behavior. Show strengths, gaps, contradictions, and confidence.

### To-Be

Mark every item `【建议设计】`. Prioritize mechanisms that close observed risks:

- authoritative state machine;
- explicit confirmations and authorization receipts;
- typed tools and schema validation;
- idempotency and partial-success handling;
- immutable versions and dependency invalidation;
- asset/data lineage;
- safety, billing, permission hard gates;
- model capability registry;
- observability and evaluation;
- privacy and retention controls.

Do not name a database, queue, cloud provider, language, or framework as current implementation without code or operational evidence.

## Risk checklist by archetype

### AIGC

- identity/style drift;
- regeneration overwrites or duplicates assets;
- final output claimed before all media exists;
- cost/latency hidden before generation;
- content safety/rights uncertainty;
- asset versions and references break downstream.

### Execution agent

- unauthorized external action;
- plan claim differs from tool result;
- repeated side effects on retry;
- task continues after cancellation;
- partial success hidden;
- external state and local state diverge.

### Conversational companion

- harmful emotional dependency or manipulation;
- memory written without clear consent;
- sensitive memory leaks or persists unexpectedly;
- persona inconsistency;
- crisis/safety handling failure;
- user cannot inspect, correct, or delete memory.

### Research

- fabricated or mismatched citations;
- stale evidence;
- source permissions ignored;
- synthesis hides uncertainty;
- retrieval misses authoritative sources;
- user cannot reproduce result.

## HTML report quality bar

- Lead with conclusions and evidence gaps.
- Use a consistent legend for fact, inference, design, unknown, and conflict.
- Provide evidence IDs near claims, not only in an appendix.
- Preserve exact short button, status, and error text where useful.
- Diagrams remain readable and scroll inside their containers, not the entire page.
- Include print styles and responsive layout.
- Do not leave empty tables, dead controls, placeholders, or copied example product names.
- Validate diagram parsing, interactions, console logs, and basic viewport overflow before delivery.

