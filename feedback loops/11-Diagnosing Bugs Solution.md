# Diagnosing Bugs Solution — Explained

This lesson demonstrates an important concept in AI-assisted software development:

**An AI agent can debug much more effectively when it has access to the right data sources, tools, and feedback loops.**

Let's break down what happened, why the bug occurred, and what engineering concepts you should understand.

## 1. Understanding the original bug

The application has three controls in its DevUI:

| Component | Expected behavior | Actual behavior |
|---|---|---|
| Top selector – Switch User | Switch between users | Broken |
| Bottom selector – PPP Country | Change country | Working |
| Dark mode toggle | Switch between light/dark themes | Broken |

The developer suspects that the agent doesn't have enough information to debug the problem.

So the prompt explicitly asks the agent to:

1. Connect to the browser console.
2. Inspect the application running locally.
3. Identify the root cause.
4. Fix the issue.

### Why is this important?

Without browser access, the agent might inspect the source code and make assumptions.

With browser access, it can:
- Open the actual application.
- Interact with UI components.
- Read browser console errors.
- Inspect runtime behavior.
- Validate whether its fix works.

This is the difference between **static code inspection and runtime debugging**.

---

## 2. Why does the agent use Playwright?

The agent uses Playwright to interact with the application through a real browser.

Playwright is a browser automation framework that allows developers and AI agents to automate browser interactions.

For example:

```javascript
const browser = await chromium.launch();

const page = await browser.newPage();

await page.goto("http://localhost:5175/diagnosing-bugs");

const errors = [];

page.on("pageerror", error => {
  errors.push(error.message);
});

console.log(errors);
```

The agent can use Playwright to:

1. Launch Chrome.
2. Navigate to the application.
3. Click the Switch User selector.
4. Toggle dark mode.
5. Capture JavaScript errors.
6. Inspect the resulting behavior.

**Important concept:** Playwright doesn't just inspect HTML. It allows the agent to observe the application as an actual user would experience it.

---

## 3. Understanding the browser console error

The agent discovers this error:

```text
[pageerror] promisify is not a function
```

The root cause is that server-only database-related code has leaked into the client-side application.

Let's understand this.

### What is server-side code?

Server-side code executes on the backend.

For example:

```javascript
import Database from "better-sqlite3";

const db = new Database("app.db");

export function getUsers() {
  return db.prepare("SELECT * FROM users").all();
}
```

This code accesses a SQLite database.

It belongs on the server because:
- Database connections should not be exposed to browsers.
- Node.js-specific dependencies aren't necessarily available in browsers.
- Database operations should remain inside a trusted environment.

### What is client-side code?

Client-side code executes inside the user's browser.

For example:

```javascript
function SwitchUser({ users }) {
  return (
    <select>
      {users.map(user => (
        <option key={user.id} value={user.id}>
          {user.name}
        </option>
      ))}
    </select>
  );
}
```

The browser can execute this because it uses standard JavaScript and React.

### What went wrong?

The DevUI component indirectly accessed server-side database functionality.

As a result, browser JavaScript attempted to execute code that depended on Node.js functionality.

This produced:

```text
promisify is not a function
```

The application failed during JavaScript initialization.

Consequently, JavaScript-dependent UI controls stopped working.

---

## 4. Why did one selector work while the other failed?

This is an important debugging concept.

Not every UI component requires JavaScript.

Consider:

**Bottom selector:**

A normal HTML form element can submit its value through a browser-native form submission.

```html
<form method="GET">
  <select name="country">
    <option value="IN">India</option>
    <option value="US">USA</option>
  </select>

  <button type="submit">Submit</button>
</form>
```

This works without custom JavaScript event handlers.

**Top selector:**

A React-controlled selector might look like:

```jsx
<select
  value={selectedUser}
  onChange={(event) => {
    setSelectedUser(event.target.value);
  }}
>
  {users.map(user => (
    <option value={user.id} key={user.id}>
      {user.name}
    </option>
  ))}
</select>
```

This requires JavaScript to execute the `onChange` handler and update React state.

Similarly, the dark mode toggle depends on JavaScript.

Therefore:

- Bottom selector works because it uses native browser functionality.
- Top selector fails because its JavaScript functionality is unavailable.
- Dark mode fails for the same reason.

This is a useful example of how a JavaScript runtime failure can create partially functional interfaces.

---

## 5. Understanding the actual fix

Now comes the most important engineering decision.

The original code:

```jsx
import { countSeededUsers } from "~/components/dev-ui-seed-count";
```

The component was using a helper function to count users.

However, that helper accessed the database.

The agent notices something important:

**The loader already provides all users to the DevUI component.**

Therefore, there is no reason to query the database again.

It changes:

```jsx
DevUI · {countSeededUsers()} users
```

To:

```jsx
DevUI · {users.length} users
```

### Why is this better?

Suppose the loader already retrieves users:

```javascript
export async function loader() {
  const users = await db.query.users.findMany();

  return {
    users
  };
}
```

The component receives those users:

```jsx
function DevUI({ users }) {
  return (
    <div>
      DevUI · {users.length} users
    </div>
  );
}
```

Instead of making another database call, it reuses existing data.

Benefits:

1. No unnecessary database query.
2. No server-only dependency inside the component.
3. Simpler component implementation.
4. Better separation of responsibilities.

This is an example of **separation of concerns**.

The server retrieves data; the client renders data.

---

## 6. Understanding the regression guard

Fixing a bug is not enough.

We also need to prevent developers from accidentally introducing the same problem again.

This is where dependency-cruiser comes in.

dependency-cruiser is a tool that analyzes dependencies between JavaScript and TypeScript modules.

The agent adds this rule:

```javascript
{
  name: "components-no-db-connection",
  severity: "error",
  from: {
    path: "^app/components/"
  },
  to: {
    path: [
      "^app/db/index\\.ts$",
      "^node_modules/better-sqlite3/"
    ]
  },
},
```

Let's understand each property.

| Property | Meaning |
|---|---|
| name | Name of the rule |
| severity | Treat violations as errors |
| from | Modules where the restriction applies |
| to | Modules that must not be imported |

### What does this rule actually enforce?

```javascript
from: {
  path: "^app/components/"
}
```

This identifies files inside:

```text
app/components/
```

And:

```javascript
to: {
  path: [
    "^app/db/index\\.ts$",
    "^node_modules/better-sqlite3/"
  ]
}
```

Identifies restricted database dependencies.

Therefore:

**Components cannot directly import the database module or better-sqlite3.**

If somebody introduces this:

```javascript
// app/components/DevUI.jsx

import { db } from "~/app/db";
```

The dependency boundary check should fail.

### Why is this powerful?

Instead of relying on developers to remember architectural rules, we automate enforcement.

This is called an **architectural boundary check**.

---

## 7. Understanding the feedback loop

The agent doesn't simply modify the code and declare success.

It follows a feedback loop:

```text
Understand the bug
       |
       v
Inspect browser console
       |
       v
Identify root cause
       |
       v
Implement fix
       |
       v
Run automated checks
       |
       v
Validate application
       |
       v
Confirm the bug is fixed
       |
       v
Add regression protection
```

The particularly interesting part is that the agent tests the boundary rule against both scenarios.

| Scenario | Expected result |
|---|---|
| Buggy code with database import | Lint fails |
| Fixed code without database import | Lint passes |

This verifies that the new rule actually catches the architectural violation.

It is stronger than simply adding a configuration and assuming it works.

---

## 8. Important engineering concepts from this lesson

Here are the concepts worth remembering:

| Concept | What you learned |
|---|---|
| Runtime debugging | Debugging an application while it executes |
| Browser console | Inspecting JavaScript runtime errors |
| Playwright | Automating browser interactions |
| Server-side code | Code that executes on the backend |
| Client-side code | Code that executes in the browser |
| Hydration | Connecting server-rendered HTML to client-side JavaScript |
| Separation of concerns | Keeping database access separate from UI rendering |
| Dependency boundaries | Restricting which modules can import other modules |
| Regression prevention | Preventing previously fixed bugs from returning |
| Feedback loop | Repeatedly implementing, testing and validating changes |

---

## 9. The bigger lesson: Agentic debugging

This lesson introduces a particularly important principle in AI-assisted engineering.

Imagine asking an AI agent:

"Fix the broken dark mode toggle."

Without access to runtime information, the agent might:
- Modify CSS.
- Change React state.
- Rewrite event handlers.
- Introduce unnecessary dependencies.

It could spend a lot of time fixing the wrong thing.

But when it has access to:
- Browser console.
- Application runtime.
- Logs.
- Source code.
- Automated checks.
- Architectural rules.

It can follow evidence instead of guessing.

The important distinction is:

**A good coding agent doesn't just generate code. It observes, forms hypotheses, tests them, implements changes, and verifies the results.**

### My recommended mental model

Think of an AI coding agent as an engineer with five capabilities:

1. **Observe:** Access logs, browser consoles, databases and application state.
2. **Reason:** Identify potential root causes.
3. **Experiment:** Test hypotheses using tools such as Playwright.
4. **Implement:** Make the smallest appropriate code change.
5. **Prevent:** Add tests and architectural checks to stop regressions.

This is the foundation of reliable agentic software engineering.

**One particularly important takeaway:** Don't immediately ask an AI agent to fix a bug. First ensure it has access to the information required to diagnose the bug correctly.
