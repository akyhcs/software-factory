# Making Legacy Code Testable – Complete Explanation

This lesson demonstrates an important software engineering principle:

**You don't necessarily need to rewrite legacy code to make it testable. You need to change how the code is structured so that its dependencies and business logic can be controlled independently.**

The author takes a large, difficult-to-test React Router loader and transforms it into a **deep, independently testable module** using dependency injection, seams, interface design, and automated tests.

Let's understand the entire lesson step by step.

---

# 1. Understanding the original problem

Imagine an application has an Instructor Analytics page.

When an instructor opens the page, the backend needs to:

1. Identify the logged-in user.
2. Check whether the user is an instructor or admin.
3. Fetch instructor information.
4. Fetch course information.
5. Fetch student purchases.
6. Calculate revenue.
7. Apply date filters.
8. Calculate analytics.
9. Return the result to the frontend.

Initially, all this logic exists inside one loader.

```ts
export async function loader({ request, url }: Route.LoaderArgs) {

    const viewer = await requireInstructorOrAdmin(request);

    const instructorId = url.searchParams.get("instructor");

    const startDate = new Date();
    const endDate = new Date();

    const courses = await db.course.findMany();

    const purchases = await db.purchase.findMany();

    // Business logic

    // Revenue calculation

    // Date filtering

    // Student calculations

    // Return analytics
}
```

This looks manageable initially, but imagine the actual implementation has 290 lines of loader logic and another 600 lines of helper functions.

Now we have three major problems.

### Problem 1: Global database dependency

```ts
const courses = await db.course.findMany();
```

The function directly accesses a global database object.

Why is this problematic?

Suppose we want to test revenue calculations.

We don't want our test to connect to the actual production database.

We want to provide a controlled database containing test records.

But because the function accesses a global variable, controlling the database dependency becomes difficult.

### Problem 2: Direct clock dependency

Consider:

```ts
const today = new Date();
```

Imagine testing analytics for November 2026.

If the function directly reads the system clock, the output depends on when the test runs.

For example:

- Test execution on November 1.
- Test execution on November 30.

The same input data might produce different results.

This makes tests unpredictable.

### Problem 3: Business logic mixed with request handling

The loader performs two different responsibilities:

**Request handling:**
- Authenticate the user.
- Read URL parameters.
- Validate access.

**Business logic:**
- Calculate revenue.
- Filter purchases.
- Calculate analytics.
- Apply instructor ownership rules.

These responsibilities are mixed together.

This makes the loader difficult to understand, maintain, and test.

---

# 2. What is a seam?

This is one of the most important concepts in the lesson.

A **seam is a place in your code where you can change the behavior of a dependency without changing the underlying logic.**

For example:

Original implementation:

```ts
function calculateRevenue() {
    const purchases = db.purchase.findMany();

    return purchases.reduce(
        (total, purchase) => total + purchase.amount,
        0
    );
}
```

The function is tightly coupled to the global database.

Now introduce a seam:

```ts
function calculateRevenue(db: Database) {

    const purchases = db.purchase.findMany();

    return purchases.reduce(
        (total, purchase) => total + purchase.amount,
        0
    );
}
```

Now the database is supplied from outside.

Production:

```ts
calculateRevenue(productionDb);
```

Testing:

```ts
calculateRevenue(testDb);
```

The business logic remains identical.

Only the dependency changes.

### Three important seams in this lesson

| Dependency | Original problem | Solution |
|---|---|---|
| Database | Global database access | Pass database as argument |
| Clock | Direct `new Date()` calls | Pass `now` as argument |
| Request parameters | Direct request handling mixed with logic | Pass `URLSearchParams` as argument |

The objective is to make external dependencies controllable.

---

# 3. Using the /codebase-design skill

Instead of immediately asking the agent to modify the code, the author asks it to design the interface first.

```md
/codebase-design

In the instructor analytics route, there is a loader that is very difficult to test, and I want to test the wazoo out of it.

To do that, we're going to need to insert some seams into there because currently all the logic is inline in the loader.

Run the design of the interface by me before you continue.
```

Why is this important?

Because changing legacy code without understanding its architecture can introduce unnecessary complexity.

The agent should first:

1. Explore the existing loader.
2. Understand its dependencies.
3. Identify business logic.
4. Identify external dependencies.
5. Propose a better interface.
6. Ask for approval.
7. Implement the approved design.

This is a design-first approach.

**Important engineering principle: Don't let the coding agent make architectural decisions silently. Review the proposed interface before implementation.**

---

# 4. Understanding the proposed interface

The agent proposes extracting the logic into a separate module.

File:

```text
app/
 ├── routes/
 │    └── instructor-analytics.tsx
 │
 └── lib/
      └── instructor-analytics.server.ts
```

The new function:

```ts
export function getInstructorAnalytics(
    db: Db,
    viewer: {
        userId: number;
        isAdmin: boolean;
    },
    params: URLSearchParams,
    now: Date
): InstructorAnalytics
```

Let's understand each argument.

### Argument 1: db

```ts
db: Db
```

The database dependency.

Instead of accessing a global database, the function receives a database instance.

This is called **Dependency Injection (DI)**.

### Argument 2: viewer

```ts
viewer: {
    userId: number;
    isAdmin: boolean;
}
```

Contains the currently authenticated user's information.

Example:

Instructor:

```ts
{
    userId: 101,
    isAdmin: false
}
```

Admin:

```ts
{
    userId: 501,
    isAdmin: true
}
```

This information determines which analytics the user can access.

### Argument 3: params

```ts
params: URLSearchParams
```

Contains URL query parameters.

Example URL:

```text
/instructor-analytics?instructor=102&range=30days
```

Access them using:

```ts
params.get("instructor");
params.get("range");
```

Why pass raw URL parameters instead of already-parsed values?

Because the module itself should handle the rules associated with those parameters.

For example:

- Can an instructor access another instructor's analytics?
- Can an admin select another instructor?
- Does the selected course belong to the selected instructor?
- Is the requested date range valid?

These rules become testable.

### Argument 4: now

```ts
now: Date
```

The current date and time.

Instead of reading the system clock internally, we inject it.

Production:

```ts
getInstructorAnalytics(db, viewer, params, new Date());
```

Testing:

```ts
getInstructorAnalytics(
    testDb,
    viewer,
    params,
    new Date("2026-11-01T00:00:00Z")
);
```

Now every test can use a predictable date.

---

# 5. Understanding Dependency Injection

This lesson is a practical example of Dependency Injection.

Let's understand it with a simple example.

### Without Dependency Injection

```ts
class PaymentService {

    processPayment() {

        const db = new Database();

        // Process payment
    }
}
```

The PaymentService creates its own database dependency.

This creates tight coupling.

Testing becomes difficult.

### With Dependency Injection

```ts
class PaymentService {

    constructor(private db: Database) {}

    processPayment() {

        // Use injected database
    }
}
```

Now:

```ts
const service = new PaymentService(productionDb);
```

For testing:

```ts
const service = new PaymentService(testDb);
```

The service doesn't care where the database comes from.

It only cares that the dependency satisfies the expected interface.

**Remember: Dependency Injection means providing dependencies from outside instead of creating or accessing them internally.**

---

# 6. Why one function instead of multiple functions?

The agent proposes one exported function:

```ts
getInstructorAnalytics()
```

Instead of:

```ts
getRevenue();
getStudentAnalytics();
getCourseAnalytics();
getInstructorAnalytics();
```

Why?

The author prefers keeping the related business logic together.

This is connected to the concept of **locality**.

Locality means keeping related functionality close together.

Imagine splitting the implementation into multiple modules:

```text
analytics/
    revenue.ts
    students.ts
    courses.ts
    instructor.ts
    dates.ts
```

Now understanding the complete analytics behavior requires jumping between multiple files.

However, a single module can expose one public function while keeping its internal helper functions private.

For example:

```ts
export function getInstructorAnalytics(...) {

    const courses = getCourses();

    const revenue = calculateRevenue();

    const students = calculateStudents();

    return {
        courses,
        revenue,
        students
    };
}

function calculateRevenue() {
    // Internal implementation
}

function calculateStudents() {
    // Internal implementation
}
```

The external caller sees one simple interface.

The internal implementation can contain hundreds of lines.

This is a characteristic of a deep module.

---

# 7. What is a deep module?

This is arguably the most important architectural concept in the entire lesson.

A deep module provides a simple interface while hiding substantial implementation complexity.

Think about an ATM.

You interact with a simple interface:

1. Insert card.
2. Enter PIN.
3. Withdraw money.

You don't need to understand:

- Bank database queries.
- Account validation.
- Transaction processing.
- Network communication.
- Ledger updates.
- Fraud detection.

The interface is simple, but the internal implementation is complex.

That's a deep module.

### In this lesson

The interface:

```ts
getInstructorAnalytics(
    db,
    viewer,
    params,
    now
)
```

Behind that interface:

- Database queries.
- Instructor ownership validation.
- Course filtering.
- Date filtering.
- Revenue calculations.
- Student analytics.
- Business rules.

One function hides all that complexity.

### Deep module vs shallow module

| Deep module | Shallow module |
|---|---|
| Simple public interface | Complicated public interface |
| Hides substantial implementation | Exposes implementation details |
| High functionality per interface | Low functionality per interface |
| Easier for callers | More work for callers |
| Better encapsulation | More coupling |

The goal isn't to create more files or more functions.

The goal is to create modules that provide substantial functionality through simple interfaces.

---

# 8. Why raw URLSearchParams is a good design decision

This is a particularly interesting decision.

The agent could have proposed:

```ts
getInstructorAnalytics(
    db,
    instructorId,
    courseId,
    startDate,
    endDate,
    isAdmin
);
```

But instead, it chooses:

```ts
getInstructorAnalytics(
    db,
    viewer,
    params,
    now
);
```

Why?

Because the module now owns the complete interpretation of request parameters.

Consider this URL:

```text
/instructor-analytics?instructor=102
```

Suppose instructor 101 is logged in.

The user tries to access instructor 102's analytics.

The module must enforce:

```ts
if (!viewer.isAdmin) {
    instructorId = viewer.userId;
}
```

Even though the URL requests instructor 102, the logged-in instructor can only access instructor 101's data.

If we parse the URL before calling the module, we might accidentally move some security-related logic outside the module.

By passing raw URL parameters, the module can own:

- Parameter parsing.
- Authorization rules.
- Instructor pinning.
- Course ownership validation.
- Date filtering.

This increases the module's responsibility, but it also makes the module more complete and easier to test through one interface.

**Important:** Authorization must still be enforced on the server. Hiding or modifying URL parameters is never a security mechanism by itself.

---

# 9. Why the loader becomes extremely small

Original loader:

Approximately 290 lines.

New loader:

```ts
export async function loader({ request, url }: Route.LoaderArgs) {

    const viewer = await requireInstructorOrAdmin(request);

    return getInstructorAnalytics(
        db,
        viewer,
        url.searchParams,
        new Date()
    );
}
```

Now the loader only performs request-related operations.

Its responsibilities are:

1. Authenticate the user.
2. Obtain the database dependency.
3. Pass the request parameters.
4. Pass the current date.
5. Return analytics.

The business logic is elsewhere.

This is an example of separation of concerns.

### Before

```text
Loader
  |
  |-- Authentication
  |-- Database queries
  |-- Date calculations
  |-- Revenue calculations
  |-- Student calculations
  |-- Authorization rules
  |-- Analytics response
```

### After

```text
                HTTP Request
                     |
                     v
                  Loader
                     |
             Authentication
                     |
                     v
          getInstructorAnalytics()
                     |
          -----------------------
          |          |          |
          v          v          v
       Database   Viewer     Date/Params
          |
          v
     Business Logic
          |
          v
    Analytics Result
```

The loader becomes a thin adapter between the HTTP request and the business logic.

---

# 10. Understanding the test setup

Now comes the most interesting part.

The author creates a dedicated test file next to the module.

```text
app/
 └── lib/
      ├── instructor-analytics.server.ts
      └── instructor-analytics.test.ts
```

The tests use an existing in-memory database.

This is important because the author explicitly rejects creating a fake database.

Why?

Because a fake database would require implementing another version of database behavior.

That implementation could differ from the actual database abstraction.

An existing in-memory database provides a controlled environment using the application's established database interface.

### Test initialization

```ts
beforeEach(() => {

    db = createTestDb();

    const base = seedBaseData(db);

    instructor = base.instructor;

    categoryId = base.category.id;

    course = base.course;

    otherInstructor = addUser(
        "Olive Other",
        UserRole.Instructor
    );

    admin = addUser(
        "Pat Admin",
        UserRole.Admin
    );

    otherCourse = addCourse(
        otherInstructor.id,
        "Other Course"
    );

});
```

Let's understand the functions.

**beforeEach()**

This is a testing lifecycle hook.

It runs before every test.

Why?

Because every test should start with a clean database.

**createTestDb()**

Creates an in-memory test database.

**seedBaseData()**

Inserts the initial records required by the tests.

**addUser()**

Creates additional users.

**addCourse()**

Creates courses owned by instructors.

The test database might look like this:

```text
Users
--------------------------------
ID     Name             Role
--------------------------------
101    Instructor A     Instructor
102    Instructor B     Instructor
501    Admin            Admin
--------------------------------

Courses
--------------------------------
ID     Course           Owner
--------------------------------
201    Course A         101
202    Course B         102
--------------------------------
```

Now the tests can simulate different users and ownership scenarios.

---

# 11. Understanding the analytics helper

The author creates reusable helper functions.

```ts
function analytics(
    viewer: AnalyticsViewer,
    params: Record<string, string> = {}
) {

    return getInstructorAnalytics(
        db,
        viewer,
        new URLSearchParams(params),
        NOW
    );
}
```

This helper removes repetitive setup.

Instead of manually calling the main function in every test, the tests can use:

```ts
function asInstructor(
    params: Record<string, string> = {}
) {

    return analytics(
        {
            userId: instructor.id,
            isAdmin: false
        },
        params
    );
}
```

And:

```ts
function asAdmin(
    params: Record<string, string> = {}
) {

    return analytics(
        {
            userId: admin.id,
            isAdmin: true
        },
        params
    );
}
```

Now writing tests becomes very simple.

Instructor test:

```ts
const result = asInstructor();
```

Admin test:

```ts
const result = asAdmin();
```

Instructor with URL parameters:

```ts
const result = asInstructor({
    instructor: "102"
});
```

This is a good example of building reusable test fixtures and test helpers.

---

# 12. Understanding the security test

This is one of the most valuable tests in the lesson.

The test:

```ts
describe("who sees what", () => {

    it(
        "pins an instructor to their own figures, whatever the URL says",
        () => {

            const student = addUser("Sam Student");

            buy(student.id, course.id, 1000);

            buy(student.id, otherCourse.id, 5000);

            const result = asInstructor({
                instructor: String(otherInstructor.id)
            });

            expect(result.instructorId).toBe(instructor.id);

            expect(result.summary.grossCents).toBe(1000);

        }
    );

});
```

Let's understand the scenario.

### Step 1: Create a student

```ts
const student = addUser("Sam Student");
```

### Step 2: Student buys instructor A's course

```ts
buy(student.id, course.id, 1000);
```

Revenue:

₹10 (if the values are interpreted as cents, this represents 1,000 cents).

### Step 3: Student buys instructor B's course

```ts
buy(student.id, otherCourse.id, 5000);
```

Revenue:

5,000 cents.

### Step 4: Instructor A tries to access instructor B's analytics

```ts
const result = asInstructor({
    instructor: String(otherInstructor.id)
});
```

The URL requests instructor B.

But the logged-in user is instructor A.

### Step 5: Verify the security rule

```ts
expect(result.instructorId).toBe(instructor.id);
```

The result must belong to instructor A.

### Step 6: Verify the revenue

```ts
expect(result.summary.grossCents).toBe(1000);
```

The result should contain only instructor A's revenue.

It must not contain instructor B's 5,000 cents.

This is a powerful test because it checks both:

- Business logic.
- Authorization behavior.

It also protects against an insecure direct object reference (IDOR) vulnerability.

---

# 13. What is mutation testing?

The author goes one step further.

Instead of simply checking whether all tests pass, the agent deliberately introduces bugs into the implementation.

This is called **Mutation Testing**.

The idea is simple:

A test suite that passes doesn't necessarily mean the tests are good.

Maybe the tests don't actually verify important behavior.

Mutation testing checks whether the tests can detect incorrect implementations.

### Example

Original implementation:

```ts
function calculateRevenue(purchases) {

    return purchases.reduce(
        (total, purchase) => total + purchase.amount,
        0
    );

}
```

Suppose we deliberately introduce a bug:

```ts
function calculateRevenue(purchases) {

    return purchases.reduce(
        (total, purchase) => total + purchase.amount,
        1
    );

}
```

The initial total is now 1 instead of 0.

A good test should fail.

If the test still passes, it might not be checking the revenue calculation correctly.

### What happened in the lesson?

The agent introduced 12 deliberate bugs.

Results:

| Result | Count |
|---|---:|
| Bugs caught by existing tests | 10 |
| Bugs not caught initially | 2 |
| Additional tests added | 2 |

This is a strong testing practice.

The important insight is:

**Don't just verify that your tests pass. Verify that your tests fail when the implementation is wrong.**

---

# 14. Why this is a major architectural improvement

Let's compare the architecture before and after.

| Area | Before | After |
|---|---|---|
| Database | Global dependency | Injected dependency |
| Clock | Direct system clock | Injected date |
| Business logic | Inside loader | Separate module |
| Request handling | Mixed with business logic | Thin loader |
| Testability | Difficult | Straightforward |
| Test database | Difficult to control | Existing in-memory DB |
| Security testing | Difficult | Directly testable |
| Module interface | No clear boundary | One exported function |
| Regression protection | Limited | Extensive automated tests |

The most important improvement isn't reducing 290 lines to four lines.

It is creating a well-defined boundary around the business logic.

---

# 15. How this applies to Spring Boot and Java

Since this architectural pattern is equally important in Java backend development, let's translate the lesson into a Spring Boot example.

Imagine you have:

```java
@Service
public class InstructorAnalyticsService {

    @Autowired
    private InstructorRepository repository;

    public Analytics getAnalytics(Long instructorId) {

        LocalDate today = LocalDate.now();

        // Fetch courses
        // Fetch purchases
        // Calculate revenue
        // Apply date filters

        return new Analytics();
    }
}
```

There are two problems:

1. Repository dependency is directly managed by the service.
2. System date is directly accessed through `LocalDate.now()`.

Spring already provides dependency injection, so we can improve this.

### Improved implementation

```java
@Service
public class InstructorAnalyticsService {

    private final InstructorRepository repository;

    private final Clock clock;

    public InstructorAnalyticsService(
            InstructorRepository repository,
            Clock clock
    ) {

        this.repository = repository;
        this.clock = clock;
    }

    public Analytics getAnalytics(Long instructorId) {

        LocalDate today = LocalDate.now(clock);

        // Fetch courses
        // Fetch purchases
        // Calculate revenue
        // Apply date filters

        return new Analytics();
    }
}
```

Configure the clock:

```java
@Configuration
public class AppConfig {

    @Bean
    public Clock clock() {

        return Clock.systemDefaultZone();
    }
}
```

Now testing becomes easier.

```java
@Test
void shouldCalculateAnalytics() {

    Clock fixedClock = Clock.fixed(
        Instant.parse("2026-11-01T00:00:00Z"),
        ZoneOffset.UTC
    );

    // Inject test repository and fixed clock

}
```

Notice the similarity:

| TypeScript lesson | Java equivalent |
|---|---|
| `db: Db` | Repository/DAO dependency |
| `now: Date` | `Clock` |
| `getInstructorAnalytics()` | Service method |
| `beforeEach()` | `@BeforeEach` |
| In-memory database | H2/test database |
| Test fixtures | Test data builders |
| `/codebase-design` | Architecture/design review |

This is the same architectural thinking applied in two different ecosystems.

---

# 16. Key engineering concepts to remember

Here are the concepts from this lesson that you should retain.

| Concept | Meaning |
|---|---|
| Seam | A boundary where dependency behavior can be changed |
| Dependency Injection | Supplying dependencies externally |
| Deep Module | Simple interface hiding complex implementation |
| Separation of Concerns | Keeping unrelated responsibilities separate |
| Thin Loader | Loader handles HTTP concerns, not business logic |
| Test Fixtures | Reusable predefined test data |
| In-memory Database | Controlled database environment for testing |
| Mutation Testing | Introducing bugs to verify test effectiveness |
| Encapsulation | Hiding internal implementation details |
| Locality | Keeping related logic together |
| Regression Testing | Ensuring existing behavior doesn't break after changes |

---

# 17. The bigger lesson: How to use AI agents for legacy code

This lesson is not just about writing tests.

It demonstrates a better way to use AI coding agents.

The workflow is:

```text
1. Identify difficult-to-test legacy code
                |
                v
2. Ask agent to inspect the codebase
                |
                v
3. Ask agent to propose a new interface
                |
                v
4. Review architectural decisions
                |
                v
5. Approve the design
                |
                v
6. Agent extracts the business logic
                |
                v
7. Agent introduces dependency seams
                |
                v
8. Agent creates test fixtures
                |
                v
9. Agent writes comprehensive tests
                |
                v
10. Agent runs the test suite
                |
                v
11. Agent performs mutation testing
                |
                v
12. Review the final implementation
```

### My recommendation: Use this prompt for your own legacy codebase

You can reuse the following prompt with your coding agent.

```md
/codebase-design

I want to make this legacy module highly testable without
changing its existing business behavior.

First, inspect the implementation and identify:

1. Global dependencies.
2. Direct system clock usage.
3. External API or database dependencies.
4. Business logic mixed with request handling.
5. Areas that are difficult to test independently.

Propose a deep module with a simple public interface.

Introduce appropriate seams using dependency injection.

Requirements:

- Preserve existing business behavior.
- Keep related business logic together.
- Avoid unnecessary abstractions.
- Reuse existing test infrastructure.
- Avoid introducing fake implementations when existing
  in-memory infrastructure is available.
- Make authorization and business rules testable.
- Keep the original entry point as thin as possible.

Before implementing anything, show me:

1. Proposed module structure.
2. Proposed public interface.
3. Dependencies being injected.
4. Responsibilities of each module.
5. Testing strategy.
6. Potential risks and behavior changes.

Wait for my approval before implementing.
```

---

## Final takeaway

There are three particularly important ideas from this lesson:

**1. Introduce seams instead of rewriting everything.**

Make dependencies injectable so that tests can control databases, clocks, APIs, and other external systems.

**2. Build deep modules.**

Expose a simple interface while keeping complex business logic encapsulated inside the module.

**3. Test the tests.**

Passing tests are not enough. Deliberately introduce bugs and verify that your tests catch them.

The central philosophy is:

**Good architecture makes testing easy. When testing is difficult, it is often a signal that the code has poor boundaries or tightly coupled dependencies.**
