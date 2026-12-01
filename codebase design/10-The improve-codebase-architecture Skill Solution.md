# The `/improve-codebase-architecture` Skill Solution — Complete Explanation

This lesson is about using an AI coding agent to **identify architectural weaknesses in an existing codebase and propose ways to improve its architecture without immediately changing the code.**

The most important takeaway:

> Instead of asking an AI agent to refactor code directly, first ask it to understand the architecture, identify shallow modules, find duplication, and propose deeper modules.

Let's break down the lesson and the new concepts.

---

# 1. What is `/improve-codebase-architecture`?

It is a custom slash command (skill) that asks the agent to:

1. Explore the existing codebase.
2. Identify architectural problems.
3. Find shallow modules.
4. Find duplicated business logic.
5. Identify opportunities to create deep modules.
6. Evaluate locality and leverage.
7. Generate an architecture improvement report.
8. Recommend which improvements should be implemented first.

An important distinction:

**It is an analysis skill, not an implementation skill.**

Running it does not automatically modify your codebase.

### Example

The developer executes:

```text
/improve-codebase-architecture
```

Or provides additional context:

```text
/improve-codebase-architecture I think our
access.server.ts file is getting a little bit
out of control and is a good candidate for deepening.
```

The first approach lets the agent independently explore the codebase.

The second approach directs its attention towards a particular file.

### When should you use each?

| Situation | Approach |
|---|---|
| You don't know where architectural problems exist | Run without a prompt |
| You identified a problematic file | Mention the file |
| You noticed duplication during code review | Mention the duplicated functionality |
| You want to improve a particular domain | Mention the domain |

**My recommendation:** Start without a prompt when working on an unfamiliar codebase. You may discover architectural problems you weren't aware of.

---

# 2. Why does it invoke `/codebase-design`?

One interesting observation in the lesson is that the agent invokes another skill:

```text
/codebase-design
```

Why?

Because `/improve-codebase-architecture` needs to understand the principles of good software architecture before evaluating the codebase.

Think of it this way:

| Skill | Responsibility |
|---|---|
| `/improve-codebase-architecture` | Find architectural improvement opportunities |
| `/codebase-design` | Understand and apply codebase design principles |

The second skill provides the architectural vocabulary and principles needed by the first.

For example:

- Deep modules
- Shallow modules
- Module boundaries
- Locality
- Leverage
- Encapsulation
- Dependency management

This is an example of **skill composition**.

One skill can invoke another skill to accomplish a more specialized task.

### New learning: Skill composition

Instead of building one massive skill containing every instruction, we can create smaller, specialized skills.

For example:

```text
/improve-codebase-architecture
          |
          v
     /codebase-design
          |
          v
    Analyze codebase
          |
          v
  Generate architecture report
```

This makes skills reusable and easier to maintain.

---

# 3. Understanding the architecture report

The agent generates an HTML report called:

**Deepening Course Access**

The report contains several architectural problems.

Let's understand the statistics.

| Metric | Value | What it indicates |
|---|---:|---|
| Routes importing `access.server` | 4 | Only four routes use the existing access module |
| Routes reimplementing access | ~25 | Access logic is duplicated |
| Copies of `getUserById` | 15 | User retrieval logic is duplicated |
| Tests on `access.server` | 0 | Existing module has no direct test coverage |

These statistics reveal something important.

The codebase has an access module, but most routes don't use it.

Instead, they implement their own authorization logic.

This creates architectural inconsistency.

### Why is this dangerous?

Imagine 25 routes independently implementing course access.

Initially, the rules might look identical.

But later, the business introduces a new rule:

```text
Only enrolled students and course instructors
can access course lessons.
```

Now developers need to update 25 different locations.

What happens if they update only 23?

Two routes will have outdated authorization logic.

This is an example of **scattered business logic**.

The solution is to centralize the decision inside a well-designed module.

---

# 4. Candidate 1: Pull per-course access into one deep module

This is the most important architectural improvement in the lesson.

### Existing architecture

Imagine the following structure:

```text
                  Routes
                    |
       +------------+------------+
       |            |            |
    Route A      Route B      Route C
       |            |            |
   DB queries   DB queries   DB queries
       |            |            |
   Access rule  Access rule  Access rule
       |            |            |
   User lookup  User lookup  User lookup
```

Every route independently determines whether someone can access a course.

Problems:

- Duplicated database queries.
- Duplicated user lookup.
- Duplicated authorization rules.
- Different implementations of the same business logic.
- Difficult testing.

### Proposed architecture

```text
                 Routes
                    |
       +------------+------------+
       |            |            |
    Route A      Route B      Route C
       |            |            |
       +------------+------------+
                    |
                    v
             Course Access
                Module
                    |
                    v
                Database
```

Now every route delegates the access decision to one module.

For example:

```typescript
const access = await courseAccess.canAccessCourse({
  userId,
  courseId,
});
```

The module handles the internal complexity.

The caller doesn't need to know:

- How the user is retrieved.
- How enrollment is checked.
- How instructor permissions work.
- How course visibility is determined.
- What database queries are required.

### What makes this a deep module?

A deep module has:

- A simple public interface.
- Complex internal implementation.
- Strong encapsulation.
- High functionality relative to its interface complexity.

The caller only needs to understand:

```typescript
canAccessCourse()
```

It doesn't need to understand the internal authorization implementation.

**This is abstraction done correctly.**

### Important concept: Dependency injection

The lesson proposes injecting the database into the module.

Example:

```typescript
export const createCourseAccess = (db: Database) => {

  return {
    async canAccessCourse(userId, courseId) {

      // Database queries
      // Enrollment validation
      // Instructor permission checks

    }
  };

};
```

Usage:

```typescript
const courseAccess = createCourseAccess(db);

const result = await courseAccess.canAccessCourse(
  userId,
  courseId
);
```

Why inject the database?

Because the module shouldn't be tightly coupled to a global database instance.

We can provide different database implementations for different environments.

For example:

| Environment | Database dependency |
|---|---|
| Production | Actual database |
| Unit testing | Test database |
| Integration testing | Test database |

The lesson specifically mentions `createTestDb`.

This allows us to test the module without depending on production data.

### Architectural benefits

**Locality**

All course access rules live in one place.

**Leverage**

Multiple routes benefit from the same implementation.

**Consistency**

All callers follow identical authorization rules.

**Testability**

The module can be tested independently.

---

# 5. Candidate 2: Separate "who is asking" from "what may they do"

This is another extremely important architectural concept.

The lesson identifies two different responsibilities:

1. Authentication: Who is making the request?
2. Authorization: What is that person allowed to do?

These are different concerns.

### Existing implementation

Every route receives the HTTP request.

```typescript
async function loader({ request }) {

  const userId = getCurrentUserId(request);

  if (!userId) {
    throw new Response("Unauthorized", {
      status: 401
    });
  }

  const user = await getUserById(userId);

  // Check user permissions

}
```

The problem is that every route repeats this logic.

The lesson identifies:

- 18 different 401 throws.
- Four different error messages.
- Repeated cookie extraction.
- Repeated user lookup.
- Repeated role validation.

### Proposed implementation: Viewer abstraction

Create a module that converts an HTTP request into a viewer.

```typescript
const viewer = await getViewerFromRequest(request);
```

The viewer represents the person making the request.

For example:

```typescript
type Viewer = {
  id: string;
  email: string;
  role: string;
};
```

Now the application can operate using the viewer instead of repeatedly processing the HTTP request.

Example:

```typescript
const viewer = await getViewerFromRequest(request);

const result = await courseAccess.canAccessCourse({
  viewer,
  courseId
});
```

Architecture:

```text
         HTTP Request
               |
               v
       Viewer Resolver
               |
               v
             Viewer
               |
               v
       Course Access Module
               |
               v
       Authorization Result
```

### Why is this better?

Because it separates infrastructure concerns from business logic.

The HTTP request is an infrastructure-level concept.

The viewer is an application-level concept.

The course access module doesn't need to understand cookies, sessions or HTTP requests.

It only needs to understand who is asking.

### Important distinction

| Authentication | Authorization |
|---|---|
| Who are you? | What can you access? |
| Identifies the user | Determines permissions |
| Reads session/cookie/token | Evaluates business rules |
| Produces viewer/identity | Produces access decision |

**Remember:** Authentication establishes identity. Authorization evaluates permissions.

---

# 6. Candidate 3: Name and unify the purchase country rule

This candidate addresses duplicated business rules.

The example involves PPP.

PPP stands for Purchasing Power Parity.

In this application, purchase country affects pricing calculations.

### Existing problem

Imagine three different places calculate purchasing power parity:

```typescript
// Route A
if (country === "IN") {
  multiplier = 0.4;
}

// Route B
if (country === "IN") {
  multiplier = 0.4;
} else {
  multiplier = 1;
}

// Route C
if (country === "IN") {
  multiplier = 0.4;
} else if (country === "US") {
  multiplier = 1;
}
```

Notice that the rules are slightly different.

Unknown countries are handled inconsistently.

This can lead to pricing inconsistencies.

### Proposed solution

Create a single function:

```typescript
function getPurchaseCountryMultiplier(country: string) {

  // Centralized country and PPP rules

}
```

Every route calls this function.

```typescript
const multiplier =
  getPurchaseCountryMultiplier(country);
```

Now there is one source of truth.

### New architectural learning: Domain language

The lesson also points out that the glossary doesn't have a name for the PPP rule.

This is important.

A business rule should have a meaningful name.

For example:

```text
PurchaseCountryPricingPolicy
```

This name communicates the responsibility.

Without meaningful names, developers repeatedly rediscover what a particular block of code means.

A good domain model gives business concepts explicit names.

---

# 7. Candidate 4: Why skip speculative improvements?

The agent also identifies another potential improvement involving team admin.

However, it marks the recommendation as speculative.

The instructor decides to skip it.

This demonstrates an important principle:

**Not every architectural improvement suggested by AI should be implemented.**

Some suggestions might:

- Solve a problem that doesn't actually exist.
- Introduce unnecessary abstraction.
- Increase complexity.
- Create additional maintenance overhead.

A good developer evaluates architectural recommendations based on evidence.

Don't refactor simply because an AI agent suggests doing so.

---

# 8. Understanding Locality and Leverage

These two concepts are central to the lesson.

### Locality

Locality means related business logic should be located together.

For example:

Bad:

```text
Route A -> Access logic A
Route B -> Access logic B
Route C -> Access logic C
Route D -> Access logic D
```

Good:

```text
Route A \
Route B  \
Route C   ---> CourseAccessModule
Route D  /
```

When a business rule changes, developers know exactly where to look.

### Leverage

Leverage means one implementation provides benefits to multiple callers.

For example:

Suppose 15 routes use one module.

If we improve that module:

- All 15 routes benefit.
- We fix bugs in one place.
- We improve performance centrally.
- We improve test coverage centrally.

| Concept | Main question |
|---|---|
| Locality | Is related logic located together? |
| Leverage | How many callers benefit from one improvement? |

A good deep module generally provides both.

---

# 9. Why does the instructor choose candidates 1, 2 and 3?

The architecture report provides multiple recommendations.

The instructor selects:

```text
I'd like to explore one, two, and three.
```

Notice that the agent doesn't immediately implement them.

Instead, it starts a grilling session.

### What is grilling?

Grilling is a process where the agent asks questions to clarify requirements and explore architectural decisions.

For example:

- Should instructors have access to unpublished courses?
- Can enrolled students access archived lessons?
- What happens if the viewer is anonymous?
- Should administrators bypass course-level permissions?
- What should happen when the country is unknown?

These questions help identify edge cases.

Why is this important?

Because architectural refactoring can change existing business behavior unintentionally.

Before implementation, we need to understand the expected behavior.

---

# 10. Where does this fit into the overall AI coding workflow?

This is probably the most important part of the lesson.

The instructor connects architecture improvement with the workflow taught in earlier lessons.

The complete workflow:

```text
       Existing Codebase
               |
               v
/improve-codebase-architecture
               |
               v
      Architecture Report
               |
               v
       Select Candidates
               |
               v
            Grilling
               |
               v
          Domain Modeling
               |
               v
            /to-spec
               |
               v
          Specification
               |
               v
           /to-tickets
               |
               v
         Implementation Tasks
               |
               v
        /implement-spec
               |
               v
         Implement Changes
               |
               v
          /review-pr
               |
               v
          /retro
```

Let's understand each stage.

| Slash command | Purpose |
|---|---|
| `/improve-codebase-architecture` | Identify architectural weaknesses |
| `/codebase-design` | Apply codebase design principles |
| Grilling | Clarify requirements and edge cases |
| `/to-spec` | Convert decisions into a specification |
| `/to-tickets` | Break the specification into smaller tasks |
| `/implement-spec` | Implement the specification |
| `/review-pr` | Review implementation |
| `/retro` | Identify lessons and improve development standards |

### Why use specs and tickets for refactoring?

The instructor mentions that refactoring is token hungry.

Large refactoring tasks involve:

- Multiple files.
- Multiple modules.
- Dependency changes.
- Existing tests.
- New tests.
- Potential regressions.
- Business logic preservation.

Giving the agent one enormous implementation instruction can lead to inconsistent changes.

Instead, create a specification and divide the work into smaller tickets.

For example:

**Specification: Course Access Architecture**

Ticket 1: Create the course access module.

Ticket 2: Implement the viewer resolver.

Ticket 3: Migrate lesson routes.

Ticket 4: Migrate instructor routes.

Ticket 5: Centralize purchase country rules.

Ticket 6: Add unit and integration tests.

Ticket 7: Remove duplicated implementations.

This makes the implementation easier to control and review.

---

# 11. New concepts you should remember from this lesson

Here is the consolidated learning.

| Concept | What you learned |
|---|---|
| Skill composition | One skill can invoke another skill |
| Architecture analysis | Analyze before modifying code |
| Shallow module | A module with insufficient functionality behind its interface |
| Deep module | A simple interface that encapsulates substantial functionality |
| Encapsulation | Hide internal implementation details |
| Dependency injection | Pass dependencies instead of relying on global instances |
| Authentication | Identify who is making a request |
| Authorization | Determine what the user can access |
| Viewer abstraction | Represent the authenticated requester independently of HTTP |
| Locality | Keep related business logic together |
| Leverage | One improvement benefits multiple callers |
| Domain language | Give business rules explicit, meaningful names |
| Grilling | Clarify architectural decisions and edge cases |
| Spec-driven refactoring | Define expected changes before implementation |
| Ticket decomposition | Break large refactors into manageable tasks |

---

# 12. Practical application: How I would use this in a real Java Spring Boot project

Let's translate the lesson into your Java/Spring Boot environment.

Imagine you have:

```text
src/main/java/com/example
    controller/
        UserController.java
        CourseController.java
        AdminController.java

    service/
        UserService.java
        CourseService.java
        AdminService.java

    repository/
        UserRepository.java
        CourseRepository.java
```

Suppose all three services independently implement permission checks.

### Existing architecture

```text
UserController
      |
      v
UserService
      |
      v
Permission Logic A


CourseController
      |
      v
CourseService
      |
      v
Permission Logic B


AdminController
      |
      v
AdminService
      |
      v
Permission Logic C
```

### Improved architecture

```text
       Controllers
            |
            v
       Application Services
            |
            v
      AuthorizationService
            |
            v
       UserRepository
       CourseRepository
```

Example:

```java
@Service
public class CourseAccessService {

    private final CourseRepository courseRepository;

    public CourseAccessService(
        CourseRepository courseRepository
    ) {
        this.courseRepository = courseRepository;
    }

    public boolean canAccessCourse(
        Long userId,
        Long courseId
    ) {

        // Centralized authorization rules

        return true;
    }
}
```

All services use the same authorization service.

This is the same architectural principle demonstrated in the lesson.

You can also apply it to your Spring Boot integrations:

- OAuth token management.
- Feign client authentication.
- DocuSign event processing.
- Azure Service Bus message handling.
- Retry and failure management.
- Database synchronization.

For example, instead of having every Feign client independently handle OAuth token acquisition, create a reusable authentication component with a clear interface.

---

# 13. Practical exercise: Try this on your own codebase

I recommend trying this workflow on an actual project.

**Step 1 — Architecture analysis**

```text
/improve-codebase-architecture
```

Let the agent explore the codebase without giving it a specific file.

**Step 2 — Select candidates**

Choose the three strongest recommendations.

**Step 3 — Grill the agent**

```text
I'd like to explore candidates 1, 2, and 3.

Investigate the existing implementations, identify edge cases,
and explain the proposed module boundaries.
Do not modify any code.
```

**Step 4 — Create specification**

```text
/to-spec

Create a specification for the selected architecture
improvements.

Preserve existing business behavior and include
testing requirements.
```

**Step 5 — Generate tickets**

```text
/to-tickets
```

**Step 6 — Implement**

```text
/implement-spec
```

**Step 7 — Review**

```text
/review-pr
```

---

## Final takeaway

The biggest learning from this lesson is a shift in how you approach AI-assisted development.

Traditional approach:

```text
Find bad code
    |
    v
Ask AI to refactor
    |
    v
Hope the architecture improves
```

Better approach:

```text
Analyze architecture
       |
       v
Identify architectural problems
       |
       v
Evaluate improvement opportunities
       |
       v
Explore and clarify decisions
       |
       v
Write specification
       |
       v
Break into tickets
       |
       v
Implement and review
```

**The objective isn't simply to make code cleaner. It's to create an architecture that makes future changes easier, safer, and more predictable — both for developers and AI coding agents.**
