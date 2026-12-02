# Splitting Build From Review — Explained

This lesson introduces an important architectural principle for an **Autonomous Software Factory: separate code implementation from code review.**

The idea is simple:

- One agent implements the feature.
- Another agent reviews the implementation.
- Automated checks validate deterministic requirements.
- A human makes the final decision.

Let's understand how this works.

## 1. What problem are we solving?

In the previous lesson, we created an implementer workflow.

When someone adds the `agent:implement` label to a GitHub issue:

1. GitHub Actions starts the implementer workflow.
2. The coding agent reads the issue.
3. It explores the codebase.
4. It implements the requested changes.
5. It runs automated checks.
6. It creates a Pull Request.

However, notice something important:

**The implementer creates a Draft Pull Request.**

Why?

Because passing automated tests doesn't guarantee that the implementation is correct.

For example:

Imagine the issue says:

> Add a dropdown to switch between users in the DevUI.

The agent might:
- Implement the dropdown.
- Make sure TypeScript compiles.
- Make sure ESLint passes.
- Make sure existing tests pass.

But it might still:
- Forget to close the dropdown after selection.
- Introduce a UI bug.
- Violate an architectural convention.
- Create unnecessary abstractions.
- Miss an edge case.

Therefore, we need another layer of validation.

---

## 2. Understanding the Three Layers of Review

The lesson introduces three layers.

### Layer 1: Automated Checks

These are deterministic checks.

They produce predictable results for the same code and environment.

Examples:

| Check | What it verifies |
|---|---|
| TypeScript | Type correctness |
| ESLint | Coding standards |
| Unit tests | Individual functions |
| Integration tests | Component interactions |
| Build | Whether the application compiles |
| Mutation testing | Whether tests detect injected bugs |

For example:

```bash
npm run lint
npm run typecheck
npm run test
npm run build
```

If these checks pass, we know the code satisfies certain predefined requirements.

However, they cannot understand every architectural or logical problem.

### Layer 2: Automated Review

This is where an LLM-powered coding agent reviews the implementation.

The repository already contains a skill called:

`/code-review`

The review agent examines the Pull Request and looks for problems such as:

- Incorrect business logic.
- Missing edge cases.
- Architectural violations.
- Poor error handling.
- Security issues.
- Unnecessary complexity.
- Violations of project conventions.

Unlike automated tests, this review requires reasoning.

For example:

```text
Automated test:
Does the function return the expected output?

Automated review:
Is this the right way to implement this functionality?
Does this implementation introduce architectural problems?
Are there edge cases that the tests missed?
```

The review agent can also attempt to fix the issues it discovers.

**Important:** LLM-based reviews are nondeterministic. The same code might receive different feedback across multiple runs.

Therefore, automated review is another validation layer, not a guarantee of correctness.

### Layer 3: Human Review

Finally, a developer reviews the Pull Request.

The developer checks:

- Whether the implementation satisfies the requirements.
- Whether the agent's fixes are correct.
- Whether the architecture makes sense.
- Whether the changes are safe to merge.

The human remains responsible for approving the implementation.

---

## 3. Understanding the Complete Workflow

Here is the architecture introduced in this lesson.

```text
             GitHub Issue
                   |
                   |
          agent:implement
                   |
                   v
          GitHub Actions
                   |
                   v
          Implementer Agent
                   |
                   v
           Write Code
                   |
                   v
         Run Automated Checks
                   |
                   v
          Create Draft PR
                   |
                   |
          agent:review
                   |
                   v
          GitHub Actions
                   |
                   v
           Review Agent
                   |
                   v
            /code-review
                   |
                   v
        Analyze Pull Request
                   |
                   v
          Identify Problems
                   |
                   v
        Attempt to Fix Issues
                   |
                   v
          Update Pull Request
                   |
                   v
         Mark PR Ready for Review
                   |
                   v
            Human Review
                   |
                   v
          Approve / Request Changes
                   |
                   v
               Merge
```

The key architectural decision is that implementation and review are separate workflows.

---

## 4. What does `agent:review` actually do?

The repository already contains this GitHub label.

When you add:

```text
agent:review
```

to the Pull Request, it triggers the review workflow.

Conceptually, the workflow performs these operations:

| Step | Action |
|---|---|
| 1 | Detect the `agent:review` label |
| 2 | Trigger GitHub Actions |
| 3 | Check out the repository |
| 4 | Load the coding agent environment |
| 5 | Execute the `/code-review` skill |
| 6 | Analyze the Pull Request |
| 7 | Attempt to fix identified issues |
| 8 | Update the Pull Request |
| 9 | Mark the PR ready for human review |

One important distinction:

The review agent isn't simply checking whether tests pass.

It is reasoning about the implementation and trying to identify problems that deterministic checks cannot detect.

---

## 5. Practical Exercise: Run the Review Workflow

Now let's understand what you need to do.

### Step 1: Reset the repository

Execute:

```bash
npm run reset add-factory-workflows
```

This brings your repository to the starting commit for this lesson.

It includes:
- Factory workflows.
- Implementer workflow.
- Review workflow.

Make sure you still have the Draft PR created in the previous lesson.

### Step 2: Verify your Draft PR

Open your GitHub repository.

Navigate to:

```text
Repository → Pull Requests
```

Open the PR created by the implementer.

Verify:

- PR status is Draft.
- Automated checks have passed.
- The implementation is present.

### Step 3: Trigger automated review

On the right-hand side of your Pull Request:

```text
Labels → agent:review
```

Select the label.

This triggers the GitHub Actions review workflow.

### Step 4: Inspect GitHub Actions

Navigate to:

```text
Repository → Actions
```

Find the review workflow associated with your PR.

Observe:

1. How the workflow starts.
2. How the agent environment is initialized.
3. How the `/code-review` skill is executed.
4. How the agent identifies problems.
5. How the agent applies fixes.
6. How the PR status changes.

### Step 5: Verify the outcome

Return to your Pull Request.

The expected outcome is:

- The review workflow completes.
- Any attempted fixes are reflected in the PR.
- The PR is no longer marked as Draft.
- The PR is ready for human review.

You should still personally inspect the resulting changes before approving or merging.

---

## 6. Why Separate Build and Review Agents?

This is probably the most important architectural concept in this lesson.

Consider two approaches.

**Approach A: Single-agent implementation**

```text
Agent
  |
  ├── Understand requirements
  ├── Write code
  ├── Review its own code
  └── Submit PR
```

Problem:

The same agent that made the implementation decisions is also responsible for identifying their mistakes.

It might overlook problems caused by its own assumptions.

**Approach B: Separate implementation and review workflows**

```text
Implementer Agent
       |
       v
    Draft PR
       |
       v
  Review Agent
       |
       v
  Fix Problems
       |
       v
   Human Review
```

Advantages:

1. Separation of responsibilities.
2. Independent reasoning during review.
3. Better opportunities to catch implementation mistakes.
4. Clearer workflow orchestration.
5. Human approval remains the final quality gate.

One nuance: separate workflows do not automatically mean independent models or completely independent reasoning. The review agent may use the same underlying LLM, but it has a different task and responsibility.

---

## 7. How This Connects to an Autonomous Software Factory

Think about this as a manufacturing process.

| Software Factory | Manufacturing Factory |
|---|---|
| GitHub Issue | Production order |
| Implementer Agent | Manufacturing machine |
| Automated Checks | Quality testing equipment |
| Review Agent | Quality inspector |
| Human Reviewer | Final quality approval |
| Merge | Product release |

The implementer produces the software.

The automated checks verify predefined requirements.

The review agent performs an additional inspection.

The human gives the final approval.

This separation makes the factory more reliable and easier to scale.

---

## 8. Important Takeaways

Remember these five concepts:

1. **Implementation and review should be separate responsibilities.**
2. Automated checks are deterministic, whereas LLM reviews are nondeterministic.
3. The `/code-review` skill performs automated code review.
4. The `agent:review` GitHub label triggers the review workflow.
5. A PR becoming ready for review does not mean it is automatically approved or merged.

### What you should understand before the next lesson

You should be able to answer:

- Why does the implementer create a Draft PR?
- Why aren't passing automated checks sufficient?
- What is the difference between automated checks and automated review?
- How does the `agent:review` label trigger GitHub Actions?
- Why should implementation and review be separate workflows?
- Why is human review still necessary?

**My key takeaway:** An autonomous software factory shouldn't trust an agent simply because it successfully wrote code. It should have a separate quality-control process that challenges the implementation before a human approves it.
