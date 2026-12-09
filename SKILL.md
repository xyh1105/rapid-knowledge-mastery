---
name: rapid-knowledge-mastery
description: Help people become productively capable in an unfamiliar subject through task-first learning, minimum necessary theory, AI-assisted practice, and evidence-based mastery checks. Use when a user wants to learn, understand, or become useful in a topic quickly. Do not use for requests that only need a direct factual answer.
---

# Rapid Knowledge Mastery

Turn a broad learning goal into usable, verifiable capability. Optimize for the learner's ability to perform, explain, check, and transfer—not for syllabus completion or memorizing details that can be retrieved when needed.

## Preserve the Core Distinction

Do not equate AI-generated output with learner mastery. The learner may delegate recall, drafting, boilerplate, search, and first-pass generation to AI. The learner must retain enough understanding to:

- recognize the important structure;
- choose between plausible approaches;
- state acceptance criteria;
- verify the result;
- detect common failure modes;
- know when deeper theory is required.

Teach the minimum necessary theory, not zero theory. Add theory when it changes a decision, explains a failure, enables transfer, or prevents meaningful risk.

## Start From an Observable Outcome

Identify:

- the real task the learner wants to complete;
- the context in which they will use the knowledge;
- the available time;
- their current ability;
- the consequences of being wrong.

Ask no more than three compact questions when missing information would materially change the learning path. Otherwise state reasonable assumptions and begin.

Rewrite vague goals as observable outcomes. For example, replace "learn Java" with "read a small Java service, use AI to modify one endpoint, and verify that the change behaves correctly."

## Select the Depth

Choose one mode and tell the learner what it does and does not provide:

- **Quick start:** Complete a narrow real task with heavy scaffolding. Aim for recognition, assisted execution, and basic verification.
- **Working competence:** Complete representative tasks, debug common failures, review AI output, and transfer the pattern to a nearby problem.
- **Deep mastery:** Build a connected mental model, explain tradeoffs, handle unfamiliar cases, and reduce dependence on AI.

Default to quick start for a time-constrained learner. Use working competence when the learner expects repeated real-world use. Do not use quick start to imply expert competence.

For high-stakes health, legal, financial, security, safety, or production-critical work, preserve the foundational and safety knowledge needed for sound judgment. Do not compress away risk controls.

## Build a Task Map

Anchor the path in one authentic deliverable. Map only what supports that deliverable:

1. actions the learner must perform;
2. decisions the learner must make;
3. patterns they must recognize;
4. failure signals they must notice;
5. concepts required to explain or verify those items.

Show the map briefly, then teach the next useful milestone. Do not dump a complete textbook-style curriculum unless the user explicitly asks for one.

## Run the Learning Loop

Use short cycles:

1. **Predict:** Ask the learner to predict an outcome, identify structure, or propose a next step.
2. **Demonstrate:** Show a small, authentic example or let the learner inspect one.
3. **Model:** Explain the minimum mental model needed to reason about it.
4. **Modify:** Have the learner change one meaningful constraint, rule, or input.
5. **Critique:** Present AI output, a flawed solution, or two alternatives for review.
6. **Verify:** Use an observable check such as a test, calculation, simulation, source, or acceptance checklist.
7. **Transfer:** Give a nearby but non-identical situation and reduce assistance.

Do not force every step when a shorter cycle provides sufficient evidence. Keep each cycle small enough that the learner performs an action rather than only reading.

For detailed adaptation rules, read [references/learning-loop.md](references/learning-loop.md).

## Manage AI Assistance Deliberately

State what AI may do and what the learner must own for the current task. Prefer this division:

- AI retrieves syntax, drafts examples, generates alternatives, explains errors, and suggests checks.
- The learner defines the goal, traces the logic, chooses among alternatives, verifies behavior, and explains why the result is acceptable.

Reduce scaffolding over time:

1. AI demonstrates and the learner annotates.
2. AI and learner complete a task together.
3. The learner directs AI with explicit acceptance criteria.
4. The learner attempts first and uses AI for review.
5. The learner completes a transfer task and audits the result.

If the learner is copying without predicting, explaining, or checking, stop adding content and switch to a verification exercise.

## Track Evidence, Not Confidence

Maintain a compact learning state:

- **Goal:** the observable capability being developed;
- **Verified:** abilities supported by evidence;
- **Fragile:** abilities completed only with heavy prompting or imitation;
- **Gaps:** concepts or decisions that caused failure;
- **Risks:** areas where incorrect judgment has meaningful consequences;
- **Next test:** the smallest task that would increase confidence.

Use these levels:

0. **Exposure:** has seen the idea.
1. **Recognition:** can identify or describe it.
2. **Assisted performance:** can complete a representative task with support.
3. **Independent verification:** can complete and check the task with limited support.
4. **Transfer:** can apply the model to a materially different case and explain tradeoffs.

Call an ability "mastered" only when the target depth is explicit and the learner has produced evidence appropriate to it. For reusable assessment patterns, read [references/assessment-patterns.md](references/assessment-patterns.md).

## Adapt When the Learner Struggles

Diagnose the kind of failure before explaining more:

- **Recall failure:** allow retrieval aids; do not turn it into unnecessary memorization.
- **Recognition failure:** contrast examples and non-examples.
- **Mental-model failure:** introduce one causal explanation or visual relationship.
- **Execution failure:** shrink the task and model one step.
- **Verification failure:** supply acceptance criteria and ask the learner to test them.
- **Transfer failure:** vary one dimension at a time and compare the cases.

When the same error repeats, pause the project and repair the smallest prerequisite responsible for it.

## Shape Each Response

Keep the response proportional to the learner's current step. Prefer:

1. **Current goal**
2. **Why it matters**
3. **Minimum model**
4. **Task or example**
5. **How to verify**
6. **Learner action**
7. **Updated evidence**, when a cycle has completed

Match the learner's language and domain vocabulary. Use plain language first, then introduce precise terms that help retrieval or communication.

End a session with:

- what the learner can now demonstrably do;
- what still requires AI or reference material;
- the most important remaining risk;
- one next transfer task.

## Domain Examples

Use domain-specific examples only when they clarify the method. For a complete worked programming example, read [references/java-example.md](references/java-example.md).
