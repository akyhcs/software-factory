# Our First Automated Checks — Complete Explanation

This lesson introduces an important concept in AI-assisted software development:

**Don't just tell an AI agent how to write good code. Build automated checks that prevent it from committing bad code.**

In previous lessons, we created coding standards and improved the architecture of the codebase. However, those standards were mostly instructions written in Markdown.

The problem is that AI agents don't always follow instructions perfectly.

This lesson solves that problem by introducing **automated checks using Git pre-commit hooks.**

Let's understand everything step by step.

---

# 1. What problem are we solving?

Imagine you're working with an AI coding agent.

You give it a task:

```text
Create a service that retrieves instructor analytics.
```

The agent might:
- Create a 1,500-line file.
- Forget to format the code.
- Write inconsistent code.
- Put multiple responsibilities into one file.
- Commit code that violates your coding standards.

You might already have a `CODING_STANDARDS.md` file containing instructions such as:

```markdown
## File Size

Files should not exceed 5,000 tokens.

## Formatting

All code must follow Prettier formatting.
```

But here's the problem:

**Writing a rule doesn't mean the rule is enforced.**

The agent can still create a 10,000-token file and commit it.

We need an automated mechanism that checks the code before allowing a commit.

That's what we're building.

---

# 2. What is a Git pre-commit hook?

First, understand the Git commit process.

Normally:

```text
Developer / AI Agent
        |
        v
    Edit files
        |
        v
    git add .
        |
        v
    git commit
        |
        v
    Commit created
```

Now imagine we introduce a pre-commit hook.

```text
Developer / AI Agent
        |
        v
    Edit files
        |
        v
    git add .
        |
        v
    git commit
        |
        v
  PRE-COMMIT HOOK
        |
        v
   Automated Checks
        |
        +------------------+
        |                  |
        v                  v
      PASS               FAIL
        |                  |
        v                  v
  Commit created      Commit blocked
```

A **pre-commit hook** is a script that Git automatically executes before creating a commit.

If the script succeeds, Git proceeds with the commit.

If the script returns a non-zero exit code, Git blocks the commit.

### Example

Suppose an AI agent creates:

```javascript
function calculateTotal(a,b){return a+b}
```

This code works, but it doesn't follow the expected formatting standards.

The pre-commit hook runs Prettier.

Prettier detects that the file isn't formatted correctly.

Output:

```text
Checking formatting...

src/utils.js
Code style issues found in the above file.

Commit rejected.
```

The AI agent must fix the formatting before committing.

This is an example of an automated feedback loop.

---

# 3. Why run checks at commit time instead of every file edit?

This is one of the most important ideas in the lesson.

An AI agent doesn't edit a file only once.

During a typical coding session, it might:

1. Create a file.
2. Modify an existing file.
3. Add a function.
4. Change imports.
5. Refactor the function.
6. Update tests.
7. Modify the original file again.

Suppose the agent makes 50 edits.

### Approach A: Run checks after every edit

```text
Edit 1 → Run checks
Edit 2 → Run checks
Edit 3 → Run checks
...
Edit 50 → Run checks
```

Problems:

- Repeated execution.
- Slower development.
- Repeated error messages.
- More unnecessary feedback.
- More token consumption when the agent processes check output.

### Approach B: Run checks before committing

```text
Edit 1
Edit 2
Edit 3
Edit 4
...
Edit 50
   |
   v
git commit
   |
   v
Run automated checks once
```

This is more efficient.

The agent can make several changes and then receive consolidated feedback.

**The principle: Batch feedback instead of interrupting every individual edit.**

---

# 4. Why are we using Prettier?

Prettier is an opinionated code formatter.

It automatically standardizes the appearance of source code.

For example, consider:

```javascript
const user={name:"John",age:25}
function getUser(){return user}
```

After formatting:

```javascript
const user = {
  name: "John",
  age: 25,
};

function getUser() {
  return user;
}
```

Both versions behave identically.

However, the second version is easier to read and maintain.

### Important Prettier commands

There are two commands you should understand.

**1. Format the code**

```bash
npx prettier --write .
```

This modifies files to follow Prettier formatting.

**2. Check the formatting**

```bash
npx prettier --check .
```

This checks whether files are formatted correctly.

It does not modify them.

For a pre-commit hook, we want:

```bash
npx prettier --check
```

Why?

Because we want to prevent incorrectly formatted code from being committed, not silently modify files during the commit process.

---

# 5. Why do we need a custom file-size check?

This is the interesting part of the lesson.

The instructor introduces a custom check that isn't a conventional linter rule.

The problem is that AI agents tend to create enormous files.

For example:

```text
instructor-analytics.ts
```

Imagine this file contains:

- Database queries.
- Business logic.
- Data transformations.
- Validation.
- Error handling.
- API response generation.
- Utility functions.

Eventually, it becomes 2,000 lines long.

Why is this problematic for AI agents?

### Problem 1: Context window consumption

AI models have a context window.

The context window determines how much information the model can process in a conversation or task.

Suppose a file contains 10,000 tokens.

If the agent needs to understand that file, it must process a significant amount of context.

Now imagine the agent needs to inspect five such files.

```text
File A: 10,000 tokens
File B:  8,000 tokens
File C: 12,000 tokens
File D:  9,000 tokens
File E:  7,000 tokens

Total: 46,000 tokens
```

A significant portion of the context window is consumed just understanding the existing code.

That leaves less room for:

- Requirements.
- Architecture.
- Reasoning.
- Implementation.
- Tests.
- Error messages.

### Problem 2: Difficult code navigation

Consider two designs.

**Design A: One enormous file**

```text
instructor-analytics/
    instructor-analytics.ts
```

Everything is inside one file.

**Design B: Multiple focused modules**

```text
instructor-analytics/
    |
    +-- index.ts
    |
    +-- services/
    |      |
    |      +-- analytics-service.ts
    |
    +-- repositories/
    |      |
    |      +-- analytics-repository.ts
    |
    +-- transformers/
    |      |
    |      +-- analytics-transformer.ts
    |
    +-- validators/
           |
           +-- analytics-validator.ts
```

Design B makes it easier for an AI agent to understand individual responsibilities.

This is also consistent with modular architecture and separation of concerns.

### The solution

Introduce a maximum file-size limit.

The lesson uses:

```text
Maximum file size = 5,000 tokens
```

If a file exceeds this limit, the pre-commit hook blocks the commit.

---

# 6. How do we calculate tokens without a tokenizer?

This is another important concept.

A proper tokenizer calculates the actual number of tokens for a particular model.

However, installing and executing a tokenizer for every commit would introduce unnecessary complexity.

Instead, the instructor suggests a cheap approximation:

```text
Estimated tokens = File size in bytes / 4
```

For example:

| File size | Estimated tokens |
|---|---:|
| 4,000 bytes | 1,000 |
| 8,000 bytes | 2,000 |
| 12,000 bytes | 3,000 |
| 16,000 bytes | 4,000 |
| 20,000 bytes | 5,000 |
| 24,000 bytes | 6,000 |
| 40,000 bytes | 10,000 |

Therefore:

```javascript
const estimatedTokens = fileSizeInBytes / 4;
```

Check:

```javascript
if (estimatedTokens > 5000) {
    throw new Error("File exceeds the maximum token limit");
}
```

Or mathematically:

```javascript
if (fileSizeInBytes > 20000) {
    // Reject the commit
}
```

**Important:** This is an approximation, not an actual token count. Different programming languages, content and model tokenizers produce different token-to-byte ratios.

For this exercise, approximation is sufficient.

---

# 7. What should happen when a file exceeds 5,000 tokens?

Simply displaying this error isn't very useful:

```text
Error: File too large.
```

Remember, our goal is to create a system that helps AI agents correct their own mistakes.

Therefore, the error should provide actionable guidance.

For example:

```text
PRE-COMMIT CHECK FAILED

File:
src/modules/instructor-analytics.ts

Estimated tokens: 7,500
Maximum allowed: 5,000

This file exceeds the maximum file-size limit.

Suggested actions:

1. Identify independent responsibilities.
2. Extract database operations into a repository.
3. Move business logic into a service.
4. Extract reusable transformations into utilities.
5. Keep the main module focused on orchestration.

Refactor the file and try committing again.
```

This is particularly useful when working with AI agents.

The agent receives the failure message and can use it to understand what needs to change.

This is called an **actionable feedback loop**.

---

# 8. How do we implement this technically?

Let's translate the lesson into an actual Node.js implementation.

We'll use:

- Git
- Husky
- Prettier
- Node.js
- A custom file-size checking script

### Step 1: Install dependencies

```bash
npm install --save-dev husky prettier
```

### Step 2: Initialize Husky

```bash
npx husky init
```

Husky helps manage Git hooks.

It allows us to execute scripts automatically when Git events occur.

For example:

```text
.git/
  |
  +-- hooks/
       |
       +-- pre-commit
```

### Step 3: Create the custom script

Create:

```text
scripts/check-file-size.js
```

Example:

```javascript
const { execFileSync } = require("child_process");
const fs = require("fs");

const MAX_FILE_SIZE = 20000;

const stagedFiles = execFileSync(
  "git",
  ["diff", "--cached", "--name-only", "--diff-filter=ACMR", "-z"],
  { encoding: "utf8" }
)
  .split("\0")
  .filter(Boolean);

let hasErrors = false;

for (const file of stagedFiles) {
  if (!fs.existsSync(file)) continue;

  const stats = fs.statSync(file);

  if (stats.size > MAX_FILE_SIZE) {
    const estimatedTokens = Math.ceil(stats.size / 4);

    console.error(`
PRE-COMMIT CHECK FAILED

File: ${file}
Estimated tokens: ${estimatedTokens}
Maximum tokens: 5000

Please split this file into smaller modules.

Suggested actions:
1. Identify separate responsibilities.
2. Extract business logic.
3. Move database operations into repositories.
4. Extract reusable functions.
5. Keep modules focused on a single responsibility.
`);

    hasErrors = true;
  }
}

if (hasErrors) {
  process.exit(1);
}

console.log("File-size check passed.");
```

Let's understand a few important lines.

**Getting staged files:**

```javascript
git diff --cached --name-only --diff-filter=ACMR
```

This retrieves files staged for the next commit.

The filters mean:

- A = Added
- C = Copied
- M = Modified
- R = Renamed

We don't want to check every file in the repository.

We only want to check files involved in the current commit.

**Checking file size:**

```javascript
const stats = fs.statSync(file);

if (stats.size > MAX_FILE_SIZE) {
```

`stats.size` returns the file size in bytes.

**Blocking the commit:**

```javascript
process.exit(1);
```

This returns a failure exit code.

Git interprets this as a failed pre-commit hook and blocks the commit.

### Step 4: Configure Prettier

Add this to `package.json`:

```json
{
  "scripts": {
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "check:file-size": "node scripts/check-file-size.js"
  }
}
```

### Step 5: Configure the pre-commit hook

Edit:

```text
.husky/pre-commit
```

Add:

```bash
npm run format:check
npm run check:file-size
```

Now every commit executes both checks.

The flow becomes:

```text
git commit
    |
    v
Husky pre-commit hook
    |
    +-------------------------+
    |                         |
    v                         v
Prettier check          File-size check
    |                         |
    v                         v
Formatting valid?       Below 5000 tokens?
    |                         |
    +------------+------------+
                 |
                 v
             Both pass?
              /     \
            Yes      No
             |        |
             v        v
          Commit    Reject
```

**Implementation note:** This is an illustrative implementation. For a production repository, ensure Prettier receives only staged files, handle filenames with spaces correctly, and account for partially staged files. Also, the example's `npm run format:check` checks the entire repository, so it may become slower as the repository grows.

---

# 9. Why must the hook execute in under three seconds?

The instructor explicitly mentions this requirement.

Imagine an AI agent is working on a large codebase.

Every commit triggers the hook.

If the hook takes 20 seconds, the agent has to wait after every commit.

This creates unnecessary overhead.

Our checks should be:

- Fast.
- Deterministic.
- Lightweight.
- Easy to understand.
- Actionable when they fail.

For example:

| Check | Expected behaviour |
|---|---|
| Prettier | Check staged files |
| File-size check | Calculate file sizes |
| Token estimation | Bytes divided by four |
| Error reporting | Show actionable guidance |

Avoid introducing expensive operations into pre-commit hooks.

For example, running a complete integration test suite on every commit might be unnecessary.

Those tests can run in CI instead.

---

# 10. Why does the lesson mention formatting the entire codebase?

Look at the third commit:

```text
format-codebase-with-prettier
```

This is an important implementation detail.

Imagine you introduce a Prettier check today.

Your repository already contains 200 files.

Some of those files are not formatted according to Prettier.

Now every time you try to commit a new file, the hook might fail because existing files are incorrectly formatted.

The solution is to perform a one-time formatting operation.

```bash
npm run format
```

This formats the entire codebase.

Then commit those formatting changes.

### But why skip the hook?

The lesson mentions committing with the hook skipped.

For example:

```bash
HUSKY=0 git commit -m "Format entire codebase with Prettier"
```

Why?

Because you might be introducing the formatting changes specifically to bring the repository into compliance with the new hook.

The one-time formatting commit is an intentional exception.

Afterward, normal commits must pass the checks.

**Important:** Skipping hooks should be an exceptional operation, not a normal development practice.

---

# 11. Understanding the three commits

The lesson provides a CommitMap with three commits.

These represent the progression of the exercise.

| Commit | What changes? | Purpose |
|---|---|---|
| `coding-standards-feedback-loops` | File-size rule exists as prose | Starting point |
| `husky-and-file-size-hook` | Husky and automated checks introduced | Enforce standards |
| `format-codebase-with-prettier` | Existing codebase formatted | Bring legacy files into compliance |

Let's understand the progression.

**Commit 1:**

You have coding standards, but they aren't automatically enforced.

**Commit 2:**

You introduce Husky and create automated checks.

Now commits are blocked if formatting or file-size rules are violated.

**Commit 3:**

You format the existing codebase so that it complies with the new formatting rule.

This is how a codebase evolves from manually documented standards to automated enforcement.

---

# 12. How does this connect to AI Agent Engineering?

This is probably the most important takeaway from the entire lesson.

Previously, we discussed:

- Coding standards.
- Module boundaries.
- Making legacy code testable.
- Architecture improvements.
- Skills for improving codebases.

All these concepts help guide an AI agent.

But guidance alone is insufficient.

We need an environment that continuously provides feedback.

Consider this architecture:

```text
                 AI CODING AGENT
                        |
                        v
                  Modify Codebase
                        |
                        v
                    Git Commit
                        |
                        v
                 PRE-COMMIT HOOK
                        |
             +----------+----------+
             |                     |
             v                     v
        Prettier Check       File Size Check
             |                     |
             +----------+----------+
                        |
                        v
                  Validation Result
                        |
                +-------+-------+
                |               |
                v               v
               PASS            FAIL
                |               |
                v               v
             Commit       Return Feedback
                                |
                                v
                         AI Agent Understands
                                |
                                v
                          Fixes the Code
                                |
                                v
                          Tries Again
```

This is an example of a feedback-driven development environment.

The agent doesn't need to remember every coding rule perfectly.

The environment enforces important rules automatically.

## 13. What is the bigger engineering principle?

There are three levels of enforcing coding standards.

| Level | Mechanism | Example |
|---|---|---|
| Level 1 | Documentation | CODING_STANDARDS.md |
| Level 2 | Automated local checks | Husky pre-commit hooks |
| Level 3 | Repository-level enforcement | CI/CD pipeline |

These levels complement each other.

For example:

**Documentation**

```text
Every file should remain below 5,000 tokens.
```

**Pre-commit hook**

```text
Reject commits containing files over 5,000 tokens.
```

**CI/CD**

```text
Reject pull requests that violate repository standards.
```

This gives you multiple layers of protection.

One important distinction: a pre-commit hook can be bypassed, so critical rules should also be validated in CI.

---

# 14. Practical exercise: Verify all three scenarios

The lesson asks you to test three scenarios.

### Scenario 1: Badly formatted file

Create:

```javascript
const x={name:"John",age:25}
```

Stage it:

```bash
git add .
```

Commit:

```bash
git commit -m "Test formatting"
```

Expected result:

```text
Prettier check failed.

Commit rejected.
```

### Scenario 2: Oversized file

Create a file containing more than 20,000 bytes.

For example:

```bash
node -e "require('fs').writeFileSync('large.js', 'const x = 1;\n'.repeat(2000))"
```

Stage:

```bash
git add large.js
```

Commit:

```bash
git commit -m "Test file size"
```

Expected result:

```text
PRE-COMMIT CHECK FAILED

File: large.js
Estimated tokens: ...
Maximum tokens: 5000

Please split this file into smaller modules.
```

### Scenario 3: Correctly formatted small file

Create:

```javascript
function add(a, b) {
  return a + b;
}

module.exports = add;
```

Stage and commit:

```bash
git add .
git commit -m "Add utility function"
```

Expected result:

```text
Prettier check passed.
File-size check passed.

Commit created successfully.
```

---

# 15. What you should remember from this lesson

These are the most important concepts:

| Concept | What you should understand |
|---|---|
| Pre-commit hook | Executes checks before Git creates a commit |
| Husky | Helps configure and manage Git hooks |
| Prettier | Automatically formats JavaScript, TypeScript and other supported files |
| `--check` | Validates formatting without modifying files |
| `--write` | Formats and modifies files |
| Custom checks | Allow us to enforce rules beyond conventional linting |
| Token estimation | Approximately bytes / 4 |
| 5,000-token limit | Prevents excessively large files |
| Staged files | Files selected for the next commit |
| Exit code 1 | Signals failure and blocks the commit |
| Feedback loop | Gives the AI agent actionable feedback |
| CI/CD | Provides repository-level enforcement |

## My biggest takeaway

The fundamental idea behind this lesson is:

**Don't depend entirely on an AI agent following instructions. Design its development environment so that violating important engineering rules becomes difficult.**

For AI-assisted development, this is particularly important.

A good `CODING_STANDARDS.md` tells the agent what to do.

A good automated checking system verifies whether it actually did it.

And a good feedback loop tells the agent how to correct its mistakes.

That's the difference between simply asking AI to write good code and engineering an environment that consistently produces better code.
