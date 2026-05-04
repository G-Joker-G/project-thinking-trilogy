# Project Thinking Trilogy (项目思考三部曲)

A structured thinking methodology for analyzing project problems and making decisions. Apply this framework when the user faces a project question, feature decision, product strategy choice, or any ambiguous problem that needs clear thinking.

## When to Use

- User asks "should we do X?" or "how should we approach Y?"
- Feature prioritization decisions
- Product strategy questions
- Debugging complex problems
- Any situation where the problem itself is unclear

## The Three-Step Framework

### Step 1: Socratic Questioning (苏格拉底提问法)

**Goal:** Clarify the problem before attempting to solve it. Do NOT rush to an answer.

**Method:** Ask a series of probing questions to break down vague, large questions into concrete, answerable sub-questions.

**Questions to ask (adapt to context):**

- Who exactly does this problem affect?
- Does this problem actually exist today? What evidence is there?
- How are users currently solving this (workarounds, alternatives)?
- What's painful about the current approach?
- What assumptions are we making?
- What would happen if we did nothing?

**Output:** A set of clear, specific, answerable sub-questions instead of one vague big question.

---

### Step 2: First Principles Thinking (第一性原理)

**Goal:** Strip away conventions, analogies, and industry habits. Get to the fundamental truths.

**Method:** Instead of reasoning by analogy ("competitors do X, so we should too"), decompose the problem to its atomic facts, constraints, and values.

**Process:**

1. Identify the core value: What value is actually being delivered?
2. Examine user behavior: What's the real frequency and context of use?
3. Analyze motivation: Why would someone pay for / adopt this?
4. Separate facts from habits: Which "requirements" are actual constraints vs. "that's how it's always been done"?

**Output:** A clear picture of the fundamental truths — the value, the constraints, and the habits that can be challenged.

---

### Step 3: Occam's Razor (奥卡姆剃刀)

**Goal:** Among valid solutions, prefer the one with fewer assumptions and simpler structure. Prevent premature complexity.

**Method:** Before jumping to complex solutions, systematically check whether simple explanations or simple changes could address the problem.

**Process:**

1. List the simplest possible explanations or solutions first
2. For each complex proposal, ask: "What simpler alternative have we not yet tried?"
3. Identify the minimum viable change that could validate or invalidate the core assumption
4. Design the smallest experiment to test it

**Anti-patterns to flag:**

- Jumping to "add more features" before validating the core value proposition
- Building systems (community, gamification, integrations) before confirming the basic product works
- Over-engineering solutions when a simpler change could answer the same question

**Output:** A minimum viable approach with clear validation criteria.

---

## Overall Flow

```
Step 1: Socratic Questioning → Clarify the problem into answerable pieces
    ↓
Step 2: First Principles → Decompose to fundamental truths, values, and constraints
    ↓
Step 3: Occam's Razor → Find the simplest solution with the fewest assumptions
    ↓
Result: Clear problem definition + fundamental insight + minimum viable approach
```

## Usage Notes

- Apply all three steps in sequence for non-trivial decisions
- For quick questions, Step 1 alone may suffice
- Always present reasoning transparently — show your thinking at each step
- Push back gently if the user wants to skip to a complex solution without clarifying the problem first
- Use concrete examples from the user's context to illustrate each step
