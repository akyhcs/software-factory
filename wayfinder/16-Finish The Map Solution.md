# Finish The Map — Complete Explanation

This lesson explains how to take a Wayfinder map from partially completed tickets to a **fully resolved map that is ready to become a specification (spec).**

The central idea is important:

**Closing all tickets does not automatically mean your map is finished. You must also resolve the remaining uncertainty (fog) in the map.**

Let's understand the entire workflow, including the decisions, prototypes, agent interactions, and the reasoning behind them.

---

# 1. Understanding the starting point

The lesson begins with three important commit states.

| Commit | Application state |
|---|---|
| `remove-knock-spike` | Knock prototype removed. No notification code in the application. |
| `notification-feed` | Notification Feed prototype implemented, including bell popover variants. |
| `remove-notification-feed` | Notification Feed prototype removed again. |

These commits represent three stages of the lesson.

Notice something interesting: the notification feed is deliberately temporary.

The developer builds a prototype to explore the UI, gathers feedback, makes decisions, and then removes the prototype.

**Why?**

Because the objective is not to ship prototype code. The objective is to learn enough from the prototype to make implementation decisions.

This is an important distinction between prototyping and production development. 

---

# 2. The overall Wayfinder workflow

The developer has four tickets to resolve.

| Ticket | Purpose | Method |
|---|---|---|
| Ticket 1 | Which channels should notifications use? | Grilling |
| Ticket 2 | What should the notification feed look like? | Prototyping |
| Ticket 3 | How should notification preferences work? | Grilling |
| Ticket 4 | Resolve remaining uncertainty in the map | Grilling |

Each ticket gets its own session.

The developer also clears the agent's context between sessions.

Why?

Because each session should focus on its own problem rather than carrying unnecessary conversational context from previous sessions.

The overall process is:

1. Pick an issue.
2. Start a Wayfinder session.
3. Explore the problem through grilling or prototyping.
4. Make decisions.
5. Record those decisions.
6. Resolve the ticket.
7. Clear context.
8. Move to the next ticket.

The lesson demonstrates this process in practice. Pasted text(8).txt

---

# 3. Ticket 1: Which channels should notifications use?

This ticket is about defining the notification delivery architecture.

The first question is:

**Should every notification appear in a notification feed?**

The developer agrees.

This establishes a common destination for notifications.

Now the agent asks about different delivery channels.

## 3.1 Should email be included in version one?

The answer is NO.

The reasoning:

- A third-party notification service has already been selected.
- That service can be extended later.
- It can eventually become the central hub for notifications.
- There is no need to introduce email immediately.

The developer wants to keep version one small.

This is an example of scope management.

Instead of implementing every possible feature, implement the minimum functionality required to reach the first release.

## 3.2 Should web push be included?

Again, the answer is NO.

Web push notifications are also postponed.

The developer wants to avoid expanding the initial implementation unnecessarily.

Our version-one scope now looks like this:

| Feature | Version 1 |
|---|---|
| In-app notification feed | Yes |
| Email notifications | No |
| Web push notifications | No |

## 3.3 What happens to existing refund emails?

This is where the discussion becomes interesting.

Cadence already sends refund-related emails.

The agent recommends introducing a new concept:

**Transactional email**

This would be treated differently from an ordinary notification.

The developer disagrees.

Instead, the developer proposes that refund-related communications should also go through the notification system.

The notification system can later be extended to support email.

### Why is this important?

Think about the architecture.

Without a centralized notification system:

```text
Refund Service
      |
      v
   Email Service

Comment Service
      |
      v
 Notification Feed

Other Service
      |
      v
 Different Delivery Mechanism
```

Every service potentially manages its own notification delivery.

With a centralized notification system:

```text
       Refund Service
              |
       Comment Service
              |
        Other Services
              |
              v
      Notification System
              |
       ----------------
       |              |
    In-App          Email
    (V1)            (Later)
```

This is the architectural direction being established.

The goal is to centralize notification handling rather than maintain unrelated delivery mechanisms.

---

# 4. Round two: Resolving refund-related decisions

The developer answers three-option questions from the agent.

Two decisions are particularly important.

## 4.1 When should refund approval/decline emails be removed?

The recommendation is:

Remove them when the notification system supports an email channel.

The developer agrees.

This creates a migration dependency.

We don't immediately remove existing email functionality because the replacement functionality does not exist yet.

The sequence becomes:

```text
Current:
Refund approved → Email

Version 1:
Refund approved → In-app notification

Future:
Refund approved → In-app notification + Email
```

## 4.2 What about the Refund Requested receipt?

Here the developer identifies an inconsistency.

The agent had suggested keeping the existing direct email through the mailer.

But the developer argues that even the Refund Requested receipt should become a notification.

Why?

Because it is a notification to the user about an action they performed.

This demonstrates something important:

**An implementation decision can reveal that an earlier architectural rule needs to be reconsidered.**

You should not blindly follow decisions made earlier if new information exposes an inconsistency.

## 4.3 Where does email belong on the map?

The agent asks whether email should be:

- Out of scope.
- Not yet specified.

The developer chooses OUT OF SCOPE.

These two terms are different.

| Term | Meaning |
|---|---|
| Out of scope | We deliberately aren't addressing this in the current work. |
| Not yet specified | We haven't made a decision about this. |

Email is not an unresolved question.

The team has decided not to implement it in version one.

This is an important distinction when managing Wayfinder maps.

You should not leave deliberately postponed functionality in the unresolved section.

The map represents version one's boundaries, not every feature the product might eventually need. Pasted text(8).txt

---

# 5. Running tickets in parallel

The developer moves to the next ticket.

Before doing that, they clear the agent's context.

An interesting observation is made:

Two remaining tickets could potentially be handled simultaneously because they are relatively independent.

For example:

- Agent A investigates notification UI.
- Agent B investigates notification preferences.

Both agents can work independently on different aspects of the same feature.

This can reduce overall development time.

However, there is a trade-off.

You still have to manage context switching and review the decisions from both agents.

The instructor performs the tickets sequentially for demonstration purposes.

**Important lesson:** Wayfinder sessions do not necessarily have to be sequential. Independent tickets can be explored in parallel.

---

# 6. Ticket 2: Prototyping the notification feed

Now comes the most interesting part of the lesson.

The developer wants to understand what the notification feed should actually look like.

The prototype skill generates three UI variants.

| Variant | Design |
|---|---|
| A | Bell popover |
| B | Drawer |
| C | Full inbox with toasts |

Let's understand each.

## 6.1 Variant A: Bell popover

Imagine a notification bell in the top-right corner of an application.

When you click it, a small panel opens.

Inside it:

- James Park replied to your question.
- Sarah Chen replied to your question.
- Emma Wilson replied to your question.

You can also mark notifications as read.

The developer likes this design because it doesn't consume much screen space.

Conceptually:

```text
                   🔔
                    |
                    v
          ---------------------
          | Notifications     |
          |-------------------|
          | James replied     |
          | Sarah replied     |
          | Emma replied      |
          |                   |
          | Mark all as read  |
          ---------------------
```

## 6.2 Variant B: Drawer

A drawer is a larger panel that opens from the side.

The prototype includes a feature called:

`Seed my feed`

This populates the notification feed with sample notifications.

The developer is logged in as Marcus Johnson.

After clicking the button, eight notifications appear.

The developer doesn't like the drawer because it occupies too much screen space.

However, the prototype is useful because it demonstrates how the UI behaves when there are many notifications.

## 6.3 Variant C: Inbox and toasts

This variant provides:

- A full notification inbox.
- Filtering.
- Mark all as read.
- Links to open the relevant content.
- Toast notifications.

A toast is a temporary message that appears on the screen.

For example:

```text
A new comment was added.

[View comment]
```

The developer appreciates the functionality but prefers the bell popover.

### What have we learned?

The purpose of prototyping is not simply to produce a beautiful UI.

It allows us to compare different interaction patterns before committing to implementation.

Instead of discussing abstractly whether a drawer or popover is better, we can actually interact with both. Pasted text(8).txt

---

# 7. Seen versus Read — An important distinction

This is one of the most interesting UX decisions in the lesson.

The developer observes something after refreshing the page.

The notification bell no longer displays a notification count.

However, individual notification rows still have dots.

Why?

Because the system distinguishes between:

**Seen and Read.**

These are not necessarily the same thing.

Consider this example:

A user receives five notifications.

They open the notification panel.

The system now knows that the user has seen the notifications.

However, the user hasn't clicked or acted on them.

Therefore:

| State | Meaning |
|---|---|
| Seen | The user has encountered the notification in the UI. |
| Read | The user has explicitly read or acknowledged it. |

A possible representation:

```text
Notification A    Seen, unread
Notification B    Seen, unread
Notification C    Unseen, unread
```

The notification count can reflect unseen notifications, while the individual unread indicators continue to reflect unread status.

The important point is that the instructor likes keeping these states separate.

This is a UX decision, not necessarily a universal notification-system rule.

---

# 8. What happens when there are 100 notifications?

The developer now identifies another problem.

The bell popover looks good with three notifications.

But what happens when there are:

- 40 notifications?
- 100 notifications?
- 500 notifications?

Will the notification list grow indefinitely?

This is where prototyping becomes more than visual design.

It starts exploring application behaviour.

The developer asks the agent to generate alternative pagination approaches.

The agent also asks questions back.

For example:

1. What should happen when a comment is deleted?
2. How should badge counts work?

The developer responds:

| Question | Decision |
|---|---|
| Deleted comments | Their notifications should disappear. |
| Badge counts | Keep them. |
| Clicking a notification | Navigate to the most specific relevant location. |
| Refund request confirmation | Clicking it should simply mark it as read. |

Notice the last decision.

Not every notification needs to navigate somewhere.

Some notifications simply communicate that an action was successfully completed.

This is an example of how prototyping can expose functional requirements that weren't obvious during initial grilling.

The instructor describes this as:

**High-fidelity grilling.**

Traditional grilling discusses questions through conversation.

Prototyping lets you discuss the same questions while interacting with something tangible.

---

# 9. Comparing pagination variants

The prototype skill generates three new variants.

| Variant | Approach |
|---|---|
| A | Load more button |
| A2 | Infinite scrolling |
| A3 | Latest notifications + See all |

Let's understand them.

## 9.1 Variant A: Load more

Initially, the application displays some notifications.

At the bottom, there is a button:

`Load more`

When clicked, additional notifications appear.

Example:

```text
Notifications

Notification 1
Notification 2
Notification 3
Notification 4
Notification 5

       [Load more]
```

This is explicit pagination.

The user decides when to load additional records.

## 9.2 Variant A2: Infinite scrolling

Here, the application automatically loads more notifications when the user reaches the bottom.

Example:

```text
Notifications

Notification 1
Notification 2
Notification 3
Notification 4
Notification 5
Notification 6
Notification 7
Notification 8
...
```

The user continues scrolling.

The next batch is fetched automatically.

The developer likes this approach.

## 9.3 Variant A3: Latest + See all

This approach displays the most recent notifications.

A button takes the user to the full notification history.

Example:

```text
Notifications

Latest notifications

Notification 1
Notification 2
Notification 3

        [See all]
```

The developer likes the concept but finds the top area somewhat clunky.

Ultimately, A2 is selected.

### Why is this useful?

The AI has generated multiple implementations of the same requirement.

Each implementation reveals different trade-offs.

You can evaluate those trade-offs visually instead of spending time implementing each design manually.

---

# 10. Giving visual feedback

The developer selects A2: Infinite scrolling.

But the prototype isn't finished.

The developer provides additional feedback.

The changes requested are:

1. Remove totals from the top.
2. Remove the unread button from the header.
3. Add an individual control to mark each notification as read.
4. Once clicked, the individual control should disappear.
5. Add an explicit Mark all as read button.
6. Reduce the size of the icons.

The agent updates the prototype.

However, the developer notices another problem.

The individual control is a checkbox.

The developer wants a check mark instead.

This is an important example of iterative design.

```text
Generate prototype
       |
       v
Review UI
       |
       v
Give visual feedback
       |
       v
Agent updates prototype
       |
       v
Review again
       |
       v
Accept design
```

The developer is not simply accepting whatever the AI generates.

The developer remains responsible for the final product decisions.

---

# 11. What happens to read notifications?

Another interesting question emerges.

Should read notifications remain in the popover forever?

Or should they disappear after some time?

The developer asks the agent to explore different approaches.

The agent moves to a lower-fidelity discussion.

This means instead of generating another detailed UI, it presents conceptual alternatives.

Four options are discussed.

| Option | Behaviour |
|---|---|
| 1. Keep all history | All notifications remain visible. |
| 2. Unread only | Show unread notifications and provide a Show earlier link. |
| 3. Tick means done | Clicking the tick removes the notification from the popover. |
| 4. Unread + recent | Show unread notifications and a limited recent history. |

The agent recommends option 4.

But the developer chooses option 1.

Why?

Because keeping all history is simple and predictable.

The developer doesn't want to introduce unnecessary complexity.

This is another important lesson:

**The AI can recommend a solution, but the developer makes the final decision.**

The prototype ticket is now resolved.

---

# 12. Ticket 3: How do notification preferences work?

Now the developer moves to notification preferences.

This ticket is handled through grilling.

The developer agrees with the initial questions but adds an architectural requirement.

## Keep the notification provider behind an interface

The system currently uses Knock.

The developer wants every part of the application that interacts with Knock to go through an abstraction.

Why?

Because the application shouldn't become tightly coupled to a third-party provider.

Imagine this implementation:

```java
public class NotificationService {

    private final KnockClient knockClient;

    public void sendNotification() {
        knockClient.send();
    }
}
```

This directly couples the application service to Knock.

Now imagine that Knock increases its pricing significantly.

The company wants to replace it with another provider.

If Knock is deeply integrated throughout the application, replacing it becomes difficult.

Instead, introduce an abstraction:

```java
public interface NotificationProvider {

    void sendNotification(Notification notification);

}
```

Then implement the Knock integration:

```java
public class KnockNotificationProvider
        implements NotificationProvider {

    @Override
    public void sendNotification(Notification notification) {
        // Call Knock API
    }
}
```

The application depends on the interface rather than the concrete provider.

Conceptually:

```text
        Application
             |
             v
   NotificationProvider
         (Interface)
             |
       -------------
       |           |
       v           v
     Knock      Provider B
```

If the provider changes, the application can use another implementation.

This is an example of abstraction and loose coupling.

It also relates to dependency inversion and the Strategy design pattern.

**Important:** The lesson explicitly establishes the requirement to keep Knock behind an interface. The Java example above is an illustration of how that requirement could be implemented, not code shown in the lesson.

---

# 13. Clearing the fog

This is arguably the most important section of the entire lesson.

The developer has completed all nine sub-issues.

But the map still contains a section called:

`Not yet specified`

The developer refuses to close the map immediately.

Why?

Because closed tickets don't necessarily mean that every architectural and product decision has been made.

There may still be unresolved questions.

These unresolved questions are called **fog**.

Think of it this way:

```text
WAYFINDER MAP

-------------------------------
Ticket 1: Notification channels
Status: Closed

Ticket 2: Notification feed
Status: Closed

Ticket 3: Notification preferences
Status: Closed

-------------------------------

Not yet specified:

- Remaining decisions
- Unclear requirements
- Missing implementation details
- Unresolved questions
```

Even though all tickets are closed, the map is not necessarily ready.

The developer wants to clear the remaining fog before closing it.

---

# 14. How does the developer clear the fog?

The developer clears the agent's context and runs Wayfinder with the map number.

The command used is:

```text
/wayfinder #<map-number>
```

The accompanying instruction is:

```text
So we've closed every ticket, but there's still some stuff left over
in the not yet specified section.

Can we have a grilling session about that?

Ideally, I want to close all the fog before we close the map.
```

This is interesting because the developer isn't asking Wayfinder to implement another feature.

The developer is asking it to investigate the remaining uncertainty across the entire map.

The agent returns with a set of mop-up questions.

## What are mop-up questions?

These are questions that remain after the main tickets have been resolved.

Many of them are relatively obvious.

The developer goes through all ten questions and agrees with them.

The agent also suggests recording the decisions in one ticket.

This creates a single place to document the remaining decisions.

Once this is done, the fog is cleared.

The agent creates and claims the plumbing ticket.

The map is now ready to be closed. Pasted text(8).txt

---

# 15. What happens after the map is finished?

The final outcome is an incredibly detailed map.

It contains:

- All resolved tickets.
- Decisions made during grilling.
- Prototype explorations.
- UI decisions.
- Architectural decisions.
- Remaining questions that were resolved.
- Historical records of the discussions.

The next stage is converting this information into a specification.

The distinction is important:

| Artifact | Purpose |
|---|---|
| Wayfinder map | Explore and resolve requirements and uncertainty. |
| Grilling sessions | Ask questions and establish shared understanding. |
| Prototypes | Explore possible implementations and UX behaviour. |
| Spec | Convert the established understanding into an actionable specification. |

The map becomes a detailed source of information for the next stage.

---

# 16. Important concepts you should remember

Let's consolidate the technical and workflow concepts from this lesson.

| Concept | Meaning |
|---|---|
| Grilling | An interactive questioning process to resolve requirements and decisions. |
| Prototyping | Building temporary implementations to explore different solutions. |
| Session | A focused interaction with the agent around a particular task. |
| Context clearing | Removing previous conversational context before starting another session. |
| Fog | Unresolved decisions or requirements in the map. |
| Out of scope | A deliberate decision not to address something in the current work. |
| Not yet specified | Something that hasn't been sufficiently decided. |
| High-fidelity grilling | Exploring requirements through an interactive prototype. |
| Low-fidelity discussion | Discussing conceptual alternatives without requiring a detailed prototype. |
| Canonical variant | The selected prototype that becomes the reference for further iterations. |
| Interface abstraction | Hiding third-party implementation details behind an application-owned interface. |
| Spec | A structured specification created from the resolved map. |

---

# 17. What is the actual engineering philosophy behind this lesson?

I would highlight five things.

### 1. Don't start implementing before understanding the problem

The developer first explores notification channels, scope and behaviour.

Only after establishing the requirements does the implementation work become clearer.

### 2. Use prototypes to answer questions

Instead of debating whether a drawer or popover is better, generate both.

Interact with them.

Make decisions based on what you observe.

### 3. Don't blindly follow AI recommendations

The agent recommends keeping transactional emails separate.

The developer disagrees.

The agent recommends a limited notification history.

The developer chooses to keep all history.

The developer remains in control.

### 4. Keep architectural flexibility

The Knock integration must be behind an interface.

This prevents the application from becoming dependent on one vendor.

### 5. Never close a map with unresolved fog

This is the biggest takeaway.

A map with closed tickets can still contain unresolved decisions.

Always perform a final grilling session before closing the map.

---

# 18. Quiz: Test your understanding

The lesson contains one quiz.

**Question:**

Every ticket on your map is closed, but the Not yet specified section still lists leftover items. What do you do before closing the map?

A. Close the map because all open tickets are done.

B. Run a grilling session on the fog, recorded on one ticket.

C. Delete the fog section.

D. Open a prototype ticket for every fog item.

**Correct answer: B.**

Why?

Because the remaining fog represents unresolved decisions. A final grilling session allows the developer and agent to resolve those decisions and record them together.

---

## My final takeaway

The most important thing I want you to understand from this lesson is the difference between **completing tickets and completing the discovery process**.

A traditional development workflow might look like:

```text
Requirements
     |
     v
Create Tickets
     |
     v
Implement Features
     |
     v
Close Tickets
```

The Wayfinder workflow demonstrated here is more comprehensive:

```text
          Create Map
              |
              v
       Identify Tickets
              |
              v
       Grilling Sessions
              |
              v
         Prototyping
              |
              v
       Make Decisions
              |
              v
       Resolve Tickets
              |
              v
       Identify Remaining Fog
              |
              v
       Final Grilling Session
              |
              v
          Clear Fog
              |
              v
         Close Map
              |
              v
        Generate Spec
```

**The map is not just a collection of tasks. It is a record of how the team arrived at a shared understanding of what needs to be built.**

That is the central philosophy behind this lesson.
