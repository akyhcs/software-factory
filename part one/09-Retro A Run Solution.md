# Retro A Run Solution — Detailed Explanation

This lesson explains how to use the **Retro Skill to improve an autonomous software factory based on feedback from previous implementation and code-review runs.**

The central idea is:

> Don't just fix problems in individual PRs. Learn from those problems and improve the factory so that future agents don't repeat them.

Let's break it down.

## 1. What is a Retro Run?

In the previous lessons, we created two workflows:

1. **Implementer workflow:** An AI agent implements a GitHub issue and creates a PR.
2. **Reviewer workflow:** Another AI agent reviews the implementation, identifies problems, and potentially fixes them.

Now we introduce a third capability: **Retro.**

The Retro Skill examines previous agent runs and identifies:
- Inefficiencies in implementation.
- Weaknesses in code reviews.
- Missing coding standards.
- Missing automated checks.
- Repeated mistakes.
- Opportunities to improve workflows and prompts.

Think of it as an AI engineering process that continuously improves itself.

### Architecture

```text
             GitHub Issue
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
           Review Findings
                  |
                  v
              Human
               Review
                  |
                  v
             Retro Skill
                  |
         +--------+--------+
         |        |        |
         v        v        v
      Prompts  Standards  Checks
         |        |        |
         +--------+--------+
                  |
                  v
          Improved Factory
                  |
                  v
          Future Agent Runs
```

The important part is the feedback loop.

---

## 2. Writing the Retro Prompt

The instructor executes:

```text
/retro <review-run-url> <implement-run-url>

I found that the code review contains a lot of duplication
between the summary and the code comments.

The code review also pulled up a bunch of stuff that we
could potentially add into coding standards.

You should also check out the runs themselves to check
for any inefficiencies.
```

Notice that two run URLs are passed.

Why?

Because the Retro Skill needs to understand both sides:

| Run | What it tells us |
|---|---|
| Implement run | How the code was implemented |
| Review run | How the code was reviewed |

The instructor gives three pieces of feedback:

1. Review summary duplicates inline comments.
2. Review identifies rules that should become coding standards.
3. Both runs might contain inefficiencies.

**Key takeaway:** A retro should examine the actual execution history, not just the final PR.

---

## 3. Problem 1: Review Verdict Repeats Inline Comments

Suppose an AI reviewer identifies three issues:

```text
Issue 1: Missing test coverage.
Issue 2: Duplicate code.
Issue 3: Incorrect dependency between modules.
```

It adds inline comments to the corresponding code.

However, the final review summary repeats all three issues.

For example:

```text
Review Summary:

1. Missing test coverage.
2. Duplicate code.
3. Incorrect dependency between modules.
```

The same information already exists in the inline comments.

This creates unnecessary duplication.

### Solution

Modify `prompt.md`.

The reviewer should:

- Write only fixed entries in the verdict.
- Provide one line of reasoning per review axis.
- Avoid repeating every inline comment.

The summary should communicate what was fixed, not reproduce all the detailed comments.

**Concept:** Reduce noise in AI-generated reviews.

---

## 4. Problem 2: Reviewer Isn't Aggressive Enough

The instructor notices that the reviewer identifies problems but doesn't fix enough of them.

Consider these examples:

| Finding | Expected reviewer behaviour |
|---|---|
| Module has no tests | Add tests |
| Module has a shallow interface | Improve the module design |
| Duplicate code | Refactor duplicated code |
| Server module depends on UI component | Fix dependency direction |
| App modules need deep-module improvements | Investigate and implement improvements |

The instructor expects the reviewer to proactively fix problems instead of simply reporting them to humans.

### Why does this matter?

Consider two scenarios.

**Scenario A: Weak automated review**

```text
AI Reviewer:
I found 5 problems.

Human:
Now I need to investigate and fix those 5 problems.
```

**Scenario B: Strong automated review**

```text
AI Reviewer:
I found 5 problems.

I fixed 4 problems and committed the changes.

One problem needs human judgment.
```

The second approach reduces human review effort.

The principle is:

**Automated review should reduce the workload of human review, not simply transfer problems to humans.**

---

## 5. Problem 3: Automated Checks Disagree With Automated Review

This is one of the most important concepts in the lesson.

The instructor identifies a conflict between two systems.

### What happened?

An automated token check forced the implementer to split a large file.

However, the reviewer subsequently flagged that refactoring as scope creep.

Let's understand this.

Suppose a developer is implementing:

```text
Ticket: Add student profile functionality.
```

The implementation requires modifying:

```text
student-profile.ts
```

But the file contains too many tokens.

An automated check forces the developer to split it.

The resulting structure:

```text
student-profile/
    index.ts
    profile-service.ts
    profile-validator.ts
```

The reviewer then complains:

```text
The developer modified multiple files.

This is outside the scope of the original ticket.
```

But the refactoring was required by an automated check.

Therefore, the reviewer and automated check are contradicting each other.

### Solution: Update coding standards

The Retro recommends adding:

```text
A split the token check forced is in scope for any ticket.

Confirm that no behavior changed and do not flag it as scope creep.
```

This establishes a common understanding between the implementer and reviewer.

### Important distinction: Why not execute the check on every edit?

The instructor considers adding a script to the implement prompt:

```text
Before editing a file, run the token-check script.
```

But rejects this approach.

Why?

Because running automated checks after every file edit creates unnecessary overhead.

Instead, batch checks and run them at appropriate stages, such as before committing.

**Lesson:** More automation isn't always better. Automation should be efficient and appropriately timed.

---

## 6. Problem 4: Convert Repeated Rules Into Automated Checks

The Retro identifies several rules that can be enforced automatically.

The instructor divides them into two categories:

1. Mechanical rules → Automated checks.
2. Judgment-based rules → Coding standards.

This distinction is extremely important.

### A. Mechanical rules

Mechanical rules are rules that can be verified programmatically.

| Rule | Automated solution |
|---|---|
| Server modules shouldn't import app components | dependency-cruiser |
| Parse input with Zod, not `Number()` | Custom oxlint rule |
| A route doesn't query data owned by a module | Boundary check |
| Every new module must have tests | File-system check |

Let's understand each.

**1. Dependency-cruiser**

Prevents incorrect dependencies.

Example:

```text
Server Module
      |
      X
      |
UI Component
```

Server-side code should not depend on UI components.

A dependency-cruiser rule can detect this automatically.

**2. Custom oxlint rule**

The instructor wants developers to use Zod for input parsing rather than directly using `Number()`.

Example:

Avoid:

```javascript
const age = Number(request.age);
```

Prefer:

```javascript
const schema = z.object({
  age: z.coerce.number()
});

const result = schema.parse(request);
```

The custom lint rule helps enforce the intended pattern.

**3. Module boundary check**

The purpose is to ensure routes don't directly query data owned by another module.

Instead, routes should interact through the appropriate module interface.

**4. File-system test check**

Every module should have a tests directory containing tests.

For example:

```text
modules/
    student/
        index.ts
        service.ts
        tests/
            service.test.ts

    lesson/
        index.ts
        service.ts
        tests/
            service.test.ts
```

A script can verify this structure.

### Why is this powerful?

Once these checks are added to the repository, future agents can discover and follow them.

The repository itself becomes a source of instructions and enforcement.

---

## 7. Judgment-Based Rules Belong in Coding Standards

Not every engineering decision can be enforced with a simple script.

The Retro identifies three rules.

### Rule 1: Key a controlled field by the entity it edits

Suppose we have:

```text
Lesson A
    Draft Note A

Lesson B
    Draft Note B
```

If the controlled field is incorrectly shared, updating Lesson A could overwrite Lesson B's note.

The coding standard should ensure that controlled fields are keyed by the entity they modify.

### Rule 2: Client and server should share normalization logic

Suppose the client trims whitespace differently from the server.

This can cause problems with:

- Validation.
- Input length.
- Form state.
- Unsaved changes.

The solution is to share one normalization function.

```javascript
function normalizeInput(value) {
  return value.trim();
}
```

Both client and server should use the same logic.

### Rule 3: A PR that reverses a WHY comment should say so

This requires a little more explanation.

A WHY comment explains why a particular implementation or product decision exists.

For example:

```javascript
// Keep the note below the video so students can write
// while watching the lesson.
```

If a PR moves the note above the video, it reverses the original decision.

The PR should explicitly explain why the decision changed.

We'll revisit this in Section 10.

---

## 8. Problems 4–6: Browser Installation, Sign-in and Screenshots

The Retro also identifies inefficiencies in the actual agent execution.

### Problem 1: agent-browser installed repeatedly

Both implementation and review runs attempted to use `agent-browser`.

But the tool wasn't installed.

So the agents independently:

1. Tried to execute agent-browser.
2. Discovered it wasn't installed.
3. Installed it.
4. Executed `agent-browser install`.
5. Downloaded Chromium.

This is wasteful.

### Solution: Install once and cache it

The instructor adds a workflow step.

```yaml
- name: Cache agent-browser's Chrome
  uses: actions/cache@v4
  with:
    path: ~/.agent-browser/browsers
    key: agent-browser-0.27.0-${{ runner.os }}

- name: Install agent-browser
  run: |
    npm install -g agent-browser@0.27.0
    agent-browser install
```

Let's understand caching.

Without caching:

```text
Run 1 → Download Chrome
Run 2 → Download Chrome
Run 3 → Download Chrome
```

With caching:

```text
Run 1 → Download Chrome → Save Cache

Run 2 → Restore Cache

Run 3 → Restore Cache
```

This reduces execution time.

### Problem 2: Repeated sign-in investigation

Both agents independently figured out how to sign in as an enrolled student.

The instructor adds a dedicated sign-in section to the instructions.

Now future agents can follow the documented process.

### Problem 3: Useless screenshots

The reviewer generated screenshots that didn't provide meaningful evidence.

The instructor updates the review prompt:

- Screenshot the changes made by the reviewer.
- Check the PR's after-state in the browser.

The objective is to produce useful visual evidence rather than screenshots for the sake of screenshots.

---

## 9. Understanding WHY Comments and ADRs

This is an important architectural discussion.

The instructor asks the agent:

```text
Tell me about the why comments now.
```

The agent explains that the original code contained a product decision.

```javascript
// The note sits under the video so the student can write
// while watching.
```

The implementer moved the note and deleted the comment.

The problem is that the original product decision disappeared without explanation.

### What is the proposed rule?

If a PR reverses a decision recorded in a WHY comment:

1. Mention the reversal in the PR description.
2. Explain why the decision changed.
3. Replace the old comment with the new reason if necessary.

### But the instructor disagrees with keeping WHY comments.

He suggests using ADRs instead.

**ADR = Architecture Decision Record.**

An ADR documents important architectural decisions, including:

- Context.
- Decision.
- Reasoning.
- Consequences.

For example:

```text
ADR-001: Positioning of Lesson Notes

Context:
Students need to write notes while watching videos.

Decision:
Lesson notes should appear below the video.

Reason:
Students should be able to watch the video and write
notes simultaneously.

Consequences:
The lesson page should preserve this layout.
```

Why prefer ADRs?

Because comments can become outdated when the implementation changes.

The instructor believes that important product and architectural decisions should be documented separately.

**Key takeaway:** Code comments explain code. ADRs preserve important architectural decisions.

---

## 10. Dropping an Automated Check

During implementation, the instructor discovers an issue.

There are already 24 routes that import both:

```text
A module
~/db
drizzle-orm
```

The proposed automated check would enforce that routes don't query module-owned data.

But implementing this check immediately would require a massive exemption list.

That defeats the purpose of introducing the check.

### What does the instructor do?

He changes the instructions:

```text
Okay, let's ditch the automated check for route doesn't
query module data and maybe put that in coding standards instead.
```

This is an important engineering lesson.

Don't introduce automated checks that create excessive technical debt from day one.

Instead:

- Document the desired architectural rule.
- Apply it to new code.
- Gradually improve existing code.
- Introduce automated enforcement when the repository is ready.

---

## 11. Correcting the AGENTS.md Instructions

The agent initially adds this instruction:

```md
Before you edit a large file, run
node scripts/check-file-tokens.js <file>.

If it fails, the split is part of your change.
```

The instructor doesn't want this.

Why?

Because it forces agents to execute the token check before every large-file edit.

He considers this too noisy.

He corrects the instruction.

The final version becomes:

```md
The pre-commit hook refuses any file over 5000 tokens,
including one you only touched, so editing a large file
means splitting it in the same change.
```

Notice the difference.

**Old instruction:**

Run a script before editing.

**New instruction:**

Understand that the pre-commit hook enforces the limit, so modifying an oversized file requires splitting it.

This communicates the constraint without introducing unnecessary work.

---

## 12. Caching agent-browser's Chrome

The instructor implements browser caching in GitHub Actions.

```yaml
- name: Cache agent-browser's Chrome
  uses: actions/cache@v4
  with:
    path: ~/.agent-browser/browsers
    key: agent-browser-0.27.0-${{ runner.os }}

- name: Install agent-browser
  run: |
    npm install -g agent-browser@0.27.0
    agent-browser install
```

Important concepts:

| Component | Purpose |
|---|---|
| `actions/cache@v4` | GitHub Actions caching |
| `path` | Directory containing downloaded browsers |
| `key` | Unique identifier for the cache |
| `runner.os` | Operating system of the runner |
| `agent-browser install` | Installs the browser |

The cache key includes the agent-browser version.

This is important because different versions may require different browser installations.

---

## 13. Creating the PR and Merging

The agent completes the work and creates a PR.

The PR includes:

- Improvements to reviewer behaviour.
- New automated checks.
- Updated coding standards.
- Documentation improvements.
- Evidence of testing.

The instructor also notes that each new check was tested using a throwaway file.

For example:

```text
Create a temporary file that violates the rule.

Run the check.

Verify that the check fails.

Remove the temporary file.
```

This is a useful way to verify that a newly introduced rule actually works.

One limitation: The agent didn't test the new workflow changes because those workflows only run from the main branch.

The instructor considers the change a two-way door.

### What is a two-way door?

A two-way-door decision is reversible.

If the change creates problems, it can be rolled back.

The blast radius is limited to the software factory itself.

After reviewing the PR, the instructor merges it.

```bash
git checkout main
git pull
```

---

# 14. The Most Important Concept: Continuous Improvement of the Software Factory

This is the real purpose of the entire lesson.

Think about a traditional development process:

```text
Developer writes code
       |
       v
Code Review
       |
       v
Human identifies mistakes
       |
       v
Developer fixes mistakes
```

Now consider an autonomous software factory:

```text
Issue
  |
  v
Implementer Agent
  |
  v
Reviewer Agent
  |
  v
Human Review
  |
  v
Retro Agent
  |
  v
Improves:
  - Prompts
  - Coding Standards
  - Automated Checks
  - Workflows
  - Tool Installation
  |
  v
Future Implementer Runs
  |
  v
Better Implementations
```

The factory learns from its own execution history.

The instructor also mentions that retros don't have to examine just one PR.

You can ask the Retro Skill to examine:

```text
Look at the last 10 implement runs.

Identify repeated inefficiencies and suggest improvements.
```

Or:

```text
Look at the last 20 review runs.

Identify recurring review mistakes and recommend
new automated checks.
```

This allows you to identify patterns across multiple runs.

---

# 15. Important Concepts to Remember

| Concept | Meaning |
|---|---|
| Retro Skill | Analyzes previous agent runs and recommends improvements |
| Implementer Agent | Implements GitHub issues |
| Reviewer Agent | Reviews and potentially fixes implementations |
| Automated Review | AI-based code review |
| Automated Checks | Deterministic checks enforced by scripts or tools |
| Coding Standards | Engineering rules and guidelines |
| dependency-cruiser | Enforces dependency boundaries |
| oxlint | JavaScript/TypeScript linting tool |
| Zod | Schema validation library |
| AGENTS.md | Instructions for coding agents |
| ADR | Architecture Decision Record |
| GitHub Actions Cache | Reuses downloaded dependencies and browser binaries |
| Two-way Door | A reversible engineering decision |

## 16. How This Connects to the Previous Lessons

The lessons are building towards a complete autonomous software development system.

| Previous lesson | What you learned |
|---|---|
| Sandboxing the Factory | Isolate agents from sensitive environments |
| Secrets and Permissions | Control access to credentials and GitHub resources |
| First Implementer | Build an agent that implements issues |
| Implementer Workflow | Automate implementation through GitHub Actions |
| Splitting Build From Review | Separate implementation and review responsibilities |
| Diagnosing Bugs | Identify and fix implementation mistakes |
| Verifying Frontend Apps | Verify UI changes using browser automation |
| Retro A Run | Improve the factory using feedback from previous runs |

---

# 17. Practical Example: How You Would Implement This in Your Own Factory

Imagine you're building an autonomous software engineering system using GitHub Actions, an AI coding agent, and a reviewer.

Your first 10 PRs reveal:

| Repeated problem | Factory improvement |
|---|---|
| Agents forget to write tests | Add automated module-test check |
| Review summaries repeat comments | Improve reviewer prompt |
| Agents repeatedly install browsers | Cache browser installation |
| Server imports frontend components | Add dependency boundary rule |
| Agents use inconsistent validation | Add coding standards and lint rules |
| Reviewers don't fix obvious problems | Make reviewer more proactive |

You then update:

```text
.github/
    workflows/
        implement.yml
        review.yml

AGENTS.md

prompt.md

lint-rules/
    input.js

scripts/
    check-module-tests.js
    check-file-tokens.js
```

The next 10 PRs should benefit from these improvements.

This is how you progressively build a more reliable software factory.

---

## 18. Interview-Level Understanding

If someone asks:

**How can you continuously improve an autonomous coding agent system?**

A strong answer would be:

An autonomous coding system should have a feedback loop involving implementation, automated review, human review, and retrospective analysis.

After every set of agent runs, a retrospective process examines implementation and review histories to identify recurring issues, inefficiencies, and inconsistencies.

I would classify the findings into three categories:

1. **Prompt improvements:** Fix agent behaviour, such as duplicated review comments or insufficiently aggressive code reviews.
2. **Coding standards:** Document judgment-based engineering decisions that agents should follow.
3. **Automated checks:** Convert deterministic engineering rules into lint rules, dependency checks, and automated tests.

I would also optimize execution efficiency through dependency caching, browser caching, and better workflow orchestration.

The objective is to ensure that lessons learned from previous agent runs improve the behaviour and reliability of future runs.

---

### Final takeaway

There is one principle I would remember from this entire lesson:

**A good autonomous software factory doesn't just produce code. It continuously improves the process that produces the code.**

That is the difference between simply automating coding and building an autonomous software engineering system. Pasted text(20261202-151234).txt
