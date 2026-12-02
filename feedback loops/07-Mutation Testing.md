# Mutation Testing – Complete Explanation

This lesson introduces **Mutation Testing**, a technique that checks whether your tests are actually capable of detecting bugs.

It takes automated testing one step further.

Let's understand the concept, why it matters, and how it fits into AI-assisted software development.

---

## 1. The Problem: Passing Tests Don't Guarantee Good Tests

Suppose you have this implementation:

```typescript
function calculateDiscount(price: number, isPremium: boolean) {
  if (isPremium === true) {
    return price * 0.8;
  }

  return price;
}
```

You write a test:

```typescript
it("applies discount for premium users", () => {
  expect(calculateDiscount(100, true)).toBe(80);
});
```

The test passes.

But does that mean your test suite is good?

Not necessarily.

Consider what happens if someone accidentally changes the implementation:

```typescript
function calculateDiscount(price: number, isPremium: boolean) {
  if (isPremium === false) {
    return price * 0.8;
  }

  return price;
}
```

Your implementation is now incorrect.

A discount is applied to non-premium users instead of premium users.

A good test suite should catch this.

But imagine your tests don't check the non-premium scenario. Your test suite might still pass.

**This is the problem mutation testing solves.**

---

## 2. What Is Mutation Testing?

Mutation testing deliberately introduces small bugs into your source code and checks whether your existing tests detect them.

These artificial bugs are called **mutants**.

For example:

| Original code | Mutated code |
|---|---|
| `a === b` | `a !== b` |
| `a > b` | `a >= b` |
| `a - b` | `a + b` |
| `return true` | `return false` |
| `isPremium` | `!isPremium` |

Mutation testing runs your test suite against these modified implementations.

There are two possible outcomes.

### Scenario A: Mutant is killed

Original implementation:

```typescript
if (price > 100)
```

Mutated implementation:

```typescript
if (price >= 100)
```

Your test expects a specific result when the price is exactly 100.

The mutated implementation produces a different result.

The test fails.

Congratulations! The mutant is killed.

This means your test successfully detected the artificial bug.

### Scenario B: Mutant survives

Suppose the test only checks:

```typescript
expect(calculateDiscount(200, true)).toBe(160);
```

The mutation changes:

```typescript
price * 0.8
```

to:

```typescript
price * 0.7
```

The test will catch this.

However, suppose the mutation changes an unrelated condition that your tests never exercise.

The tests continue passing.

The mutant survives.

This means your test suite has a potential coverage or assertion gap.

**Important:** A surviving mutant does not automatically mean the implementation is wrong. It means the tests did not detect that particular mutation.

---

## 3. Mutation Testing Terminology

Understand these four terms.

| Term | Meaning |
|---|---|
| Mutant | Artificially modified implementation |
| Killed mutant | A test failed because of the mutation |
| Surviving mutant | All relevant tests passed despite the mutation |
| Mutation score | Percentage of detectable mutants killed |

The mutation score is calculated as:

\[
Mutation\ Score = \frac{Killed\ Mutants}{Valid\ Mutants} \times 100
\]

For example:

- Total valid mutants: 100
- Killed mutants: 85
- Surviving mutants: 15

Mutation score = 85%.

A higher mutation score generally indicates stronger tests.

However, 100% is not always necessary or practical. Some mutations are equivalent to the original implementation or cannot meaningfully be detected.

---

# 4. Understanding This Exercise

Now let's understand what the AI Hero exercise actually does.

The exercise modifies a comment-markdown implementation to support relative links.

### Step 1: Reset the repository

```bash
npm run reset -- relative-comment-links --unstaged
```

What does this do?

It resets your repository to the starting point of the lesson.

The important part is:

```bash
--unstaged
```

It means the changes are placed in your working tree without being committed.

Why?

Because the mutation testing script needs to identify which code has changed.

You can inspect those changes using:

```bash
git diff
```

### Step 2: Install dependencies

```bash
npm install
```

This installs the dependencies required for mutation testing.

The important new package is:

**StrykerJS**

Stryker is a mutation testing framework for JavaScript and TypeScript.

It automatically:
1. Identifies code that can be mutated.
2. Creates artificial code changes.
3. Executes your test suite.
4. Determines whether each mutant survives or gets killed.
5. Generates a mutation report.

### Step 3: Understand the mutation script

In `package.json`, you will find:

```json
"test:mutation": "tsx scripts/mutate-diff.ts"
```

Notice something interesting.

Instead of running mutation testing against the entire codebase, this exercise runs it against the changed code.

Why?

Mutation testing can be expensive.

Imagine:
- 500 mutants.
- Each test execution takes 5 seconds.

That's potentially 2,500 seconds of test execution.

By restricting mutation testing to changed code and changed hunks, the exercise makes it much faster.

This is particularly useful in AI-assisted development because agents frequently make small, incremental changes.

---

# 5. What Is the /mutation-testing Skill?

The exercise introduces an agent skill:

```text
.agents/skills/mutation-testing/SKILL.md
```

This skill teaches the AI agent how to perform mutation testing effectively.

The workflow is:

1. Run the mutation testing script.
2. Read the mutation report.
3. Identify surviving mutants.
4. Locate the corresponding source code.
5. Understand why the existing tests failed to detect the mutation.
6. Strengthen the tests.
7. Run mutation testing again.

The important distinction:

**The agent should fix the tests, not simply modify the implementation to accommodate the mutants.**

Why?

Because mutants represent hypothetical bugs.

If a mutant survives, the implementation might already be correct. The problem is that the test suite cannot distinguish the original implementation from the mutated implementation.

---

# 6. The Actual Agent Workflow

The exercise asks you to give your coding agent this prompt:

```text
Run the test mutation script and fix any surviving mutants.
```

Let's understand what should happen internally.

Imagine the agent receives this task.

**Step 1: Execute mutation testing**

```bash
npm run test:mutation
```

**Step 2: Read the report**

Suppose the report identifies:

```typescript
// Original implementation
return href.startsWith("/")
```

Mutated implementation:

```typescript
return href.startsWith("")
```

The mutant survives.

**Step 3: Investigate the test**

The agent checks:

```typescript
it("keeps relative links", () => {
  // Existing assertions
});
```

It discovers that the test doesn't adequately distinguish the original behavior from the mutated behavior.

**Step 4: Strengthen the test**

The agent adds an assertion that verifies the expected behavior for the relevant relative URL.

**Step 5: Run mutation testing again**

```bash
npm run test:mutation
```

If the mutant now causes a test failure, it is killed.

The test suite has improved.

---

# 7. Why Is This Important for AI-Assisted Development?

This is probably the most important takeaway from the lesson.

Consider how an AI coding agent normally works:

```text
Developer gives task
       |
       v
AI writes implementation
       |
       v
AI writes tests
       |
       v
Tests pass
       |
       v
Task completed
```

There is a weakness here.

The AI might write tests that simply confirm its own implementation.

For example:

- AI implements a function.
- AI writes tests based on its assumptions.
- All tests pass.
- But important edge cases are missing.

Mutation testing introduces another feedback loop:

```text
Developer gives task
       |
       v
AI writes implementation
       |
       v
AI writes tests
       |
       v
Run automated tests
       |
       v
Tests pass
       |
       v
Run mutation testing
       |
       v
Introduce artificial bugs
       |
       v
Do existing tests detect them?
       |
       +--------------------+
       |                    |
       v                    v
   Mutant killed       Mutant survives
                            |
                            v
                     Investigate tests
                            |
                            v
                     Strengthen tests
                            |
                            v
                    Run mutation testing
```

This creates a stronger feedback loop for the AI agent.

---

# 8. Mutation Testing vs Other Testing Techniques

These techniques solve different problems.

| Technique | What does it verify? |
|---|---|
| Unit Testing | Does an individual function behave correctly? |
| Integration Testing | Do multiple components work together? |
| End-to-End Testing | Does the complete application workflow work? |
| Code Coverage | Which lines or branches are executed by tests? |
| Mutation Testing | Would tests detect certain incorrect code changes? |

One particularly important distinction:

### Code Coverage vs Mutation Testing

Suppose you have:

```typescript
function isEligible(age: number) {
  return age >= 18;
}
```

Your test:

```typescript
expect(isEligible(25)).toBe(true);
```

This executes the function.

Code coverage might report 100% statement coverage.

But what happens if the implementation changes to:

```typescript
function isEligible(age: number) {
  return age > 18;
}
```

Your test still passes.

The bug at the boundary condition is not detected.

Mutation testing can expose this weakness by changing the comparison operator.

**Code coverage tells you whether code was executed. Mutation testing tells you whether tests can detect certain changes to that code.**

---

# 9. Key Takeaways

Remember these concepts from this lesson:

1. **Passing tests doesn't guarantee good tests.** Tests can pass even when important bugs exist.

2. **Mutation testing evaluates the quality of your tests.** It deliberately introduces artificial bugs.

3. **Mutants are artificial code changes.** Examples include changing `===` to `!==` or `-` to `+`.

4. **Killed mutants indicate effective tests.** At least one test detected the artificial bug.

5. **Surviving mutants indicate potential weaknesses.** You should investigate and strengthen the relevant tests.

6. **StrykerJS automates mutation testing** for JavaScript and TypeScript applications.

7. **AI agents can use mutation testing as an additional feedback loop** to improve the tests they generate.

## My recommendation: Understand this bigger picture

Look at the progression of the AI Hero lessons you've been studying:

| Lesson | Engineering principle |
|---|---|
| Coding Standards | Define rules for acceptable code |
| Automated Checks | Automatically enforce rules |
| Pruning Coding Standards | Remove outdated and redundant rules |
| Module Boundaries | Enforce architectural constraints |
| Improve Codebase Architecture | Improve structural quality |
| Automated Code Checks | Prevent bad changes from entering the codebase |
| Mutation Testing | Verify whether tests actually detect bugs |

The overall philosophy is:

**Don't just instruct an AI agent to write good code. Build an environment where bad code becomes difficult to introduce and easy to detect.**

That's the foundation of effective AI-assisted software engineering.
