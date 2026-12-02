# Chaining The Whole Factory — Complete Explanation

This lesson is about making your **Autonomous Software Factory run end-to-end without manually triggering every workflow.**

In previous lessons, you built individual workflows:

1. Explore — investigates an issue and creates an implementation plan.
2. Implement — writes code and creates a draft PR.
3. Review — independently reviews the implementation.
4. Human — makes the final merge decision.

Until now, you had to manually trigger some of these workflows.

This lesson connects them together.

## 1. What are we trying to achieve?

Imagine a user reports a bug or requests a feature through your application.

Previously, the workflow looked like this:

```text
User submits feedback
        |
        v
GitHub Issue Created
        |
        v
Explore Agent
        |
        v
Human manually selects ticket
        |
        v
Implement Agent
        |
        v
Draft PR Created
        |
        v
Human manually applies review label
        |
        v
Review Agent
        |
        v
Human reviews and merges PR
```

There were two manual hand-offs:

- Explore → Implement
- Implement → Review

The objective is to automate these two transitions.

The new workflow becomes:

```text
       User submits feedback
                 |
                 v
          GitHub Issue
                 |
                 v
          Explore Agent
                 |
                 v
          Evaluate Verdict
                 |
       +---------+----------+
       |         |          |
       v         v          v
   easy-call  needs-a-human blocked
       |         |          |
       v         v          v
   Implement   STOP        STOP
       |
       v
   Draft PR
       |
       v
   Review Agent
       |
       v
   Review Results
       |
       v
   Human Approval
       |
       v
      Merge
```

**Important:** The factory is automated, but the final merge decision remains with a human.

---

# 2. First Automation: Explore → Implement

This is the first important change.

Previously, the Explore agent investigated an issue and generated an implementation plan.

But it didn't decide whether implementation could begin automatically.

Now, we introduce something called a **VERDICT**.

### What is a verdict?

The Explore agent evaluates every issue and assigns exactly one of three tags.

| Verdict | Meaning | What happens next? |
|---|---|---|
| `easy-call` | The implementation is straightforward and doesn't require human judgment. | Automatically triggers Implement. |
| `needs-a-human` | A human must make a decision before implementation. | Workflow stops. |
| `blocked` | Missing information or an external dependency prevents progress. | Workflow stops. |

Let's understand each one.

### A. easy-call

Suppose someone reports:

```text
The landing page should have left-aligned content
instead of center-aligned content.
```

The Explore agent investigates:

- Which component controls the landing page?
- Which CSS classes need modification?
- Are there existing design conventions?
- Can this change be implemented without making product decisions?

If everything is straightforward, it assigns:

```text
easy-call
```

The workflow automatically triggers the Implement agent.

No human intervention is required.

### B. needs-a-human

Suppose someone reports:

```text
We should migrate our database from PostgreSQL to MongoDB.
```

This is not a straightforward coding task.

Someone needs to evaluate:

- Whether migration is necessary.
- Architectural implications.
- Data consistency.
- Performance trade-offs.
- Migration costs.

The agent assigns:

```text
needs-a-human
```

The factory stops and waits for human intervention.

### C. blocked

Suppose someone reports:

```text
Fix the payment integration issue.
```

But the issue doesn't contain:

- API details.
- Error messages.
- Reproduction steps.
- Relevant external system information.

The agent cannot proceed because it lacks necessary information.

It assigns:

```text
blocked
```

The factory stops until the missing information becomes available.

### Where is this implemented?

You need to inspect three files.

**File 1:**

```text
.sandcastle/agent-workflows/explore/prompt.md
```

Look for the `VERDICT` section.

This contains the instructions that tell the LLM how to classify issues.

Remember:

The verdict criteria are essentially the decision-making rules of your software factory.

**File 2:**

```text
.sandcastle/agent-workflows/explore/plan-schema.ts
```

Look for the `tag` field.

This defines the structure of the exploration plan and the tags associated with issues.

For example, conceptually:

```typescript
{
  issues: [
    {
      title: "Fix landing page alignment",
      tag: "easy-call"
    },
    {
      title: "Migrate database",
      tag: "needs-a-human"
    },
    {
      title: "Fix payment integration",
      tag: "blocked"
    }
  ]
}
```

This is an illustrative example of the structure, not necessarily the exact schema.

**File 3:**

```text
.github/workflows/agent-explore.yml
```

Find the `Apply the plan` step.

This is where the automation happens.

Conceptually, the logic is:

```yaml
if issue_tag == "easy-call":
    remove_label("agent:in-progress")
    add_label("agent:implement")
```

Why remove the old label?

Because the exploration phase has finished.

Why add `agent:implement`?

Because adding this label triggers the implementation workflow.

**Key concept:** GitHub labels are being used as workflow triggers.

---

# 3. Second Automation: Implement → Review

Now let's understand the second hand-off.

Previously, the Implement agent:

1. Reads the issue.
2. Understands the requirements.
3. Modifies the code.
4. Runs tests.
5. Creates a draft pull request.

But after creating the PR, the workflow stops.

Someone had to manually apply:

```text
agent:review
```

Now this is automated.

### Where is this implemented?

Open:

```text
.github/workflows/agent-implement.yml
```

Find:

```text
Hand the pull request to the reviewer
```

This step executes after the draft PR is created.

Conceptually:

```yaml
- name: Hand the pull request to the reviewer
  run: |
    gh pr edit "$PR_NUMBER" \
      --add-label "agent:review"
```

This is illustrative; check the actual workflow for the exact implementation.

What happens next?

1. Implement agent creates a draft PR.
2. Workflow applies `agent:review`.
3. GitHub detects the label.
4. Review workflow starts.
5. Review agent examines the changes.

Now both hand-offs are automated.

---

# 4. Starting the Factory From the Application

This is the most interesting part.

Previously, you might have created a GitHub issue manually.

Now the application itself can start the factory.

The feedback flow has been modified to automatically add:

```text
agent:explore
```

to every newly created issue.

The process:

```text
User opens application
        |
        v
Clicks Send Feedback
        |
        v
Enters issue title and description
        |
        v
Clicks File Issue
        |
        v
Application creates GitHub Issue
        |
        v
Adds agent:explore label
        |
        v
Explore workflow starts
```

### Example issue

Title:

```text
Landing Page
```

Description:

```text
I don't really like the current design of the landing page.
I think it could use a little bit more left alignment.

The center alignment looks cheesy and doesn't grab attention.
Overall, it looks pretty half finished.
```

When you click **File Issue**, the factory starts automatically.

You don't need to manually open GitHub Actions or trigger the Explore workflow.

---

# 5. Understanding the Complete Architecture

Let's look at the responsibilities of each component.

| Component | Responsibility | Trigger |
|---|---|---|
| Feedback application | Collects user feedback | User submits feedback |
| GitHub Issues | Stores requirements | Issue creation |
| Explore agent | Investigates and classifies issues | `agent:explore` |
| Plan schema | Defines structured exploration output | Used by Explore |
| Explore workflow | Routes approved issues to implementation | `easy-call` verdict |
| Implement agent | Writes code and creates PR | `agent:implement` |
| Implement workflow | Routes PR to review | PR creation |
| Review agent | Independently reviews code | `agent:review` |
| Human | Makes final merge decision | Review completion |

Notice something important:

**The agents don't directly call each other. GitHub Actions and labels coordinate the hand-offs.**

This creates loosely coupled workflows.

Each agent has a specific responsibility, and GitHub handles the orchestration.

---

# 6. Why Does the Lesson Emphasize Non-Determinism?

One of the prerequisites discusses non-determinism.

Why?

Because LLM decisions aren't guaranteed to be identical every time.

Imagine submitting the same issue twice.

First execution:

```text
Explore Agent
     |
     v
easy-call
     |
     v
Implement
     |
     v
Review
```

Second execution:

```text
Explore Agent
     |
     v
needs-a-human
     |
     v
STOP
```

The same issue might receive different verdicts because an LLM's output can vary.

This means you cannot guarantee that every issue will complete the entire factory pipeline.

That's why the verdict criteria in `prompt.md` are important.

You should continuously improve them with:

- Clear decision-making criteria.
- Examples of easy-to-implement issues.
- Examples requiring human decisions.
- Examples of blocked issues.

---

# 7. Practical Exercise: What You Should Actually Do

Follow this sequence in your repository.

### Step 1: Cherry-pick the commit

```bash
npm run cherry-pick
```

Select:

```text
chain-factory-end-to-end
```

Then:

```bash
git push
```

### Step 2: Inspect Explore

Open:

```text
.sandcastle/agent-workflows/explore/prompt.md
```

Understand the verdict criteria.

Then inspect:

```text
.sandcastle/agent-workflows/explore/plan-schema.ts
```

Understand how the verdict is represented structurally.

### Step 3: Inspect Explore workflow

Open:

```text
.github/workflows/agent-explore.yml
```

Find:

```text
Apply the plan
```

Understand how `easy-call` triggers implementation.

### Step 4: Inspect Implement workflow

Open:

```text
.github/workflows/agent-implement.yml
```

Find:

```text
Hand the pull request to the reviewer
```

Understand how the review label triggers the next workflow.

### Step 5: Test the complete factory

Open your application.

Click:

```text
Send feedback
```

Submit the landing-page alignment issue.

Click:

```text
File Issue
```

Now monitor the GitHub repository.

You should observe:

1. Explore workflow starts.
2. Explore investigates the issue.
3. Explore generates a plan and verdict.
4. If verdict is `easy-call`, Implement starts.
5. Implement modifies the application.
6. Implement creates a draft PR.
7. Review workflow starts automatically.
8. Review agent checks the implementation.

If the verdict is `needs-a-human` or `blocked`, the pipeline stops at that stage.

---

# 8. Most Important Engineering Concepts to Learn

There are five important architectural concepts in this lesson.

| Concept | What you should understand |
|---|---|
| Workflow orchestration | Multiple independent workflows coordinate to complete a larger task. |
| Event-driven architecture | Adding a GitHub label triggers another workflow. |
| Agent hand-offs | Each agent passes structured information to the next agent. |
| Human-in-the-loop | Agents automate work, but humans retain important decision-making authority. |
| Non-determinism | LLM decisions can vary, so the pipeline needs clear decision criteria and safe stopping points. |

## 9. My Take: What Is the Bigger Picture?

Think about this architecture as a miniature autonomous software engineering organization.

You have:

- **Product Manager:** Explore agent understands requirements and decides whether the task is ready.
- **Software Engineer:** Implement agent writes the code.
- **Code Reviewer:** Review agent independently evaluates the implementation.
- **Engineering Manager:** Human makes the final merge decision.
- **Orchestrator:** GitHub Actions coordinates the entire process.

The interesting architectural decision is that GitHub labels act as the communication mechanism between agents.

This is different from building one massive agent that performs everything.

Instead, you have multiple specialized agents, independent workflows, structured hand-offs and explicit decision gates.

**The ultimate takeaway:**

You are moving from an AI coding assistant that helps a developer write code to an autonomous software factory that can receive a requirement, investigate it, implement it, create a PR and review its own work—with human supervision at critical decision points.
