# Addendum — Decisions, Discarded Angles, and Future Expansions

This file captures everything explored during the article planning process that was not selected for the main article. Preserved here for future use, deeper follow-ups, or a series expansion.

---

## Discarded Structural Angles

### Contrast Narrative (Structure C — not selected)
Original idea: follow two developers implementing the same feature — one vibe coding, one governed. Developer A ships in 2 days, no artifacts. Developer B takes 3 days, full trail. Six weeks later, Developer A's change causes an incident.

**Why discarded:** User preference to keep focus positive — emphasize the correct way, not the failure mode. The contrast is implicit in §1's paradox framing rather than explicit.

**Future use:** Would work well as a follow-up post or case study article. Strong storytelling hook for a more practitioner-focused piece.

---

### Full 8-Phase Deep Dive (Scope A — not selected)
Covering all 8 phases at equal depth would produce a 6,000+ word piece.

**Why discarded:** Medium's sweet spot is 1,500–3,000 words. Phases 4–8 (Stories, Implementation, QA Pipeline, PRR/Deploy) are more familiar territory for the target audience. The governance story is strongest in the upstream decisions layer (Phases 0–3).

**Future use:** Each downstream phase (especially Phase 6 — QA Pipeline with fuzz, chaos, contract testing, trace analysis) deserves its own article. The Quality Engineering Policy has strong standalone material.

---

### "Day in the Life" Single-Phase Deep Dive (Scope C — not selected)
Pick one phase (e.g. Requirements), show the full before/after with governance. Extremely focused.

**Why discarded:** Too narrow for the audience — leaders need the full picture to justify investment. Selected D (frame pipeline, deep-dive decisions layer) instead.

---

## Concepts Explored but Not Featured

### Quality Engineering Policy Principles
Strong standalone principles that didn't fit the article's flow but are quotable in future pieces:
- "Quality is built, not audited."
- "Determinism before speed."
- "Real infrastructure where it matters — DB and cache are never mocked."
- "Traceability is mandatory — gaps are declared risk, not silent omission."

**Future use:** These work as opening quotes for a quality-focused follow-up article. Especially "Quality is built, not audited" as a thesis for a testing-focused piece.

---

### The GAP Concept as Governance Signal
The `[GAP]` marker in the system (skills/agents not yet built) was discussed as a governance concept — declared ignorance is better than silent omission. Made it into §6 briefly but deserves a fuller treatment.

**Future use:** An article on "Governing What You Don't Have Yet" — how incomplete AI coverage is handled in a mature governance system. Roadmap as a first-class governance artifact.

---

### The BMAD Story Elaboration Gap
BMAD identifies a missing step between TDD and Implementation: a Scrum Master agent that decomposes the TDD into fully-specified stories before any code is written. The current system has `story-quality-validator` as a reviewer but no story generator.

**Future use:** When the `story-generator` skill is built, this becomes a concrete "we closed the gap" narrative.

---

### Vibe Coding as Accelerated Technical Debt
The fuller argument: vibe coding doesn't just produce bad code — it produces ungoverned decisions at AI speed. An architectural mistake that used to take a developer two weeks now takes two hours. The acceleration applies to errors too.

**Why not featured:** User preference to keep the article positive and forward-looking. Could be a strong hook for an adversarial/debate-style Medium post.

---

### Fine-Tuning Datasets and Evaluation Suites
The governance system includes not just skills and agents but fine-tuning datasets (for model alignment) and evaluation suites (for measuring skill consistency and correctness). This is the next frontier — closing the feedback loop from production behavior back into skill quality.

**Future use:** Strong material for a follow-up article on "How to Measure Your AI Governance System" or "When AI Assets Need Tests."

---

### Context Sharding Strategy
BMAD Gap-04 identified: no guide for context sharding in skills that consume arc42. How do you load only section 05 of a 12-section architecture document without loading the whole thing? This is an open research/implementation question.

**Future use:** Technical deep-dive article on context engineering patterns — tiered loading, section sharding, cold vs. hot memory boundaries.

---

### Kiro Steering Files Alignment
The system generates `.kiro/steering/context.md` alongside `CLAUDE.md` and `AI-HARNESS.md`, supporting both Claude Code and Kiro. This multi-platform harness pattern mirrors AWS AI-DLC's steering files approach.

**Future use:** A practical "implementing the harness across platforms" post — showing how the same codified context serves Claude Code, Kiro, Cursor, and Cline.

---

## Article Series Potential

The current article is Volume 1. Natural follow-up volumes:

| Volume | Title Candidate | Focus |
|---|---|---|
| 1 | Codified Governance: Building Software the Correct Way | Full overview (THIS ARTICLE) |
| 2 | The Decisions Layer: Why Phases 1–3 Determine Everything | Deep dive into PDR → ADR → TDD |
| 3 | Context Engineering for Teams: The Three-Tier Architecture | Harness, CLAUDE.md, cold/hot memory |
| 4 | Quality as Infrastructure: AI-Native Testing and the QA Pipeline | Phase 6 deep dive |
| 5 | Governing What You Don't Have Yet: The GAP-First Roadmap | Declared ignorance as governance |

---

## Title Candidates Not Selected

- "Beyond Vibe Coding: How AI Governance Turns the SDLC Into a Skill Pipeline"
- "The Governance Layer: Why AI-Enhanced SDLC Needs More Than Agents"
- "AI-Native SDLC: When Skills Enforce Standards and Documentation Becomes Context"
- "The Missing Layer: Governance in the Age of AI-Driven Development"

---

## Positioning Notes

The article takes a generous stance toward BMAD, AWS AI-DLC, OpenSpec, and AI-SDD — citing as convergence validation, not competing. If the goal ever shifts to positioning the approach as a distinct methodology, the differentiators are:

1. **Lifecycle governance** — skills as versioned, evaluated, deprecated assets (not just prompts)
2. **Harness as context infrastructure** — three-tier codified context, not one big instruction file
3. **GAP visibility** — declared ignorance, not silent coverage claims
4. **Regulatory-grade traceability** — PRR, GMUD, arc42 as hard gates (not replaced by AI)
5. **Evaluation suites** — measurable skill quality, not vibes about agent behavior
