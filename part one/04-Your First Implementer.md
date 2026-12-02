# Your First Implementer — Complete Explanation

This lesson is where your **Autonomous Software Factory actually starts doing work.**

Until now, you've been learning how to build the infrastructure around an AI coding agent:
- Workflows
- GitHub Actions
- Agent skills
- Sandboxing
- Secrets and permissions
- Automated checks
- Bug diagnosis
- Frontend verification

Now you're going to connect these pieces and run your first autonomous implementation workflow.

Let's understand what you're building and what happens behind the scenes.

# 1. What are we trying to achieve?

Imagine you're building an application used by thousands of students.

One student reports:

> The lesson notes section looks terrible. There's too much space at the top, and it would look better near the Questions & Discussion section.

Traditionally, a developer would:
1. Read the feedback.
2. Understand the problem.
3. Create a ticket.
4. Investigate the code.
5. Implement the fix.
6. Run tests.
7. Create a Pull Request.

In an autonomous software factory, an AI agent can perform most of these activities.

The workflow looks like this:

```text
          USER
            |
            |
      Submits Feedback
            |
            v
      GitHub Issue Created
            |
            |
     Add agent:implement
            |
            v
      GitHub Actions Triggered
            |
            v
      Implementer Workflow
            |
            v
       AI Coding Agent
            |
      +-----+------+
      |            |
      v            v
  Read Skills   Read Issue
      |            |
      +-----+------+
            |
            v
     Understand Codebase
            |
            v
      Implement Changes
            |
            v
       Run Checks
            |
            v
      Create Pull Request
            |
            v
       Human Review
```

**Important:** GitHub Actions orchestrates the process, while the AI coding agent performs the actual engineering work.

---

# 2. Step 1: Sync Your Fork

The first activity is synchronizing your local repository with GitHub.

You have been following multiple lessons in the course. Each lesson involves resetting the repository to different commits.

As a result, your local repository might contain commits that your GitHub fork doesn't have.

For example:

```text
Local main:

A → B → C → D → E → F → G

GitHub main:

A → B → C
```

Your local repository is three commits ahead.

The latest commit should be:

```text
add-factory-workflows
```

### Why is synchronization necessary?

Remember:

**GitHub Actions runs on GitHub, not on your local machine.**

Even if you have created workflow files locally, GitHub cannot execute them until those files are pushed to your remote repository.

Run:

```bash
git push
```

If Git rejects the push because your local and remote histories have diverged:

```bash
git push --force-with-lease
```

Be careful: force-pushing rewrites the remote branch history. Use it here only because the course explicitly expects your fork to match the selected lesson state.

### Verify

Open your GitHub repository.

Navigate to:

```text
.github/
    workflows/
        agent-explore.yml
        agent-implement.yml
```

These are GitHub Actions workflow definitions.

They describe how different AI agents are executed.

---

# 3. Step 2: File User Feedback

Now you simulate a real user submitting feedback.

Start your development server and open the Dev UI.

Log in as:

```text
Emma Wilson
```

At the bottom, you'll find:

```text
Send feedback
```

Clicking this button opens a feedback form.

### What happens when you submit feedback?

The application creates a GitHub issue in your repository.

The important distinction is:

You're not creating a developer ticket manually.

You're simulating an actual user reporting a problem.

For example:

**Title:**

```text
Lesson notes look like garbage.
```

**Description:**

```text
The lesson notes section looks like hot garbage.

I don't know how this got approved. It looks amateurish
and gives a bad impression to students.

Maybe it could be more integrated with the bit at the bottom.
```

Notice something important.

The feedback doesn't explain:
- Which React component is responsible.
- Which CSS property needs modification.
- Which file contains the problem.
- What implementation approach should be used.

It only describes the user's experience.

### Why intentionally vague feedback?

Because this is what happens in real-world software development.

Users describe symptoms, not implementation details.

The implementer must investigate the codebase and translate user feedback into technical changes.

This tests an important capability:

**Can an AI agent independently understand an ambiguous requirement and implement a reasonable solution?**

---

# 4. Step 3: Understand GitHub Labels

Now you create labels that control the software factory.

Run the provided commands in your terminal.

For example:

```bash
gh label create "agent:implement" \
  --color 1D76DB \
  --description "Hand this issue to the implementer agent" \
  --force
```

The command uses GitHub CLI (`gh`).

Let's understand the labels.

| Label | Purpose |
|---|---|
| `agent:implement` | Trigger implementation workflow |
| `agent:review` | Trigger review workflow |
| `agent:explore` | Trigger exploration workflow |
| `agent:implement-spec` | Trigger specification implementation |
| `agent:in-progress` | Agent is currently working |
| `agent:queued` | Waiting in the implementation queue |
| `agent:blocked` | Agent execution failed |
| `needs-a-human` | Human intervention required |

### Why use labels instead of manually triggering workflows?

Labels provide an event-driven architecture.

Think about this:

Without labels:

```text
Developer
   |
   v
Manually starts workflow
   |
   v
Agent executes
```

With labels:

```text
Developer adds label
        |
        v
GitHub detects label event
        |
        v
GitHub Actions starts workflow
        |
        v
Agent executes
```

This is important because different labels can trigger different workflows.

For example:

```text
agent:explore
      |
      v
Explore workflow


agent:implement
      |
      v
Implement workflow


agent:review
      |
      v
Review workflow
```

You are effectively creating an event-driven orchestration mechanism for AI agents.

---

# 5. Step 4: Run Your First Implementer

This is the most important part of the lesson.

Open the GitHub issue you created.

Find the Labels section.

Add:

```text
agent:implement
```

What happens next?

GitHub detects that the issue has received a particular label.

The corresponding GitHub Actions workflow starts.

The workflow is defined in:

```text
.github/workflows/agent-implement.yml
```

This file is essentially the entry point for your implementer.

### Understand the execution sequence

The high-level execution looks like this:

**Step 1: GitHub Actions starts**

GitHub identifies the event and starts the configured workflow.

**Step 2: Workflow prepares the environment**

The workflow prepares the execution environment, checks out the repository and configures the required dependencies and credentials.

**Step 3: Agent receives the issue**

The agent receives the issue description and relevant repository context.

**Step 4: Agent loads skills**

Remember the earlier lesson about agent skills?

Skills provide specialized instructions for performing particular engineering tasks.

For example:

```text
Agent
  |
  v
Load relevant skills
  |
  v
Understand repository conventions
  |
  v
Investigate issue
```

**Step 5: Agent investigates the codebase**

The agent searches for the lesson notes component.

It might discover:

```text
app/
  components/
    lesson-notes.tsx
  routes/
    lessons/
```

These are illustrative paths, not confirmed paths from your repository.

The agent investigates:
- Where the notes component is rendered.
- How its styling works.
- Where Questions & Discussion is rendered.
- Whether moving the component affects other functionality.

**Step 6: Agent implements the solution**

It might:
- Remove unnecessary top padding.
- Add a character counter.
- Move the notes section closer to Questions & Discussion.

**Step 7: Agent verifies its changes**

It should run the relevant checks.

For example:

```bash
npm run typecheck
npm run lint
npm test
```

The exact commands depend on the workflow and repository configuration.

**Step 8: Agent hands over its work**

The expected handoff is a Pull Request for human review.

The agent shouldn't simply change code and declare success.

It needs to provide an inspectable result.

---

# 6. Step 5: Watch GitHub Actions Carefully

The course specifically asks you not to wait passively for the workflow to finish.

Open:

```text
GitHub Repository
       |
       v
     Actions
       |
       v
  agent-implement
       |
       v
  Running workflow
```

You should investigate three things.

### A. Find what's running the workflow

Open:

```text
.github/workflows/agent-implement.yml
```

Look for:

- `on`: What event triggers the workflow?
- `jobs`: What jobs are executed?
- `runs-on`: Where does the workflow run?
- `steps`: What individual operations happen?
- `env`: What environment variables are configured?
- `permissions`: What GitHub permissions are granted?

This tells you how the implementer is orchestrated.

### B. Read the prompts

Look for the instructions passed to the AI agent.

A prompt typically defines:

1. What the agent is supposed to do.
2. What issue it should investigate.
3. Which skills it should load.
4. What engineering standards it must follow.
5. What verification it must perform.
6. How it should hand over its work.

Remember:

**The workflow determines how the agent is launched. The prompt determines what the agent is asked to accomplish.**

### C. Understand the agent trace

Watch the agent's execution.

You will typically see interactions resembling:

```text
User/Issue Input
       |
       v
Model receives prompt
       |
       v
Model decides next action
       |
       v
Tool call: Search files
       |
       v
Tool result: Matching files
       |
       v
Model analyzes results
       |
       v
Tool call: Edit file
       |
       v
Tool result: File updated
       |
       v
Model continues
```

This is the agent loop you studied in the earlier lessons.

The model doesn't independently access your computer.

The harness provides tools that allow it to interact with its environment.

---

# 7. Understanding the Architecture: Who Does What?

This is probably the most important conceptual takeaway.

There are multiple components involved, and each has a different responsibility.

| Component | Responsibility |
|---|---|
| GitHub Issues | Stores user feedback and engineering tickets |
| GitHub Labels | Signals which workflow should execute |
| GitHub Actions | Orchestrates workflow execution |
| Harness | Connects the model with tools and the execution environment |
| LLM | Reasons, plans and decides what to do |
| Agent Skills | Provide specialized instructions |
| Sandbox | Provides an isolated execution environment |
| Repository | Contains the application source code |
| Automated Checks | Verify the implementation |
| Pull Request | Provides the handoff for human review |

Think of it this way:

- **LLM = Brain**
- **Harness = Interface between the brain and tools**
- **Skills = Specialized knowledge**
- **Sandbox = Workspace**
- **GitHub Actions = Orchestrator**
- **GitHub Issues = Work queue**
- **Pull Request = Deliverable**

This is the foundation of an autonomous software factory.

---

# 8. What if the workflow fails?

The lesson also asks you to investigate failures.

One common reason is missing API credentials.

For example, your workflow might require an API key for the model provider.

If the secret isn't configured, the agent cannot authenticate with the model provider.

The execution might look like:

```text
GitHub Actions
      |
      v
Start workflow
      |
      v
Initialize harness
      |
      v
Authenticate with LLM provider
      |
      v
Authentication failure
      |
      v
Workflow fails
```

Check:
- GitHub repository secrets.
- Required API keys.
- Workflow permissions.
- Harness configuration.
- Dependency installation.
- Agent execution logs.

The important point is that a failed workflow doesn't necessarily mean the agent wrote incorrect code.

It could be an infrastructure or configuration problem.

---

# 9. What You Should Learn From This Lesson

There are five major concepts you should understand before moving forward.

| Concept | What you should understand |
|---|---|
| Event-driven execution | Adding a GitHub label can trigger an agent |
| Workflow orchestration | GitHub Actions controls the execution sequence |
| Agent execution | The model uses tools to investigate and modify code |
| Context engineering | Issues, prompts and skills provide the agent with context |
| Human handoff | The agent produces a result that can be reviewed through a PR |

## 10. Practical Exercise: Trace the Entire Execution

After completing the lesson, try answering these questions without looking at the course material.

1. Why do we need to push local commits to GitHub before running the workflow?
2. What happens internally when `agent:implement` is added to an issue?
3. What is the responsibility of `agent-implement.yml`?
4. How does the agent receive the issue description?
5. What is the difference between an LLM and a harness?
6. Why does the agent load skills?
7. Where does the agent execute its commands?
8. How does the agent verify its implementation?
9. What happens if the model provider API key is missing?
10. Why does the agent create a Pull Request instead of directly deploying the changes?

---

### My key takeaway

This lesson demonstrates the transition from **building individual AI coding capabilities to orchestrating an autonomous engineering workflow.**

Previously, you were learning how to make an agent better at coding, testing, debugging and understanding an application.

Now you're connecting those capabilities to an external event (GitHub issue + label) so that an agent can independently pick up work and execute it.

The bigger picture is:

**User feedback → Ticket → Agent orchestration → Autonomous implementation → Verification → Human review.**

That's the beginning of an autonomous software factory.
