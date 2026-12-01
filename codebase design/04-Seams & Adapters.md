# Seams & Adapters — Complete Lesson Explanation

This lesson introduces two important software architecture concepts: **Seams and Adapters**.

The main objective is to understand how to make legacy or AI-generated code easier to test without rewriting the entire application.

The lesson builds on the `/codebase-design` skill and explains why an AI coding agent recommends separating business logic from external dependencies.

Let's break it down.

---

# 1. The Problem: Why Is Legacy Code Difficult to Test?

The lesson starts with an example from the previous exercise.

The AI agent inspected the application and found a file:

`app/lib/access.server.ts`

It identified three problems:

1. The module reads the session cookie itself.
2. It calls `resolveCountry(request)` directly.
3. It uses the global database client (`db`).

The important observation is that this module is tightly coupled to external dependencies.

Consider this simplified implementation:

```typescript
export async function getAccess(request, courseId) {
    const session = await getSession(request);

    const user = await db.user.findUnique({
        where: { id: session.userId }
    });

    const country = resolveCountry(request);

    // Business logic
    return checkAccess(user, courseId, country);
}
```

What is wrong here?

The function is doing several things:

- Reading HTTP request information.
- Accessing session information.
- Communicating with the database.
- Resolving the user's country.
- Executing business logic.

Suppose you want to test only the business logic.

You cannot easily do that because the function depends on the actual database, session and request environment.

This is called **tight coupling**.

The solution introduced in this lesson is called a Seam. Pasted text(20261201-135334).txt

---

# 2. What Is a Seam?

This is the most important concept in the lesson.

A **Seam is the location in the code where a module's interface lives.**

In simpler language:

A seam is a point where you can change the implementation of a dependency without modifying the module that uses it.

Let's understand this with an example.

### Without a seam

Imagine the following architecture:

```text
Loader
   |
   v
access.server.ts
   |
   v
Database
```

The `access.server.ts` module directly communicates with the database.

If you want to test this module, it needs the database.

That creates problems:

- You need a database connection.
- You need test data.
- You might accidentally modify production data.
- Tests become dependent on external infrastructure.

### With a seam

Now introduce a seam between the module and database.

```text
                 +------------------+
                 |  Live Database   |
                 +------------------+
                         ^
                         |
Loader -> access.server.ts -> SEAM
                         |
                         v
                 +------------------+
                 |  Test Database   |
                 +------------------+
```

Now `access.server.ts` doesn't need to know which database implementation it is communicating with.

It only knows the interface.

The implementation can change depending on the environment.

| Environment | Implementation |
|---|---|
| Production | Live database |
| Testing | Test database |

**Important:** A seam allows us to alter behavior without editing the module at that location.

This is the fundamental idea.

---

# 3. What Is an Adapter?

Now that we understand seams, let's understand adapters.

An **Adapter is the concrete implementation that satisfies an interface at a seam.**

For example:

Suppose we define an interface:

```typescript
interface UserRepository {
    findUser(userId: string): Promise<User>;
}
```

We can have two implementations.

### Production adapter

```typescript
class ProductionUserRepository implements UserRepository {

    async findUser(userId: string): Promise<User> {
        return db.user.findUnique({
            where: { id: userId }
        });
    }
}
```

### Test adapter

```typescript
class TestUserRepository implements UserRepository {

    async findUser(userId: string): Promise<User> {
        return {
            id: userId,
            name: "Test User"
        };
    }
}
```

Both implementations satisfy the same interface.

The business logic doesn't need to know which implementation it receives.

### Difference between Seam and Adapter

| Concept | Meaning | Example |
|---|---|---|
| Seam | Location where implementation can be substituted | UserRepository interface |
| Adapter | Actual implementation | ProductionUserRepository |
| Production adapter | Real external dependency | Actual database |
| Test adapter | Fake or controlled implementation | In-memory test repository |

The lesson attributes the term Seam to Michael Feathers and connects Adapter to Ports and Adapters architecture. Pasted text(20261201-135334).txt

---

# 4. Practical Example: Testing a Function That Uses Current Time

This is one of the best examples in the lesson because it demonstrates that seams aren't limited to databases.

Consider this function:

```typescript
export function daysSince(iso: string): number {

    const elapsed =
        Date.now() - new Date(iso).getTime();

    return Math.max(
        0,
        Math.floor(elapsed / 86_400_000)
    );
}
```

What does it do?

It calculates how many complete days have passed since a particular date.

For example:

```typescript
daysSince("2027-02-15T11:00:00Z");
```

The problem is:

```typescript
Date.now()
```

The function internally reads the current system time.

Therefore, its output depends on when you execute it.

### Problem with testing

Suppose you want to test:

```text
Input date: February 15, 2027
Current date: February 18, 2027
Expected result: 3
```

But tomorrow, the result might become 4.

Your test depends on the actual system clock.

The original solution uses fake timers:

```typescript
beforeEach(() => {
    vi.useFakeTimers();

    vi.setSystemTime(
        new Date("2027-02-18T12:00:00Z")
    );
});
```

After testing:

```typescript
afterEach(() => {
    vi.useRealTimers();
});
```

This works, but it requires manipulating global system time.

There is a better approach.

---

# 5. Introducing a Seam Using Dependency Injection

Instead of allowing the function to retrieve the current time internally, pass the current time as a parameter.

### Modified implementation

```typescript
export function daysSince(
    iso: string,
    now: Date
): number {

    const elapsed =
        now.getTime() - new Date(iso).getTime();

    return Math.max(
        0,
        Math.floor(elapsed / 86_400_000)
    );
}
```

Notice the difference:

**Earlier:**
```typescript
Date.now()
```

**Now:**
```typescript
now.getTime()
```

The function no longer controls where the current time comes from.

The caller provides it.

### Testing becomes much easier

```typescript
describe("daysSince", () => {

    const now = new Date(
        "2027-02-18T12:00:00Z"
    );

    it("counts whole days", () => {

        expect(
            daysSince(
                "2027-02-15T11:00:00Z",
                now
            )
        ).toBe(3);

    });

});
```

No fake timers are required.

We simply pass a fixed date.

### Where is the seam?

This parameter:

```typescript
now: Date
```

**That parameter is the seam.**

We can pass different implementations or values depending on the situation.

| Scenario | Value passed |
|---|---|
| Production | Actual current time |
| Testing | Fixed date |
| Simulation | Future or historical date |

This technique is an example of Dependency Injection.

The function receives its dependency instead of creating or retrieving it internally. Pasted text(20261201-135334).txt

---

# 6. How This Relates to Dependency Injection

Let's connect this lesson to a broader software engineering concept.

Dependency Injection (DI) means providing a component with the dependencies it needs rather than making it create those dependencies itself.

Consider:

### Without Dependency Injection

```java
public class OrderService {

    private PaymentService paymentService =
        new PaymentService();

}
```

The `OrderService` creates its own dependency.

This makes testing difficult because we cannot easily substitute the payment service.

### With Dependency Injection

```java
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }

}
```

Now the dependency is provided from outside.

In production, we can inject the real payment service.

In tests, we can inject a mock or fake implementation.

This is the same underlying idea demonstrated by the `daysSince` example.

---

# 7. What Is the Agent's Proposal?

Let's return to the original application.

The AI agent recommended splitting `getAccess` into:

1. A thin request adapter.
2. A core business logic function.

The proposed function was:

```typescript
resolveAccess(
    db,
    userId,
    courseId,
    currentCountry
)
```

Why is this better?

Because the business logic receives its dependencies explicitly.

Consider this architecture:

```text
              HTTP Request
                    |
                    v
             Request Adapter
                    |
                    v
              resolveAccess()
                    |
          +---------+---------+
          |                   |
          v                   v
     Database Adapter    Country Data
          |
     +----+----+
     |         |
     v         v
 Production   Test
 Database     Database
```

The request adapter handles HTTP-specific responsibilities.

The core function handles business decisions.

For example:

- Does the user have access?
- Is the course available in the user's country?
- Is the user eligible?

The core function doesn't need to know how the HTTP request or database connection works.

This separation makes testing significantly easier.

---

# 8. Important Connection: Ports and Adapters Architecture

The lesson briefly introduces Ports and Adapters.

This architecture is also commonly associated with Hexagonal Architecture.

The basic idea:

- **Port:** An interface through which an application communicates with something external.
- **Adapter:** An implementation that connects that interface to a particular technology.

Example:

```text
                Application
                     |
                     |
                UserService
                     |
                     v
              UserRepository
                  (Port)
                     |
              +------+------+
              |             |
              v             v
         PostgreSQL      In-Memory
          Adapter        Adapter
```

The application depends on the abstraction, not directly on a particular database implementation.

This makes it easier to replace technologies and test business logic independently.

---

# 9. How to Identify Seams in an AI-Generated Codebase

This is particularly important when working with AI coding agents.

Suppose an agent examines your codebase.

You should look for modules that directly depend on:

| Dependency | Potential seam |
|---|---|
| Database | Repository interface |
| Current time | Clock parameter |
| External API | API client interface |
| File system | File storage interface |
| HTTP requests | Request adapter |
| Environment variables | Configuration object |
| Random number generator | Injected random function |
| Message queue | Queue interface |

For example:

**Problematic code:**

```typescript
export async function getUser(id: string) {

    return fetch(
        `https://api.example.com/users/${id}`
    );

}
```

This function directly calls an external API.

**Improved code:**

```typescript
interface UserClient {
    getUser(id: string): Promise<User>;
}

export async function getUser(
    id: string,
    client: UserClient
) {
    return client.getUser(id);
}
```

Now we can inject:

- A real HTTP client in production.
- A fake client in tests.

This is precisely the kind of improvement a codebase-design agent should identify.

---

# 10. Key Takeaways from This Lesson

| Concept | What you should remember |
|---|---|
| Legacy code | Existing code that is difficult to change safely |
| Tight coupling | A module directly depends on concrete implementations |
| Seam | A location where behavior can be substituted |
| Adapter | A concrete implementation satisfying an interface |
| Dependency Injection | Providing dependencies from outside |
| Test adapter | A controlled implementation used during testing |
| Production adapter | The real implementation used in production |
| Ports and Adapters | Architecture that separates application logic from external implementations |

## The most important principle

**Don't make your business logic responsible for creating or accessing its external dependencies. Give those dependencies to it.**

That is the central learning from this lesson.

---

# 11. How This Applies to Your Java Spring Boot Projects

Consider your previously discussed integration architecture involving DocuSign, Azure Service Bus and downstream processing.

You could introduce seams around:

1. DocuSign API communication.
2. Service Bus message publishing and consumption.
3. Database operations.
4. Current time.
5. External event validation.

For example:

```java
public interface DocuSignClient {
    Envelope getEnvelope(String envelopeId);
}
```

Production adapter:

```java
@Component
public class RealDocuSignClient
        implements DocuSignClient {

    @Override
    public Envelope getEnvelope(String envelopeId) {
        // Actual DocuSign API call
        return null;
    }
}
```

Test adapter:

```java
public class FakeDocuSignClient
        implements DocuSignClient {

    @Override
    public Envelope getEnvelope(String envelopeId) {
        return new Envelope();
    }
}
```

Your business service:

```java
@Service
public class EnvelopeService {

    private final DocuSignClient client;

    public EnvelopeService(DocuSignClient client) {
        this.client = client;
    }

    public Envelope process(String envelopeId) {
        return client.getEnvelope(envelopeId);
    }
}
```

Now you can test `EnvelopeService` without calling DocuSign.

This is a practical application of seams and adapters.

---

# 12. Quiz — Test Your Understanding

The lesson contains two questions.

**Question 1**

One of your modules imports a global client for an external service and calls it directly. You want to test the module without hitting the real service.

What should you do?

A. Put a seam between the module and client.

B. Run tests against the real service and clean up afterward.

C. Write a test file and mock whichever code calls the module.

D. Rewrite the calling code.

**Correct answer: A.**

The module is tightly coupled to the external service. Introduce a seam so that production and test adapters can be substituted.

**Question 2**

A function reads the current time itself, so its tests require fake timers.

How can you make it easier to test?

A. Add a parameter for the current time.

B. Move fake timer setup into a shared helper.

C. Wrap the clock call in another function in the same file.

D. Inline the logic everywhere.

**Correct answer: A.**

Passing the current time creates a seam. Tests can supply a fixed date.

Both answers are explicitly covered in the lesson. Pasted text(20261201-135334).txt

---

# 13. New Learning: How This Connects to Your AI Coding Workflow

Let's connect this lesson with the previous AI Hero lessons.

You have been learning several slash commands and skills:

| Skill | Responsibility |
|---|---|
| `/codebase-design` | Understand existing code and identify design improvements |
| `/code-review` | Review code changes and identify problems |
| `/pr` | Prepare a pull request |
| `/retro` | Learn from completed work and improve coding standards |

The relationship is important.

Imagine asking an AI coding agent to implement a new feature in an existing application.

**Step 1: `/codebase-design`**

The agent examines the codebase and identifies tightly coupled modules.

It proposes introducing seams and adapters.

**Step 2: Implement the changes**

The agent separates business logic from external dependencies.

**Step 3: `/code-review`**

The agent checks whether the implementation follows the intended architecture.

**Step 4: `/pr`**

The agent prepares the pull request.

**Step 5: `/retro`**

The agent identifies recurring architectural problems and improves the project's coding standards.

This creates a continuous improvement loop.

```text
/codebase-design
       |
       v
 Identify missing seams
       |
       v
 Implement adapters
       |
       v
 Write tests
       |
       v
 /code-review
       |
       v
 /pr
       |
       v
 /retro
       |
       v
 Improve coding standards
```

### My recommendation

The most important thing to understand from this lesson is not simply the definition of Seam and Adapter.

It is learning to recognize **hidden dependencies inside business logic**.

Whenever you see code directly accessing a database, external API, global variable, system clock or file system, ask:

1. Can I isolate this dependency?
2. Can I introduce an interface or parameter?
3. Can I provide a production implementation?
4. Can I provide a test implementation?
5. Can I test the business logic without external infrastructure?

If you can answer these questions, you're beginning to think like a software architect rather than simply writing code with an AI agent.
