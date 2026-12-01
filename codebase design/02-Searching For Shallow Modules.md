# Searching for Shallow Modules — Complete Explanation

This lesson from AI Hero's AI Coding Crash Course teaches you how to identify **shallow modules in an existing codebase and decide whether to delete them or make them deeper.**

The important idea is:

> A good module should hide complexity behind a simple interface. If it adds an extra layer without hiding anything meaningful, it may not be worth keeping.

Let's break it down.

# 1. What is a Shallow Module?

First, understand two concepts.

**Module:** A piece of code responsible for a particular functionality.

**Interface:** The way other parts of the application interact with that module.

Consider this example:

```typescript
// utils/stringify.ts

export function stringify(data: any) {
    return JSON.stringify(data);
}
```

Another module calls it:

```typescript
import { stringify } from "./utils/stringify";

const result = stringify(user);
```

What is happening?

The `stringify()` function simply calls `JSON.stringify()`.

It doesn't:
- Add validation.
- Handle special cases.
- Apply custom formatting.
- Provide additional functionality.

It simply delegates to another function.

This is a classic example of a **shallow module**.

Why?

Because the caller has to understand two things:
1. The custom `stringify()` function.
2. The underlying `JSON.stringify()` implementation.

But the custom module hides practically nothing.

### Deep Module vs Shallow Module

| Characteristic | Shallow Module | Deep Module |
|---|---|---|
| Interface | May be small | Small and simple |
| Implementation | Provides little functionality | Hides substantial complexity |
| Abstraction | Adds unnecessary layers | Hides implementation details |
| Caller complexity | Remains high | Reduced |
| Leverage | Low | High |

**Remember:**

A deep module provides significant functionality through a relatively simple interface.

# 2. Two Ways to Fix a Shallow Module

The lesson introduces two approaches.

## Approach A: Delete the Module

Suppose you have:

```typescript
// stringify.ts

export function stringify(data: any) {
    return JSON.stringify(data);
}
```

Caller:

```typescript
const result = stringify(user);
```

You can delete the custom module and directly write:

```typescript
const result = JSON.stringify(user);
```

Now:
- One less file.
- One less abstraction.
- One less function to understand.
- Less navigation when exploring the codebase.

This is called the **Deletion Test**.

### What is the Deletion Test?

Ask yourself:

"If I delete this module and put its implementation directly into the caller, will the code become equally simple or even simpler?"

If YES, the module probably doesn't justify its existence.

However, don't blindly delete wrappers.

For example:

```typescript
async function createUser(data: UserData) {
    validateUser(data);
    await checkDuplicateEmail(data.email);
    const hashedPassword = await hashPassword(data.password);
    return database.user.create({
        ...data,
        password: hashedPassword
    });
}
```

This module provides meaningful functionality.

Deleting it would force multiple callers to repeat these steps.

Therefore, keeping it makes sense.

---

## Approach B: Deepen the Module

Sometimes deleting a module isn't the right solution.

Instead, you should move more functionality inside it.

Consider this example.

You have a payment service:

```typescript
class PaymentService {
    async processPayment(paymentId: string) {
        const payment = await database.payment.findUnique({
            where: { id: paymentId }
        });

        if (!payment) {
            throw new Error("Payment not found");
        }

        if (payment.status !== "PENDING") {
            throw new Error("Invalid payment status");
        }

        return payment;
    }
}
```

But every caller repeats additional payment-processing steps:

```typescript
const payment = await paymentService.processPayment(id);

await validatePayment(payment);
await checkFraud(payment);
await chargeCustomer(payment);
await updatePaymentStatus(payment);
```

Another caller does the same thing:

```typescript
const payment = await paymentService.processPayment(id);

await validatePayment(payment);
await checkFraud(payment);
await chargeCustomer(payment);
await updatePaymentStatus(payment);
```

Notice the problem?

The callers are repeating the same implementation steps.

### Solution: Deepen PaymentService

Move the repeated behavior inside the module.

```typescript
class PaymentService {

    async processPayment(paymentId: string) {

        const payment = await this.getPayment(paymentId);

        this.validatePayment(payment);

        await this.checkFraud(payment);

        await this.chargeCustomer(payment);

        await this.updatePaymentStatus(payment);

        return payment;
    }
}
```

Now callers only need:

```typescript
await paymentService.processPayment(id);
```

The module has become deeper.

It hides more complexity behind a simple interface.

**Important:** This is an illustrative example. Real payment processing also needs transaction handling, idempotency, concurrency protection and reliable failure recovery.

# 3. Four Important Concepts You Must Understand

The previous lessons introduced four vocabulary terms.

This lesson expects you to apply them.

## 1. Interface

An interface describes how external code interacts with a module.

Example:

```typescript
paymentService.processPayment(paymentId);
```

This is the interface.

The caller doesn't need to know all the internal payment-processing steps.

Think of an interface as the contract between two modules.

## 2. Implementation

Implementation means the actual internal logic.

For example:

```typescript
async processPayment(paymentId: string) {

    const payment = await this.getPayment(paymentId);

    this.validatePayment(payment);

    await this.checkFraud(payment);

    await this.chargeCustomer(payment);

    return payment;
}
```

This is the implementation.

The caller should ideally not need to understand these internal details.

## 3. Leverage

Leverage measures how much functionality a module provides compared with the complexity of its interface.

Consider:

**Module A:**

```typescript
function stringify(data) {
    return JSON.stringify(data);
}
```

One small function, almost no additional functionality.

Low leverage.

**Module B:**

```typescript
paymentService.processPayment(paymentId);
```

One method call that handles:
- Payment retrieval.
- Validation.
- Fraud checks.
- Payment execution.
- Status updates.

High leverage.

The caller gets substantial functionality without managing all the implementation details.

## 4. Locality

Locality means keeping related functionality close together.

Suppose payment-processing logic is scattered across:

```text
controllers/
    paymentController.ts

services/
    paymentService.ts

utils/
    paymentValidation.ts

helpers/
    fraudCheck.ts

repositories/
    paymentRepository.ts
```

Having separate files isn't automatically bad.

The problem occurs when understanding one business operation requires navigating through many unrelated abstractions.

A better design keeps related responsibilities discoverable and provides a clear entry point.

**The goal is to reduce the effort required to understand and change functionality.**

---

# 4. Understanding the New Slash Command: `/codebase-design`

This is the most important practical learning in this lesson.

You are introduced to a new agent skill:

`/codebase-design`

### What is this skill?

It is a reusable set of instructions that teaches the AI agent how to evaluate the architecture and design of an existing codebase.

Instead of manually exploring every module, you ask the agent to identify potential design problems.

The prompt provided in the lesson is:

```text
/codebase-design Take a look inside the codebase and give me a few potential candidates of shallow modules that we could either delete using the deletion test or deepen. I'm especially interested in the back end of the application because that's where the most security risk is, and I want to improve the test coverage over time.
```

Let's understand what happens.

### Step 1: Invoke the skill

```text
/codebase-design
```

The agent loads the instructions associated with the skill.

### Step 2: Explore the codebase

The agent investigates:
- Backend modules.
- Service layers.
- API handlers.
- Database interactions.
- Utility functions.
- Repeated business logic.
- Dependencies between modules.

### Step 3: Identify candidates

The agent proposes modules that might be:

1. Shallow and suitable for deletion.
2. Shallow but suitable for deepening.

### Step 4: Explain its reasoning

The agent should explain:
- What the module does.
- What its interface looks like.
- What implementation it hides.
- Whether callers repeat functionality.
- Whether the module provides meaningful leverage.
- Whether responsibilities are scattered.

### Step 5: You evaluate the suggestions

This is critical.

**The agent identifies candidates. You make the architectural decisions.**

Do not blindly accept its recommendations.

---

# 5. Why Does This Lesson Focus on Backend Security?

Look at the original prompt:

> I'm especially interested in the back end of the application because that's where the most security risk is, and I want to improve the test coverage over time.

This is intentional.

Backend code generally handles sensitive operations.

For example:

| Backend Component | Potential Risk |
|---|---|
| Authentication service | Unauthorized access |
| Authorization service | Privilege escalation |
| Payment service | Incorrect financial transactions |
| User service | Exposure of personal information |
| Database repository | SQL injection or unauthorized data access |
| API validation | Invalid or malicious input |
| File upload service | Malicious file uploads |

Imagine authentication logic is scattered across five controllers.

Each controller independently performs:
- Token validation.
- User lookup.
- Role verification.
- Permission checking.

This creates inconsistency.

One controller might forget to perform a permission check.

A deeper authorization module could centralize these responsibilities.

For example:

```typescript
await authorizationService.checkPermission(
    userId,
    resourceId,
    "UPDATE"
);
```

The module hides the complexity of permission checking.

It also creates a natural place to implement and test authorization rules.

**Important:** Deep modules don't automatically guarantee security. Their implementation must still be correct, and security boundaries must be tested.

---

# 6. How Should You Judge the Agent's Suggestions?

Suppose the agent returns three candidates.

### Candidate A: String Utility

```typescript
export function formatDate(date: Date) {
    return date.toISOString();
}
```

Your decision: DELETE.

Reason:
- No meaningful additional behavior.
- The implementation is already available through the standard library.
- The abstraction provides almost no leverage.

### Candidate B: Authentication Service

```typescript
class AuthService {
    async getUser(token: string) {
        return database.user.findFirst({
            where: { token }
        });
    }
}
```

Suppose several callers independently perform token validation, expiration checks and role verification.

Your decision: DEEPEN.

Reason:
- Callers repeat security-related logic.
- The current interface hides very little.
- More authentication and authorization behavior could be encapsulated.
- A centralized implementation makes testing easier.

### Candidate C: Database Repository

```typescript
class UserRepository {
    async findById(id: string) {
        return database.user.findUnique({
            where: { id }
        });
    }
}
```

Your decision: Depends.

If this repository only wraps a database ORM without adding meaningful abstraction, deletion might be reasonable.

However, if it centralizes tenant isolation, access restrictions, query composition and data-access policies, it might deserve to remain and become deeper.

This is why architectural decisions require context.

---

# 7. Practical Exercise: What You Should Do

The lesson explicitly says that you must NOT modify any code.

Your task is architectural investigation.

Follow this workflow:

| Step | Action | Expected Result |
|---|---|---|
| 1 | Start your coding agent | Agent running inside project |
| 2 | Invoke `/codebase-design` | Skill loaded |
| 3 | Submit the provided prompt | Codebase exploration begins |
| 4 | Review suggested candidates | List of shallow modules |
| 5 | Apply deletion test | Identify unnecessary abstractions |
| 6 | Identify opportunities to deepen | Find repeated behavior |
| 7 | Select one deletion candidate | Justify your decision |
| 8 | Select one deepening candidate | Justify your decision |
| 9 | Document your findings | Future refactoring opportunities |

Use this template to document your findings:

| Criteria | Candidate to Delete | Candidate to Deepen |
|---|---|---|
| Module name |  |  |
| Current responsibility |  |  |
| Interface |  |  |
| Implementation |  |  |
| Problem identified |  |  |
| Leverage |  |  |
| Locality |  |  |
| Decision | Delete | Deepen |
| Reason |  |  |
| Testing opportunities |  |  |

---

# 8. New Learnings From This Lesson

There are five important takeaways.

**1. More modules don't necessarily mean better architecture.**

Having 100 small files isn't automatically better than having 50 well-designed modules.

Every abstraction should justify its existence.

**2. Abstraction should reduce complexity, not relocate it.**

If callers still need to understand the underlying implementation, the abstraction might not be useful.

**3. Repeated behavior is an opportunity to deepen modules.**

When multiple callers repeatedly perform the same operations, consider moving those operations behind a single interface.

**4. Architectural improvements can improve testability.**

Deep modules provide clear boundaries where you can test business behavior independently.

**5. AI agents should identify problems, not make every architectural decision.**

The agent can explore thousands of lines of code and suggest candidates, but you need to evaluate whether the suggested design actually improves the system.

---

## 9. How This Connects to Previous Lessons

This lesson builds on the earlier codebase design concepts.

| Previous Concept | How It Connects |
|---|---|
| Codebase Exploration | Agent explores the codebase to find candidates |
| Agent Skills | `/codebase-design` provides reusable architectural instructions |
| Interface | Determines how callers interact with modules |
| Implementation | Determines what functionality a module actually provides |
| Leverage | Helps evaluate whether a module is worth keeping |
| Locality | Helps identify scattered responsibilities |
| Deep Modules | Explains what good abstractions should achieve |

### My biggest takeaway

The most important principle from this lesson is:

**Don't create abstractions just to organize code. Create abstractions to hide complexity.**

A good module should make the caller's job easier.

If it doesn't, either delete it or give it more meaningful responsibility.

---

**What comes next in your practical learning?**

Run `/codebase-design` against your actual application and share the agent's output here.

I can help you evaluate every candidate, explain its architectural problems, and decide which module should be deleted and which should be deepened—without modifying your code.
