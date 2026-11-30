This lesson covers the next stage of the Wayfinder workflow:

# Spec → Implement Solution

The central idea is:

**Convert a high-fidelity specification into smaller implementation tickets, execute those tickets using parallel subagents, merge the results, review the code, and complete the remaining external integrations.**

This is where Wayfinder moves from planning and decision-making into actual software development.

Let's break down the entire workflow and the new concepts.

# 1. Understanding the complete workflow

The lesson demonstrates this sequence:

```text
          WAYFINDER MAP
          (Decision tickets)
                 |
                 |
                 v
              /to-spec
                 |
                 v
          SPECIFICATION
       (Complete requirements)
                 |
                 |
                 v
             /to-tickets
                 |
                 v
       IMPLEMENTATION TICKETS
        (8 smaller tickets)
                 |
                 |
                 v
          /implement-spec
                 |
                 v
         ORCHESTRATOR AGENT
                 |
        +--------+---------+
        |        |         |
        v        v         v
     Agent 1  Agent 2   Agent 3
        |        |         |
        v        v         v
     Branch 1 Branch 2  Branch 3
        |        |         |
        +--------+---------+
                 |
                 v
           MERGER AGENT
                 |
                 v
         INTEGRATION BRANCH
                 |
                 v
            CODE REVIEW
                 |
                 v
          FIX REVIEW ISSUES
                 |
                 v
          EXTERNAL INTEGRATION
                 |
                 v
             QA TESTING
                 |
                 v
          COMPLETED FEATURE
```

There are three particularly important slash commands here:

| Slash command | Responsibility |
|---|---|
| `/to-spec` | Converts the Wayfinder map into a specification. |
| `/to-tickets` | Breaks the specification into implementation tickets. |
| `/implement-spec` | Orchestrates implementation of those tickets using agents. |

Let's understand each.

# 2. `/to-spec` — Converting the map into a specification

The developer starts with the Wayfinder map.

The map contains multiple decision tickets describing what the application should do.

For example:

```text
WAYFINDER MAP

Ticket 1: Notification requirements
Ticket 2: Notification preferences
Ticket 3: Notification categories
Ticket 4: Notification services
Ticket 5: Notification UI
Ticket 6: User synchronization
```

Instead of asking an agent to read every ticket and implement everything directly, we first run:

```bash
/to-spec https://github.com/<your-org>/<your-repo>/issues/<map-number>
```

### What does `/to-spec` actually do?

1. Reads all the decision tickets.
2. Collects the requirements.
3. Consolidates the decisions.
4. Identifies implementation boundaries.
5. Proposes seams that can be tested.
6. Produces a comprehensive specification.

The resulting specification in this lesson is called:

**In-app Notifications for Cadence.**

It contains:
- Problem statement.
- 61 user stories.
- Implementation decisions.
- Notification catalog.
- Services that trigger notifications.
- Notification preferences.
- User synchronization.
- Client feed interface.
- Notification feed UI.
- Prototype references.

### New concept: Seams

This is an important software engineering concept.

A seam is a boundary where we can separate components and test them independently.

For example:

```text
              NOTIFICATION SYSTEM
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Backend       Client       External
       Services      Feed         Provider
          |            |            |
          v            v            v
       Trigger      Display       Knock
       Events       Notifications
```

Instead of testing the entire notification system as one large unit, we can test these boundaries independently.

The agent proposes these seams before creating the specification.

**Why is this useful?**

It helps establish the architecture and testing boundaries before implementation begins.

# 3. Why do we need a specification?

An interesting question from the lesson:

Why not directly pass the Wayfinder map to the implementation agent?

The answer is that the map contains many individual decisions distributed across multiple tickets.

The specification consolidates those decisions into one document.

Think about it this way:

| Wayfinder map | Specification |
|---|---|
| Multiple decision tickets | One consolidated document |
| Decisions distributed across issues | Decisions organized together |
| Planning-oriented | Implementation-oriented |
| Requires navigating multiple tickets | Easier for agents to consume |

The instructor describes this as spoon-feeding the agent.

The objective is to reduce the amount of interpretation required during implementation.

One important distinction:

**The specification does not replace the map. It is derived from the map.**

The map remains the source of the original decisions.

# 4. `/to-tickets` — Breaking the specification into implementation tasks

Once the specification is ready, the next command is:

```bash
/to-tickets
```

This command converts the specification into smaller implementation tickets.

In the lesson, the agent initially proposes 12 tickets.

The developer reduces them to eight.

Here are the eight tickets:

| # | Implementation ticket | Dependency |
|---|---|---|
| 1 | Prefactor: Comments, Enrollment and Seat claim services | None |
| 2 | Tracer bullet: Discussion Reply to the question author, end to end | 1 |
| 3 | Notification Feed: Full behaviour | 2 |
| 4 | Discussion Questions to the Instructor, and deleted comments disappear | 2 |
| 5 | Refund Request Notifications | 2 |
| 6 | Seat claim to the Team Admin | 2 |
| 7 | User sync and Notifications card on settings | 2 |
| 8 | Enrollment to the Instructor, opt-in | 7 |

### Understanding dependencies

Notice something important.

Ticket 2 cannot start before Ticket 1.

Similarly, Tickets 3–7 depend on Ticket 2.

Ticket 8 depends on Ticket 7.

We can represent the dependency graph like this:

```text
                  TICKET 1
                      |
                      v
                  TICKET 2
                      |
        +-------------+-------------+
        |       |      |      |      |
        v       v      v      v      v
       T3      T4     T5     T6     T7
                                      |
                                      v
                                     T8
```

### What is the tracer bullet?

A tracer bullet is a small implementation that proves an entire technical path works.

In this example:

```text
User posts discussion reply
           |
           v
Backend processes reply
           |
           v
Notification service triggers event
           |
           v
Knock receives notification
           |
           v
Notification appears in recipient's feed
```

Rather than implementing all notification types immediately, the team first validates one complete end-to-end flow.

Once that works, other notification types can reuse the established architecture.

This is a particularly valuable engineering practice.

# 5. `/implement-spec` — The implementation orchestrator

This is probably the most important section of the lesson.

The developer executes:

```bash
/clear

/implement-spec #<issue-number>
```

Notice the `/clear` command.

The developer clears the previous conversation context before starting implementation.

Why?

Because implementation is a separate phase.

The agent should work from the specification and implementation tickets rather than relying on the entire previous planning conversation.

### What happens internally?

The `/implement-spec` workflow performs several activities.

```text
              /implement-spec
                      |
                      v
                ORCHESTRATOR
                      |
          +-----------+-----------+
          |                       |
          v                       v
    Explore existing          Read prototype
    implementation            branches
          |                       |
          +-----------+-----------+
                      |
                      v
              Exploration Notes
                      |
                      v
              Create Implementer
                      |
                      v
              Implement Ticket 1
                      |
                      v
              Merge Ticket 1
                      |
                      v
              Implement Ticket 2
                      |
                      v
              Merge Ticket 2
                      |
                      v
             Execute Parallel Tasks
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
        Agent 1     Agent 2     Agent 3
          |           |           |
          v           v           v
        Branch 1    Branch 2    Branch 3
          |           |           |
          +-----------+-----------+
                      |
                      v
                 MERGER AGENT
                      |
                      v
               Integration Branch
```

Let's examine the new concepts.

## A. Exploration notes

Before implementation, the orchestrator explores the existing prototype branches.

It creates exploration notes in:

```text
cohort-005-notes/
```

These notes help the implementation agents understand the existing prototype and technical decisions.

This is important because we don't want agents reinventing something that has already been explored.

## B. Parallel implementers

The system uses multiple agents to implement independent tickets simultaneously.

For example:

```text
                  ORCHESTRATOR
                       |
             +---------+---------+
             |         |         |
             v         v         v
           Agent A   Agent B   Agent C
             |         |         |
             v         v         v
          Feed UI   Refunds   Seat Claims
             |         |         |
             v         v         v
          Branch A  Branch B  Branch C
```

Each agent works independently.

This reduces the time required to implement multiple independent features.

However, dependencies must be respected.

You cannot safely implement Ticket 8 before Ticket 7 because Ticket 8 depends on it.

## C. Merger agent

Another interesting concept is the merger agent.

It merges completed implementation branches into the integration branch.

The instructor observes that the orchestrator merges branches as they finish.

This means it doesn't necessarily wait for every agent to finish before beginning integration.

```text
Agent A finishes
       |
       v
Merge Agent A
       |
       v
Integration Branch

Agent B finishes
       |
       v
Merge Agent B
       |
       v
Integration Branch

Agent C finishes
       |
       v
Merge Agent C
       |
       v
Integration Branch
```

This is an automated implementation and integration pipeline.

# 6. The orchestrator can identify problems

One particularly interesting example appears in the lesson.

The orchestrator noticed that an implementation agent was picking up test files inside:

```text
.claude/worktrees/
```

This caused duplicate tests to be counted.

The orchestrator instructed another agent to fix the Vitest configuration.

Original:

```typescript
exclude: [...configDefaults.exclude],
```

Updated:

```typescript
exclude: [
  ...configDefaults.exclude,
  ".claude/**"
],
```

This is important because it demonstrates that the orchestrator isn't merely distributing tasks.

It can also:
- Identify problems.
- Understand implementation failures.
- Delegate fixes.
- Incorporate those fixes into the implementation.

# 7. Automated code review

Once implementation tickets are merged, the system runs the code review skill.

Two types of review happen.

**1. Specification review**

Checks whether the implementation satisfies the requirements in the specification.

**2. Standards review**

Checks whether the implementation follows coding standards and the project's glossary.

The lesson identifies two hard violations.

For example:
- `addLearner` violated the project's naming conventions.
- The words "Coupon" and "code" were used where the glossary prescribed different terminology.

The review identified 15 findings in total.

The fix agent corrected all 15 findings while preserving five items the developer had explicitly instructed it to leave alone.

This introduces an important principle:

**Code correctness is not just about passing tests. It is also about following project-specific standards and terminology.**

# 8. What still needs a human?

Even after all implementation tickets are merged and reviewed, the work isn't completely finished.

There are three remaining activities.

1. Create and commit all eight workflows in Knock Development.
2. Synchronize existing users to give them default notification preferences.
3. Verify the notification UI in the browser.

This is an important distinction between implementation completion and actual feature readiness.

# 9. New learning: Replacing manual UI operations with APIs

This is one of my favourite parts of the lesson.

The developer doesn't want to repeatedly open the Knock dashboard and configure all eight workflows manually.

So the developer asks the agent:

```text
What can I test without having to run that wizard
and go back through Knock UI?

I assume that you can't programmatically create
all of the workflows that I need.
```

The agent discovers something useful.

Knock provides:
- Management API.
- CLI.

These can create and commit workflows using JSON files.

Instead of configuring workflows manually through the dashboard, we can manage them through code.

The developer decides to create:

```text
scripts/push-knock-workflows.ts
```

And execute:

```bash
npm run knock:push-workflows
```

### Understanding the architecture

Previously:

```text
Developer
    |
    v
Knock Dashboard
    |
    v
Manually create workflows
    |
    v
Commit workflows
```

New approach:

```text
Developer / AI Agent
        |
        v
Modify workflow definitions
        |
        v
JSON / TypeScript files
        |
        v
push-knock-workflows.ts
        |
        v
Knock Management API
        |
        v
Create / Update workflows
        |
        v
Commit workflows
```

This is a shift towards infrastructure and configuration as code.

Instead of manually configuring an external service, we define its configuration in version-controlled code.

# 10. New learning: Creating a custom agent skill

Now comes another important lesson.

The developer realizes that future agents need to know about the new workflow-pushing script.

The agent could discover it by exploring the repository, but the developer wants to make the process explicit.

So the developer runs:

```text
/writing-for-agents
```

And requests:

```text
This seems like the kind of thing that we should
be writing a skill for, just to make sure that
the agent knows about this going forward.

Can you just write a very short skill?
```

The agent creates:

```text
knock-workflows/
    SKILL.md
```

The skill contains:

**1. Description**

When should the agent use this skill?

For example:
- Adding a notification kind.
- Changing a workflow template.
- Changing a workflow category.
- Fixing a missing workflow that causes a 404.

**2. Source of truth**

The skill identifies where workflow definitions are maintained.

```text
app/lib/notifications.knock.server.ts

    WORKFLOWS
    CATEGORY_KEYS
```

And:

```text
scripts/push-knock-workflows.ts

    TEMPLATES
```

**3. Execution steps**

```text
1. Edit workflow definitions.
2. Run npm run typecheck.
3. Run npm run knock:push-workflows.
4. Verify every workflow was successfully pushed.
```

**4. Credentials**

It specifies the required environment variables:

```env
KNOCK_SERVICE_TOKEN=...
KNOCK_FEED_CHANNEL_ID=...
```

### Why is this skill important?

Imagine that three months later another developer asks the agent:

"Add a new notification type."

Without this skill, the agent must rediscover the entire process.

With the skill:

```text
Developer requests new notification
                |
                v
        Agent identifies task
                |
                v
        Loads knock-workflows
                |
                v
        Reads instructions
                |
                v
        Updates workflow files
                |
                v
        Runs typecheck
                |
                v
        Pushes workflows
```

This is how we build institutional knowledge for AI agents.

The skill teaches future agents how the project operates.

# 11. New learning: Context compaction

Before continuing with the external API integration, the developer executes:

```bash
/compact
```

Why?

The previous implementation session contains enormous amounts of information:

- Exploration notes.
- Agent instructions.
- Agent responses.
- Implementation details.
- Merge information.
- Code review findings.
- Fixes.

Most of this information is no longer necessary.

The developer wants to move into a new phase while retaining the important implementation context.

The difference:

| Command | Purpose |
|---|---|
| `/clear` | Clears the previous conversation context. |
| `/compact` | Compresses the existing context while preserving important information. |

Think of it this way:

```text
IMPLEMENTATION PHASE
        |
        v
Thousands of tokens of context
        |
        v
      /compact
        |
        v
Preserve important information
        |
        v
Discard unnecessary details
        |
        v
INTEGRATION PHASE
```

This is particularly useful for long-running agent workflows.

# 12. Agent debugging through execution and feedback

The first execution of:

```bash
npm run knock:push-workflows
```

fails.

The developer gives the error to the agent and asks it to debug.

The error:

```text
Error: PUT /workflows/discussion-reply → 422

must have exactly one of:
action_url, action_buttons
```

The issue is that the workflow template is missing a required action configuration.

The agent fixes the problem and reruns the script.

Eventually, all eight workflows are successfully created.

This introduces an important concept:

**Agents become significantly more effective when they can observe the results of their own actions.**

Consider the difference:

```text
WITHOUT EXECUTION FEEDBACK

Agent writes code
       |
       v
Assumes it works
       |
       v
Developer manually discovers errors
```

```text
WITH EXECUTION FEEDBACK

Agent writes code
       |
       v
Agent executes code
       |
       v
Receives error
       |
       v
Understands failure
       |
       v
Modifies implementation
       |
       v
Executes again
       |
       v
Verifies success
```

This iterative process is sometimes described as a feedback loop.

The agent can continuously improve its implementation based on observable results.

# 13. Browser QA

Finally, the developer tests the actual application.

Three scenarios are demonstrated.

**Scenario 1: Discussion question**

Emma Wilson posts a discussion question.

Marcus Johnson receives a notification.

**Scenario 2: Discussion reply**

Marcus replies to Emma.

Emma receives a notification.

**Scenario 3: Notification preferences**

Emma disables discussion reply notifications.

Marcus replies again.

Emma does not receive a notification.

This validates that the preference configuration actually affects notification delivery.

It is important because successful API execution does not necessarily prove that the user experience works correctly.

---

# 14. Complete list of new concepts from this lesson

Here is the learning checklist.

| Concept | What you learned |
|---|---|
| `/to-spec` | Convert a decision map into a consolidated specification. |
| Seams | Identify boundaries between independently testable components. |
| Specification | Organize requirements and decisions for implementation. |
| `/to-tickets` | Convert a specification into smaller implementation tasks. |
| Dependencies | Define which tickets must finish before others start. |
| Tracer bullet | Implement one complete end-to-end technical path first. |
| `/implement-spec` | Orchestrate implementation across multiple tickets. |
| Exploration notes | Preserve findings from existing prototypes and code exploration. |
| Parallel implementers | Execute independent implementation tasks simultaneously. |
| Merger agent | Integrate completed implementation branches. |
| Orchestrator | Coordinate agents, identify problems and delegate fixes. |
| Specification review | Check implementation against requirements. |
| Standards review | Check coding standards and glossary compliance. |
| Management API | Programmatically manage external service configuration. |
| Configuration as code | Manage external workflows through version-controlled code. |
| `/writing-for-agents` | Create skills that teach agents project-specific processes. |
| `/compact` | Compress context while retaining important information. |
| Execution feedback loop | Let agents execute, observe errors, debug and retry. |
| Browser QA | Verify actual user-facing behaviour. |

# 15. My biggest takeaway: What Wayfinder is actually teaching

Look at the entire process.

```text
       HUMAN DECISIONS
              |
              v
         WAYFINDER MAP
              |
              v
       CONSOLIDATED SPEC
              |
              v
      IMPLEMENTATION PLAN
              |
              v
       PARALLEL AGENTS
              |
              v
       AUTOMATED MERGING
              |
              v
        CODE REVIEW
              |
              v
       AUTOMATED FIXES
              |
              v
      EXTERNAL INTEGRATION
              |
              v
         BROWSER QA
              |
              v
        FINISHED FEATURE
```

The interesting thing is that the developer is not manually implementing every feature.

The developer is primarily responsible for:

1. Making architectural and product decisions.
2. Providing sufficient context.
3. Reviewing the proposed implementation plan.
4. Setting boundaries and constraints.
5. Giving agents the ability to execute and verify their work.
6. Reviewing the final result.

The agents handle much of the implementation and coordination.

**The bigger lesson is that successful agentic software engineering isn't simply about asking an AI to write code. It's about designing a process in which agents can understand requirements, divide work, execute independently, integrate changes, detect failures and improve their own output.**

That is the real engineering lesson behind this Wayfinder module.
