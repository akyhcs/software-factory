# Explore Before You Commit — Complete Explanation

This lesson introduces an important phase in the **Autonomous Software Factory: Explore**.

Until now, your software factory has followed this workflow:

1. Developer creates a GitHub issue.
2. AI implementer picks up the issue.
3. AI implements the requested functionality.
4. AI reviewer reviews the implementation.
5. Automated checks run.
6. PR gets merged.

But there is a problem: **What if the original issue itself is unclear, incorrect, duplicated, or missing important information?**

That's exactly what the Explore phase solves.

---

# 1. Why Do We Need an Explore Phase?

Imagine someone reports this bug:

> My computer is in light mode, but the application is in dark mode. Shouldn't it automatically adjust?

An AI coding agent receives this issue.

What might it do?

- Search for the theme configuration.
- Find the dark mode implementation.
- Modify the theme logic.
- Implement automatic theme detection.
- Create a PR.

But is that what the user actually wants?

There are several possibilities:

1. The application should follow the operating system's theme.
2. The application should follow the browser's theme.
3. The application should remember the user's manually selected theme.
4. The application should provide a setting to switch between themes.

The issue doesn't tell us which behaviour is expected.

**The problem is not implementation. The problem is understanding what needs to be implemented.**

That's why we introduce Explore.

# 2. What Is the Explore Phase?

Explore is an investigation phase that happens before implementation.

Its responsibility is to:

- Understand the reported problem.
- Explore the existing codebase.
- Identify the relevant files and components.
- Verify whether the reported issue actually exists.
- Identify possible solutions.
- Detect duplicate issues.
- Identify missing requirements.
- Ask questions that require human decisions.

The Explore agent does NOT immediately modify the codebase.

Instead, it investigates and provides findings.

### Example

Suppose we receive these two GitHub issues.

**Issue 1**

Title: My computer is in light mode, but the app is in dark mode.

Description: Shouldn't it auto adjust?

**Issue 2**

Title: App is in dark mode, my computer is in light mode.

Description: It's annoying having to ping back and forth as I switch it during the day.

Both issues describe essentially the same problem.

An Explore agent should identify:

| Investigation | Finding |
|---|---|
| Issue 1 | Application doesn't automatically follow system theme. |
| Issue 2 | Reports the same theme synchronization problem. |
| Duplicate detection | Both issues are related. |
| Relevant code | Theme provider and theme configuration. |
| Possible solution | Support system theme detection. |
| Open question | Should system theme be the default, or should users control this through settings? |

Notice that the agent has investigated the problem without implementing anything.

---

# 3. Understanding the Architecture

The software factory now has three important stages.

```text
             EXTERNAL FEEDBACK
                    |
          ----------------------
          |         |          |
       Bug Report  Feature   User Feedback
          |         |          |
          ----------------------
                    |
                    v
             GITHUB ISSUES
                    |
                    v
           +----------------+
           | EXPLORE AGENT  |
           +----------------+
                    |
          ----------------------
          |         |          |
       Investigate Verify   Find Duplicates
          |         |          |
          ----------------------
                    |
                    v
             INVESTIGATION
                RESULTS
                    |
                    v
             HUMAN DECISION
                    |
                    v
           IMPLEMENTER AGENT
                    |
                    v
             CODE CHANGES
                    |
                    v
              REVIEW AGENT
                    |
                    v
             AUTOMATED CHECKS
                    |
                    v
                MERGE
```

The important distinction:

| Agent | Responsibility |
|---|---|
| Explore Agent | Understand the problem |
| Implementer Agent | Implement the solution |
| Reviewer Agent | Review the implementation |

Each agent has a separate responsibility.

This is important because we don't want one agent to make assumptions about requirements and immediately start changing production code.

---

# 4. What Are We Doing in This Exercise?

This particular exercise is not about writing code.

We are preparing realistic feedback so that the Explore agent has something to investigate.

### Step 1: Reset the repository

Run:

```bash
npm run reset retro-review-and-checks
```

This resets your repository to the starting point for this lesson.

The important thing is that the existing factory workflows and reviewer improvements are preserved.

### Step 2: Start the application

```bash
npm run dev
```

Open the application in your browser.

### Step 3: Generate feedback

Find the **Send feedback** button.

Click it.

You'll see two fields:

- Title
- What happened?

When you submit feedback, the application automatically creates a GitHub issue.

The page from which you submitted the feedback is also included in the issue.

For example:

```text
Title: Filtering

What happened?

I want the ability to filter these students and sort them.
```

This becomes a GitHub issue.

### Step 4: Create approximately nine issues

The objective is to simulate real-world feedback.

Real-world feedback is rarely structured properly.

For example:

| Feedback | Problem |
|---|---|
| My name isn't Emma | Incomplete description |
| Editing a course looks ugly | Subjective feedback |
| Filtering | Insufficient requirements |
| Can't see what my courses are | Unclear expected behaviour |
| Confetti | Missing context |
| Dark mode issue | Potentially duplicated feedback |

You should also create two similar issues describing the same problem.

Why?

Because the Explore agent should be able to recognize duplicate reports.

---

# 5. Why Are Duplicate Issues Important?

Imagine you have 100 GitHub issues.

Among them:

- 15 users report the same login problem.
- 10 users report the same performance issue.
- 8 users report the same UI problem.

If you give all these issues independently to implementation agents, you might end up with:

- Multiple agents fixing the same problem.
- Duplicate pull requests.
- Conflicting implementations.
- Wasted tokens and engineering time.

Instead, the Explore agent can group related issues.

For example:

```text
Issue #101: Login button not working
Issue #105: Cannot log in
Issue #112: Login fails sometimes
Issue #119: Authentication problem

             |
             v

        EXPLORE AGENT

             |
             v

     Common Problem Identified:
       Authentication failure

             |
             v

       One Investigation
             |
             v

       One Implementation
```

This is particularly useful when building autonomous software factories that process large numbers of incoming issues.

---

# 6. Why Should the Explore Agent Ask Questions?

Consider this issue:

```text
Title: Filtering

Description:
I want the ability to filter these students and sort them.
```

An implementation agent might immediately build:

- Search by student name.
- Filter by course.
- Filter by enrollment date.
- Sort by name.
- Sort by enrollment date.

But perhaps the business only needs filtering by enrollment status.

The Explore agent should identify missing requirements.

For example:

```text
Investigation Results:

The student listing currently displays all students.

Potential improvements:
1. Filter by enrollment status.
2. Search by student name.
3. Sort by enrollment date.

Open Questions:

1. Which filters are required?
2. Should multiple filters work simultaneously?
3. Should filtering happen on the client or server?
4. Should filters persist after refreshing the page?

Human decision required before implementation.
```

This is where the Explore phase connects with the earlier concept of **Grilling**.

Grilling helps surface questions that only a human can answer.

Explore investigates the codebase and identifies those questions.

Together, they prevent agents from making assumptions.

---

# 7. What Happens in the Solution?

The next lesson demonstrates the actual Explore workflow.

The process is:

**Step 1:** Select all the feedback issues in GitHub.

**Step 2:** Apply the label:

```text
agent:explore
```

**Step 3:** GitHub Actions detects the label.

**Step 4:** The Explore workflow starts.

**Step 5:** The agent receives all selected issues together.

This is important because the agent can compare issues against one another and identify duplicates.

**Step 6:** The agent investigates the repository.

**Step 7:** It posts investigation findings as comments on the corresponding GitHub issues.

The output will contain information such as:

- What the problem is.
- Whether the problem exists.
- Relevant code locations.
- Potential solutions.
- Related or duplicate issues.
- Questions requiring human decisions.

No implementation is performed at this stage.

---

# 8. How This Fits Into Autonomous Software Engineering

This lesson introduces an important architectural principle:

**Separate understanding the problem from implementing the solution.**

Compare the two approaches.

| Without Explore | With Explore |
|---|---|
| Issue directly triggers implementation | Issue triggers investigation |
| Agent makes assumptions | Agent verifies requirements |
| Duplicate issues cause duplicate work | Duplicate issues are identified |
| Agent might fix the wrong problem | Human can validate findings |
| Higher risk of incorrect implementation | Better-defined implementation tasks |

Think about a real production environment.

You might receive feedback from:

- Customer support tickets.
- GitHub issues.
- Monitoring alerts.
- Production error logs.
- Automated test failures.
- Scheduled system checks.
- Product managers.

Not all these inputs are implementation-ready.

You need an intermediate intelligence layer that understands, validates, categorizes and prepares them.

That's the purpose of Explore.

---

## 9. Key Takeaways

Remember these five concepts:

1. **Explore before implementing:** Never assume that an incoming issue is accurate or complete.
2. **Investigate the codebase:** Identify relevant files, components and existing behaviour.
3. **Detect duplicates:** Multiple reports can describe the same underlying problem.
4. **Surface open questions:** Identify decisions that require human input.
5. **Separate agent responsibilities:** Explore investigates, Implementer builds, Reviewer verifies.

### My recommendation

Pay particular attention to the distinction between these three stages:

```text
EXPLORE
   |
   | Understand what needs to be built
   v
GRILL
   |
   | Resolve ambiguity through human decisions
   v
IMPLEMENT
   |
   | Build the agreed solution
   v
REVIEW
   |
   | Verify correctness and quality
   v
MERGE
```

This is a fundamental design pattern for building reliable autonomous coding systems.

**The biggest lesson:** An autonomous coding agent should not simply be good at writing code. It should also know when it doesn't understand the problem well enough to start writing code.
