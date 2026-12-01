# Searching for Shallow Modules – Complete Explanation

This lesson is particularly important because it introduces a shift in how we use AI coding agents.

Until now, most of the workflows we've discussed have been about **getting a feature implemented, reviewing code, fixing bugs, and improving the implementation.**

This lesson introduces something different:

**Instead of asking the agent to build something, we ask it to inspect the existing codebase and identify architectural improvements.**

This is called strategic codebase improvement.

Let's break it down.

---

# 1. First, understand what a Shallow Module is

A module is a unit of code that provides some functionality.

For example:

```text
app/
 ├── lib/
 │    ├── authentication.ts
 │    ├── access.server.ts
 │    ├── payments.ts
 │    └── notes.ts
```

Each file represents a module.

There are two important concepts:

- Shallow modules
- Deep modules

### Shallow module

A shallow module has a relatively small implementation but doesn't hide much complexity.

For example:

```typescript
function checkUserAccess(userId: number, courseId: number) {
    return database.user.findUnique({
        where: { id: userId }
    });
}
```

Imagine this module is called by 15 different routes.

Each route still needs to:
- Check the user's role.
- Check course ownership.
- Check enrollment.
- Check permissions.

The module isn't providing much value.

It's simply wrapping a small operation.

### Deep module

A deep module hides substantial complexity behind a simple interface.

For example:

```typescript
async function requireCourseAccess(
    request: Request,
    courseId: number
) {
    // Resolve authenticated user
    // Check user role
    // Check enrollment
    // Check course ownership
    // Check purchase
    // Check geographic restrictions
    // Return authorization result
}
```

The caller only needs:

```typescript
await requireCourseAccess(request, courseId);
```

The caller doesn't need to understand all the internal authorization rules.

**That's the fundamental difference.**

| Shallow module | Deep module |
|---|---|
| Small implementation | Potentially complex implementation |
| Provides little abstraction | Hides substantial complexity |
| Callers understand internal details | Callers use a simple interface |
| Complexity spreads across callers | Complexity is localized |
| Often a candidate for deletion or deepening | Usually worth preserving |

---

# 2. What is the deletion test?

This is an important concept from codebase design.

The deletion test asks:

**If we delete this module, where will its complexity go?**

There are two possible outcomes.

### Scenario A: Complexity moves into callers

Suppose we have:

```typescript
// lib/notes.ts

export const MAX_NOTE_LENGTH = 2000;
```

This constant is used by both the frontend and backend.

```typescript
import { MAX_NOTE_LENGTH } from "./notes";
```

Frontend:

```typescript
if (note.length > MAX_NOTE_LENGTH) {
    throw new Error("Note too long");
}
```

Backend:

```typescript
if (note.length > MAX_NOTE_LENGTH) {
    throw new Error("Note too long");
}
```

Now imagine deleting `notes.ts`.

We would need to duplicate the constant:

```typescript
// frontend
const MAX_NOTE_LENGTH = 2000;
```

```typescript
// backend
const MAX_NOTE_LENGTH = 2000;
```

What happens if the requirement changes to 3000?

We must update both locations.

We have increased complexity.

Therefore, this module passes the deletion test: **we should keep it.**

### Scenario B: Complexity disappears

Suppose we have:

```typescript
// lib/helper.ts

export function getUserName(user: User) {
    return user.name;
}
```

The function simply returns an existing property.

If deleting this function means replacing:

```typescript
getUserName(user);
```

with:

```typescript
user.name;
```

Nothing complicated happens.

We haven't lost meaningful abstraction.

This module is a potential deletion candidate.

### Remember this rule

```text
Delete module
      |
      v
Does complexity increase in callers?
      |
   Yes / No
      |
      v
Yes = Keep or deepen the module

No = Consider deleting it
```

One important nuance: a small module isn't automatically shallow. A tiny module can provide a valuable boundary, enforce an invariant, or prevent duplication.

---

# 3. Understanding the /codebase-design command

This is one of the most important practical learnings from this lesson.

The instructor executes:

```text
/codebase-design
```

This is a custom agent skill or slash command.

It is not a built-in programming language feature.

It represents a predefined workflow that teaches the coding agent how to analyze the architecture of a codebase.

The instructor gives this prompt:

```text
/codebase-design Take a look inside the codebase and give me
a few potential candidates of shallow modules that we could
either delete using the deletion test or deepen.

I'm especially interested in the back end of the application
because that's where the most security risk is, and I want
to improve the test coverage over time.
```

Let's understand what makes this prompt effective.

| Prompt instruction | Purpose |
|---|---|
| Take a look inside the codebase | Ask the agent to investigate existing code |
| Find shallow modules | Define the architectural problem |
| Delete or deepen | Define possible solutions |
| Focus on backend | Limit the investigation scope |
| Security risk | Establish business and technical priorities |
| Improve test coverage | Establish a long-term engineering objective |

### Important learning: Context-driven prompting

Compare these two prompts.

**Weak prompt:**

```text
Improve my codebase.
```

**Strong prompt:**

```text
Inspect the backend and identify shallow modules.

Prioritize modules related to authentication and authorization.

Look for duplicated business logic, unnecessary abstractions,
and modules that are difficult to test.

Recommend whether each candidate should be deleted or deepened.

Prioritize improvements that reduce security risks and
make future testing easier.

Do not modify any files. Provide findings and recommendations.
```

The second prompt gives the agent architectural direction.

It tells the agent:
- What to investigate.
- Where to investigate.
- What problems to identify.
- What outcome we want.
- What constraints to follow.

**New learning: A good coding agent prompt communicates engineering intent, not just coding instructions.**

---

# 4. Candidate 1: The Mega File

The agent identifies:

```text
app/routes/courses.$slug.lessons.$lessonId.tsx
```

This is a large route file containing multiple responsibilities.

The instructor identifies several problems.

### Problem 1: Too many responsibilities

The route handles:
- Request processing.
- Quiz submission.
- Answer collection.
- Quiz scoring.
- Access validation.
- Result generation.

Ideally, a route should primarily coordinate application operations rather than contain all the business logic.

### Problem 2: Using any types

Example:

```typescript
function computeResult(
    userId: any,
    quizId: any,
    selectedAnswers: any
): any {
    // ...
}
```

Why is this problematic?

TypeScript's purpose is to catch incorrect types before runtime.

But `any` disables much of that protection.

A better implementation:

```typescript
type SelectedAnswer = {
    questionId: number;
    answerId: number;
};

type QuizResult = {
    score: number;
    totalQuestions: number;
    passed: boolean;
};

function computeResult(
    userId: number,
    quizId: number,
    selectedAnswers: SelectedAnswer[]
): QuizResult {
    // ...
}
```

Now TypeScript can identify many incorrect usages.

### Problem 3: Security vulnerability

This is the most important finding.

Consider:

```typescript
if (intent === "submit-quiz") {
    const quizId = Number(formData.get("quizId"));

    const result = computeResult(
        currentUserId,
        quizId,
        selectedAnswers
    );

    return { quizResult: result };
}
```

The code checks whether someone is authenticated.

But it doesn't verify whether that person is authorized to access the quiz.

These are two different concepts.

| Authentication | Authorization |
|---|---|
| Who are you? | What are you allowed to do? |
| Verifies identity | Verifies permissions |
| Is the user signed in? | Can this user access this quiz? |

For example:

A student is logged in.

They manually modify the request and submit another student's quiz ID.

If the backend doesn't check authorization, the student might access content they shouldn't.

This is an example of a broken access control vulnerability.

### Recommended solution: Deepen the module

The instructor recommends extracting the business logic into a dedicated module.

For example:

```typescript
async function submitQuizAttempt(
    userId: number,
    quizId: number,
    selectedAnswers: SelectedAnswer[]
) {
    // Validate quiz
    // Validate user permissions
    // Validate submitted answers
    // Calculate score
    // Persist quiz attempt
    // Return result
}
```

Then the route becomes:

```typescript
if (intent === "submit-quiz") {

    await requireContentAccess(request, courseId);

    const result = await submitQuizAttempt(
        currentUserId,
        quizId,
        selectedAnswers
    );

    return { quizResult: result };
}
```

Now the route is simpler.

The business logic lives in a dedicated module.

**Architectural principle: Keep route handlers thin and business logic centralized.**

One additional security consideration: authorization should be enforced inside the trusted backend operation too, or the operation should only be callable through an interface that guarantees authorization. Otherwise, another caller might bypass the route-level check.

---

# 5. Candidate 2: access.server.ts

This is arguably the most important part of the lesson.

The agent identifies:

```text
app/lib/access.server.ts
```

This module handles access control.

However, despite its importance, it has no dedicated test file.

There are three major problems.

### Problem 1: Too many dependencies

Consider:

```typescript
export async function getAccess(
    request: Request,
    courseId: number
): Promise<Access> {

    const userId = await getCurrentUserId(request);

    if (!userId) return SIGNED_OUT;

    const user = getUserById(userId);

    // More authorization logic

    const currentCountry = await resolveCountry(request);

    // More authorization logic
}
```

Notice its dependencies:

1. HTTP Request.
2. Session management.
3. Database.
4. Country resolution.

This creates testing difficulties.

Why?

Because testing `getAccess()` requires setting up several external dependencies.

For example:

- Mocking the session.
- Mocking the database.
- Mocking country resolution.
- Constructing HTTP requests.

This makes unit testing more complicated.

### Problem 2: Business logic is duplicated

The agent discovers that instructor routes implement their own authorization logic.

Example:

```typescript
const currentUserId = await getCurrentUserId(request);

if (!currentUserId) {
    throw data("Unauthorized", { status: 401 });
}

const user = getUserById(currentUserId);

if (
    !user ||
    (user.role !== UserRole.Instructor &&
     user.role !== UserRole.Admin)
) {
    throw data("Forbidden", { status: 403 });
}
```

Another route repeats practically the same logic.

Imagine 20 routes doing this.

Now suppose the authorization policy changes.

Previously:

```text
Instructor OR Admin
```

New requirement:

```text
Instructor OR Admin OR CourseManager
```

We need to find every route containing the old authorization logic.

If we miss one, the application behaves inconsistently.

This is called **poor locality of change**.

### What is locality of change?

Locality of change means that when a requirement changes, we should ideally need to modify only one place.

Bad architecture:

```text
Route 1 → Authorization logic
Route 2 → Authorization logic
Route 3 → Authorization logic
Route 4 → Authorization logic
Route 5 → Authorization logic
```

Good architecture:

```text
              Authorization Module
                      |
          -------------------------
          |       |       |       |
        Route 1 Route 2 Route 3 Route 4
```

The business rules are centralized.

The routes reuse them.

This makes the system easier to maintain and test.

---

# 6. Understanding the recommended deepening: Pure Core + Thin Adapter

This is an especially valuable software architecture concept.

The instructor recommends splitting `getAccess()` into two parts.

**1. Thin adapter**

**2. Core business logic**

Let's understand why.

### Existing implementation

```typescript
async function getAccess(
    request: Request,
    courseId: number
) {
    const userId = await getCurrentUserId(request);

    const user = getUserById(userId);

    const currentCountry = await resolveCountry(request);

    // Authorization rules
}
```

The function mixes infrastructure operations with business rules.

### Proposed implementation

The instructor suggests:

```typescript
resolveAccess(
    db,
    userId,
    courseId,
    currentCountry
)
```

Notice the difference.

Instead of reading the session, accessing the database globally, and resolving the country internally, the function receives the information it needs.

This is called dependency injection.

The architecture becomes:

```text
             HTTP Request
                  |
                  v
          Thin Adapter Layer
                  |
          -------------------
          |        |        |
       Session   Country   Database
       Service   Service   Access
          |        |        |
          -------------------
                  |
                  v
           resolveAccess()
                  |
                  v
          Authorization Result
```

### Why is this better?

Consider testing.

Previously:

```typescript
test("should allow enrolled user", async () => {

    // Mock request
    // Mock session
    // Mock database
    // Mock country resolver

});
```

With the new core:

```typescript
test("should allow enrolled user", () => {

    const result = resolveAccess(
        mockDb,
        101,
        500,
        "IN"
    );

    expect(result.allowed).toBe(true);
});
```

The core function can be tested without an actual HTTP request or live database.

This makes it much easier to write comprehensive unit tests.

### Important distinction

The core function should contain the actual authorization rules.

The adapter should handle infrastructure concerns.

| Thin adapter | Core |
|---|---|
| Reads session | Evaluates permissions |
| Resolves country | Checks access rules |
| Obtains database dependencies | Applies business rules |
| Handles HTTP integration | Returns authorization decision |

This architectural approach is closely related to:

- Hexagonal Architecture.
- Clean Architecture.
- Functional Core, Imperative Shell.
- Dependency Injection.

---

# 7. Small modules that should NOT be deleted

The instructor also highlights an important mistake.

Developers sometimes assume that smaller modules are automatically unnecessary.

Consider:

```typescript
// lib/notes.ts

export const MAX_NOTE_LENGTH = 2000;
```

It is only one line.

But it provides a shared business rule.

Both frontend and backend depend on it.

Deleting it would introduce duplication.

Therefore:

**Module size does not determine module quality. The value of the abstraction matters.**

A 5-line module can be valuable.

A 500-line module can be poorly designed.

---

# 8. Understanding the suggested order of fixes

The agent doesn't just identify problems.

It also recommends an implementation order.

The instructor shares three priorities:

| Priority | Task | Reason |
|---|---|---|
| 1 | Quiz ordering and progress | Address specific implementation problems |
| 2 | Access core | Biggest opportunity to improve security testing |
| 3 | Move instructor routes onto access core | Eliminate duplicated authorization logic |

Why does sequencing matter?

Because architectural improvements have dependencies.

For example, migrating instructor routes to the new access module before stabilizing that module could create unnecessary rework.

A better sequence is:

```text
Identify problems
      |
      v
Design the shared access core
      |
      v
Implement and test the core
      |
      v
Migrate existing routes
      |
      v
Remove duplicated logic
      |
      v
Run regression tests
```

This is strategic planning rather than immediately changing code.

---

# 9. Strategic vs Tactical Engineering

This is the biggest conceptual takeaway from the entire lesson.

The instructor introduces this comparison:

| Dimension | Strategic | Tactical |
|---|---|---|
| Goal | Improve codebase health | Complete a task |
| Perspective | Long-term | Short-term |
| Focus | Architecture | Implementation |
| Question | What should we improve? | How do we implement it? |
| Responsibility | General | Sergeant |

### Tactical example

You ask the coding agent:

```text
Implement a quiz submission feature.
```

The agent implements the feature.

It focuses on making the requested functionality work.

### Strategic example

You ask:

```text
Inspect the quiz submission architecture.

Identify duplicated business logic,
security vulnerabilities, shallow modules,
and testing difficulties.

Recommend architectural improvements.
```

The agent examines the codebase and identifies long-term problems.

The important difference:

**Strategic engineering determines what should change. Tactical engineering executes the change.**

Both are necessary.

A codebase can have working features but still have poor architecture.

---

# 10. New AI Coding Concepts Learned in This Lesson

Here are the concepts worth adding to your AI coding engineering knowledge.

| Concept | What you learned |
|---|---|
| Shallow module | A module that provides little abstraction relative to its interface |
| Deep module | A module that hides significant complexity behind a simple interface |
| Deletion test | Determine whether removing a module increases complexity elsewhere |
| Locality of change | Keep related business rules centralized |
| Business logic extraction | Move business operations out of route handlers |
| Dependency injection | Pass dependencies instead of accessing globals internally |
| Thin adapter | Handle infrastructure and external interactions |
| Core function | Contain the actual business rules |
| Testability | Design modules so they can be tested independently |
| Authorization | Verify what an authenticated user is permitted to do |
| Strategic engineering | Improve the long-term health of the codebase |
| Tactical engineering | Implement immediate requirements |

---

# 11. How this connects to your previous AI Hero lessons

This is where the lessons start connecting into a larger engineering workflow.

Based on the concepts covered in your previous lessons:

| Previous lesson | Purpose | How it connects |
|---|---|---|
| `/codebase-design` | Understand and improve architecture | Finds shallow modules |
| `/code-review` | Identify implementation problems | Reviews proposed changes |
| `/pr` | Prepare a pull request | Documents architectural changes |
| `/retro` | Learn from completed work | Captures lessons in coding standards |
| Specification workflow | Define expected behavior | Ensures architectural changes preserve requirements |

Think of the complete workflow:

```text
             STRATEGIC ENGINEERING
                      |
                      v
               /codebase-design
                      |
                      v
             Identify architectural
                  weaknesses
                      |
                      v
              Create specifications
                      |
                      v
             TACTICAL ENGINEERING
                      |
                      v
             Implement improvements
                      |
                      v
                /code-review
                      |
                      v
                  /pr
                      |
                      v
              Merge improvements
                      |
                      v
                  /retro
                      |
                      v
            Improve coding standards
```

This is a much more mature approach than simply asking an AI agent to implement features.

---

# 12. Practical Exercise: Apply This to a Spring Boot Backend

Let's connect this lesson to a backend architecture similar to the Spring Boot systems you've been exploring.

Imagine this structure:

```text
src/main/java/com/example/
    controller/
        UserController.java
        OrderController.java
        PaymentController.java

    service/
        UserService.java
        OrderService.java
        PaymentService.java

    repository/
        UserRepository.java
        OrderRepository.java
        PaymentRepository.java
```

Suppose every controller independently implements:

- JWT validation.
- User role validation.
- Resource ownership validation.
- Permission validation.

This is a potential shallow-module or missing-abstraction problem.

You could ask your coding agent:

```text
/codebase-design

Analyze the backend architecture.

Identify shallow modules and duplicated business logic.

Pay particular attention to:

1. Authentication and authorization.
2. Database access patterns.
3. Transaction management.
4. Error handling.
5. External API integrations.
6. Testability.

For every candidate:

- Identify the existing implementation.
- Explain why it is shallow.
- Apply the deletion test.
- Recommend whether to delete or deepen it.
- Suggest a better module interface.
- Explain how the change improves unit testing.
- Identify potential security implications.

Do not modify any files.

Provide a prioritized architectural improvement plan.
```

This is the type of prompt you can use when analyzing a real production backend.

---

## Final Takeaways: What you should remember

There are five particularly important lessons here.

**1. Don't judge modules by size.**

Judge them by how much complexity they hide and whether they provide a useful abstraction.

**2. Use the deletion test.**

If deleting a module pushes complexity into multiple callers, it probably deserves to exist.

**3. Centralize security-related business rules.**

Authentication and authorization should not be independently reimplemented across multiple routes.

**4. Separate infrastructure from business logic.**

Thin adapters + independently testable core functions make code easier to maintain.

**5. Use AI agents strategically, not just tactically.**

Don't only ask agents to build features. Ask them to inspect, identify architectural weaknesses, and recommend improvements.

### My most important observation

The biggest shift in this lesson is the role of the AI coding agent.

Previously:

```text
Human decides what to build
          |
          v
AI implements it
```

Now:

```text
Human defines architectural goals
          |
          v
AI investigates the codebase
          |
          v
AI identifies weaknesses
          |
          v
AI recommends improvements
          |
          v
Human evaluates priorities
          |
          v
AI implements approved changes
```

**You are moving from using AI as a code generator to using AI as an engineering partner that helps you reason about the architecture of an entire codebase.**
