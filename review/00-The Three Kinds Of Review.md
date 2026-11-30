# The Three Kinds of Review — Detailed Explanation

This lesson introduces an important concept in building an **AI-powered Software Factory: Quality Control**.

Until now, we have focused on making AI agents:
- Understand requirements.
- Explore the codebase.
- Create specifications.
- Break specifications into implementation tickets.
- Implement tickets using subagents.

But there is a problem.

**How do we ensure that agents are producing good code rather than just producing more code?**

That's exactly what this lesson addresses.

The instructor introduces three types of review, which he calls the **Three Brakes**.

---

# 1. Understanding the Three Brakes

Imagine you are building a car.

You need:
- An accelerator to move faster.
- A steering wheel to control direction.
- Brakes to prevent accidents.

An AI software factory also needs these three brakes.

```text
                 SOFTWARE FACTORY
                        |
                        |
             Producing Code Faster
                        |
                        v
                QUALITY CONTROL
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
    AUTOMATED       AUTOMATED       HUMAN
      CHECKS         REVIEW         REVIEW
          |             |             |
          v             v             v
        CPU           AGENTS         YOU
```

Let's understand each one.

## 2. Automated Checks

**Driven by: CPU cycles**

Automated checks are deterministic mechanisms that verify whether your code satisfies predefined conditions.

Examples:

| Check | What it verifies |
|---|---|
| Unit Tests | Whether individual functions work correctly |
| Integration Tests | Whether multiple components work together |
| Type Checking | Whether variables and functions use correct types |
| Linting | Whether code follows coding standards |
| Build Check | Whether the application compiles successfully |
| Static Analysis | Whether the code contains potential problems |

### Example

Suppose an agent implements a payment calculation function.

```java
public double calculateTotal(double price, double tax) {
    return price + (price * tax);
}
```

You write a unit test:

```java
@Test
void shouldCalculateTotalWithTax() {
    double result = calculateTotal(100, 0.18);

    assertEquals(118.0, result);
}
```

Now imagine the agent accidentally changes the implementation:

```java
public double calculateTotal(double price, double tax) {
    return price - (price * tax);
}
```

The unit test immediately fails.

No AI agent is needed to identify this particular error.

The test provides a deterministic result.

### Why does the instructor emphasize CPU cycles?

Because automated checks don't consume LLM tokens.

Consider:

| Activity | Resource |
|---|---|
| Running unit tests | CPU |
| Running type checking | CPU |
| Running ESLint | CPU |
| Running integration tests | CPU |
| Asking an LLM to review code | Tokens |
| Asking an agent to investigate bugs | Tokens |

This leads to an important engineering principle:

**Use deterministic tools wherever possible instead of spending AI tokens on problems that traditional tools can solve.**

You can run automated checks repeatedly without paying for another LLM reasoning cycle.

---

# 3. Automated Review

**Driven by: AI Agents**

Automated review is different from automated checks.

Here, an AI agent examines the implementation and tries to identify problems.

For example:

An agent implements a notification system.

The implementation passes:
- Unit tests.
- Type checking.
- Linting.
- Build checks.

However, there might still be architectural problems.

For example:

1. The agent has duplicated business logic.
2. The implementation violates an existing architectural pattern.
3. The database query is inefficient.
4. The code introduces unnecessary dependencies.
5. Error handling is incomplete.
6. The implementation does not fully satisfy the specification.

Traditional automated checks might not detect these problems.

An AI reviewer can investigate them.

### Example: Automated review workflow

```text
                IMPLEMENTATION AGENT
                         |
                         v
                  Writes Java Code
                         |
                         v
                 Automated Checks
                         |
                  +------+------+
                  |             |
                 PASS          FAIL
                  |             |
                  v             v
             AI REVIEWER    Send Feedback
                  |          to Agent
                  v
          Examines Implementation
                  |
                  v
          Identifies Potential Issues
                  |
                  v
           Review Report Generated
                  |
                  v
             Human Review
```

### Connection with Wayfinder

Remember the `/code-review` skill we discussed earlier?

This is an example of automated review.

The instructor also mentions that `/implement-spec` uses automated review as part of its implementation workflow.

The important distinction:

- Automated checks verify predefined conditions.
- Automated review uses AI reasoning to investigate potential problems.

Automated review is not deterministic.

The same code reviewed twice by an LLM might produce different observations.

Therefore, you should not blindly trust an AI reviewer.

---

# 4. Human Review

**Driven by: You**

This is the final layer.

Even if:
- All unit tests pass.
- Type checking succeeds.
- The AI reviewer approves the implementation.

A human still needs to assess whether the implementation is actually acceptable.

Why?

Because humans understand business context, product requirements and architectural decisions that automated tools might not fully understand.

For example:

Imagine you asked an agent to implement a notification system.

The implementation works technically.

However, you notice:

- The notification experience is confusing.
- The architecture is unnecessarily complicated.
- The implementation doesn't align with your product direction.
- The agent solved the technical problem but misunderstood the business requirement.

This is where human judgement matters.

---

# 5. Comparing All Three Reviews

This is the most important table from the lesson.

| Dimension | Automated Checks | Automated Review | Human Review |
|---|---|---|---|
| Performed by | Tools | AI Agents | Developer |
| Cost | CPU cycles | LLM tokens | Human time |
| Deterministic | Yes | No | Variable |
| Unit tests | Yes | Can inspect | Can inspect |
| Type checking | Yes | Can inspect | Can inspect |
| Architectural review | Limited | Yes | Yes |
| Business logic understanding | Limited to assertions | Possible | Strong |
| Coding standards | Yes, predefined rules | Can assess | Can assess |
| Contextual judgement | Limited | Possible | Strong |

One important observation:

These three layers are complementary. None of them completely replaces the others.

---

# 6. How They Work Together in a Software Factory

Let's connect this lesson with the Wayfinder workflow we previously discussed.

Suppose you have:

- One Wayfinder map.
- Multiple issues.
- One specification.
- Multiple implementation tickets.
- Multiple subagents.

The complete workflow could look like this:

```text
                  WAYFINDER MAP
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
              IMPLEMENTATION TICKETS
                        |
             +----------+----------+
             |          |          |
             v          v          v
          Agent 1    Agent 2    Agent 3
             |          |          |
             v          v          v
          Ticket 1   Ticket 2   Ticket 3
             |          |          |
             +----------+----------+
                        |
                        v
                IMPLEMENTATION DONE
                        |
                        v
               AUTOMATED CHECKS
                        |
              +---------+---------+
              |                   |
             PASS                FAIL
              |                   |
              v                   v
        AUTOMATED REVIEW     FIX IMPLEMENTATION
              |
              v
         REVIEW REPORT
              |
              v
          HUMAN REVIEW
              |
        +-----+------+
        |            |
      APPROVE       REJECT
        |            |
        v            v
      MERGE       REWORK
```

This is how we gradually transform individual AI coding agents into a controlled software production system.

---

# 7. The Most Important Concept: Reduce Human Review Over Time

There is an interesting statement in the lesson:

> We are then going to use human review to improve our automated review. In theory, the automated review can start doing more, and the human review can start doing less.

This is an important concept.

Let's understand it through an example.

### Stage 1: Initially

You implement a feature using an AI agent.

You manually inspect almost everything.

```text
Automated Checks:    20%
Automated Review:    10%
Human Review:        70%
```

These percentages are illustrative, not measurements from the lesson.

### Stage 2: Improve automated review

You notice that you repeatedly identify the same problems:

- Missing error handling.
- Incorrect database transaction boundaries.
- Duplicate code.
- Missing null checks.

You improve your AI review instructions to detect these issues.

```text
Automated Checks:    30%
Automated Review:    40%
Human Review:        30%
```

### Stage 3: Mature Software Factory

Your automated checks become comprehensive.

Your automated reviewer becomes better at identifying architectural and implementation problems.

You can now concentrate on important decisions rather than inspecting every line.

```text
Automated Checks:    35%
Automated Review:    45%
Human Review:        20%
```

Again, these are conceptual examples.

**The objective is not to eliminate human review. It is to make human review more valuable.**

---

# 8. New Engineering Principles to Remember

I would extract these five principles from this lesson.

| # | Principle | Explanation |
|---|---|---|
| 1 | Quality before speed | Increasing agent productivity without quality control creates a slop cannon. |
| 2 | Prefer deterministic validation | Use tests, linters and type checking wherever possible. |
| 3 | Use agents for reasoning | Use AI reviewers for architectural and contextual problems. |
| 4 | Keep humans in control | Humans make the final judgement on important changes. |
| 5 | Improve the review system | Use human feedback to continuously improve automated review. |

## 9. What You Should Take Away for Your Wayfinder Learning

Connect this lesson with the previous lessons:

| Previous concept | Responsibility |
|---|---|
| Grill | Investigate and understand a problem |
| Wayfinder | Organize multiple related problems and create a map |
| `/to-spec` | Convert the map into a specification |
| `/to-tickets` | Break the specification into implementation tickets |
| `/implement-spec` | Implement the specification using agents |
| `/code-review` | Review implementation using an AI agent |
| Automated checks | Validate implementation deterministically |
| Human review | Make the final engineering judgement |

One distinction worth remembering: `/code-review` is an example of automated review, not an automated check.

---

## 10. My Final Understanding of This Lesson

The instructor is gradually teaching us to build an autonomous software engineering system.

But autonomy doesn't mean allowing agents to write unlimited code without supervision.

It means establishing a production pipeline where:

1. Agents understand what needs to be built.
2. Agents plan and implement the work.
3. Automated checks catch deterministic errors.
4. AI reviewers catch more complex implementation problems.
5. Humans inspect important decisions and provide feedback.
6. The review system improves continuously.

**The ultimate goal is to increase software production capacity without sacrificing software quality.**

That's the central message of *The Three Kinds of Review*.
