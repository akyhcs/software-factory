# Testing Out the Code Review Skill — Solution Explained

This lesson is particularly important because it shows what happens **after `/code-review` identifies problems**.

In the previous lesson, we learned how to execute the skill. In this lesson, we see how the agent:
1. Reviews the PR against coding standards.
2. Reviews the PR against the specification.
3. Identifies bugs and code smells.
4. Fixes issues autonomously.
5. Asks for human judgement when necessary.
6. Updates the PR description.
7. Pushes the fixes to GitHub.

Let's understand the complete execution.

# 1. How `/code-review` actually works internally

The first thing the agent does is identify its **fixed point**.

### What is a fixed point?

A fixed point is the reference point against which the agent evaluates changes.

In this example:

```text
PR #34
   |
   v
Base branch: main
   |
   v
Compare main against PR changes
   |
   v
Identify modifications
   |
   v
Review the modifications
```

Why is this important?

Suppose `main` contains 100 files and PR #34 modifies 8 files.

The agent should focus on the changes introduced by PR #34 rather than reviewing the entire repository unnecessarily.

The base branch provides the comparison boundary.

# 2. Parallel review using background agents

This is one of the most interesting architectural concepts in this lesson.

Instead of performing both reviews sequentially, the main agent launches two background agents.

```text
                  MAIN AGENT
                      |
                      |
                /code-review
                      |
                      v
              Identify Fixed Point
                      |
                 main branch
                      |
                      v
               Launch Agents
                      |
           +----------+----------+
           |                     |
           v                     v
    BACKGROUND AGENT 1    BACKGROUND AGENT 2
           |                     |
           v                     v
     STANDARDS REVIEW        SPEC REVIEW
           |                     |
           v                     v
     CODING_STANDARDS.md    GitHub Issue #35
           |                     |
           v                     v
     Standards Report       Spec Report
           |                     |
           +----------+----------+
                      |
                      v
              MAIN AGENT RECEIVES
                  BOTH REPORTS
                      |
                      v
               FIX IDENTIFIED ISSUES
```

### Why background agents?

Because the two reviews are largely independent.

The standards agent checks engineering quality.

The specification agent checks functional correctness.

Running them concurrently reduces review time.

**New learning: Parallel Agent Execution**

A parent agent can delegate independent tasks to background agents and collect their results.

This is useful when:
- Tasks are independent.
- Each task requires a different context.
- Tasks can execute simultaneously.
- Results can be consolidated later.

# 3. Standards Review — What problems did it identify?

The agent found two categories of issues.

## A. Direct violations of documented standards

These are relatively straightforward because the repository already defines the expected behaviour.

| Issue | What was wrong | Expected correction |
|---|---|---|
| Error handling | Missing lesson returned an error instead of throwing | Follow the response rule in `CODING_STANDARDS.md` |
| Terminology | Used Learner | Use Student |
| Privacy | Instructors could read Student Notes | Notes must remain private |
| Comments | Around 12 comments contradicted the code | Correct or remove misleading comments |

Notice something important.

The agent isn't simply checking whether the code compiles.

It is checking whether the implementation follows the repository's engineering and product conventions.

### Particularly important: Privacy violation

The glossary defined:

```text
Notes are private to the Student who wrote them.
```

But the implementation allowed Instructors to read those Notes.

This is a serious specification and privacy violation.

The implementation technically worked, but its behaviour contradicted the product's promise.

This demonstrates why coding standards and specification reviews are both necessary.

## B. Code smells and judgement calls

The agent also identified problems that aren't necessarily direct violations of documented rules.

| Code smell | Meaning |
|---|---|
| Duplicated code | Similar implementation exists in multiple places |
| N+1 queries | One initial query triggers additional queries for individual records |
| Business logic inside routes | Business logic is tightly coupled to HTTP route handlers |
| Missing tests | Important functionality has no automated test coverage |
| Data clumps | Related data fields repeatedly appear together and may deserve a common abstraction |

### Let's understand N+1 queries

Suppose `/saved` retrieves 100 bookmarked lessons.

A bad implementation might execute:

```text
Query 1:
Get all bookmarked lessons.

Query 2:
Get lesson details for bookmark 1.

Query 3:
Get lesson details for bookmark 2.

...

Query 101:
Get lesson details for bookmark 100.
```

Total:

```text
1 + 100 = 101 database queries
```

A better implementation might use a JOIN:

```sql
SELECT
    b.lesson_id,
    l.title,
    l.description
FROM bookmarks b
JOIN lessons l
    ON b.lesson_id = l.id
WHERE b.user_id = ?;
```

Now the application can retrieve the required information with one query.

### What are data clumps?

Suppose two files contain:

```typescript
{
  body: string;
  updatedAt: Date;
}
```

These fields repeatedly appear together.

The agent identifies that they might belong in a reusable type.

For example:

```typescript
type NoteContent = {
  body: string;
  updatedAt: Date;
};
```

This is a code smell rather than necessarily a bug.

**Important learning:** The `/code-review` skill has built-in knowledge of common code smells, inspired partly by Martin Fowler's book *Refactoring*.

Therefore, it can identify certain design problems even without a `CODING_STANDARDS.md` file.

# 4. Understanding the two types of review findings

This is an important distinction.

| Finding | Agent's responsibility |
|---|---|
| Clear standards violation | Fix it |
| Clear specification violation | Fix it |
| Obvious bug | Fix it |
| Architectural trade-off | Ask for judgement |
| Potentially risky database decision | Discuss with developer |
| Ambiguous business requirement | Ask for clarification |

The instructor reviews the judgement calls and tells the agent:

```text
With the standards judgement calls,
all of those seem like things we should fix.

So please go ahead.
```

This is an example of **human-in-the-loop engineering**.

The agent does the investigation, but the human retains control over decisions involving trade-offs.

---

# 5. Specification Review — What did it identify?

Now let's examine the second report.

The agent compared the implementation with the original GitHub Issue #35.

It identified three categories.

### A. Missing or partially implemented requirements

| Requirement | Problem |
|---|---|
| Display last edited time | Lesson page didn't show when the Note was last edited |
| Note placement | Note box appeared below lesson content instead of below the video |

These are examples of specification drift.

The developer implemented something, but not exactly what was requested.

### B. Unrequested functionality

The implementation introduced:

```text
Instructor
    |
    v
Student Notes section
```

But the original specification never requested this.

Worse, this violated the privacy requirement.

The agent correctly identified unnecessary functionality.

### C. Incorrect implementation

Two particularly important issues:

**1. Incorrect character limit**

```text
Expected: 2000 characters
Actual:   5000 characters
```

**2. Missing content access validation**

Neither bookmark nor note actions checked whether the user had permission to access the lesson.

This is a security problem.

Imagine:

```text
User A
  |
  v
Signed in
  |
  v
Attempts to bookmark Lesson 500
  |
  v
Has no access to Lesson 500
  |
  v
Application accepts request
```

The correct implementation should validate access before allowing the operation.

The agent introduced:

```typescript
requireContentAccess()
```

The flow becomes:

```text
User Request
     |
     v
Authenticate User
     |
     v
Check Content Access
     |
     +------+
     |      |
   Allow   Deny
     |      |
     v      v
 Execute   Reject
 Action    Request
```

This is an important security improvement.

---

# 6. What changes did the agent actually make?

The agent didn't stop after producing reports.

It implemented the fixes.

The changes included:

1. Creating new modules.
2. Extracting bookmark and note logic.
3. Adding automated tests.
4. Fixing validation.
5. Adding content access checks.
6. Correcting privacy behaviour.
7. Fixing specification deviations.

One particularly important improvement was moving business logic out of route files.

### Before

```text
Lesson Route
    |
    +-- Bookmark Logic
    |
    +-- Note Logic
    |
    +-- Validation
    |
    +-- Database Operations
```

Everything was coupled to the route.

### After

```text
             LESSON ROUTE
                  |
          +-------+-------+
          |               |
          v               v
    Bookmark Module   Note Module
          |               |
          v               v
    Business Logic   Business Logic
          |               |
          v               v
        Tests           Tests
          |               |
          +-------+-------+
                  |
                  v
               Database
```

This improves maintainability and testability.

---

# 7. Understanding the saveNote pseudocode

This is one of the most useful technical details in the lesson.

The agent updated the PR description to reflect the actual validation logic.

```text
saveNote(body)
  trim
  if empty          → refuse "Write something before saving your note"
  if > 2000 chars   → refuse "Note must be 2000 characters or fewer"
  insert, on conflict (user, lesson) → replace body, move updatedAt on
```

Let's understand each operation.

| Operation | Explanation |
|---|---|
| Trim | Remove leading and trailing whitespace |
| Empty validation | Don't allow empty Notes |
| Character validation | Maximum 2000 characters |
| Insert | Create a new Note |
| On conflict | Handle an existing Note for the same user and lesson |
| Replace body | Update the existing Note |
| Update timestamp | Refresh `updatedAt` |

The database operation is particularly interesting.

Imagine the unique constraint is:

```sql
UNIQUE (user_id, lesson_id)
```

This ensures that one Student can have only one Note per lesson.

An upsert operation can implement this:

```sql
INSERT INTO notes (
    user_id,
    lesson_id,
    body,
    updated_at
)
VALUES (?, ?, ?, CURRENT_TIMESTAMP)

ON CONFLICT (user_id, lesson_id)
DO UPDATE SET
    body = EXCLUDED.body,
    updated_at = CURRENT_TIMESTAMP;
```

This avoids creating duplicate Notes.

**New learning: Upsert**

Upsert combines INSERT and UPDATE behaviour.

If a record doesn't exist, insert it.

If it already exists, update it.

---

# 8. The Foreign Key discussion — Why did the agent ask?

This is an important database design decision.

The agent found foreign keys configured with:

```sql
ON DELETE NO ACTION
```

What does this mean?

Suppose we have:

```text
users
  |
  | user_id
  |
  v
notes
```

A Note references a User.

If someone attempts to delete a User who still has Notes, the database prevents the deletion.

### Three possible approaches

| Option | Behaviour | When useful |
|---|---|---|
| ON DELETE CASCADE | Delete related Notes automatically | When child records should not survive parent deletion |
| ON DELETE SET NULL | Set the foreign key to NULL | When child records should survive without a parent |
| ON DELETE NO ACTION | Prevent deletion when dependent records exist | When deletion must be explicitly controlled |

### My interpretation of the instructor's decision

The instructor wasn't confident about the correct database behaviour.

Rather than letting the agent make an irreversible architectural assumption, he started a discussion.

This is the right approach.

The correct choice depends on:
- Data retention requirements.
- User deletion policies.
- Privacy requirements.
- Whether Notes need to survive account deletion.
- Whether deletion should be handled through application-level workflows.

**Important:** `NO ACTION` is not automatically a bug. It can be intentional.

The agent should investigate the data lifecycle before recommending a change.

---

# 9. The agent uses another skill: `/pr`

This is another important learning.

The developer asks:

```text
I would like you to update the PR description.
```

The agent recognizes that this is a separate task.

Instead of manually constructing the PR description, it invokes the `/pr` skill.

Workflow:

```text
              MAIN AGENT
                   |
                   v
          User requests PR update
                   |
                   v
           Identify required task
                   |
                   v
             Invoke /pr
                   |
                   v
          Analyze PR changes
                   |
                   v
          Rewrite PR description
                   |
                   v
           Update GitHub PR
```

This demonstrates that an agent can use multiple specialized skills during one workflow.

Previously:

- `/code-review` handled reviewing and fixing.
- `/pr` handled PR description generation.

The main agent orchestrates both.

---

# 10. Pushing the fixes to GitHub

After reviewing the changes and discussing the database decision, the instructor asks:

```text
Okay, that all sounds good.
Now, can you push to the PR yourself?
No need for a follow up issue.
```

The agent pushes the changes to PR #34.

The final workflow:

```text
          ORIGINAL PR #34
                 |
                 v
            /code-review
                 |
        +--------+--------+
        |                 |
        v                 v
  Standards Review    Spec Review
        |                 |
        +--------+--------+
                 |
                 v
          Identify Issues
                 |
                 v
           Fix the Code
                 |
                 v
           Add New Tests
                 |
                 v
          Human Decisions
                 |
                 v
             Invoke /pr
                 |
                 v
        Update PR Description
                 |
                 v
          Push Changes
                 |
                 v
           UPDATED PR #34
                 |
                 v
           HUMAN REVIEW
                 |
                 v
           MERGE DECISION
```

---

# 11. Merge Danger — Understanding the remaining risks

The instructor mentions two concepts:

- Door is still one-way.
- Privacy is still the blast radius.

Let's understand them.

### Door is one-way

This refers to the difficulty of reversing a decision or change.

For example, database schema changes, data deletion, and irreversible migrations can have significant consequences.

### Privacy is the blast radius

The impact of exposing private information can be substantial.

Previously:

```text
Student writes private Note
          |
          v
     Database
          |
          v
   Instructor can read it
```

After the fix:

```text
Student writes private Note
          |
          v
     Database
          |
          v
  Only Student can read it
```

The Instructor and Platform Admin views can no longer read Note bodies.

This reduces the privacy risk.

However, this doesn't mean the PR is automatically safe to merge. Human review and security validation are still required.

---

# 12. Complete list of new learnings

| # | Concept | What to remember |
|---|---|---|
| 1 | Fixed point | Base branch used as the review reference |
| 2 | Parallel agents | Standards and specification reviews run independently |
| 3 | Background agents | Delegate independent tasks to separate agents |
| 4 | Code smells | Detect structural problems beyond documented standards |
| 5 | Data clumps | Repeated groups of related fields may need abstraction |
| 6 | N+1 queries | Avoid unnecessary database round trips |
| 7 | Human-in-the-loop | Humans decide ambiguous engineering trade-offs |
| 8 | Specification drift | Implementation can differ from original requirements |
| 9 | Access validation | Verify permissions before performing operations |
| 10 | Upsert | Insert a record or update it if it already exists |
| 11 | Skill orchestration | `/code-review` can invoke `/pr` |
| 12 | PR automation | Agent can update and push changes to GitHub |
| 13 | Merge danger | Evaluate irreversible changes and potential impact |
| 14 | Evidence-based review | Automated tests provide evidence that fixes work |

---

# 13. Updated Wayfinder / Agentic Engineering Workflow

Let's combine everything from the previous lessons.

```text
                  PRODUCT IDEA
                       |
                       v
                   WAYFINDER
                       |
                       v
                    /grill
                       |
                       v
                 /to-spec
                       |
                       v
                SPECIFICATION
                       |
                       v
                GITHUB ISSUE
                       |
                       v
                 /to-tickets
                       |
                       v
              IMPLEMENTATION TICKETS
                       |
                       v
               /implement-spec
                       |
                       v
              IMPLEMENTATION CODE
                       |
                       v
                  /code-review
                       |
              +--------+--------+
              |                 |
              v                 v
        STANDARDS REVIEW    SPEC REVIEW
              |                 |
              v                 v
        CODE SMELLS         MISSING FEATURES
        ARCHITECTURE        INCORRECT LOGIC
        ERROR HANDLING      SECURITY ISSUES
              |                 |
              +--------+--------+
                       |
                       v
                FIX IDENTIFIED
                    ISSUES
                       |
                       v
                  ADD TESTS
                       |
                       v
              HUMAN JUDGEMENT
                       |
                       v
                    /pr
                       |
                       v
              UPDATE PR DESCRIPTION
                       |
                       v
                 PUSH CHANGES
                       |
                       v
                 HUMAN REVIEW
                       |
                       v
                  MERGE PR
```

## 14. What is the biggest architectural takeaway?

There are three different responsibilities in this workflow:

**1. Implementation Agent**

Responsible for building the feature according to the specification.

**2. Review Agent**

Responsible for independently checking the implementation against standards and specifications, then fixing issues.

**3. Human Engineer**

Responsible for reviewing the final implementation, making architectural decisions, evaluating risks, and approving the merge.

This separation is important because the agent that writes code shouldn't be the only authority deciding whether that code is correct.

---

### What comes next?

The instructor deliberately hasn't performed a human review of the changed files yet.

That is the next important stage.

**Remember this principle:**

Automated review improves code quality, automated tests provide evidence, but human review provides the final engineering judgement.

The next lesson will help connect all three.
