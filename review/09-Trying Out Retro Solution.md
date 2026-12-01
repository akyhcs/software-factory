# Trying Out Retro Solution — Complete Lesson Explanation

This lesson is important because it demonstrates how to use the `/retro` slash command to continuously improve your AI coding workflow.

The biggest takeaway is:

**Human code reviews should not just fix the current PR. They should improve the instructions, coding standards, and workflows that guide future AI coding sessions.**

Let's break down everything.

# 1. What is the objective of this lesson?

In the previous lessons, we learned about:

- `/pr` — creating a pull request.
- `/code-review` — reviewing code using an AI agent.
- Subagents — delegating independent tasks to fresh context windows.
- `AGENTS.md` — providing instructions to coding agents.
- `CODING_STANDARDS.md` — defining coding conventions.

Now we introduce:

**`/retro` — a skill that analyzes previous coding sessions and identifies improvements to the development process.**

Think of it this way:

| Skill | Responsibility |
|---|---|
| `/pr` | Prepare a pull request |
| `/code-review` | Review code and identify problems |
| `/retro` | Analyze the entire development process and identify improvements |
| `/writing-for-agents` | Guide the creation of effective agent instructions and skills |

The distinction is important.

`/code-review` focuses primarily on code quality.

`/retro` focuses on improving the system that produces the code.

---

# 2. Human review: What did the developer identify?

The developer starts by manually reviewing PR #34, which implements Bookmarks and Notes.

He identifies several problems.

Let's understand each one.

## Problem 1: Incorrect UI terminology

The sidebar contains:

```tsx
{
  label: "Saved",
  to: "/saved",
  icon: <Bookmark className="size-4" />,
  roles: [UserRole.Student],
}
```

The developer doesn't like the label `Saved`.

Why?

Because the application has a glossary containing established terminology.

For example:
- Bookmarks
- Notes
- Lessons
- Courses

The UI should use terminology consistent with the glossary.

Instead of:

```tsx
label: "Saved"
```

It should use:

```tsx
label: "Bookmarks"
```

**Learning:** AI agents should follow the application's domain language and glossary instead of inventing alternative terminology.

## Problem 2: Duplicate TestDb type

The developer finds:

```ts
type TestDb = ReturnType<typeof createTestDb>;
```

This type is declared inside an individual test file.

He believes it should be globally accessible from the test setup module.

Instead of repeatedly defining:

```ts
type TestDb = ReturnType<typeof createTestDb>;
```

Create it once in:

```text
test/setup.ts
```

Then import it:

```ts
import {
  createTestDb,
  seedBaseData,
  type TestDb
} from "~/test/setup";
```

**Learning:** Shared types should be centralized rather than repeatedly declared across multiple files.

## Problem 3: Tests directly interacting with the database

Consider:

```ts
beforeEach(() => {
  db = createTestDb();
  base = seedBaseData(db);

  const module = db
    .insert(schema.modules)
    .values({
      courseId: base.course.id,
      title: "Basics",
      position: 1
    })
    .returning()
    .get();
});
```

The problem is that the test directly inserts records into the database.

The developer prefers tests to use the functions exposed by the actual application module.

For example, instead of:

```ts
db.insert(schema.modules)
```

Prefer:

```ts
createModule(db, {
  courseId: base.course.id,
  title: "Basics",
  position: 1
});
```

Here, `createModule()` is an illustrative example of the desired approach.

Why is this better?

Imagine you change the database implementation.

Today:

```text
Application
    |
    v
SQLite
```

Tomorrow:

```text
Application
    |
    v
PostgreSQL
```

If tests directly manipulate database tables, many tests may need changes.

But if tests use module functions, they remain largely independent of the underlying database implementation.

**Learning:** Tests should interact with the module's public functions rather than depending on its internal implementation.

This improves encapsulation and reduces coupling.

---

# 3. Comments versus self-explanatory code

The developer finds this:

```ts
/**
 * The Student's Bookmarks, newest first,
 * each with its Lesson and Course.
 */
export function listBookmarks(
  db: Db,
  studentId: number
) {
```

He doesn't like this comment.

Why?

Because the function name and implementation should explain what the function does.

Consider:

```ts
export function listBookmarks(
  db: Db,
  studentId: number
) {
```

The function name already communicates its purpose.

Comments explaining obvious implementation details create maintenance overhead.

Imagine someone changes the implementation but forgets to update the comment.

Now the comment and code disagree.

This is called **comment drift**.

### The preferred approach

Instead of:

```ts
// Get student bookmarks
function getBookmarks() {
}
```

Prefer:

```ts
function listStudentBookmarks() {
}
```

The developer suggests:

> Name and extract until a comment is unnecessary.

There is an important distinction:

| Comment type | Should we keep it? |
|---|---|
| Explains what an obvious function does | Usually no |
| Explains a complex implementation unnecessarily | Usually no |
| Explains why an unusual decision was made | Potentially yes |
| Documents an important architectural decision | Consider an ADR |

An ADR (Architecture Decision Record) is useful when you need to document why an architectural decision was made.

**Learning:** Prefer self-documenting code. Don't use comments to compensate for unclear naming or poor code structure.

---

# 4. Branded types in TypeScript

This is one of the more technical concepts introduced in the lesson.

The developer wants the application to distinguish between:

- Markdown
- Plain text

Both are technically strings.

But they represent different types of data.

### The problem

Consider:

```ts
function saveComment(body: string) {
}

function saveNote(body: string) {
}
```

Both functions accept any string.

There is nothing in the TypeScript type system preventing you from passing Markdown content to a function that expects plain text.

For example:

```ts
const markdownContent = "# Hello";

saveNote(markdownContent);
```

TypeScript accepts this because both values are strings.

But from a domain perspective, these are different types of content.

### Solution: Branded types

The developer introduces:

```ts
declare const textFormat: unique symbol;

export type Markdown =
  string & {
    readonly [textFormat]: "Markdown"
  };

export type PlainText =
  string & {
    readonly [textFormat]: "PlainText"
  };
```

Let's understand this.

**`unique symbol`**

Creates a unique symbol that can be used as a property key.

This allows us to distinguish types that would otherwise look identical.

**`string & { ... }`**

This is an intersection type.

It means the type must satisfy both:

1. It must be a string.
2. It must carry the specified branded property at the type level.

### Creating helper functions

```ts
export function markdown(
  text: string
): Markdown {
  return text as Markdown;
}

export function plainText(
  text: string
): PlainText {
  return text as PlainText;
}
```

Now we can write:

```ts
const comment = markdown("# Hello");

const note = plainText("Remember this");
```

The TypeScript compiler can distinguish these types.

For example:

```ts
function saveMarkdown(content: Markdown) {
}

function savePlainText(content: PlainText) {
}

const comment = markdown("# Hello");
const note = plainText("Remember this");

saveMarkdown(comment); // Valid

savePlainText(note); // Valid

saveMarkdown(note); // Type error
savePlainText(comment); // Type error
```

Important: Branded types provide compile-time protection. They do not automatically validate or transform the actual string at runtime. The helper functions use type assertions, so the caller must ensure the content is correctly classified.

### Applying branded types to database schemas

Previously:

```ts
body: text("body").notNull(),
```

After:

```ts
body: text("body")
  .$type<Markdown>()
  .notNull(),
```

For notes:

```ts
body: text("body")
  .$type<PlainText>()
  .notNull(),
```

Now the database schema communicates the intended domain type.

**Learning:** Use branded types when two values share the same underlying primitive type but have different meanings in your business domain.

Other examples:

- UserId vs OrderId
- EmailAddress vs string
- USD vs EUR
- Markdown vs PlainText
- Meters vs Kilometers

---

# 5. What exactly does `/retro` do?

Now we reach the most important part of the lesson.

The developer runs:

```text
/retro all the sessions that went into creating #<pr-number>
```

Notice something important.

He doesn't ask the agent to review only the final PR.

He asks it to inspect all sessions that contributed to creating that PR.

### What does Retro inspect?

In this example, it discovers six sessions:

1. Session that implemented the feature.
2. Session that created the PR.
3. Session that wrote the PR description.
4. Code review session.
5. Code review subagent sessions.
6. Sessions involved in fixing the review findings.

It also inspects the human review comments.

This is important because the final code alone doesn't explain the entire development process.

The agent needs to understand:

- What instructions were given?
- What decisions were made?
- What mistakes happened?
- What did the reviewer identify?
- What did the agent fix?
- What problems were repeated?
- What instructions were missing?

### Retro workflow

```text
              PULL REQUEST #34
                     |
                     v
          Identify related sessions
                     |
                     v
           Retrieve session history
                     |
                     v
       Inspect implementation sessions
                     |
                     v
        Inspect PR creation session
                     |
                     v
         Inspect code review sessions
                     |
                     v
         Inspect subagent sessions
                     |
                     v
          Inspect human PR comments
                     |
                     v
        Identify recurring problems
                     |
                     v
         Compare with existing rules
                     |
                     v
           Generate RETRO REPORT
                     |
                     v
          HUMAN REVIEWS REPORT
                     |
                     v
           SELECT IMPROVEMENTS
                     |
                     v
        UPDATE CODING STANDARDS
                     |
                     v
         UPDATE EXISTING CODE
```

---

# 6. Why does Retro load `/writing-for-agents`?

One interesting observation in the lesson is that Retro immediately loads:

```text
/writing-for-agents
```

Why?

Because Retro needs to understand how to improve the instructions that guide coding agents.

It needs to know:

- How to write effective skills.
- How to structure `AGENTS.md`.
- How to write coding instructions.
- How to evaluate existing repository conventions.
- How to identify missing standards.

Think of `/writing-for-agents` as a guide for designing instructions that AI agents can follow.

The relationship looks like this:

```text
                  /retro
                    |
                    v
          Analyze coding sessions
                    |
                    v
          Identify process problems
                    |
                    v
         Need to improve agent rules
                    |
                    v
          /writing-for-agents
                    |
                    v
       Understand instruction design
                    |
                    v
          Generate recommendations
```

**Learning:** A skill can load another skill when it needs specialized knowledge to perform its task.

This is an example of composable skills.

---

# 7. Why is Retro expensive in terms of tokens?

The developer mentions that Retro is expensive.

Why?

Because it needs to inspect a lot of information.

For example:

```text
PR #34
  |
  +--- Implementation session
  |
  +--- PR creation session
  |
  +--- PR description session
  |
  +--- Code review session
  |
  +--- Subagent session 1
  |
  +--- Subagent session 2
  |
  +--- Fix session
  |
  +--- Human review comments
```

Each session contains prompts, responses, code changes and decisions.

The more sessions Retro analyzes, the more tokens it consumes.

### How to optimize it?

The lesson suggests using subagents when analyzing many sessions.

For example, suppose there are 25 sessions.

Instead of asking one agent to inspect everything sequentially:

```text
                 RETRO
                   |
                   v
             25 SESSIONS
                   |
                   v
            SINGLE AGENT
                   |
                   v
         Large context requirement
```

Use multiple subagents:

```text
                    RETRO
                      |
                      v
                25 SESSIONS
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Agent 1     Agent 2     Agent 3
       1-5         6-10        11-15

          +-----------+-----------+
                      |
                Agent 4
                16-20

                      |
                Agent 5
                21-25
                      |
                      v
             Consolidate findings
                      |
                      v
               RETRO REPORT
```

Each agent gets a smaller subset of sessions.

The parent agent consolidates the findings.

This reduces the context burden on individual agents and makes large retrospectives more manageable.

Note that subagents also consume tokens. Parallelization improves task distribution; it does not necessarily reduce total token consumption.

---

# 8. Why shouldn't we allow Retro to implement everything automatically?

This is a very important lesson.

The developer explains that Retro can sometimes enter an endless improvement loop.

Consider:

```text
Retro identifies problem
        |
        v
Agent proposes improvement
        |
        v
Agent implements improvement
        |
        v
Retro analyzes the improvement
        |
        v
Finds another improvement
        |
        v
Agent implements another improvement
        |
        v
Retro analyzes again
        |
        v
More improvements...
```

Eventually, the agent may make the system worse.

This is called an improvement loop.

### Example from the lesson

Retro identifies that the code review fixes were not reviewed again.

The proposed solution is to modify `/code-review` so that it automatically reruns the standards check after applying fixes.

The developer thinks this is too aggressive.

He doesn't want that change.

Why?

Because the original observation is correct, but the proposed solution may introduce unnecessary complexity.

This illustrates a fundamental principle:

**AI agents can recommend improvements, but humans must decide which improvements are actually valuable.**

The developer rejects recommendation number one but accepts other improvements.

---

# 9. The most important discovery: Missing coding standards

This is probably the biggest learning from the lesson.

Retro discovers that the developer has certain preferences that were never explicitly documented.

For example:

The developer wants code to explain itself instead of relying on comments.

But the existing codebase contains large banner comments.

Example:

```ts
// ─── Bookmarks ───
// A Student's flag on a Lesson, so they can find it again.
// One per Student per Lesson, enforced by a unique index.
//
// Every function takes the database first,
// so tests can hand in an in-memory one.
```

What happens?

The AI agent examines the existing codebase.

It sees that these comments are common.

It assumes they are an accepted project convention.

Consequently, it creates similar comments in new modules.

The developer then complains during human review.

This creates a conflict:

```text
           DEVELOPER PREFERENCE
                   |
                   v
          Avoid unnecessary comments


           EXISTING CODEBASE
                   |
                   v
            Contains banners


           AI AGENT LEARNING
                   |
                   v
         Copies existing patterns


           HUMAN CODE REVIEW
                   |
                   v
          Developer rejects banners
```

The agent isn't necessarily making an unreasonable decision.

It is following the examples available in the repository.

The problem is that the developer's preference was never documented.

### How does Retro solve this?

It recommends two changes.

**Change 1: Update CODING_STANDARDS.md**

Add:

```md
## Let the code explain itself

Name and extract until a comment is unnecessary.
A comment earns its place only for a why
the code cannot express.
```

And:

```md
## Arrange tests through the module under test

Test setup calls the module's own functions.
When the function you need doesn't exist,
add it to the module rather than inserting rows directly.
```

**Change 2: Update existing code**

Remove the unnecessary banner comments from the five existing modules.

Why both?

Because updating standards alone isn't enough.

The existing code still teaches the agent the old convention.

Similarly, deleting the comments alone isn't enough because the preference isn't documented.

Therefore:

```text
       HUMAN PREFERENCE
              |
              v
       CODING_STANDARDS.md
              |
              v
        Explicit instructions
              |
              +
              |
              v
        EXISTING CODEBASE
              |
              v
        Correct examples
              |
              v
        FUTURE AI AGENTS
              |
              v
       Better implementations
```

**Major learning: Your repository is not just source code. It is also an instruction source for AI agents.**

---

# 10. Which improvements did the developer actually implement?

The developer decides not to implement everything.

He instructs the agent:

```text
I'm going to ignore your recommendation for number one.
I don't want any changes to the code review skill.

But everything you've suggested in number two is good.
Implement number five and six as well.
Leave the rest undone.
```

The resulting changes include:

| Improvement | Action |
|---|---|
| Update coding standards | Implemented |
| Remove unnecessary banner comments | Implemented |
| Create shared TestDb type | Implemented |
| Introduce Markdown branded type | Implemented |
| Introduce PlainText branded type | Implemented |
| Modify `/code-review` workflow | Rejected |

The agent performs the following modifications.

### A. Creates branded types

```ts
declare const textFormat: unique symbol;

export type Markdown =
  string & {
    readonly [textFormat]: "Markdown"
  };

export type PlainText =
  string & {
    readonly [textFormat]: "PlainText"
  };

export function markdown(text: string): Markdown {
  return text as Markdown;
}

export function plainText(text: string): PlainText {
  return text as PlainText;
}
```

### B. Centralizes TestDb

Before:

```ts
type TestDb = ReturnType<typeof createTestDb>;
```

After:

```ts
import {
  createTestDb,
  seedBaseData,
  type TestDb
} from "~/test/setup";
```

### C. Removes banner comments

Removes unnecessary comments from five modules.

### D. Updates CODING_STANDARDS.md

Adds two rules:

1. Let the code explain itself.
2. Arrange tests through the module under test.

The final result is a codebase that better reflects the developer's actual preferences.

---

# 11. How does Retro improve future code reviews?

This is the main conclusion of the lesson.

Consider the development process before Retro.

```text
       AI IMPLEMENTATION
              |
              v
        CODE REVIEW
              |
              v
       HUMAN REVIEW
              |
              v
       FIND PROBLEMS
              |
              v
       FIX CURRENT PR
              |
              v
             END
```

The problem is that the same mistakes can happen again in the next PR.

Now consider the process with Retro.

```text
       AI IMPLEMENTATION
              |
              v
        CODE REVIEW
              |
              v
       HUMAN REVIEW
              |
              v
       FIND PROBLEMS
              |
              v
       RUN /retro
              |
              v
    IDENTIFY REPEATED PATTERNS
              |
              v
    UPDATE CODING STANDARDS
              |
              v
      UPDATE EXISTING CODE
              |
              v
      IMPROVE AGENT INSTRUCTIONS
              |
              v
      FUTURE IMPLEMENTATIONS
              |
              v
        BETTER CODE REVIEWS
              |
              v
        FEWER REPEATED MISTAKES
```

This is a feedback loop.

Every human review becomes an opportunity to improve the automated coding system.

That's why the developer says Retro makes human review more valuable.

---

# 12. New learnings about the `/retro` slash command

Here are the important concepts to remember.

| No. | Learning | Explanation |
|---|---|---|
| 1 | Session analysis | Retro analyzes previous coding sessions, not just the final code. |
| 2 | PR-based retrospective | You can ask Retro to analyze all sessions associated with a PR. |
| 3 | Subagent awareness | Retro can inspect subagent sessions created during code reviews. |
| 4 | Human feedback | Retro examines human PR comments to understand developer preferences. |
| 5 | Skill composition | Retro loads `/writing-for-agents` to understand instruction design. |
| 6 | Token consumption | Analyzing multiple sessions can be expensive. |
| 7 | Parallelization | Use multiple subagents to analyze large numbers of sessions. |
| 8 | Human judgment | Retro recommendations should be reviewed before implementation. |
| 9 | Coding standards | Repeated human feedback should become explicit coding standards. |
| 10 | Repository hygiene | Remove outdated examples that teach agents undesirable patterns. |
| 11 | Continuous improvement | Each retrospective should improve future implementations. |
| 12 | Avoid improvement loops | Don't let an agent endlessly modify its own workflows without human judgment. |

---

# 13. How does `/retro` relate to other slash commands?

Let's connect everything you've learned so far.

```text
                   DEVELOPMENT TASK
                          |
                          v
                    IMPLEMENTATION
                          |
                          v
                   AI CODING AGENT
                          |
                          v
                  IMPLEMENT FEATURE
                          |
                          v
                      /pr
                          |
                          v
                  CREATE PULL REQUEST
                          |
                          v
                   /code-review
                          |
                          v
                 REVIEW CODE CHANGES
                          |
                          v
                 SPAWN SUBAGENTS
                          |
                          v
                IDENTIFY CODE ISSUES
                          |
                          v
                  FIX REVIEW ISSUES
                          |
                          v
                  HUMAN CODE REVIEW
                          |
                          v
                  ADD PR COMMENTS
                          |
                          v
                      /retro
                          |
                          v
                ANALYZE ALL SESSIONS
                          |
                          v
               IDENTIFY PROCESS GAPS
                          |
                          v
             UPDATE CODING_STANDARDS.md
                          |
                          v
                 UPDATE AGENT SKILLS
                          |
                          v
                  IMPROVE CODEBASE
                          |
                          v
                NEXT DEVELOPMENT TASK
                          |
                          v
                  BETTER AI OUTPUT
```

Notice the difference:

- `/pr` manages the pull request.
- `/code-review` improves the current code.
- `/retro` improves the development process.

These skills complement one another.

---

# 14. Practical example: How you could use Retro in a real project

Imagine you're developing a Spring Boot application with:

- Java
- Spring Boot
- PostgreSQL
- Kafka
- REST APIs
- Feign clients
- OAuth2
- Unit tests

During five different PRs, you repeatedly identify these issues:

| PR | Human review observation |
|---|---|
| PR 1 | Business logic is written inside controllers. |
| PR 2 | Feign clients don't follow the common error-handling pattern. |
| PR 3 | Tests directly depend on implementation details. |
| PR 4 | Exceptions are swallowed instead of being handled properly. |
| PR 5 | OAuth token handling is duplicated across services. |

You can run:

```text
/retro Analyze all sessions associated with PRs 1, 2, 3, 4 and 5. Identify recurring implementation mistakes, missing coding standards, and opportunities to improve our agent instructions.
```

Retro could identify recurring patterns and recommend rules such as:

```md
## Controller responsibilities

Controllers should handle HTTP requests and responses.
Business logic must reside in the service layer.

## Feign client conventions

All Feign clients must follow the shared error-handling
and authentication conventions.

## Testing conventions

Tests should interact with public module interfaces
rather than internal implementation details.

## Exception handling

Never silently swallow exceptions.
Use structured error handling and appropriate logging.

## OAuth2

Use the shared OAuth2 token-management abstraction
instead of implementing token retrieval independently.
```

These are illustrative standards, not rules from the lesson.

The important idea is that repeated human feedback becomes reusable project knowledge.

---

# 15. Quiz answers and explanations

The lesson contains two questions.

### Question 1

A Retro report proposes five fixes. One adds a heavy extra step to your code review skill that you think is overkill. What do you do?

**Correct answer: B — Read the report and tell the agent which fixes to skip.**

Why?

Retro provides recommendations, not mandatory instructions.

The human reviewer decides what should be implemented.

### Question 2

Your PR comments ask for code that explains itself instead of comments, yet the agent keeps adding banner comments.

Retro discovers banners in five existing modules. Where does the fix belong?

**Correct answer: A — Add a rule to the standards and delete the copied banners.**

Why?

You need to address both:

1. The missing instruction.
2. The misleading existing examples.

---

# 16. Important concepts to remember for interviews and real development

| Concept | Meaning |
|---|---|
| Retrospective | Analyzing previous work to identify improvements. |
| Coding standards | Documented rules for maintaining code quality. |
| Comment drift | When comments become inconsistent with actual code. |
| Branded types | Creating semantically distinct types from the same primitive type. |
| Encapsulation | Hiding internal implementation behind public interfaces. |
| Coupling | The degree of dependency between different components. |
| ADR | Architecture Decision Record documenting architectural decisions. |
| Skill composition | Using one skill within another skill's workflow. |
| Subagent | An independent agent with its own context window. |
| Feedback loop | Using previous outcomes to improve future work. |
| Context window | The information an AI model can process in a given context. |

---

# 17. My final takeaway: The bigger picture

There is a deeper engineering principle behind this entire lesson.

Traditional software development often follows:

```text
Developer writes code
       |
       v
Code review
       |
       v
Fix issues
       |
       v
Merge PR
```

AI-assisted software development introduces another layer:

```text
Developer defines requirements
       |
       v
AI agent implements code
       |
       v
Automated review
       |
       v
Human review
       |
       v
Retro analyzes the process
       |
       v
Improve coding standards
       |
       v
Improve agent instructions
       |
       v
Improve repository examples
       |
       v
Future AI agents produce better code
```

This changes the role of a software engineer.

You are no longer just reviewing code.

You are also designing the environment, instructions, standards and feedback mechanisms that determine how AI agents produce code.

**The most important lesson to remember:**

> Don't repeatedly correct the same mistake in different PRs. Identify the underlying reason, encode the correction into your coding standards, and fix the examples that teach the wrong behaviour.

That's the real purpose of `/retro`.

---

## 18. Quick revision notes

If you want to revise this lesson in two minutes, remember these seven points:

1. `/retro` analyzes previous coding sessions and identifies process improvements.
2. It can inspect implementation sessions, PR sessions, code reviews, subagents and human comments.
3. It loads `/writing-for-agents` to understand how to improve agent instructions.
4. Retro can be token-intensive; use subagents for large retrospectives.
5. Never blindly implement every recommendation. Human judgment is essential.
6. Convert repeated human feedback into `CODING_STANDARDS.md`.
7. Update both the standards and existing code so future agents learn the correct patterns.

**Where this lesson fits in your AI coding journey:** You are moving from simply asking AI to write code toward engineering a system in which AI can consistently produce maintainable, reviewable code.
