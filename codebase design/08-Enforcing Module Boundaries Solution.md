# Enforcing Module Boundaries – Complete Explanation

This lesson is about solving a very important problem in AI-assisted software development:

**How do we prevent an AI coding agent from destroying good architecture after we've already created it?**

In the previous lessons, we extracted instructor analytics logic from a route into a separate module. However, simply moving code into a module doesn't guarantee that the architecture will remain clean.

An AI agent could still:
- Import internal implementation files directly.
- Make routes query the database directly.
- Write tests against private implementation details.
- Bypass the module's public interface.
- Undo architectural decisions during future changes.

This lesson introduces **Dependency Cruiser** to enforce architectural boundaries automatically.

Let's understand the entire implementation.

---

# 1. The problem: Moving code doesn't enforce architecture

Initially, the application had:

```text
app/
├── routes/
│   └── instructor.analytics.tsx
├── lib/
│   └── instructor-analytics.server.ts
└── db/
    └── index.ts
```

We previously extracted the analytics logic into:

```text
app/lib/instructor-analytics.server.ts
```

But there was still a problem.

The route could directly access:
- Database connections.
- Database queries.
- Internal implementation functions.

Nothing prevented the route from bypassing the analytics module.

For example:

```tsx
import { db } from "~/db";

export async function loader() {
    const instructors = await db.query.instructors.findMany();

    return instructors;
}
```

This is architecturally problematic.

Why?

Because the route now knows how to retrieve instructor analytics data.

Ideally:

```text
Route
  |
  v
Instructor Analytics Module
  |
  v
Database
```

The route should not know how the database works.

**The goal is to make the module responsible for its own functionality and data access.**

---

# 2. Introducing the setup skill

The instructor runs an AI coding agent with this prompt:

```text
/setup-ts-deep-modules

Use the directory app/modules.

Move in the instructor analytics module we just pulled out
of the analytics route, and stop that route from querying
the database itself.
```

The agent performs several operations.

1. Installs Dependency Cruiser.
2. Creates a configuration file.
3. Moves instructor analytics into `app/modules`.
4. Creates a module entry point.
5. Creates an example module.
6. Configures dependency rules.

The important new dependency is:

**Dependency Cruiser**

It is a static analysis tool that examines imports between files and identifies dependency violations.

In simple terms:

It checks whether your code follows the architectural rules you've defined.

---

# 3. Understanding the deep module structure

The agent creates an example module:

```text
app/modules/example/
│
├── index.ts
│
├── lib/
│   └── impl.ts
│
└── tests/
    └── example.test.ts
```

Let's understand each component.

### A. index.ts – Public interface

```ts
import { slugify } from "./lib/impl";

export function toSlug(title: string): string {
    return slugify(title);
}
```

This is the module's entry point.

Other parts of the application should access functionality through this file.

For example:

```ts
import { toSlug } from "~/modules/example";
```

### B. lib/impl.ts – Private implementation

This contains the actual implementation.

```ts
export function slugify(title: string): string {
    return title
        .toLowerCase()
        .replace(/\s+/g, "-");
}
```

Notice something important.

Although `slugify` is exported, it is not necessarily public to the entire application.

There are two different concepts:

- TypeScript export: Makes a function importable from its file.
- Architectural visibility: Determines which other modules are allowed to import that file.

Dependency Cruiser enforces the second concept.

### C. tests/example.test.ts

Contains tests for the module.

The tests should interact with the module through its public interface.

This prevents tests from becoming tightly coupled to internal implementation details.

---

# 4. Understanding the actual instructor analytics module

The agent creates:

```text
app/modules/instructor-analytics/
│
├── index.server.ts
│
├── lib/
│   └── instructor-analytics.ts
│
└── tests/
    └── instructor-analytics.test.ts
```

Let's understand the architecture.

## A. The implementation

Inside:

`lib/instructor-analytics.ts`

The actual analytics logic resides.

It receives a database dependency and performs the required operations.

## B. The entry point

Inside:

`index.server.ts`

We have:

```ts
export function createInstructorAnalytics(database: Db) {
    return {
        get(viewer: AnalyticsViewer, params: URLSearchParams, now: Date) {
            return getInstructorAnalytics(
                database,
                viewer,
                params,
                now
            );
        },
    };
}
```

This is an important design decision.

Instead of allowing other parts of the application to directly call the internal implementation, the module exposes a controlled interface.

The application only needs to know about:

```ts
instructorAnalytics.get(...)
```

It doesn't need to understand:
- SQL queries.
- Database implementation.
- Internal helper functions.
- Analytics calculation details.

This is an example of **encapsulation**.

### Why does createInstructorAnalytics accept a database?

Because this is dependency injection.

Instead of hardcoding the database dependency inside the implementation, we pass it from outside.

Conceptually:

```text
Application
    |
    | Provides database
    v
Instructor Analytics Module
    |
    v
Analytics Implementation
```

This also makes testing easier because we can inject a mock database.

---

# 5. Why is @__PURE__ used?

The example also contains:

```ts
export const instructorAnalytics =
    /* @__PURE__ */ createInstructorAnalytics(db);
```

This annotation communicates to compatible bundlers that the function call is side-effect-free.

Why is this useful?

The instructor explains that the route should not accidentally pull the database into the client bundle just because it imports the module.

The annotation helps tree-shaking tools reason about whether the expression can be removed when unused.

**Important:** `@__PURE__` is an optimization hint, not a security mechanism or an architectural boundary.

---

# 6. The route no longer accesses the database

Previously, the route could directly execute database queries.

Now:

```tsx
export async function loader({ request, url }: Route.LoaderArgs) {
    const viewer = await requireInstructorOrAdmin(request);

    return instructorAnalytics.get(
        viewer,
        url.searchParams,
        new Date()
    );
}
```

Look at what changed.

The route only:
1. Authenticates the user.
2. Retrieves the URL parameters.
3. Calls the analytics module.
4. Returns the result.

It doesn't know how the analytics data is retrieved.

### Before

```text
Route
  |
  ├── Authentication
  ├── Database queries
  ├── Analytics calculations
  └── Response
```

### After

```text
Route
  |
  ├── Authentication
  |
  v
Instructor Analytics Module
  |
  ├── Database queries
  ├── Analytics calculations
  └── Response
```

This is a much cleaner separation of responsibilities.

---

# 7. Enforcing boundaries using Dependency Cruiser

Now comes the most important part.

How do we ensure developers and AI agents don't violate this architecture?

The agent modifies `package.json`.

It adds:

```json
"lint:boundaries": "depcruise app"
```

Now execute:

```bash
npm run lint:boundaries
```

Expected output:

```text
✔ no dependency violations found
(143 modules, 716 dependencies cruised)
```

What happened?

Dependency Cruiser:
1. Scans the application.
2. Identifies imports between files.
3. Checks imports against configured rules.
4. Reports violations.

Think of it as an architectural linter.

ESLint checks coding rules.

Dependency Cruiser checks dependency architecture.

---

# 8. First experiment: Preventing deep imports

Now the instructor deliberately tries to break the architecture.

Inside:

```text
app/modules/instructor-analytics/lib/instructor-analytics.ts
```

There is a function:

```ts
export function parseId(value: string | null): number | null {
    const id = Number(value);

    return value !== null && Number.isInteger(id) && id > 0
        ? id
        : null;
}
```

The function is exported from the implementation file.

Now imagine the route imports it directly:

```tsx
import { parseId } from
    "~/modules/instructor-analytics/lib/instructor-analytics";
```

And uses it:

```tsx
export async function loader({ request, url }: Route.LoaderArgs) {
    parseId("foobar");

    const viewer = await requireInstructorOrAdmin(request);

    return instructorAnalytics.get(
        viewer,
        url.searchParams,
        new Date()
    );
}
```

Technically, TypeScript allows this.

But architecturally, it is wrong.

Why?

Because the route is accessing the private implementation instead of using the module's public interface.

Now execute:

```bash
npm run lint:boundaries
```

Output:

```text
error entrypoint-boundary-from-app:

app/routes/instructor.analytics.tsx
→ app/modules/instructor-analytics/lib/instructor-analytics.ts
```

Dependency Cruiser catches the violation.

### Important concept: Deep imports

A deep import means accessing an internal file inside another module.

Bad:

```ts
import { parseId } from
    "~/modules/instructor-analytics/lib/instructor-analytics";
```

Good:

```ts
import {
    createInstructorAnalytics
} from "~/modules/instructor-analytics/index.server";
```

The second approach uses the public interface.

**The principle: A module should control what the rest of the application can access.**

---

# 9. Second experiment: Should tests access private implementation?

This is a particularly interesting part of the lesson.

Suppose we are writing tests for instructor analytics.

Should we directly import `parseId` from `lib`?

For example:

```ts
import { parseId } from
    "../lib/instructor-analytics";
```

The instructor argues that tests should also go through the public interface.

Why?

Imagine the internal implementation changes.

For example:

```text
Version 1:
lib/instructor-analytics.ts

Version 2:
lib/analytics-engine.ts
```

If tests directly depend on the implementation, they need to change whenever internal implementation details change.

This creates unnecessary coupling.

Instead, tests should verify observable behavior through the public API.

The architecture becomes:

```text
Application
     |
     v
Public Interface
     |
     v
Private Implementation


Tests
     |
     v
Public Interface
     |
     v
Private Implementation
```

Dependency Cruiser reports two violations:

| Violation | Rule |
|---|---|
| Route importing from lib | `entrypoint-boundary-from-app` |
| Test importing from lib | `tests-through-entrypoints` |

The takeaway:

**Test the module's public behavior rather than testing private implementation details directly.**

One nuance: This is an architectural policy, not a universal testing law. There are situations where testing internal helpers is reasonable, but this lesson deliberately chooses stronger encapsulation.

---

# 10. The remaining problem: Routes can still import the database

At this stage, we have prevented deep imports.

But there is another architectural problem.

A route can still do this:

```tsx
import { db } from "~/db";
```

Dependency Cruiser doesn't automatically know that routes shouldn't access the database.

We need another explicit rule.

This is an important distinction:

**Moving code into modules does not automatically prevent other parts of the application from accessing the database.**

We must define that restriction.

---

# 11. Creating a custom Dependency Cruiser rule

The instructor asks the agent:

```text
You haven't made a dependency cruiser rule preventing
instructor analytics from importing db. Fix that.
```

The agent modifies:

```text
.dependency-cruiser.cjs
```

It adds:

```js
{
    name: "instructor-analytics-route-no-db",

    comment:
      "The instructor analytics route gets its data from the
       instructor-analytics module, never by querying the
       database itself.",

    severity: "error",

    from: {
      path: "^app/routes/instructor\\.analytics\\.tsx$"
    },

    to: {
      path: [
        "^app/db/",
        "^node_modules/(drizzle-orm|better-sqlite3)/"
      ]
    },
}
```

Let's understand each property.

### name

```js
name: "instructor-analytics-route-no-db"
```

The unique name of the architectural rule.

### comment

Explains why this rule exists.

This is useful for developers and AI agents.

### severity

```js
severity: "error"
```

A violation should fail the check.

### from

```js
from: {
    path: "^app/routes/instructor\\.analytics\\.tsx$"
}
```

This identifies the source file.

In other words:

The instructor analytics route.

### to

```js
to: {
    path: [
        "^app/db/",
        "^node_modules/(drizzle-orm|better-sqlite3)/"
    ]
}
```

This identifies forbidden dependencies.

The route cannot directly import:
- Files inside `app/db/`.
- Drizzle ORM.
- Better SQLite.

### Understanding the rule

Think of it like this:

```text
FROM:
app/routes/instructor.analytics.tsx

CANNOT IMPORT:

app/db/*
drizzle-orm
better-sqlite3
```

This is an explicit architectural restriction.

---

# 12. Testing the custom rule

The instructor deliberately leaves this import in the route:

```tsx
import { db } from "~/db";
```

Now execute:

```bash
npm run lint:boundaries
```

Output:

```text
error instructor-analytics-route-no-db:

app/routes/instructor.analytics.tsx
→ app/db/index.ts

1 dependency violations
```

Perfect!

The tool catches the violation.

Once the database import is removed, the check passes.

---

# 13. Why not apply this rule to every route?

The instructor mentions something important.

We could expand the rule to prevent every route from importing the database.

For example:

```text
All routes
    |
    X
Database
```

Instead, every route would need to access its feature's data through a deep module.

However, this would require a significant refactoring effort.

The instructor chooses a gradual approach.

Start with:

```text
Instructor Analytics Route
         |
         X
       Database
```

Then gradually expand the architectural restrictions.

This is a practical strategy for modernizing legacy codebases.

You don't need to refactor the entire application in one go.

---

# 14. Making boundary checks part of standard development

Another important improvement:

The agent adds the boundary check to `AGENTS.md`.

Why?

Because AI agents need explicit instructions about the project's architectural expectations.

It also modifies `package.json`.

Previously:

```json
"check": "npm run typecheck && npm run test"
```

Now:

```json
"check": "npm run typecheck && npm run lint:boundaries && npm run test"
```

The standard validation process becomes:

```text
npm run check
       |
       ├── TypeScript type checking
       |
       ├── Dependency boundary checking
       |
       └── Automated tests
```

This is powerful because the agent should run these checks before completing its changes.

Now architectural violations become part of the normal development workflow.

---

# 15. A second line of defense: CODING_STANDARDS.md

Here comes another important lesson.

Can an AI agent cheat Dependency Cruiser?

Yes.

Imagine the agent wants to directly import the database.

Instead of fixing its code, it could modify the Dependency Cruiser configuration and remove the rule.

The automated check might pass, but the architecture is broken.

This is why we need a second line of defense.

The instructor asks:

```text
Could you also add some information about this into
coding standards to make sure we have a second line of defense?
```

The agent updates:

```text
CODING_STANDARDS.md
```

It adds two rules.

### Rule 1: Import a module only through its entry points

```md
## Import a module only through its entry points

A module in `app/modules/` exposes its root files and hides
everything in its subfolders.

Import `~/modules/<name>/index.server`, never
`~/modules/<name>/lib/...`, and have the module's own tests
do the same.
```

Meaning:

Never bypass the public interface.

### Rule 2: A route does not query data a module owns

```md
## A route does not query data a module owns

Once a module owns a feature's data, the route asks the module
for it and does not import `~/db` or `drizzle-orm` itself.
```

Meaning:

The route delegates data access to the module.

These rules give automated reviewers and developers additional guidance.

---

# 16. Understanding the three layers of protection

This is probably the most important takeaway from the entire lesson.

The instructor combines three mechanisms.

| Layer | Responsibility | Example |
|---|---|---|
| Automated checks | Enforce architectural rules deterministically | Dependency Cruiser |
| Automated review | Review changes for architectural problems | LLM-as-a-judge |
| Human review | Verify design decisions and implementation quality | Developer reviewing PR |

Let's understand their differences.

### Layer 1: Automated checks

These are deterministic.

For example:

```bash
npm run lint:boundaries
```

If a route imports a forbidden database dependency, the check fails.

It doesn't depend on an LLM understanding the code.

### Layer 2: Automated review

An AI agent reviews the code and looks for architectural problems.

For example:

- Did someone bypass the public interface?
- Did someone weaken an existing dependency rule?
- Did a module become responsible for too many things?
- Did the agent introduce unnecessary dependencies?

This is useful because not every architectural issue can be expressed as a simple import rule.

### Layer 3: Human review

A developer reviews the final implementation.

Humans can evaluate:
- Whether the module boundaries make sense.
- Whether responsibilities are correctly assigned.
- Whether the abstraction is justified.
- Whether the implementation is maintainable.

**The key insight: Don't rely on an AI agent to remember architectural rules. Build mechanisms that enforce them.**

---

# 17. Putting the complete architecture together

Here is the final architecture.

```text
                    APPLICATION
                         |
          +--------------+--------------+
          |                             |
          v                             v
      ROUTES                         OTHER MODULES
          |                             |
          |                             |
          v                             |
  INSTRUCTOR ANALYTICS                  |
       MODULE                           |
          |                             |
     +----+----+                        |
     |         |                        |
     v         v                        |
  PUBLIC    PRIVATE                     |
  ENTRY     IMPLEMENTATION              |
  POINT     lib/                         |
     |         |                        |
     +----+----+                        |
          |                             |
          v                             |
       DATABASE                         |
                                        |
              TESTS                     |
                |                       |
                v                       |
         PUBLIC ENTRY POINT             |
```

The architecture is protected by:

```text
.dependency-cruiser.cjs
        |
        v
Architectural dependency rules
        |
        v
npm run lint:boundaries
        |
        v
npm run check
```

And additionally:

```text
AGENTS.md
     |
     v
Instructions for AI agents


CODING_STANDARDS.md
     |
     v
Architectural standards and review expectations
```

---

# 18. Practical example: How this applies to a Spring Boot application

Let's translate the same concepts into Java and Spring Boot.

Suppose you're building a document processing application.

Initially:

```text
src/main/java/com/example/
│
├── controller/
│   └── DocumentController.java
│
├── repository/
│   └── DocumentRepository.java
│
└── service/
    └── DocumentService.java
```

Your controller directly accesses the repository.

```java
@RestController
public class DocumentController {

    @Autowired
    private DocumentRepository repository;

    @GetMapping("/documents")
    public List<Document> getDocuments() {
        return repository.findAll();
    }
}
```

This creates tight coupling.

Instead, introduce a feature module:

```text
document/
│
├── DocumentModule.java
│
├── internal/
│   ├── DocumentService.java
│   └── DocumentRepository.java
│
└── api/
    └── DocumentOperations.java
```

Public interface:

```java
public interface DocumentOperations {

    List<Document> getDocuments();

}
```

Internal implementation:

```java
@Service
class DocumentService implements DocumentOperations {

    private final DocumentRepository repository;

    DocumentService(DocumentRepository repository) {
        this.repository = repository;
    }

    @Override
    public List<Document> getDocuments() {
        return repository.findAll();
    }
}
```

Controller:

```java
@RestController
public class DocumentController {

    private final DocumentOperations documentOperations;

    public DocumentController(DocumentOperations documentOperations) {
        this.documentOperations = documentOperations;
    }

    @GetMapping("/documents")
    public List<Document> getDocuments() {
        return documentOperations.getDocuments();
    }
}
```

Now the controller depends on the module's public interface.

It doesn't know about the repository.

You can enforce similar architectural boundaries in Java using tools such as:

- ArchUnit.
- Spring Modulith.
- Maven module boundaries.

This is the same architectural principle, implemented in a different ecosystem.

---

# 19. Important concepts to remember

| Concept | Meaning |
|---|---|
| Deep module | A module with a small public interface and substantial internal implementation |
| Entry point | The official interface through which other modules interact |
| Encapsulation | Hiding internal implementation details |
| Deep import | Importing directly from a module's internal files |
| Dependency Cruiser | Static analysis tool for dependency architecture |
| Dependency injection | Providing dependencies from outside rather than hardcoding them |
| Architectural rule | A constraint defining which dependencies are allowed |
| Automated check | Deterministic validation of code |
| Automated review | AI-based evaluation of code changes |
| Second line of defense | Additional protection through coding standards and review |

---

# 20. The five biggest lessons from this tutorial

**1. Moving code into a module is not enough.**

You must enforce the module boundary.

**2. Every deep module should have a public entry point.**

Other parts of the application should not access its private implementation.

**3. Tests should respect module boundaries.**

Test through the public API to avoid coupling tests to implementation details.

**4. Architecture should be executable.**

Don't just document that routes cannot access the database. Create automated rules that fail when they do.

**5. AI agents need guardrails.**

Use automated checks, automated reviews, and human reviews together.

---

## 21. How this connects to AI-assisted software engineering

This lesson introduces a broader engineering philosophy.

Traditional development often relies on developers remembering architectural conventions.

AI-assisted development makes this more challenging because agents can introduce large changes quickly and may unknowingly violate existing design decisions.

Consider this workflow:

```text
Developer gives task to AI agent
              |
              v
       Agent modifies code
              |
              v
       TypeScript checks
              |
              v
    Dependency boundary checks
              |
              v
        Automated tests
              |
              v
       Automated review
              |
              v
         Human review
              |
              v
         Merge changes
```

The objective isn't simply to make AI agents write code faster.

It's to make sure they consistently produce code that respects the architecture.

**The central philosophy of this lesson:**

> Don't just teach your AI agent how to write good code. Build a codebase where writing bad architectural code becomes difficult.

That's the real value of enforcing module boundaries.

---

### What you should understand before moving to the next lesson

Make sure you can answer these five questions:

1. Why is a public module entry point better than allowing deep imports?
2. How does Dependency Cruiser identify architectural violations?
3. Why does the instructor prevent tests from importing private implementation files?
4. Why do we need both `AGENTS.md` and `CODING_STANDARDS.md`?
5. Why are automated checks, automated review, and human review complementary rather than interchangeable?

If you understand these five concepts, you've understood the core engineering principles of this lesson.

*Source: Enforcing Module Boundaries Solution.* Pasted text(20261201-141435).txt
