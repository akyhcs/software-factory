# The PR Skill — Complete Explanation

This lesson introduces an important concept in AI-assisted software engineering: **How do we make code reviews faster, more reliable, and better prioritized when AI agents are writing most of our code?**

The central idea is that writing code is only one part of software development. Reviewing the code before merging it is equally important.

The lesson introduces a reusable agent skill called `pr`, which standardizes how AI agents prepare Pull Request (PR) descriptions.

Let's break it down.

---

# 1. What problem are we trying to solve?

Imagine you ask an AI coding agent:

> Implement an in-app notification system.

The agent:
1. Explores the codebase.
2. Creates the necessary components.
3. Implements the backend.
4. Adds database changes.
5. Runs tests.
6. Creates a Pull Request.

Now you need to review its work.

But there is a problem.

AI agents are often poor at writing PR descriptions.

They might produce something like:

```text
Implemented notification functionality.

Changes:
- Added notification service.
- Updated notification components.
- Modified API.
- Added tests.
- Fixed some bugs.
```

This description doesn't tell you much.

As a reviewer, you still need to:
- Understand why the changes were made.
- Understand which components interact.
- Understand what changed architecturally.
- Verify whether the implementation works.
- Understand what could go wrong after merging.

**The objective of the PR skill is to reduce the effort required to understand and review a change.**

The lesson identifies two goals:

| Goal | Meaning |
|---|---|
| Speed | Understand a PR as quickly as possible. |
| Priority | Spend review time on the changes that carry the most risk. |

These are the two central concepts of this lesson. 

---

# 2. What is the `show-me` skill?

Before creating the PR skill, the author discovered another skill called `show-me`, created by Dex Horthy from HumanLayer.

Its purpose is to help users understand the current topic visually.

Instead of producing lengthy explanations, the agent should use:
- Visual pseudocode.
- Diagrams.
- Component interaction diagrams.
- File responsibility diagrams.
- Mermaid diagrams.
- Diff sketches.

### Example

Suppose an agent modifies three components:

```text
NotificationPage
       |
       v
NotificationService
       |
       v
NotificationRepository
       |
       v
    Database
```

Instead of reading several paragraphs explaining the implementation, you immediately understand the architecture.

The `show-me` skill improves review speed because you understand the intention behind the change before examining the actual code.

### Where is it useful?

The lesson identifies five applications:

1. Understanding UI changes.
2. Understanding file responsibilities.
3. Understanding component interactions.
4. Understanding how something happens over time.
5. Understanding diffs, file layouts, call trees and call stacks.

**Important learning:** Visual explanations reduce the cognitive effort required to understand an implementation.

---

# 3. Creating the `pr` skill

The author adapts the `show-me` skill specifically for Pull Requests.

To see the result in the project, the lesson asks you to execute:

```bash
npm run reset add-pr-skill
```

This adds a new skill to the project.

Its definition looks like this:

```markdown
---
name: pr
description: "Use when writing a PR body."
---
```

Let's understand these fields.

| Field | Purpose |
|---|---|
| name | Identifies the skill. |
| description | Tells the agent when to use the skill. |

The description is particularly important.

The agent can identify that whenever it needs to write a PR body, it should activate the `pr` skill.

This is an example of **description-based skill activation**.

The skill contains a template that standardizes how PR descriptions should be written.

---

# 4. Understanding the PR template

This is the most important technical part of the lesson.

The PR skill introduces three major sections.

```markdown
## Summary

<diagram, diff-sketch, or tree>

## Evidence

- **Before:** <screenshot/output/failing test run>
  **After:** <screenshot/output/passing test run>

## Merge Danger

**Door:** <one-way or two-way>

<optional: description>

**Blast Radius:** <one-word description>

<optional: potential ramifications of merge>
```

Let's understand each section.

## A. Summary

The summary answers:

**Why are we making this change?**

It should contain a visual explanation of the implementation.

For example, suppose we implement an in-app notification system.

A possible summary:

```text
BEFORE

User performs an action
        |
        v
No notification
        |
        v
User manually checks status


AFTER

User performs an action
        |
        v
Notification Service
        |
        v
Notification Repository
        |
        v
Notification Database
        |
        v
Notification Feed
        |
        v
User sees notification
```

This immediately communicates what the implementation achieves.

The reviewer doesn't have to read every changed file to understand the purpose of the PR.

**Remember:** The summary explains the WHY, not every implementation detail.

---

## B. Evidence

This section answers:

**How do we know that the implementation actually works?**

The author emphasizes before-and-after evidence.

For example, imagine you are fixing a bug in a notification system.

Before the fix:

```text
Test: notification should be marked as read

Expected: read = true
Actual:   read = false

Result: FAILED
```

After the fix:

```text
Test: notification should be marked as read

Expected: read = true
Actual:   read = true

Result: PASSED
```

Now the reviewer has concrete evidence that the bug has been addressed.

### Why do we need BEFORE evidence?

Because a passing test after implementation doesn't necessarily prove that the change fixed the original problem.

Consider this:

An agent claims:

> I fixed the notification issue. All tests are passing.

But what if the test was already passing before the implementation?

How do you know the original bug was reproduced?

You don't.

That's why the agent should demonstrate:

1. The original behaviour was broken.
2. The new implementation fixes the behaviour.
3. The corresponding test now passes.

### Evidence quality hierarchy

The lesson provides this hierarchy:

| Evidence | Quality | Explanation |
|---|---|---|
| Screenshots | S-tier | Best for visual changes when the environment supports them. |
| Execution-based evidence | A-tier | Test results, console output and actual execution. |

For example:

**UI change:**

Before:

```text
Notification icon: No unread indicator
```

After:

```text
Notification icon: Red unread indicator
```

Screenshots are particularly useful here.

**Backend change:**

Before:

```text
POST /notifications/read

Response: 500 Internal Server Error
```

After:

```text
POST /notifications/read

Response: 200 OK
```

Execution-based evidence is more useful here.

The important principle is:

**Don't ask the reviewer to independently reproduce everything that the agent could have demonstrated itself.**

---

# 5. Merge Danger

Now we come to the second major objective: prioritization.

Not every PR deserves the same amount of human attention.

Imagine you have two PRs:

**PR A:**
- Changes the colour of a button.
- Affects 20 application pages.

**PR B:**
- Drops a database column.
- Affects one internal table.

Which deserves more careful review?

PR B.

Why?

Because dropping a database column could result in permanent data loss.

This is where the PR skill introduces two concepts:

1. One-way door vs two-way door.
2. Blast radius.

---

# 6. One-way door vs Two-way door

This concept is attributed to AWS in the lesson.

## A. Two-way door

A two-way door means you can reverse the decision.

You can merge the PR and revert it if something goes wrong.

Example:

```text
Change button colour
        |
        v
      Merge
        |
        v
Something looks wrong
        |
        v
      Revert
        |
        v
Previous behaviour restored
```

Examples:
- Changing button colours.
- Modifying UI layouts.
- Changing an internal component.
- Updating non-critical application logic.

These changes are generally reversible.

## B. One-way door

A one-way door means that once you make the change, you cannot easily reverse its consequences.

Example:

```text
Send email to 50,000 customers
              |
              v
            Merge
              |
              v
       Emails delivered
              |
              v
      Can we recall them?
              |
              v
             NO
```

Other examples:

- Dropping a database column containing important data.
- Deleting customer records.
- Publishing sensitive information.
- Making a breaking change in a public library.
- Triggering an irreversible financial transaction.

Even if you revert the code, you cannot necessarily reverse what already happened.

### The important distinction

| Two-way door | One-way door |
|---|---|
| Reversible decision | Difficult or impossible to reverse |
| Can generally revert | Reverting code may not undo consequences |
| Lower review urgency | Higher review urgency |

**One-way doors require much closer human review.**

---

# 7. Understanding Blast Radius

The second component of Merge Danger is blast radius.

Blast radius answers:

**If this change goes wrong, how much damage could it cause?**

Let's take two examples.

### Example 1: Small blast radius

You modify an internal admin dashboard.

If it breaks:

```text
Internal dashboard
       |
       v
One internal team affected
```

The impact is relatively small.

### Example 2: Large blast radius

You modify authentication logic.

If it breaks:

```text
Authentication Service
          |
          v
    Entire application
          |
          +------> Customers cannot log in
          |
          +------> APIs fail
          |
          +------> Internal services affected
```

The potential impact is much larger.

### Door vs Blast Radius

These concepts are related but different.

| Concept | Question |
|---|---|
| Door | Can we reverse the change? |
| Blast Radius | How much damage could happen if it fails? |

For example:

Suppose you modify a public API.

You can revert the code easily, so it is a two-way door.

However, thousands of customers might depend on that API.

Therefore, it has a large blast radius.

The change is reversible, but the impact of the failure could be substantial.

---

# 8. Combining Door and Blast Radius

This is where the concepts become useful.

The lesson provides the following framework:

| Door | Blast Radius | Review Attention |
|---|---|---|
| Two-way | Small | Lowest |
| Two-way | Large | Significant potential impact, but reversible |
| One-way | Large | Review very closely |

Let's expand this into practical engineering examples.

| Example | Door | Blast Radius |
|---|---|---|
| Change button colour | Two-way | Small |
| Change global UI theme | Two-way | Large |
| Drop an important database column | One-way | Potentially large |
| Send 50,000 emails | One-way | Large |
| Delete production customer data | One-way | Large |
| Modify internal documentation | Two-way | Small |

The important learning is that review priority should depend on risk, not simply the number of files changed.

A PR touching 30 files might be less dangerous than a PR changing one database migration.

---

# 9. Priority varies by project

Another interesting observation in the lesson:

The same change can have different risk levels depending on the project.

### Personal software

Suppose you're building a personal application.

You have:
- Very few users.
- No critical business operations.
- No major security implications.

The lesson suggests that approximately 95% of changes in personal software might be two-way doors.

You can experiment more freely.

### Medical or financial software

Now imagine you're working on a financial application.

A small change could affect:
- Financial transactions.
- Customer balances.
- Security.
- Regulatory compliance.
- Sensitive customer information.

The consequences are much greater.

Therefore, human review becomes more important.

**The lesson is teaching us that review policies should be risk-based, not universally applied.**

---

# 10. Can we skip human review?

This is an interesting question.

The author suggests that some PRs might not require individual human review.

For example:

```text
PR
 |
 v
Is it a two-way door?
 |
 +---- NO ----> Human review required
 |
 YES
 |
 v
Is blast radius small?
 |
 +---- NO ----> More careful review
 |
 YES
 |
 v
Are automated checks reliable?
 |
 +---- NO ----> Improve automation first
 |
 YES
 |
 v
Potentially review on main
```

However, there is an important condition.

Before skipping human review, the following must be reliable:

1. Automated checks.
2. Automated review.

Why?

Because the absence of human review increases our dependence on automated quality controls.

An agent reviewing its own code is not equivalent to independent human review.

The author isn't suggesting that we blindly trust AI-generated code.

Instead, the proposal is to allocate human attention according to risk.

---

# 11. Putting Everything Together: Complete PR Workflow

Let's combine the entire lesson into one engineering workflow.

Imagine an AI agent implements a new notification feature.

```text
                 DEVELOPER
                     |
                     v
              Assign task to AI
                     |
                     v
              AI IMPLEMENTATION
                     |
                     v
              Code modifications
                     |
                     v
                Run tests
                     |
                     v
              CREATE PULL REQUEST
                     |
                     v
              Activate PR Skill
                     |
          +----------+----------+
          |          |          |
          v          v          v
        SUMMARY   EVIDENCE   MERGE DANGER
          |          |          |
          v          v          v
       Visual     Before &    One-way /
       diagram     After      Two-way
                               |
                               v
                          Blast Radius
          |          |          |
          +----------+----------+
                     |
                     v
               HUMAN REVIEW
                     |
                     v
             PRIORITIZE REVIEW
                     |
          +----------+----------+
          |                     |
          v                     v
       High risk             Low risk
          |                     |
          v                     v
   Careful human          Automated checks
      review              and review
          |                     |
          +----------+----------+
                     |
                     v
                 MERGE
```

This is the complete purpose of the PR skill.

It makes the agent responsible for producing a review-friendly PR rather than simply submitting code.

---

# 12. New Learning: What exactly does the PR skill teach us about agent engineering?

There are several important takeaways.

| Learning | Explanation |
|---|---|
| Skill-based behaviour | We can teach agents how to perform recurring tasks using reusable skills. |
| Description-based activation | The agent can identify when a skill should be used through its description. |
| Structured output | A template ensures consistent PR descriptions. |
| Visual communication | Diagrams help reviewers understand changes quickly. |
| Evidence-driven development | Agents should demonstrate that their changes work. |
| Risk-based review | Human attention should be allocated according to risk. |
| Reversible decisions | Two-way doors can generally be rolled back. |
| Irreversible decisions | One-way doors need closer scrutiny. |
| Blast radius | Review priority depends on potential impact. |
| Automation | Reliable automated checks and reviews can reduce manual review workload. |

## An especially important distinction

The PR skill is not primarily a code-generation skill.

It is a **code-review preparation skill**.

The agent already knows how to implement a feature.

The PR skill teaches it how to communicate:
- What it changed.
- Why it changed it.
- Evidence that it works.
- What risks the change introduces.

That is a different responsibility.

---

# 13. Quiz — Test Your Understanding

The lesson contains three questions.

### Question 1

A PR adds a database migration that drops a column. It touches one small internal table.

Another PR changes the colour of a button across the entire application.

Which needs closer human review?

A. Button colour PR.

B. Database migration PR.

C. Both equally.

D. Neither.

**Correct answer: B**

Dropping a column can result in irreversible data loss. Even though the affected table is small, it is a one-way door.

### Question 2

Your team wants to stop human review on small, low-risk PRs and review them on main instead.

Which PRs qualify?

A. One-way doors with small blast radius.

B. Two-way doors with small blast radius and solid automation.

C. Any two-way door.

D. Any PR with before-and-after evidence.

**Correct answer: B**

The changes should be reversible, have limited impact, and be supported by reliable automated checks and automated review.

### Question 3

An agent's PR body for a bug fix only shows a passing test after the change.

What should you ask it to add?

A. A longer description.

B. Nothing.

C. A failing test run from before the fix.

D. Ask the reviewer to test locally.

**Correct answer: C**

The before evidence establishes that the original behaviour was broken. The after evidence demonstrates that it is now fixed.

---

# 14. My Most Important Takeaway From This Lesson

I would remember this simple framework:

```text
             PR SKILL
                 |
       +---------+---------+
       |         |         |
       v         v         v
    SUMMARY   EVIDENCE  MERGE DANGER
       |         |         |
       v         v         v
     WHY?     DOES IT    WHAT CAN
              WORK?     GO WRONG?
                           |
                    +------+------+
                    |             |
                    v             v
                  DOOR       BLAST RADIUS
                    |             |
                    v             v
                Reversible?   Impact size?
                    |             |
                    +------+------+
                           |
                           v
                    REVIEW PRIORITY
```

**The fundamental philosophy:**

An AI agent shouldn't just deliver working code. It should deliver code that another engineer can understand, verify, and safely review.

That is the difference between an agent that merely writes code and an agent that participates effectively in a professional engineering workflow.

---

### How this connects to your Wayfinder learning

There is an important distinction between the skills you've been studying:

| Skill | Primary responsibility |
|---|---|
| `show-me` | Explain things visually. |
| `pr` | Prepare a review-friendly Pull Request. |
| Wayfinder | Help navigate and understand the implementation problem and its work. |
| Specification workflow | Convert an agreed understanding into an implementation specification and tickets. |
| Implementation workflow | Execute the implementation work. |

The `pr` skill belongs towards the end of the implementation lifecycle.

It complements the implementation workflow rather than replacing it.
