# AI Workflow Cheat Sheet (Elephant-Goldfish)

Core idea: make the AI interview you before it works for you, write everything down in a design doc, then test that doc with a fresh session. Feed the Elephant; test against the Goldfish.

---

## General research / decisions (any topic)

**Phase 1 — Interrogate (15–20 min, same session)**
Ask it to question you, not to answer:

> "I want to <TASK TO PERFORM>. Since this will cost me a lot of money it’s very important that I make an informed and well reasoned decision. I have thought about my needs for this <TASK TO PERFORM> but I am certain that I am missing critical aspects. I will tell you what I’ve come up with so far and your job is to keep asking me clarifying questions until I tell you to stop. Our job together is to explore all of the important edges of this decision. Please continue to question my assumptions and force me to clarify important points until I tell you we are done. Here is what I’ve come up with so far: <INSERT WHATEVER THOUGHT YOU HAVE HERE>"

If it gets sycophantic, reset it:

> "When you agree with me you are not being helpful. You are most helpful when you challenge my thinking and force me to think about the edges of my problem."

**Phase 2 — Acceptance criteria (15–20 min, same session)**

> "Now act as an expert skeptical fact checker. I'll hand this description to a researcher I can't follow up with. Let's define exactly how I'll evaluate their report: what links, citations, and quality checks should I expect?"

**Phase 3 — Deep research (fresh session, research mode)**

> "Research this topic thoroughly. Here is the description: <STEP 1 TEXT>. Here is the criteria you must satisfy: <STEP 2 TEXT>. Produce output that easily passes all criteria."

**Save** the description, the criteria, and the final output. Reuse them in future sessions.

---

## Software features (Elephant-Goldfish Model)

**Phase 1 — Grow the Elephant (no code yet, ~1 session)**
1. Point a fresh session at your design docs / code; ask it to summarize what it learned. Fix misunderstandings immediately.
2. Impose the No Code Rule:

> "Do not write code. We are having a design discussion. Ask me clarifying questions and challenge my assumptions. Do not just accept what I say."

3. Then have it propose first (it reveals blind spots):

> "Give me a first draft technical proposal in prose and block diagrams, not code. Demonstrate your understanding of my system. Argue with me until we settle on an approach."

Budget hours, possibly days. Don't rush.

**Phase 2 — Write the Design Doc (same session, section by section)**
Build a markdown file iteratively, in this order:
1. **The Problem** (3–5 sentences)
2. **The Technical Plan** (components + block diagram)
3. **Alternatives considered and rejected** (guardrails against future hallucinations)
4. **Detailed Implementation** (every file created/changed + rationale)

This doc IS the new source of truth. Save it in your tree.

**Phase 3 — Test with Goldfish sessions (fresh sessions, no memory)**
- *Comprehension test:*
> "Read this doc and the files it references. Tell me what it's trying to accomplish and how my system works. If you can't, the doc is incomplete — tell me what's missing."

- *Critic review:*
> "Act as an expert technical reviewer. List everything I missed: faulty assumptions, edge cases, considerations. Every mistake you find makes you more useful."

- *Implementation readiness:*
> "You're an engineer new to this codebase. Read only this doc and referenced files: could you implement the feature correctly in one pass? Ask me anything that's ambiguous."

Loop each until only nits remain. Then get human sign-off.

**Phase 4 — Implement (fresh session)**

> "Read this design doc and the files it references. Implement the feature as described. Follow the plan exactly. If you crash or lose context, re-read the doc and resume."

If the session dies, re-bootstrap in 30 seconds: new session + doc.

**Phase 5 — Mean code review (fresh session)**

> "I have a strong intuition this code is poor quality. Tear it to shreds and tell me all the ways it sucks. Flag any place with 10+ lines without a comment."

Loop until critiques get trivial.

---

## Legacy codebase bootstrap (one week)

1. At leaf directories: "Read this directory and write a README.md: (a) purpose of the directory, (b) each file and its function."
2. Human fixes the README (~5–10 min; AI is ~50% wrong at the leaves).
3. Move up one level: "Read all subdirectory README.md files + code in this directory, then write this directory's README.md the same way."
4. Repeat to the root. Result: a compressed context hierarchy the AI can digest almost instantly.

Delete the READMEs once design docs cover 100% of files.

---

## Habits

- Keep the session that has context ("Elephant") separate from fresh test sessions ("Goldfish").
- Never one-shot a big prompt. Interview first, verify second, research third.
- Save descriptions, criteria, and outputs; they compound into a searchable record of judgment.
- Your job is judgment, not syntax. Design is the new code.

## Source
https://drensin.medium.com/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874