# Testing Out the Code Review Skill — Complete Explanation

This lesson demonstrates how to use the `/code-review` skill to automatically review a Pull Request, identify problems, fix them, and escalate only unresolved issues to a human reviewer.

The most important concept is:

**An automated code review agent should not merely identify problems. It should fix the problems it can confidently resolve.**

Let's break down the workflow.

## 1. What are we trying to achieve?

Imagine a developer creates a PR:

**PR #34 — Add bookmarks and notes in one diff**

The PR contains low-quality code:
- Incorrect implementation.
- Missing edge-case handling.
- Violations of coding standards.
- Potential bugs.
- Deviations from the original specification.

Traditionally, a human reviewer would identify all these issues and send comments to the developer.

This creates unnecessary work.

Instead, we introduce an automated review agent.

The agent:
1. Reads the PR.
2. Understands the original specification.
3. Reviews the code against coding standards.
4. Identifies issues.
5. Fixes issues where possible.
6. Escalates uncertain issues to humans.

---

## 2. Understanding the complete workflow

There are three important components.

| Component | Purpose |
|---|---|
| PR #34 | Contains the implementation that needs reviewing |
| GitHub Issue #35 | Contains the original specification |
| `/code-review` | Agent skill that reviews and fixes the implementation |

### Architecture diagram

```text
             DEVELOPER
                 |
                 |
                 v
       Creates Pull Request
                 |
                 v
       PR #34: Bookmarks & Notes
                 |
                 |
                 v
       +----------------------+
       |   CODE REVIEW AGENT  |
       |                      |
       |   /code-review       |
       +----------------------+
                 |
        +--------+--------+
        |                 |
        v                 v
  CODING STANDARDS    SPECIFICATION
        |                 |
        v                 v
  Check code quality   GitHub Issue #35
        |                 |
        +--------+--------+
                 |
                 v
         IDENTIFY ISSUES
                 |
                 v
       +---------------------+
       |  CAN AGENT FIX IT?  |
       +---------------------+
                 |
          +------+------+
          |             |
         YES            NO
          |             |
          v             v
    Fix the code    Escalate to
                    human reviewer
          |             |
          +------+------+
                 |
                 v
          UPDATED PR
                 |
                 v
           HUMAN REVIEW
                 |
                 v
          MERGE DECISION
```

---

## 3. Step 1: Identify the Pull Request

First, open GitHub and identify the PR you want to review.

In this lesson:

```text
PR #34
Title: Add bookmarks and notes in one diff
```

Your PR number might be different.

The agent needs this number to identify the correct changes.

---

## 4. Step 2: Make the specification available

This is one of the most important learning points.

Why do we need a specification?

Suppose a developer implements a bookmark feature.

The implementation might technically work, but the developer could have:
- Ignored an important requirement.
- Implemented incorrect business logic.
- Missed an edge case.
- Made assumptions that were never approved.

A code review based exclusively on coding standards cannot reliably identify all these problems.

Therefore, we need two types of reviews.

**Review 1: Coding Standards**

Checks:
- Code quality.
- Naming conventions.
- Error handling.
- Architecture.
- Maintainability.

**Review 2: Specification Compliance**

Checks:
- Does the implementation satisfy the requirements?
- Are all requested features implemented?
- Are edge cases covered?
- Does the implementation follow the intended behaviour?

### Getting the specification

The instructor provides a GitHub Gist containing the original specification.

You execute:

```bash
gh issue create \
  --title "Bookmarks and Notes" \
  --body "$(gh gist view ab4bc7adcc8a473054fdd9221d20359f --raw --filename bookmarks-and-notes.md)"
```

Let's understand the command.

| Command | Purpose |
|---|---|
| `gh issue create` | Creates a GitHub issue |
| `--title` | Sets the issue title |
| `gh gist view` | Reads the GitHub Gist |
| `--raw` | Retrieves the raw content |
| `--filename` | Specifies the file to retrieve |
| `--body` | Uses the retrieved specification as the issue body |

The result:

```text
GitHub Issue #35

Title: Bookmarks and Notes

Body:
Original specification
- Requirements
- Expected behaviour
- Edge cases
- Implementation details
```

**Why create a GitHub issue instead of simply giving the agent the Gist URL?**

Because the review workflow is designed to use GitHub issues as the source of truth for specifications.

The agent can reference the issue directly.

---

## 5. Step 3: Execute the /code-review skill

Now comes the main part.

Open a fresh agent session.

Execute:

```text
/code-review PR #34 And fix what you find.
The original spec is issue number 35.
```

There are three important components in this prompt.

| Prompt component | Purpose |
|---|---|
| `PR #34` | Identifies which PR to review |
| `And fix what you find` | Instructs the agent to fix identified problems |
| `Issue number 35` | Provides the original specification |

### Why use a fresh agent session?

This is another important concept from the previous lessons.

A fresh session provides:
- Clean context.
- Less irrelevant conversation history.
- A focused review.
- Reduced influence from previous implementation discussions.

The reviewer should independently evaluate the implementation rather than simply agreeing with the agent that originally wrote it.

---

## 6. What exactly does the Code Review agent evaluate?

Think of the review as two independent dimensions.

```text
              CODE REVIEW
                   |
          +--------+--------+
          |                 |
          v                 v
    CODE QUALITY       SPEC COMPLIANCE
          |                 |
          v                 v
   Coding standards    Original requirements
   Architecture        Business logic
   Error handling      Expected behaviour
   Maintainability     Edge cases
          |                 |
          +--------+--------+
                   |
                   v
            REVIEW FINDINGS
                   |
                   v
             FIX THE CODE
```

For example:

Imagine the specification says:

```text
Requirement:

A user should be able to bookmark a note.

A user should not be able to bookmark
the same note twice.
```

But the developer implements:

```typescript
function bookmarkNote(noteId: string) {
  bookmarks.push(noteId);
}
```

Potential problem:

The implementation allows duplicate bookmarks.

The review agent should identify this discrepancy and fix it.

For example:

```typescript
function bookmarkNote(noteId: string) {
  if (!bookmarks.includes(noteId)) {
    bookmarks.push(noteId);
  }
}
```

This is a simplified illustration of specification-based code review.

---

## 7. Step 4: Review the agent's changes

After the agent finishes, don't immediately merge the PR.

You must inspect its modifications.

Check:

1. Did it identify the actual problems?
2. Did it fix the problems correctly?
3. Did it introduce new bugs?
4. Does the implementation still satisfy the specification?
5. Are there any unresolved issues requiring human judgement?

Finally, perform human review.

The agent improves the quality of the PR, but it does not replace the human's responsibility for approving the changes.

---

# 8. Important Learnings from This Lesson

Here are the concepts worth remembering.

| Concept | What you learned |
|---|---|
| Automated Code Review | Agents can review PRs automatically. |
| Specification-based Review | Code must be checked against the original requirements. |
| Coding Standards Review | Code must follow engineering standards. |
| Fresh Agent Session | Reviews should run with clean context. |
| Automatic Fixes | The agent should fix issues instead of just reporting them. |
| Human Escalation | Uncertain issues should be passed to human reviewers. |
| GitHub Issues | Specifications can be stored in issues and referenced by agents. |

## 9. How this connects with the previous Wayfinder lessons

Let's connect the concepts you've learned so far.

```text
              PRODUCT REQUIREMENTS
                      |
                      v
                  WAYFINDER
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
               IMPLEMENTED CODE
                      |
                      v
                 CREATE PR
                      |
                      v
                 /code-review
                      |
             +--------+--------+
             |                 |
             v                 v
       CODING STANDARDS   SPEC COMPLIANCE
             |                 |
             +--------+--------+
                      |
                      v
                AUTOMATIC FIXES
                      |
                      v
                 HUMAN REVIEW
                      |
                      v
                   MERGE
```

### New slash command learned

`/code-review`

**Purpose:** Review an existing Pull Request against coding standards and its original specification, fix identified issues, and escalate unresolved concerns.

**Important distinction:**

- `/implement-spec` → Implements the specification.
- `/code-review` → Reviews the implementation and fixes problems.

The first skill creates the implementation. The second independently evaluates its quality.

---

### My biggest takeaway

The philosophy behind this entire workflow is:

**Don't make humans review problems that an agent can confidently identify and fix.**

Humans should spend their time on architectural decisions, business logic, trade-offs, security implications, and issues requiring engineering judgement.

That is the real purpose of introducing automated code review into an agentic software engineering workflow.
