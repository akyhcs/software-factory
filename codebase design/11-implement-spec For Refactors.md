# `/implement-spec` For Refactors — Complete Explanation

This lesson demonstrates how to take a complex refactoring task from initial discussion to a fully implemented, tested solution using AI coding skills.

The central idea is:

**Don't ask an AI agent to refactor a large codebase in one shot. First establish the design, document the specification, break it into tickets, and then implement those tickets systematically.**

The workflow is:

```text
/improve-codebase-architecture
          |
          v
      /grill
          |
          v
      /to-spec
          |
          v
     /to-tickets
          |
          v
        /clear
          |
          v
   /implement-spec
          |
          v
    Code Review + Tests
          |
          v
     Completed Refactor
```

Let's understand each stage.

---

# 1. What problem are we solving?

The project has a permissions problem.

Different application routes independently implement permission checks.

For example:
- Can a student view a course?
- Can a student take a course?
- Can an instructor manage a course?
- Can a platform admin access everything?
- Can someone purchase a course from a different country?

When permission logic is scattered across multiple routes, several problems arise:

1. Duplicate permission logic.
2. Inconsistent authorization rules.
3. Bugs when one route is updated but another isn't.
4. Difficult testing.
5. AI agents need to understand multiple implementations before making changes.

The objective is to consolidate these permissions into a single, well-designed module.

This is an example of **refactoring toward a deep module**.

---

# 2. Stage 1: `/grill` — Establish the design

Before writing code, the agent conducts an interview with the developer.

This is called grilling.

The agent asks questions until both the developer and agent have a shared understanding of the desired architecture.

In this lesson, the grilling session contains 24 questions.

Some important decisions follow.

### Decision 1: One module or two?

Two possible designs were considered.

- One module converts a request into a person.
- Another module determines what that person can do with a course.

The agent recommends combining them into one module with two entry points.

Why?

Because both responsibilities belong to the same business domain: permissions.

### Decision 2: What should we call the signed-in user?

The agent initially proposes `Viewer`.

However, the existing glossary already contains:
- Student
- Instructor
- Platform Admin
- Team Admin

The developer chooses `Person`.

This is an example of domain modeling: choosing terminology that makes sense throughout the application.

### Decision 3: Should authorization throw exceptions or return decisions?

Two approaches:

**Approach A: Throw an exception**

```ts
await courseAccess.requireAccess(person, course);
```

If access is denied, throw an exception.

**Approach B: Return a decision**

```ts
const decision = permissions.decide(person, course);
```

The second approach allows callers to inspect the result and understand why access was denied.

The developer agrees with returning a decision.

### Decision 4: Identify hidden bugs

The grilling process also discovers existing bugs.

For example:

- Students using claimed seats don't have individual purchases.
- Their access is checked when claiming a seat but not subsequently.
- Platform admins are unexpectedly blocked from certain operations.
- Team license country checks are too restrictive.

This is important.

**Grilling isn't just about designing architecture. It can uncover functional bugs before implementation starts.**

---

# 3. Stage 2: Domain modeling and glossary

One of the most interesting parts of this lesson is how the agent improves domain terminology.

Two new terms are introduced.

| Term | Meaning |
|---|---|
| Purchasing-Power Price | Discounted price determined by the buyer's country |
| Country Lock | A purchase made at a Purchasing-Power Price can only be used from the country where it was purchased |

The glossary entry becomes:

```md
**Country Lock**:
The rule that a Purchase made at a Purchasing-Power Price
only works from the country it was bought in.

_Avoid_: PPP block, geo-block, region lock
```

### Why is this important?

Consider two descriptions.

**Implementation-oriented description:**

Country Lock is enforced using an IP geolocation API and a database country comparison.

**Domain-oriented description:**

A purchase made at a Purchasing-Power Price only works from the country it was bought in.

The second description is better for a glossary.

Why?

Because implementation can change.

Today, the application might use IP geolocation. Tomorrow, it might use another mechanism.

But the business rule remains unchanged.

**Learning: A glossary should describe business concepts and rules, not implementation details.**

---

# 4. Stage 3: Design It Twice

This is one of the most valuable concepts in the lesson.

The agent uses multiple subagents to design the same interface independently.

Why?

Because the first design isn't necessarily the best design.

The lesson references the concept from *A Philosophy of Software Design*.

Before AI, getting multiple designs was expensive.

With AI agents, you can delegate different approaches and compare them.

Three interfaces are generated.

### Design A: Flexibility

```ts
const person = await persons.require(request);

await coursePermissions.require(
  person,
  { slug },
  "lesson.complete"
);
```

Advantages:
- Flexible.
- Explicit.
- Callers control the sequence.

Disadvantages:
- More code at the call site.
- Callers need to understand multiple operations.

### Design B: Minimal interface

```ts
const { course } = demand(
  courseCapabilities.of(
    await people.get(request),
    { courseId, moduleId }
  ),
  "manage"
);
```

Advantages:
- Small interface.
- Separates capability calculation from enforcement.

### Design C: Optimized for common callers

```ts
const { course } = await requireCapability(
  request,
  "manage",
  {
    courseId: params.courseId,
  }
);
```

Advantages:
- Very simple for common use cases.
- Less repetitive code.
- Hides unnecessary implementation details.

### Final decision

The agent recommends a hybrid of B and C.

The important lesson:

**Use multiple subagents to explore alternative designs when the interface is architecturally important.**

Especially when that interface will be used across dozens of routes.

---

# 5. Stage 4: ADR — Architecture Decision Record

The grilling process identifies another decision:

A team license's Country Lock applies only when a seat is claimed.

This is not an obvious business rule.

The developer decides to document it in an ADR.

An ADR records an important architectural or technical decision.

For example:

```text
ADR-0013

Title: Team License Country Lock

Context:
Team licenses have country restrictions.

Decision:
Country Lock applies when a seat is claimed.

Consequences:
Students using claimed seats follow the agreed
country-lock behavior.
```

This is illustrative; the actual ADR contents aren't reproduced in the lesson.

### Why not just write a code comment?

Because a comment:
- Is usually limited to one location.
- Can easily be missed.
- May not explain the broader reasoning.

Tests demonstrate what the application does.

An ADR explains why the decision was made.

**When a decision is non-obvious and future developers might question it, document it in an ADR.**

---

# 6. Stage 5: `/to-spec` — Convert design into a specification

Once grilling is completed, the next step is:

```bash
/to-spec
```

The agent converts the agreed design into a formal specification.

An interesting feature is that `/to-spec` asks which testing seams should be included.

The developer accepts all the proposed seams.

### What is a testing seam?

A testing seam is a boundary where you can replace dependencies or control behavior during testing.

For example:

```ts
export function createPeople(database: Db) {
  return {
    getPerson(request: Request) {
      return getPerson(database, request);
    }
  };
}
```

Here, the database is explicitly passed into the factory.

This makes it possible to provide a test database or mock implementation.

The specification is then published as a GitHub issue.

In this example, it becomes specification #36.

---

# 7. Stage 6: `/to-tickets` — Break the specification into smaller tasks

A specification describes the destination.

Tickets describe the individual implementation steps.

The agent generates 11 tickets.

Interestingly, it also generates a DAG (Directed Acyclic Graph).

Example from the lesson:

```text
1 ─┐
2 ─┼─► 7 ─┬─► 8 ─┐
3 ─┤      └─► 9 ─┤
4 ─┴─► 5 ───────┤
   └─► 6 ───────┴─► 11

10 (independent)
```

### What does this DAG represent?

It represents ticket dependencies.

For example:

- Tickets 1–4 can be completed before ticket 5 or 7.
- Tickets 7 and 8/9 have dependencies.
- Ticket 11 depends on multiple earlier tasks.
- Ticket 10 is independent.

Why is this useful?

Because not every task needs to execute sequentially.

Independent tasks can potentially execute in parallel.

Dependent tasks must wait for their prerequisites.

This is especially valuable for large refactoring projects.

---

# 8. Stage 7: `/clear` and `/implement-spec`

Once the specification and tickets are ready, the developer clears the context.

```bash
/clear
```

Then:

```bash
/implement-spec #36
```

This is the main implementation command.

### Why `/clear`?

The previous conversation contained:
- Architecture discussions.
- Grilling questions.
- Design alternatives.
- Glossary discussions.
- Ticket generation.

The implementation agent doesn't need the entire conversation.

It needs the finalized specification and tickets.

Clearing context encourages implementation based on the documented requirements rather than relying on conversational history.

### What does `/implement-spec` do?

According to the lesson, it:

1. Reads the specification.
2. Retrieves the implementation tickets.
3. Implements the tickets.
4. Uses subagents for ticket execution.
5. Runs code reviews.
6. Verifies the resulting implementation.

The result:

```text
Branch: spec-36-permissions

Tests: 644 passing

npm run check: PASS
```

This means the refactoring has been implemented and the project's checks pass.

---

# 9. Stage 8: Understanding the final architecture

Now let's examine the actual implementation.

The agent creates a new module:

```text
permissions/
    |
    |-- person.server.ts
    |
    |-- course-permissions.server.ts
    |
    |-- tests/
```

There are two main entry points.

### A. Person module

```ts
export function createPeople(database: Db) {
  return {
    getPerson(request: Request) {
      return getPerson(database, request);
    },

    requirePerson(request: Request) {
      return requirePerson(database, request);
    },

    requirePlatformAdmin(request: Request) {
      return requirePlatformAdmin(database, request);
    },

    requireInstructorOrPlatformAdmin(request: Request) {
      return requireInstructorOrPlatformAdmin(database, request);
    },
  };
}

export const people = /* @__PURE__ */ createPeople(db);
```

What does this module do?

It handles identifying and validating the person making the request.

It exposes:
- `getPerson`
- `requirePerson`
- `requirePlatformAdmin`
- `requireInstructorOrPlatformAdmin`

Notice something important:

The database is injected through the factory.

This makes the module easier to test.

### B. Course permissions module

```ts
export function createCoursePermissions(database: Db) {
  return {
    decide(person: Person | null, courseRef: CourseRef) {
      return decide(database, person, courseRef);
    },

    getCourseDecisions(request: Request, courseRef: CourseRef) {
      return getCourseDecisions(database, request, courseRef);
    },

    requireCapability(
      request: Request,
      capability: Capability,
      courseRef: CourseRef
    ) {
      return requireCapability(
        database,
        request,
        capability,
        courseRef
      );
    },
  };
}

export const coursePermissions = /* @__PURE__ */ createCoursePermissions(db);
```

This module handles course-specific permissions.

It exposes three main operations:

| Function | Responsibility |
|---|---|
| `decide()` | Determines whether a person has permission |
| `getCourseDecisions()` | Retrieves permission decisions for a request |
| `requireCapability()` | Enforces a required capability |

The key benefit is that callers don't need to understand how the permissions are calculated.

They just use the interface.

---

# 10. How routes use the new module

Previously, individual routes contained permission logic.

Now they call the centralized module.

Example:

```ts
export async function loader({ params, request }: Route.LoaderArgs) {

  const { course } = await coursePermissions.requireCapability(
    request,
    "manage",
    {
      courseId: params.courseId,
      lessonId: params.lessonId
    }
  );

  const lesson = getLessonById(Number(params.lessonId));

}
```

Let's understand the execution.

1. A request reaches the route.
2. The route calls `requireCapability()`.
3. The permissions module identifies the person.
4. It checks whether the person has `manage` capability.
5. It validates the course and lesson relationship.
6. If authorized, it returns the course.
7. Otherwise, access is denied.

The route no longer needs to implement the permission rules itself.

Another example:

```ts
export async function loader({ request }: Route.LoaderArgs) {

  await people.requirePlatformAdmin(request);

  const users = getAllUsers();

  return { users };

}
```

This route simply requires a platform administrator.

The permission implementation is centralized.

---

# 11. Testing the permissions module

The lesson also demonstrates how the module is tested.

Example fixture:

```ts
function owningInstructor(
  country: string | null = null
): Person {
  return {
    id: base.instructor.id,
    role: "instructor",
    country
  };
}
```

This creates a test person representing the instructor who owns a course.

Now consider:

```ts
const decisions = permissions.decide(
  owningInstructor(),
  {
    courseId: base.course.id
  }
);
```

Expected result:

```ts
expect(decisions).toMatchObject({
  found: true,

  view: {
    allowed: true
  },

  take: {
    allowed: false,
    reason: {
      kind: "not-enrolled"
    }
  },

  manage: {
    allowed: true
  }
});
```

This test checks three different capabilities.

| Capability | Expected result |
|---|---|
| View | Allowed |
| Take | Denied |
| Manage | Allowed |

Notice how the test checks actual business behavior.

It doesn't simply verify that a function was called.

This helps avoid tautological tests.

---

# 12. Why this refactoring matters

The lesson ends with three important benefits.

### 1. Deep module

The permissions module hides complex implementation details behind a small interface.

### 2. Enforced boundaries

The application has a clear place for permission-related logic.

Other modules use the public interface rather than independently implementing authorization.

### 3. Better tests

The permissions module can be tested independently.

The tests focus on actual business rules.

The result is a codebase that becomes easier for both developers and AI agents to understand.

Pasted text(20261201-143119).txt

---

# 13. New slash-command learnings

This lesson introduces an important distinction between four slash commands.

| Slash command | Purpose | Output |
|---|---|---|
| `/grill` | Discuss and finalize architecture | Shared design decisions |
| `/to-spec` | Convert decisions into requirements | Specification |
| `/to-tickets` | Break specification into implementable work | Tickets + dependency DAG |
| `/implement-spec` | Execute the implementation | Working code + tests |

There are also two supporting concepts:

| Command/concept | Purpose |
|---|---|
| `/clear` | Start implementation with a clean context |
| `/improve-codebase-architecture` | Identify and improve architectural weaknesses |

### The most important distinction

Don't confuse `/to-spec`, `/to-tickets`, and `/implement-spec`.

Think of them this way:

- **Spec:** What are we building?
- **Tickets:** How do we divide the work?
- **Implement:** Actually build it.

---

# 14. My recommended workflow for real-world projects

Suppose you're refactoring a Spring Boot application with multiple services, Feign clients, repositories, and business logic.

I'd follow this workflow:

```text
PHASE 1: DISCOVERY

/improve-codebase-architecture

Identify:
- Shallow modules
- Duplicate logic
- Tight coupling
- Missing boundaries
- Testing difficulties

          |
          v

PHASE 2: DESIGN

/grill

Discuss:
- Business requirements
- Module responsibilities
- Dependencies
- Public interfaces
- Error handling
- Testing strategy

          |
          v

PHASE 3: DOCUMENTATION

/to-spec

Create:
- Requirements
- Acceptance criteria
- Architecture
- Testing seams
- Edge cases

          |
          v

PHASE 4: TASK BREAKDOWN

/to-tickets

Generate:
- Vertical-slice tickets
- Dependencies
- Execution order
- Parallelizable tasks

          |
          v

PHASE 5: IMPLEMENTATION

/clear

/implement-spec #<issue-number>

          |
          v

PHASE 6: VALIDATION

- Run unit tests
- Run integration tests
- Review architecture
- Check module boundaries
- Review generated code
- Verify acceptance criteria
```

---

# 15. Three important concepts to remember

**1. Design It Twice**

For critical interfaces, ask multiple subagents to produce independent designs. Compare them and combine the best ideas.

**2. Domain Language Before Implementation**

Establish business terminology in the glossary before implementing complex business rules.

**3. Specification-Driven Implementation**

Don't make the implementation agent depend on a long conversation. Give it a finalized specification and well-defined tickets.

These three concepts are particularly useful when working with AI coding agents on large, existing codebases.

**My biggest takeaway from this lesson:** The objective isn't just to make AI generate code faster. It's to improve the architecture so that every future AI agent can make changes with less context, fewer mistakes, and better tests.
