# Enforcing Module Boundaries — Complete Explanation

This lesson is about **making your software architecture enforceable through automated checks rather than relying on developers or AI agents to follow coding standards.**

The central idea is:

> Don't just tell an AI agent how your code should be structured. Put automated rules in place that prevent it from violating that structure.

Let's understand this step by step.

---

# 1. What problem are we solving?

In the previous lesson, we extracted the instructor analytics logic from the route into a separate module.

Initially, the structure looked something like this:

```text
app/
├── routes/
│   └── instructor.analytics.tsx
│
└── lib/
    └── instructor-analytics.ts
```

The route calls the module:

```typescript
import { getInstructorAnalytics } from "~/lib/instructor-analytics";
```

This is an improvement because the business logic is no longer directly inside the route.

However, there is a problem.

**Nothing prevents someone from bypassing the module.**

For example, another developer or AI agent could write:

```typescript
// instructor.analytics.tsx

import { db } from "~/db";

export async function loader() {
  const instructors = await db.instructor.findMany();

  // Additional analytics logic
}
```

This violates the architecture we established.

The route is directly accessing the database again.

Similarly, someone could import the internal implementation of the module:

```typescript
import { calculateAnalytics } from
  "~/lib/instructor-analytics/lib/calculations";
```

Now the internal implementation is exposed to external code.

### The fundamental problem

We have established architectural rules, but we haven't enforced them.

| Rule | Current problem |
|---|---|
| Routes shouldn't query databases directly | Nothing prevents it |
| Business logic belongs in modules | Nothing enforces it |
| Modules should hide implementation details | Internal files can be imported |
| Tests should live alongside modules | Nothing enforces the structure |

This is what the lesson addresses.

---

# 2. Why can't we rely on AI agents or code reviews?

Imagine you have an AI coding agent.

You give it this instruction:

"Always put business logic inside deep modules. Never query the database directly from routes."

The agent follows the instruction today.

Tomorrow, another agent receives a different task.

It might:
- Query the database directly.
- Put business logic inside the route.
- Import internal implementation files.
- Create shallow modules.
- Write tests in unrelated directories.

Why?

Because AI agents are not guaranteed to behave identically every time.

There are two important concepts here.

### A. Non-determinism

An AI agent might produce different implementations for similar requests.

Even when you give it the same instructions, its decisions can differ.

### B. Statelessness

The next agent might not know the architectural decisions made by the previous agent.

It might repeat mistakes because the previous conversation's context isn't necessarily available.

### Solution: Automated enforcement

Instead of relying on instructions, introduce deterministic checks.

For example:

```bash
npm run lint:boundaries
```

This command checks whether the code violates architectural boundaries.

Unlike an AI reviewer, the automated check produces consistent results for the same code and configuration.

---

# 3. Understand the existing skill

The lesson asks you to inspect:

```text
.agents/
└── skills/
    └── setup-ts-deep-modules/
        └── SKILL.md
```

This skill already exists in the repository.

Its purpose is to establish a particular module architecture.

The skill is experimental and manually invoked.

That means the AI agent won't necessarily execute it automatically.

You explicitly invoke it using:

```text
/setup-ts-deep-modules
```

### What architecture does this skill enforce?

It expects three important components:

1. Entry point files.
2. Internal implementation inside `lib/`.
3. Tests and fixtures inside `tests/`.

Let's understand each.

---

# 4. Deep Module Architecture

The target structure is:

```text
app/
└── modules/
    └── instructor-analytics/
        │
        ├── index.server.ts
        │
        ├── lib/
        │   ├── calculations.ts
        │   ├── queries.ts
        │   └── transformations.ts
        │
        └── tests/
            ├── calculations.test.ts
            └── fixtures.ts
```

This is called a deep module structure.

## A. index.server.ts — Public interface

```typescript
// instructor-analytics/index.server.ts

export { getInstructorAnalytics } from "./lib/get-instructor-analytics";
```

This is the module's public entry point.

Other parts of the application should import from here.

For example:

```typescript
import {
  getInstructorAnalytics
} from "~/modules/instructor-analytics";
```

They don't need to know how the analytics are calculated internally.

Think of it like a REST API.

You expose specific endpoints to consumers without exposing your entire backend implementation.

## B. lib/ — Private implementation

```text
lib/
├── get-instructor-analytics.ts
├── calculations.ts
├── queries.ts
└── transformations.ts
```

This directory contains the internal implementation.

For example:

```typescript
// lib/calculations.ts

export function calculateInstructorPerformance(data) {
  // Business logic
}
```

Another internal file can use it:

```typescript
// lib/get-instructor-analytics.ts

import {
  calculateInstructorPerformance
} from "./calculations";

export async function getInstructorAnalytics() {
  // Fetch data and calculate analytics
}
```

But external modules should not directly access `calculations.ts`.

They must use the public interface.

**Important distinction:** TypeScript's `export` keyword does not automatically make a file private. The boundary is enforced through dependency-cruiser rules.

## C. tests/ — Co-located tests

```text
tests/
├── get-instructor-analytics.test.ts
├── calculations.test.ts
└── fixtures.ts
```

The tests are maintained alongside the module.

Why?

Because the module and its tests belong together.

When someone modifies the implementation, they can easily find the associated tests.

This also encourages testing business logic independently of routes.

---

# 5. Move the module using the skill

Now the lesson asks you to invoke:

```text
/setup-ts-deep-modules Use the directory app/modules. Move in the instructor analytics module we just pulled out of the analytics route, and stop that route from querying the database itself
```

Let's understand what you're asking the agent to do.

There are two major responsibilities.

### Responsibility 1: Move the module

Move the existing instructor analytics implementation into:

```text
app/modules/instructor-analytics/
```

Create the expected structure:

```text
app/modules/instructor-analytics/
├── index.server.ts
├── lib/
└── tests/
```

### Responsibility 2: Remove database access from the route

Before:

```typescript
// instructor.analytics.tsx

import { db } from "~/db";

export async function loader() {
  const data = await db.instructor.findMany();

  return data;
}
```

After:

```typescript
// instructor.analytics.tsx

import {
  getInstructorAnalytics
} from "~/modules/instructor-analytics";

export async function loader() {
  const data = await getInstructorAnalytics();

  return data;
}
```

Now the route delegates the work to the module.

The module owns the database interaction and business logic.

The route only coordinates the request and response.

---

# 6. What is dependency-cruiser?

This is the most important technical concept in this lesson.

The tool used to enforce module boundaries is **dependency-cruiser**.

It analyzes dependencies between files and modules.

In simple terms, it examines:

- Which file imports which file.
- Whether a module imports another module.
- Whether an external file accesses internal implementation.
- Whether certain dependency relationships violate configured rules.

Official project: [dependency-cruiser](https://github.com/sverweij/dependency-cruiser?utm_source=chatgpt.com)

### Example

Consider this structure:

```text
app/
├── routes/
│   └── instructor.analytics.tsx
│
└── modules/
    └── instructor-analytics/
        ├── index.server.ts
        └── lib/
            └── calculations.ts
```

This import is allowed:

```typescript
// Route

import {
  getInstructorAnalytics
} from "~/modules/instructor-analytics";
```

But this import should be prohibited:

```typescript
// Route

import {
  calculateAnalytics
} from "~/modules/instructor-analytics/lib/calculations";
```

Why?

Because the route is bypassing the public interface and accessing an internal implementation detail.

Dependency-cruiser can detect this violation.

---

# 7. What is .dependency-cruiser.cjs?

The lesson asks you to verify this configuration file:

```text
.dependency-cruiser.cjs
```

This file contains the architectural rules.

For example, conceptually, you might define rules like:

```javascript
module.exports = {
  forbidden: [
    {
      name: "no-private-module-imports",

      comment:
        "External modules cannot import internal lib files",

      severity: "error",

      from: {
        pathNot: "^app/modules/"
      },

      to: {
        path: "^app/modules/[^/]+/lib/"
      }
    }
  ]
};
```

This is an illustrative rule, not necessarily the exact configuration generated by the lesson's skill.

The idea is:

If a file outside a module imports something from its `lib/` directory, dependency-cruiser reports an error.

You can define other rules to prevent unwanted dependencies.

For example:

| Rule | Purpose |
|---|---|
| no-private-module-imports | Prevent external access to `lib/` |
| no-route-database-access | Prevent routes from importing database clients |
| module-entry-points | Require imports through public interfaces |
| no-circular-dependencies | Prevent circular dependencies |

The actual rules depend on the repository configuration.

---

# 8. Why does the route need its own rule?

The lesson specifically mentions:

```text
app/routes/instructor.analytics.tsx
```

This route should no longer be able to import:

```typescript
import { db } from "~/db";
```

Why?

Because the route should not own database queries or business logic.

Consider this architecture:

```text
                    HTTP Request
                         |
                         v
              instructor.analytics.tsx
                         |
                         v
              instructor-analytics
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
           Queries   Calculations  Transformations
             |
             v
          Database
```

The route delegates the work.

The module handles the business logic and database interaction.

This creates a clear separation of responsibilities.

**An important architectural principle:**

Routes should coordinate application behavior, while modules should encapsulate domain-specific behavior.

---

# 9. Prove that the automated check works

This is where the lesson becomes interesting.

You shouldn't simply trust that dependency-cruiser is configured correctly.

You need to test the enforcement mechanism itself.

The lesson calls this deliberately breaking the boundary.

### Test 1: Import an internal file

Go to:

```text
app/routes/instructor.analytics.tsx
```

Temporarily add:

```typescript
import {
  calculateAnalytics
} from "~/modules/instructor-analytics/lib/calculations";
```

Now execute:

```bash
npm run lint:boundaries
```

Expected result:

```text
ERROR: no-private-module-imports

Route is importing an internal module implementation.
```

The exact error message depends on the configuration.

The important thing is that the command fails.

Why?

Because the route accessed something that should remain private.

Remove the invalid import after testing.

### Test 2: Import the database directly

Now temporarily add:

```typescript
import { db } from "~/db";
```

Run:

```bash
npm run lint:boundaries
```

Expected result:

```text
ERROR: Route cannot import database directly.
```

Again, the exact error depends on the configured rule.

Remove the import afterward.

### What have we proved?

We have demonstrated that the architecture is not merely documented.

It is enforced.

---

# 10. Integrate the boundary check into npm run check

The lesson's final step is extremely important.

Suppose someone runs:

```bash
npm run lint:boundaries
```

It works.

But what happens if the next developer forgets to execute it?

The architectural violation could still reach the codebase.

Therefore, the boundary check must be integrated into the standard validation workflow.

For example:

```json
{
  "scripts": {
    "lint:boundaries": "depcruise app",

    "check": "npm run lint && npm run test && npm run lint:boundaries"
  }
}
```

This is an illustrative configuration; preserve the repository's existing scripts and add the boundary check to its actual `check` command.

Now whenever someone executes:

```bash
npm run check
```

The boundary validation runs automatically.

If an architectural rule is violated, the check fails.

### Also update CODING_STANDARDS.md

The coding standards should explain the architecture.

For example:

```markdown
## Module Boundaries

- Business logic must live inside deep modules.
- External consumers must import through module entry points.
- Never import files directly from a module's lib directory.
- Routes must not access the database directly.
- Module tests must live inside the module's tests directory.
- Run npm run check before submitting changes.
```

This gives AI agents two levels of guidance:

1. Documentation tells them what architecture to follow.
2. Automated checks prevent them from violating it.

---

# 11. Understand the bigger picture: Skills vs Automated Checks

This lesson connects several concepts from the previous lessons.

| Mechanism | Responsibility | Example |
|---|---|---|
| Agent Skills | Teach the agent how to perform a task | `/setup-ts-deep-modules` |
| Coding Standards | Explain architectural expectations | `CODING_STANDARDS.md` |
| Dependency-cruiser | Enforce dependency rules | No importing internal `lib/` |
| Automated Checks | Execute validations consistently | `npm run check` |
| Human Review | Evaluate design decisions and correctness | Reviewing a PR |

Notice something important.

The skill helps the agent establish the architecture.

But dependency-cruiser ensures that future agents don't accidentally destroy it.

They solve different problems.

---

# 12. How this applies to real-world software engineering

Imagine you're building a large application with 50 modules.

```text
app/
├── modules/
│   ├── payments/
│   ├── users/
│   ├── authentication/
│   ├── notifications/
│   ├── analytics/
│   └── subscriptions/
│
├── routes/
└── infrastructure/
```

Without module boundaries, developers might start importing internal implementation files everywhere.

For example:

```typescript
import {
  validatePayment
} from "~/modules/payments/lib/validation";
```

Or:

```typescript
import {
  userRepository
} from "~/modules/users/lib/repository";
```

Eventually, every module becomes tightly coupled to the internal implementation of other modules.

Changing one module can break several unrelated modules.

This is called **architectural erosion**.

Dependency-cruiser helps prevent it.

You can enforce rules such as:

- Payments cannot directly access authentication internals.
- Routes cannot directly access database repositories.
- Modules cannot import another module's private implementation.
- Shared infrastructure must be accessed through approved interfaces.
- Circular dependencies are prohibited.

This becomes particularly valuable when multiple AI agents work on the same codebase.

---

# 13. The complete lesson workflow

Here is the entire process in one place.

```text
                 Existing Codebase
                        |
                        v
              Read Existing Skill
                        |
                        v
             /setup-ts-deep-modules
                        |
                        v
              Move Module into
                app/modules/
                        |
                        v
              Create Module Shape
                        |
             +----------+----------+
             |          |          |
             v          v          v
          index.ts     lib/      tests/
             |
             v
        Public Interface
             |
             v
       Route Uses Module
             |
             v
      Remove Direct DB Access
             |
             v
       Configure dependency-
            cruiser
             |
             v
       Test Invalid Imports
             |
             v
       npm run lint:boundaries
             |
             v
       Add to npm run check
             |
             v
       Update Coding Standards
             |
             v
       Architecture Enforced
```

---

# 14. Key takeaways for AI-assisted software engineering

There are five important lessons here.

**1. Instructions are not enforcement.**

Telling an AI agent not to import internal files doesn't guarantee that it won't.

**2. Architecture should be executable.**

Architectural decisions should be translated into automated rules wherever possible.

**3. Public interfaces protect modules.**

Other parts of the application should depend on the module's public interface, not its internal implementation.

**4. Test your architectural rules.**

Deliberately introduce violations and verify that the automated checks catch them.

**5. Integrate enforcement into the normal development workflow.**

A boundary check that nobody runs is not useful. Add it to `npm run check` and your CI pipeline.

---

## 15. Interview perspective: How would you explain this?

If someone asks you:

**"How do you enforce module boundaries in a large TypeScript application?"**

You could answer:

"We use deep modules with explicit public entry points. Each module exposes its functionality through an index file, while internal implementation details remain inside a private lib directory.

We use dependency-cruiser to analyze the dependency graph and enforce architectural constraints. For example, external modules cannot import internal implementation files, and routes cannot directly access database infrastructure.

We also integrate these checks into our standard validation command and CI pipeline. This makes architectural enforcement deterministic rather than relying entirely on code reviews or AI agent instructions.

This is especially important in AI-assisted development because different agents may independently introduce architectural violations. Automated boundaries ensure that the architecture remains consistent regardless of who writes the code."

---

### One particularly important connection to remember

This lesson introduces a fundamental principle of AI-assisted engineering:

**Move architectural knowledge from conversational context into the codebase itself.**

Consider the progression:

| Previous approach | Improved approach |
|---|---|
| Tell agent not to query DB from routes | Automated rule prohibits it |
| Tell agent to use public interfaces | Dependency-cruiser enforces it |
| Tell agent to write tests | Co-located test structure |
| Ask agent to review its own code | Deterministic automated checks |
| Repeat instructions in every prompt | Persistent architectural constraints |

This is how you move from simply using AI to generate code toward **engineering a codebase in which AI agents are constrained by the architecture.**
