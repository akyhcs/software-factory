# Sandboxing the Software Factory – Explained Simply

This lesson explains **how to run multiple AI coding agents safely and efficiently without overloading your local machine.**

The central idea is:

> Run interactive agents locally, but run autonomous agents in isolated remote environments called sandboxes.

Let's break it down from a software engineering and system design perspective.

## 1. First, understand the problem

Imagine you're building an AI Software Factory.

You have five stages:

1. Explore – Understand the codebase and investigate a feature.
2. Approve – Review and approve the proposed implementation plan.
3. Review – Review the implementation requirements.
4. Implement – Write the code.
5. Merge – Integrate the completed changes.

Some stages require human involvement (HITL), while others can run autonomously (AFK).

Now imagine you have 50 tickets.

You want to launch 50 AI coding agents simultaneously.

Each agent needs:
- CPU and memory.
- Access to the source code.
- A Git working environment.
- Dependencies and build tools.
- Its own workspace.

**Problem:** Your laptop cannot efficiently handle 50 coding agents simultaneously.

There is also a security concern: an autonomous agent might execute destructive commands.

For example:

```bash
rm -rf node_modules
rm -rf .
```

Or it might accidentally modify files belonging to another agent.

We need isolation.

That's where sandboxing comes in.

---

## 2. Local vs Remote Agents

There are two ways to execute AI coding agents.

### A. Local execution

The agent runs directly on your laptop.

Architecture:

```text
             Your Laptop
                  |
        ---------------------
        |         |         |
      Agent 1   Agent 2   Agent 3
        |         |         |
      Repo 1    Repo 2    Repo 3
        |         |         |
      Worktree  Worktree  Worktree
```

Each agent can have its own Git worktree.

A Git worktree allows you to check out multiple branches of the same repository into separate directories.

For example:

```bash
git worktree add ../feature-1 feature-1
git worktree add ../feature-2 feature-2
git worktree add ../feature-3 feature-3
```

Now three agents can work on three different branches without directly modifying the same working directory.

**Advantages:**
- Easy interaction with agents.
- You can interrupt agents immediately.
- You can provide additional instructions.
- Useful for prototyping and debugging.

**Disadvantages:**
- All agents consume your laptop's resources.
- Managing multiple worktrees becomes complicated.
- One agent can potentially affect other local resources.
- Scaling to 50 or 100 agents becomes difficult.

### B. Remote execution

Instead of running agents on your laptop, run them on remote servers.

Architecture:

```text
                 Your Laptop
                      |
                 GitHub Repo
                      |
              Agent Orchestrator
                      |
       --------------------------------
       |              |               |
   Remote VM 1    Remote VM 2     Remote VM 3
       |              |               |
    Agent 1         Agent 2         Agent 3
       |              |               |
    Sandbox         Sandbox         Sandbox
       |              |               |
    Branch 1        Branch 2        Branch 3
```

Each agent gets its own isolated environment.

For example:

- Agent 1 runs on Server 1.
- Agent 2 runs on Server 2.
- Agent 3 runs on Server 3.

If Agent 2 crashes or executes a destructive command, the other agents are generally unaffected.

**Advantages:**
- Easier horizontal scaling.
- Independent execution environments.
- Better isolation.
- No dependency on your laptop's CPU and RAM.
- Suitable for autonomous agents.

---

## 3. What exactly is a Sandbox?

A sandbox is an isolated execution environment in which an application or AI agent can operate with restricted access to external resources.

Think of it as a separate computer allocated to an AI agent.

For example:

```text
Sandbox 1
    |
    |-- Operating System
    |-- Node.js
    |-- Git
    |-- Repository
    |-- Dependencies
    |-- AI Coding Agent
    |
    |-- Executes Ticket 1
```

Another agent gets another sandbox.

```text
Sandbox 2
    |
    |-- Operating System
    |-- Node.js
    |-- Git
    |-- Repository
    |-- Dependencies
    |-- AI Coding Agent
    |
    |-- Executes Ticket 2
```

The important concept is **isolation**.

One agent should not be able to interfere with another agent's files, processes or environment.

However, remember that a sandbox is not automatically a perfect security boundary. Its effectiveness depends on configuration.

For example:
- Filesystem restrictions.
- Network restrictions.
- CPU and memory limits.
- Permission restrictions.
- Secret management.
- Container or VM isolation.

---

## 4. Why Remote Infrastructure Scales Better

Let's compare two scenarios.

**Scenario A: 50 agents running locally**

Suppose each agent needs approximately:

- 1 CPU core.
- 2 GB RAM.

For 50 agents:

| Resource | Requirement |
|---|---:|
| CPU cores | 50 |
| RAM | 100 GB |
| Worktrees | 50 |

Your laptop probably cannot handle this workload.

**Scenario B: 50 agents running remotely**

You provision 50 separate execution environments.

```text
             Orchestrator
                  |
        ----------------------
        |                    |
    Agent Pool 1         Agent Pool 2
        |                    |
     25 Agents            25 Agents
        |                    |
    25 Sandboxes         25 Sandboxes
```

You can scale horizontally by provisioning more environments.

When an agent completes its task:

1. Save its changes.
2. Push its branch.
3. Create a pull request.
4. Collect execution results.
5. Destroy the sandbox.

This is essentially an ephemeral compute architecture.

**Ephemeral means resources are created when required and destroyed when no longer needed.**

This is a very important concept in distributed systems.

---

## 5. Which Remote Infrastructure Can We Use?

The lesson mentions two categories.

### Option 1: Build your own infrastructure

You can use:

- Amazon Web Services EC2 instances.
- Kubernetes clusters.

For example:

```text
             Agent Orchestrator
                     |
                Kubernetes
                     |
          -----------------------
          |          |          |
        Pod 1      Pod 2      Pod 3
          |          |          |
        Agent 1    Agent 2    Agent 3
```

Each Kubernetes Pod can execute an agent.

You can configure:
- CPU limits.
- Memory limits.
- Network policies.
- Storage.
- Lifecycle management.

This gives you considerable control, but requires infrastructure management.

### Option 2: Managed sandbox providers

The lesson mentions:

| Provider | Purpose |
|---|---|
| Daytona | Managed development environments |
| E2B | Cloud sandboxes for AI agents |
| Vercel | Cloud infrastructure and deployment services |

These providers simplify provisioning and managing execution environments.

Instead of managing all the infrastructure yourself, you use their APIs.

---

## 6. Why GitHub Actions?

This is an important part of the lesson.

The instructor chooses GitHub Actions to demonstrate the Software Factory.

Why?

Because GitHub Actions provides:
- Automated workflow execution.
- Remote runners.
- Repository access.
- Workflow triggers.
- Build and test execution.
- Integration with pull requests.

Consider this architecture:

```text
                 GitHub Repository
                         |
                   New Ticket
                         |
                  GitHub Actions
                         |
                  Start Workflow
                         |
                  Start AI Agent
                         |
                  Remote Runner
                         |
                  Execute Prompt
                         |
                  Modify Code
                         |
                   Run Tests
                         |
                  Push Changes
                         |
                  Create PR
```

The interesting part is that GitHub Actions can automatically trigger agents when certain events occur.

For example:

```yaml
name: AI Software Factory

on:
  workflow_dispatch:

jobs:
  implement:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Run AI Agent
        run: |
          npm install
          npm run agent
```

This is a simplified illustration, not the complete Sandcastle implementation.

The actual workflow would also need agent credentials, permissions, prompt handling and output management.

**Important:** GitHub Actions runners are remote execution environments, but they aren't necessarily dedicated to one agent forever. A fresh runner can be provisioned for each workflow execution.

Also, private repositories consume your GitHub Actions minutes according to your plan and available allowances.

---

## 7. What is Sandcastle?

This is probably the most interesting technical component.

The instructor introduces a library called Sandcastle.

Sandcastle allows you to execute different AI coding agents programmatically using TypeScript.

For example, you might want to execute:

- Claude Code.
- OpenCode.
- Codex.

Instead of writing separate execution logic for every coding agent, Sandcastle provides an abstraction.

Look at this code:

```typescript
import { run, claudeCode } from "@ai-hero/sandcastle";
import { docker } from "@ai-hero/sandcastle/sandboxes/docker";

await run({
  agent: claudeCode("claude-opus-4-8"),
  sandbox: docker(),
  promptFile: ".sandcastle/prompt.md",
});
```

Let's understand every component.

### A. run()

```typescript
await run({...});
```

This is the main execution function.

It coordinates the execution of the AI agent inside the selected sandbox.

Think of it as an orchestrator.

### B. claudeCode()

```typescript
agent: claudeCode("claude-opus-4-8")
```

This specifies which AI coding agent to execute.

Here, the selected agent is Claude Code.

You could potentially use another supported coding agent.

### C. sandbox()

```typescript
sandbox: docker()
```

This specifies the execution environment.

Here, Docker is used as the sandbox provider.

Conceptually:

```text
       Sandcastle
           |
           |
       run()
           |
     -------------
     |           |
   Agent       Sandbox
     |           |
 Claude Code   Docker
     |           |
     ------- -------
           |
      Execute Code
```

### D. promptFile

```typescript
promptFile: ".sandcastle/prompt.md"
```

This tells the agent what to do.

For example, your prompt file might contain:

```markdown
# Task

Implement user authentication.

# Requirements

1. Add login API.
2. Implement JWT authentication.
3. Add validation.
4. Write unit tests.
5. Ensure existing tests pass.

# Instructions

Follow the existing project architecture.
Do not modify unrelated files.
```

Sandcastle passes the contents of this file to the coding agent.

This is useful because your prompts can be maintained as files in GitHub.

You can version-control them, review changes and reuse them across workflows.

---

## 8. How Everything Connects: End-to-End Architecture

Let's combine the concepts.

Imagine you have 100 software tickets.

Your Software Factory could look like this:

```text
                  HUMAN
                    |
                    |
              Create Specification
                    |
                    |
              Generate Tickets
                    |
                    |
              GitHub Repository
                    |
                    |
              GitHub Actions
                    |
              Agent Orchestrator
                    |
       -----------------------------
       |             |             |
    Workflow 1   Workflow 2    Workflow 3
       |             |             |
    Sandbox 1    Sandbox 2     Sandbox 3
       |             |             |
    Agent 1       Agent 2       Agent 3
       |             |             |
    Ticket 1      Ticket 2      Ticket 3
       |             |             |
    Implement     Implement     Implement
       |             |             |
    Run Tests     Run Tests     Run Tests
       |             |             |
    Pull Request Pull Request  Pull Request
       |             |             |
       -----------------------------
                    |
               Human Review
                    |
                 Approval
                    |
                  Merge
```

Notice something important:

The human doesn't need to sit and monitor every agent.

The agents can work autonomously, while humans focus on reviewing and approving the important decisions.

That's the objective of the Software Factory.

---

## 9. When Should You Use Local vs Remote?

This is the key takeaway.

| Scenario | Recommended execution |
|---|---|
| Prototyping a feature | Local |
| Debugging with an agent | Local |
| Interactive coding | Local |
| Answering agent questions continuously | Local |
| Implementing 50 independent tickets | Remote |
| Running autonomous agents overnight | Remote |
| Running multiple agents in parallel | Remote |
| CI/CD automation | Remote |
| Large-scale software factory | Remote |

You don't need to choose one exclusively.

A practical architecture combines both.

- Local agents for interactive development.
- Remote agents for autonomous execution.
- GitHub for source control and coordination.
- Sandboxes for isolation.
- An orchestrator for managing agent execution.

---

## 10. Important System Design Concepts to Remember

This lesson introduces several concepts that are useful beyond AI coding.

| Concept | Meaning |
|---|---|
| Horizontal scaling | Adding more machines to handle additional workloads |
| Sandboxing | Isolating application execution |
| Ephemeral infrastructure | Creating and destroying resources dynamically |
| Orchestration | Coordinating multiple agents and workflows |
| Parallel execution | Running multiple tasks simultaneously |
| Resource isolation | Preventing one workload from consuming another's resources |
| Git worktrees | Maintaining multiple working directories for different branches |
| Remote execution | Running workloads outside your local machine |
| HITL | Human intervention during execution |
| AFK | Autonomous execution without continuous human supervision |

### My biggest takeaway from this lesson

The instructor is moving away from the traditional development model:

```text
Developer → AI Agent → Developer → AI Agent
```

Towards:

```text
             Software Factory
                    |
          ---------------------
          |         |         |
        Agent 1   Agent 2   Agent 3
          |         |         |
        Remote    Remote    Remote
        Sandbox  Sandbox   Sandbox
          |         |         |
        Ticket 1  Ticket 2  Ticket 3
          |         |         |
          ---------------------
                    |
               Pull Requests
                    |
                Human Review
```

**The real innovation isn't just having multiple AI agents. It's building infrastructure that allows hundreds of agents to work independently, safely, and concurrently.**

That's what turns AI-assisted coding into an autonomous Software Factory.

---

### What I recommend understanding next

One important distinction to understand before moving forward is the difference between:

1. **Docker containers** – Lightweight isolated execution environments.
2. **Virtual machines (VMs)** – Separate virtualized operating systems.
3. **Kubernetes Pods** – Managed units for deploying and running containers.
4. **Git worktrees** – Isolated Git working directories, not security sandboxes.

These four concepts are related to the architecture discussed here, but solve different problems. Understanding their differences will help you design a production-grade multi-agent execution platform.
