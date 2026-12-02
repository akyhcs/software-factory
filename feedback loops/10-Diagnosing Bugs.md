# Diagnosing Bugs – Complete Explanation

This lesson teaches an important principle of AI-assisted software development:

**An AI coding agent cannot fix a bug reliably if it cannot access the data needed to understand that bug.**

Even if an agent can read your entire codebase, it might not be able to identify certain bugs because the evidence exists outside the codebase.

In this exercise, that missing evidence is the **browser console**.

Let's understand it step by step.

---

## 1. What Problem Are We Trying to Solve?

Imagine you have an application called Cadence.

The application loads successfully, but two things are broken:

1. The top selector in the DevUI panel (Switch User) doesn't work.
2. The Dark Mode toggle doesn't work.

However:
- The bottom selector (PPP Country) works.
- The application loads without any obvious errors in the terminal.

You ask an AI coding agent to investigate.

The agent has access to:
- Source code.
- Project files.
- Terminal.
- Package configuration.
- Automated tests.

But it doesn't automatically have access to:
- Browser console errors.
- Browser network requests.
- Runtime DOM state.
- Browser-specific JavaScript exceptions.

**This creates an observability problem.**

The agent has the code but lacks the runtime evidence.

---

## 2. Why Is Browser Console Access Important?

Consider a JavaScript application running inside a browser.

When something goes wrong, the browser might produce an error like:

```javascript
Uncaught TypeError: Cannot read properties of undefined
(reading 'length')
```

This error tells us something important.

Some code is trying to access the `length` property of a variable that is currently `undefined`.

For example:

```javascript
const users = undefined;

console.log(users.length);
```

This produces an error.

However, if the agent cannot access the browser console, it cannot directly observe this error.

It might spend considerable time:
- Reading React components.
- Searching for event handlers.
- Inspecting state management.
- Checking database queries.
- Modifying unrelated code.

The problem isn't necessarily the agent's coding ability.

**The problem is that the agent doesn't have access to the right information.**

---

## 3. Understanding the Diagnosing-Bugs Skill

The exercise introduces a new skill:

```text
.agents/
    skills/
        diagnosing-bugs/
            SKILL.md
```

A skill provides reusable instructions and workflows that help an AI agent perform a particular task.

In this case, the skill teaches the agent how to diagnose difficult bugs.

Its central principle is:

**Build a feedback loop before changing the code.**

Let's understand what that means.

### What is a feedback loop?

A feedback loop is a mechanism through which an agent can:

1. Perform an action.
2. Observe the result.
3. Compare the result with the expected behaviour.
4. Identify what went wrong.
5. Make a correction.
6. Repeat the process.

For example:

```text
       Agent
         |
         v
    Modify Code
         |
         v
    Run Application
         |
         v
   Observe Results
         |
         v
   Identify Failure
         |
         v
    Fix the Bug
         |
         v
    Test Again
         |
         +----------> Repeat
```

Without feedback, the agent is essentially guessing.

With feedback, it can systematically investigate and verify its changes.

---

## 4. Different Ways to Build a Feedback Loop

The skill describes several approaches.

| Approach | Purpose | Example |
|---|---|---|
| Automated test | Verify expected behaviour | `npm test` |
| HTTP script | Check API responses | `curl localhost:3000/api/users` |
| CLI invocation | Verify command behaviour | `npm run build` |
| Browser console | Identify frontend runtime errors | Browser DevTools |
| Browser automation | Interact with the application | Playwright |
| Integration test | Verify multiple components together | API + Database test |

The important thing is choosing the right feedback mechanism for the problem.

For example:

**Problem: API returns incorrect data.**

Use HTTP requests or integration tests.

**Problem: React component crashes.**

Use browser console and browser automation.

**Problem: Database migration fails.**

Use database logs and migration commands.

**Problem: UI button doesn't respond.**

Use browser interaction and console inspection.

You shouldn't automatically choose unit tests for every bug.

---

## 5. How Does the Agent Access the Browser Console?

This is the most interesting part of the exercise.

You provide the agent with this instruction:

```text
There is a strange bug happening in the front end
of the application.

The top selector in the DevUI panel doesn't work,
but the bottom one does.

Also, the dark mode toggle doesn't work.

My suspicion is that you don't have access to
the data that would help you solve this.

See if you can connect to the browser console first.

Dev server is running on localhost:5173
/diagnosing-bugs
```

Notice something important.

You are not telling the agent:
- Which file contains the bug.
- Which function is incorrect.
- What code needs to change.
- What the actual root cause is.

Instead, you're telling it where the missing evidence might exist.

The agent should invoke the `/diagnosing-bugs` skill and investigate possible ways to access the browser.

For example, it might use:

**1. Playwright**

Playwright can interact with browsers programmatically.

It can:
- Open a website.
- Click buttons.
- Read page content.
- Capture browser console messages.
- Observe JavaScript errors.
- Inspect network requests.

Official documentation: [Playwright](https://playwright.dev/docs/intro?utm_source=chatgpt.com)

**2. Chrome DevTools Protocol (CDP)**

CDP provides a way to communicate with Chrome programmatically.

It allows tools to inspect:
- Console messages.
- JavaScript execution.
- Network activity.
- DOM elements.
- Runtime exceptions.

Official documentation: [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/?utm_source=chatgpt.com)

**3. Browser automation tools**

The agent might also use an available browser MCP server or another browser integration.

The important point is that the agent needs an actual mechanism to retrieve browser information. Merely telling it to inspect the console doesn't grant access.

---

## 6. What Is the Actual Bug in This Exercise?

The solution commit gives us an important clue.

The final solution contains three changes:

### Change 1: DevUI uses `users.length`

The DevUI component is changed to use:

```javascript
users.length
```

This suggests that the component should derive the number of users from the already-available users collection instead of relying on the problematic helper.

### Change 2: Delete the client-side database helper

The solution removes the client-side DB helper.

Why?

Database access should generally be handled by the appropriate server-side layer rather than directly exposing database functionality through client-side code.

A React frontend should consume data through an appropriate API or application interface.

The exact implementation details depend on the repository architecture.

### Change 3: Add a dependency-cruiser rule

The solution introduces an architectural restriction to prevent the problematic dependency from returning.

Dependency-cruiser helps enforce dependency rules between modules.

For example, you can prevent frontend modules from importing server-side database modules.

Documentation: [dependency-cruiser](https://github.com/sverweij/dependency-cruiser?utm_source=chatgpt.com)

This is particularly important.

The developer isn't just fixing today's bug.

They're also preventing the same architectural mistake from being introduced again.

---

## 7. The Bigger Engineering Lesson

There are actually three different engineering disciplines demonstrated here.

| Discipline | What it solves |
|---|---|
| Debugging | Identifies and fixes the current bug |
| Observability | Makes runtime behaviour visible |
| Architectural enforcement | Prevents invalid dependencies from returning |

Think about the complete workflow:

```text
       BUG REPORTED
            |
            v
    Identify Symptoms
            |
            v
    Identify Missing Data
            |
            v
    Establish Data Access
            |
            v
    Build Feedback Loop
            |
            v
    Reproduce the Bug
            |
            v
    Inspect Runtime Errors
            |
            v
    Identify Root Cause
            |
            v
       Fix the Code
            |
            v
      Verify the Fix
            |
            v
   Add Architectural Rules
```

This is much more reliable than asking an AI agent to randomly inspect files and make changes.

---

## 8. Connection to AI Agent Engineering

This lesson is particularly important when building autonomous coding agents.

Think of an agent as having four important components:

| Component | Responsibility |
|---|---|
| Model | Reasoning and decision-making |
| Harness | Provides tools and execution environment |
| Skills | Provide reusable workflows and instructions |
| Data sources | Provide the information needed to make decisions |

Consider this example:

You ask an agent:

"Fix the login issue."

The agent can read the authentication code, but it cannot access the authentication server logs.

Even an excellent model might struggle.

Now give it access to:
- Authentication logs.
- API responses.
- Browser console.
- Database records.
- Distributed tracing.

Suddenly, it has much better evidence to investigate the issue.

This illustrates an important principle:

**An agent's effectiveness depends not only on its intelligence but also on the quality of its tools, feedback loops, and access to relevant data.**

---

## 9. What You Should Remember From This Lesson

I would retain these five concepts:

1. **Code access is not enough:** Some bugs are visible only at runtime.
2. **Data access matters:** Give the agent access to the source containing the relevant evidence.
3. **Build feedback loops first:** Make sure the agent can reproduce and observe the problem before modifying code.
4. **Use the right debugging tools:** Playwright, CDP, HTTP scripts, automated tests and logs serve different purposes.
5. **Prevent regression:** Once the bug is fixed, introduce architectural rules where appropriate to prevent similar mistakes.

### Interview-level takeaway

If someone asks how you would design a reliable AI coding agent, you could explain:

" I would first ensure that the agent has access to the relevant execution environment and observability data. Before modifying code, it should establish a feedback loop to reproduce the issue, collect runtime evidence, and verify its hypotheses. After implementing the fix, it should run the appropriate tests and introduce preventive checks to avoid regression."

**My biggest takeaway:** Don't ask an AI agent to fix something it cannot observe. First give it the ability to see the problem, then let it solve the problem.
