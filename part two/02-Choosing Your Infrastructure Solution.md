This section, **“Choosing Your Infrastructure,”** is about making the final architectural decisions for the Autonomous Software Factory.

In the previous lessons, we built the factory using GitHub Actions. Now the instructor wants to move away from GitHub Actions and select dedicated services for each responsibility.

The important thing is that he doesn't immediately start coding. He uses an AI agent to research alternatives, ask architectural questions, compare trade-offs, and eventually produce a technical specification.

Let's understand the architecture step by step.

# 1. What are we trying to build?

The goal is to build an autonomous software development system.

The workflow should look like this:

1. A developer creates an issue in Linear.
2. The factory receives the issue.
3. An AI agent starts working on the issue.
4. The agent gets its own development environment.
5. It explores the codebase and implements the changes.
6. It runs tests and validations.
7. It commits the changes to GitHub.
8. A reviewer agent reviews the implementation.
9. A Pull Request is created.
10. The entire process is monitored and logged.

The instructor already has a working implementation using GitHub Actions.

But now he wants to replace that infrastructure with dedicated services.

# 2. Understanding the five infrastructure components

This is the most important part of the lesson.

The instructor identifies five major components.

| Component | Responsibility |
|---|---|
| Ticket Tracker | Where development tasks originate |
| Git Host | Where source code is stored |
| Orchestrator | Controls and coordinates the workflow |
| Runner | Provides the environment where AI agents execute |
| Observability | Tracks executions, logs, errors and performance |

Let's understand each one.

## 2.1 Ticket Tracker – Linear

**Selected technology: Linear**

Linear is where developers create and manage issues.

For example:

```text
Issue: Implement user authentication

Status: Todo
Assigned to: Software Factory Agent
```

The factory integrates with Linear.

When an issue is assigned to the agent, Linear triggers the factory.

One interesting feature is that Linear supports agent applications.

This means the software factory can appear as an actual agent inside Linear rather than relying on manually adding GitHub labels.

**Responsibility:** Receive development tasks and communicate their status.

## 2.2 Git Host – GitHub

**Selected technology: GitHub**

GitHub continues to store the source code.

The AI agent needs to:

- Clone the repository.
- Explore the codebase.
- Modify files.
- Create commits.
- Push changes.
- Create Pull Requests.

The instructor doesn't want to replace GitHub because he already likes using it.

Therefore, GitHub remains unchanged.

**Responsibility:** Source code management, commits, branches and Pull Requests.

# 3. Orchestrator – Inngest

This is one of the most important architectural decisions.

**Selected technology: Inngest + Custom Worker on Fly.io**

First, understand what an orchestrator does.

Imagine the entire software factory is a company.

The orchestrator is the manager.

It doesn't personally implement the code. Instead, it coordinates all the activities.

For example:

```text
Linear Issue Created
        |
        v
Orchestrator receives event
        |
        v
Start implementation agent
        |
        v
Wait for implementation
        |
        v
Start review agent
        |
        v
Wait for review
        |
        v
Create Pull Request
```

### Why do we need an orchestrator?

The instructor identifies five important responsibilities.

**1. Capture every trigger**

When Linear sends a webhook, the orchestrator must receive it.

For example:
- New issue created.
- Issue assigned to an agent.
- Developer adds a comment.

**2. Handle duplicate triggers**

Webhooks can be delivered multiple times.

Suppose Linear sends the same event twice.

Without deduplication, the factory might start two implementation agents for the same issue.

The orchestrator must prevent this.

**3. Handle hung runs**

Imagine an agent starts working but never responds.

The orchestrator must:
- Detect the timeout.
- Terminate the execution.
- Decide whether to retry.
- Update the execution status.

**4. Handle concurrency**

Suppose 100 issues are assigned to the factory simultaneously.

The orchestrator must control how many agents can execute simultaneously.

It must also prevent infinite execution loops.

**5. Show execution state**

We should know:

```text
Issue: AUTH-123

Status: Implementation Running

Agent: Implementer
Started: 10:30 AM
Duration: 15 minutes
```

### Why Inngest instead of building our own orchestrator?

The instructor considers three options:

| Option | Architecture |
|---|---|
| A | Durable workflow platform |
| B | Build our own server |
| C | Use a sandbox vendor that provides orchestration and execution together |

He chooses A.

Why?

Building your own orchestration server means managing:
- Server uptime.
- Database persistence.
- Retries.
- Timeouts.
- Concurrency.
- Execution tracking.
- Deployments without interrupting ongoing executions.

Inngest already provides infrastructure for durable workflows.

A durable workflow means that workflow execution can survive failures and resume from persisted execution state rather than losing all progress.

### Important: Inngest does not execute your code!

This is a particularly important distinction.

Inngest is the orchestrator's brain and memory.

It coordinates execution, but your actual application code runs somewhere else.

Therefore, the instructor chooses:

**Inngest + Fly.io Connect Worker**

The Fly.io worker hosts the functions that communicate with Inngest.

It also stores the necessary credentials:
- GitHub token.
- Linear API key.
- Webhook secrets.

Think of it like this:

```text
             Inngest
          (Orchestrator)
                |
                v
       Fly.io Connect Worker
          (Function Host)
                |
                v
       Executes orchestration
             functions
```

The worker and orchestrator are separate responsibilities, even though they work together.

# 4. Runner – Daytona

**Selected technology: Daytona**

Now comes another important distinction.

If Inngest coordinates the workflow, where does the AI agent actually execute?

That's the runner's responsibility.

The runner provides the isolated development environment.

For example:

```text
Daytona Sandbox
       |
       v
Clone GitHub Repository
       |
       v
Install Dependencies
       |
       v
Start Coding Agent
       |
       v
Modify Source Code
       |
       v
Run Tests
       |
       v
Commit Changes
       |
       v
Push to GitHub
```

The instructor evaluates:

- Vercel Sandbox
- Daytona
- Fly Machines

He eventually selects Daytona because he has some remaining credits.

### An important architectural decision

The instructor considers three ways to execute the agent.

| Option | Explanation |
|---|---|
| A | Execute Sandcastle on the worker |
| B | Execute the complete script on a separate temporary runner |
| C | Use a managed agent platform |

He chooses B.

Why?

Imagine an agent takes 60 minutes to implement a feature.

If the agent runs directly inside the worker, and the worker gets deployed during execution, the execution could fail.

This creates problems.

Instead, the instructor wants the runner to be independent of the orchestrator's deployment lifecycle.

Therefore:

- Inngest coordinates the workflow.
- The worker communicates with Inngest.
- Daytona executes the actual agent.

Even if the orchestration worker is redeployed, an already-running Daytona execution doesn't necessarily need to stop.

**This separation is a major architectural benefit.**

# 5. Observability – Langfuse

**Selected technology: Langfuse Cloud**

Now imagine the factory processes 100 issues.

Some agents succeed.

Some fail.

Some produce incorrect implementations.

Some take 40 minutes.

How do we understand what happened?

That's where observability comes in.

The instructor selects Langfuse.

It helps collect and analyze information about AI executions.

For example:

```text
Issue: AUTH-123

Agent: Implementer

Execution:
  Started: 10:30
  Ended: 10:45

Model: Claude

Input Tokens: 20,000
Output Tokens: 5,000

Result: Success

Logs:
  Repository explored
  Authentication service modified
  Tests executed
  Commit created
```

### Why is observability important?

The instructor mentions something particularly interesting.

He wants to conduct retrospectives on agent sessions.

For example:

- Why did the agent fail?
- Which instructions were misunderstood?
- How many attempts were required?
- Which tools caused errors?
- Which model performed better?
- How can we improve the agent's instructions?

Daytona sandboxes are ephemeral.

That means they are temporary environments that can be deleted after execution.

If we delete a sandbox without preserving its logs, we lose valuable information.

Langfuse helps preserve the execution traces.

This makes it possible to analyze agent behaviour and continuously improve the software factory.

# 6. Final architecture

Now let's combine everything.



The final architecture selected by the instructor is:

```text
                  DEVELOPER
                      |
                      v
                 LINEAR
              (Ticket Tracker)
                      |
                      |
                 Webhook/Event
                      |
                      v
              +---------------+
              |    INNGEST    |
              |  Orchestrator |
              +---------------+
                      |
                      v
              +---------------+
              | FLY.IO WORKER |
              | Connect Worker|
              +---------------+
                      |
                      v
              +---------------+
              |    DAYTONA    |
              | Runner/Sandbox|
              +---------------+
                      |
                      v
                CLAUDE AGENT
                      |
             +--------+--------+
             |                 |
             v                 v
         GitHub             Testing
       Commit/PR            Results
             |
             v
       Pull Request
             |
             v
       Review Workflow


       OBSERVABILITY
             |
             v
          LANGFUSE
             |
             v
      Agent Execution Traces
       Logs and Metrics
```

The diagram is conceptual: Langfuse receives execution telemetry from the agent workflow; it is not necessarily a sequential processing step.

# 7. Other important implementation decisions

Towards the end, the instructor discusses several additional decisions.

| Decision | Outcome |
|---|---|
| Where does the factory appear? | As a Linear agent app |
| Where are credentials stored? | In the worker/appropriate secret storage |
| Should the worker be stateless? | Discussed during implementation decisions |
| Where does factory code live? | Separate private repository |
| How should multiple repositories be handled? | One sandbox can pull multiple repositories |
| How should the factory be tested? | Testing strategy to be defined |
| How should migration happen? | Cut over incrementally |

One particularly interesting point:

The instructor believes each company should have its own software factory.

That factory should be capable of pulling multiple repositories into one sandbox.

Why?

Because companies don't necessarily maintain all their applications inside one monorepo.

An agent might need to modify multiple repositories to complete a single task.

# 8. Final technology selection

This is the final outcome of the entire lesson.

| Layer | Selected Technology | Purpose |
|---|---|---|
| Ticket Tracker | Linear | Task management |
| Git Host | GitHub | Source code management |
| Orchestrator | Inngest | Workflow coordination |
| Function Host | Fly.io | Runs orchestration functions |
| Runner | Daytona | Isolated agent execution |
| Observability | Langfuse Cloud | Execution traces and monitoring |
| AI Model | Claude | Coding and reasoning |

Source: Final architecture and service selection in the lesson. Pasted text(20261202-163750).txt

# 9. What happens at the end? `/to-spec`

After deciding all the infrastructure components, the instructor executes:

```text
/to-spec
```

This is important.

Until this point, the agent has been helping with architectural exploration and decision-making.

Now the decisions need to become an implementable specification.

The `/to-spec` command converts the architectural decisions into a detailed specification and creates an issue.

The resulting issue is:

**Move the Software Factory off GitHub Actions onto Linear, Inngest, Daytona and Langfuse.**

The implementation will happen in a new private repository.

---

# 10. The biggest architectural lessons

I want you to understand these five concepts rather than just memorise the technologies.

| Concept | What you should understand |
|---|---|
| Orchestrator | Controls the complete workflow |
| Worker | Hosts functions that communicate with the orchestrator |
| Runner | Provides the actual environment where agents execute |
| Ephemeral Sandbox | Temporary isolated environment for each execution |
| Observability | Captures execution details so we can debug and improve agents |

**The most important distinction:**

- Inngest decides *what should happen and when*.
- Fly.io hosts the functions that execute orchestration logic.
- Daytona provides *where the agent works*.
- Claude provides *the intelligence*.
- Langfuse records *what happened*.

That's the fundamental architecture behind this lesson.

**My recommendation:** Before moving forward, make sure you can explain why the instructor separated the orchestrator, worker and runner instead of putting everything into one server. That is the most important system-design decision in this entire section.
