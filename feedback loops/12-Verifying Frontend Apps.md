# Verifying Frontend Apps – Complete Explanation

This lesson teaches an important concept in AI-assisted software engineering:

**An AI coding agent should not just read frontend code and assume the application works. It should open the application in a real browser, reproduce the bug, implement the fix, and verify the result visually.**

The main tool introduced here is **`agent-browser`**.

Let's understand the lesson step by step.

---

# 1. What problem are we solving?

The application has a DevUI panel containing a feature called **Switch user**.

Consider this workflow:

1. Open the application.
2. Open the DevUI panel.
3. Click Switch user.
4. A list of users appears.
5. Select another user.
6. The application switches to that user.

However, there is a UI bug.

After selecting a user:
- The user list remains open.
- Clicking outside the panel doesn't close it.
- The user must click Switch user again to close the list.

This is a frontend interaction bug.

The important question is:

**How can an AI agent identify and fix a UI bug that might not be obvious from reading the source code?**

The answer is browser automation.

# 2. What is agent-browser?

[agent-browser GitHub repository](https://github.com/vercel-labs/agent-browser?utm_source=chatgpt.com) is a browser automation tool that allows an AI agent to interact with a real browser.

Think of it as giving the AI agent a pair of eyes and hands.

Without a browser, an agent can:
- Read React components.
- Understand event handlers.
- Inspect CSS.
- Modify TypeScript code.
- Run automated tests.

But it cannot directly observe how the application behaves visually.

With `agent-browser`, it can:

| Capability | What it does |
|---|---|
| Open | Opens a webpage |
| Snapshot | Captures the page's accessible structure |
| Click | Clicks buttons and other elements |
| Fill | Enters text into input fields |
| Get text | Reads visible text |
| Screenshot | Captures the current browser screen |

For example:

```bash
agent-browser open http://localhost:3000
```

Opens the application.

```bash
agent-browser snapshot
```

Inspects the current page structure.

```bash
agent-browser screenshot
```

Captures a screenshot.

The agent can use these commands to reproduce and investigate frontend problems.

### Important distinction

`agent-browser` is a native Rust CLI that drives Chrome directly.

It does not use Playwright internally.

It provides browser interaction capabilities without requiring the agent to use Playwright.

---

# 3. How does the agent learn to use agent-browser?

This is where the lesson connects to an earlier concept: **AGENTS.md and Context Pointers.**

The repository contains:

```text
project/
│
├── AGENTS.md
│
├── docs/
│   └── agents/
│       └── agent-browser.md
│
└── app/
    └── components/
        └── dev-ui.tsx
```

There are two important files.

### A. AGENTS.md

This file contains instructions for AI coding agents.

It has an `agent-browser` section that tells the agent where to find browser-specific instructions.

For example, conceptually:

```md
## Browser Automation

Before using agent-browser,
read:

docs/agents/agent-browser.md
```

Notice that it doesn't contain every browser instruction.

It simply points the agent to the appropriate documentation.

This is called a **Context Pointer**.

### B. docs/agents/agent-browser.md

This file contains detailed instructions about using the browser in this particular project.

For example:
- How to start the application.
- Which URL to open.
- How to interact with the DevUI.
- How to capture screenshots.
- How to verify frontend changes.

Why separate these instructions?

Because putting every tool's documentation inside AGENTS.md would make it unnecessarily large.

Instead:

```text
AGENTS.md
    |
    | Context Pointer
    |
    v
docs/agents/agent-browser.md
    |
    v
Detailed browser instructions
```

**Key takeaway:** AGENTS.md tells the agent where to look. The dedicated documentation tells it how to perform the task.

---

# 4. Reproducing the bug

Before fixing a bug, the agent should reproduce it.

This is an important software engineering principle.

The workflow is:

```text
Start application
       |
       v
Open browser
       |
       v
Open DevUI
       |
       v
Click Switch user
       |
       v
Select a user
       |
       v
Observe the result
       |
       v
Confirm the bug
```

The agent should capture a screenshot showing that the user list remains open.

This screenshot becomes the **before evidence**.

Why is this important?

Because sometimes developers misunderstand bug descriptions.

If the agent cannot reproduce the issue, it might:
- Modify the wrong component.
- Fix an unrelated problem.
- Introduce unnecessary code.
- Claim the issue is resolved without actually fixing it.

Reproducing the bug reduces these risks.

---

# 5. How should the agent fix the bug?

The agent needs to investigate the component responsible for the Switch user interaction.

The relevant component is:

```text
app/components/dev-ui.tsx
```

Since the issue involves the user list remaining open, the agent should investigate:

1. How the Switch user dropdown is opened.
2. How user selection is handled.
3. Whether the dropdown's open state is updated after selection.
4. Whether clicking outside the dropdown triggers a close operation.

For example, imagine the component maintains this state:

```tsx
const [isUserListOpen, setIsUserListOpen] = useState(false);
```

Opening the list:

```tsx
setIsUserListOpen(true);
```

Selecting a user should also close the list:

```tsx
const handleUserSelection = (user) => {
  switchUser(user);

  setIsUserListOpen(false);
};
```

This is an illustrative implementation, not necessarily the exact solution in the lesson.

The important concept is that **the user selection interaction must correctly update the dropdown's visibility state.**

The agent should also investigate why clicking outside doesn't close the list.

---

# 6. Why does the lesson require before-and-after screenshots?

This is probably the most important engineering practice introduced in this lesson.

The agent should provide two screenshots.

### Before screenshot

Shows:
- DevUI panel open.
- Switch user list open.
- A user selected.
- User list still visible.

This proves that the bug existed.

### After screenshot

Shows:
- User successfully switched.
- User list automatically closed.
- The UI is behaving correctly.

This provides visual evidence that the fix works.

The workflow becomes:

```text
       Identify Bug
            |
            v
    Reproduce in Browser
            |
            v
     Before Screenshot
            |
            v
       Inspect Code
            |
            v
       Fix the Bug
            |
            v
    Verify in Browser
            |
            v
      After Screenshot
            |
            v
        Create PR
```

This is much stronger than simply asking an AI agent to modify a React component.

---

# 7. What is the role of the PR skill?

The lesson mentions that the repository already has a PR skill.

A PR (Pull Request) is a request to merge code changes into another branch.

The PR skill requires evidence.

In this exercise, that evidence includes:
- Before screenshot.
- After screenshot.
- Explanation of the bug.
- Description of the implemented fix.

Why?

Because a reviewer should not have to blindly trust the AI agent.

The reviewer can inspect the screenshots and understand whether the change actually solves the problem.

This introduces an important principle:

**AI-generated code should come with evidence that the code works.**

---

# 8. Understanding the complete workflow

Let's combine everything.

| Step | What happens | Purpose |
|---|---|---|
| 1 | Read AGENTS.md | Understand repository instructions |
| 2 | Read agent-browser.md | Learn browser automation instructions |
| 3 | Start the application | Make the frontend accessible |
| 4 | Open browser | Allow the agent to interact with the app |
| 5 | Reproduce bug | Understand actual behaviour |
| 6 | Capture screenshot | Record the original issue |
| 7 | Inspect React component | Identify the underlying problem |
| 8 | Implement fix | Correct the component |
| 9 | Verify using browser | Confirm expected behaviour |
| 10 | Capture screenshot | Record successful behaviour |
| 11 | Create PR | Submit changes with evidence |

---

# 9. How is this different from traditional frontend testing?

There are three different approaches worth understanding.

| Approach | What it verifies | Example |
|---|---|---|
| Unit testing | Individual functions and logic | Jest/Vitest |
| Integration testing | Interactions between components | React Testing Library |
| Browser verification | Actual application behaviour | agent-browser |

For example:

Suppose a dropdown has a function that closes it when a user is selected.

A unit test might verify that the function calls `setIsUserListOpen(false)`.

An integration test might verify that selecting a user updates the component state.

But browser verification can check whether the dropdown actually disappears in the running application.

These approaches complement each other. Browser automation does not replace unit or integration tests.

---

# 10. The bigger concept: Giving AI agents the ability to verify their own work

Look at how the lessons in this course connect.

| Previous lesson | Capability introduced |
|---|---|
| Data Sources | Give agents access to external information |
| Automated Checks | Automatically validate code |
| Custom Lint Rules | Enforce project-specific coding standards |
| Mutation Testing | Verify whether tests detect bugs |
| Diagnosing Bugs | Identify and fix code-level problems |
| Verifying Frontend Apps | Verify actual frontend behaviour using a browser |

There is a clear progression.

Initially, an AI agent can read and write code.

Then we give it:
- Project-specific instructions.
- External data sources.
- Automated validation.
- Browser access.
- Evidence requirements.

Eventually, the agent can independently perform a development workflow.

## 11. What should you remember from this lesson?

There are five important takeaways:

1. **Code correctness doesn't guarantee UI correctness.** A React component can look correct in code but behave incorrectly in the browser.

2. **Give agents browser access.** Tools like `agent-browser` allow agents to interact with actual applications.

3. **Use context pointers.** Keep AGENTS.md concise and move detailed tool instructions into dedicated documentation.

4. **Reproduce before fixing.** The agent should observe the bug before modifying code.

5. **Demand verification evidence.** Before-and-after screenshots make AI-generated changes easier to review.

### My recommended mental model

Think of an AI coding agent as a junior developer.

A developer shouldn't simply say:

"I changed the code. It should work."

Instead, they should say:

"I reproduced the bug, identified the root cause, implemented the fix, tested the interaction, and attached screenshots demonstrating the result."

**That is exactly the engineering behaviour this lesson is trying to teach AI agents.**
