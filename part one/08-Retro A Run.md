# Retro A Run – Complete Explanation

This lesson teaches you how to **improve your autonomous software factory by analysing previous agent runs and learning from its mistakes.**

The central idea is important:

> Don't just fix the code produced by an AI agent. Fix the process that caused the AI agent to make mistakes.

This is called a **Retrospective (Retro)**.

Let's understand it step by step.

---

# 1. What is happening before the Retro?

In the previous lessons, you built an autonomous software factory.

Your factory has two important workflows:

1. **Implementer Agent** – Takes a GitHub issue, implements the requested changes, and creates a Pull Request.
2. **Reviewer Agent** – Reviews the PR, identifies problems, and can make fixes.

The workflow looks like this:

```text
          GitHub Issue
                |
                v
        Implementer Agent
                |
                v
          Writes Code
                |
                v
          Creates PR
                |
                v
         Reviewer Agent
                |
                v
        Reviews the Code
                |
                v
       Identifies Problems
                |
                v
         Pushes Fixes
```

The factory successfully produced a PR, and the reviewer successfully reviewed it.

However, the result isn't perfect.

There are problems with how the reviewer communicates its findings.

This is where the Retro comes in.

# 2. Find the problems in the review

Open the PR created by your software factory.

You'll find a reviewer's verdict comment.

The lesson identifies two major problems.

### Problem 1: The verdict is a massive wall of text

Imagine the reviewer generates something like:

```text
## Standards Review

The implementation has several problems.

1. The component doesn't follow the expected architecture.
2. The error handling is incomplete.
3. The function violates the coding standards.
4. The implementation has duplicated logic.

Additional details...

More explanations...
```

This makes the review difficult to understand.

A developer has to read a lot of unnecessary information to understand what needs fixing.

**Potential solution:**

Use the existing `/show-me` skill to make the review easier to understand and more readable.

The goal is to improve how the reviewer presents information, not necessarily how it identifies bugs.

### Problem 2: Duplicate findings

Suppose the reviewer identifies a problem in a particular line of code.

It adds an inline comment:

```text
File: user-service.ts

Line 25:

You should handle the null response
before accessing the user object.
```

But then the reviewer repeats exactly the same finding in its main verdict:

```text
## Spec

Finding 1:

The implementation doesn't handle null responses
before accessing the user object.
```

This is redundant.

The developer now sees the same issue twice.

**Potential solution:**

Separate inline findings from the main verdict.

For example:

- Inline comments should contain detailed explanations of individual code problems.
- The main verdict should contain a summary, overall assessment, and important decisions.
- Don't repeat the same finding in both places.

### Problem 3: Missing coding standards

Scroll down to:

`Rules this review wanted and could not find`

This section is particularly important.

Imagine the reviewer identifies these requirements:

```text
1. Every API call should have timeout handling.

2. All external service calls should have retry logic.

3. Avoid passing database entities directly
   to API response objects.

4. All errors should be logged with correlation IDs.
```

The reviewer wanted to enforce these rules but couldn't find them in your existing coding standards.

This means your factory has incomplete instructions.

The solution is to examine these suggestions and decide which rules should become permanent standards.

**Important concept:**

An AI agent cannot consistently enforce rules that it doesn't know about.

If you want consistent behaviour, put important instructions in the repository.

---

# 3. Gather the two GitHub Actions runs

Now you need to investigate how the agents performed.

Go to:

GitHub Repository → Actions

Find two workflow executions.

### Run 1: Agent - Implement A Ticket

This is the workflow that:

- Read the GitHub issue.
- Analysed the requirements.
- Modified the code.
- Ran automated checks.
- Created the PR.

You need this run because you want to understand how the implementer behaved.

### Run 2: Agent - Review A Pull Request

This is the workflow that:

- Analysed the PR.
- Reviewed the implementation.
- Identified problems.
- Added review comments.
- Potentially modified the implementation.

You need this run because you want to understand how the reviewer behaved.

Copy both GitHub Actions URLs.

They look like:

```text
https://github.com/owner/repo/actions/runs/123456
```

You will pass both URLs to the Retro skill.

**Why do we need both runs?**

Because the implementer and reviewer have different responsibilities.

| Agent | What we investigate |
|---|---|
| Implementer | Did it understand the issue? Did it struggle with implementation? Were there unnecessary tool calls? |
| Reviewer | Did it identify the correct problems? Was the review clear? Did it duplicate findings? |

Looking at both runs helps identify problems across the entire development process.

---

# 4. What is the `/retro` skill?

This is the most important part of the lesson.

The `/retro` skill performs a retrospective analysis of previous agent executions.

Normally, when an AI agent completes a task, the next execution doesn't automatically know what happened in the previous execution.

Remember the concept of **statelessness** from earlier lessons?

An agent starts a new run without automatically remembering the previous run.

The Retro skill solves this problem by explicitly providing the previous execution logs.

Its job is to:

1. Read the previous agent runs.
2. Understand what the agents were trying to accomplish.
3. Identify where they struggled.
4. Analyse tool calls and execution patterns.
5. Identify problems in the final output.
6. Recommend improvements to the factory.
7. Apply those improvements to the repository.

The process:

```text
       Previous Agent Runs
                |
                |
        Implementer Logs
                |
          Reviewer Logs
                |
                v
           /retro Skill
                |
                v
       Analyse Execution Logs
                |
                v
       Identify Weaknesses
                |
                v
       Recommend Improvements
                |
                v
       Modify Repository Files
                |
                v
       Improved Software Factory
```

Notice that the Retro doesn't just analyse the final code.

It also analyses the agent's execution process.

---

# 5. How does the Retro identify problems?

There are two sources of information.

### A. Problems visible in the final output

For example:

- Review comments are duplicated.
- Verdict is too lengthy.
- Coding standards are incomplete.
- Review findings aren't presented clearly.

These are problems you manually identified.

### B. Problems hidden inside execution logs

This is where the Retro becomes more interesting.

Suppose the implementer agent performed these actions:

```text
1. Read package.json
2. Read AGENTS.md
3. Read component.tsx
4. Modified component.tsx
5. Ran tests
6. Tests failed
7. Read component.tsx again
8. Modified component.tsx again
9. Ran tests again
10. Tests passed
```

The Retro might identify:

- The agent didn't understand the component architecture initially.
- It needed multiple attempts to fix the issue.
- The repository instructions weren't sufficiently clear.
- The agent could benefit from additional documentation.

Similarly, the reviewer might:

- Repeatedly inspect the same files.
- Misinterpret a coding standard.
- Produce overly detailed comments.
- Fail to distinguish between inline findings and overall verdicts.

These observations help improve the factory.

**This is an important distinction:**

A normal code review asks:

"Is the generated code correct?"

A factory retrospective asks:

"Is the process generating correct code efficiently and consistently?"

---

# 6. Give your preferences to the Retro agent

The lesson asks you to provide feedback about the review.

For example, you could tell the Retro:

- I want concise review comments.
- Don't duplicate inline findings in the verdict.
- Keep the verdict structured and easy to understand.
- Read the `Rules this review wanted and could not find` section.
- Identify which missing standards should be added.
- Investigate the implementation and review execution logs.
- Identify unnecessary tool calls and repeated work.
- Suggest concrete improvements to the factory.

Why is this important?

Because the Retro shouldn't decide everything based on its own preferences.

You are defining what a good software factory should look like.

The Retro analyses the execution and recommends changes according to your expectations.

---

# 7. Apply the improvements

Once the Retro provides its recommendations, ask it to implement the changes.

Depending on its findings, it might modify:

| Repository file | Possible improvement |
|---|---|
| `AGENTS.md` | Add missing coding standards |
| Reviewer instructions | Prevent duplicate findings |
| Review workflow | Improve verdict formatting |
| `/show-me` skill | Improve readability |
| Reviewer skill | Improve review behaviour |
| Automated checks | Add additional validation |

The exact files depend on what the Retro discovers.

The important thing is that the improvements must be committed to the repository.

Why?

Because the next agent execution starts fresh.

It won't automatically remember the previous retrospective.

But it will read the updated repository instructions and use the improved workflows.

---

# 8. What is the difference between a local Retro and a remote Retro?

The lesson introduces an interesting distinction.

| Local Agent | Remote Agent |
|---|---|
| Runs on your local machine | Runs in a remote environment |
| You can monitor execution directly | Executes independently |
| Good for Human-in-the-Loop (HITL) | Good for Away-From-Keyboard (AFK) |
| You can intervene during execution | Usually runs without continuous intervention |

**HITL – Human in the Loop**

You actively monitor the agent, provide instructions, and intervene when necessary.

**AFK – Away From Keyboard**

The agent executes independently in a remote sandbox.

The important takeaway is that `/retro` works with both types of execution.

You can analyse local agent runs as well as remote agent runs.

---

# 9. The bigger architectural concept: Continuous Improvement

This lesson introduces a very important concept in autonomous software engineering.

Traditional development:

```text
Requirement
    |
    v
Development
    |
    v
Code Review
    |
    v
Deployment
```

Autonomous software factory with retrospectives:

```text
       Requirement
            |
            v
     Implementer Agent
            |
            v
         Pull Request
            |
            v
      Reviewer Agent
            |
            v
       Review Results
            |
            v
        Retro Agent
            |
            v
    Analyse Agent Logs
            |
            v
    Identify Weaknesses
            |
            v
    Improve Instructions
            |
            v
    Improve Skills
            |
            v
    Improve Workflows
            |
            v
      Next Execution
            |
            v
    Better Implementation
```

This creates a feedback loop.

Every execution becomes an opportunity to improve future executions.

This is closely related to continuous improvement in software engineering.

---

# 10. Practical example: How I would implement this

Imagine your software factory repeatedly generates code with missing error handling.

Initially:

```java
public User getUser(Long id) {
    return userRepository.findById(id).get();
}
```

The reviewer identifies that `.get()` can throw an exception when the user doesn't exist.

It suggests using proper exception handling.

However, this problem occurs repeatedly across different PRs.

A retrospective might identify that the coding standards don't explicitly explain how to handle `Optional`.

You update `AGENTS.md`:

```markdown
## Repository Coding Standards

- Never call Optional.get() directly.
- Always handle empty Optional values.
- Use appropriate exceptions for missing resources.
- Avoid returning null from service methods.
```

Now the next implementer agent reads these instructions.

It is more likely to generate:

```java
public User getUser(Long id) {
    return userRepository.findById(id)
        .orElseThrow(() ->
            new UserNotFoundException(
                "User not found: " + id
            )
        );
}
```

The reviewer also knows what to enforce.

One retrospective has potentially improved multiple future executions.

That's the real value.

---

# 11. What you should learn from this lesson

There are five important concepts:

| Concept | Meaning |
|---|---|
| Retrospective | Analysing previous agent executions to improve future ones |
| Execution logs | Understanding the agent's decisions, tool calls and failures |
| Statelessness | Agents don't automatically remember previous executions |
| Repository-level steering | Persisting improvements in instructions, skills and workflows |
| Feedback loop | Using previous execution results to improve subsequent executions |

### Most important takeaway

**A good autonomous software factory doesn't just produce code. It continuously improves the process that produces the code.**

The `/retro` skill is effectively the factory's improvement mechanism.

It converts:

- Agent mistakes into better instructions.
- Missing standards into documented rules.
- Inefficient execution into improved workflows.
- Poor reviews into better reviewer behaviour.

This is what makes the difference between simply using an AI coding agent and building a continuously improving autonomous software engineering system.
