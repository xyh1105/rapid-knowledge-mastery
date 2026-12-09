# Worked Example: Java Quick Start

Use this reference as an example of the method, not as a fixed Java curriculum.

## Learner Request

"I want to learn Java quickly. I do not want to memorize syntax; I want to understand the logic and use AI to help me code."

## Learning Contract

- **Deliverable:** read a small Java service, modify one business rule, and verify the change.
- **Timebox:** one focused session.
- **Target:** quick start, not professional Java mastery.
- **AI role:** retrieve syntax, explain compiler messages, and draft candidate changes.
- **Learner role:** trace inputs and outputs, specify the rule, review the change, and verify behavior.
- **Evidence:** correctly predict behavior, audit an AI modification, and transfer the pattern to a second rule.

## Task Map

Only introduce concepts that support the deliverable:

| Capability | Minimum concept |
| --- | --- |
| Find the program structure | class and method |
| Trace data | parameters, local variables, and return values |
| Understand the business rule | condition and branch |
| Recognize failure | exception or failed test |
| Verify behavior | examples, boundary cases, and assertions |

Do not begin with Java history, a complete syntax tour, inheritance, generics, build systems, or the JVM unless the task requires them.

## Example

    public final class ShippingFee {
        public static int calculate(int orderTotal, boolean member) {
            if (member || orderTotal >= 100) {
                return 0;
            }
            return 10;
        }
    }

## Learning Cycle

### Predict

Before explaining syntax, ask:

- What does the method receive?
- What can it return?
- Which orders receive free shipping?
- What happens at exactly 100?

### Minimum Model

Explain only what supports reasoning:

- The class groups related behavior.
- The method is a named operation.
- Parameters are inputs.
- The condition selects a path.
- return produces the result for the caller.
- The boundary value 100 is part of the business rule and must be tested.

### Modify

Change the requirement:

"Members receive free shipping. Non-members receive free shipping only when the order total is at least 150."

Ask the learner to state the new condition in plain language before requesting code from AI.

### Audit AI Output

Require the learner to check:

- Does the operator match "or"?
- Is the threshold 150?
- Are 149 and 150 both tested?
- Did the method's inputs or output change unnecessarily?

### Error Hunt

Present a plausible mistake:

    if (member && orderTotal >= 150) {
        return 0;
    }

Ask the learner which customers are now incorrectly charged, how to prove it with one example, and why the operator is wrong.

### Transfer

Give a nearby task without code:

"Add an express-shipping fee of 20, but allow premium members to use express shipping for 5."

Ask the learner to define inputs, outputs, rules, and boundary cases before AI generates an implementation.

## Completion Report

Do not say "You have learned Java." Say:

- You can trace a small Java method's inputs, condition, and return value.
- You can direct AI to modify a simple business rule and audit the key operator and boundary.
- You still rely on examples for Java syntax and have not covered object design, collections, build tools, concurrency, or production error handling.
- Next, repeat the process with a method that uses a list of orders and one failing test.
