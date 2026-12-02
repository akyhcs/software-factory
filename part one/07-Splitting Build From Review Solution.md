# Splitting Build From Review – Complete Explanation

This lesson explains an important architectural principle in an autonomous software factory:

**The agent that implements code should not be the only agent responsible for reviewing that code.**

Instead, we separate the process into two independent workflows:

1. **Implementer Agent** – Writes code and creates a pull request.
2. **Reviewer Agent** – Reviews the implementation, identifies bugs, fixes issues where possible, and leaves comments for human reviewers.

Let's understand how this works.

## 1. Overall Architecture

The workflow looks like this:

```text
              GitHub Issue
                   |
                   v
           Implementer Agent
                   |
                   v
          Writes application code
                   |
                   v
             Creates PR
                   |
                   v
          Human / GitHub Label
             agent:review
                   |
                   v
            Reviewer Agent
                   |
          +--------+--------+
          |                 |
          v                 v
     Finds Issues       Fixes Issues
          |                 |
          v                 v
   Structured Output    New Commits
          |                 |
          v                 v
   Inline Comments      Push to PR
          |                 |
          +--------+--------+
                   |
                   v
             Human Review
                   |
                   v
             Merge PR
```

The important concept is that implementation and review are separate workflows.

---

## 2. Triggering the Reviewer Agent

The lesson demonstrates this using GitHub labels.

Once the implementer creates a draft PR, we apply:

```text
agent:review
```

This label triggers the GitHub Actions review workflow.

The workflow is responsible for launching the reviewer agent.

The advantage is that we don't need to manually execute the reviewer every time.

GitHub Actions handles the orchestration.

## 3. Understanding the Review Workflow

The workflow is defined in:

```text
agent-review.yml
```

The important execution step is:

```yaml
- name: Review the pull request
  env:
    CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
    OUTPUT_DIR: ${{ runner.temp }}
  run: npx tsx .sandcastle/agent-workflows/review/review.ts
```

Let's understand it.

| Component | Responsibility |
|---|---|
| `CLAUDE_CODE_OAUTH_TOKEN` | Authentication for Claude Code |
| `OUTPUT_DIR` | Directory used for workflow output |
| `npx tsx` | Executes the TypeScript script |
| `review.ts` | Contains the reviewer workflow logic |

The actual review logic lives in:

```text
.sandcastle/agent-workflows/review/review.ts
```

Notice that GitHub Actions doesn't contain all the review logic.

It simply invokes the TypeScript script.

This separation makes the workflow easier to maintain.

---

## 4. Reviewer Agent Prompt

The prompt is stored in:

```text
.sandcastle/agent-workflows/review/prompt.md
```

The prompt instructs the agent to use the code-review skill.

```markdown
Review it with the code-review skill,
.agents/skills/code-review/SKILL.md:

- fixed point: origin/{{BASE_REF}}
- spec: /tmp/review-spec.md
- standards: CODING_STANDARDS.md
```

There are three important inputs.

| Input | Purpose |
|---|---|
| `BASE_REF` | Reference branch against which changes are reviewed |
| `review-spec.md` | Defines what the implementation was supposed to accomplish |
| `CODING_STANDARDS.md` | Defines coding standards that the implementation must follow |

### Why are these important?

Imagine a developer asks the agent:

"Add a notes section to the lesson page."

The reviewer needs to check three things:

1. Does the implementation satisfy the requirement?
2. Does the implementation follow coding standards?
3. Did the implementation introduce unnecessary changes or bugs?

Without the original specification, the reviewer might incorrectly approve functionality that was never requested.

### Another important instruction

```markdown
Leave the human reviewer as little as possible.

Fix every finding you can on
`{{BRANCH}}`, and commit each fix through the pre-commit hook.

The workflow pushes your commits.

Leave `.github/` untouched.
```

This is interesting.

The reviewer isn't just reporting problems.

It is also authorized to fix problems directly on the existing branch.

However, it must leave the `.github/` directory untouched.

This makes the reviewer an active participant in improving the implementation.

---

## 5. Parameterized Prompts

The lesson introduces dynamic prompt variables.

In `review.ts`:

```typescript
promptArgs: {
  PR_NUMBER: required("PR_NUMBER"),
  BRANCH: required("BRANCH"),
  BASE_REF,
},
```

These values are passed into the prompt.

For example:

```markdown
Review PR {{PR_NUMBER}}

Review changes on branch {{BRANCH}}

Compare against origin/{{BASE_REF}}
```

The actual values are injected when the workflow executes.

Suppose:

```text
PR_NUMBER = 125
BRANCH = feature/add-lesson-notes
BASE_REF = main
```

The agent receives the populated prompt.

**Why is this useful?**

We don't need to create a separate prompt for every pull request.

One reusable prompt can handle multiple PRs using dynamic parameters.

---

## 6. Structured Output – One of the Most Important Concepts

This is probably the most technically important section of the lesson.

The reviewer needs to communicate its findings back to GitHub.

A normal text response would be difficult to process programmatically.

Instead, the lesson uses structured output.

The prompt says:

```markdown
Every finding you leave unfixed becomes an inline comment
on its file and line.

You will be asked for them as structured output.
```

The implementation uses:

```typescript
output: sandcastle.Output.object({
  tag: "comments",
  schema: reviewSchema
}),
```

The schema is defined using Zod:

```typescript
export const reviewSchema = z
  .strictObject({
    comments: z
      .array(
        z.strictObject({
          path: z.string().min(1),
          line: z.number().int().positive(),
          body: z.string().min(1),
        })
      )
      .describe("One entry per finding you left unfixed. Empty is fine."),
  })
  .describe("The review's inline comments.");
```

Let's understand the schema.

| Field | Meaning | Example |
|---|---|---|
| `path` | File containing the issue | `app/routes/lesson.tsx` |
| `line` | Line containing the issue | `45` |
| `body` | Explanation of the issue | Missing input validation |

The reviewer might return:

```json
{
  "comments": [
    {
      "path": "app/routes/lesson.tsx",
      "line": 45,
      "body": "Input should be validated using Zod."
    },
    {
      "path": "app/modules/lesson-viewer/index.ts",
      "line": 20,
      "body": "This module is missing appropriate tests."
    }
  ]
}
```

Sandcastle requests this object using the `<comments>` XML tag.

### Why structured output?

Because GitHub needs specific information to create inline comments.

It needs:

- File path.
- Line number.
- Comment body.

Structured output makes the agent's response machine-readable.

**Important distinction:**

The reviewer can fix some issues itself. The structured output contains the findings that remain unfixed.

---

## 7. Reviewer Can Also Take Screenshots

The reviewer is not restricted to reading code.

The prompt includes:

```markdown
When the change shows in the UI,
save screenshots as PNGs in /tmp/evidence/.
```

This means the reviewer can interact with the running application, verify UI behavior, and capture screenshots.

This is particularly useful for frontend applications.

For example:

Suppose the implementer changes a React component.

A code-only review might not detect:

- Broken navigation.
- Incorrect UI state.
- Missing elements.
- Incorrect rendering.
- Unexpected user interactions.

A reviewer that drives the application can identify these problems.

This is a form of browser-based verification.

---

# 8. What Problems Did the Reviewer Actually Find?

This is where the lesson becomes particularly interesting.

The reviewer examined the implementation of the lesson notes feature.

It identified several problems.

### A. Coding standards violations

**Problem 1: Route accessing the database directly**

The route was using:

```typescript
db.select()
```

Instead, it should have called:

```typescript
getQuizForLesson()
```

Why?

The application follows a modular architecture where a module should own its data-access logic.

The route shouldn't independently query data owned by another module.

**Problem 2: Missing input validation**

The original implementation used:

```typescript
const quizId = Number(formData.get("quizId"));
```

The reviewer recommended Zod validation.

The corrected implementation:

```typescript
const parsed = parseFormData(formData, submitQuizSchema);

if (!parsed.success) {
  throw data("Invalid quiz ID", { status: 400 });
}

const { quizId } = parsed.data;
```

This ensures untrusted input is validated against a schema.

### B. Architectural problems

The reviewer identified:

- New files being added to lint exemption lists.
- New modules without tests.
- Modules not accepting `db` as a parameter.
- A server module depending on a UI component.
- Duplicated code and styling.

One particularly interesting observation:

The implementer created a module called `lesson-viewer`.

However, it had four entry points re-exporting 17 thin queries and no tests folder.

The reviewer concluded that it hadn't really created a proper deep module.

This demonstrates why code review must examine architecture, not just whether the code works.

---

# 9. The Most Important Bugs Found

The reviewer also found two actual application bugs.

### Bug 1: Previous lesson's notes appeared in the next lesson

Consider this scenario:

1. A student opens Lesson A.
2. They enter some notes.
3. They navigate to Lesson B.
4. Lesson A's notes remain in the textarea.
5. They click Save.
6. Lesson A's notes overwrite Lesson B's notes.

This happened because the React component was retaining its previous state.

The reviewer fixed it by adding a React key.

Original:

```tsx
{currentUserId && <LessonNote note={note} />}
```

Updated:

```tsx
{currentUserId && (
  <LessonNote key={lesson.id} note={note} />
)}
```

### Why does this work?

React uses the component's key to identify its identity.

When `lesson.id` changes, React treats it as a different component instance.

Consequently, the previous component state is reset.

This prevents Lesson A's draft from incorrectly carrying over to Lesson B.

### Bug 2: Unsaved changes remained after saving

The reviewer also discovered that the application continued displaying:

```text
Unsaved changes
```

even after the student saved their notes.

This indicates a synchronization problem between the client-side draft state and the server-side saved state.

The reviewer fixed the synchronization and added additional tests.

Both bugs demonstrate why browser-based verification is valuable.

---

## 10. Scope Creep – Another Important Finding

The reviewer identified something beyond technical bugs.

The implementer had introduced changes that weren't part of the original requirement.

Examples:

- Character counter.
- Unsaved changes indicator.
- Client-side save gating.
- Changing textarea height from six rows to four.
- Changing "Last edited" to "Saved".

These changes might appear harmless.

However, the original requirement was simply to restyle the notes section.

The implementer also performed a significant route refactoring.

The reviewer argued that the refactoring should potentially have been a separate PR.

This is called **scope creep**.

In software engineering, implementing additional functionality without an explicit requirement can increase complexity and make code reviews harder.

---

## 11. Reviewer Suggests Improvements to Coding Standards

One particularly interesting feature is that the reviewer identifies rules missing from the project's coding standards.

It suggested four additional rules:

| Suggested rule | Reason |
|---|---|
| New files cannot join lint exemption lists | Prevents avoiding coding standards |
| New modules must include tests | Improves reliability |
| Modules must accept `db` as a parameter | Maintains architectural consistency |
| Controlled form fields must be keyed by the entity they edit | Prevents state leakage between entities |

This is more than code review.

The reviewer is effectively identifying weaknesses in the engineering standards themselves.

These findings can be used to improve future agent implementations.

---

# 12. The Reviewer Actually Commits Code

Another important detail:

The reviewer doesn't just produce a report.

It can also push commits to the same PR branch.

The lesson demonstrates several changes:

| Commit/change | Purpose |
|---|---|
| Added `key={lesson.id}` | Fixed React state leakage |
| Updated draft synchronization | Fixed unsaved changes behavior |
| Added tests | Improved regression coverage |
| Added `getQuizForLesson()` | Improved modular architecture |
| Added Zod schemas | Improved input validation |

The human reviewer can inspect these commits separately using GitHub's commit selector under **Files changed**.

This is important because the reviewer is modifying the implementation, not just commenting on it.

---

# 13. Putting Everything Together: The Autonomous Software Factory

Let's connect this lesson with the previous implementer workflow.

The architecture now has two specialized agents.

| Responsibility | Implementer | Reviewer |
|---|---|---|
| Understand requirements | Yes | Yes |
| Write initial implementation | Yes | No |
| Create PR | Yes | No |
| Review code | No | Yes |
| Check coding standards | No | Yes |
| Identify bugs | No | Yes |
| Test UI behavior | As configured | Yes |
| Fix implementation issues | No | Yes |
| Commit changes | Yes | Yes |
| Generate review comments | No | Yes |

The overall process:

```text
             GitHub Issue
                   |
                   v
            Implementer Agent
                   |
                   v
          Implementation + Tests
                   |
                   v
              Create PR
                   |
                   v
            Reviewer Agent
                   |
          +--------+---------+
          |                  |
          v                  v
     Code Analysis      Browser Testing
          |                  |
          +--------+---------+
                   |
                   v
            Identify Findings
                   |
          +--------+---------+
          |                  |
          v                  v
     Fix Automatically   Structured Output
          |                  |
          v                  v
      Push Commits       GitHub Comments
          |                  |
          +--------+---------+
                   |
                   v
              Human Review
                   |
                   v
               Merge PR
```

## 14. Key Engineering Concepts to Remember

For your understanding of agentic software engineering, these are the most important takeaways:

| Concept | What you should remember |
|---|---|
| Separation of concerns | Implementation and review should be independent workflows. |
| Parameterized prompts | Dynamic values can be injected into reusable agent prompts. |
| Structured output | Agents can return schema-validated data instead of unstructured text. |
| Zod | Used to validate the structure of the review output. |
| GitHub Actions | Orchestrates and triggers the reviewer workflow. |
| Browser-based verification | Agents can interact with applications to identify runtime bugs. |
| Autonomous fixing | Reviewers can fix issues and push commits. |
| Scope control | Reviewers should identify functionality that wasn't requested. |
| Engineering standards | Review findings can improve future coding standards. |

---

## 15. My Main Takeaway From This Lesson

The biggest architectural lesson is:

**Never rely exclusively on the same agent to implement and approve its own work.**

An implementer is optimized to complete a task. A reviewer should independently challenge that implementation.

This is similar to the separation between:

- Developer and QA engineer.
- Code author and code reviewer.
- Production deployment and production monitoring.

In an autonomous software factory, specialized agents perform these different responsibilities.

The interesting part is that the reviewer can go beyond traditional code review: it can execute the application, discover runtime bugs, fix them, create commits, and provide structured feedback.

That is what makes this architecture more powerful than simply asking an AI to review a code diff.

**One-line summary:** The lesson demonstrates how to build an independent AI reviewer workflow that validates an implementer's PR, fixes detectable issues, performs browser verification, and sends structured findings back to GitHub. Pasted text(20261202-143537).txt
