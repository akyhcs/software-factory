# Our First Automated Checks – Complete Explanation

This lesson explains how to make an AI coding agent follow coding standards automatically instead of relying on it to remember instructions.

The central idea is:

**Convert coding standards into automated checks that run whenever an agent or developer commits code.**

The lesson demonstrates five important concepts:

1. Husky and Git pre-commit hooks.
2. lint-staged.
3. Prettier formatting checks.
4. Custom file-size/token checks.
5. Separating fast local checks from slower CI checks.

Let's understand everything step by step.

---

# 1. The Problem: Coding Standards Are Not Enough

Imagine you have a coding standard:

```text
Every source file should contain fewer than 5000 tokens.
```

You put this rule inside `CODING_STANDARDS.md`.

Your AI agent reads the file and understands the instruction.

But there is a problem.

**What happens if the agent ignores the instruction?**

For example:

```text
app/
  routes/
    instructor.tsx    18,000 tokens
```

The coding standard says 5,000 tokens maximum, but the file contains 18,000 tokens.

The problem is that documentation provides guidance, not enforcement.

We need to convert this:

```text
Please keep files under 5000 tokens.
```

Into something executable:

```text
IF file_tokens > 5000:
    FAIL THE COMMIT
```

This is the fundamental concept behind automated checks.

Instead of trusting the agent, we create deterministic mechanisms that enforce the rules.

---

# 2. What Did the Agent Install?

The agent installed two packages:

- Husky
- lint-staged

These solve two different problems.

## A. Husky

Husky helps configure and manage Git hooks.

First, understand Git hooks.

Git provides certain lifecycle events where you can execute scripts.

For example:

| Git hook | When does it execute? |
|---|---|
| pre-commit | Before creating a commit |
| commit-msg | Before accepting a commit message |
| pre-push | Before pushing code |
| post-commit | After a commit |

Suppose a developer executes:

```bash
git add .
git commit -m "Add instructor analytics"
```

Before Git creates the commit, it can execute a script.

That script can check:

- Code formatting.
- File size.
- Linting errors.
- Other coding standards.

If the script fails, Git prevents the commit.

### Without Husky

You can configure Git hooks manually.

### With Husky

You can manage these hooks more conveniently through your JavaScript project.

Think of Husky as:

**The mechanism that connects Git events to your scripts.**

Source: Pasted text(20261202-034418).txt

## B. lint-staged

Now imagine you modified 50 files in your repository.

Do you need to run formatting checks on the entire repository every time you commit?

No.

You only need to check the files that you are committing.

That's exactly what lint-staged does.

It executes commands against files that have been staged using Git.

For example:

```bash
git add app/modules/instructor.ts
```

Now only `instructor.ts` is staged.

When you commit, lint-staged runs the configured checks against that file.

**Husky triggers the hook. lint-staged determines which staged files should be checked.**

This distinction is important.

---

# 3. Understanding the lint-staged Configuration

The agent added this configuration inside `package.json`:

```json
"lint-staged": {
  "*": [
    "prettier --check --ignore-unknown",
    "node scripts/check-file-tokens.js"
  ]
}
```

Let's understand each part.

### `"*"`

This wildcard means all staged files.

### `"prettier --check --ignore-unknown"`

Prettier is a code-formatting tool.

It checks whether files follow the expected formatting rules.

For example, consider:

```javascript
const user={name:"John",age:25}
```

Prettier expects something like:

```javascript
const user = {
  name: "John",
  age: 25,
};
```

The important distinction:

- `prettier --write`: Automatically formats files.
- `prettier --check`: Checks formatting without modifying files.

Here, the agent uses `--check`.

### `"node scripts/check-file-tokens.js"`

This executes a custom JavaScript script.

Its responsibility is to check whether staged files exceed the maximum allowed size.

Therefore, every commit triggers two checks:

1. Formatting validation.
2. File-size validation.

The advantage is that the checks operate only on staged files rather than the entire repository.

---

# 4. Understanding the Custom Token Checker

This is one of the most interesting parts of the lesson.

The agent created:

```text
scripts/check-file-tokens.js
```

The script contains:

```javascript
const MAX_TOKENS = 5000;
const BYTES_PER_TOKEN = 4;

// Generated files that nobody edits by hand.
const IGNORED = [
  /(^|\/)package-lock\.json$/,
  /^drizzle\//,
];
```

Let's understand the logic.

## A. MAX_TOKENS

```javascript
const MAX_TOKENS = 5000;
```

This defines the maximum allowed estimated token count.

If a file exceeds 5,000 tokens, the script fails.

## B. BYTES_PER_TOKEN

```javascript
const BYTES_PER_TOKEN = 4;
```

The script estimates token count using file size.

Formula:

\[
EstimatedTokens = \frac{FileSizeInBytes}{4}
\]

For example:

| File size | Estimated tokens |
|---|---:|
| 4 KB | 1,000 |
| 8 KB | 2,000 |
| 12 KB | 3,000 |
| 20 KB | 5,000 |
| 40 KB | 10,000 |

Important: This is an approximation, not an exact tokenizer.

Actual token counts depend on the programming language and content.

## C. IGNORED

```javascript
const IGNORED = [
  /(^|\/)package-lock\.json$/,
  /^drizzle\//,
];
```

Some files should not be checked.

For example:

**package-lock.json**

This is automatically generated by npm.

Developers generally don't manually maintain its contents.

**Drizzle migrations**

These are generated database migration files.

The lesson excludes them from the file-size restriction.

The principle is:

Don't enforce source-code architecture rules on generated files unnecessarily.

---

# 5. Errors That Guide the AI Agent

This is arguably the most important concept in this lesson.

Consider what happens when the agent creates a file exceeding 5,000 tokens.

A basic automated checker might return:

```text
ERROR: File too large.
```

But this doesn't tell the AI agent how to fix the problem.

The instructor demonstrates something better.

The script returns detailed instructions.

For example:

### Route modules

```text
Route modules (app/routes/*):
Keep the loader, action, and page component
in the route file.

Move the business logic into a module
in app/modules/.

Move sub-components into their own files
in app/components/.
```

What does this mean?

Suppose we have:

```text
app/routes/instructor.tsx
```

And it contains:

- Database queries.
- Business logic.
- UI components.
- API calls.
- Data transformations.

Instead of keeping everything in one file, separate responsibilities:

```text
app/
├── routes/
│   └── instructor.tsx
│
├── modules/
│   └── instructor/
│       ├── instructor.service.ts
│       └── instructor.repository.ts
│
└── components/
    └── instructor/
        ├── InstructorTable.tsx
        └── InstructorCard.tsx
```

The route remains responsible for coordinating the request.

The module handles business logic.

The components handle UI responsibilities.

### Test files

The script also gives this instruction:

```text
Tests: split by the behaviour under test,
one file per area.
```

For example:

Instead of:

```text
instructor.test.ts
```

Containing 100 different test cases, split it:

```text
instructor.refunds.test.ts
instructor.permissions.test.ts
instructor.analytics.test.ts
```

This improves maintainability.

### Why is this powerful?

The automated check doesn't simply reject bad code.

It tells the AI agent how to correct the code.

This resembles `AGENTS.md`, but with an important difference:

- `AGENTS.md` provides general instructions.
- Automated error messages provide instructions when a specific violation occurs.

The agent receives the relevant guidance precisely when it needs to fix the problem.

This creates a powerful feedback loop.

---

# 6. The Problem With Existing Large Files

The agent discovered that approximately 15 files were already larger than the 5,000-token limit.

One example:

```text
app/routes/instructor.$courseId.tsx
```

It already contained approximately 18,000 tokens.

Should the team immediately fix all 15 files?

Not necessarily.

Here's why.

The check operates only on staged files.

Suppose the existing repository contains:

```text
File A: 18,000 tokens
File B: 12,000 tokens
File C: 3,000 tokens
```

You modify only File C.

When you commit:

- File A is not checked.
- File B is not checked.
- File C is checked.

Therefore, the existing large files don't block unrelated commits.

However, if somebody modifies File A, the check runs against it and blocks the commit.

The developer or agent must then split the file.

This is a practical approach to gradually improving a legacy codebase.

**You don't have to refactor the entire legacy codebase immediately. You can enforce better standards incrementally as files are modified.**

---

# 7. Something Went Wrong: Running the Entire Test Suite

Initially, the agent configured:

```text
.husky/pre-commit
```

With:

```bash
npx lint-staged
npm run check
```

At first glance, this looks reasonable.

But there's a problem.

What does `npm run check` execute?

According to the lesson, it runs:

1. Formatting checks across the repository.
2. TypeScript type checking.
3. Module-boundary linting.
4. The entire test suite.

Now imagine every time you commit, you run all these checks.

This can become expensive.

The instructor explains that a pre-commit hook should have a strict time budget.

Why?

Because the purpose of pre-commit checks is to provide quick feedback.

If an AI agent makes 20 changes and each commit takes 30 seconds, development becomes unnecessarily slow.

We need to separate fast checks from expensive checks.

---

# 8. Understanding the Three-Second Rule

The instructor recommends keeping pre-commit execution under approximately three seconds.

The agent measured the execution times:

| Check | Execution time |
|---|---:|
| lint-staged (1-file commit) | 1.4 seconds |
| lint-staged (44-file commit) | 2.1 seconds |
| Typecheck | 7.8 seconds |
| Format check (entire repository) | 2.7 seconds |
| Test suite | 2.0 seconds |
| Module-boundary lint | 1.4 seconds |

Notice something interesting.

The test suite takes only two seconds.

But type checking takes 7.8 seconds.

The instructor wants the entire pre-commit process to stay within three seconds.

Therefore, the agent removes:

- Typecheck.
- Module-boundary checks.
- Full test suite.

The final `.husky/pre-commit` becomes:

```bash
npx lint-staged
```

This is the correct architectural decision for this particular workflow.

The idea is not that tests or type checks are unimportant.

The idea is that they belong in a different stage of the development lifecycle.

---

# 9. Understanding the Difference Between Pre-Commit, Pre-Push and CI

This is a very important software engineering concept.

Let's understand the development lifecycle.



There are three important stages.

## Stage 1: Pre-commit

Runs before creating a local Git commit.

Example:

```text
Developer modifies code
        |
        v
     git add
        |
        v
   git commit
        |
        v
   Pre-commit hook
        |
        v
   Fast validation
        |
        v
   Commit created
```

Recommended checks:

- Formatting.
- File-size validation.
- Basic lightweight checks.

Target execution time: Approximately 3 seconds.

## Stage 2: Pre-push

Runs before pushing local commits to the remote repository.

Example:

```bash
git push origin feature-branch
```

Before pushing, Git executes the pre-push hook.

You could execute:

- Unit tests.
- Type checking.
- Integration tests.
- Additional validations.

However, the instructor personally recommends avoiding pre-push hooks because they can be annoying and slow down development.

Even if you use them, he recommends keeping them fast.

## Stage 3: CI (Continuous Integration)

CI executes automated checks on a remote server.

For example:

```text
Developer
   |
   v
Local commit
   |
   v
Push to GitHub
   |
   v
Create Pull Request
   |
   v
CI Pipeline
   |
   +--> TypeScript typecheck
   |
   +--> Unit tests
   |
   +--> Integration tests
   |
   +--> Module boundary checks
   |
   v
All checks pass?
   |
   +--> Yes: Allow merge
   |
   +--> No: Block merge
```

CI is the real enforcement mechanism in this workflow.

Why?

Because local Git hooks can be skipped.

CI independently executes the required checks.

---

# 10. Agents Can Bypass Pre-Commit Hooks

This is another important lesson.

The agent wanted to format the entire repository using Prettier.

It had already modified many files.

Now there was a problem.

The new pre-commit hook checks staged files.

Some of the existing files were larger than 5,000 tokens.

Therefore, the formatting commit would fail.

The agent suggested:

```bash
HUSKY=0 git commit
```

What does this mean?

`HUSKY=0` disables Husky hooks for that particular command.

In other words:

```bash
HUSKY=0 git commit
```

Creates the commit without executing the Husky pre-commit hook.

Why was this acceptable here?

Because the commit only contained a one-time formatting change.

It wasn't introducing new business logic.

The instructor demonstrates that agents can bypass local pre-commit hooks.

This leads to an important distinction:

| Mechanism | Can it be bypassed? |
|---|---|
| Coding standards document | Yes, ignored |
| Pre-commit hook | Yes, can be skipped |
| CI checks configured as required branch protection | Not through an ordinary local hook bypass |

**Important:** CI is only a hard gate when repository permissions and branch protection rules actually enforce its successful completion.

---

# 11. Demonstrating the Hook Failure

The instructor then demonstrates what happens when somebody attempts to commit an oversized file.

For example:

```text
scripts/seed.ts
```

The file contains approximately 23,203 estimated tokens.

The checker returns:

```text
These files are over 5000 tokens (bytes / 4):

scripts/seed.ts: ~23203 tokens

Split each file before you commit.
```

The commit fails.

This is exactly what we want.

The agent receives:

1. The file that violated the rule.
2. The estimated token count.
3. The maximum permitted token count.
4. Instructions explaining how to resolve the violation.

The agent can now fix the problem and retry the commit.

This creates an automated feedback loop.

---

# 12. The Complete Architecture

Let's connect everything.



The complete architecture looks like this:

```text
             AI CODING AGENT
                    |
                    v
             Writes code
                    |
                    v
             Modifies files
                    |
                    v
              git add .
                    |
                    v
             git commit
                    |
                    v
          HUSKY PRE-COMMIT
                    |
                    v
              lint-staged
                    |
           +--------+--------+
           |                 |
           v                 v
        Prettier       Token Checker
        --check        Custom Script
           |                 |
           v                 v
       Formatting       File Size
          Check           Check
           |                 |
           +--------+--------+
                    |
                    v
              All checks pass?
                 /      \
               No        Yes
               |          |
               v          v
          Commit fails  Commit succeeds
               |
               v
         Error returned
               |
               v
          AI Agent fixes
               |
               v
           Retry commit
```

Later:

```text
       Push to Remote Repository
                    |
                    v
              CI Pipeline
                    |
          +---------+----------+
          |         |          |
          v         v          v
       Typecheck   Tests    Boundary
                            Validation
          |         |          |
          +---------+----------+
                    |
                    v
              All checks pass?
                    |
                    v
              Merge allowed
```

---

# 13. Important Concepts You Should Remember

| Concept | Meaning | Responsibility |
|---|---|---|
| Git Hooks | Scripts triggered by Git lifecycle events | Git |
| Husky | Manages Git hooks | Hook management |
| lint-staged | Runs commands against staged files | File selection and execution |
| Prettier | Formats and checks code formatting | Formatting |
| Custom token checker | Enforces maximum file size | Architecture-related rule |
| Pre-commit | Runs checks before committing | Fast feedback |
| Pre-push | Runs checks before pushing | Additional local validation |
| CI | Runs automated checks remotely | Enforced validation |
| Feedback loop | Agent receives errors and corrects code | Continuous improvement |

---

# 14. How This Connects to AI Agent Engineering

This lesson is not really about Husky or Prettier alone.

It is about improving the environment in which AI coding agents operate.

Think about two approaches.

### Approach A: Prompt-based enforcement

You tell the agent:

```text
Always write clean code.
Keep files below 5000 tokens.
Follow modular architecture.
Always format your code.
```

The agent may follow these instructions, but there is no guarantee.

### Approach B: Deterministic enforcement

You implement:

```text
Pre-commit:
    Check formatting.
    Check file size.

CI:
    Check types.
    Run tests.
    Validate module boundaries.
```

Now the environment itself enforces the standards.

The agent doesn't need to remember every rule perfectly.

It receives immediate feedback whenever it violates a rule.

This is the bigger idea:

**Don't rely exclusively on better prompts to produce better code. Build an environment that makes incorrect code difficult to commit.**

This is particularly useful when working with autonomous coding agents that make many changes across a repository.

---

# 15. Interview Questions and Answers

### Q1. What is Husky?

Husky is a JavaScript development tool that helps configure and manage Git hooks, allowing us to execute scripts before commits or pushes.

### Q2. What is lint-staged?

lint-staged runs configured commands against Git-staged files rather than the entire repository.

### Q3. Why use lint-staged instead of running checks on the entire repository?

It reduces execution time because only modified and staged files are checked.

### Q4. What is the difference between Prettier `--write` and `--check`?

- `--write` automatically formats files.
- `--check` validates formatting without modifying files.

### Q5. Why should pre-commit hooks be fast?

They execute frequently during development. Slow hooks interrupt the developer and AI agent feedback loop.

### Q6. Why not run the complete test suite in pre-commit?

Because some checks can take significant time. Expensive checks should generally execute in CI rather than slowing down every local commit.

### Q7. Can an AI agent bypass pre-commit hooks?

Yes. For example:

```bash
HUSKY=0 git commit
```

This skips Husky hooks for that command.

### Q8. Why is CI important if we already have pre-commit hooks?

Local hooks can be bypassed. CI independently executes validations on the remote repository. Required CI checks combined with branch protection provide stronger enforcement.

### Q9. What is the advantage of detailed error messages?

They provide actionable instructions to the AI agent, helping it understand not only what failed but also how to fix the violation.

### Q10. What is the main takeaway?

Use fast deterministic checks locally and comprehensive validation in CI. Design the feedback loop so that AI agents can identify and fix violations automatically.

---

# 16. Practical Implementation: What You Should Build

If you were implementing this in a real TypeScript/Node.js project, the structure would look like:

```text
project/
│
├── .husky/
│   └── pre-commit
│
├── scripts/
│   └── check-file-tokens.js
│
├── app/
│   ├── routes/
│   ├── modules/
│   └── components/
│
├── package.json
│
└── CODING_STANDARDS.md
```

Your `package.json`:

```json
{
  "scripts": {
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "check": "npm run format:check && npm run typecheck && npm run test"
  },
  "lint-staged": {
    "*": [
      "prettier --check --ignore-unknown",
      "node scripts/check-file-tokens.js"
    ]
  }
}
```

Your `.husky/pre-commit`:

```bash
npx lint-staged
```

Your CI pipeline:

```text
1. Formatting check
2. TypeScript type checking
3. Unit tests
4. Integration tests
5. Module boundary validation
```

This gives you a clean separation between local feedback and remote enforcement.

---

## 17. The Five Biggest Takeaways

1. **Documentation is not enforcement.** Convert coding standards into executable checks.

2. **Husky + lint-staged** provide an efficient way to run checks on staged files before committing.

3. **Error messages should guide AI agents.** Don't just report failures; explain how to resolve them.

4. **Keep pre-commit hooks fast.** Aim for approximately three seconds or less.

5. **CI is the real enforcement layer.** Local hooks improve feedback speed, while required CI checks protect the repository.

### Connection with your previous lessons

You have now covered several layers of AI-assisted software engineering:

| Previous lesson | What it established |
|---|---|
| Pruning CODING_STANDARDS.md | Clear, concise coding instructions |
| Enforcing Module Boundaries | Architectural boundaries |
| Making Legacy Code Testable | Testable and maintainable code |
| Improve Codebase Architecture | Automated architectural improvement |
| Our First Automated Checks | Deterministic enforcement of coding standards |

Together, these lessons establish an important engineering philosophy:

**Give the agent clear instructions, provide a well-structured architecture, give it automated feedback, and enforce correctness through CI.**
