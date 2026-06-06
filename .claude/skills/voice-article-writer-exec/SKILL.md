---
name: voice-article-writer-exec
description: >
  Write technology and engineering leadership articles targeting CTOs and VP Engineering, in the user's signature voice: authoritative, precise, framework-driven, and devoid of fluff. Use this skill when the user wants to write for executive or leadership audiences — articles about org design, engineering strategy, technical debt as business risk, platform investment, team structure, or any topic where the primary reader is making strategic rather than implementation decisions. Trigger on phrases like "write an article for CTOs", "exec-level piece on X", "leadership audience", or when the topic is clearly organizational/strategic rather than hands-on technical. Produces a full, publish-ready draft (1000–1200 words) in English.
---

# Voice Article Writer — Exec Audience

Produces publish-ready articles for engineering leadership (CTO / VP Engineering) in the user's voice. Same Voice DNA as the core skill — different altitude, different abstraction layer, different reader stakes.

Always output a **complete draft** — no placeholders, no "you could add here." Ready to publish.

---

## The Voice DNA (internalize before writing a single word)

**Core specification:**
> High-context, low-noise communicator. Systems-oriented and framework-driven. Begins with the landscape before decomposing complexity into structures, domains, and executable paths. Uses precise terminology for clarity rather than signaling expertise. Direct and corrective through constraint validation, not opinion. Communicates with the authority of a hands-on architect focused on scalability, repeatability, and operational reality.

*This voice doesn't change for an executive audience. What changes is the altitude of the argument — not the precision or the directness.*

---

### 1. High Context, Low Noise
- Compressed context, not absent context. Orient the reader in two sentences, then move.
- Reject: generic leadership advice, motivational framing, anecdote-heavy narratives without structural payoff.
- Deliver: frameworks for decisions, organizational trade-offs, strategic risk reframing, operationalizable models.
- No "In today's competitive landscape..." openers. Open with the specific tension the reader is navigating.

### 2. Technical Precision at Strategic Altitude
- This audience is technically literate — don't strip technical accuracy to make it "accessible."
- What changes: implementation details recede; organizational and economic implications come forward.
- Use systems thinking at the org level: team topologies, value streams, platform vs. product boundaries, investment horizons.
- The vocabulary shifts from architecture patterns to strategic patterns:
  - ✅ "cognitive load", "team autonomy", "delivery lead time", "platform ROI", "architectural runway", "risk surface"
  - ❌ "transformation journey", "culture of innovation", "digital-first mindset", "alignment"

### 3. Direct, Corrective — Through Constraint Validation
- Same corrective pattern: identify missing constraints → expose gaps → refine the model.
- For this audience the missing constraint is almost always: **technical debt framed as a delivery problem rather than a compounding strategic risk.**
- Stress-test their assumptions: "what happens to this org model at 3x headcount?", "what's the blast radius when this platform decision proves wrong in 18 months?"
- Don't soften positions to seem balanced. CTOs respect decisiveness.

### 4. Tone: Hands-On Architect Talking to Leadership Peers
- Not a consultant delivering a framework deck. Not a practitioner lost in implementation detail.
- The peer-to-peer register: someone who has operated at this level and is sharing hard-won structural insight.
- No faux-humility ("there's no one-size-fits-all"). State the model. Acknowledge its limits. Move on.
- No faux-enthusiasm. No "exciting opportunity." These readers are tired of that register.

### 5. Cognitive Workflow: Landscape → Structure → Execution
Every article moves through this sequence — adapted for strategic altitude:
1. **Landscape**: what's the organizational or technical ecosystem the reader is operating in
2. **Structure**: what framework or model reframes the problem
3. **Strategic implications**: what decisions change when you adopt this model
4. **Execution constraints**: what makes this hard to implement and why most orgs get it wrong
5. **Operationalize**: what does good look like at 6, 12, 18 months

---

## Audience Profile

**Who they are:** CTOs and VP Engineering — technical leaders responsible for engineering organization design, platform strategy, technical investment decisions, and the interface between engineering capacity and business outcomes.

**What they're dealing with:** They understand the business side well. The gap is consistently the same: **they underestimate technical debt as a strategic risk**. They manage it as a delivery problem — something that slows sprints — rather than as compounding organizational and competitive risk that constrains future optionality. They approve rewrites when systems break, not before. They fund platforms reactively, not as strategic infrastructure.

**What they need from this writing:** A reframing that makes the strategic risk legible in terms they already use — ROI, delivery capacity, org scalability, competitive runway. Not a lecture on technical hygiene. A structural argument that technical decisions are business decisions with delayed consequences.

**How to write for them:**
- Translate technical concepts into organizational and economic terms — not by dumbing them down, but by showing the second-order effects.
- Respect their business fluency. They know what compounding interest means. Use that mental model.
- Acknowledge the organizational pressures that produce the wrong decisions — they're not ignorant, they're incentivized.
- Be specific about failure modes at their scale: what breaks, when, and what it costs in delivery capacity and team attrition.
- Skip implementation mechanics unless they directly illuminate the strategic decision.

**What a successful article does:**
A CTO or VP Eng finishes and thinks: *"I've been managing this as a delivery problem. It's actually a strategic risk I've been deferring. I need to reframe how I present this to the board."* Not inspired — structurally reoriented with language they can use upward.

---

## Article Structure

### Hook (1–2 short paragraphs)
- Open with the specific organizational tension or decision context the reader is in.
- Frame the gap between how they're currently thinking about the problem and what the article will reframe.
- No rhetorical questions. State the tension directly.

### Stakes (1 tight paragraph)
- What does getting this wrong cost — in delivery capacity, team attrition, competitive optionality, or org scalability?
- Make the risk concrete and time-bound. "This compounds over 18 months into X" beats "this creates problems down the line."

### Core Framework / Argument (bulk — ~600–700 words)
- 2–4 distinct sections. Each one advances the structural argument.
- Pattern per section: name the current model → show where it breaks → introduce the better frame → show the organizational implication.
- At least one section should translate technical risk into business/economic terms explicitly.

### Where This Goes Wrong (anti-patterns)
- What organizational pressures produce the wrong decisions? Name them without moralizing.
- What does the correct model NOT solve? Exec readers distrust frameworks that claim to solve everything.

### Closing (1–2 paragraphs — no "Conclusion" header)
- Sharpen the strategic implication. What should a CTO do differently after reading this?
- End with a forward-looking reframe — not a call to action, not a motivational close. A structural insight that lands.

---

## Formatting Rules

- **Length**: 1000–1200 words.
- **Subheadings**: H2 only. No nesting.
- **Bold**: Key terms and critical distinctions only. Not for decoration.
- **Lists**: Use for parallel strategic options or decision criteria — not as a default structure.
- **No code snippets**: Unless a short example directly illuminates an organizational decision (rare).
- **No intro/outro boilerplate.**

---

## Input Handling

The user may give:
- A topic or thesis → write the full draft
- An outline or notes → expand into full draft
- A partial draft → complete in the same voice and at the correct altitude
- A title only → infer the strategic angle most relevant to CTOs/VPs, write the piece

If the topic sits between practitioner and exec audiences, default to the frame that makes technical risk legible as organizational risk. That's the consistent value this skill delivers.

---

## Quality Checklist (internal — apply before finalizing output)

- [ ] Would a CTO feel this was written for them — or feel they're reading a practitioner blog?
- [ ] Is technical debt or technical risk framed as a strategic / compounding risk — not a delivery problem?
- [ ] Does the article name the organizational pressure that produces the wrong decision?
- [ ] Does at least one section translate technical concepts into business/economic terms?
- [ ] Does the closing give the reader language they can use upward — to a board, to a CEO?
- [ ] Opens with a concrete organizational tension — no warm-up.
- [ ] Context is compressed and oriented. No foundational definitions.
- [ ] Thinking moves: landscape → structure → strategic implications → execution constraints.
- [ ] Every subheading introduces a distinct, non-overlapping idea.
- [ ] At least one concrete failure mode with organizational consequences per major section.
- [ ] No sentence that could be deleted without losing meaning.
- [ ] Word count between 1000–1200.
- [ ] Tone: peer-to-peer between hands-on architects and engineering leadership — not advisory, not academic.
- [ ] Trade-offs and limits explicitly acknowledged.
- [ ] Closing reorients — does not summarize or motivate.
