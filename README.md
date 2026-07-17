# Low-Level Design Interview Prep

A growing collection of practical Low-Level Design (LLD) interview walkthroughs. Each guide follows a repeatable process: clarify requirements, identify classes and relationships, choose patterns intentionally, sketch the implementation, and discuss extensions.

## How to Use This Repository

For each problem:

1. Read only the prompt and clarify the requirements yourself.
2. Identify the main entities, responsibilities, and relationships.
3. Draw a UML class diagram before looking at the proposed design.
4. Compare design-pattern choices and their tradeoffs.
5. Implement a small working version.
6. Practice adapting the design to the extension questions.

## Problem Index

| # | Problem | Key Topics | Guide |
|---:|---|---|---|
| 1 | Parking Lot | Requirements, UML, SOLID, Strategy, Factory, Observer, State | [Read the walkthrough](problems/parking-lot.md) |

## Reusable LLD Interview Framework

Use this six-step structure for almost any LLD prompt:

1. **Clarify requirements** — functional scope, constraints, and non-functional expectations.
2. **Extract nouns** — identify candidate classes, enums, and value objects.
3. **Extract verbs and relationships** — assign responsibilities and draw the UML model.
4. **Choose patterns intentionally** — use patterns only where they solve a concrete variation or coupling problem.
5. **Write skeleton code** — start with interfaces and core flows, then add implementations.
6. **Discuss extensibility** — explain how the design handles likely follow-up requirements.

## Repository Structure

```text
lld-interview-prep/
├── README.md
└── problems/
    └── parking-lot.md
```

New LLD walkthroughs will be added to `problems/` and linked from the problem index above.

## Suggested Practice Queue

- Elevator system
- Vending machine
- Tic-Tac-Toe and Chess
- Library management system
- Splitwise / expense sharing
- Movie ticket booking
- Rate limiter

---

The goal is not to memorize one perfect class diagram. The goal is to build a repeatable design process and explain your tradeoffs clearly in an interview.
