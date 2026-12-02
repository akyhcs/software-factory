# Pruning CODING_STANDARDS.md – Complete Explanation

This lesson explains how to reduce a bloated `CODING_STANDARDS.md` file by separating rules into two categories:

1. **Rules that should be deleted.**
2. **Rules that should become automated checks.**

The central idea is:

> Don't rely on AI agents or developers to remember and manually follow rules that machines can enforce automatically.

The original file contained approximately 420 lines. After reviewing it, the agent reduced it to 111 lines.

Let's understand the engineering concepts behind this exercise.

---

# 1. What problem are we solving?

Imagine a project has a `CODING_STANDARDS.md` file containing rules such as:

```md
- Never use `any` in TypeScript.
- Don't use console.log.
- Always use interfaces for object shapes.
- Don't query the database inside loops.
- Avoid unused exports.
- Always format code using Prettier.
- Use transactions for related database writes.
```

Over time, different developers keep adding rules.

Eventually, the file becomes:
- Too large to understand.
- Full of duplicated rules.
- Full of outdated instructions.
- Full of contradictory instructions.
- Difficult for developers and AI agents to follow.

The fundamental problem is that **we are using documentation to enforce rules that could be enforced by tooling.**

For example, why tell an AI agent not to use `any` when ESLint can automatically detect it?

---

# 2. The `/retro` skill

The lesson uses an existing agent skill called `/retro`.

Normally, `/retro` examines previous agent sessions and identifies improvements.

However, the author changes its purpose through the prompt:

```text
/retro I have an enormous CODING_STANDARDS.md file
that has been put together by a bunch of my colleagues.

I want to scan it.

There are two things I might want to do with each rule:
1. Delete it.
2. Turn it into an automated check.

Don't worry about scanning previous sessions.
We just want to look at the repo as it is now.
```

### Important concept: Skills have two components

A skill generally contains:

| Component | Purpose |
|---|---|
| Instructions/Steps | Describes what the agent should do. |
| Reference Material | Provides knowledge and guidance for completing the task. |

Here, the author uses `/retro` primarily for its reference material rather than following its normal workflow.

**Takeaway:** You can reuse an existing skill for a different task if its underlying knowledge is relevant.

---

# 3. What does the agent investigate?

The agent investigates three important things.

### A. Existing guardrails

It checks whether the repository already has automated checks.

For example:

- ESLint
- Prettier
- Pre-commit hooks
- CI pipelines
- Unit tests
- Static analysis tools

The purpose is to understand which rules are already enforced.

### B. Mechanically enforceable rules

It identifies rules that can be checked automatically.

For example:

| Coding Standard | Automated Tool |
|---|---|
| Don't use `any` | ESLint |
| Don't use non-null assertions (`!`) | ESLint |
| Don't use `console.log` | ESLint |
| Avoid unused exports | Knip |
| Follow consistent formatting | Prettier |

### C. Existing violations

This is particularly interesting.

The agent doesn't simply recommend enabling rules.

It also checks how many violations currently exist.

Example:

```text
: any                     3
as any                    0
console.log               3
interface Props           0
type Props                0
var                       1
==                        1
```

Why is this useful?

Suppose you introduce a rule prohibiting `console.log`.

If the repository already contains 300 violations, enabling the rule immediately could create problems.

Knowing the existing violation count helps you estimate the effort required to introduce the rule.

This is essentially **technical debt assessment before enforcement**.

---

# 4. Finding: No automated guardrails

The agent discovers that the repository has:

- No pre-commit hook.
- No CI pipeline.
- Prettier configured but never executed.

Let's understand these concepts.

### Prettier

Prettier is an automatic code formatter.

For example:

Before formatting:

```javascript
const user={name:"John",age:25}
```

After formatting:

```javascript
const user = {
  name: "John",
  age: 25,
};
```

It ensures consistent formatting across the codebase.

### Pre-commit hook

A pre-commit hook executes scripts before Git creates a commit.

For example:

```text
Developer writes code
        |
        v
    git commit
        |
        v
  Pre-commit Hook
        |
        v
    npm run check
        |
        v
   All checks pass?
      /     \
    Yes      No
     |        |
   Commit   Block commit
```

This prevents developers from committing code that violates configured checks.

### CI pipeline

CI stands for Continuous Integration.

It runs automated checks when developers push code or create pull requests.

For example:

```text
Developer pushes code
        |
        v
   GitHub Actions
        |
        v
   Install dependencies
        |
        v
     ESLint
        |
        v
     Prettier
        |
        v
      Tests
        |
        v
   Build application
```

If something fails, the pipeline reports the failure.

### Recommended configuration

The agent suggests adding:

```json
{
  "scripts": {
    "format:check": "prettier --check .",
    "check": "npm run format:check"
  }
}
```

Now developers can execute:

```bash
npm run check
```

This verifies formatting without modifying files.

If formatting is incorrect:

```bash
npx prettier --write .
```

This automatically fixes formatting.

---

# 5. Finding: Around 30 rules can become ESLint rules

This is one of the most important parts of the lesson.

Consider this coding standard:

```md
Never use any in TypeScript.
```

Instead of repeatedly instructing developers and AI agents, configure ESLint.

For example:

```javascript
{
  rules: {
    "@typescript-eslint/no-explicit-any": "error",
    "@typescript-eslint/no-non-null-assertion": "error",
    "no-console": "error"
  }
}
```

Now the linter automatically detects violations.

### What is ESLint?

ESLint is a static analysis tool.

It examines code without executing the application.

It identifies problems such as:
- Unused variables.
- Incorrect coding patterns.
- Potential bugs.
- Violations of coding conventions.

### What is Knip?

Knip identifies unused files, dependencies and exports.

For example:

```typescript
export function calculateRevenue() {
    return 1000;
}
```

Suppose no other file imports `calculateRevenue`.

Knip can identify this unused export.

Why does this matter?

Unused exports increase maintenance overhead and can indicate unnecessary code.

**Important distinction:**

ESLint handles many code-level rules, while Knip specializes in detecting unused code and dependencies.

---

# 6. Finding: Stale, contradictory and duplicated rules

The agent identifies three types of bad documentation.

### A. Stale rules

A stale rule describes something that no longer exists.

Example:

```md
Always read lesson progress through progressCache.
```

But the agent searches the repository and discovers that `progressCache` doesn't exist anywhere.

This instruction is outdated.

It should be deleted or rewritten if the underlying requirement is still relevant.

### B. Contradictory rules

Consider:

```md
Line 187:
Prefer interface for object shapes.
```

And:

```md
Line 326:
Component props should always use type.
```

These instructions potentially conflict.

A developer or AI agent doesn't know which instruction takes precedence.

The correct solution is to establish one consistent convention.

### C. Duplicated rules

Consider:

```md
Avoid N+1 queries.
```

And:

```md
Never read from the database inside a loop.
```

These rules overlap significantly.

The second is one common cause of the first.

Maintaining both creates unnecessary documentation.

The agent recommends consolidating or removing duplicates.

---

# 7. Finding: Schema rules should become Vitest tests

This is another important engineering concept.

Not every automated check needs to be an ESLint rule.

Some rules describe deterministic properties of your database schema.

These are better suited to automated tests.

For example, suppose you use Drizzle ORM.

You might have standards such as:

- Every table must have a primary key.
- Certain columns must be non-nullable.
- Foreign keys must reference valid tables.
- Required indexes must exist.

You can write automated tests using Vitest.

Example:

```typescript
import { describe, expect, it } from "vitest";

describe("Database schema", () => {
  it("should define required tables", () => {
    expect(schema.users).toBeDefined();
    expect(schema.orders).toBeDefined();
  });

  it("should define required columns", () => {
    expect(schema.users.id).toBeDefined();
    expect(schema.users.email).toBeDefined();
  });
});
```

This is a simplified illustration; actual schema assertions depend on how the Drizzle schema is exported.

### Why use tests instead of ESLint?

Because these rules aren't necessarily about syntax or coding style.

They are about the correctness of the application's schema.

Different tools have different responsibilities:

| Requirement | Best Tool |
|---|---|
| Coding conventions | ESLint |
| Code formatting | Prettier |
| Database schema constraints | Vitest |
| Unused exports | Knip |
| Build correctness | TypeScript/compiler |
| Application behavior | Unit/integration tests |

**Takeaway:** Choose the enforcement mechanism based on the nature of the rule.

---

# 8. Finding: Process rules don't belong in coding standards

Consider these instructions:

```md
- Every PR must have two approvals.
- Developers must update Jira tickets.
- Every feature must have product approval.
- Developers must participate in code reviews.
```

These are process rules.

They aren't necessarily related to the code being written.

They belong in:
- Engineering guidelines.
- Contribution guidelines.
- Team workflows.
- Pull request templates.
- CI policies.

A coding standards file should primarily describe rules that are relevant to implementation and code review.

---

# 9. Finding: No-ops

A no-op means something that produces no meaningful change.

In this context, a no-op is an instruction that can be removed without changing the agent's output or behavior.

Examples:

```md
- Measure before optimizing.
- Follow mobile-first design.
- Lazy-load below the fold.
- Debounce keystrokes.
```

These instructions aren't necessarily wrong.

The problem is that they are too generic or vague to provide useful guidance in this particular coding standards file.

For example:

"Measure before optimizing" is general engineering advice.

An AI coding agent may already follow this principle.

Repeating it doesn't necessarily improve the agent's output.

**The important lesson:**

Not every technically correct statement deserves a place in an instruction file.

---

# 10. What should remain?

The agent identifies rules that are important but difficult to enforce mechanically.

Examples:

### Rule 1: Fail with a thrown response

This describes application-specific error-handling behavior.

It may require understanding the framework and application architecture.

### Rule 2: Parse untrusted input with a schema at the edge

For example:

```typescript
const schema = z.object({
  email: z.string().email(),
});

const input = schema.parse(requestBody);
```

This ensures untrusted input is validated before entering the application's internal logic.

### Rule 3: Check permission in the action

For example:

```typescript
async function deleteOrder(orderId: string, userId: string) {
  const order = await db.order.findUnique({
    where: { id: orderId },
  });

  if (!order || order.userId !== userId) {
    throw new Error("Unauthorized");
  }

  await db.order.delete({
    where: { id: orderId },
  });
}
```

The authorization check happens inside the action performing the operation.

These rules require understanding application behavior and architectural boundaries.

They aren't necessarily easy to enforce with simple lint rules.

Therefore, keeping them documented makes sense.

---

# 11. Saving lint recommendations to a Secret Gist

After analyzing the coding standards, the agent has two deliverables:

1. A smaller `CODING_STANDARDS.md`.
2. A separate document containing recommended lint rules.

The author asks:

```text
Can you reduce the coding standards to your recommended size?

Also, take all recommended lint rules
and save them to a secret gist.

I want to apply them later in a separate session.
```

A GitHub Gist is useful for storing and sharing code snippets and documents.

A secret gist is not publicly listed, but anyone with its URL can access it.

The author uses this approach to preserve recommendations for future agent sessions.

The resulting document is:

[lint-rules-plan.md – Recommended lint rules](https://gist.github.com/mattpocock/9ccd6319bb565428e01ceeaa9fbd0514?utm_source=chatgpt.com)

---

# 12. Final Architecture: Before vs After

The overall transformation looks like this:

### Before

```text
              CODING_STANDARDS.md
                     |
                     |
              420 lines of rules
                     |
        ---------------------------
        |            |            |
      Valid       Duplicate     Outdated
        |            |            |
     Manual       Manual       Manual
   enforcement  enforcement  enforcement
```

Everything is mixed together.

### After

```text
             CODING_STANDARDS.md
                     |
                     |
                Review rules
                     |
          ------------------------
          |                      |
     Automatable             Non-automatable
          |                      |
    ----------------       Keep in documentation
    |      |      |
  ESLint Prettier Knip
          |
      Vitest
          |
     CI Pipeline
          |
     Pre-commit Hook
```

The documentation now contains only meaningful instructions that cannot be reliably enforced through simple automated checks.

---

# 13. Most Important Engineering Lessons

Here are the concepts worth remembering.

| Concept | What you should understand |
|---|---|
| Coding standards | Rules developers should follow while writing code. |
| Automated checks | Machines verify coding rules instead of relying on memory. |
| ESLint | Static code analysis and coding conventions. |
| Prettier | Automatic code formatting. |
| Knip | Detects unused code and dependencies. |
| Vitest | Automated testing framework. |
| Pre-commit hook | Runs checks before committing code. |
| CI pipeline | Automatically validates code during integration. |
| No-op instructions | Instructions that provide no meaningful improvement. |
| Technical debt | Existing problems that require effort to fix. |
| Secret Gist | Stores recommendations for future use. |

## 14. How this connects to AI-assisted software engineering

This lesson introduces an important principle of AI coding agents:

**Don't solve every problem by adding another instruction to the agent. Improve the environment in which the agent operates.**

For example:

| Weak Approach | Better Approach |
|---|---|
| Tell the agent not to use `any`. | Configure ESLint. |
| Tell the agent to format code. | Configure Prettier and CI. |
| Tell the agent not to leave unused exports. | Configure Knip. |
| Tell the agent not to break schema constraints. | Write automated tests. |
| Tell the agent to follow architectural boundaries. | Add architecture enforcement checks. |

This is particularly relevant to the broader concept of **Harness Engineering**.

A coding agent becomes more reliable when its environment provides:
- Clear instructions.
- Automated feedback.
- Deterministic validation.
- Architecture constraints.
- Fast error detection.

Instead of repeatedly reminding an agent about rules, make violating those rules difficult or impossible.

---

## My biggest takeaway from this lesson

Remember this distinction:

**Documentation tells the agent what to do. Automated checks verify whether it actually did it correctly.**

A good engineering repository should not have hundreds of lines of instructions attempting to compensate for missing automation.

Keep the documentation small, enforce mechanical rules through tools, and reserve human-readable instructions for decisions that require engineering judgment.
