# The `/code-review` Skill — Complete Explanation

This lesson introduces an important concept in agentic software engineering: **separating implementation from code review.**

The central idea is:

> `/implement` makes the code work. `/code-review` makes the code good.

Let's break down what happens and what we should learn as developers.

## 1. The Three Stages of Code Quality

The author proposes three stages through which every implementation should pass.

```text
                DEVELOPER TASK
                      |
                      v
          +------------------------+
          |    1. AUTOMATED CHECKS |
          |                        |
          | - TypeScript checks    |
          | - ESLint               |
          | - Unit tests           |
          | - Build validation     |
          +------------------------+
                      |
                      v
          +------------------------+
          |   2. AUTOMATED REVIEW  |
          |                        |
          | - Code quality         |
          | - Coding standards     |
          | - Error handling       |
          | - Security             |
          | - Architecture         |
          +------------------------+
                      |
                      v
          +------------------------+
          |      3. HUMAN REVIEW   |
          |                        |
          | - Business logic       |
          | - Architectural choices|
          | - Maintainability      |
          | - Final approval       |
          +------------------------+
                      |
                      v
                 MERGE PR
```

### Stage 1: Automated checks

These are deterministic checks.

For example:
- Does the application compile?
- Are TypeScript errors present?
- Are unit tests passing?
- Is linting successful?

These checks verify predefined conditions.

### Stage 2: Automated review

This is where the `/code-review` skill comes in.

An AI agent examines the implementation and looks for problems that traditional automated checks might miss.

For example:
- Is the developer using `any` unnecessarily?
- Is error handling consistent?
- Is untrusted input validated?
- Are there unnecessary abstractions?
- Does the implementation violate coding standards?

### Stage 3: Human review

Humans examine the final implementation.

They focus on:
- Whether the solution addresses the business requirement.
- Whether the architectural decisions make sense.
- Whether the implementation is maintainable.
- Whether the PR should be approved.

**Important:** Automated review does not replace human review. It reduces the amount of unnecessary work humans need to perform.

---

## 2. Why Separate `/implement` and `/code-review`?

This is probably the most important learning from this lesson.

You might ask:

Why can't one AI agent implement the feature and review its own implementation?

The author explains that implementation and review are fundamentally different activities.

### Implementation agent

The implementation agent has three major responsibilities:

1. Explore the codebase.
2. Implement the requested functionality.
3. Debug problems.

```text
           /implement
                |
                v
       Explore codebase
                |
                v
       Understand existing
          architecture
                |
                v
       Write implementation
                |
                v
       Execute tests
                |
                v
       Debug failures
                |
                v
       Working implementation
```

Its context window gradually fills with:
- Existing code.
- Architecture information.
- Previous decisions.
- Debugging attempts.
- Test results.
- Implementation details.

Consequently, it may not be in the best position to perform an independent review.

### Code-review agent

The reviewer has a different responsibility.

It receives a fresh context window through a subagent.

```text
             /implement
                  |
                  v
          Implementation complete
                  |
                  v
              Git diff
                  |
                  v
           /code-review
                  |
                  v
          Create subagent
                  |
                  v
          Fresh context window
                  |
                  v
          Examine implementation
                  |
                  v
          Apply coding standards
                  |
                  v
          Identify problems
                  |
                  v
          Report / Fix issues
```

The reviewer doesn't need to:
- Discover the implementation.
- Explore the entire codebase.
- Reconstruct debugging history.
- Implement the original feature.

It can concentrate on reviewing the changes.

**Key learning:** A fresh context window provides separation between implementation decisions and review decisions.

---

## 3. What Is a Subagent in This Workflow?

A subagent is an independently running agent with its own context window.

Think of it as assigning work to another developer.

```text
                  MAIN AGENT
                      |
                      |
                 /implement
                      |
                      v
             Feature implementation
                      |
                      |
                /code-review
                      |
                      v
              Spawn SUBAGENT
                      |
           +----------+----------+
           |                     |
           v                     v
      Fresh context         Review instructions
           |                     |
           +----------+----------+
                      |
                      v
               Review Git diff
                      |
                      v
             Check coding standards
                      |
                      v
              Review findings
                      |
                      v
            Return results to
               MAIN AGENT
```

Notice something important:

The reviewer doesn't inherit the implementer's entire reasoning history.

It gets a clean context and the information required to perform its job.

This is useful because the reviewer can approach the implementation without being influenced by all the decisions made during implementation.

---

## 4. CODING_STANDARDS.md vs AGENTS.md

This is another important concept.

The author introduces two different files.

| File | Purpose |
|---|---|
| `AGENTS.md` | Provides instructions and guidance to agents working in the repository. |
| `CODING_STANDARDS.md` | Defines coding rules that the automated reviewer should enforce. |

The interesting architectural decision is that the author intentionally keeps some standards away from the implementation agent.

Why?

Because the implementation agent already has enough responsibilities.

Instead, the reviewer gets additional instructions to improve the implementation.

### Example: CODING_STANDARDS.md

The repository contains three standards.

**Rule 1: Don't use `any` or `!` in TypeScript.**

Bad:

```typescript
const user: any = getUser();

const name = user!.name;
```

Better:

```typescript
interface User {
  name: string;
}

const user: User | null = getUser();

if (!user) {
  throw new Error("User not found");
}

const name = user.name;
```

**Rule 2: Throw errors instead of returning error objects.**

Bad:

```typescript
if (!course) {
  return {
    error: "Course not found"
  };
}
```

Better:

```typescript
if (!course) {
  throw data("Course not found", {
    status: 404
  });
}
```

The idea is that a loader or action that cannot continue should throw an error rather than returning an error structure that the component must interpret.

**Rule 3: Parse untrusted input using schemas.**

Bad:

```typescript
const email = formData.get("email");
```

Better:

```typescript
const schema = z.object({
  email: z.string().email()
});

const result = schema.safeParse({
  email: formData.get("email")
});

if (!result.success) {
  throw new Error("Invalid email");
}
```

This ensures that external input is validated before being used.

---

## 5. Why Not Put Everything in AGENTS.md?

This is where the author's philosophy becomes interesting.

Consider two approaches.

### Approach A: Put every rule in AGENTS.md

```text
                 AGENTS.md
                     |
          +----------+----------+
          |                     |
          v                     v
      /implement            /code-review
          |                     |
          v                     v
    Coding standards       Coding standards
          |                     |
          v                     v
    Implementation         Review
```

Both agents receive the coding standards.

### Approach B: Keep review standards in CODING_STANDARDS.md

```text
                 AGENTS.md
                     |
                     v
                 /implement
                     |
                     v
              Rough implementation
                     |
                     |
              CODING_STANDARDS.md
                     |
                     v
                /code-review
                     |
                     v
             Review and improve
                     |
                     v
              Better implementation
```

The author prefers the second approach.

His philosophy:

- Let the implementation agent focus on making the feature work.
- Let the review agent focus on making the implementation good.

This doesn't mean the implementation agent cannot follow coding standards. It means the author deliberately separates the responsibilities.

---

# 6. Complete Workflow: How Everything Connects

Let's combine what we've learned from the previous lessons.

```text
                   DEVELOPER
                       |
                       v
                 WAYFINDER MAP
                       |
                       v
                 /to-spec
                       |
                       v
                 SPECIFICATION
                       |
                       v
                /to-tickets
                       |
                       v
                IMPLEMENTATION
                    TICKETS
                       |
                       v
                 /implement
                       |
                       v
               IMPLEMENTATION
                  AGENT
                       |
                       v
               Working code
                       |
                       v
              AUTOMATED CHECKS
                       |
                       v
               /code-review
                       |
                       v
                REVIEW SUBAGENT
                       |
             +---------+---------+
             |                   |
             v                   v
        Git diff           CODING_STANDARDS.md
             |                   |
             +---------+---------+
                       |
                       v
                CODE REVIEW
                       |
                       v
               Review findings
                       |
                       v
              Fix identified issues
                       |
                       v
                Automated checks
                       |
                       v
                 HUMAN REVIEW
                       |
                       v
                    MERGE
```

One important distinction: the lesson explains the review agent's responsibilities, but doesn't prescribe exactly how every team should handle fixes. The reviewer may report findings or make permitted changes, depending on the skill's instructions.

---

# 7. New Learning: How to Design Better Agent Skills

I think this is the most valuable takeaway for someone building agentic engineering workflows.

You shouldn't give every agent every responsibility.

Instead, design agents around specific responsibilities.

For example:

| Skill | Responsibility |
|---|---|
| `/implement` | Implement the feature |
| `/code-review` | Review implementation quality |
| `/to-spec` | Convert requirements into specifications |
| `/to-tickets` | Convert specifications into implementation tickets |
| `/wayfinder` | Explore and map the problem space |

Each skill should have:
1. A clearly defined responsibility.
2. Required context.
3. Specific instructions.
4. Expected output.
5. Boundaries defining what it should not do.

This is how you build a maintainable agentic engineering system instead of relying on one giant agent prompt.

---

## 8. What You Should Remember From This Lesson

| Concept | Key takeaway |
|---|---|
| Automated checks | Verify deterministic conditions. |
| Automated review | Examine code quality and standards. |
| Human review | Evaluate correctness and engineering decisions. |
| Subagent | Provides an independent context window. |
| Fresh context | Helps separate implementation from review. |
| AGENTS.md | General instructions for repository agents. |
| CODING_STANDARDS.md | Rules specifically discovered by the review skill. |
| `/implement` | Make it work. |
| `/code-review` | Make it good. |

### My three most important takeaways

1. **Context separation:** Implementation and review should ideally happen in separate context windows.
2. **Specialized agents:** Agents perform better when their responsibilities are clearly separated.
3. **Externalized standards:** Put reusable engineering rules in files that the appropriate skills can discover.

### Quiz answers

**Question 1:** B — `CODING_STANDARDS.md`

**Question 2:** A — The implementer is busy exploring and debugging, while a fresh reviewer already has the diff and can take many instructions.

---

### One important question to think about

Suppose you are building an agentic software engineering system.

Would you want `/code-review` to:

- Only identify problems and report them to `/implement`?
- Identify problems, automatically fix them, and rerun tests?
- Identify critical problems, fix simple ones, and send complex architectural problems to a human?

**I would recommend the third approach for a production-grade engineering workflow.** It balances automation, code quality, and human control.
