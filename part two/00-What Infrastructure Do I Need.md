This lesson is about **What Infrastructure Do I Need?** for building your own Autonomous Software Factory.

The main idea is that GitHub Actions was convenient for learning how a software factory works, but in a real company, you should be able to replace GitHub's infrastructure with your own tools.

The lesson breaks the entire factory into **5 infrastructure components**.

## 1. The five components of a Software Factory



| Component | Responsibility | Example tools |
|---|---|---|
| 1. Ticket Tracker | Tracks tasks and enables human-agent communication | Jira, Linear, GitHub Issues |
| 2. Git Host | Stores code, branches, PRs and reviews | GitHub, GitLab, Bitbucket |
| 3. Runner | Provides an isolated environment where agents execute | GitHub Actions, Daytona, E2B |
| 4. Orchestrator | Triggers and manages runners, handles errors | GitHub Actions, Custom Server, Symphony |
| 5. Observability | Tracks execution, cost, success rates and failures | Langfuse, LangSmith |

Let's understand each one.

## 2. Ticket Tracker – Where work begins

Think of this as the communication interface between humans and AI agents.

For example:

You create a Jira ticket:

```text
Title: Fix payment calculation bug

Description:
Payment calculation is incorrect when discounts
and taxes are applied together.

Acceptance Criteria:
1. Fix the calculation.
2. Add unit tests.
3. Ensure existing tests pass.
```

The agent reads this ticket and understands what needs to be done.

The ticket tracker should support:
- List of tickets.
- Assignment of tickets.
- Labels and categorization.
- Agent access.
- Human-agent communication.

**Important:** You don't need to migrate your existing Jira to another platform just because you're building a software factory.

## 3. Git Host – Where code lives

The Git host manages:
- Source code.
- Branches.
- Pull requests.
- Code reviews.
- Merging.

Example:

The agent receives a ticket and creates:

```text
main
  |
  |--- feature/payment-calculation
              |
              |--- Code changes
              |--- Unit tests
              |--- Pull Request
```

The agent submits a PR, and a human can review it before merging.

Possible platforms:
- GitHub
- GitLab
- Bitbucket
- Forgejo
- Gitea

**Important:** Ticket Tracker and Git Host are separate logical responsibilities, even though GitHub provides both.

## 4. Runner – Where the agent executes

This is one of the most important concepts.

A runner is the actual execution environment where your coding agent works.

Remember:

An agent consists of:

```text
Agent = Model + Harness + Environment
```

The runner provides the environment.

For example:

1. Agent receives a task.
2. Runner creates an isolated environment.
3. Agent reads the repository.
4. Agent modifies files.
5. Agent executes tests.
6. Agent creates a branch and PR.
7. Runner is destroyed.

Possible runner infrastructure:

- GitHub Actions
- Daytona
- E2B
- Your own VPS with Docker containers.

### Why should runners be disposable?

Imagine 100 tickets arrive.

You don't want all 100 agents modifying the same machine.

Instead:

```text
             Orchestrator
                  |
       -----------------------
       |          |          |
    Runner 1   Runner 2   Runner 3
       |          |          |
    Agent 1    Agent 2    Agent 3
       |          |          |
    Ticket 1   Ticket 2   Ticket 3
```

Each runner works independently.

Once execution finishes, the runner can be destroyed.

But where does its work go?

- Code changes → Git host.
- Progress updates and findings → Ticket tracker.

**Critical principle: Runner state should be disposable.**

Don't depend on a runner's local disk for long-term state.

## 5. Orchestrator – The brain coordinating the factory

This is another extremely important component.

Suppose 100 tickets arrive.

Who decides:
- Which agent should execute?
- When should a runner start?
- How many runners should execute simultaneously?
- What happens if a runner fails?
- Should a failed task be retried?
- When should the next workflow begin?

The orchestrator handles these responsibilities.

Example:

```text
        Jira Ticket Created
                |
                v
           Orchestrator
                |
         Read Ticket Details
                |
         Determine Workflow
                |
         Spawn Runner
                |
          Agent Executes
                |
         Execution Complete?
             /       \
           Yes        No
            |          |
            v          v
        Create PR    Handle Error
            |
            v
       Update Jira
```

### Orchestrator alternatives

1. GitHub Actions.
2. GitLab CI/CD.
3. Your own custom server.
4. Symphony.
5. Hosted agent platforms such as Claude Code on the web.

The orchestrator should support:

- Triggering runners.
- Listening to external events.
- Running scheduled loops.
- Handling execution failures.

**My interpretation:** The orchestrator manages the lifecycle of agent execution, whereas the runner actually executes the agent.

These are two different responsibilities.

## 6. Observability – Monitoring the entire factory

Imagine your factory processes 1,000 tickets per month.

You need to understand:

| Metric | Why it matters |
|---|---|
| Total runs | How much work is being executed? |
| Success rate | How many tasks complete successfully? |
| Failure rate | How many executions fail? |
| Cost per run | How much does each task cost? |
| Model usage | Which models consume the most tokens? |
| PR acceptance rate | How many agent-generated PRs get merged? |

GitHub Actions provides individual execution logs, but it doesn't provide comprehensive factory-wide metrics.

That's where observability platforms come in.

Examples:
- Langfuse
- LangSmith
- Model provider observability tools.

For example:

```text
         Software Factory
                |
        -----------------
        |       |       |
      Agent 1 Agent 2 Agent 3
        |       |       |
        -----------------
                |
                v
          Observability
                |
        -------------------
        |        |        |
       Cost    Success   Failures
       Usage   Rate      Analysis
```

One important distinction:

**Observability is for measuring the factory, not storing the actual work produced by agents.**

---

# 7. Which infrastructure should you decide first?

This is one of the most important takeaways from the lesson.

The instructor divides infrastructure into two priority levels.

| Component | Priority | Reason |
|---|---|---|
| Ticket Tracker | Existing infrastructure | Migrating is unnecessary |
| Git Host | Existing infrastructure | Moving repositories is a massive effort |
| Runner | P1 | You need an execution environment |
| Orchestrator | P1 | You need something coordinating executions |
| Observability | P2 | Can be introduced once the factory proves useful |

The recommendation is:

**First decide your Runner and Orchestrator.**

Don't spend too much time selecting a new ticket tracker or Git host.

Observability can come later.

# 8. Instructor's actual infrastructure

The instructor also shares his personal setup.

| Component | Technology |
|---|---|
| Ticket Tracker | Linear |
| Git Host | GitHub |
| Runner | Daytona |
| Orchestrator | Custom Server |
| Observability | Langfuse |

His workflow:

```text
       Linear
          |
          v
   Custom Orchestrator
          |
          v
       Daytona
          |
          v
      Coding Agent
          |
          v
     Create GitHub PR
          |
          v
       Langfuse
```

The custom orchestrator schedules work in Daytona.

The instructor mentions that maintaining a custom orchestrator requires additional effort because reliability improvements and bug fixes are ongoing.

He also uses Sandcastle underneath it.

---

# 9. Connecting this lesson with everything we've learned so far

Let's connect this to the previous Software Factory lessons.

| Previous lesson | What we learned |
|---|---|
| Autonomous Software Factory | Overall factory architecture |
| Sandboxing the Factory | Isolating agent execution |
| Secrets and Permissions | Securing credentials and access |
| Automated Checks | Deterministic validation |
| Speeding Up Checks | Optimizing execution time |
| Implementer Workflow | Agent implements the ticket |
| Splitting Build From Review | Separate implementation and review |
| Retro Run | Improve reviewer and checks |
| Explore Before You Commit | Investigate before implementation |
| Chaining the Whole Factory | Automate handoffs between workflows |
| What Infrastructure Do I Need? | Choose infrastructure for running the factory |

The progression is important.

Previously, we learned how to build the factory using GitHub Actions.

Now we're learning how to make the architecture independent of GitHub Actions.

# 10. My understanding: How would we build this in a real company?

Suppose we want to build an autonomous software factory inside an enterprise.

One possible architecture:

```text
                  JIRA
                   |
                   v
             ORCHESTRATOR
             (Custom Server)
                   |
          ---------------------
          |         |         |
          v         v         v
       Runner 1  Runner 2  Runner 3
          |         |         |
        Agent     Agent     Agent
          |         |         |
          ---------------------
                   |
                   v
                 GIT
              (GitHub)
                   |
                   v
              Pull Request
                   |
                   v
              Code Review
                   |
                   v
               Human
                   |
                   v
               Merge

         OBSERVABILITY
          (Langfuse)
```

For an enterprise, we would additionally need to consider:
- Authentication and authorization.
- Secret management.
- Network isolation.
- Runner resource limits.
- Retry mechanisms.
- Concurrency control.
- Audit logs.
- Cost management.

These are additional enterprise design considerations, not all requirements explicitly covered in this lesson.

---

## 11. Test your understanding

**Question 1:** Jira creates 50 tickets. Something needs to decide which tickets should trigger agents and when to spawn runners. Which component handles this?

A. Runner  
B. Orchestrator  
C. Git Host  
D. Observability

**Question 2:** An agent finishes implementing a feature. Its runner is destroyed. Where should its code changes and progress information be stored?

A. Runner's local disk  
B. Observability platform  
C. Git Host and Ticket Tracker  
D. Orchestrator's memory

**Question 3:** You want to measure cost per execution, success rates and failure rates. Which component do you need?

A. Runner  
B. Ticket Tracker  
C. Git Host  
D. Observability Platform

**Correct answers:** 1-B, 2-C, 3-D.

**The biggest takeaway:** A Software Factory is not a single AI agent or a GitHub Actions workflow. It is a combination of five infrastructure components working together to receive work, execute it, coordinate it, deliver results and measure performance. Pasted text(20261202-161327).txt
