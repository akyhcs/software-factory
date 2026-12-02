# Pruning CODING_STANDARDS.md — Explained

This lesson focuses on an important principle of AI-assisted software engineering:

**Don't rely on AI agents to remember and follow hundreds of coding rules. Convert important rules into deterministic automated checks, and delete unnecessary rules.**

The goal is to make your coding standards smaller, more actionable, and easier to enforce.

## 1. The Problem: CODING_STANDARDS.md Becomes Bloated

Imagine your project has a `CODING_STANDARDS.md` file containing 420 lines.

It might include rules such as:

- Always use dependency injection.
- Avoid unnecessary abstractions.
- Use meaningful variable names.
- Never return raw database entities.
- Handle errors consistently.
- Keep functions small.
- Avoid duplicate code.
- Write unit tests for business logic.
- Follow a particular folder structure.

Initially, these rules are useful.

But over time, the file accumulates **sediment**.

Sediment means rules that:
- Are no longer relevant.
- Repeat existing rules.
- Describe things already enforced by tooling.
- Are too subjective to enforce consistently.
- Don't provide meaningful value.

A 420-line document creates unnecessary cognitive overhead for an AI coding agent.

## 2. Deterministic Checks vs Non-Deterministic Review

This is the most important concept in the lesson.

There are two ways to enforce coding standards.

### A. Automated Review (Non-Deterministic)

An AI agent reviews your code and decides whether it follows the standards.

Example:

```text
Rule: All functions should be small and readable.
```

You ask an AI agent to review your code.

The problem:
- Different runs can produce different judgments.
- The definition of readable is subjective.
- The agent might miss violations.
- The agent might flag perfectly acceptable code.

This is non-deterministic.

### B. Automated Checks (Deterministic)

Instead of asking an AI agent to judge everything, implement a tool that checks specific rules.

Examples:

| Coding standard | Automated enforcement |
|---|---|
| No unused variables | ESLint |
| Consistent formatting | Prettier |
| No circular dependencies | dependency-cruiser |
| Type safety | TypeScript |
| Unit tests must pass | Jest/Vitest |
| No restricted imports | ESLint rules |
| No dependency violations | dependency-cruiser |

These checks produce consistent results for the same code and configuration.

**The principle: If a rule can be enforced deterministically, prefer an automated check over AI judgment.**

---

## 3. What Is `/retro` Doing Here?

Normally, `/retro` is used to perform a retrospective on previous agent sessions.

In this exercise, you are using it differently.

You instruct the agent to inspect only `CODING_STANDARDS.md`.

You give it this prompt:

```text
Use /retro, but do not scan any previous sessions.

Look only at CODING_STANDARDS.md.

For each rule, either delete it or turn it into an automated check.

Don't implement any checks yet.

Give me a list of ideas for the checks instead.
```

The agent should examine every rule and classify it into one of two categories:

1. Delete the rule.
2. Convert the rule into an automated check.

Importantly, you don't want it implementing anything yet.

You first want a proposal.

## 4. How Should You Evaluate Each Rule?

Consider these examples.

| Existing rule | Decision | Reason |
|---|---|---|
| Use Prettier formatting | Convert to automated check | Prettier can enforce it |
| No unused variables | Convert to automated check | ESLint can enforce it |
| Avoid unnecessary abstractions | Delete or retain selectively | Subjective |
| No circular dependencies | Convert to automated check | dependency-cruiser |
| Always write readable code | Delete | Too vague |
| Follow module boundaries | Convert to automated check | dependency-cruiser |
| Use meaningful names | Retain selectively | Difficult to enforce reliably |
| All tests must pass | Convert to automated check | CI pipeline |

Remember: Don't blindly accept the agent's recommendations.

Some rules are important even when they cannot be automated.

For example:

**Business logic should not depend directly on infrastructure implementations.**

This is an architectural principle. You might enforce its structural implications using dependency rules, but the principle itself still deserves documentation.

---

## 5. The Actual Workflow

The exercise follows this sequence:

```text
CODING_STANDARDS.md (420 lines)
              |
              v
         Run /retro
              |
              v
    Analyze every coding rule
              |
              v
      Classify each rule
              |
       +------+------+
       |             |
       v             v
     Delete       Automate
       |             |
       v             v
 Remove obsolete   Propose automated
 and unnecessary   enforcement checks
 rules                  |
                        v
                 Review proposals
                        |
                        v
              Implement checks later
                        |
                        v
              Smaller CODING_STANDARDS.md
```

The final result in the lesson is a reduction from approximately:

- Before: 420 lines.
- After: 111 lines.

That's roughly a 74% reduction.

## 6. Important Engineering Lessons

There are four takeaways.

**1. Documentation is not enforcement.**

Writing a rule in Markdown doesn't guarantee that developers or AI agents will follow it.

**2. Prefer deterministic enforcement.**

Use ESLint, TypeScript, Prettier, dependency-cruiser and CI pipelines wherever possible.

**3. Keep coding standards focused.**

`CODING_STANDARDS.md` should contain important rules that genuinely need to be communicated to developers and AI agents.

**4. Don't blindly trust AI recommendations.**

AI can identify redundant rules, but architectural decisions still require engineering judgment.

---

## 7. How This Fits Into AI-Assisted Software Engineering

This lesson connects directly to the broader concept of **Harness Engineering**.

Think of an AI coding agent as a developer working inside your repository.

You can improve its reliability in two ways:

| Approach | Responsibility |
|---|---|
| Instructions | Tell the agent what to do |
| Automated checks | Prevent the agent from violating enforceable rules |

A mature AI coding environment should minimize the number of things that depend on the agent remembering instructions.

For example:

```text
AI Coding Agent
      |
      v
Implements feature
      |
      v
ESLint
      |
      v
TypeScript
      |
      v
Unit Tests
      |
      v
Architecture Checks
      |
      v
CI Pipeline
      |
      v
Accept / Reject
```

### My key takeaway

**Don't solve an enforcement problem by adding another paragraph to CODING_STANDARDS.md. Solve it by building a tool that makes violating the rule difficult or impossible.**

That's the central philosophy behind this lesson.
