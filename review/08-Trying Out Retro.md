# Trying Out `/retro` — Complete Explanation

The main purpose of this lesson is to understand **how to convert mistakes made during AI-assisted development into permanent coding standards.**

In the previous lessons, you learned how to use `/code-review` to identify and fix problems in a PR.

Now, this lesson introduces `/retro`, which takes the learning one step further.

## 1. The Problem: Fixing Code Doesn't Fix Developer Habits

Imagine an AI agent implements a feature and introduces these problems:

1. It writes overly complicated functions.
2. It duplicates existing logic.
3. It doesn't follow the project's naming conventions.
4. It introduces unnecessary comments.
5. It misses important edge cases.

You run `/code-review`.

The agent identifies these problems and fixes them.

But there is a problem:

**The next time you ask the agent to implement a feature, it might make exactly the same mistakes.**

Why?

Because fixing the code doesn't automatically teach the agent how to avoid making those mistakes in the future.

That's where `/retro` comes in.

---

# 2. What Does `/retro` Do?

`/retro` analyses the development process behind a completed PR.

It examines:

- All agent sessions involved in creating the PR.
- Decisions made during implementation.
- Mistakes made during implementation.
- Code review feedback.
- Comments left by human reviewers.
- Patterns that repeatedly caused problems.

It then identifies potential improvements to the project's coding standards.

The objective is to convert individual mistakes into reusable engineering rules.

### Example

Suppose your human reviewer notices this:

```java
public void processUser() {
    // 100 lines of code
}
```

The method handles validation, database operations, notifications and logging.

Instead of commenting:

"Please split this method."

You leave a more general comment:

"Methods should have a single responsibility. Avoid combining validation, persistence and notification logic in one method."

This comment is valuable because it can become a permanent coding standard.

For example, in `CODING_STANDARDS.md`:

```markdown
## Method Design

- Methods should have a single responsibility.
- Avoid combining unrelated business operations
  in a single method.
- Extract reusable logic into separate methods.
```

Now future AI agents can read and follow these rules.

---

# 3. Understanding the Two Main Activities

The exercise has two important stages.

## Stage 1: Human Review

First, open PR #34 (Bookmarks and Notes) in GitHub.

Read through the code changes.

Your objective isn't necessarily to identify every bug.

Instead, look for patterns that could become permanent coding standards.

For example:

| Observation | Possible coding standard |
|---|---|
| Large methods | Keep methods focused on a single responsibility. |
| Duplicate logic | Reuse existing functionality instead of duplicating code. |
| Poor variable naming | Use descriptive variable names. |
| Missing error handling | Handle expected failures explicitly. |
| Unnecessary complexity | Prefer simple implementations over unnecessary abstractions. |

### Important distinction

**Bad review comment:**

```text
Line 45: Change this variable name from x to userCount.
```

This only fixes one implementation detail.

**Good review comment:**

```text
Use descriptive variable names that communicate
the purpose of the data being stored.
```

This establishes a reusable rule.

The idea is:

Don't just review the implementation. Review the engineering practices behind the implementation.

## Stage 2: Run `/retro`

After completing the human review, start a fresh agent session.

Execute:

```text
/retro all the sessions that went into creating #34.
Grab all the PR comments too.
```

Let's break this down.

| Prompt component | Meaning |
|---|---|
| `/retro` | Invoke the retrospective skill. |
| All the sessions | Analyse the development history across all agent sessions. |
| Creating #34 | Focus on the work associated with PR #34. |
| Grab all PR comments too | Include human review feedback from GitHub. |

### Why all sessions?

This is particularly important.

An AI coding task might involve multiple sessions:

- Session 1: Initial implementation.
- Session 2: Bug fixing.
- Session 3: Refactoring.
- Session 4: Code review.
- Session 5: Addressing review feedback.

If `/retro` examines only the final session, it misses important decisions and mistakes from earlier sessions.

Therefore, it analyses the complete development history.

---

# 4. What Happens Inside `/retro`?

Conceptually, the workflow looks like this:

```text
                 COMPLETED PR #34
                (Bookmarks & Notes)
                         |
                         |
                         v
              IDENTIFY ALL SESSIONS
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
       Session 1      Session 2      Session 3
       Initial        Bug Fixes      Refactoring
       Development
          |              |              |
          +--------------+--------------+
                         |
                         v
                 COLLECT PR COMMENTS
                         |
                         v
                ANALYSE DEVELOPMENT
                     PROCESS
                         |
             +-----------+-----------+
             |                       |
             v                       v
        HUMAN FEEDBACK          AGENT HISTORY
        Review comments        Decisions/Mistakes
             |                       |
             +-----------+-----------+
                         |
                         v
                 IDENTIFY PATTERNS
                         |
                         v
                GENERATE RULE CANDIDATES
                         |
                         v
                 HUMAN REVIEWS RULES
                         |
                         v
                 UPDATE CODING STANDARDS
                  CODING_STANDARDS.md
                         |
                         v
                 FUTURE AGENTS FOLLOW
                    THESE RULES
```

The important output isn't another code fix.

It's a set of improved engineering rules.

---

# 5. What Is the Final Output?

In this exercise, the final commit is:

`coding-standards-comment-drift-rule`

This indicates that the retrospective produced a new rule in:

```text
CODING_STANDARDS.md
```

The exact rule is about comment drift.

**Comment drift** happens when comments no longer accurately describe the implementation because the code changes but the comments aren't updated.

For example:

Initially:

```java
// Fetch active users
List<User> users = getActiveUsers();
```

Later, someone changes the implementation:

```java
// Fetch active users
List<User> users = getAllUsers();
```

The comment is now misleading.

A coding standard can prevent this:

```markdown
## Comments

- Keep comments synchronized with implementation.
- Remove or update comments when the underlying
  implementation changes.
- Avoid comments that simply repeat what the code does.
```

This rule can now guide future implementations and code reviews.

---

# 6. Why Does `/retro` Run in a Fresh Agent Session?

This is an important architectural decision.

The lesson specifically asks you to run `/retro` in a fresh agent session.

There are two reasons:

**1. Independent analysis**

The retrospective should analyse the complete development history rather than relying only on the current agent's immediate context.

**2. Context management**

Development sessions can contain enormous amounts of implementation details.

Starting fresh gives the retrospective a cleaner context in which to examine the historical sessions and review feedback.

It also reinforces the idea that important knowledge must be persisted in project files rather than relying on an agent's temporary memory.

---

# 7. `/code-review` vs `/retro`

This is the most important distinction to remember.

| Aspect | `/code-review` | `/retro` |
|---|---|---|
| Primary objective | Find problems in code | Find problems in the development process |
| Focus | Implementation quality | Engineering practices |
| Input | PR and code changes | Development sessions and PR comments |
| Identifies | Bugs, design issues, code quality problems | Repeated mistakes and process weaknesses |
| Output | Code fixes and review feedback | Potential coding standards |
| Long-term benefit | Improves the current PR | Improves future development |

Think about it this way:

- `/code-review` asks: **What's wrong with this code?**
- `/retro` asks: **What can we learn from how this code was developed?**

---

# 8. My Key Learnings From This Lesson

There are five important concepts:

1. **Code fixes are temporary:** Fixing a mistake doesn't prevent the same mistake from happening again.

2. **Human review is valuable:** Human reviewers can identify engineering patterns that should become permanent rules.

3. **Session history matters:** Analysing all sessions provides a complete picture of how the implementation evolved.

4. **Knowledge must be persisted:** Important lessons should be written into files such as `CODING_STANDARDS.md`.

5. **Improve the system, not just the code:** Every completed PR becomes an opportunity to improve how future AI agents work.

### The bigger picture

This lesson introduces an important feedback loop in AI-assisted software engineering:

```text
       IMPLEMENT FEATURE
              |
              v
          CODE REVIEW
              |
              v
          FIX ISSUES
              |
              v
          HUMAN REVIEW
              |
              v
            /retro
              |
              v
     IDENTIFY RECURRING MISTAKES
              |
              v
     UPDATE CODING STANDARDS
              |
              v
     FUTURE AGENT IMPLEMENTATION
              |
              v
      FEWER REPEATED MISTAKES
              |
              +-----------> CONTINUE
```

**My biggest takeaway:** `/retro` turns project history into permanent engineering knowledge. Instead of repeatedly correcting AI agents, you improve the rules and environment they operate within.
