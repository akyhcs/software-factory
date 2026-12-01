# Running the PR Skill — Complete Explanation

This lesson introduces an important part of AI-assisted software development: **using an AI agent to generate a Pull Request (PR) description from actual code changes, and then critically reviewing that description.**

The central idea is:

> Writing code is only one part of software development. Explaining what changed, proving that it works, and understanding the risk of merging it are equally important.

Let's break down the entire workflow.

---

# 1. First, understand what we are trying to achieve

Imagine a developer has implemented a new feature called **Bookmarks and Notes**.

The developer has modified multiple files:

- Added bookmark functionality.
- Added the ability to save notes.
- Modified database operations.
- Updated APIs.
- Added UI components.
- Modified existing application logic.

All these changes are available in Git as a commit.

Now, the developer wants to create a Pull Request.

A Pull Request essentially tells other developers:

"I have made these changes. Please review them before merging them into the main codebase."

However, there is a problem.

The PR contains a large code diff, and the reviewer needs to understand:

1. What has changed?
2. Why was it changed?
3. How does the implementation work?
4. Is there evidence that it works?
5. What could go wrong if we merge it?

This is where the **PR Skill** comes into the picture.

## The workflow

```text
          DEVELOPER
              |
              |
       Implements Feature
              |
              v
        CODE CHANGES
              |
              v
         GIT COMMIT
              |
              v
       CREATE DRAFT PR
              |
              v
       PR SKILL ACTIVATED
          BY AGENT
              |
              v
       AGENT READS DIFF
              |
              v
       ANALYZES CHANGES
              |
              v
       GENERATES PR BODY
              |
              v
       DEVELOPER REVIEWS
              |
              v
       VERIFY EVIDENCE
              |
              v
       ASSESS MERGE RISK
              |
              v
       READY FOR REVIEW
```

Notice something important:

**The agent is not being asked to implement the feature. It is being asked to understand an existing implementation and communicate it effectively.**

---

# 2. Create the Draft PR

The first instruction is:

```bash
npm run create-pr
```

This command executes a script defined in the repository's `package.json`.

The script automates PR creation.

Let's understand the Git terminology first.

### What is a base branch?

A base branch is the branch into which you eventually want to merge your changes.

For example:

```text
main
 |
 |
 +------------------------------+
                                |
                         Your PR changes
```

### What is a PR branch?

A PR branch contains the changes you want to introduce into the base branch.

For example:

```text
                 main
                  |
                  |
                  A
                  |
                  B
                  |
                  C
                  |
                  D
                  |
                  E
                  |
                main
                  \
                   \
                    F
                    |
                    G
                    |
                 PR Branch
```

Here:

- A–E represent existing commits.
- F–G represent new changes.
- The PR proposes merging F–G into main.

The script prepares this structure for the exercise.

### Why create a draft PR?

A draft PR is a Pull Request that is not yet ready for final review or merging.

It allows developers to:

- Review their changes.
- Discuss implementation decisions.
- Collect feedback.
- Improve the PR description.
- Validate the implementation.

In this exercise, the draft PR is intentionally created without a description.

We will ask the AI agent to generate that description.

---

# 3. Understand the GitHub PR Diff

After running:

```bash
npm run create-pr
```

Open the generated PR on GitHub.

Navigate to:

```text
Pull Request
     |
     v
Files changed
     |
     v
Review the Diff
```

What is a diff?

A diff shows the differences between two versions of the code.

For example:

**Before:**

```javascript
function getBookmarks() {
    return [];
}
```

**After:**

```javascript
function getBookmarks(userId) {
    return db.bookmarks.find({
        userId: userId
    });
}
```

The diff communicates:

- What was removed.
- What was added.
- What was modified.

GitHub displays these changes across all modified files.

### Why is this important?

Because the agent will use this diff to generate the PR description.

The quality of the PR description depends heavily on whether the agent correctly understands the actual changes.

This brings us to the next step.

---

# 4. Understanding the PR Skill

The lesson mentions:

```text
.agents/skills/pr/SKILL.md
```

This is the most important part of the exercise.

Let's understand what it means.

A skill is a collection of instructions that teaches an AI agent how to perform a particular task.

For example:

| Skill | Responsibility |
|---|---|
| `/pr` | Generate a Pull Request description |
| `/implement-spec` | Implement a specification |
| `/to-spec` | Convert a Wayfinder map into a specification |
| `/to-tickets` | Break a specification into implementation tickets |

The PR skill contains instructions about how the agent should approach PR creation.

For example, it might instruct the agent to:

1. Examine the Git diff.
2. Understand the overall implementation.
3. Identify important architectural changes.
4. Explain the implementation using pseudocode.
5. Identify relevant evidence.
6. Highlight potential merge risks.
7. Generate a structured PR description.

**Important distinction: A skill is not the same as a slash command.**

A slash command is an explicit way to invoke a workflow.

A skill can also be activated automatically when the agent recognizes that the user's request matches its description.

In this exercise, the PR skill should be picked up automatically.

You don't need to explicitly write:

```text
/pr
```

Instead, you write:

```text
Take PR number 34 and write a PR body
for it based on what's in the diff.
```

The agent recognizes that this task matches the PR skill.

---

# 5. How does the agent generate the PR body?

This is the most interesting part.

The instruction is:

```text
Take PR number <pr-number> and write a PR body for it based on what's in the diff.
```

Let's understand what happens behind the scenes.

```text
             USER PROMPT
                  |
                  v
       "Write PR body for PR 34"
                  |
                  v
           AGENT ANALYSIS
                  |
                  v
        IDENTIFY RELEVANT SKILL
                  |
                  v
        .agents/skills/pr/
              SKILL.md
                  |
                  v
          READ SKILL RULES
                  |
                  v
          IDENTIFY PR NUMBER
                  |
                  v
          GITHUB CLI (gh)
                  |
                  v
           FETCH PR DETAILS
                  |
                  v
          INSPECT CODE DIFF
                  |
                  v
         UNDERSTAND CHANGES
                  |
                  v
         FOLLOW PR TEMPLATE
                  |
                  v
          GENERATE PR BODY
                  |
                  v
          UPDATE GITHUB PR
```

The lesson mentions `gh` CLI.

### What is GitHub CLI?

GitHub CLI is a command-line interface for interacting with GitHub.

Instead of manually opening GitHub in a browser, an agent can use commands such as:

```bash
gh pr view 34
```

To inspect the PR.

```bash
gh pr diff 34
```

To retrieve its code changes.

And:

```bash
gh pr edit 34 --body "..."
```

To update its description.

The actual commands used depend on the skill implementation.

The important learning is that the agent can interact with GitHub through tools rather than relying exclusively on the code already present in its context.

---

# 6. Why does the PR body contain pseudocode?

The lesson specifically asks:

> Use the pseudocode and descriptions to understand what happened in the diff. Can you follow the change without reading every file?

This is a very important concept.

Imagine a feature involves 15 modified files.

A reviewer doesn't necessarily want to open every file and understand every implementation detail before understanding the overall change.

Instead, the PR description can provide a simplified representation.

For example, imagine the Bookmarks and Notes feature works like this:

```text
USER
 |
 | Clicks Bookmark
 |
 v
FRONTEND
 |
 | Sends bookmark request
 |
 v
BACKEND API
 |
 | Validates request
 |
 v
BUSINESS LOGIC
 |
 | Checks whether bookmark exists
 |
 v
DATABASE
 |
 | Saves bookmark
 |
 v
RETURNS SUCCESS
 |
 v
FRONTEND UPDATES UI
```

The PR body might represent the implementation using pseudocode:

```python
function createBookmark(userId, resourceId):

    if bookmarkExists(userId, resourceId):
        return existingBookmark

    bookmark = createNewBookmark(
        userId,
        resourceId
    )

    saveToDatabase(bookmark)

    return bookmark
```

This is much easier to understand than immediately reading multiple source files.

### Why is pseudocode useful?

It helps reviewers understand:

- The overall execution flow.
- The responsibilities of different components.
- Important business rules.
- How data moves through the system.
- Where potential bugs might exist.

**The goal is not to replace code review with pseudocode. The goal is to make code review more efficient.**

---

# 7. Review the Evidence

This is arguably the most important section of the lesson.

The PR skill should not simply generate a convincing description.

It should provide evidence supporting its claims.

Suppose the PR body says:

```text
Implemented bookmark creation and retrieval.

Evidence:
- Bookmark creation test passes.
- Duplicate bookmark test passes.
- Bookmark retrieval test passes.
```

Should you immediately trust this?

No.

You need to verify the evidence.

For example:

| Claim | Evidence to check |
|---|---|
| Bookmark creation works | Creation test |
| Duplicate bookmarks are prevented | Duplicate handling test |
| Notes can be saved | Note creation test |
| Notes can be retrieved | Retrieval test |
| Invalid requests are rejected | Validation tests |

There is a major difference between these statements:

**Statement A:**

"The agent says bookmark creation works."

**Statement B:**

"The bookmark creation test executes the relevant code path and passes."

Statement B provides stronger evidence.

But even passing tests don't guarantee that the implementation is correct.

You should also consider whether the tests cover important edge cases.

### A useful principle

```text
Agent makes a claim
       |
       v
Find supporting evidence
       |
       v
Verify the evidence
       |
       v
Accept or reject the claim
```

This connects directly to the earlier lesson about hallucinations.

An agent can confidently describe functionality that the code does not actually implement.

Therefore:

**Never confuse a well-written PR description with a correct implementation.**

---

# 8. Understand Merge Danger: One-Way Door vs Two-Way Door

This is another important concept.

The lesson asks:

> Decide whether this is a one-way door or a two-way door.

This is about the reversibility of a software change.

## A. Two-way door

A two-way door is a change that can be relatively easily reversed.

For example:

- Changing a button's appearance.
- Adding a new optional UI component.
- Adding a new page.
- Introducing a feature behind a feature flag.

Suppose we add a bookmark button.

```text
       BOOKMARK FEATURE
              |
              v
       FEATURE FLAG ON
              |
              v
       USERS CAN BOOKMARK
              |
              v
       BUG DISCOVERED
              |
              v
       FEATURE FLAG OFF
              |
              v
       OLD BEHAVIOUR RESTORED
```

This is relatively reversible.

## B. One-way door

A one-way door is a change that is difficult or expensive to reverse.

Examples:

- Deleting production database records.
- Changing an existing database schema incompatibly.
- Migrating millions of records.
- Changing public API contracts.
- Permanently changing how financial transactions are processed.

Consider this example:

```text
        OLD DATABASE
              |
              v
       DATABASE MIGRATION
              |
              v
        DELETE OLD DATA
              |
              v
        NEW DATABASE
```

If the migration fails after deleting the original data, recovery could be extremely difficult.

You cannot simply switch off a feature flag and restore the deleted data.

### Comparison

| Factor | Two-way door | One-way door |
|---|---|---|
| Reversibility | Easy | Difficult |
| Rollback | Usually simple | May require recovery |
| Risk | Generally lower | Potentially higher |
| Examples | UI changes, optional features | Destructive migrations, irreversible data deletion |
| Review | Normal review | More rigorous review |

### Why does this matter for AI-assisted development?

An AI agent might implement a change that looks technically correct but has serious production consequences.

For example:

```sql
ALTER TABLE users
DROP COLUMN legacy_user_id;
```

The SQL statement might execute successfully.

But what if another service still depends on `legacy_user_id`?

The change could break multiple production systems.

Therefore, the reviewer must understand not only whether the code works but also what happens when it is deployed.

---

# 9. Make It Yours: Improve the PR Skill

The final exercise asks you to examine the skill itself.

Open:

```text
.agents/skills/pr/SKILL.md
```

Read its instructions.

Think about how you would improve them.

For example, I would want a PR skill to enforce the following structure:

```markdown
# Pull Request

## 1. Summary
What problem does this change solve?

## 2. What Changed
List the major implementation changes.

## 3. Implementation Flow
Explain the architecture using pseudocode
or an execution flow diagram.

## 4. Testing and Evidence
- Tests executed
- Test results
- Relevant logs
- Manual verification

## 5. Potential Risks
- Breaking changes
- Database changes
- API compatibility
- Performance impact
- Security implications

## 6. Deployment Considerations
- Migration requirements
- Configuration changes
- Feature flags
- Rollback strategy

## 7. Merge Risk
Classify the change:
- Low
- Medium
- High

Explain why.
```

This is an example of how you could customize the skill.

The important point is that the skill is not fixed.

You can modify its instructions to reflect your team's engineering standards.

---

# 10. How This Connects to Your Previous Wayfinder Learning

Let's connect this lesson to the workflow we have been studying.

You previously learned about:

- Wayfinder maps.
- Specifications.
- Implementation tickets.
- Subagents.
- Implementation workflows.
- Three kinds of review.
- Grill vs Wayfinder vs Ship First.

Now we are introducing another stage: PR review.

Here is how these concepts fit together.

```text
                 PRODUCT REQUIREMENT
                         |
                         v
                   WAYFINDER MAP
                         |
                  Multiple Issues
                         |
                         v
                      /to-spec
                         |
                         v
                  SPECIFICATION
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
                  IMPLEMENTATION
                    BY AGENTS
                         |
                         v
                     GIT DIFF
                         |
                         v
                   CREATE PR
                         |
                         v
                     PR SKILL
                         |
                         v
                 GENERATE PR BODY
                         |
                         v
                  REVIEW EVIDENCE
                         |
                         v
                   REVIEW RISKS
                         |
                         v
                  HUMAN APPROVAL
                         |
                         v
                      MERGE
```

Notice the separation of responsibilities.

| Stage | Responsibility |
|---|---|
| Wayfinder | Understand and explore the problem |
| `/to-spec` | Convert exploration into a specification |
| `/to-tickets` | Break the specification into implementation work |
| `/implement-spec` | Execute implementation |
| PR skill | Explain and document the resulting code changes |
| Human reviewer | Validate correctness, evidence and merge risk |

This is a useful distinction:

**Implementation and review are different engineering activities.**

An agent that implements code should not automatically be trusted to approve its own implementation.

---

# 11. My Key Takeaways From This Lesson

I would remember these seven concepts:

| # | Learning | Why it matters |
|---|---|---|
| 1 | PR skill | Standardizes how PR descriptions are generated |
| 2 | Automatic skill activation | Skills can be selected based on the user's request |
| 3 | GitHub CLI (`gh`) | Allows agents to interact with GitHub |
| 4 | Diff analysis | Helps agents understand actual code changes |
| 5 | Pseudocode | Communicates implementation without requiring reviewers to read every file |
| 6 | Evidence-based review | Prevents trusting unsupported AI-generated claims |
| 7 | One-way vs two-way doors | Helps determine the amount of review required |

## One particularly important insight

The real objective of this lesson is not simply to automate PR descriptions.

It is to improve the economics of software review.

Consider two situations:

**Without a PR skill:**

```text
Reviewer
   |
   v
Opens 15 files
   |
   v
Reads hundreds of lines
   |
   v
Tries to understand architecture
   |
   v
Checks tests
   |
   v
Assesses risks
```

**With a PR skill:**

```text
Reviewer
   |
   v
Reads structured PR description
   |
   v
Understands implementation flow
   |
   v
Checks cited evidence
   |
   v
Investigates critical code paths
   |
   v
Assesses risks
```

The second approach can significantly reduce the time required to understand a change.

However, it does not eliminate the need for code review.

**The agent should reduce the effort required to review code, not reduce the correctness standards of the review.**

That's the central lesson of Running the PR Skill.
