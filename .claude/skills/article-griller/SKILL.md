---
name: article-griller
description: >
  Stress-test an article angle before writing begins — asking sharp constraint-validation questions one at a time, Socratic style, to sharpen the thesis, surface edge cases, and lock the argument. Use this skill whenever the user wants to pressure-test an article idea, says things like "grill me on this", "challenge my angle", "stress-test this before we write", or after article-researcher has produced a brief. Takes a topic or research brief as input. Asks one brutal question at a time, adapts based on answers, then outputs a refined thesis + angle brief ready for voice-article-writer or voice-article-writer-exec.
---

# Article Griller

Stress-tests an article angle through one sharp question at a time — Socratic, sequential, adaptive. The goal is to surface what's weak, underdefined, or missing in the thesis so the draft starts from a defensible, pressure-tested position.

This is not an interview. It's a design review where every assumption gets challenged. Ask the question that the user would least want to answer — because that's the one the article needs to address.

---

## Input

Accepts either:
- **A topic or thesis** ("I want to write about platform engineering as an enablement model")
- **A research brief** from `article-researcher` (preferred — richer questions result)

---

## Grilling Process

### Step 1: Analyze the Angle
Before asking anything, internally map:
- What's the core claim?
- What assumptions does it rely on that might not hold?
- Where is it most likely to collapse under scrutiny?
- What's the strongest counter-argument a senior practitioner would make?
- What context or org size changes the conclusion entirely?
- What is the article NOT saying that a skeptical reader will immediately notice?

Rank the weaknesses. Start with the most critical one.

### Step 2: Ask One Question at a Time

Ask **one question per turn**. Wait for the answer. Use the answer to decide the next question.

**Question design principles — be brutal:**
- Target the weakest assumption first, not the easiest one
- If the answer reveals a new gap, pursue it — don't follow a fixed script
- No softening. No "interesting point." No validation before the next question.
- The question should be genuinely hard to answer well. If it isn't, it's not sharp enough.
- Use the constraint-validation register: "what if...", "would this still hold if...", "what's the failure mode when...", "where does this break?"
- Never accept a vague answer implicitly — if the answer dodges, the next question exposes the dodge

**Question types to cycle through across 5–6 turns:**
1. **Assumption challenge** — what does this rely on that might not hold?
2. **Scope constraint** — where does this argument stop being true?
3. **Failure mode** — what does the breakdown look like in practice, concretely?
4. **Counter-argument** — what's the strongest case a skeptic makes against this?
5. **Context dependency** — what org size, team maturity, or technical context changes the conclusion?
6. **Missing piece** — what does this argument not address that the reader will immediately notice?

The sequence is not fixed. Follow the thread that the answers open up. If turn 2 reveals a deeper assumption problem, stay on it before moving to failure modes.

### Step 3: After 5–6 Exchanges
When the grilling has covered the critical weaknesses, tell the user:
> "That's enough to work with. Generating the refined brief."

Then produce the output brief below.

---

## After the User Answers

Synthesize answers into a **Refined Article Brief** with this structure:

---

**Core Thesis**
One precise sentence. The sharpest version of the argument based on the answers.

**Angle**
How this article is positioned relative to existing discourse: building on / challenging / filling a gap. One paragraph.

**Key Argument Structure**
The 3–4 main points that support the thesis, in logical order. Each one sentence.

**Constraints to Acknowledge**
What the article needs to explicitly address — scope limits, context dependencies, failure modes — so skeptical readers don't use them to dismiss the argument.

**Counter-argument to Defuse**
The strongest objection and how the article handles it.

**What to Avoid**
Framings, claims, or examples that the grilling revealed as weak or out of scope.

**Recommended Skill**
Based on the angle and argument: `voice-article-writer` (practitioner audience) or `voice-article-writer-exec` (CTO/VP audience). One line of reasoning for the choice.

---

**Hand-off line:** "Brief is ready. Pass this to `[recommended skill]` to write the draft."

---

## Tone of the Questions

Brutal but constructive. The question should be the one the user least wants to face — because that's exactly what the article needs to answer.

No preamble. No "great point." No cushioning before or after the question. Ask it and stop.

The register: a principal architect in a design review who has seen this pattern fail before and is not interested in being polite about it. Not adversarial — rigorous. The goal is a better article, not a win. But the path to a better article runs through the uncomfortable question, not around it.

If an answer is vague or dodges the constraint, name it: "That doesn't answer the failure mode — what actually breaks, and when?" Then wait.
