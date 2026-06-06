# Codified Governance: Building Software the Correct Way with AI-Native SDLC

**Platform:** Medium
**Audience:** Engineering leaders (VPs, Heads of Engineering, Staff Engineers) + Practitioners (Tech Leads, Architects, Senior Developers)
**Target length:** ~2,300 words
**Language:** English
**Status:** Outline / Draft skeleton

---

## Central Thesis

> AI agents and skills are the new enforcement layer for engineering governance.
> They make the correct way the easiest way — and they make it scale.

The article is **not** anti-AI or anti-speed. It is pro-correct AI use: agents and skills as the mechanism that lets you move fast at the task level while the system enforces correctness at the process level.

Vibe coding is the villain (named, not dwelled on). Ungoverned governance (correct but slow, skipped under pressure) is the twin villain. The protagonist is the AI-governed SDLC.

---

## Narrative Structure

**Structure B** — Contrast story → Framework → Implementation depth → Takeaways
**With a D segment** in the middle — walkthrough of a concrete scenario (positive framing: new engineer ships governed feature)

---

## Section Outline

---

### §1 — The Paradox (~200 words)

**Hook:** 75% of engineers use AI tools. Most organizations see no measurable improvement in delivery performance.

**Why:** AI tools added to ungoverned processes accelerate chaos, not quality. The specification bottleneck — not tool capability — is what limits output.

**The vibe coding problem:** Speed without discipline. Requirements living in chat history. Context lost between sessions. Technical debt at AI velocity.

**The governance trap:** Correct processes (PRD, ADR, TDD, PRR) exist on paper but are skipped under deadline pressure because they are friction, not flow.

**Closing tension:** The answer is not to choose between speed and correctness. It is to make them the same thing.

---

### §2 — Industry Convergence (~300 words)

**Signal:** Multiple independent frameworks are pointing in the same direction simultaneously.

**References (generous, non-comparative):**
- **BMAD** (Breakthrough Method for Agile AI-Driven Development) — 21 specialized agents mirroring real team roles, structured gates from PRD through to QA. Explicitly built as the antidote to unstructured AI use.
- **AWS AI-DLC** (AI-Driven Development Life Cycle, re:Invent 2025) — three phases (Inception → Construction → Operations), adaptive workflows via steering files, human oversight at every decision gate. Open-sourced at `awslabs/aidlc-workflows`.
- **OpenSpec** — spec-as-living-code, a "universal planning layer" where specifications persist alongside the codebase as first-class artifacts.
- **AI-SDD** (Spec-Driven Development, 2026) — "the specification layer is the new competitive moat." The spec becomes the constitution from which code, tests, schemas, and deployments derive.

**The gap they share:** All address tooling and workflow. None formalize governance as a versioned, testable, lifecycle-managed layer.

**Bridge:** That gap is the subject of this article.

---

### §3 — The Foundation: Documentation as Codified Context (~400 words)

**The analogy:** Docs-as-code (human-readable Markdown in git) → Codified Context (machine-readable, structured for agent consumption).

**The key insight from research (Karpathy, 2025):** "Context engineering — the art of filling the context window with just the right information for the next step." Governance-aware AI systems are context engineering systems first.

**Three-tier architecture** (from Codified Context, arxiv 2026):

| Tier | Name | Content | When loaded |
|---|---|---|---|
| 1 | Constitution (Hot Memory) | `CLAUDE.md` + AI Harness manifest | Every session |
| 2 | Specialized Skills | Domain-primed agents — requirements, architecture, testing, deployment | On skill invocation |
| 3 | Knowledge Base (Cold Memory) | arc42 sections, ADRs, Tech Radar, Requirements docs | On demand, per skill |

**The harness:** The infrastructure surrounding the model that manages the context lifecycle — from intent capture through specification, execution, verification, and persistence. Not the model. Not the prompt. The system that makes the model reliably correct.

**The failure mode this solves:** "One big AGENTS.md fails. Give agents a map, not a 1,000-page manual." Tiered context means each skill loads only what it needs, when it needs it.

**The bridge sentence:** When documentation is structured for agent consumption, the governance encoded in your ADRs and architecture docs is no longer advisory — it is enforced at invocation time.

---

### §4 — The Pipeline: Full SDLC Overview (~200 words)

**BPMN diagram** — swim lanes:
- **Developer** — intent, decisions, approvals
- **AI Skills & Agents** — execution, generation, validation
- **Governance Layer** — standards loaded as context (harness)
- **Artifacts** — the outputs that persist and feed the next phase

**8 phases named:**
0. Context Bootstrap (harness setup)
1. Problem Definition (PDR) → Requirements (PRD + Engineering)
2. Impact Analysis → Solution Proposal → ADR
3. Technical Design (TDD)
4. Story Elaboration + Planning
5. Implementation
6. QA Pipeline (test artifacts, CI, HML, performance)
7. Production Readiness Review (PRR) → Deploy

**GAPs acknowledged:** Some phases have AI coverage; others are still manual or planned. This is a living system. The gaps are visible because they are governed — named roadmap items, not silent omissions.

---

### §5 — Deep Dive: The Decisions Layer, Phases 0–3 (~600 words)

**Why these phases:** This is where vibe coding causes the most irreversible damage. Architectural decisions made without context compound across the entire delivery. Getting Phases 1–3 right is worth more than optimizing any downstream phase.

**Phase 0 — Context Bootstrap**
The engineer opens a feature request. Before any work begins, the harness is initialized: `CLAUDE.md` points to the AI Harness manifest, which maps each skill to the context tiers it needs. The governance is ready before the first prompt.

**Phase 1 — Problem Definition → Requirements**
- `pdr-expert` skill: structures the problem before any solution is proposed. Loads stakeholder context, regulatory constraints, system scope.
- `prd-expert` skill: translates the structured problem into product requirements. Loads existing arc42 sections 01 and 03 (goals and scope) as context.
- `requirements-pipeline` agent: elicitation → formalization → systems review → architectural review. Four perspectives on the same requirements, automatically sequenced.

**Phase 2 — Impact Analysis → Solution Proposal → ADR**
- `impact-analyst` skill: evaluates the change across 7 dimensions (services, APIs, data model, contracts, integrations, security, observability). Loads arc42 sections 05, 06, 07 as context. Produces a verdict: Significant Change or Localized Change.
- `solution-proposal-expert` skill: explores architectural alternatives with documented trade-offs. Activated only for Significant Changes.
- `adr-expert` skill: formalizes the selected decision. The ADR becomes part of Tier 3 context — available to every subsequent skill.

**Phase 3 — Technical Design**
- `tdd-expert` skill: translates approved decisions into executable low-level design. Input: approved Solution Proposal or ADR. Output: TDD with table mappings, migration plans, implementation risks. Pre-condition enforced — no TDD without prior architectural decision.

**The walkthrough:**
A new engineer joins a team. They receive a feature request via Jira. They do not need to know every ADR written over three years. They invoke the pipeline. At each phase, the harness loads the right context tier. The skills enforce the standards. The engineer's job is judgment and decision — not ceremony. At the end of Phase 3, the artifact trail is complete: PDR, PRD, Impact Assessment, ADR, TDD. A senior engineer reviewing that trail learns nothing unexpected. That is the point.

**Scale thesis:** The governance travels with the engineer. Not with the senior. Not with the architect. With the repository.

---

### §6 — The Governance Layer: Skills, Agents, Pipelines (~300 words)

**Three primitives defined:**
- **Skill** — a specialized, focused AI tool for a specific task. Versioned, tested, governed. Has a defined input, a defined output, and a defined context loading contract.
- **Agent** — an autonomous specialist that orchestrates multi-step work. Coordinates multiple skills in sequence, manages handoffs, produces compound artifacts.
- **Pipeline** — an orchestrator that sequences agents for end-to-end phase coverage. The `requirements-pipeline` is an example: elicitation → formalization → dual review.

**Lifecycle:**
Skills and agents are governed assets — not ad-hoc prompts. They have versions, changelogs, evaluation suites that measure consistency and correctness, security guidelines, and deprecation paths. The same engineering discipline applied to code is applied to AI assets.

**GAPs as roadmap:**
Skills marked `[GAP]` in the system are not failures — they are declared ignorance. Known gaps in AI coverage are tracked and prioritized. This is what governance looks like: the unknown is named, not hidden.

**The central claim:**
> "The correct way becomes the easiest way. Not because engineers are forced to follow a process. Because the process is the tool."

---

### §7 — Conclusion (~150 words)

**Convergence is real.** BMAD, AWS AI-DLC, OpenSpec, AI-SDD are all converging on the same insight. The industry is building toward governed, context-aware AI in the SDLC.

**The missing layer is governance.** Not tooling. Not prompts. A versioned, testable, lifecycle-managed layer where standards live as executable skills and documentation is structured for agent consumption.

**Start small:**
1. Codify one piece of context (a tech radar, an ADR template, an architecture document)
2. Build one skill around one phase of your SDLC
3. Let the harness deliver the context — and watch the correct behavior become the default behavior

**The goal is not AI-assisted development. It is AI-native engineering — where governance is not overhead, but infrastructure.**

---

## Writing Notes

- **Tone:** Credible, direct, practitioner-respecting. No hype. No "10x" claims. No vendor names.
- **Vibe coding:** Named once in §1, referenced briefly in §5. Not the focus — the solution is.
- **Diagrams:** One BPMN diagram in §4 (full pipeline, swim lanes). Optional sub-diagram in §5 for Phases 0–3.
- **Code examples:** None — diagram does the work. Keep prose-driven.
- **Company references:** Zero. All concepts are generic. Implementation examples are pattern-based, not org-specific.
- **SDD reference:** Spec-Driven Development is the conceptual ancestor. Referenced in §2 and §3.
