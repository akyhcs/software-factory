# A Language For Good Codebases — Complete Explanation

This lesson from the AI Coding Crash Course explains an important concept:

**How should we design a codebase so that AI agents naturally write better code, better tests, and make fewer mistakes?**

The central argument is:

> Don't try to make the agent smarter through more instructions. Design the codebase so that making mistakes becomes difficult or impossible.

The lesson introduces several important software architecture concepts:

1. Tautological Tests
2. Modules
3. Interfaces
4. Implementations
5. Depth
6. Shallow vs Deep Modules
7. Leverage
8. Locality
9. Hiding Implementation Details
10. How Codebase Design Improves Testing

Let's understand each concept with practical examples.

---

# 1. Should AI Agents Write Tests?

The lesson starts with an interesting question.

**Should we allow AI agents to write tests?**

Some developers argue that AI agents frequently generate bad tests. Therefore, perhaps we should prevent agents from writing tests.

The author disagrees.

He believes the problem isn't necessarily the agent.

The problem is how the codebase is designed.

To understand this, let's examine the first example.

## Tautological Tests

A tautology is a statement that essentially repeats something that is already known.

Consider this code:

```typescript
const MAX_RETRIES = 3;

it("retries three times", () => {
  assert.equal(MAX_RETRIES, 3);
});
```

What is happening here?

We have a constant:

```typescript
const MAX_RETRIES = 3;
```

And the test checks:

```typescript
assert.equal(MAX_RETRIES, 3);
```

The test simply checks whether the constant equals 3.

But does it actually verify that the application retries an operation three times?

**No.**

It only verifies that the constant contains the value 3.

Imagine the actual implementation looks like this:

```typescript
async function fetchData() {
  // Retry implementation
}
```

A meaningful test should verify the behavior of `fetchData()`.

For example:

- Does it retry when an API request fails?
- Does it stop after three attempts?
- Does it return successfully when a retry works?
- Does it throw an error after all attempts fail?

These are behavioral tests.

The original test is a structural test because it checks an internal implementation detail rather than actual application behavior.

### Why does this happen with AI agents?

AI agents inspect the codebase and identify things they can easily test.

If internal constants and implementation details are exposed, agents may generate tests around those details.

The author calls these tautological tests.

**Lesson:** We should design the codebase so that internal implementation details are hidden and tests focus on actual behavior.

Source: Pasted text(20261201-131429).txt

---

# 2. Blame the Codebase, Not the Agent

This is one of the most important ideas in the lesson.

Imagine an AI agent repeatedly generates bad tests.

You have two possible approaches.

### Approach A: Blame the agent

You give it instructions:

```text
Don't write tests for constants.

Don't write tests for implementation details.

Only write behavioral tests.
```

This might improve the agent's behavior, but it doesn't solve the underlying architectural problem.

The constants are still exposed.

The agent can still access them and generate bad tests.

### Approach B: Fix the codebase

Instead, redesign the codebase.

Hide internal constants and implementation details behind a well-designed interface.

Now the agent cannot directly access those internal details through the module's public interface.

It must interact with the module through its exposed behavior.

This makes writing meaningful tests much more natural.

**The principle:**

Make bad tests impossible through architecture rather than relying entirely on prompt instructions.

---

# 3. The Codebase Design Skill

The lesson introduces a skill:

```text
/codebase-design
```

Its purpose is to establish a common vocabulary for discussing codebase architecture.

Why is this necessary?

Because AI agents sometimes mix different architectural approaches.

For example, during one conversation, an agent might suggest:

- Hexagonal Architecture
- Domain-Driven Design (DDD)
- Clean Architecture
- Other architectural patterns

The next conversation might use completely different terminology.

The `/codebase-design` skill establishes a consistent set of concepts.

The glossary contains eight important terms:

| Term | Meaning |
|---|---|
| Module | A unit of code with an interface and implementation |
| Interface | What callers need to know to use a module |
| Implementation | The internal code that makes the module work |
| Depth | How much functionality a module provides relative to its interface |
| Seam | A boundary where different implementations can be connected |
| Adapter | Something that connects one interface to another |
| Leverage | The benefit callers get from using deep modules |
| Locality | The benefit maintainers get from deep modules |

This particular lesson focuses primarily on the first five concepts in the following sequence:

**Module → Interface → Implementation → Depth → Leverage → Locality**

Let's understand them.

---

# 4. Module, Interface and Implementation

Almost every codebase is divided into smaller components.

For example, consider an application with these components:

```text
APPLICATION
    |
    |--- Authentication Module
    |
    |--- Payment Module
    |
    |--- Notification Module
    |
    |--- User Module
    |
    |--- Database Module
```

Each component is a module.

The lesson defines a module as:

**Anything that has an interface and an implementation.**

Every module has two important parts.

## A. Interface

The interface is everything a caller needs to know to use a module correctly.

For example:

```typescript
JSON.parse('{"name":"John"}');
```

To use `JSON.parse()`, you need to know:

1. It accepts JSON text.
2. It converts valid JSON into a JavaScript value.
3. It throws an error when the JSON is invalid.

That's its interface from the caller's perspective.

You don't need to know how JavaScript internally parses JSON.

## B. Implementation

The implementation is the internal code that makes the module work.

For `JSON.parse()`, the implementation handles things such as:

- Tokenizing
- String escapes
- Surrogate pairs
- Number formats
- Error positions
- Reviver callbacks

All these operations happen internally.

You don't need to understand them to use `JSON.parse()`.

### Visual representation

```text
                 CALLER
                    |
                    |
                    v
          +---------------------+
          |      MODULE         |
          |                     |
          |     INTERFACE       |
          |                     |
          |  JSON.parse(input)  |
          |---------------------|
          |                     |
          |   IMPLEMENTATION    |
          |                     |
          |   Tokenizing        |
          |   String escapes    |
          |   Number parsing    |
          |   Error handling    |
          |   Reviver callbacks |
          |                     |
          +---------------------+
```

The caller interacts with the interface.

The implementation remains hidden.

This separation is fundamental to good software architecture.

---

# 5. Depth — The Most Important Concept

Now we reach the central concept of the lesson.

**Depth measures how much functionality a module provides compared to how much interface the caller needs to understand.**

The author uses John Ousterhout's definition:

Depth is the amount of behavior a caller can exercise per unit of interface they have to learn.

Let's understand this through an example.

Imagine you want to pull the latest changes from Git.

You need to perform three operations:

1. Check whether the directory is a Git repository.
2. Fetch the latest changes.
3. Merge the changes.

There are two ways to design this functionality.

---

# 6. Shallow Modules

Consider this implementation:

```typescript
// shallow-git.ts

import { execSync } from "node:child_process";

const git = (command: string) =>
  execSync(`git ${command}`);

export const shallowGit = {
  ensureIsGitRepo: () => git("rev-parse"),

  fetch: () => git("fetch"),

  merge: () => git("merge"),
};
```

Here, the module exposes three separate functions.

The caller must understand all three functions.

The caller also needs to understand the correct execution order.

For example:

```typescript
function shallowCaller() {

  shallowGit.ensureIsGitRepo();

  shallowGit.fetch();

  shallowGit.merge();

}
```

The caller must remember:

```text
Step 1: ensureIsGitRepo()
Step 2: fetch()
Step 3: merge()
```

What happens if another developer writes:

```typescript
function anotherCaller() {

  shallowGit.merge();

  shallowGit.fetch();

  shallowGit.ensureIsGitRepo();

}
```

The sequence is incorrect.

The module doesn't enforce the correct workflow.

Every caller must understand the internal process.

### Architecture

```text
                  CALLERS
                     |
          +----------+----------+
          |          |          |
          v          v          v

       Caller 1   Caller 2   Caller 3
          |          |          |
          v          v          v

    ensureRepo  ensureRepo  ensureRepo
          |          |          |
        fetch      fetch      fetch
          |          |          |
        merge      merge      merge
          |          |          |
          +----------+----------+
                     |
                     v
                GIT COMMANDS
```

Problems:

- Every caller needs to understand multiple functions.
- Every caller must follow the correct sequence.
- The same workflow is repeated in multiple places.
- A change to the workflow might require updating multiple callers.
- The agent may test individual functions without testing the complete workflow.

This is called a **shallow module**.

Why shallow?

Because the module exposes several low-level operations but doesn't provide much higher-level functionality.

---

# 7. Deep Modules

Now let's redesign the same module.

Instead of exposing three functions, expose only one function.

```typescript
// deep-git.ts

import { execSync } from "node:child_process";

const git = (command: string) =>
  execSync(`git ${command}`);

export const deepGit = {

  pull: () => {

    git("rev-parse");

    git("fetch");

    git("merge");

  }

};
```

Now the caller only needs to execute:

```typescript
function deepCaller() {

  deepGit.pull();

}
```

That's it!

The caller doesn't need to know:

- How to check whether the repository is valid.
- How to fetch changes.
- How to merge changes.
- What order the operations should follow.

All those responsibilities are encapsulated inside `pull()`.

### Architecture

```text
                  CALLERS
                     |
          +----------+----------+
          |          |          |
          v          v          v

       Caller 1   Caller 2   Caller 3
          |          |          |
          v          v          v

        pull()     pull()     pull()
          |          |          |
          +----------+----------+
                     |
                     v
              +--------------+
              |  DEEP MODULE |
              |              |
              | 1. Validate  |
              | 2. Fetch     |
              | 3. Merge     |
              |              |
              +--------------+
                     |
                     v
                GIT COMMANDS
```

Now the module handles the complete workflow.

The caller only needs to know one function.

This is a deep module.

### Shallow vs Deep

| Aspect | Shallow Module | Deep Module |
|---|---|---|
| Interface | Multiple functions | One higher-level function |
| Caller knowledge | More | Less |
| Workflow | Managed by caller | Managed internally |
| Repeated logic | More likely | Reduced |
| Error-prone ordering | More likely | Centralized |
| Testing | Individual functions may dominate | Complete workflow becomes natural |

**Important:** Deep doesn't simply mean fewer lines of code or fewer functions.

It means providing more useful behavior through a simpler interface.

---

# 8. Leverage — What Callers Get

Now that we understand deep modules, let's understand leverage.

The author defines leverage as the benefit a caller gets by using a deep module.

Consider these two approaches.

### Without leverage

```typescript
function processGit() {

  shallowGit.ensureIsGitRepo();

  shallowGit.fetch();

  shallowGit.merge();

}
```

The caller must coordinate three operations.

### With leverage

```typescript
function processGit() {

  deepGit.pull();

}
```

The caller gets the complete functionality through one function.

This is leverage.

The caller gets more functionality while learning less about the implementation.

### Why does leverage matter?

Imagine your application has 12 different places where Git operations are required.

With shallow modules:

```text
12 CALLERS

Each caller must understand:

1. Validate repository
2. Fetch
3. Merge
```

With deep modules:

```text
12 CALLERS

Each caller only needs:

pull()
```

The more frequently a module is used, the more valuable this becomes.

**Remember: Leverage is what callers get from deep modules.**

---

# 9. Locality — What Maintainers Get

Leverage is the benefit for callers.

Locality is the benefit for maintainers.

Let's understand this using the same Git example.

Suppose the application currently uses:

```text
ensureIsGitRepo()
fetch()
merge()
```

Now the team wants to change the Git pull workflow.

Perhaps they want to introduce an additional validation step before merging.

With shallow modules, the workflow might be duplicated across 12 callers.

You may need to modify 12 different places.

But with a deep module:

```typescript
export const deepGit = {

  pull: () => {

    git("rev-parse");

    git("fetch");

    // New validation logic

    git("merge");

  }

};
```

You change the implementation in one place.

Every caller automatically benefits.

### Architecture

```text
                12 CALLERS
                    |
                    |
                    v
                 pull()
                    |
                    v
          +-------------------+
          |   DEEP MODULE     |
          |                   |
          |   Git validation  |
          |   Fetch           |
          |   New validation  |
          |   Merge           |
          |                   |
          +-------------------+
                    |
                    v
               GIT COMMANDS
```

The workflow is centralized.

You modify it once.

Every caller gets the updated behavior.

This is locality.

### Leverage vs Locality

| Concept | Who benefits? | Benefit |
|---|---|---|
| Leverage | Callers | More functionality through a smaller interface |
| Locality | Maintainers | Changes and fixes happen in one place |
| Depth | Both | Creates the conditions for leverage and locality |

This distinction is particularly important for AI-assisted development.

An agent can understand the interface without understanding every implementation detail.

When something needs to change, it can navigate to the relevant module.

---

# 10. Forgetting the Implementation

This section introduces another important idea.

When you use a well-designed deep module, you don't need to remember its internal implementation.

Consider:

```typescript
deepGit.pull();
```

When calling this function, you don't need to remember:

```text
1. Validate Git repository.
2. Fetch changes.
3. Merge changes.
4. Handle internal execution details.
```

You only need to remember:

```typescript
deepGit.pull();
```

The implementation is hidden.

The interface tells you everything you need to know.

### Applying this to an entire codebase

Imagine your application has:

```text
APPLICATION
    |
    |--- Authentication Module
    |--- Payment Module
    |--- Notification Module
    |--- User Module
    |--- Git Module
    |--- Database Module
```

If every module has a well-designed interface, you don't need to understand every internal implementation simultaneously.

You only need to understand:

- What each module does.
- What its interface exposes.
- How to use that interface correctly.

When you work inside a particular module, you need to understand its implementation.

Once you're done, you can return to using its interface.

This reduces the amount of information you need to keep in your head.

The same benefit applies to AI agents.

They can work with smaller, clearer interfaces rather than constantly navigating complex implementation details.

---

# 11. Bringing Everything Back to Testing

Now the author connects deep modules to the original question:

**How does codebase design improve AI-generated tests?**

Let's compare both approaches.

## Scenario A: Shallow Module

Suppose the module exposes:

```typescript
shallowGit.ensureIsGitRepo();

shallowGit.fetch();

shallowGit.merge();
```

An agent might write:

```typescript
test("ensureIsGitRepo works", () => {
  // Test individual function
});

test("fetch works", () => {
  // Test individual function
});

test("merge works", () => {
  // Test individual function
});
```

These tests verify the individual functions.

But do they verify that the complete workflow works?

Not necessarily.

Consider this possibility:

```text
ensureIsGitRepo() works
          |
          v
fetch() works
          |
          v
merge() works
```

All three individual functions might work independently.

But perhaps the output or state produced by `fetch()` isn't handled correctly by `merge()`.

The integration could still fail.

The agent may never discover this if it only tests individual functions.

## Scenario B: Deep Module

Now suppose the module exposes only:

```typescript
deepGit.pull();
```

The agent must interact with the exposed functionality.

A meaningful test would be:

```typescript
test("pull fetches and merges changes", () => {

  deepGit.pull();

  // Verify the complete pull workflow

});
```

Now the test focuses on the actual behavior exposed to callers.

The test can verify the complete workflow rather than only individual internal operations.

**This is the important connection:**

A deep module encourages higher-leverage tests because the interface exposes meaningful behavior rather than multiple low-level implementation steps.

---

# 12. Leverage Works Two Ways

The lesson says that leverage works in two directions.

### First: Application Code

Deep modules make application code easier to write.

Instead of coordinating multiple low-level operations, callers use a single higher-level interface.

### Second: Tests

Deep modules make tests more meaningful.

Instead of testing multiple exposed implementation details, tests focus on the behavior provided by the module.

The overall benefits are:

| Benefit | Explanation |
|---|---|
| Better interfaces | Agents can understand modules quickly |
| Better tests | Tests cover meaningful application behavior |
| Higher leverage | One function provides more functionality |
| Higher locality | Changes are concentrated in one place |
| Easier maintenance | Less duplicated workflow |
| Lower cognitive load | Developers and agents remember fewer implementation details |

---

# 13. Making Bad Tests Impossible

Let's return to our original example.

```typescript
const MAX_RETRIES = 3;
```

The agent writes:

```typescript
assert.equal(MAX_RETRIES, 3);
```

Why was this possible?

Because the internal constant was exposed.

The lesson suggests hiding it inside a deep module.

For example:

```typescript
const MAX_RETRIES = 3;

export async function fetchWithRetry() {

  // Internal retry implementation

}
```

Now callers interact with:

```typescript
await fetchWithRetry();
```

They don't need to know about `MAX_RETRIES`.

The test should focus on behavior:

```typescript
test("retries failed requests up to the configured limit", async () => {

  // Mock request failures.

  // Execute fetchWithRetry().

  // Verify the number of attempts.

});
```

The important difference:

| Bad approach | Better approach |
|---|---|
| Test `MAX_RETRIES === 3` | Test actual retry behavior |
| Expose internal constants | Hide internal constants |
| Test implementation structure | Test observable behavior |
| Depend on prompt instructions | Depend on good architecture |

One important clarification: hiding a constant doesn't automatically guarantee good tests. The test still needs meaningful assertions about observable behavior.

The architectural change makes the bad test less accessible and encourages the right kind of testing.

---

# 14. Complete Architecture Diagram

Here is how all the concepts from this lesson connect.

```text
                   AI AGENT
                       |
                       |
                       v
             WORKS WITH CODEBASE
                       |
                       v
          +--------------------------+
          |      CODEBASE DESIGN     |
          +--------------------------+
                       |
                       v
                 DEEP MODULES
                       |
          +------------+------------+
          |                         |
          v                         v
       INTERFACE              IMPLEMENTATION
          |                         |
          |                         |
          v                         v
   Simple functions          Internal complexity
   Clear contracts           Hidden logic
   Less knowledge             More functionality
          |                         |
          +------------+------------+
                       |
                       v
                    DEPTH
                       |
             +---------+---------+
             |                   |
             v                   v
          LEVERAGE            LOCALITY
             |                   |
             v                   v
        Benefits callers    Benefits maintainers
             |                   |
             v                   v
       Less coordination    Changes in one place
             |                   |
             +---------+---------+
                       |
                       v
                BETTER TESTING
                       |
                       v
             Behavioral test flows
                       |
                       v
              FEWER BAD TESTS
                       |
                       v
             EASIER CODEBASE
                       |
                       v
             BETTER AI AGENTS
```

---

# 15. How This Applies to Real-World Backend Development

Let's take a practical example from a backend application.

Suppose you're building a payment-processing system.

You have to:

1. Validate the payment request.
2. Check the user's account.
3. Check available balance.
4. Deduct the amount.
5. Create a transaction record.
6. Send a notification.

### Shallow design

You expose individual operations:

```java
paymentService.validateRequest();

accountService.checkAccount();

balanceService.checkBalance();

balanceService.deductAmount();

transactionService.createTransaction();

notificationService.sendNotification();
```

Every caller must understand the correct sequence.

Imagine five different services need to process payments.

All five might implement the workflow differently.

This increases the risk of bugs.

### Deep design

Instead, expose one higher-level operation:

```java
paymentService.processPayment(request);
```

Internally:

```java
public PaymentResponse processPayment(
    PaymentRequest request
) {

    validateRequest(request);

    checkAccount(request);

    checkBalance(request);

    deductAmount(request);

    createTransaction(request);

    sendNotification(request);

    return PaymentResponse.success();

}
```

Now the caller only needs to know:

```java
paymentService.processPayment(request);
```

The internal workflow is hidden.

### Result

```text
                CALLER 1
                   |
                CALLER 2
                   |
                CALLER 3
                   |
                CALLER 4
                   |
                   v
       paymentService.processPayment()
                   |
                   v
        +--------------------------+
        |   PAYMENT IMPLEMENTATION |
        |                          |
        | 1. Validate request      |
        | 2. Check account         |
        | 3. Check balance         |
        | 4. Deduct amount         |
        | 5. Create transaction   |
        | 6. Send notification     |
        |                          |
        +--------------------------+
                   |
                   v
                DATABASE
```

This is an example of a deeper module.

**One important engineering consideration:** In real payment systems, these operations also need transaction management, idempotency, failure handling, and appropriate handling of external notifications. A single method alone doesn't guarantee those properties.

---

# 16. The Three Most Important Takeaways

If you remember only three things from this lesson, remember these:

### 1. Don't blame the AI agent for everything.

If an agent repeatedly makes the same architectural or testing mistake, investigate whether the codebase encourages that mistake.

### 2. Prefer deep modules over shallow modules.

A deep module provides substantial functionality through a simple interface.

The caller shouldn't need to understand the internal workflow.

### 3. Design for leverage and locality.

- Leverage: Callers get more functionality with less knowledge.
- Locality: Maintainers can change functionality in one place.

Both make codebases easier for AI agents and humans to work with.

---

# 17. Test Your Understanding

The original lesson contains three quiz questions. Let's work through them.

**Question 1:**

Your Git module exports:

```typescript
ensureIsGitRepo()
fetch()
merge()
```

The agent keeps writing one test per function.

Which change most directly encourages testing the real workflow?

A. Tell the agent to write integration tests.

B. Combine the three functions into one `pull()` function.

C. Stop the agent from writing tests.

D. Rename the three functions.

**Correct answer: B.**

Why?

Because the module exposes one higher-level operation. The agent is encouraged to test the complete workflow.

---

**Question 2:**

You have a `pull()` function.

The Git workflow changes, and you modify the implementation in one place. All callers automatically benefit.

Which concept describes this?

A. Leverage

B. Depth

C. Locality

D. Seam

**Correct answer: C — Locality.**

Why?

Locality is the benefit maintainers receive from deep modules. Changes are concentrated in one place.

---

**Question 3:**

An agent writes:

```typescript
assert.equal(MAX_RETRIES, 3);
```

You want to prevent similar tests.

What should you do?

A. Forbid the agent from writing tests.

B. Delete the test.

C. Hide the constant inside a deep module.

D. Rename the constant.

**Correct answer: C.**

Why?

The underlying issue is that the codebase exposes an implementation detail. Hiding it behind a meaningful interface encourages behavioral testing.

---

# 18. Connection to the Previous AI Coding Lessons

There is a bigger idea emerging across the lessons you've been studying.

| Lesson | Main responsibility |
|---|---|
| Wayfinder | Understand the problem and explore the codebase |
| To-Spec | Convert the solution into a specification |
| To-Tickets | Break the specification into implementation tasks |
| Implement-Spec | Delegate implementation to subagents |
| Code Review | Review the generated implementation |
| PR Skill | Prepare and manage pull requests |
| Retro | Learn from mistakes and improve coding standards |
| Codebase Design | Improve architecture so agents naturally produce better code |

Notice something interesting.

Most of the earlier lessons improve the **workflow around the agent**.

This lesson improves the **environment in which the agent operates**.

That is a significant architectural shift.

Instead of repeatedly telling an agent how to behave, you improve the system it interacts with.

**The ultimate objective is to create a codebase where good engineering practices are the easiest path for the agent to follow.**

That's the central message of *A Language For Good Codebases*.
