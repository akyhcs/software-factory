# Making Legacy Code Testable — Complete Explanation

This lesson teaches an important software engineering principle:

**How do you make legacy code testable without changing what the application actually does?**

The central idea is to introduce **seams** into existing code so that external dependencies, such as databases and system clocks, can be replaced during testing.

This is particularly important when working with AI coding agents because AI-generated code often puts too much logic into a single function.

Let's understand the lesson step by step.

---

# 1. Understanding the Problem

The application has an Instructor Analytics page.

Its route file is:

```text
app/routes/instructor.analytics.tsx
```

The file is approximately 2,000 lines long.

Inside it, there is a `loader` function containing approximately 300 lines of code.

The loader is responsible for fetching and preparing analytics data.

For example, it might:
- Identify the instructor.
- Fetch instructor information.
- Query courses from the database.
- Fetch student activity.
- Calculate analytics for a particular date range.
- Determine which analytics tab is selected.
- Apply admin-specific permissions.
- Return the final data to the frontend.

The problem is that almost everything happens inside one function.

Conceptually, the code looks like this:

```typescript
export async function loader({ request }) {

    const instructorId = getInstructorId(request);

    // Direct database access
    const instructor = await db.instructor.findUnique({
        where: {
            id: instructorId
        }
    });

    // Read current date directly
    const today = calendarDay(new Date());

    // More database queries
    const courses = await db.course.findMany({
        where: {
            instructorId
        }
    });

    // Analytics calculations
    // More database queries
    // Date calculations
    // Permission checks

    return {
        instructor,
        courses,
        today
    };
}
```

This code might work perfectly in production.

But it is difficult to test.

Why?

Because the function depends on external things that you cannot easily control.

There are two major problems.

---

# 2. Problem One: Direct Database Dependency

Consider:

```typescript
const instructor = await db.instructor.findUnique({
    where: {
        id: instructorId
    }
});
```

Here, the loader directly accesses the global database object.

Suppose you want to test the loader.

You want to verify:

**What happens when an instructor has three courses?**

Ideally, you would provide a test database containing three courses.

But the loader doesn't allow you to provide a database.

It always uses the globally imported `db`.

This creates several problems:

1. Your test might connect to an actual database.
2. You need to prepare database records before running tests.
3. Tests become dependent on database state.
4. Tests become slower.
5. It becomes difficult to simulate unusual scenarios.

For example, consider these test cases:

| Test case | Expected behaviour |
|---|---|
| Instructor has 3 courses | Return 3 courses |
| Instructor has no courses | Return empty array |
| Instructor has 10 students | Calculate analytics for 10 students |
| Database returns an error | Handle the error appropriately |
| Instructor does not exist | Handle missing instructor |

You should be able to test these scenarios without depending on your production database.

### The solution: Dependency Injection

Instead of importing the database directly inside the business logic, pass it as a function parameter.

For example:

```typescript
async function getInstructorAnalytics({
    db,
    instructorId
}) {

    const instructor = await db.instructor.findUnique({
        where: {
            id: instructorId
        }
    });

    return {
        instructor
    };
}
```

Now the database is injectable.

Production code can pass the real database:

```typescript
await getInstructorAnalytics({
    db,
    instructorId: "123"
});
```

Tests can pass a fake database:

```typescript
const fakeDb = {
    instructor: {
        findUnique: async () => ({
            id: "123",
            name: "Test Instructor"
        })
    }
};

await getInstructorAnalytics({
    db: fakeDb,
    instructorId: "123"
});
```

The same business logic works with both databases.

**This is dependency injection.**

---

# 3. Problem Two: Current Date Dependency

Look at this code:

```typescript
const today = calendarDay(new Date());
```

At first glance, there is nothing wrong with it.

But consider what happens when you test it.

Suppose your analytics application calculates the number of courses created during the current month.

Your expected result depends on today's date.

For example:

```typescript
const today = new Date();
```

If you execute the same test tomorrow, the result might change.

This creates a problem called a **non-deterministic test**.

A deterministic test should produce the same result when executed with the same inputs.

### Example

Suppose you want to test analytics for November 2026.

You want the current date to be:

```typescript
November 30, 2026
```

But the actual system date might be December 1, 2026.

Your test cannot reliably control the result because the function reads the system clock directly.

### The solution: Inject the current date

Instead of:

```typescript
const today = calendarDay(new Date());
```

Use:

```typescript
async function getInstructorAnalytics({
    db,
    instructorId,
    now
}) {

    const today = calendarDay(now);

    // Analytics logic
}
```

Now you can control the date.

Production:

```typescript
await getInstructorAnalytics({
    db,
    instructorId: "123",
    now: new Date()
});
```

Test:

```typescript
await getInstructorAnalytics({
    db: fakeDb,
    instructorId: "123",
    now: new Date("2026-11-30T12:00:00Z")
});
```

The test always uses the same date.

This makes the result predictable.

---

# 4. What Are Seams?

This is the most important concept in the lesson.

A **seam** is a place in your code where you can change the behaviour of a dependency without changing the main business logic.

For example:

```typescript
async function getInstructorAnalytics({
    db,
    now
}) {
    // Business logic
}
```

There are two seams:

| Seam | Purpose |
|---|---|
| `db` | Allows you to replace the real database with a test database |
| `now` | Allows you to replace the actual system date with a controlled date |

Think about it this way.

Without seams:

```text
Loader
  |
  |---- Global Database
  |
  |---- System Clock
  |
  |---- Analytics Logic
```

Everything is tightly connected.

With seams:

```text
                 Production
                     |
               Real Database
                     |
                     v
              getInstructorAnalytics
                     ^
                     |
                  Test Code
                     |
               Fake Database


                 Production
                     |
                System Date
                     |
                     v
              getInstructorAnalytics
                     ^
                     |
                  Test Code
                     |
                 Fixed Date
```

The important thing is that the business logic doesn't care whether it receives a real database or a fake database.

It only cares that the dependency provides the operations it needs.

---

# 5. Why Extract the Loader into Another Module?

The lesson recommends creating a separate function, something like:

```typescript
getInstructorAnalytics()
```

Why?

Because the route loader should primarily handle HTTP-related responsibilities.

For example:
- Reading URL parameters.
- Reading request information.
- Identifying the instructor.
- Checking authentication.
- Extracting selected filters.
- Calling the business logic.
- Returning the response.

The actual analytics logic should live somewhere else.

### Before: Everything inside the loader

```text
instructor.analytics.tsx
│
└── loader()
     │
     ├── Authentication
     ├── Read URL parameters
     ├── Database queries
     ├── Date calculations
     ├── Analytics calculations
     ├── Course filtering
     ├── Permission logic
     └── Return response
```

This creates a large, difficult-to-maintain function.

### After: Extract business logic

A better structure:

```text
app/
│
├── routes/
│   │
│   └── instructor.analytics.tsx
│        │
│        └── loader()
│             ├── Read request
│             ├── Extract parameters
│             └── Call getInstructorAnalytics()
│
└── modules/
    │
    └── instructor-analytics/
         │
         └── get-instructor-analytics.server.ts
              │
              ├── Database queries
              ├── Date calculations
              ├── Analytics calculations
              ├── Course filtering
              └── Permission logic
```

The exact folder structure is a design decision. The important thing is separating the responsibilities.

---

# 6. Understanding the Proposed Function Interface

The lesson suggests a function resembling:

```typescript
getInstructorAnalytics({
    db,
    instructorId,
    range,
    tab,
    selectedCourseId,
    isAdmin,
    now
});
```

Let's understand each parameter.

| Parameter | Meaning |
|---|---|
| `db` | Database dependency |
| `instructorId` | Instructor whose analytics we want |
| `range` | Selected analytics date range |
| `tab` | Currently selected analytics tab |
| `selectedCourseId` | Course selected by the user |
| `isAdmin` | Whether the current viewer is an admin |
| `now` | Current date/time |

Notice something important.

Some parameters represent business inputs, while others represent external dependencies.

**External dependencies:**
- `db`
- `now`

**Business inputs:**
- `instructorId`
- `range`
- `tab`
- `selectedCourseId`
- `isAdmin`

This distinction matters when designing testable modules.

The function receives everything it needs rather than secretly obtaining dependencies from global variables.

One caution: this is a proposed interface, not a confirmed specification. The actual loader must be examined to identify every input and dependency before implementing it.

---

# 7. What Does the Final Implementation Look Like?

Here is a simplified example of the intended architecture.

### File 1: `get-instructor-analytics.server.ts`

```typescript
interface GetInstructorAnalyticsParams {
    db: Database;
    instructorId: string;
    range: string;
    tab: string;
    selectedCourseId?: string;
    isAdmin: boolean;
    now: Date;
}

export async function getInstructorAnalytics({
    db,
    instructorId,
    range,
    tab,
    selectedCourseId,
    isAdmin,
    now
}: GetInstructorAnalyticsParams) {

    // 1. Fetch instructor
    const instructor = await db.instructor.findUnique({
        where: {
            id: instructorId
        }
    });

    // 2. Fetch courses
    const courses = await db.course.findMany({
        where: {
            instructorId
        }
    });

    // 3. Calculate date range
    const today = calendarDay(now);

    // 4. Calculate analytics
    // 5. Apply filters
    // 6. Handle admin permissions

    return {
        instructor,
        courses,
        today,
        range,
        tab,
        selectedCourseId,
        isAdmin
    };
}
```

This is illustrative code, not a complete implementation of the lesson's 300-line loader.

### File 2: `instructor.analytics.tsx`

The loader becomes much smaller.

```typescript
export async function loader({ request }) {

    const url = new URL(request.url);

    const instructorId = getInstructorId(request);

    const range = url.searchParams.get("range") ?? "month";

    const tab = url.searchParams.get("tab") ?? "overview";

    const selectedCourseId =
        url.searchParams.get("courseId") ?? undefined;

    const isAdmin = await checkAdmin(request);

    return getInstructorAnalytics({
        db,
        instructorId,
        range,
        tab,
        selectedCourseId,
        isAdmin,
        now: new Date()
    });
}
```

Now the loader handles request-specific work and delegates analytics processing.

---

# 8. How Do You Test the Extracted Module?

Once the business logic is separated, testing becomes easier.

You can create a test file:

```text
get-instructor-analytics.test.ts
```

Consider this example:

```typescript
describe("getInstructorAnalytics", () => {

    it("returns instructor analytics", async () => {

        const fakeDb = {
            instructor: {
                findUnique: async () => ({
                    id: "123",
                    name: "Test Instructor"
                })
            },

            course: {
                findMany: async () => [
                    { id: "1", name: "Java" },
                    { id: "2", name: "Python" }
                ]
            }
        };

        const result = await getInstructorAnalytics({
            db: fakeDb as any,
            instructorId: "123",
            range: "month",
            tab: "overview",
            isAdmin: false,
            now: new Date("2026-11-30T12:00:00Z")
        });

        expect(result.instructor.name)
            .toBe("Test Instructor");

        expect(result.courses.length).toBe(2);

    });

});
```

Again, this is illustrative. Your actual fake database must implement the queries used by the extracted module.

### Important test scenarios

You should aim to cover:

| Scenario | What you verify |
|---|---|
| Instructor exists | Correct instructor returned |
| Instructor doesn't exist | Missing instructor handled |
| No courses | Empty course list |
| Multiple courses | Correct courses returned |
| Different date ranges | Correct analytics period |
| Different tabs | Correct tab-specific data |
| Admin viewer | Admin-specific behaviour |
| Non-admin viewer | Restricted behaviour |
| Selected course | Correct filtering |
| Month boundary | Correct date calculations |

The biggest advantage is that you can now control the inputs.

---

# 9. What Is the Role of `/codebase-design`?

This lesson also teaches how to use an AI coding agent effectively.

Instead of asking:

"Make this loader testable."

The lesson recommends asking the agent to investigate and propose an interface first.

Example:

```text
/codebase-design

Look at app/routes/instructor.analytics.tsx.

The loader is very hard to test because it calls
the database directly and reads the current date itself.

I want to add seams so I can inject a test database
and the current date.

Propose the interface before changing any code.
```

Why is this important?

Because the agent should understand the existing architecture before modifying it.

A good workflow is:

**Step 1: Investigation**

The agent reads the existing loader.

**Step 2: Dependency identification**

It identifies:
- Global database dependency.
- System clock dependency.
- Other hidden dependencies.
- Business logic that can be extracted.

**Step 3: Interface proposal**

It proposes the new function signature.

**Step 4: Human review**

You check whether the proposed interface covers all the actual requirements.

**Step 5: Implementation**

Only after agreeing on the design do you ask the agent to modify the code.

**Step 6: Testing**

The agent writes tests using fake dependencies.

**Step 7: Verification**

Run tests and typecheck.

This is an important distinction between using AI to generate code and using AI to help engineer software.

---

# 10. Connection to Hexagonal Architecture

This lesson is closely related to Hexagonal Architecture, also known as Ports and Adapters Architecture.

The central principle is:

**Business logic should not be tightly coupled to infrastructure.**

Consider the Instructor Analytics example.

The business logic needs database operations, but it shouldn't be responsible for creating or locating the actual database connection.

Instead:

```text
              External World
                    |
          ---------------------
          |                   |
      Real Database       Test Database
          |                   |
          ---------+-----------
                   |
              Database Port
                   |
                   v
          Instructor Analytics
             Business Logic
                   ^
                   |
              Date Input
                   |
          ---------------------
          |                   |
       System Clock        Fixed Date
```

In this example:

- Database access is an external dependency.
- The clock is an external dependency.
- The analytics module contains business logic.
- Dependency injection allows different implementations to be supplied.

You don't necessarily need a complicated interface or a dependency injection framework to achieve this.

Passing dependencies as function arguments is often sufficient.

---

# 11. Connection to SOLID Principles

There are two particularly relevant SOLID principles.

### A. Dependency Inversion Principle (DIP)

High-level business logic should not depend directly on low-level implementation details.

Bad:

```typescript
async function calculateAnalytics() {
    const data = await db.course.findMany();
}
```

Better:

```typescript
async function calculateAnalytics(db) {
    const data = await db.course.findMany();
}
```

The business logic receives its dependency instead of creating or importing it internally.

For a larger system, you might define a formal database interface rather than passing the entire database client.

### B. Single Responsibility Principle (SRP)

A function should have one primary responsibility.

Before:

```typescript
loader()
```

Handles:
- HTTP requests.
- Authentication.
- Database operations.
- Date calculations.
- Analytics calculations.
- Filtering.

After:

```text
loader()
    -> Handles HTTP request orchestration.

getInstructorAnalytics()
    -> Handles analytics business logic.
```

Each component has a clearer responsibility.

---

# 12. What Exactly Should You Learn From This Exercise?

There are five major takeaways.

| Concept | What you should understand |
|---|---|
| Legacy code | Existing code that is difficult to maintain or change |
| Testability | Ability to test functionality in isolation |
| Dependency Injection | Supplying dependencies instead of obtaining them internally |
| Seams | Points where dependencies can be replaced |
| Module Extraction | Moving business logic into an independently testable module |

The most important lesson is that **you don't need to rewrite an entire legacy codebase to make it testable.**

You can incrementally introduce seams and extract responsibilities.

---

# 13. Practical Exercise: How I Would Approach This in a Real Project

Imagine you are working on a Spring Boot application.

You have this service:

```java
@Service
public class AnalyticsService {

    public Analytics getAnalytics() {

        LocalDate today = LocalDate.now();

        List<Course> courses = courseRepository.findAll();

        // 200 lines of analytics calculations

        return new Analytics();
    }
}
```

There are two hidden dependencies:

1. `courseRepository`
2. `LocalDate.now()`

You can introduce the same design:

```java
@Service
public class AnalyticsService {

    private final CourseRepository courseRepository;
    private final Clock clock;

    public AnalyticsService(
        CourseRepository courseRepository,
        Clock clock
    ) {
        this.courseRepository = courseRepository;
        this.clock = clock;
    }

    public Analytics getAnalytics() {

        LocalDate today = LocalDate.now(clock);

        List<Course> courses = courseRepository.findAll();

        // Analytics calculations

        return new Analytics();
    }
}
```

Production configuration:

```java
@Bean
public Clock clock() {
    return Clock.systemDefaultZone();
}
```

Test:

```java
Clock fixedClock = Clock.fixed(
    Instant.parse("2026-11-30T12:00:00Z"),
    ZoneOffset.UTC
);
```

Now your test controls the date.

This is exactly the same principle as the TypeScript lesson.

---

# 14. How This Connects to AI Agentic Engineering

There is a deeper lesson here beyond unit testing.

When an AI agent works on a legacy codebase, it needs to understand the boundaries between:

- Business logic.
- Infrastructure.
- External dependencies.
- Framework-specific code.
- Testable modules.

If everything is tightly coupled, the agent has difficulty making safe changes.

For example, suppose you ask an agent:

"Add a new analytics filter for instructors."

In a tightly coupled 300-line loader, the agent might:
- Modify unrelated database queries.
- Break date calculations.
- Change existing filtering behaviour.
- Introduce regressions.

But after extracting the analytics logic into a module with clear inputs and dependencies, the agent has a smaller and more understandable area to modify.

This connects directly to the earlier lessons on:
- Deep modules.
- Shallow modules.
- Codebase design.
- Code review skills.
- Retrospectives.
- Testing as an agent feedback loop.

**Good architecture makes both humans and AI agents more effective at changing software safely.**

---

## Final Mental Model

Remember this simple transformation:

**Before:**

```text
Business Logic
    |
    ├── Direct Database Access
    ├── Direct System Clock Access
    └── Analytics Calculations
```

**After:**

```text
         Inputs / Dependencies
                  |
                  v
       getInstructorAnalytics()
                  |
          Business Logic
                  |
                  v
             Result
```

The database and date are passed into the function.

The function doesn't care where they came from.

That's what makes the module testable.

### Five interview questions to check your understanding

1. What is a seam in software architecture, and why is it useful?
2. Why is calling `new Date()` directly inside business logic problematic for unit testing?
3. How does dependency injection help make legacy code testable?
4. Why should a route loader delegate business logic to a separate module?
5. How does this approach relate to Hexagonal Architecture and the Dependency Inversion Principle?

**The key takeaway:** Don't start by rewriting legacy code. First identify hidden dependencies, introduce seams, extract business logic, and then write tests around the extracted module.
