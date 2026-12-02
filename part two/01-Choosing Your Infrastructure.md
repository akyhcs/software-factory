This lesson, **“Choosing Your Infrastructure,”** is where you move from understanding how the Software Factory works to deciding which actual services will power it.

In the previous lessons, you built the automation logic. Now you're deciding where that automation will run, how it will be triggered, and how you'll monitor it.

Let's connect this to everything we've learned so far.

# 1. First, understand the big picture

Your Software Factory has five infrastructure components:



| Component | Responsibility | Example products |
|---|---|---|
| Ticket Tracker | Stores software tasks and issues | Linear, GitHub Issues, Jira |
| Git Host | Stores source code and pull requests | GitHub, GitLab |
| Runner | Provides the environment where AI agents execute | GitHub Actions, E2B, Daytona |
| Orchestrator | Coordinates and manages agent execution | Temporal, Inngest |
| Observability | Tracks executions, failures, logs and costs | Langfuse, LangSmith, Braintrust |

Let's understand each one.

# 2. Understand the five infrastructure components

### A. Ticket Tracker – Where work originates

This is where developers create tasks.

For example:

```text
Issue #101

Title: Add password reset functionality

Description:
Users should be able to reset their password
using their registered email address.
```

The ticket tracker stores:
- Issue description.
- Requirements.
- Priority.
- Status.
- Labels.

In our previous factory, we used GitHub Issues.

For example:

```text
agent:explore
agent:implement
```

These labels trigger different workflows.

**Important:** The ticket tracker is the entry point into your Software Factory.

### B. Git Host – Where code lives

This is where your source code is maintained.

Examples:
- GitHub
- GitLab
- Bitbucket

In our previous lessons, we used GitHub.

The Git host handles:
- Source code repositories.
- Branches.
- Commits.
- Pull requests.
- Code reviews.
- Merge operations.

For example:

```text
Issue #101
    |
    v
AI Agent implements feature
    |
    v
Creates feature branch
    |
    v
Pushes code to GitHub
    |
    v
Creates Pull Request
```

**Important:** GitHub stores and manages your code. It doesn't necessarily have to execute your AI agents.

That's where the next component comes in.

### C. Runner – Where AI agents actually execute

This is one of the most important decisions in this lesson.

A runner provides the execution environment for your AI coding agent.

Remember our previous implementation?

We had:

```text
GitHub Actions
      |
      v
Checkout repository
      |
      v
Install dependencies
      |
      v
Start AI coding agent
      |
      v
Agent explores codebase
      |
      v
Agent implements changes
      |
      v
Run tests
      |
      v
Create PR
```

GitHub Actions was acting as our runner.

But there are other options.

The lesson categorizes runners into four types.

| Runner type | Explanation |
|---|---|
| CI Runner | Uses CI infrastructure to execute agents |
| MicroVM API | Creates isolated virtual machines for agent execution |
| Bundled Agent Platform | Provides agent execution infrastructure as a managed service |
| Bring-your-own Worker | You manage your own machines and execution environments |

Let's understand the difference.

**1. CI Runner**

Examples: GitHub Actions and GitLab CI.

You use an existing CI/CD platform to execute your agents.

Advantages:
- Easy integration with Git.
- Existing CI/CD infrastructure.
- Familiar workflows.

Disadvantages:
- Execution limits.
- Potentially expensive at scale.
- Less flexibility over execution environments.

**2. MicroVM API**

Examples: E2B and Daytona.

Instead of using traditional CI runners, you request an isolated virtual machine through an API.

For example:

```text
Orchestrator
     |
     v
E2B API
     |
     v
Create isolated VM
     |
     v
Clone GitHub repository
     |
     v
Execute AI agent
     |
     v
Generate code changes
```

Advantages:
- Better isolation.
- Independent execution environments.
- Flexible resource allocation.

This becomes particularly interesting when multiple AI agents execute simultaneously.

**3. Bundled Agent Platform**

These platforms provide infrastructure specifically designed for executing agents.

Rather than assembling everything yourself, you use their managed execution capabilities.

**4. Bring-your-own Worker**

You manage your own infrastructure.

For example:

```text
Your Cloud Infrastructure
          |
          v
     Docker Worker
          |
          v
     AI Coding Agent
```

You control:
- CPU and memory.
- Docker environments.
- Networking.
- Security.
- Execution limits.

You also take responsibility for maintaining the infrastructure.

---

### D. Orchestrator – The brain coordinating the factory

This is different from the runner.

Remember:

**Runner = Where the agent executes.**

**Orchestrator = Decides what should execute, when, and in what order.**

Suppose you have this workflow:

```text
Issue Created
     |
     v
Explore Agent
     |
     v
Implementation Agent
     |
     v
Review Agent
     |
     v
Checks
     |
     v
Pull Request Ready
```

The orchestrator coordinates these steps.

It can handle:
- Workflow sequencing.
- Dependencies between agents.
- Retries.
- Timeouts.
- Failure handling.
- Parallel execution.
- Execution state.

Examples worth researching include:

- Temporal
- Inngest

One important distinction: GitHub Actions can also orchestrate workflows. Moving to a separate orchestrator means separating this responsibility from your CI platform.

### E. Observability – Monitoring the entire factory

Imagine your factory processes 100 issues.

Some agents succeed, some fail, and some consume significantly more tokens than others.

How would you know?

That's where observability comes in.

You want to monitor:

| Metric | Why it matters |
|---|---|
| Execution time | How long does each agent take? |
| Token consumption | How much does each run cost? |
| Success rate | How many tasks complete successfully? |
| Failure rate | How many executions fail? |
| Retry count | How often are agents retrying? |
| Agent logs | What happened during execution? |

Examples worth researching:
- Langfuse
- LangSmith
- Braintrust

---

# 3. What exactly are you supposed to do in this lesson?

This is not a coding exercise.

You are making infrastructure decisions.

The instructor wants you to:

**Step 1: Add the software-factory skill**

Execute:

```bash
npm run cherry-pick add-software-factory-skill
```

This adds:

```text
.agents/
  skills/
    software-factory/
      SKILL.md
      references/
```

The skill provides shared terminology and reference material to your AI agent.

**Step 2: Read the reference documents**

Pay particular attention to:

```text
TICKET-TRACKERS.md
GIT-HOSTS.md
RUNNERS.md
OBSERVABILITY-PLATFORMS.md
```

These are surveys of available infrastructure products.

Don't assume their pricing or product information is current.

**Step 3: Start a grilling session**

Open your coding agent and execute:

```text
/grill-me about creating a new /software-factory.

I want to move off this GitHub Actions-based setup
into new infrastructure.

Let's not worry about any new tasks yet.
Let's just think about the services.

Ask one question at a time.
```

The agent will interview you about your requirements.

For example:

1. Do you want to continue using GitHub?
2. Which ticket tracker do you prefer?
3. How many agents might execute simultaneously?
4. Do you need isolated execution environments?
5. What's your monthly infrastructure budget?
6. How important is execution monitoring?

You answer each question.

The agent researches the available products and helps you make decisions.

**Step 4: Finalize all five components.**

You should finish with a decision for each infrastructure slot.

---

# 4. How this connects to our previous Software Factory lessons

Let's look at the progression.

| Previous lesson | What you learned |
|---|---|
| Software Factory | Overall architecture |
| Sandboxing the Factory | Isolating agent execution |
| Secrets and Permissions | Securing credentials |
| First Implementer | Building the implementation agent |
| Splitting Build From Review | Separating implementation and review |
| Automated Checks | Deterministic validation |
| Retro Run | Improving reviewer and checks |
| Chaining the Whole Factory | Connecting everything end-to-end |
| Choosing Your Infrastructure | Selecting production infrastructure |

Notice the progression.

Initially, you built a factory using GitHub Actions.

Now you're asking:

**Should GitHub Actions continue to be responsible for executing and coordinating everything, or should we move to dedicated infrastructure?**

That's the architectural decision.

# 5. My recommendation: Don't choose tools before understanding requirements

For a production-grade autonomous Software Factory, I would initially investigate this combination:

| Component | Product to investigate |
|---|---|
| Ticket Tracker | GitHub Issues |
| Git Host | GitHub |
| Runner | E2B or Daytona |
| Orchestrator | Temporal or Inngest |
| Observability | Langfuse |

These are candidates, not final recommendations. You should compare their current pricing, execution limits, security capabilities and integration requirements before committing.

### One important architectural concept

Don't confuse these three components:

- **Orchestrator:** Controls the workflow.
- **Runner:** Executes the agent.
- **Observability:** Records and analyzes what happened.

They are three different responsibilities, even if a single platform provides multiple capabilities.

---

**What you should take away from this lesson:**

You have already learned how to build an AI Software Factory. Now you're learning how to select the infrastructure required to operate that factory reliably, securely and economically at scale.

The next lesson will use these infrastructure decisions to draw the architecture of your new Software Factory.
