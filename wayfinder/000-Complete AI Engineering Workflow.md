Let's expand the complete **Wayfinder → Spec → Tickets → Implementation** workflow, including the relationship between issues, prototypes, context, subagents, code review, and QA.

## 1. Complete AI Engineering Workflow

```text
┌──────────────────────────────────────────────────────────────┐
│                    FEATURE REQUIREMENT                       │
│                                                              │
│              Example: Build Notification System              │
└──────────────────────────────┬───────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐
│                       WAYFINDER MAP                           │
│                                                              │
│  Central engineering discovery and decision-making document │
│                                                              │
│  ┌────────────────────┐   ┌────────────────────┐              │
│  │ Issue 1            │   │ Issue 2            │              │
│  │ Notification Types │   │ Notification UI    │              │
│  └─────────┬──────────┘   └─────────┬──────────┘              │
│            │                       │                         │
│            ▼                       ▼                         │
│  ┌────────────────────┐   ┌────────────────────┐              │
│  │ Issue 3            │   │ Issue 4            │              │
│  │ Delivery System    │   │ User Preferences   │              │
│  └─────────┬──────────┘   └─────────┬──────────┘              │
│            │                       │                         │
│            ▼                       ▼                         │
│  ┌────────────────────┐   ┌────────────────────┐              │
│  │ Issue 5            │   │ Issue 6            │              │
│  │ Read/Unread Logic  │   │ Integration        │              │
│  └─────────┬──────────┘   └─────────┬──────────┘              │
│            │                       │                         │
│            └───────────┬───────────┘                         │
│                        ▼                                     │
│              DECISIONS + REASONING                            │
│              PROTOTYPES + REFERENCES                          │
│              TECHNICAL CONTEXT                                │
└──────────────────────────────┬───────────────────────────────┘
                               │
                               │ /to-spec
                               ▼
┌──────────────────────────────────────────────────────────────┐
│                     SPECIFICATION                             │
│                                                              │
│  One consolidated implementation specification              │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐    │
│  │ 1. Feature Overview                                  │    │
│  │ 2. Functional Requirements                           │    │
│  │ 3. Technical Requirements                             │    │
│  │ 4. Architecture Decisions                            │    │
│  │ 5. Data Models                                       │    │
│  │ 6. API Contracts                                     │    │
│  │ 7. UI Behaviour                                      │    │
│  │ 8. Error Handling                                    │    │
│  │ 9. Testing Requirements                              │    │
│  │ 10. References to Wayfinder Issues and Prototypes    │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                              │
│             Source of implementation truth                   │
└──────────────────────────────┬───────────────────────────────┘
                               │
                               │ /to-tickets
                               ▼
┌──────────────────────────────────────────────────────────────┐
│                  IMPLEMENTATION TICKETS                      │
│                                                              │
│              Specification broken into slices                │
│                                                              │
│  ┌──────────────────┐  ┌──────────────────┐                   │
│  │ Ticket 1         │  │ Ticket 2         │                   │
│  │ Notification API │  │ Notification UI  │                   │
│  └────────┬─────────┘  └────────┬─────────┘                   │
│           │                    │                             │
│           ▼                    ▼                             │
│  ┌──────────────────┐  ┌──────────────────┐                   │
│  │ Ticket 3         │  │ Ticket 4         │                   │
│  │ Preferences      │  │ Read/Unread      │                   │
│  └────────┬─────────┘  └────────┬─────────┘                   │
│           │                    │                             │
│           ▼                    ▼                             │
│  ┌──────────────────┐  ┌──────────────────┐                   │
│  │ Ticket 5         │  │ Ticket 6         │                   │
│  │ Knock Integration│  │ User Sync        │                   │
│  └──────────────────┘  └──────────────────┘                   │
│                                                              │
│  Each ticket references:                                     │
│    - Original specification                                  │
│    - Relevant Wayfinder issues                               │
│    - Relevant prototypes                                     │
└──────────────────────────────┬───────────────────────────────┘
                               │
                               │ Clear context
                               │
                               │ /implement-spec
                               ▼
┌──────────────────────────────────────────────────────────────┐
│                    MAIN ORCHESTRATOR                         │
│                                                              │
│  Reads specification, tickets and relevant context           │
│                                                              │
│  Responsibilities:                                           │
│    - Understand dependencies                                 │
│    - Assign implementation work                              │
│    - Coordinate subagents                                    │
│    - Review results                                          │
└──────────────────────────────┬───────────────────────────────┘
                               │
                 ┌─────────────┼─────────────┐
                 │             │             │
                 ▼             ▼             ▼
          ┌────────────┐ ┌────────────┐ ┌────────────┐
          │ SUBAGENT 1 │ │ SUBAGENT 2 │ │ SUBAGENT 3 │
          │            │ │            │ │            │
          │ Ticket 1   │ │ Ticket 2   │ │ Ticket 3   │
          │            │ │            │ │            │
          │ Backend   │ │ Frontend   │ │ Preferences│
          │ API       │ │ UI         │ │ Logic      │
          └─────┬──────┘ └─────┬──────┘ └─────┬──────┘
                │              │             │
                └──────────────┼─────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐
│                      CODE REVIEW                              │
│                                                              │
│  - Requirements verification                                 │
│  - Code quality                                              │
│  - Architecture compliance                                   │
│  - Test coverage                                             │
│  - Integration correctness                                   │
└──────────────────────────────┬───────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐
│                      INTEGRATION                              │
│                                                              │
│  Combine completed implementation slices                    │
│                                                              │
│  Backend + Frontend + Preferences + Knock                    │
└──────────────────────────────┬───────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐
│                         QA                                   │
│                                                              │
│  - Functional testing                                        │
│  - Integration testing                                       │
│  - Regression testing                                        │
│  - Verify against original Wayfinder decisions               │
└──────────────────────────────┬───────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐
│                    FEATURE SHIPPED                            │
│                                                              │
│                 In-App Notifications                         │
└──────────────────────────────────────────────────────────────┘
```

## 2. Understand the relationship between the artifacts

This is particularly important because these artifacts have different responsibilities.

```text
WAYFINDER MAP
     |
     | Contains multiple discovery issues
     |
     +---- Issue 1
     |       |
     |       +---- Research
     |       +---- Decisions
     |       +---- Alternatives
     |       +---- Prototype references
     |
     +---- Issue 2
     |       |
     |       +---- Research
     |       +---- Decisions
     |       +---- Alternatives
     |       +---- Prototype references
     |
     +---- Issue 3
             |
             +---- Research
             +---- Decisions
             +---- Alternatives
             +---- Prototype references
                     |
                     |
                     ▼
               /to-spec
                     |
                     ▼
              SPECIFICATION
                     |
                     |
                     ▼
              /to-tickets
                     |
          +----------+----------+
          |          |          |
          ▼          ▼          ▼
       Ticket 1   Ticket 2   Ticket 3
          |          |          |
          ▼          ▼          ▼
       Agent 1    Agent 2    Agent 3
          |          |          |
          +----------+----------+
                     |
                     ▼
              CODE REVIEW
                     |
                     ▼
                INTEGRATION
                     |
                     ▼
                    QA
                     |
                     ▼
                  RELEASE
```

## 3. How context flows through the system

There is another important concept here: **Context preservation and traceability.**

The implementation agent should not just receive a ticket in isolation.

It should have access to the relevant context.

```text
                  WAYFINDER MAP
                       |
                       |
                       ▼
                 SPECIFICATION
                       |
                       |
                       ▼
               IMPLEMENTATION TICKET
                       |
            ┌──────────┼──────────┐
            │          │          │
            ▼          ▼          ▼
         Original   Prototype   Technical
         Decisions  Reference   Context
            │          │          │
            └──────────┼──────────┘
                       |
                       ▼
                 IMPLEMENTATION
                       |
                       ▼
                   CODE REVIEW
```

This is why the instructor emphasizes linking tickets back to the Wayfinder map and prototypes.

It prevents the implementation agent from losing the reasoning behind the original decisions.

---

## 4. The three most important transformations

Think of the workflow as three transformations:

| Transformation | Command | What changes? |
|---|---|---|
| Discovery → Specification | `/to-spec` | Exploration becomes structured requirements. |
| Specification → Tickets | `/to-tickets` | Requirements become executable work units. |
| Tickets → Software | `/implement-spec` | Work units become actual code. |

**One important distinction:** The diagram represents the conceptual workflow described in the lesson. The exact number of issues, tickets, subagents, and whether they execute concurrently depends on the project and the generated implementation plan.

The central engineering principle is:

**Don't make the coding agent figure out what to build while it is coding. Make the decisions first, document them, decompose the work, and then let agents execute.**
