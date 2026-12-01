# Making Bad Code (Nearly) Impossible — Complete Explanation

This lesson introduces one of the most important concepts in AI-assisted software engineering: **don't rely on an AI agent to judge whether its own code is good. Build an environment where bad code gets caught automatically.**

The central idea is to improve the agent's feedback loop using two things:

1. Automated checks.
2. High-quality data sources.

Let's break it down.

---

# 1. The Three Layers of Code Review

The lesson starts by revisiting the three layers of protection (brakes) in a software factory.

Think of an AI agent as a developer who can write code extremely quickly but doesn't always make good decisions.

We need three layers to control the quality of its output.

### Layer 1: Automated Checks

These are deterministic checks performed by tools.

Examples:

| Check | What it verifies |
|---|---|
| TypeScript compiler | Type correctness |
| ESLint | Coding standards |
| Prettier | Formatting |
| Unit tests | Individual functions behave correctly |
| Integration tests | Components work together |
| Architecture tests | Module boundaries are respected |
| Dependency checks | No forbidden dependencies |
| Build checks | Application builds successfully |

**Example:**

Suppose an AI agent writes:

```typescript
function calculateTotal(price: number, quantity: number) {
  return price * quantity;
}

const total = calculateTotal("100", 5);
```

The TypeScript compiler catches the error because `"100"` is a string, whereas the function expects a number.

The agent cannot simply claim that its implementation is correct.

The compiler provides objective feedback.

### Layer 2: Automated Review

Automated review uses another AI agent or an AI-based reviewer to inspect the implementation.

It can identify problems such as:

- Poor architecture.
- Unnecessary complexity.
- Missing error handling.
- Potential security vulnerabilities.
- Incorrect business logic.
- Poor separation of responsibilities.

Example:

An agent creates a 500-line service class that handles:
- Database queries.
- Business logic.
- API requests.
- Logging.
- Error handling.

Automated review might flag that the class has too many responsibilities.

Unlike automated checks, automated review involves judgement and can be nondeterministic.

### Layer 3: Human Review

A human developer reviews the final implementation.

Humans should focus on decisions that require deeper understanding:

- Does the implementation solve the actual business problem?
- Is the architecture appropriate?
- Are the trade-offs acceptable?
- Is the implementation maintainable?
- Are there any important requirements that were misunderstood?

### Comparison

| Layer | Performed by | Primary responsibility |
|---|---|---|
| Automated checks | Tools | Catch objective violations |
| Automated review | AI reviewer | Identify potential design and implementation problems |
| Human review | Developer | Validate correctness, intent and architectural decisions |

**Important learning:** These three layers complement each other. None should completely replace the others.

---

# 2. What Are Automated Checks?

Automated checks are predefined rules that execute against the codebase.

They help catch problems before the implementation reaches automated review.

Consider this example.

You ask an AI coding agent:

"Create a payment processing module."

The agent creates:

```text
src/
  payment/
    payment.service.ts
    payment.controller.ts
    payment.repository.ts
```

Everything looks reasonable.

However, suppose the architecture requires:

- Controllers must not directly access the database.
- Services must not import infrastructure implementations.
- Repositories must be accessed through defined interfaces.

The agent accidentally introduces:

```typescript
// payment.controller.ts

import { DatabaseRepository } from "../database/database.repository";
```

The implementation might compile and pass unit tests.

But it violates your architectural rules.

An automated architecture check can detect this violation.

This is the important distinction:

**Automated checks should verify not only whether code works, but also whether it follows the rules of your architecture.**

---

# 3. The Two Components of This Section

The instructor divides the entire section into two concepts.

## A. Automated Checks

These provide feedback by detecting violations.

Examples:

- Type checking.
- Unit testing.
- Integration testing.
- Linting.
- Architecture validation.
- Security scanning.
- Dependency validation.

The agent receives feedback when a check fails.

For example:

```text
Agent writes code
      |
      v
Run automated checks
      |
      v
TypeScript compilation fails
      |
      v
Error returned to agent
      |
      v
Agent fixes the code
      |
      v
Run checks again
      |
      v
All checks pass
```

This creates an automated feedback loop.

## B. Data Sources

This is a particularly interesting concept.

The instructor says:

> Most people don't give their agent enough information to verify its own work.

Think about it.

Suppose you ask an AI agent:

"Implement the refund functionality."

The agent writes code based on its understanding.

But how does it know:

- What is the refund policy?
- What happens when a refund is partially completed?
- What is the maximum refundable amount?
- What happens when a transaction is already refunded?
- What are the expected API responses?
- What are the database constraints?

Without this information, the agent is guessing.

It might produce code that compiles and passes basic tests but implements the wrong business behaviour.

### What are data sources?

Data sources are reliable information provided to the agent so it can understand and verify its implementation.

Examples:

| Data source | Information provided |
|---|---|
| Product requirements | Expected business behaviour |
| API documentation | API contracts and expected responses |
| Database schema | Tables, relationships and constraints |
| Architecture documentation | Architectural decisions |
| Existing codebase | Existing implementation patterns |
| Test cases | Expected input/output behaviour |
| ADRs | Previously agreed architectural decisions |
| Domain documentation | Business rules and terminology |

### Practical example

Suppose you're implementing a DocuSign event-processing system.

Your agent needs to understand:

1. How DocuSign sends events.
2. What the event payload looks like.
3. How Azure Service Bus processes messages.
4. What happens when message processing fails.
5. How duplicate events are handled.
6. How correlation IDs are propagated.
7. What constitutes successful event consumption.

If you provide only the task description, the agent might implement an incomplete solution.

But if you provide:

- DocuSign Connect documentation.
- Your event payload examples.
- Azure Service Bus configuration.
- Existing architecture diagrams.
- Retry and dead-letter policies.
- Integration test cases.

The agent has much better information to work with.

**The quality of the agent's implementation depends heavily on the quality of information available to it.**

---

# 4. Understanding the Feedback Loop

This is the most important concept in this lesson.

A feedback loop means:

1. Agent performs an action.
2. The environment evaluates the result.
3. The environment provides feedback.
4. Agent uses that feedback to improve.
5. The process repeats.

There are two ways to improve this feedback loop.

| Mechanism | How it improves feedback |
|---|---|
| Automated checks | Tells the agent what is wrong |
| Data sources | Gives the agent information about what is correct |

Consider this example:

### Without automated checks and data sources

```text
Developer gives task
       |
       v
AI writes code
       |
       v
AI says implementation is complete
       |
       v
Developer discovers problems
```

### With automated checks and data sources

```text
Developer gives task
       |
       v
Agent reads requirements
       |
       v
Agent understands architecture
       |
       v
Agent implements functionality
       |
       v
Automated checks execute
       |
       v
Failures returned to agent
       |
       v
Agent fixes implementation
       |
       v
Checks pass
       |
       v
Automated review
       |
       v
Human review
```

The second workflow significantly reduces the possibility of poor-quality code reaching production.

---

# 5. Connection With Your Previous Lessons

This lesson connects several concepts you've already studied.

| Previous lesson | Connection to this lesson |
|---|---|
| Making Legacy Code Testable | Extracting dependencies makes automated testing possible |
| Seams and Adapters | Creating boundaries makes components independently verifiable |
| Searching for Shallow Modules | Identifying architectural weaknesses before implementing changes |
| Enforcing Module Boundaries | Automatically preventing forbidden dependencies |
| Improving Codebase Architecture | Improving the overall structure of the codebase |
| Implementing Specifications | Giving agents clear requirements against which to verify implementations |
| Summarize Map Workflow | Understanding the codebase before making changes |

There is a particularly important connection with **Enforcing Module Boundaries**.

Remember the `dependency-cruiser` example?

You introduced rules that prevent unwanted dependencies between modules.

For example:

```text
instructor-analytics/
    |
    v
application/
    |
    v
infrastructure/
```

Suppose someone introduces an unwanted dependency:

```typescript
// instructor-analytics imports an unrelated module

import { UserService } from "../../users/user.service";
```

Instead of asking an AI reviewer to determine whether this dependency is acceptable, you can configure dependency-cruiser to enforce the architectural boundary.

Now the architecture itself becomes executable.

This is a powerful form of automated checking.

---

# 6. The Most Important Engineering Principle

The biggest takeaway from this lesson is:

**Don't depend on an AI agent's intelligence when you can enforce a rule deterministically.**

For example:

| Requirement | Better approach |
|---|---|
| Code must compile | TypeScript compiler |
| Code must follow formatting | Prettier |
| No circular dependencies | Dependency analysis |
| Modules must respect boundaries | dependency-cruiser |
| Business logic must work | Automated tests |
| API must follow a contract | Contract testing |
| Database migrations must be valid | Migration checks |
| Implementation must follow business requirements | Specifications and test cases |

Why?

Because an AI agent is probabilistic. It might make different decisions for the same prompt.

A deterministic check, however, evaluates the same condition consistently.

This connects directly to the earlier lesson about nondeterminism.

---

# 7. New Concepts to Add to Your Engineering Knowledge

I would extract these five principles from this lesson:

**1. Executable Architecture**

Architecture should not exist only in documentation. Important architectural rules should be enforced through automated checks.

**2. Specification-Driven Development**

Give agents explicit requirements and acceptance criteria so they can verify whether the implementation satisfies the intended behaviour.

**3. Deterministic Feedback**

Prefer compiler errors, test failures and architecture violations over subjective AI judgement whenever possible.

**4. Context Engineering Through Data Sources**

Give agents access to relevant documentation, schemas, existing implementations, API contracts and business rules.

**5. Continuous Verification**

Verification should happen throughout implementation, not just after the agent finishes writing code.

---

# 8. Quiz Answers

**Question 1: What do automated checks and data sources have in common?**

Correct answer: **A. Both improve the agent's feedback loop.**

- Automated checks identify problems.
- Data sources provide information needed to identify and correct problems.

**Question 2: Your agent's work keeps passing its checks but turning out wrong in ways it could have spotted. What is it most likely missing?**

Correct answer: **A. Enough information to verify its own work.**

The checks might be functioning correctly, but they cannot verify requirements they don't know about.

For example, a test can confirm that a refund function returns a successful response. But without the actual refund policy, it cannot establish whether the refund amount is correct.

---

## 9. My Recommended Mental Model

Remember this simple formula:

**Reliable AI Software Engineering =**

1. Good requirements.
2. Good architectural boundaries.
3. High-quality data sources.
4. Deterministic automated checks.
5. Automated review.
6. Human review.

The goal isn't to make AI agents smarter at detecting every possible mistake.

The goal is to create an engineering environment in which mistakes become difficult to introduce and easy to detect.

**One sentence to remember from this lesson:**

> Don't just instruct an AI agent to write good code. Build an environment that continuously verifies whether the code it writes is actually good.

This is the foundation of reliable agentic software engineering.
