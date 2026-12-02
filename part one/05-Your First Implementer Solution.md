# Your First Implementer Solution — Complete Explanation

This lesson demonstrates the first working version of an **Autonomous Software Factory**.

In the previous lessons, you configured the factory's environment, permissions, automated checks, and workflows. Now, you're actually triggering an AI coding agent to implement a GitHub issue automatically.

The important concept is:

**A developer creates a GitHub issue → An AI agent picks it up → Implements the feature → Runs tests → Commits code → GitHub Actions creates a Pull Request with screenshots and evidence.**

Let's break it down.

---

# 1. Triggering the AI Implementer

The process starts with a GitHub issue.

For example:

Suppose you create an issue:

> Improve the lesson notes UI. Integrate the notes section with the Questions & Discussion card and add a character counter.

The issue initially has no special label.

When you add:

`agent:implement`

Something interesting happens.

GitHub Actions detects the label and triggers the workflow.

The workflow then changes the issue label to:

`agent:in-progress`

### Why do we need these labels?

Imagine you have 20 issues and want AI agents to work on multiple issues.

You need to know which issues are:

| Label | Meaning |
|---|---|
| `agent:implement` | Ready for AI implementation |
| `agent:in-progress` | AI agent is currently working |
| `agent:review` | Ready for human review (if configured) |
| `agent:done` | Completed (if configured) |

The labels provide visibility into the automation lifecycle.

**Important:** The labels are effectively a lightweight state-management mechanism.

---

# 2. GitHub Actions: The Execution Engine

The workflow is defined inside:

`.github/workflows/agent-implement.yml`

This file tells GitHub what to execute when the issue receives the appropriate label.

The workflow performs seven major steps.

| Step | Responsibility |
|---|---|
| 1. Transition labels | Change issue status |
| 2. Setup Node.js | Configure Node.js 22 |
| 3. Install dependencies | Install project dependencies |
| 4. Install Claude Code | Install the AI coding agent |
| 5. Migrate and seed DB | Prepare the development database |
| 6. Read the ticket | Understand the GitHub issue |
| 7. Build the ticket | Ask the AI agent to implement it |

Think of GitHub Actions as the **orchestrator**.

It doesn't directly implement the feature. It prepares the environment and launches the agent.

### Architecture

```text
        GitHub Issue
              |
              |
     Add agent:implement
              |
              v
       GitHub Actions
              |
              v
     agent-implement.yml
              |
              v
       Setup Environment
              |
       +------+------+
       |      |      |
     Node   Install  Database
      22    Claude   Setup
             Code
              |
              v
        Read GitHub Issue
              |
              v
        Launch Implementer
```

---

# 3. Understanding the Sandcastle Script

This is where the actual AI implementation begins.

The workflow executes:

```bash
npx tsx .sandcastle/agent-workflows/implement/implement.ts
```

Let's understand this command.

- `npx`: Executes a package or tool.
- `tsx`: Executes TypeScript files directly without requiring a separate compilation step.
- `implement.ts`: Contains the implementation workflow.

Inside `implement.ts`, we have:

```typescript
await sandcastle.run({
  name: "implement",
  agent: claudeAgent(),
  sandbox: noSandbox(),
  logging: { type: "stdout" },
  promptFile: path.join(import.meta.dirname, "prompt.md"),
});
```

Let's understand each property.

| Property | Explanation |
|---|---|
| `sandcastle.run()` | Starts an agent execution |
| `name` | Identifies this workflow |
| `agent` | Specifies Claude as the coding agent |
| `sandbox` | Defines the execution isolation configuration |
| `logging` | Sends execution logs to standard output |
| `promptFile` | Specifies the instructions given to the agent |

### What is Sandcastle?

Sandcastle is the orchestration layer used in this project to execute coding agents.

Instead of manually starting Claude Code and giving it instructions, Sandcastle provides a programmable way to launch the agent with a particular configuration.

The distinction is:

- GitHub Actions: Executes the overall workflow.
- Sandcastle: Orchestrates the agent execution.
- Claude Code: Performs the actual coding work.
- `prompt.md`: Defines what the agent should do.

### What does `noSandbox()` mean?

It configures the execution without Sandcastle's additional sandbox isolation.

This does not mean the GitHub runner has unlimited access to everything. The runner still operates within its own environment and permissions.

---

# 4. Understanding the Agent Prompt

This is arguably the most important part of the entire lesson.

Location:

`.sandcastle/agent-workflows/implement/prompt.md`

The prompt defines the agent's responsibilities and boundaries.

Consider these instructions:

```markdown
- Commit with `git commit` on the current branch.
- When the pre-commit hook rejects a commit,
  fix the work and commit again.
- The hook stays as it is.
- Finish with at least one commit and a clean working tree.
- The workflow pushes and opens the pull request.
- Leave `.github/` untouched.
```

Why are these instructions important?

Because an autonomous agent needs to understand not just what to build, but also what it is allowed to modify.

Let's examine three important rules.

### A. Commit on the current branch

The agent must implement the feature and commit its changes.

It shouldn't create an unrelated branch or modify the workflow's GitHub Actions configuration.

### B. Respect pre-commit hooks

Suppose the repository has a rule:

A particular file cannot exceed 5,000 tokens.

The agent makes changes, but the pre-commit hook rejects the commit.

What should happen?

The agent must:

1. Understand why the commit failed.
2. Inspect the affected files.
3. Refactor the implementation.
4. Run the required checks again.
5. Attempt another commit.

It cannot bypass the hook using:

```bash
git commit --no-verify
```

This is important because the agent must respect the repository's engineering standards.

### C. Leave `.github/` untouched

The agent is responsible for implementing application functionality, not modifying the factory's infrastructure.

This creates a separation of responsibilities:

- AI agent: Implements application features.
- GitHub Actions: Controls automation.
- Human developer: Reviews and approves changes.

---

# 5. Screenshot Evidence: Closing the Feedback Loop

One of the most interesting concepts in this lesson is screenshot evidence.

The prompt contains:

```markdown
- When the change shows in the UI, save a before and an after screenshot as
  PNGs in /tmp/evidence/.
```

Why is this necessary?

Imagine the agent changes a frontend component.

It might successfully:
- Modify React components.
- Pass TypeScript checks.
- Pass unit tests.
- Commit the code.

But does the UI actually look correct?

Passing automated tests doesn't necessarily mean the interface works correctly.

Therefore, the agent must visually verify its implementation.

### Before implementation

The original interface:

```text
+----------------------------------+
| Your notes                       |
|                                  |
| Only you can read this.          |
|                                  |
| [ Text area ]                    |
+----------------------------------+

+----------------------------------+
| Questions & Discussion           |
|                                  |
| Discussion content               |
+----------------------------------+
```

### After implementation

The improved interface:

```text
+----------------------------------+
| Questions & Discussion           |
|                                  |
| Your notes                       |
|                                  |
| [ Text area                  ]   |
|                                  |
|  Only you can see these          |
|  Character counter               |
|  Saved six minutes ago           |
+----------------------------------+
```

The agent captures screenshots and saves them inside:

```text
/tmp/evidence/
    before.png
    after.png
```

The subsequent GitHub Actions workflow uploads these screenshots.

The screenshots become accessible from the GitHub issue or pull request.

### Why is this powerful?

Normally, when someone submits a PR, you need to:

1. Pull the branch.
2. Install dependencies.
3. Start the application.
4. Navigate to the relevant page.
5. Verify the UI.

Now you can inspect the before-and-after screenshots directly in GitHub.

This reduces the human review effort.

**Important concept: Visual verification is another feedback loop for the coding agent.**

---

# 6. Understanding the Agent's Execution Trace

The lesson shows the agent encountering multiple problems.

Let's understand what happened.

### Problem 1: File exceeds token limit

The agent attempts to commit its changes.

The pre-commit hook rejects the commit because a file exceeds the configured token limit.

Instead of bypassing the restriction, the agent refactors the code.

For example:

Initially:

```text
lesson-page.tsx
    |
    |-- Header
    |-- Notes
    |-- Discussion
    |-- Questions
    |-- Comments
```

After refactoring:

```text
lesson-viewer/
    |
    |-- lesson-page.tsx
    |-- header.tsx
    |-- notes.tsx
    |-- discussion.tsx
    |-- questions.tsx
    |-- comments.tsx
```

This is an example of modularization.

The agent breaks a large component into smaller components.

### Problem 2: Mutation testing

The agent then executes:

```bash
npm run test:mutation
```

What is mutation testing?

Normal testing checks whether your tests detect incorrect application behaviour.

Mutation testing deliberately introduces small bugs into the code to see whether your tests catch them.

For example:

Original code:

```typescript
function isEligible(age: number) {
  return age >= 18;
}
```

A mutation testing tool might change it to:

```typescript
function isEligible(age: number) {
  return age > 18;
}
```

The test should fail because someone who is exactly 18 should be eligible.

If the test still passes, your test suite might be missing an important scenario.

A mutation is considered **killed** when the tests detect the introduced change.

In this lesson, all mutants were killed.

That means the mutation testing process found that the test suite successfully detected the generated mutations.

---

# 7. Why Does the Agent Perform Another Browser Pass?

After refactoring the code, the agent performs another browser verification.

This is important.

Consider this sequence:

```text
Implement feature
      |
      v
Run tests
      |
      v
Pre-commit rejects changes
      |
      v
Refactor components
      |
      v
Run mutation tests
      |
      v
Commit changes
      |
      v
Verify UI again
```

Why verify again?

Because refactoring can introduce frontend regressions.

For example:
- A component might stop rendering.
- A button might stop responding.
- A CSS layout might break.
- A state update might not work correctly.

The agent doesn't assume that the previous browser verification is still valid after subsequent code changes.

This is a particularly important characteristic of a reliable autonomous coding agent:

**It verifies the final implementation, not just the initial implementation.**

---

# 8. Pull Request Generation

Once the agent successfully commits its changes, the remaining GitHub Actions workflow takes over.

Remember the distinction:

The agent is instructed to:

- Implement the feature.
- Run checks.
- Capture evidence.
- Commit the changes.
- Leave a clean working tree.

The workflow is responsible for:

- Pushing the changes.
- Creating the pull request.
- Uploading evidence.
- Updating the original issue.

The result is a pull request containing:

1. Original issue context.
2. Implementation summary.
3. Before-and-after screenshots.
4. Test results.
5. Mutation testing results.
6. Files changed.
7. Merge-risk information.

The developer can review the PR without manually executing the entire implementation process.

---

# 9. Understanding Two-Way Doors and Blast Radius

The lesson introduces two important software engineering concepts.

The PR contains:

```markdown
**Door:** two-way
**Blast Radius:** lesson-page
```

### A. Two-way door

A two-way door represents a reversible decision.

For example:

Suppose the agent changes the lesson notes interface.

If the implementation is incorrect, you can revert the PR.

The change doesn't permanently commit you to an architectural decision.

Compare:

| Decision | Example |
|---|---|
| Two-way door | Change a UI component |
| One-way door | Permanently delete critical production data |

Two-way decisions are generally easier to experiment with because they can be reversed.

### B. Blast radius

Blast radius describes how much of the system could be affected if something goes wrong.

In this example:

```text
Blast Radius: lesson-page
```

The changes primarily affect the lesson page.

That is preferable to modifying:

- Authentication.
- Payment processing.
- Database architecture.
- Global application state.
- Shared infrastructure.

The smaller the blast radius, the easier it is to review, test, and roll back changes.

---

# 10. What Is Interesting About the New Module?

The agent created:

```text
app/modules/lesson-viewer/
```

The instructor identifies this as a potentially deep module.

What does that mean?

A deep module provides substantial functionality through a relatively simple interface.

For example:

```typescript
import { LessonViewer } from "./modules/lesson-viewer";

<LessonViewer lessonId={lessonId} />
```

Internally, it might contain:

```text
lesson-viewer/
    |
    |-- components/
    |-- hooks/
    |-- services/
    |-- types/
    |-- index.ts
```

The consuming component doesn't need to understand all the internal implementation details.

This is an example of encapsulation and modular design.

However, the instructor notices something:

**The new module doesn't have tests.**

This is an important observation.

Even if the agent successfully passes the existing checks, a newly created module without dedicated tests might introduce long-term maintenance risks.

This is precisely why human code review remains necessary.

---

# 11. Complete Autonomous Software Factory Architecture

Let's connect everything.

```text
                HUMAN DEVELOPER
                       |
                       |
                 Create GitHub Issue
                       |
                       v
              Add agent:implement
                       |
                       v
                GITHUB ACTIONS
                       |
                       v
             agent-implement.yml
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Node.js     Claude Code    Database
       Setup        Install       Setup
          |            |            |
          +------------+------------+
                       |
                       v
                SANDCASTLE
                       |
                       v
                 claudeAgent()
                       |
                       v
                  prompt.md
                       |
                       v
                AI IMPLEMENTER
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Read Issue   Modify Code   Browser
                                  Testing
          |            |            |
          +------------+------------+
                       |
                       v
                Automated Checks
                       |
             +---------+---------+
             |                   |
          Passed               Failed
             |                   |
             |              Fix and Retry
             |                   |
             +---------<---------+
                       |
                       v
                 Git Commit
                       |
                       v
               GitHub Actions
                       |
          +------------+------------+
          |            |            |
          v            v            v
        Push       Upload        Create PR
        Code       Evidence
          |            |            |
          +------------+------------+
                       |
                       v
                 HUMAN REVIEW
                       |
                       v
                 MERGE OR REJECT
```

---

# 12. Most Important Engineering Lessons

There are seven takeaways from this lesson.

| Concept | What you should understand |
|---|---|
| GitHub Actions | Orchestrates the implementation workflow |
| Sandcastle | Launches and manages agent execution |
| Claude Code | Performs actual coding tasks |
| Prompt engineering | Defines responsibilities, restrictions and completion criteria |
| Automated checks | Enforces engineering standards |
| Browser verification | Checks whether the UI actually works |
| Screenshot evidence | Makes implementation review easier |

## My biggest takeaway

The most important idea isn't that Claude can write code automatically.

It's that the system creates a controlled environment in which an AI agent can:

1. Receive a task.
2. Understand the codebase.
3. Implement a solution.
4. Receive feedback from automated checks.
5. Fix its own mistakes.
6. Verify its implementation.
7. Produce evidence.
8. Submit its work for human review.

This is the foundation of an **Autonomous Software Factory**.

### How this connects to Agentic Engineering

Think about the difference:

| Traditional AI coding | Autonomous Software Factory |
|---|---|
| Developer asks AI to write code | GitHub issue triggers an agent |
| Developer manually runs tests | Agent runs automated checks |
| Developer manually fixes errors | Agent responds to feedback |
| Developer manually verifies UI | Agent performs browser verification |
| Developer creates PR | Workflow creates PR |
| Developer gathers evidence | Agent captures evidence |

The real shift is from **AI-assisted coding to AI-driven software delivery**.

And remember one important thing: autonomy doesn't mean removing developers. It means moving developers away from repetitive implementation work and towards architecture, quality control, risk assessment, and reviewing engineering decisions.
