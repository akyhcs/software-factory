# Verifying Frontend Apps – Complete Explanation

This lesson demonstrates how to make an AI coding agent **verify frontend changes using a real browser instead of relying only on code inspection or automated unit tests.**

The central idea is:

> An AI agent should reproduce the bug, implement the fix, verify the fix in a browser, and provide visual evidence in the PR.

Let's break it down.

## 1. What problem are we solving?

The application has a DevUI user switcher.

It has two bugs:

1. When you select a different user, the dropdown remains open.
2. When you click outside the dropdown, it doesn't close.

Expected behaviour:

| Action | Expected result |
|---|---|
| Click the user switcher | Dropdown opens |
| Select a user | Dropdown closes |
| Click outside the dropdown | Dropdown closes |
| Click the switcher again | Dropdown opens |

The developer asks the AI agent to fix these issues and create a PR with screenshots as evidence.

This is important because the agent isn't simply asked to modify code. It is asked to demonstrate that the bug exists and that its fix works.

---

## 2. What is agent-browser?

`agent-browser` allows an AI coding agent to interact with a real browser.

Instead of guessing how the frontend behaves by reading React components, the agent can:

- Open the application.
- Click buttons.
- Select dropdown options.
- Fill forms.
- Navigate between pages.
- Take screenshots.
- Verify expected UI behaviour.

Think of it as giving the AI agent a mouse, keyboard and browser.

### Traditional AI coding workflow

```text
User Request
     |
     v
AI reads source code
     |
     v
AI modifies React component
     |
     v
AI runs unit tests
     |
     v
Creates PR
```

The problem is that unit tests might pass even when the actual UI interaction is broken.

### Browser-enabled AI workflow

```text
User Request
     |
     v
AI reads source code
     |
     v
AI opens application
     |
     v
Reproduces the bug
     |
     v
Modifies React component
     |
     v
Opens application again
     |
     v
Tests the fix using browser
     |
     v
Captures screenshots
     |
     v
Creates PR with evidence
```

**Key difference:** The agent validates the actual user experience, not just the implementation.

---

## 3. How does the agent reproduce the bug?

The agent reads the `AGENTS.md` file.

This file contains instructions for coding agents working in the repository.

For example, it might explain:

- How to start the development server.
- How to use `agent-browser`.
- How to navigate the application.
- How to take screenshots.
- Which testing commands to execute.

The agent follows those instructions and opens the DevUI.

It performs two actions:

**Test 1: Select a user**

1. Open the user switcher.
2. Click another user.
3. Observe whether the dropdown closes.

Result: The dropdown remains open.

**Test 2: Click outside**

1. Open the user switcher.
2. Click somewhere outside the dropdown.
3. Observe whether the dropdown closes.

Result: The dropdown remains open.

Now the agent has established that both bugs actually exist.

This is called **bug reproduction**.

Why is this important?

Imagine the agent misunderstood the requirement and fixed a different issue.

Without reproducing the original bug, it might produce a technically valid code change that doesn't solve the user's problem.

---

## 4. Understanding the actual React implementation

Now let's understand the most important part of the solution.

The agent introduces three things:

1. `useRef`
2. `useEffect`
3. `pointerdown` event listener

### A. useRef

```tsx
const switcherRef = useRef<HTMLDivElement>(null);
```

What does this do?

`useRef` gives us a reference to a DOM element.

Here, we want to track the entire user switcher container.

For example:

```tsx
<div className="relative" ref={switcherRef}>
  <button>
    Select User
  </button>

  {open && (
    <div>
      <button>User 1</button>
      <button>User 2</button>
    </div>
  )}
</div>
```

The reference points to the wrapping `div`.

Conceptually:

```text
switcherRef
     |
     v
  Parent Div
     |
     |---- Select User Button
     |
     |---- Dropdown
              |
              |---- User 1
              |
              |---- User 2
```

Now React can access the actual DOM element through:

```tsx
switcherRef.current
```

Why do we need this?

Because we need to determine whether a click happened inside or outside the switcher.

### B. useEffect

```tsx
useEffect(() => {
  if (!open) return;

  function handlePointerDown(event: PointerEvent) {
    if (!switcherRef.current?.contains(event.target as Node)) {
      setOpen(false);
    }
  }

  document.addEventListener("pointerdown", handlePointerDown);

  return () =>
    document.removeEventListener("pointerdown", handlePointerDown);

}, [open]);
```

Let's understand this step by step.

**Step 1: Check whether the dropdown is open**

```tsx
if (!open) return;
```

If the dropdown is closed, we don't need to listen for outside clicks.

This avoids attaching unnecessary event listeners.

**Step 2: Create an event handler**

```tsx
function handlePointerDown(event: PointerEvent) {
```

This function executes whenever a pointer interaction starts.

Pointer events support:
- Mouse.
- Touch.
- Pen/stylus.

**Step 3: Determine whether the click happened outside**

```tsx
if (!switcherRef.current?.contains(event.target as Node)) {
  setOpen(false);
}
```

This is the most important condition.

Let's understand `contains()`.

Suppose the DOM looks like this:

```text
Document
   |
   |---- Header
   |
   |---- DevUI Switcher
   |        |
   |        |---- Select User
   |        |
   |        |---- Dropdown
   |                 |
   |                 |---- User 1
   |                 |---- User 2
   |
   |---- Main Content
```

Consider two scenarios.

**Scenario 1: User clicks inside the dropdown.**

```tsx
switcherRef.current.contains(event.target)
```

Result:

```text
true
```

Therefore:

```tsx
setOpen(false);
```

doesn't execute.

The dropdown stays open.

**Scenario 2: User clicks outside the dropdown.**

For example, the user clicks Main Content.

```tsx
switcherRef.current.contains(event.target)
```

Result:

```text
false
```

Therefore:

```tsx
setOpen(false);
```

executes.

The dropdown closes.

This is commonly called the **click-outside pattern** in frontend development.

### C. Registering the event listener

```tsx
document.addEventListener("pointerdown", handlePointerDown);
```

We attach the event listener to the entire document.

Why document?

Because we want to detect clicks anywhere on the page, not just clicks inside the switcher.

### D. Cleanup function

```tsx
return () =>
  document.removeEventListener("pointerdown", handlePointerDown);
```

This is extremely important.

Whenever the dropdown closes or the effect needs to run again, React cleans up the previous event listener.

Without proper cleanup, we could accumulate multiple event listeners.

For example:

```text
Open dropdown
    |
    v
Attach listener 1

Close dropdown
    |
    v
Remove listener 1

Open dropdown
    |
    v
Attach listener 2

Close dropdown
    |
    v
Remove listener 2
```

This prevents unnecessary event listeners and potential memory leaks.

### E. Dependency array

```tsx
}, [open]);
```

Why is `open` included?

Because the event listener should exist only when the dropdown is open.

Whenever `open` changes, React runs the effect again.

| open | Behaviour |
|---|---|
| false | No listener attached |
| true | Listener attached |
| false again | Previous listener removed |

This makes the implementation efficient.

---

## 5. How does selecting a user close the dropdown?

The agent also modifies the Form component.

```tsx
<Form
  key={user.id}
  method="post"
  onSubmit={() => setOpen(false)}
  action={`/api/switch-user?redirectTo=${encodeURIComponent(location.pathname + location.search)}`}
>
```

The important part is:

```tsx
onSubmit={() => setOpen(false)}
```

When the user submits the form:

1. The submit event fires.
2. `setOpen(false)` executes.
3. The dropdown closes.
4. The form continues its normal submission process.

Notice that this solves a different problem from the outside-click listener.

We now have two independent mechanisms:

| Mechanism | Responsibility |
|---|---|
| `onSubmit` | Closes dropdown after selecting a user |
| `pointerdown` | Closes dropdown after clicking outside |

Together, they solve both bugs.

---

## 6. Why are before-and-after screenshots important?

This is arguably the most valuable concept in the entire lesson.

The agent produces visual evidence.

| Test case | Before fix | After fix |
|---|---|---|
| Select another user | Dropdown remains open | Dropdown closes |
| Click outside | Dropdown remains open | Dropdown closes |

Why capture screenshots before fixing the bug?

Because the reviewer can verify two things:

1. The agent correctly understood and reproduced the original problem.
2. The agent successfully fixed the problem.

Without before screenshots, we only know that the final UI looks correct.

We don't necessarily know whether the agent reproduced the original issue.

**Before-and-after evidence establishes a connection between the original bug and the implemented solution.**

---

## 7. Why does verification benefit from higher model effort?

The lesson introduces an interesting concept: verification quality depends on how much effort the model spends validating its work.

Consider two approaches.

**Low-effort verification:**

```text
Modify code
   |
   v
Run tests
   |
   v
Tests pass
   |
   v
Create PR
```

**High-effort verification:**

```text
Understand requirement
   |
   v
Reproduce original bug
   |
   v
Capture screenshot
   |
   v
Modify code
   |
   v
Reopen application
   |
   v
Test each scenario
   |
   v
Capture screenshots
   |
   v
Compare before and after
   |
   v
Create PR
```

The second approach produces stronger evidence.

The agent also used approximately 38.1K tokens in this run.

The important takeaway is that browser verification doesn't necessarily have to be prohibitively expensive.

---

## 8. What is blast radius?

The lesson mentions that this change has a small blast radius.

Blast radius means:

**How much of the existing system could potentially be affected by a code change?**

For example:

| Change | Potential blast radius |
|---|---|
| Fix DevUI dropdown | Small |
| Modify shared dropdown component | Medium |
| Modify global authentication logic | Large |
| Modify database architecture | Very large |

Here, the changes are restricted to the DevUI switcher.

The implementation doesn't modify global authentication or application-wide navigation.

Therefore, the potential impact is limited.

The lesson also calls this a two-way door.

A two-way door means a decision that can be reversed relatively easily.

If the implementation causes problems, we can revert the small code change.

---

# 9. The bigger concept: AI-assisted frontend verification

Let's connect everything to the broader software engineering workflow.

In traditional development, developers manually:

- Reproduce bugs.
- Inspect the frontend.
- Modify components.
- Test browser interactions.
- Capture screenshots.
- Document changes in PRs.

With browser-enabled coding agents, these activities can be automated.

The agent becomes capable of performing a complete development and verification cycle.

### Recommended workflow

```text
             USER REQUEST
                  |
                  v
          UNDERSTAND THE BUG
                  |
                  v
           INSPECT CODEBASE
                  |
                  v
          REPRODUCE THE BUG
                  |
                  v
         CAPTURE BEFORE IMAGE
                  |
                  v
           IMPLEMENT FIX
                  |
                  v
           RUN AUTOMATED TESTS
                  |
                  v
         VERIFY USING BROWSER
                  |
                  v
          CAPTURE AFTER IMAGE
                  |
                  v
          COMPARE THE RESULTS
                  |
                  v
             CREATE PR
                  |
                  v
       ATTACH VISUAL EVIDENCE
                  |
                  v
           HUMAN REVIEW
```

## 10. Important concepts to remember

| Concept | Meaning |
|---|---|
| `agent-browser` | Allows AI agents to interact with a real browser |
| `AGENTS.md` | Repository-specific instructions for AI agents |
| `useRef` | References a DOM element |
| `useEffect` | Manages side effects and lifecycle-related behaviour |
| `pointerdown` | Detects mouse, touch and pen pointer interactions |
| `contains()` | Checks whether a DOM element contains another element |
| Event listener cleanup | Prevents unnecessary listeners from remaining attached |
| Browser verification | Tests actual frontend behaviour |
| Before-and-after screenshots | Visual evidence that the bug was reproduced and fixed |
| Blast radius | Potential scope of impact of a code change |
| Two-way door | A reversible engineering decision |

---

## 11. How this connects to Agentic Engineering

This lesson is part of a much bigger shift in software engineering.

Earlier, AI coding agents primarily generated code.

Now, we want agents to perform complete engineering tasks.

For example, imagine asking an agent:

```text
Fix the checkout button.

The button currently allows users to submit
the form multiple times.

Please:

1. Reproduce the issue in the browser.
2. Identify the root cause.
3. Implement a fix.
4. Add automated tests.
5. Verify the fix in the browser.
6. Capture before-and-after screenshots.
7. Create a PR with evidence.
```

The agent should independently execute the entire workflow.

This is the foundation of an AI-driven software factory.

**The real goal isn't to make AI generate code faster. It's to make AI deliver verified software changes with evidence.**

### My key takeaway from this lesson

There are three levels of AI coding maturity:

1. **Code generation:** AI writes code based on instructions.
2. **Code verification:** AI runs tests and checks whether its implementation works.
3. **Evidence-driven engineering:** AI reproduces the problem, verifies the solution in the real environment, and provides evidence for human review.

The third level is what this lesson is teaching.

It is particularly important when building agentic software engineering systems where multiple agents generate and submit PRs at scale.
