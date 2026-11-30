This is the final stage of the **Wayfinder lesson: In-app Notifications for Cadence**.

The objective is to complete the remaining three tickets, close every child ticket, and ensure that the parent Wayfinder map contains no unresolved requirements.

Let's break down what is happening, why each step matters, and what you are expected to do as a developer.

# 1. Understand the current state

You are building an in-app notification system for Cadence.

The parent Wayfinder map is:

**Wayfinder: In-app notifications for Cadence**

It contains nine child tickets.

- Six tickets are already completed.
- Three tickets are still open.

The remaining tickets are:

| Ticket | Type | Purpose |
|---|---|---|
| Which channels does each Notification go out on? | Grilling | Decide notification delivery channels. |
| What does the Notification Feed look like in Cadence? | Prototype | Build a temporary UI to explore the notification feed. |
| How do Notification preferences work in Cadence? | Grilling | Decide how users configure notification preferences. |

Notice something important:

**These three tickets require three different approaches.**

1. Grilling: Discuss requirements with the AI agent until decisions are clear.
2. Prototyping: Write temporary code to explore a design.
3. Grilling: Resolve the remaining preferences-related decisions.

---

# 2. Understand the Git commits

The lesson provides three important Git checkpoints.

| Commit | What it represents |
|---|---|
| `remove-knock-spike` | Starting point. No notification implementation exists. |
| `notification-feed` | Notification Feed prototype has been implemented. |
| `remove-notification-feed` | Prototype has been removed. |

Why are there two removal commits?

Because the prototype is not necessarily production code.

The purpose of prototyping is to answer questions that are difficult to resolve through discussion alone.

For example:

- Where should notifications appear?
- Should there be a notification bell?
- Should notifications open in a dropdown?
- What happens when a user clicks a notification?
- How should read and unread notifications appear?

You temporarily implement the UI to explore these questions.

Once you have learned what you need, you remove the prototype.

**Important distinction: Prototype code is disposable; the knowledge gained from the prototype becomes part of the requirements.**

---

# 3. Resolve the Channels Ticket

First, start your AI coding agent.

Run:

```bash
/wayfinder #<ticket-number>
```

Replace `<ticket-number>` with the actual GitHub issue number.

This starts a Wayfinder session specifically for the channels ticket.

### What are you trying to determine?

You need to establish which channels each notification should use.

For example:

| Notification | In-app | Email | Push |
|---|---|---|---|
| New message | Yes | No | Yes |
| Payment completed | Yes | Yes | No |
| Account security alert | Yes | Yes | Yes |
| Promotional notification | Yes | No | No |

These are illustrative possibilities, not the actual decisions from the lesson.

The grilling process should establish the real requirements.

### What happens during grilling?

The agent asks questions, challenges assumptions, identifies missing requirements and helps you reach explicit decisions.

You continue until the ticket is sufficiently specified and resolved.

Once completed, the ticket is closed.

---

# 4. Resolve the Notification Feed Prototype Ticket

Now comes the interesting part.

Run Wayfinder against the prototype ticket:

```bash
/wayfinder #<ticket-number>
```

This time, the ticket requires prototyping rather than just discussion.

### What is prototyping?

Suppose you have the following requirement:

"We need an in-app notification feed."

That requirement is insufficient to determine the actual implementation.

You need to explore:

- Notification feed layout.
- Notification cards.
- Read/unread states.
- Timestamps.
- Notification categories.
- Navigation when clicking a notification.
- Empty state.
- Loading state.

Instead of spending hours discussing every detail, you build a temporary implementation.

For example:

```text
---------------------------------
          Notifications
---------------------------------

[Mark all as read]

Today

● Your payment was successful
  Payment completed successfully.
  2 minutes ago

● New message received
  You have a new message.
  10 minutes ago

Yesterday

○ Your account was updated
  Your profile was updated.
  Yesterday

---------------------------------
```

This prototype allows stakeholders and developers to evaluate the experience.

### Why remove the prototype afterward?

Because the objective is to resolve the design questions, not necessarily to deliver production code.

The lesson explicitly asks you to remove the prototype.

The two checkpoints are:

```bash
npm run seed-wayfinder-issues 06b-feed-prototype
```

And the final prototype-removal commit is:

```text
remove-notification-feed
```

---

# 5. Resolve the Preferences Ticket

Remember that this ticket was initially blocked.

Why?

Because notification preferences depend on the notification delivery channels.

For example, consider these preferences:

```text
Notification Preferences

Email Notifications
[ON]

Push Notifications
[ON]

In-App Notifications
[ON]
```

But what happens if the channels haven't been defined?

You cannot properly determine which preferences users should be able to configure.

That's why the preferences ticket was blocked by the channels ticket.

Once the channels ticket is closed, the preferences ticket becomes unblocked.

Now run:

```bash
/wayfinder #<ticket-number>
```

Work through the grilling session.

You should establish:

- Which notification preferences are configurable?
- Are preferences global or notification-specific?
- Can users disable individual notification categories?
- Are some notifications mandatory?
- What happens when preferences change?
- What are the default preferences for new users?

Again, these are questions to investigate, not predetermined answers.

Once the requirements are clear, close the ticket.

---

# 6. Clear the Fog — The Most Important Step

This is arguably the most important part of the entire lesson.

The parent Wayfinder map contains a section called:

**Not yet specified**

Think of this as a list of unanswered questions about your application.

For example:

```text
Not yet specified

- What happens when a notification is deleted?
- Can users archive notifications?
- How long are notifications retained?
- What happens when notifications fail to deliver?
- Can users mark individual notifications as read?
```

These are illustrative examples.

Your responsibility is to review the actual Not yet specified section.

For every remaining question, decide:

1. Is this requirement already resolved by an existing ticket?
2. Does it need a new ticket?
3. Is it genuinely unnecessary and can it be removed?

You should not leave important requirements floating around without an explicit decision.

This is what the lesson calls **clearing the fog**.

---

# 7. Final Completion

Once all three tickets are completed:

Your final state should look like this:

| Component | Expected state |
|---|---|
| Parent Wayfinder map | Complete |
| Channels ticket | Closed |
| Notification Feed ticket | Closed |
| Preferences ticket | Closed |
| Other six tickets | Closed |
| Not yet specified | No unresolved requirements |

To compare your work with the instructor's finished state:

```bash
npm run seed-wayfinder-issues 06-finish-the-map
```

This loads the final GitHub issue state for the lesson.

---

# 8. What are you actually learning as a developer?

There are some important engineering principles behind this lesson.

| Concept | What you learn |
|---|---|
| Wayfinder map | Break a large feature into manageable requirements. |
| Grilling | Resolve ambiguity before implementation. |
| Prototyping | Use temporary code to answer difficult design questions. |
| Blocked tickets | Respect dependencies between requirements. |
| Fresh sessions | Give each ticket an independent context window. |
| Git checkpoints | Preserve and compare different implementation states. |
| Clearing the fog | Ensure no important requirements remain unspecified. |

### My biggest takeaway from this lesson

The instructor is teaching a different approach to AI-assisted software development.

Traditional development often looks like this:

```text
Requirement
    |
    v
Start Coding
    |
    v
Discover Missing Requirements
    |
    v
Modify Code
    |
    v
More Changes
```

The Wayfinder approach is:

```text
              Parent Feature
                    |
                    v
              Wayfinder Map
                    |
                    v
             Child Tickets
                    |
          +---------+---------+
          |                   |
          v                   v
       Grilling           Prototype
          |                   |
          v                   v
   Resolve ambiguity    Explore design
          |                   |
          +---------+---------+
                    |
                    v
             Final Decisions
                    |
                    v
             Production Work
                    |
                    v
              Close the Map
```

**The fundamental idea is that AI should help you discover and resolve what needs to be built before you commit to building it.**

One distinction worth remembering: closing a Wayfinder ticket means its requirements have been resolved. It does not automatically mean the corresponding production feature has been implemented and deployed.
