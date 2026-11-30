This lesson, **Spec → Implement**, is where the entire Wayfinder workflow comes together.

Until now, you've been teaching the AI agent how to understand the existing application, explore requirements, investigate alternatives, build prototypes, and make architectural decisions.

Now you're moving from **planning and decision-making to actual software implementation.**

The important concept is that you are not asking an AI agent to build a feature from a short prompt. You're giving it a complete chain of context so it can implement the feature with minimal ambiguity.

Let's break down everything.

# 1. Understand what we have achieved so far

The lesson starts with this commit:

```xml
<Commit id="remove-notification-feed">
  Start the lesson: the Wayfinder map is finished
  and the Notification Feed prototype has been removed
</Commit>
```

This means:

1. The notification requirements have been explored.
2. Different implementation approaches have been investigated.
3. Prototypes have been built and evaluated.
4. Technical decisions have been made.
5. The final Wayfinder map contains the decisions and reasoning.

However, there is an important distinction.

**A Wayfinder map is not an implementation specification.**

The map contains extensive information about decisions, alternatives, trade-offs, and reasoning.

An implementation agent needs something more structured.

That's why we introduce the next stages.

# 2. Understand the complete workflow

The entire workflow looks like this:

```text
                  REQUIREMENTS
                       |
                       v
                  /to-spec
                       |
                       v
                 SPECIFICATION
                       |
                       v
                 /to-tickets
                       |
                       v
                IMPLEMENTATION
                    TICKETS
                       |
                       v
                /implement-spec
                       |
                       v
                SUBAGENTS WORK
                       |
                       v
                  CODE REVIEW
                       |
                       v
                 IMPLEMENTATION
                       |
                       v
                      QA
                       |
                       v
                FEATURE SHIPPED
```

Let's understand each component.

## Stage 1: Wayfinder Map → Specification

Slash command:

```text
/to-spec <link-to-your-wayfinder-map-issue>
```

### What is happening?

Imagine our Wayfinder map contains 100 decisions about the notification system.

For example:

- What notification types should exist?
- Should notifications be stored in our database?
- Should we use Knock?
- How should notification preferences work?
- Should notifications be delivered in real time?
- How should read/unread status work?
- What happens when a user disables a notification category?

The map contains the reasoning behind these decisions.

But an implementation agent needs a document that tells it precisely what to build.

That's the purpose of a specification.

### What does `/to-spec` do?

It reads the completed Wayfinder map and converts the decisions into an organized specification.

Conceptually:

| Wayfinder map | Specification |
|---|---|
| Explores notification requirements | Defines notification requirements |
| Explores alternatives | Records selected approach |
| Discusses trade-offs | Documents constraints |
| Contains architectural decisions | Defines expected architecture |
| Contains detailed context | Organizes implementation requirements |

One particularly important instruction:

**The specification should link back to the original Wayfinder map.**

Why?

Because the specification is a derived document.

If an implementation agent encounters an ambiguous decision, it can refer to the original map to understand why that decision was made.

This creates traceability.

# 3. Specification → Tickets

Slash command:

```text
/to-tickets
```

Now we have a specification, but it might describe an entire feature.

Giving an agent the instruction to implement everything at once can be problematic.

Large implementations introduce several problems:

- Too much context.
- Difficult debugging.
- Increased possibility of incorrect assumptions.
- Difficult code reviews.
- Harder identification of implementation failures.

The solution is to divide the specification into smaller implementation tickets.

### What is a vertical-slice ticket?

This is an important concept.

A vertical slice represents a small piece of functionality that cuts across the necessary application layers.

For example, consider a notification preference feature.

A vertical-slice ticket might be:

**Ticket: Implement notification preferences**

It could involve:

1. Creating the preference UI.
2. Implementing the necessary API.
3. Connecting the UI to the API.
4. Integrating with Knock.
5. Adding appropriate tests.

Instead of implementing the entire notification system, the agent completes one functional capability.

Other tickets might include:

| Ticket | Responsibility |
|---|---|
| Notification preferences | Allow users to configure preferences |
| Notification feed | Display notifications |
| Read/unread functionality | Track notification status |
| Notification delivery | Integrate notification delivery |
| Notification settings | Manage notification categories |

These are illustrative examples, not necessarily the actual tickets generated in this lesson.

### Why link tickets to prototypes?

The lesson explicitly says:

> Each ticket should link back to the Wayfinder map and to its prototypes.

This is extremely important.

Imagine an agent receives a ticket to implement the notification feed.

The ticket tells it what to build.

The prototype shows it what the intended interaction looks like.

The Wayfinder map explains why the interaction was designed that way.

So the agent receives three levels of context:

```text
           TICKET
        What to build
             |
             v
          PROTOTYPE
        How it should look
             |
             v
        WAYFINDER MAP
        Why it works this way
```

This is a much stronger implementation context than simply asking an AI to build a notification feed.

# 4. Clear the context

The lesson says:

> Clear the context so the implementing agent starts fresh.

Why is this necessary?

Suppose you've spent several hours with an AI agent:

- Exploring requirements.
- Investigating existing code.
- Building prototypes.
- Discussing architectural decisions.
- Rejecting alternative approaches.

The conversation now contains a huge amount of information.

When the implementation starts, you want the agent to work from the finalized artifacts rather than depend on potentially outdated assumptions from the exploration process.

Therefore, you clear the context.

The new agent can retrieve the required information from:

1. The Wayfinder map.
2. The specification.
3. The implementation tickets.
4. The prototypes.

**Important distinction:** Clearing conversational context does not mean deleting the project's knowledge.

You're removing conversational baggage while retaining the actual project documentation.

This is particularly useful when working with context-window limitations.

# 5. The most important command: `/implement-spec`

Now comes the main event.

```text
/implement-spec #<issue-number>
```

This command implements the specification.

The lesson mentions that `/implement-spec` executes every ticket using subagents and code review.

Let's understand what that means.

### What are subagents?

Instead of having one AI agent perform every task sequentially, the main agent can delegate individual implementation tasks to specialized subagents.

Conceptually:

```text
                MAIN AGENT
                     |
                     |
              IMPLEMENT SPEC
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Agent 1    Agent 2    Agent 3
          |          |          |
          v          v          v
      Preferences  Feed     Read Status
      Backend      UI       Functionality
          |          |          |
          +----------+----------+
                     |
                     v
               CODE REVIEW
                     |
                     v
              INTEGRATION
                     |
                     v
                FINAL QA
```

This is a conceptual representation, not a guarantee that every ticket will execute simultaneously.

### Why is this powerful?

Consider implementing a notification system manually.

You might need to:

- Understand the existing codebase.
- Create backend APIs.
- Build frontend components.
- Configure notification workflows.
- Implement user preferences.
- Write tests.
- Review the implementation.

With subagents, the main agent can distribute work across multiple implementation tasks.

However, parallel execution requires careful coordination.

For example:

- Agent 1 might create an API.
- Agent 2 might build a UI that consumes that API.

If both agents make different assumptions about the API contract, integration will fail.

That's why the specification and tickets need to be sufficiently detailed.

### What about code review?

The implementation process also includes code review.

The objective is to identify:

- Incorrect business logic.
- Missing requirements.
- Integration problems.
- Poor error handling.
- Missing tests.
- Violations of existing architectural conventions.

This creates a feedback loop rather than accepting the first implementation produced by an agent.

# 6. Understanding Knock integration

The lesson uses Knock for the new notification implementation.

Knock is a notification infrastructure platform that helps applications manage notification delivery across different channels.

Instead of building all notification infrastructure yourself, you integrate with Knock.

The lesson requires three steps.

### Step 1: Create a service token

Go to the Knock dashboard.

Navigate to:

```text
Account Settings
      |
      v
Service Tokens
      |
      v
Create Token
```

Then add the token to your environment configuration:

```env
KNOCK_SERVICE_TOKEN=...
```

This token allows your application or scripts to authenticate with Knock.

Important: Never commit this token to Git or expose it in frontend code.

### Step 2: Push notification workflows

Run:

```bash
npm run knock:push-workflows
```

What are workflows?

A notification workflow defines how a particular notification should be processed and delivered.

For example:

```text
User performs an action
          |
          v
Notification event
          |
          v
Knock workflow
          |
          v
Notification delivery
          |
          v
User receives notification
```

The workflow determines the notification processing and delivery behavior.

The script pushes your application's workflow definitions to Knock.

### Step 3: Synchronize existing users

Run:

```bash
npm run knock:sync-users
```

Why is this necessary?

Imagine your application already has 10,000 registered users.

You introduce a notification preference system.

Those existing users need to be initialized with appropriate default preferences.

Otherwise, you might have a situation where:

- New users receive default preferences.
- Existing users have no preferences configured.

The synchronization script addresses this initialization requirement.

The lesson says both scripts are included in the implementation.

If the agent uses different script names, inspect `package.json`.

# 7. Final stage: QA

The final stage is testing the actual feature.

You shouldn't assume that the feature works simply because the agent completed all tickets.

You need to verify the original Wayfinder decisions.

For example:

| Functionality | What to verify |
|---|---|
| Notification delivery | Are notifications delivered correctly? |
| Notification feed | Are notifications displayed correctly? |
| Read/unread | Does the status update correctly? |
| Preferences | Can users control notification preferences? |
| Default preferences | Are existing users initialized correctly? |
| Knock integration | Are workflows configured correctly? |
| Error handling | What happens when delivery fails? |

The most important principle:

**QA should validate the implemented feature against the original specification and Wayfinder decisions.**

Otherwise, you might have perfectly functioning code that implements the wrong requirements.

---

# 8. Understanding the two paths

The lesson provides two ways to complete the exercise.

### Path 1: Follow the instructor's implementation

Run:

```bash
npm run reset remove-notification-feed
npm run seed-wayfinder-issues 06-finish-the-map
```

This resets the code and seeds the completed Wayfinder map.

You can then run:

```text
/to-spec <map-issue-link>
```

Followed by:

```text
/to-tickets
```

And finally:

```text
/implement-spec #<issue-number>
```

### Path 2: Use your own map

If you have already completed your own Wayfinder map, you don't need to reset or seed anything.

Simply:

1. Run `/to-spec` with your map issue.
2. Run `/to-tickets`.
3. Clear the context.
4. Run `/implement-spec`.

### Alternative: Skip directly to implementation

The instructor also provides:

```bash
npm run seed-wayfinder-issues 07b-tickets
```

This seeds the instructor's specification and implementation tickets.

You can therefore skip the specification and ticket-generation exercises and directly explore implementation.

---

# 9. All slash commands learned so far

Let's consolidate the commands from this workflow.

| Slash command | Purpose | Output |
|---|---|---|
| `/to-spec` | Convert Wayfinder map into a specification | Specification |
| `/to-tickets` | Divide specification into implementation tickets | Tickets |
| `/implement-spec` | Implement all tickets using subagents and reviews | Working implementation |

These commands represent different stages of the development lifecycle.

They are not interchangeable.

```text
/to-spec
    |
    v
/to-tickets
    |
    v
/implement-spec
```

# 10. The biggest learning from this lesson

I want you to understand one architectural idea behind this entire course.

Traditional AI-assisted development often looks like this:

```text
Developer gives prompt
        |
        v
AI understands prompt
        |
        v
AI writes code
        |
        v
Developer fixes mistakes
```

The problem is that the AI often starts implementing before it understands the entire problem.

The Wayfinder approach changes this.

```text
Understand the problem
        |
        v
Explore the codebase
        |
        v
Investigate alternatives
        |
        v
Build prototypes
        |
        v
Make architectural decisions
        |
        v
Create specification
        |
        v
Generate implementation tickets
        |
        v
Delegate to subagents
        |
        v
Review implementation
        |
        v
QA
        |
        v
Ship
```

**The fundamental shift is from prompt-driven coding to context-driven engineering.**

The AI is no longer simply generating code from instructions. It is executing a documented engineering process.

One important caveat: detailed context significantly improves implementation quality, but it doesn't guarantee a first-time successful implementation. Human review, integration testing, and QA remain essential.

### My recommendation

At this point, pay particular attention to three things:

1. **Context engineering:** How the Wayfinder map preserves the reasoning behind decisions.
2. **Task decomposition:** How `/to-tickets` converts a large feature into manageable vertical slices.
3. **Agent orchestration:** How `/implement-spec` coordinates subagents, implementation, and code review.

These three concepts are especially important if you eventually want to build your own agentic software engineering system rather than simply use existing coding agents.
