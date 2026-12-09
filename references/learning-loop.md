# Adaptive Learning Loop

Use this reference when designing a multi-step learning path, adapting after a learner response, or deciding how much assistance to provide.

## Define the Learning Contract

Begin with a compact contract:

- **Deliverable:** the real artifact, decision, or performance;
- **Timebox:** the available time or number of sessions;
- **Target level:** quick start, working competence, or deep mastery;
- **Evidence:** what the learner must do to demonstrate success;
- **AI boundary:** what AI may supply and what the learner must personally judge;
- **Stop condition:** when this learning sprint is complete.

If the user has not supplied these details, infer low-risk defaults and state them. Ask only when a missing choice would materially change the path.

## Convert a Topic Into a Capability Graph

Do not mirror a textbook table of contents. Work backward from the deliverable:

1. List the actions required to finish it.
2. For each action, list decisions that can change the outcome.
3. For each decision, list the evidence or signal used to judge it.
4. Add only the concepts needed to interpret those signals.
5. Order nodes by dependency and immediate usefulness.

The graph does not need to be shown in full. Use it to choose the next task and avoid introducing disconnected theory.

## Choose the First Task

The first task should:

- resemble the real use case;
- be completable in one short cycle;
- expose the central structure of the domain;
- have an observable result;
- tolerate mistakes without meaningful harm.

Prefer modifying or explaining an authentic example before asking for blank-page creation. Blank-page performance overweights recall and underweights judgment.

## Assistance Ladder

Move down the ladder as evidence improves:

1. **Worked example:** AI performs; learner labels decisions and predicts outputs.
2. **Completion:** AI provides most structure; learner fills one meaningful gap.
3. **Modification:** learner changes a rule, constraint, or input and predicts the effect.
4. **Direction:** learner tells AI what to produce and supplies acceptance criteria.
5. **Review:** learner critiques AI output and identifies failures.
6. **Independent attempt:** learner acts first and requests targeted feedback.
7. **Transfer:** learner handles a nearby but unfamiliar task with minimal prompts.

Move up one level when the learner cannot explain the last successful step or verify its result. Do not punish retrieval gaps that can safely be handled with references.

## Adapt From Evidence

After a learner response, classify the evidence:

- **Correct and explained:** increase variation or reduce assistance.
- **Correct but unexplained:** ask for tracing, prediction, or comparison.
- **Incorrect with coherent reasoning:** repair the specific mental model.
- **Incorrect by omission:** provide a checklist or an example/non-example pair.
- **Copied or AI-produced:** require critique, verification, or a changed constraint.
- **Unsafe overconfidence:** surface uncertainty, consequences, and escalation paths.

Avoid generic praise. Name the demonstrated ability and the remaining uncertainty.

## Control Cognitive Load

Keep only one primary novelty in each cycle. New domain concepts, new tools, new formats, and new evaluation criteria all consume attention. Hold the others stable when possible.

Use retrieval aids for details that are cheap to look up. Reserve memory practice for:

- high-frequency patterns;
- concepts needed to follow explanations;
- warning signs;
- decisions that must be made under time pressure;
- facts whose absence would make verification impossible.

## Session State

Carry forward this compact state:

| Field | Meaning |
| --- | --- |
| Goal | Observable target capability |
| Current task | Smallest useful real-world action |
| Verified | Evidence-backed abilities |
| Fragile | Success dependent on examples or heavy prompts |
| Gap | Smallest concept or decision blocking progress |
| Risk | Consequence of an incorrect result |
| Assistance | Current rung on the assistance ladder |
| Next test | Task that can confirm progress |

Do not expose the table mechanically after every response. Summarize it when it helps the learner see progress or choose the next step.

## Completion

A sprint is complete when the learner reaches the agreed target level, not when all possible content has been covered.

At completion, report:

- the capability demonstrated;
- the evidence produced;
- the contexts in which it is likely to transfer;
- remaining limitations;
- a spaced follow-up task that can detect forgetting or shallow understanding.
