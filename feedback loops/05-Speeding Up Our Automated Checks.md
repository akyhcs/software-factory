# Speeding Up Our Automated Checks — Explained

This lesson focuses on **making automated checks faster so AI coding agents receive feedback quickly without compromising code quality.**

The central idea is:

> Faster feedback = faster agent execution = faster software development.

Let's break it down.

## 1. Why do we need faster automated checks?

In the previous lessons, we introduced automated checks such as:

- Prettier – formatting.
- TypeScript – type checking.
- dependency-cruiser – enforcing module boundaries.
- Vitest – running tests.
- File-size checks – preventing oversized files.

The problem is that every time an AI agent makes changes, it needs feedback from these checks.

Imagine the following execution:

```text
Agent writes code
      |
      v
Run Prettier       3 seconds
      |
      v
Run TypeScript     8 seconds
      |
      v
Run dependency check 2 seconds
      |
      v
Run Vitest         2 seconds
      |
      v
Get feedback
```

Total time = approximately 15 seconds.

This might look insignificant, but imagine an agent making 100 iterations.

15 × 100 = 1,500 seconds.

That's 25 minutes spent waiting for checks.

This is why automated checks should be optimized.

**Important:** The objective isn't to remove checks. It's to make the checks faster.

Source: Pasted text(20261202-114024).txt

---

## 2. Sequential vs Parallel execution

This is one of the most important concepts in this lesson.

### Sequential execution

Sequential means executing commands one after another.

For example:

```bash
npm run format
npm run typecheck
npm run boundaries
npm run test
```

Execution:

```text
Format       ───── 3s
Typecheck    ───────── 8s
Boundaries   ── 2s
Tests        ── 2s
```

Total = 15 seconds.

### Parallel execution

Parallel means executing independent commands simultaneously.

For example:

```bash
npm run format &
npm run typecheck &
npm run boundaries &
npm run test &
wait
```

Execution:

```text
Format       ───── 3s
Typecheck    ───────── 8s
Boundaries   ── 2s
Tests        ── 2s
```

All start together.

Total = approximately 8 seconds instead of 15 seconds.

The formula is:

**Sequential execution:**

T = T1 + T2 + T3 + T4

**Parallel execution:**

T = max(T1, T2, T3, T4)

This assumes the tasks are independent and sufficient system resources are available.

---

## 3. The agent's optimization task

The instructor gives the agent two responsibilities.

**First: Replace existing tools with faster alternatives.**

Examples:
- Prettier → Biome.
- TypeScript 5.9 → TypeScript 7.

**Second: Run independent checks in parallel.**

The instructor also establishes an important constraint:

The pre-commit hook must complete within **3 seconds**.

This is called a time budget.

The agent must optimize the checks without sacrificing their functionality.

---

## 4. TypeScript 7 — Why is it faster?

The lesson introduces TypeScript 7.

Previously, TypeScript was implemented in JavaScript.

TypeScript 7 has been rewritten in native code, making it significantly faster.

The lesson reports approximately 10x performance improvements in some scenarios.

Let's compare:

| Version | Execution time |
|---|---:|
| TypeScript 5.9 | ~8 seconds |
| TypeScript 7 | ~1.4 seconds initially |
| TypeScript 7 with incremental | ~0.2 seconds in final summary |

### What is incremental compilation?

Incremental compilation avoids repeating work unnecessarily.

Imagine your project contains 100 TypeScript files.

You modify only one file.

Without incremental compilation:

```text
Check all 100 files again.
```

With incremental compilation:

```text
Reuse previous compilation information.
Check what needs to be rechecked.
```

This reduces repeated work.

The lesson demonstrates the following optimization:

```bash
tsc --incremental
```

---

## 5. An interesting bug: dependency-cruiser silently passes

This is arguably the most important engineering lesson in the entire exercise.

After upgrading TypeScript, the agent encounters a compatibility issue.

`dependency-cruiser` cannot load TypeScript 7's API.

Instead of reporting an error, it produces:

```text
✔ no dependency violations found
  (0 modules, 0 dependencies cruised)
```

At first glance, everything looks successful.

But what actually happened?

**The tool checked zero modules.**

It didn't validate the architecture at all.

This is a dangerous situation because the check appears green.

### How did the agent fix it?

The agent installed two TypeScript versions.

```text
typescript 5.9.3
       |
       v
dependency-cruiser
```

And:

```text
typescript 7.0.2
       |
       v
Type checking
```

Why?

Because dependency-cruiser requires compatibility with the older TypeScript API, while the project can use TypeScript 7 for faster type checking.

This allows both tools to work.

The lesson here:

**Never trust a green check without verifying what it actually checked.**

For example:

```text
Bad:
0 modules checked → PASS

Good:
147 modules checked → PASS
```

A successful exit code doesn't necessarily mean the intended validation happened.

---

## 6. Prettier vs Biome

The next optimization is replacing Prettier with Biome.

Both tools help maintain consistent code formatting.

However, Biome is implemented in native code and is significantly faster in the lesson's benchmark.

| Tool | Files checked | Time |
|---|---:|---:|
| Prettier | 144 | 2.6 seconds |
| Biome | 144 | 0.03 seconds |

That's a considerable improvement.

Why does this matter?

Formatting checks run frequently:

- When developers commit code.
- When AI agents modify files.
- During CI checks.
- During automated validation.

Saving even a couple of seconds per iteration adds up.

---

## 7. Running checks in parallel

After replacing the slower tools, the agent attempts to execute checks simultaneously.

The result:

```text
vitest      2.86s
depcruise   2.87s
types       3.13s

Total       3.13s
```

Notice something important.

The total execution time is approximately the time taken by the slowest task.

This is because the checks execute concurrently.

The agent then explores additional optimizations.

### Three optimizations

| Optimization | Purpose |
|---|---|
| dependency-cruiser cache | Reuse previously calculated dependency information |
| TypeScript incremental | Avoid unnecessary repeated type checking |
| Vitest threads pool | Attempt to execute tests using multiple threads |

Interestingly, the Vitest threads pool did not improve performance in this example.

**Engineering lesson:** Don't assume an optimization works. Benchmark it.

---

## 8. Why tests should not run in pre-commit hooks

This is another important architectural decision.

Initially, Vitest takes approximately 2 seconds.

Someone might argue:

"Two seconds isn't much. Why remove tests from pre-commit?"

The instructor explains that the test suite will grow as the project grows.

Imagine:

| Project stage | Number of tests | Execution time |
|---|---:|---:|
| Initial | 10 | 2 seconds |
| Growing | 200 | 8 seconds |
| Mature | 2,000 | 30 seconds |

These are illustrative numbers, not actual measurements from the lesson.

If tests remain inside pre-commit hooks, developers and AI agents will experience increasingly slow commits.

### The solution: Move tests into CI

The instructor separates responsibilities.

**Pre-commit hook:**

Runs lightweight checks.

- Formatting.
- Type checking.
- Dependency boundary checks.
- File-size checks.

**CI pipeline:**

Runs more expensive validation.

- Complete test suite.
- Integration tests.
- Other comprehensive checks.

The tests are not removed from the project.

They are simply moved out of the pre-commit hook.

Importantly, they still execute through:

```bash
npm run check
```

This distinction is important.

We want fast local feedback and comprehensive automated validation.

---

## 9. Final architecture

Let's understand the resulting workflow.

```text
             Developer / AI Agent
                      |
                      v
                 Modify Code
                      |
                      v
                 Git Commit
                      |
                      v
              Pre-commit Hook
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Biome      TypeScript   Dependency
       Format       Check       Cruiser
          |           |           |
          +-----------+-----------+
                      |
                      v
                  Commit
                      |
                      v
                 Push Code
                      |
                      v
                 CI Pipeline
                      |
                      v
                Run Test Suite
                      |
                      v
                Build / Validate
```

The important architectural decision is that pre-commit checks should be fast, while CI can perform more comprehensive validation.

---

## 10. Final before-and-after comparison

The lesson provides the following results:

| Check | Before | After |
|---|---:|---:|
| Formatting | Prettier: 2.6s | Biome: 0.03s |
| Type checking | TypeScript 5.9: ~8s | TypeScript 7: 0.2s |
| Dependency boundaries | 1.8s | 0.45s |
| Tests | 2.1s | Unchanged; moved out of pre-commit |

The resulting pre-commit hook runs:

1. `lint-staged`
2. Type checking
3. Dependency boundary checking

These execute in parallel.

The instructor reports that the hook takes under one second on a small commit.

Source: Pasted text(20261202-114024).txt

---

# 11. What you should learn from this lesson

There are five important engineering principles.

| Principle | What it means |
|---|---|
| Fast feedback loops | AI agents should receive feedback quickly. |
| Parallel execution | Independent checks should run simultaneously. |
| Tool selection | Prefer faster tools when they provide equivalent validation. |
| Verify checks | A green check doesn't guarantee that anything was actually checked. |
| Separate responsibilities | Keep pre-commit lightweight and move expensive tests into CI. |

## 12. How this applies to AI-assisted software engineering

Think about an AI coding agent working on a Spring Boot application.

Suppose it modifies:

- Controller
- Service
- Repository
- Entity
- DTO

After every change, it needs to validate the code.

You could design its feedback loop like this:

```text
AI Agent modifies code
          |
          v
     Automated Checks
          |
     +----+----+----+
     |    |    |    |
     v    v    v    v
   Build Test Lint Architecture
     |    |    |    |
     +----+----+----+
          |
          v
     Feedback to Agent
          |
          v
    Agent fixes issues
          |
          v
     Repeat iteration
```

If every validation takes 30 seconds, the agent spends considerable time waiting.

If validation takes 3 seconds, the agent can iterate much faster.

This is particularly important in agentic engineering because agents may perform dozens or hundreds of iterations.

---

# 13. Interview questions

These are the questions I'd recommend preparing from this lesson.

**Q1. Why should pre-commit hooks be fast?**

Because developers and AI agents execute them frequently. Faster checks reduce waiting time and improve development velocity.

**Q2. What is the difference between sequential and parallel execution?**

Sequential execution runs tasks one after another. Parallel execution runs independent tasks simultaneously, reducing total execution time.

**Q3. What is incremental compilation?**

It reuses information from previous compilations to avoid repeating unnecessary work.

**Q4. Why was TypeScript 5.9 retained alongside TypeScript 7?**

Because dependency-cruiser couldn't load TypeScript 7's API. TypeScript 5.9 was retained for compatibility, while TypeScript 7 was used for faster type checking.

**Q5. Why move tests from pre-commit to CI?**

Test suites grow over time. Running all tests before every commit increases waiting time. CI can handle more expensive validation.

**Q6. Why is a green check with zero modules dangerous?**

Because the tool might have silently skipped validation. A successful status doesn't prove the intended checks actually ran.

---

## 14. Quiz — Test your understanding

Try answering these without looking at the explanations above.

**1. Your pre-commit checks take eight seconds. Why optimize them?**

A. Faster checks give the agent quicker feedback.

B. Slow checks make the agent skip the hook.

C. Slow checks produce inaccurate results.

D. Checks under ten seconds don't need optimization.

**2. Your test suite takes two seconds today but will grow. Where should it run?**

A. CI and the full check, not the pre-commit hook.

B. Always inside pre-commit.

C. Only manually.

D. Remove the tests.

**3. Your dependency boundary check reports zero modules but passes. What does this mean?**

A. The architecture has no violations.

B. The tool checked nothing, so the result is meaningless.

C. The codebase is optimized.

D. TypeScript has automatically fixed the dependencies.

---

**My recommendation:** Remember this lesson as an example of feedback-loop optimization in AI-assisted software development. The biggest takeaway isn't Biome or TypeScript 7. It's designing an environment where an AI agent can validate its work quickly, reliably, and repeatedly.
