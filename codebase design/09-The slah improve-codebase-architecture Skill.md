# The `/improve-codebase-architecture` Skill — Complete Explanation

This lesson introduces an important capability in AI-assisted software engineering: **using an AI agent to identify architectural weaknesses in an existing codebase and recommend improvements before making code changes.**

Until now, you've learned how to:
- Identify shallow modules.
- Convert shallow modules into deep modules.
- Introduce seams and adapters.
- Make legacy code testable.
- Enforce module boundaries using `dependency-cruiser`.

Now, this lesson combines those concepts into a reusable workflow through a custom skill called:

`/improve-codebase-architecture`

Let's break it down.

# 1. What problem does this skill solve?

Imagine you have a codebase with the following structure:

```text
app/
├── lib/
│   ├── access.server.ts
│   ├── auth.server.ts
│   ├── database.ts
│   ├── users.ts
│   └── permissions.ts
│
├── routes/
│   ├── dashboard.tsx
│   └── profile.tsx
│
└── modules/
    └── instructor-analytics/
```

Over time, `access.server.ts` starts growing.

It might contain:
- Authentication checks.
- Permission validation.
- Database queries.
- User access rules.
- Organization-level authorization.
- Session handling.

The problem isn't necessarily the number of lines.

The real problem is that the module has too many responsibilities.

It might also expose many implementation details to its consumers.

This is what we call a **shallow module**.

### Shallow module

A module that provides relatively little functionality compared with the complexity required to understand and use it.

### Deep module

A module that provides substantial functionality behind a simple interface.

For example:

**Shallow module:**

```typescript
export function getUserAccess(userId: string) {
  // Caller must understand multiple implementation details.
}
```

**Deep module:**

```typescript
export async function checkUserPermission(
  userId: string,
  resourceId: string
) {
  // Internally handles permission resolution,
  // database access and authorization rules.
}
```

The caller doesn't need to understand how permission resolution works.

That's the objective of deep modules.

---

# 2. What is `/improve-codebase-architecture`?

It is a custom, user-invoked AI agent skill.

Its purpose is to:

1. Explore the existing codebase.
2. Identify shallow modules.
3. Find architectural friction.
4. Suggest opportunities to create deeper modules.
5. Present recommendations visually.
6. Help the developer decide which architectural improvement to implement.

**Important:** It doesn't immediately modify the code.

It first helps you understand the architectural opportunities.

This is important because architectural changes should be deliberate rather than automatically generated.

# 3. How does the skill work?

The skill follows five major steps.

## Step 1: Calls `/codebase-design`

The first thing it does is invoke another skill:

`/codebase-design`

Why?

Because you have already learned a specific vocabulary for evaluating software architecture.

For example:

| Concept | Meaning |
|---|---|
| Shallow module | Too little functionality behind an interface |
| Deep module | Significant functionality behind a simple interface |
| Seam | A boundary where implementations can be substituted |
| Adapter | Connects an external implementation to an internal interface |
| Module boundary | Defines what a module exposes and hides |
| Coupling | How strongly different modules depend on each other |

Instead of inventing new terminology, the skill reuses the concepts established by `/codebase-design`.

**Learning:** Skills can call other skills to reuse specialized knowledge.

This is an example of skill composition.

## Step 2: Explores the codebase

The skill doesn't immediately scan every file.

It follows a more controlled exploration process.

### A. Scope before scanning

You provide a specific target:

```text
app/lib/access.server.ts
```

This prevents the agent from unnecessarily analyzing the entire repository.

Why is this important?

Large codebases can contain hundreds or thousands of modules.

Analyzing everything can:
- Consume unnecessary context.
- Produce irrelevant recommendations.
- Make architectural decisions harder.
- Increase execution time.

Instead, start with a specific module.

### B. Look for architectural hotspots

The agent investigates areas where architectural friction might exist.

For example:

- Large modules.
- Modules with multiple responsibilities.
- Modules exposing implementation details.
- Repeated logic.
- Complex dependencies.
- Modules that are difficult to test.
- Modules that have many consumers.

### C. Read the domain glossary

This is particularly important.

A domain glossary contains the business terminology used by the application.

For example:

```text
Instructor
Course
Enrollment
Student
Assignment
Submission
Analytics
```

Suppose the agent discovers a module containing instructor-related analytics.

Without understanding the domain, it might suggest a generic name:

```text
analytics-service
```

But with the domain glossary, it might suggest:

```text
instructor-analytics
```

The glossary helps the agent understand the business concepts behind the code.

**Learning:** Codebase exploration should include both technical architecture and domain knowledge.

---

# 4. Step 3: Generates an HTML architectural report

This is one of the most interesting parts of the lesson.

Instead of simply printing recommendations in the terminal, the skill generates an HTML report.

Why?

Because architectural decisions are easier to understand visually.

The report presents potential candidates for deepening.

For example, imagine the agent discovers:

| Existing module | Problem | Suggested improvement |
|---|---|---|
| access.server.ts | Multiple responsibilities | Extract authorization module |
| permissions.ts | Exposes implementation details | Create permission boundary |
| users.ts | Contains unrelated user operations | Separate user management |

The report helps you understand:

- Which modules need attention.
- Why they are problematic.
- What architectural changes are possible.
- What the proposed module boundaries might look like.

The important point:

**The report is a decision-support tool, not an implementation plan that must be followed blindly.**

You remain responsible for choosing the right architectural direction.

---

# 5. Step 4: Starts a `/grilling` session

Once the report identifies potential improvements, the skill hands you over to:

`/grilling`

What is grilling?

Grilling is an interactive requirements-discovery process.

Instead of immediately asking the AI to implement something, you discuss the proposed architecture.

For example, suppose the agent suggests extracting authorization functionality.

It might ask questions like:

1. Should authorization rules be centralized?
2. Should database access remain inside the module?
3. Should callers know about individual permission types?
4. Should the module support different authorization implementations?
5. What should its public interface look like?

You answer these questions.

The objective is to clarify the requirements before implementation.

### Why is grilling important?

Consider this instruction:

```text
Refactor access.server.ts into smaller modules.
```

This is ambiguous.

There are multiple possible designs.

The agent could create:

```text
app/modules/
├── authentication/
├── authorization/
├── permissions/
└── access/
```

But perhaps these modules are actually part of one cohesive business capability.

A better design might be:

```text
app/modules/
└── access-control/
    ├── index.ts
    ├── permissions.ts
    ├── authorization.ts
    └── access-control.test.ts
```

Grilling helps establish what you actually want.

**Learning:** Don't let the AI jump from architectural observations directly into implementation. First clarify the desired design.

---

# 6. Step 5: Calls `/domain-modeling`

After grilling, the skill invokes:

`/domain-modeling`

Why?

Because creating deep modules involves deciding what functionality belongs together.

That requires understanding the domain.

For example:

Suppose `access.server.ts` contains:

```typescript
getUserPermissions()
checkOrganizationAccess()
validateResourceAccess()
getInstructorAccess()
```

Should these become four separate modules?

Not necessarily.

They might represent one cohesive domain capability:

```text
access-control
```

Domain modeling helps determine:

- What business concepts exist?
- Which operations belong together?
- What should the module be called?
- What responsibilities should it own?
- What terminology should the application use?

### Example

You might discover these domain concepts:

```text
Access Control
    |
    ├── User Permissions
    ├── Organization Access
    └── Resource Authorization
```

This could lead to a domain glossary entry:

```text
Access Control:
The capability responsible for determining whether
a user can access a particular resource within
an organization.
```

This glossary becomes useful for future AI coding tasks.

---

# 7. Why is the domain glossary important?

Think of the glossary as the shared vocabulary between:

- Developers.
- The application architecture.
- AI coding agents.
- Product requirements.

Without a glossary, different developers and agents might use different names for the same concept.

For example:

| Developer 1 | Developer 2 | AI agent |
|---|---|---|
| User access | Permissions | Authorization |
| Course analytics | Instructor metrics | Analytics |
| Organization membership | Tenant access | Account membership |

These terms might refer to related or identical concepts.

The glossary helps establish consistent terminology.

Whenever domain modeling discovers useful new terms, update the glossary and commit those changes.

This is a form of **continuous domain knowledge improvement**.

---

# 8. Why must deep modules live inside `app/modules/`?

This is where the previous lesson on `dependency-cruiser` becomes relevant.

Previously, you established a module boundary:

```text
app/
├── lib/
│   └── ...
│
└── modules/
    └── instructor-analytics/
```

You also configured `dependency-cruiser` to enforce architectural boundaries.

Now the new lesson establishes a convention:

**New deep modules should live inside `app/modules/`.**

For example:

```text
app/
├── lib/
│   └── shared-utilities.ts
│
├── modules/
│   ├── instructor-analytics/
│   │   ├── index.ts
│   │   ├── get-instructor-analytics.ts
│   │   └── get-instructor-analytics.test.ts
│   │
│   └── access-control/
│       ├── index.ts
│       ├── check-user-permission.ts
│       └── check-user-permission.test.ts
│
└── routes/
```

Why?

Because we want architectural consistency.

If every developer creates modules wherever they want, the architecture gradually becomes inconsistent.

By enforcing a standard location, you make architectural boundaries easier to understand and maintain.

### Connection with dependency-cruiser

There are two complementary responsibilities:

| Component | Responsibility |
|---|---|
| `/improve-codebase-architecture` | Identifies architectural improvement opportunities |
| `/domain-modeling` | Helps establish domain concepts and module names |
| `/grilling` | Clarifies requirements and design decisions |
| `dependency-cruiser` | Enforces dependency rules |
| `app/modules/` | Provides a standard location for deep modules |

Remember:

The skill recommends architectural changes.

Dependency-cruiser enforces the rules configured in the repository.

---

# 9. Complete workflow: How all the skills work together

This is the most important takeaway from the lesson.

Imagine you're working on a legacy application.

You discover that `access.server.ts` has become difficult to maintain.

The workflow looks like this:

```text
Developer identifies architectural problem
                 |
                 v
/improve-codebase-architecture
                 |
                 v
        /codebase-design
                 |
                 v
        Explore codebase
                 |
                 v
       Identify shallow modules
                 |
                 v
        Generate HTML report
                 |
                 v
             /grilling
                 |
                 v
       Clarify architectural design
                 |
                 v
         /domain-modeling
                 |
                 v
       Establish module boundaries
                 |
                 v
       Update domain glossary
                 |
                 v
       Check app/modules/ location
                 |
                 v
         Implementation
                 |
                 v
        Run automated tests
                 |
                 v
       Validate dependency rules
                 |
                 v
              Commit
```

Notice something important:

The architecture-improvement skill doesn't replace your other skills.

It orchestrates them.

This is an example of a **composable agent workflow**.

---

# 10. What slash commands have we learned so far?

Based on the lessons covered in this conversation, here's the consolidated list.

| Slash command | Purpose | When to use |
|---|---|---|
| `/codebase-design` | Analyze codebase architecture using deep-module principles | When evaluating module design |
| `/improve-codebase-architecture` | Find shallow modules and propose architectural improvements | When architecture is becoming difficult to maintain |
| `/grilling` | Conduct interactive requirements discovery | Before implementing ambiguous requirements |
| `/domain-modeling` | Identify domain concepts and establish naming | When designing or extracting domain modules |
| `/retro` | Reflect on completed work and identify improvements to development practices | After completing a feature or PR |
| `/pr` | Help with pull-request workflows and reviews | When preparing or reviewing a PR |

These skills represent different stages of software development.

---

# 11. Important new learnings from this lesson

I would highlight these seven concepts.

| # | Learning | Why it matters |
|---|---|---|
| 1 | Skill composition | One skill can invoke other specialized skills |
| 2 | Scoped exploration | Analyze a specific module instead of the entire codebase |
| 3 | Architectural hotspots | Identify areas with high architectural friction |
| 4 | Visual architectural reports | Understand recommendations before implementing them |
| 5 | Grilling before implementation | Clarify requirements and avoid incorrect assumptions |
| 6 | Domain-driven naming | Choose module names based on business capabilities |
| 7 | Architecture enforcement | Place deep modules in designated locations and enforce dependency rules |

## 12. How I would use this in a real development team

Imagine you're joining an existing Spring Boot or Node.js project.

You discover a service containing:

- Business logic.
- Database queries.
- API calls.
- Validation.
- Authentication.
- External integrations.

Rather than immediately splitting the service into multiple classes, follow this approach:

**Phase 1: Architecture discovery**

Use `/improve-codebase-architecture` to identify architectural weaknesses.

**Phase 2: Design**

Use `/grilling` to clarify the responsibilities and boundaries.

**Phase 3: Domain modeling**

Use `/domain-modeling` to establish cohesive domain concepts and names.

**Phase 4: Implementation**

Extract deep modules with simple public interfaces.

**Phase 5: Enforcement**

Configure architecture tests or dependency rules to prevent future violations.

**Phase 6: Retrospective**

Use `/retro` to identify lessons and update coding standards.

This approach is applicable to both new applications and legacy codebases.

---

## Final takeaway

The biggest learning from this lesson is:

**Don't ask an AI agent to refactor your codebase immediately. First ask it to understand the architecture, identify problems, visualize opportunities, and discuss the proposed design.**

The workflow is:

**Explore → Identify → Visualize → Grill → Model → Implement → Enforce → Retrospect.**

This is a shift from using AI as a code generator to using AI as an architectural engineering assistant.
