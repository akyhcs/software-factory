# Why Retro – Complete Explanation

The key learning from this lesson is:

**Human code review should not just improve the current code. It should improve the coding agent so that it makes fewer mistakes in future sessions.**

This is the third dimension of human review.

## 1. Three Lenses of Human Review

Until now, we have discussed two aspects of code review:

| Lens | Purpose | Question |
|---|---|---|
| Speed | Make code reviews faster | How can we review faster? |
| Priority | Focus on important issues | Which issues should we review first? |
| Improvement | Improve the agent's environment | How can we prevent the same mistake next time? |

The third lens is what Retro introduces.

### Example

Suppose an AI agent implements a Bookmarks feature.

During code review, you discover:

1. Incorrect variable naming.
2. Missing error handling.
3. Duplicate API calls.
4. Incorrect database query structure.

You correct these issues and merge the PR.

But what happens next time?

The agent might repeat exactly the same mistakes.

This is where `/retro` becomes useful.

Instead of repeatedly correcting the agent, you improve its environment.

---

## 2. What is Retro?

`/retro` is a coding agent skill that performs a retrospective of previous agent sessions.

Its purpose is to identify weaknesses in the agent's working environment and suggest improvements.

It examines the agent's previous work and asks:

- What mistakes did the agent repeatedly make?
- Which coding rules are missing?
- Are the existing instructions too lengthy?
- Could custom tools be simplified?
- Are automated checks missing?
- Did the agent struggle to find the correct files?

The goal is to improve future agent runs.

## 3. What Does Retro Improve?

Retro looks at five major categories.

| Category | File / Area | Purpose |
|---|---|---|
| Coding Standards | `CODING_STANDARDS.md` | Add rules to prevent repeated coding mistakes. |
| Global Instructions | `AGENTS.md` | Remove unnecessary or redundant instructions. |
| Tool Economy | Custom tools and infrastructure | Simplify the tools available to agents. |
| Automated Checks | Test, lint and validation infrastructure | Detect mistakes automatically. |
| Navigation | Repository navigation instructions | Help agents find relevant files faster. |

Let's understand each.

### A. Coding Standards

Suppose the agent repeatedly creates API calls without proper error handling.

During human review, you repeatedly comment:

"Every external API call must handle timeout and failure scenarios."

Instead of repeating this comment, Retro can suggest adding a rule to `CODING_STANDARDS.md`.

For example:

```markdown
## API Communication Standards

- Every external API call must handle timeouts.
- Handle HTTP error responses explicitly.
- Never assume external services are always available.
- Add appropriate logging for failed requests.
```

Now future agents can follow these rules.

### B. Global AGENTS.md

`AGENTS.md` contains instructions that guide coding agents.

Over time, this file might become unnecessarily large.

Retro can identify:
- Duplicate instructions.
- Outdated instructions.
- Unnecessary explanations.
- Instructions that belong in more specific files.

The objective is to keep the agent's context clean and useful.

### C. Tool Economy

Agents use different tools and custom infrastructure.

For example:
- Custom scripts.
- CLI commands.
- MCP tools.
- Repository inspection utilities.

Retro examines whether these tools are unnecessarily complicated or whether simpler alternatives exist.

### D. Automated Checks

Some mistakes shouldn't depend on human review.

For example:

| Mistake | Possible automated check |
|---|---|
| Incorrect formatting | Prettier |
| Type errors | TypeScript compiler |
| Missing tests | Test coverage checks |
| Coding standard violations | ESLint |
| Broken functionality | Automated tests |

Retro can identify opportunities to introduce deterministic checks.

We'll explore this category later in the course.

### E. Navigation

Suppose an agent spends 10 minutes finding the correct authentication implementation.

You discover that the authentication architecture is documented in:

`docs/architecture/authentication.md`

Retro might suggest adding a navigation pointer in `AGENTS.md`.

For example:

```markdown
## Navigation

- Authentication implementation:
  docs/architecture/authentication.md

- Database schemas:
  docs/database/

- API documentation:
  docs/api/
```

This helps future agents navigate the repository.

---

## 4. How Does Retro Work?

The important concept here is **session history**.

Most coding agent harnesses save previous sessions locally.

These session files contain information about:
- User prompts.
- Agent decisions.
- Tool calls.
- Files inspected.
- Commands executed.
- Errors encountered.
- Changes made.

Retro reads these session files and identifies opportunities for improvement.

### Example: Reviewing the Last 25 Sessions

You can execute:

```text
/retro look at my last 25 sessions to see if you can find improvements
```

The workflow looks like this:

```text
       CODING AGENT
             |
             |
       Executes Tasks
             |
             v
      Multiple Sessions
             |
             v
    Session Files Saved
       Locally
             |
             v
         /retro
             |
             v
    Reads Session History
             |
             v
    Identifies Repeated
          Problems
             |
             v
    Suggests Improvements
             |
      +------+------+------+
      |      |      |      |
      v      v      v      v
   Coding  AGENTS  Tools  Navigation
  Standards   .md
      |
      v
 Automated Checks
      |
      v
  Better Agent Environment
      |
      v
  Better Future Sessions
```

**Important:** Retro uses saved session files as evidence. It doesn't depend on agents voluntarily reporting their problems.

---

## 5. Why Is Retro Important for Stateless Agents?

Remember our earlier lesson about statelessness.

An agent generally doesn't automatically remember everything from its previous execution.

For example:

**Session 1**

Agent makes a mistake in API error handling.

Human corrects it.

**Session 2**

Agent starts a completely new task.

Without persistent instructions, it might repeat the same mistake.

**Session 3**

The same problem occurs again.

This creates a cycle:

```text
Session 1
   |
   v
Agent makes mistake
   |
   v
Human corrects it
   |
   v
Session 2
   |
   v
Agent repeats mistake
   |
   v
Human corrects it again
   |
   v
Session 3
   |
   v
Same mistake AGAIN
```

Retro breaks this cycle:

```text
Human Review
     |
     v
Identify Repeated Mistake
     |
     v
Run /retro
     |
     v
Update CODING_STANDARDS.md
     |
     v
Persist Rule in Repository
     |
     v
New Agent Session
     |
     v
Agent Reads Updated Instructions
     |
     v
Lower Probability of Repeated Mistake
```

This is why the lesson emphasizes:

**You should never have to leave the same review comment twice.**

---

## 6. How Retro Fits into Our Previous Slash Commands

Let's connect this lesson with the previous skills.

| Slash Command | Responsibility |
|---|---|
| `/grill` | Explore requirements and challenge assumptions. |
| `/wayfinder` | Map the problem and explore the codebase. |
| `/to-spec` | Convert the Wayfinder map into a specification. |
| `/to-tickets` | Break the specification into implementation tickets. |
| `/implement-spec` | Implement the specification. |
| `/pr` | Prepare a pull request description. |
| `/code-review` | Review implementation and identify issues. |
| `/retro` | Improve the agent's environment using lessons from previous sessions. |

### Complete Development Lifecycle

```text
             REQUIREMENT
                  |
                  v
                /grill
                  |
                  v
              /wayfinder
                  |
                  v
               /to-spec
                  |
                  v
              /to-tickets
                  |
                  v
            /implement-spec
                  |
                  v
              IMPLEMENTATION
                  |
                  v
                 /pr
                  |
                  v
             /code-review
                  |
                  v
              HUMAN REVIEW
                  |
                  v
              MERGE PR
                  |
                  v
                /retro
                  |
                  v
         IMPROVE AGENT ENVIRONMENT
                  |
                  v
          BETTER FUTURE EXECUTION
```

Notice that `/retro` improves the entire development process rather than implementing another feature.

---

## 7. Important Distinction: Code Review vs Retro

This is particularly important.

| Code Review | Retro |
|---|---|
| Examines the code produced. | Examines the process that produced the code. |
| Identifies implementation mistakes. | Identifies weaknesses in the agent environment. |
| Fixes the current PR. | Improves future agent sessions. |
| Focuses on code quality. | Focuses on improving the development system. |

They complement each other.

---

## 8. New Learnings from This Lesson

I would highlight these five concepts in your engineering notes:

1. **Feedback loop:** Human review feedback should become persistent improvements to the agent's environment.

2. **Statelessness:** Since agents don't automatically remember previous sessions, important learning must be persisted in repository instructions, tools or checks.

3. **Session retrospection:** Retro can inspect individual sessions or multiple historical sessions to identify recurring problems.

4. **Environment engineering:** Improving the agent's instructions, tools and navigation can improve its performance without changing the underlying model.

5. **Automated enforcement:** Repeated mistakes should eventually move from subjective human review into deterministic automated checks wherever possible.

### My key takeaway

The biggest shift in thinking is:

Traditional development:
> Developer writes code → Reviewer finds mistakes → Developer fixes mistakes.

Agentic development:
> Agent writes code → Human reviews → Feedback improves the agent's environment → Future agents produce better code.

**Retro transforms human review from a one-time quality-control activity into a continuous agent-improvement mechanism.**
