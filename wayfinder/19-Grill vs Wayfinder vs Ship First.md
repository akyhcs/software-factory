# Grill vs Wayfinder vs One-Shot — Complete Explanation

This lesson teaches an important skill in AI-assisted software development: **choosing the right amount of planning before asking an AI agent to write code.**

The central idea is that not every coding task deserves the same workflow.

There are three approaches:

1. **One-shot:** Give the agent instructions and let it implement.
2. **Grill with Docs:** Discuss the requirements with the agent before implementation.
3. **Wayfinder:** Use a structured, multi-session workflow to understand, design, prototype, research, create a specification, and implement a large feature.

Let's understand when and why to use each.

---

## 1. Understanding the three approaches

### A. One-shot

You directly instruct the AI agent to perform a task.

Example:

```text
Change the primary button color from blue to green.

Run the relevant tests and show me the diff.
```

The agent:
1. Understands the request.
2. Modifies the code.
3. Runs tests.
4. Shows you the changes.

You review the diff afterwards.

**When to use:**
- Changing button colors.
- Fixing small UI issues.
- Renaming variables.
- Changing text.
- Fixing a straightforward failing test.
- Small, isolated bug fixes.

The important characteristic is that the cost of getting it wrong is very low.

### B. /grill-with-docs

This is the middle ground.

Instead of immediately writing code, you ask the agent to interview you.

Example:

```text
/grill-with-docs

I want to implement a notification system.

Interview me about the requirements.
Do not write implementation code until we agree
on the design.
```

The agent starts asking questions.

For example:

- Who should receive notifications?
- What notification types do we support?
- Should notifications be stored in a database?
- Should notifications be real-time?
- Can users mark notifications as read?
- Should notifications expire?
- How should duplicate notifications be handled?

You and the agent gradually establish a shared understanding.

The agent documents the decisions.

**When to use:**
- Medium-sized features.
- New API endpoints.
- Adding database functionality.
- Implementing business logic.
- Features with several requirements but manageable complexity.

The objective is to avoid building something that doesn't match your expectations.

### C. /wayfinder

Wayfinder is a more comprehensive workflow.

It is designed for work where requirements, architecture, dependencies and implementation are too large to manage effectively in one conversation.

A typical workflow:

```text
                    WAYFINDER
                        |
                        v
                   /grill-me
                        |
                        v
                  REQUIREMENTS
                        |
                        v
                   PROTOTYPING
                        |
                        v
                    RESEARCH
                        |
                        v
                  TASK CREATION
                        |
                        v
                 SPECIFICATION
                        |
                        v
                IMPLEMENTATION
                        |
                        v
                 VERIFICATION
```

It breaks large work into manageable pieces.

For example, suppose you want to build an entire notification platform.

You might need:
- Notification database.
- Notification APIs.
- Event processing.
- Notification feed.
- Read/unread functionality.
- Real-time updates.
- Retry mechanisms.
- Error handling.

Trying to implement everything in one session is risky.

Wayfinder helps separate the design and implementation into smaller, independently manageable tasks.

---

# 2. Understanding the decision tree

This is the most important part of the lesson.

The author recommends starting with one question:

**How big is the diff that the agent will create?**

A diff represents the changes made to your existing codebase.

### Scenario 1: Tiny diff

```text
Is the change tiny?
       |
       YES
       |
       v
    ONE-SHOT
       |
       v
  Review the diff
       |
       v
   Accept or fix
```

Example:

You want to change:

```java
String status = "PENDING";
```

to:

```java
String status = "PROCESSING";
```

You don't need:
- Grilling.
- Research.
- Prototyping.
- Specifications.
- Multiple implementation tickets.

Just ask the agent to make the change.

### Scenario 2: Medium-sized diff

```text
Is the change tiny?
       |
       NO
       |
       v
 /grill-with-docs
       |
       v
 Discuss requirements
       |
       v
 Agree on design
       |
       v
    Implement
       |
       v
   Review diff
```

Example:

You want to implement a REST API for managing customer subscriptions.

Before coding, discuss:
- API contracts.
- Database schema.
- Validation.
- Error handling.
- Authentication.
- Business rules.

Once you agree on the design, implementation can begin.

### Scenario 3: The task becomes too large

This is where Wayfinder becomes important.

Imagine you initially thought that implementing notifications would take two days.

But during grilling, you discover:

- There are multiple notification types.
- Notifications originate from different services.
- You need event-driven architecture.
- There are retry requirements.
- You need notification preferences.
- You need a notification history.
- There are several dependencies.

The problem is becoming too large for a normal grilling session.

You are entering what the author calls the **Dumb Zone**.

Instead of continuing to grill, you say:

```text
Let's turn this into a wayfinding map.
```

The workflow becomes:

```text
              GRILL SESSION
                    |
                    v
           Requirements discussion
                    |
                    v
             Complexity increases
                    |
                    v
               DUMB ZONE
                    |
                    v
        "Let's turn this into a
             wayfinding map"
                    |
                    v
               WAYFINDER
                    |
                    v
             PROTOTYPING
                    |
                    v
                RESEARCH
                    |
                    v
              TASK CREATION
                    |
                    v
             SPECIFICATION
                    |
                    v
             IMPLEMENTATION
```

**The important insight:** You don't have to decide whether something deserves Wayfinder before you start. You can start with grilling and graduate to Wayfinder when necessary.

---

# 3. What is the Dumb Zone?

The Dumb Zone is a concept from the earlier lesson.

As an AI agent's context fills with:
- Requirements.
- Conversations.
- Technical decisions.
- Code.
- Research.
- Previous implementation attempts.

Its ability to reason effectively about all the information can deteriorate.

Eventually, it may:
- Forget earlier decisions.
- Contradict requirements.
- Repeat investigations.
- Make incorrect assumptions.
- Lose track of the original objective.

This is why Wayfinder is useful.

Instead of keeping everything inside one enormous conversation, you externalize knowledge into structured artifacts.

For example:

| Information | Where it lives |
|---|---|
| Requirements | Grilling documents |
| Design decisions | Prototype and documentation |
| Research findings | Research documents |
| Work breakdown | Tasks |
| Agreed implementation design | Specification |
| Actual coding work | Implementation tickets |

This makes the workflow more manageable.

---

# 4. Why starting with Wayfinder can be a mistake

This is a subtle but important lesson.

Suppose you want to add a simple search filter.

You immediately start:

```text
/wayfinder
```

The agent creates:
- A map.
- Research documents.
- Multiple tasks.
- A specification.
- Implementation tickets.

Eventually, you discover that the feature only requires a small modification to an existing SQL query.

You have created unnecessary documentation and planning overhead.

The author calls this the failure case of starting with Wayfinder.

The reverse is much easier.

Starting with grilling and graduating to Wayfinder preserves the requirements discussion you've already completed.

---

# 5. Comparison table

| Dimension | One-shot | Grill with Docs | Wayfinder |
|---|---|---|---|
| Complexity | Very low | Medium | High |
| Requirement discussion | Minimal | Detailed | Extensive |
| Research | Usually unnecessary | As needed | Structured |
| Prototyping | No | Optional | Yes, when useful |
| Documentation | Minimal | Requirements/design docs | Multiple artifacts |
| Task breakdown | No | Usually unnecessary | Yes |
| Specification | No | Optional | Yes |
| Multiple sessions | Usually no | Sometimes | Yes |
| Best for | Small changes | Medium features | Large initiatives |

---

# 6. Practical example: Building a payment processing system

Let's apply all three approaches.

Imagine you are developing a Spring Boot application.

You want to introduce payment processing.

### Option A: One-shot

You ask:

```text
Implement a payment status enum with the following values:

INITIATED
PROCESSING
SUCCESS
FAILED
REFUNDED

Update the existing validation logic.
Run unit tests.
```

This is a small, well-defined change.

One-shot is sufficient.

### Option B: Grill with Docs

You ask:

```text
/grill-with-docs

I want to implement a payment status API.

Interview me about the requirements.

We need to discuss:
- API contract
- Database schema
- Validation
- Error handling
- Security
- Transaction management

Do not implement until we agree on the design.
```

The agent interviews you and documents the design.

This is appropriate for a medium-sized feature.

### Option C: Wayfinder

Now imagine you want to build an entire payment processing platform.

Requirements:

1. Payment initiation.
2. Payment gateway integration.
3. Webhook processing.
4. Payment reconciliation.
5. Retry mechanisms.
6. Idempotency.
7. Refund processing.
8. Transaction history.
9. Audit logging.
10. Monitoring.

This is a substantial engineering initiative.

You would use Wayfinder.

The work could be separated into implementation tickets:

```text
PAYMENT PROCESSING SYSTEM
          |
          v
     SPECIFICATION
          |
          v
  +-------+--------+---------+
  |       |        |         |
  v       v        v         v
Payment  Webhook  Refund   Reconciliation
API      Handler  Module   Module
  |       |        |         |
  v       v        v         v
Ticket  Ticket   Ticket    Ticket
  |       |        |         |
  v       v        v         v
Subagent Subagent Subagent  Subagent
```

Each implementation ticket has a sufficiently clear scope and can be worked on independently where dependencies allow.

---

# 7. New learning: Three important engineering principles

I would take away three broader lessons from this chapter.

**1. Planning has a cost.**

Too little planning creates incorrect implementations.

Too much planning creates unnecessary documentation and delays delivery.

The objective is to find the right amount of planning for the task.

**2. Requirements should become progressively more structured.**

You don't need a complete specification for every change.

But as complexity increases, requirements should evolve into:
- Documented decisions.
- Prototypes.
- Research.
- Tasks.
- Specifications.

**3. Context management is an engineering responsibility.**

You shouldn't expect an AI agent to remember an entire software project perfectly through one enormous conversation.

Externalizing knowledge into artifacts makes the development process more reliable.

---

# 8. Final decision framework to remember

Keep this simple framework:

```text
              NEW CODING TASK
                     |
                     v
             Is the diff tiny?
                /        \
              YES         NO
               |           |
               v           v
            ONE-SHOT   /grill-with-docs
               |           |
               v           v
          Review diff   Discuss requirements
                           |
                           v
                    Is complexity growing?
                       /         \
                      NO          YES
                      |            |
                      v            v
                  Implement     WAYFINDER
                                   |
                                   v
                               Research
                                   |
                                   v
                               Prototype
                                   |
                                   v
                             Create tasks
                                   |
                                   v
                              Specification
                                   |
                                   v
                              Implementation
```

### My recommendation for your learning

Don't memorize all the commands independently. Understand the progression:

- **One-shot:** Execute.
- **Grill:** Understand before executing.
- **Wayfinder:** Understand, organize, validate and coordinate large-scale execution.

The most important sentence from this lesson is:

**Start with `/grill-with-docs` for anything that isn't tiny. Graduate to `/wayfinder` when the complexity demands it.**

That is the central philosophy of this chapter.
