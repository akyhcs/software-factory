# Running the PR Skill Solution — Detailed Explanation

This lesson demonstrates how an AI coding agent uses the `/pr` skill to review a completed implementation and prepare a meaningful Pull Request (PR).

The important learning is that **a PR skill is not just a tool for generating a PR description. It acts as an initial engineering reviewer that identifies risks, inconsistencies, missing tests, and potential architectural problems.**

Let's break it down.

## 1. What is the starting situation?

The developer has already implemented a Bookmarks and Notes feature.

However, the implementation landed as one large diff.

The code contains:
- Bookmark functionality.
- Lesson notes.
- A saved page.
- Instructor access to student notes.
- Database migrations.

The `/pr` skill has already been created and is available to the agent.

The developer asks:

```text
Could you take PR number 34 and write a PR body for it?
```

Notice something important: The developer doesn't explicitly say:

```text
Load the PR skill.
```

The agent automatically discovers and loads the `/pr` skill.

**Learning:** A well-configured agent can identify when a skill is relevant and invoke it without requiring the developer to explicitly call the slash command.

---

## 2. What does the PR skill actually do?

The agent doesn't immediately generate a PR description.

First, it gathers evidence.

Its workflow looks approximately like this:

```text
             DEVELOPER
                 |
                 |
                 v
       "Write a PR body for PR 34"
                 |
                 v
          AI CODING AGENT
                 |
                 v
          LOAD /pr SKILL
                 |
                 v
       INSPECT PULL REQUEST
                 |
        +--------+--------+
        |                 |
        v                 v
    CODE DIFF         PROJECT CONTEXT
        |                 |
        |                 |
        v                 v
  Identify changes    Read glossary
        |             Understand domain
        |                 |
        +--------+--------+
                 |
                 v
          GATHER EVIDENCE
                 |
          +------+------+ 
          |             |
          v             v
       Typecheck      Test Suite
          |             |
          +------+------+
                 |
                 v
         IDENTIFY RISKS
                 |
                 v
         GENERATE PR BODY
                 |
                 v
          HUMAN REVIEW
```

There are two important aspects here.

**A. Automated verification**

The agent runs:
- Typecheck.
- Test suite.

This helps establish whether the implementation passes existing automated checks.

**B. Code inspection**

The agent examines the actual changes and identifies:
- Missing functionality.
- Architectural concerns.
- Database migration risks.
- Privacy contradictions.
- Performance problems.

This is more valuable than simply checking whether the tests pass.

---

## 3. Why does the glossary matter?

One interesting detail in this lesson is the distinction between:

- Students
- Learners

The PR skill checks the project's glossary to understand its domain terminology.

For example:

```text
PROJECT GLOSSARY

Student:
A person enrolled in a course.

Instructor:
A person responsible for teaching a course.

Bookmark:
A saved lesson reference.

Note:
Private content written by a student.
```

Suppose the developer's implementation uses the term `Learner`, but the project consistently uses `Student`.

The agent should follow the established terminology.

Why?

Because terminology is part of the domain model.

Consistent language improves:
- Code readability.
- API naming.
- Database naming.
- Documentation.
- Communication between developers.

**New learning:** An agent should understand the project's domain language, not just its programming language.

---

# 4. Understanding the generated PR body

The PR body contains several important sections.

Let's understand each one.

### A. Summary

The agent summarizes the implementation.

```text
Lesson Viewer
    |
    +-- Bookmark Toggle
    |
    +-- Lesson Notes

Sidebar
    |
    +-- Saved Page

Saved Page
    |
    +-- Bookmarks
    +-- Notes

Instructor Roster
    |
    +-- Student Notes

Database
    |
    +-- bookmarks table
    +-- notes table
```

The important thing is that the agent communicates the implementation in terms of product functionality.

It doesn't simply say:

"Added five React components and two database tables."

It explains what the changes mean to the application.

### B. Weak Evidence

This is one of the most important sections.

The agent reports:

```text
Typecheck: PASS

Existing Tests: PASS

Tests covering bookmarks: NONE

Tests covering notes: NONE
```

Notice the distinction.

Passing existing tests doesn't mean the newly implemented functionality works correctly.

For example:

```text
Existing tests
      |
      v
All passing
      |
      v
But no bookmark tests
      |
      v
Bookmark functionality remains unverified
```

This is an important engineering principle:

**Passing tests provide evidence only for the behavior they actually test.**

The agent honestly communicates the weakness instead of pretending everything is verified.

---

# 5. Merge Danger — Understanding One-Way Doors

This is probably the most important architectural lesson.

The migration introduces two new database tables:

```sql
CREATE TABLE bookmarks (...);

CREATE TABLE notes (...);
```

The migration is numbered `0012`.

The agent identifies this as a one-way door.

Why?

Imagine the following scenario:

1. The feature is deployed.
2. Students start writing notes.
3. Hundreds of students save personal notes.
4. A production issue forces the team to roll back the deployment.

What happens to those notes?

There are two possibilities:

**Option A: Keep the tables**

The application rolls back, but the database tables remain.

**Option B: Delete the tables**

All student notes are permanently deleted.

This is why database migrations involving user-generated data require additional consideration.

The agent correctly identifies that rollback isn't necessarily harmless.

### One-way door vs Two-way door

| Two-way door | One-way door |
|---|---|
| Easy to reverse | Difficult to reverse |
| Limited consequences | Potential permanent consequences |
| Usually low risk | Requires careful review |
| Example: UI styling change | Example: deleting user-generated data |

**Learning:** A successful deployment isn't just about whether the new code works. We must also understand what happens when we need to reverse it.

---

# 6. Privacy Contradiction

The agent discovers an interesting contradiction.

The glossary says:

```text
A student's note is private
to the student who wrote it.
```

But the implementation says:

```text
Instructor Student Roster
        |
        v
Displays student notes
        |
        v
Instructor can see every student's notes
```

These two requirements conflict.

Consider this:

Student A writes:

```text
My personal understanding of this lesson...
```

Student B writes:

```text
Questions I need to ask the instructor...
```

Should the instructor automatically see these notes?

The glossary says no, because the notes are private.

But the implementation appears to allow it.

This is a significant product and security concern.

The agent has discovered a mismatch between:

- Product requirements.
- Domain definitions.
- Actual implementation.

This is exactly the kind of problem that can escape ordinary typechecking.

---

# 7. Other Technical Risks

The agent identifies two additional problems.

### A. N+1 Query Problem

Suppose the `/saved` page displays 100 bookmarks.

The implementation executes approximately three queries per bookmark or note.

That could result in:

```text
Fetch bookmarks
       |
       v
For each bookmark:
       |
       +--> Query lesson
       |
       +--> Query additional data
       |
       +--> Query related information
```

For 100 bookmarks:

Approximately 300 queries.

This is an N+1-style performance problem.

A better approach is to fetch the required data using joins or batched queries.

For example:

```sql
SELECT
    b.id,
    b.created_at,
    l.id AS lesson_id,
    l.title
FROM bookmarks b
JOIN lessons l
    ON b.lesson_id = l.id
WHERE b.user_id = ?;
```

Instead of querying each lesson individually, retrieve the related data together.

### B. Foreign Key Deletion Problem

The agent also identifies:

```sql
ON DELETE NO ACTION
```

The relationships look like this:

```text
BOOKMARKS
    |
    +---- lesson_id
    |
    +---- user_id

NOTES
    |
    +---- lesson_id
    |
    +---- user_id
```

If a referenced lesson or user is deleted, the database may reject the deletion because dependent records still exist.

The developer needs to decide the correct deletion policy.

Possible approaches:

- `CASCADE`: Delete dependent records automatically.
- `SET NULL`: Remove the relationship while retaining the record, if the column permits it.
- `NO ACTION`: Prevent deletion while dependent records exist.

The correct choice depends on the product's data-retention and privacy requirements.

---

# 8. What is the actual outcome of running `/pr`?

Let's consolidate everything.

| Area | Agent's finding |
|---|---|
| Feature implementation | Bookmarks and Notes added |
| Domain terminology | Correctly uses Students |
| Typecheck | Passed |
| Existing tests | Passed |
| Feature-specific tests | Missing |
| Database migration | One-way door |
| Privacy | Contradiction identified |
| Performance | N+1 query problem |
| Database relationships | Deletion restrictions |

The interesting part is that the `/pr` skill didn't spend a huge amount of effort, but it discovered several meaningful problems.

This tells us something about the value of skills.

A well-designed skill gives the agent a repeatable engineering workflow instead of relying entirely on whatever approach it happens to choose.

---

# 9. What should happen next?

The author makes an important observation:

We shouldn't immediately spend human engineering effort reviewing a PR that already appears to have several problems.

Instead, we should run another engineering workflow to investigate and potentially resolve these issues.

The process becomes:

```text
          IMPLEMENTATION
                |
                v
             /pr SKILL
                |
                v
         GENERATE PR BODY
                |
                v
         IDENTIFY PROBLEMS
                |
       +--------+---------+
       |        |         |
       v        v         v
    Privacy   N+1      Missing
    Issues    Queries   Tests
       |        |         |
       +--------+---------+
                |
                v
        FURTHER AUTOMATED
            REVIEW
                |
                v
          HUMAN REVIEW
                |
                v
          MERGE DECISION
```

The next workflow should investigate the problems rather than blindly accepting the PR.

---

## 10. New Learnings from This Lesson

Here are the important concepts to retain.

| Concept | What you learned |
|---|---|
| Skill discovery | Agent can automatically load a relevant skill |
| PR automation | PR generation can include code inspection and verification |
| Domain glossary | Agent uses project terminology consistently |
| Evidence-based review | Typecheck and tests provide limited evidence |
| Weak evidence | Passing tests don't guarantee new functionality works |
| One-way doors | Some database changes are difficult to reverse |
| Privacy review | Implementation must respect product privacy requirements |
| N+1 queries | Repeated database queries can create performance problems |
| Foreign keys | Referential integrity affects deletion behavior |
| Human review | AI-generated PR analysis doesn't replace engineering judgment |

### My biggest takeaway

There are three different responsibilities here:

1. **Implementation:** Build the feature.
2. **PR skill:** Explain the changes and identify potential problems.
3. **Human review:** Evaluate the risks and decide whether the implementation is acceptable.

The important distinction is that the `/pr` skill is not approving the PR. It is preparing the developer to make a better engineering decision.

**One principle worth remembering:**

> A PR that passes typechecking and existing tests is not necessarily a PR that is safe to merge.
