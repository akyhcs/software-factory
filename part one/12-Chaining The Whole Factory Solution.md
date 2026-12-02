# Chaining The Whole Factory Solution — Complete Explanation

This lesson demonstrates how to connect all the workflows you've built so far into an **autonomous software development pipeline**.

Until now, you've created individual workflows:
1. Explore a GitHub issue.
2. Implement an approved ticket.
3. Review the implementation.
4. Run automated checks.
5. Prepare a pull request for human review.

Now, the goal is to connect these workflows so that work can move from a newly created GitHub issue to a reviewed pull request with minimal human intervention.

Let's understand the complete process.

---

# 1. The Overall Architecture

First, understand what we're trying to build.

Imagine someone reports a bug or requests a new feature in GitHub.

Instead of a developer manually investigating, implementing, testing and reviewing everything, we delegate these responsibilities to different AI agents.

The overall pipeline looks like this:

```text
             GitHub Issue Created
                      |
                      v
               EXPLORE AGENT
                      |
             Investigates the issue
                      |
              +-------+-------+
              |               |
              v               v
          Approved?       Needs Human
              |               |
              |          Human Decision
              |               |
              +-------+-------+
                      |
                      v
              IMPLEMENT AGENT
                      |
               Writes the code
                      |
               Creates Draft PR
                      |
                      v
               REVIEW AGENT
                      |
              Reviews the code
                      |
          +-----------+-----------+
          |                       |
          v                       v
      Fixes issues          Product decisions
          |                       |
          v                       v
     Automated Checks        Human Review
          |
          v
    Ready for Human Review
          |
          v
       HUMAN APPROVAL
          |
          v
        MERGE PR
```

**Important:** The objective isn't to remove humans completely.

It's to automate the repetitive engineering work while keeping humans responsible for important product and architectural decisions.

---

# 2. Kicking Off the Explore Phase

The instructor creates a GitHub issue and attaches this label:

```text
agent:explore
```

This label acts as a trigger.

GitHub Actions monitors repository events and detects when the label is added.

It then starts the Explore workflow.

### What does the Explore agent do?

The Explore agent investigates the issue before any code is written.

Its responsibilities include:

1. Understanding the problem.
2. Checking whether the reported issue is valid.
3. Exploring the existing codebase.
4. Identifying duplicate issues.
5. Identifying implementation complexity.
6. Finding missing requirements.
7. Determining whether human clarification is necessary.

Think of Explore as a technical investigator.

It should answer:

**"Do we understand this problem well enough to start implementing it?"**

In this example, the Explore workflow takes approximately three minutes.

---

# 3. Understanding Explore's Verdict

The Explore agent returns the following label:

```text
needs-a-human
```

Why?

Because the issue contains a design requirement.

The requirement says that something should be left-aligned.

However, there are unanswered questions:

- What exactly should be left-aligned?
- How far should the design change go?
- Which components should be affected?
- What should the final layout look like?

The agent understands that the issue is valid, but the implementation requirements aren't sufficiently clear.

This is an important distinction.

**A valid issue doesn't necessarily mean an implementable issue.**

The Explore agent produces a comment containing:

| Section | Purpose |
|---|---|
| Verdict | Whether the issue can proceed |
| Door | Whether the issue can move forward or requires clarification |
| Duplicates | Whether similar issues already exist |
| Open questions | Questions requiring human decisions |
| Evidence | Screenshots and supporting information |

### What is the Door?

The lesson mentions:

```text
Door: two-way
```

Think of the door as a decision about how work should proceed.

A two-way door represents a decision that can be reversed relatively easily.

In this situation, the agent is effectively asking the human to make a decision before proceeding.

This resembles a grilling session.

The agent asks questions, and the human supplies missing requirements.

---

# 4. Manually Chaining Explore to Implement

This is one of the most important parts of the lesson.

Ideally, the Explore workflow would automatically trigger the Implement workflow when appropriate.

However, in this demonstration, the instructor manually triggers implementation.

He performs three actions.

### Action 1: Add a comment

```text
Give it your best shot.
```

Why add this comment?

Because the Implement agent reads the GitHub issue, including its comments.

Therefore, the agent receives additional instructions from the human.

It now understands that the human wants it to make its best attempt despite the unresolved design ambiguity.

### Action 2: Remove the previous label

```text
Remove: needs-a-human
```

This indicates that the human has addressed the blocking decision sufficiently to proceed.

### Action 3: Add the implementation label

```text
agent:implement
```

This triggers the Implement workflow.

The flow becomes:

```text
Explore Agent
     |
     v
needs-a-human
     |
     v
Human reads questions
     |
     v
Human adds comment
"Give it your best shot"
     |
     v
Remove needs-a-human
     |
     v
Add agent:implement
     |
     v
Implement Agent starts
```

### Important architectural concept

GitHub issues are being used as a communication channel between humans and AI agents.

The issue contains:

- Original requirements.
- Explore findings.
- Human clarifications.
- Implementation instructions.
- Agent status labels.

This means you don't need a separate application to manage conversations between different agents.

GitHub itself becomes the coordination layer.

---

# 5. The Implement Agent Runs

Once the `agent:implement` label is added, GitHub Actions starts the implementation workflow.

The Implement agent:

1. Reads the GitHub issue.
2. Reads the human's comments.
3. Explores the codebase.
4. Understands the relevant components.
5. Implements the requested changes.
6. Runs relevant checks.
7. Pushes the changes to a Git branch.
8. Creates a draft pull request.

In this demonstration, implementation takes approximately:

**4 minutes and 37 seconds.**

The agent creates a pull request.

The PR is initially marked as a draft because implementation isn't the same as approval.

The next responsibility belongs to the Review agent.

The workflow hands over control to the reviewer using:

```text
agent:review
```

This is another example of event-driven orchestration.

One workflow produces an output that triggers another workflow.

---

# 6. Why Separate Implement and Review Agents?

This is a particularly important software engineering concept.

Why not ask one AI agent to write code and review its own code?

Because an agent that has just implemented something may have blind spots.

It already has a mental model of how it approached the problem.

It may overlook:

- Incorrect assumptions.
- Missing edge cases.
- Poor architecture.
- Performance problems.
- Violations of coding standards.
- Incomplete testing.

Separating implementation and review introduces independent scrutiny.

```text
          Implement Agent
                 |
                 v
             Writes Code
                 |
                 v
             Creates PR
                 |
                 v
              Reviewer
                 |
                 v
          Independently checks
                 |
        +--------+--------+
        |                 |
        v                 v
   Technical Issues   Product Issues
        |                 |
        v                 v
   Fix Automatically  Ask Human
```

The reviewer should not simply approve the implementer's work.

It should independently evaluate the implementation.

This is similar to the separation of responsibilities in a traditional software engineering team.

---

# 7. Before-and-After Evidence in Pull Requests

The instructor specifically looks for two improvements introduced during the previous retrospective.

### Improvement 1: More concise summaries

Previously, the reviewer might have generated lengthy descriptions.

Now, the reviewer should provide concise feedback that highlights important findings.

This makes PR reviews easier for developers.

### Improvement 2: More file-level comments

Instead of putting every finding in one large PR comment, the reviewer can attach feedback directly to the relevant lines of code.

For example:

```text
File: app/components/landing-page.tsx

Line 45:

The completion percentage is hard-coded.

Consider deriving this value from PREVIEW_LESSONS.
```

This makes the feedback actionable.

The developer immediately knows:

- Which file needs attention.
- Where the problem exists.
- What needs to change.
- Why the change matters.

The instructor also highlights screenshots.

Why are screenshots important?

Because they provide visual evidence that the implementation actually works.

For frontend development, reviewing code alone isn't enough.

You also need to verify the rendered UI.

---

# 8. The Review Agent Finds and Fixes Issues

The reviewer completes its work and commits several fixes.

Two important examples are discussed.

## Example 1: Max-lines-per-function exemption

The implementation agent previously attempted to bypass an automated coding rule.

Imagine the project has this rule:

```text
Maximum lines per function: 50
```

Instead of restructuring a long function, the Implement agent might try adding an exemption to suppress the warning.

For example:

```javascript
// eslint-disable-next-line max-lines-per-function
function calculateSomething() {
    // Very long implementation
}
```

This technically bypasses the automated check.

But it doesn't necessarily fix the underlying problem.

The reviewer identifies this behaviour and corrects it.

**Key takeaway:** Automated checks and independent AI reviews should work together.

The implementation agent shouldn't be allowed to silently bypass project standards.

## Example 2: Derive, do not store

This is a very important software engineering principle.

The landing page previously contained:

```javascript
const completionPercentage = 40;
```

This is problematic because the value is hard-coded.

Suppose the application has:

```javascript
const PREVIEW_LESSONS = [
    // Lesson data
];
```

Instead of manually maintaining the completion percentage, derive it from the underlying data.

Conceptually:

```javascript
const completionPercentage =
    calculateCompletion(PREVIEW_LESSONS);
```

Why is this better?

Imagine someone adds five more lessons.

With hard-coded values, the displayed completion percentage might become incorrect.

With derived values, the application calculates the result from the source data.

This prevents inconsistencies.

**Principle: Store the source of truth and derive dependent values whenever possible.**

---

# 9. Testing the Specification

The reviewer also checks whether the implementation satisfies the original specification.

This is important because code can compile successfully and still fail to meet requirements.

For example:

```text
Requirement:
The navigation menu should close when a user
selects an option.
```

The reviewer should verify:

1. Does selecting an option close the menu?
2. Does clicking outside the menu close it?
3. Does the behaviour work on desktop?
4. Does it work on mobile?
5. Are there any regressions?

The instructor shows screenshots proving that:

- The implementation works.
- The UI hasn't broken.
- Mobile behaviour has been tested.

This is a form of evidence-based code review.

Instead of trusting the agent's statement that everything works, the reviewer provides evidence.

---

# 10. Why Some Decisions Are Still Left to Humans

This is probably the most important lesson in the entire module.

The reviewer identifies another issue.

The landing page currently displays:

```text
0 Courses
0 Lessons
0 Instructors
0 Categories
```

This happens when a fresh deployment has no catalogue data.

The reviewer identifies that displaying four zero counts prominently might create a poor user experience.

However, it doesn't automatically change the implementation.

Why?

Because this isn't necessarily a technical problem.

It's a product decision.

There are multiple possible solutions:

**Option A:** Display zero counts.

**Option B:** Hide the statistics section when there is no data.

**Option C:** Display a friendly empty state.

**Option D:** Display sample/demo content.

Which option is correct?

That depends on the product requirements.

The AI reviewer doesn't have enough information to decide.

Therefore, it leaves a comment:

```text
Decision needed.
```

This is exactly how a good AI-powered software factory should behave.

It should distinguish between:

| Type of problem | Who should handle it? |
|---|---|
| Syntax errors | Automated checks |
| Formatting issues | Automated checks |
| Missing tests | Implementer/reviewer |
| Incorrect implementation | Reviewer |
| Performance problems | Reviewer |
| Product design decisions | Human |
| Business requirements | Human |
| Architectural trade-offs | Human, when necessary |

The objective is to automate engineering decisions where possible without allowing agents to make arbitrary product decisions.

---

# 11. What Does the Human Receive?

At the end of the process, the human receives a high-quality pull request.

It contains:

1. Implementation changes.
2. Screenshots of the updated UI.
3. Mobile testing evidence.
4. Automated test results.
5. Review comments.
6. Fixes committed by the reviewer.
7. Remaining questions requiring human decisions.

This is much more useful than receiving a PR containing only code.

The human can now:

- Review the implementation.
- Answer outstanding questions.
- Ask the agent to make additional changes.
- Check out the branch locally.
- Make changes manually.
- Approve and merge the PR.

The human is effectively acting as the final engineering decision-maker.

---

# 12. The Complete Software Factory

Let's consolidate everything.

The instructor has now created a software factory using GitHub Actions.

| Component | Responsibility | Output |
|---|---|---|
| Explore | Investigates the issue | Findings and verdict |
| Human approval | Resolves ambiguity | Permission to proceed |
| Implement | Writes code | Draft PR |
| Review | Independently reviews code | Findings and fixes |
| Automated checks | Validates code quality | Pass/fail results |
| Human review | Makes final decisions | Approval to merge |

The architecture looks like this:

```text
                  GITHUB ISSUE
                       |
                       v
                EXPLORE WORKFLOW
                       |
                Investigate issue
                       |
                 +-----+-----+
                 |           |
                 v           v
              APPROVE    NEEDS HUMAN
                 |           |
                 |       Human input
                 |           |
                 +-----+-----+
                       |
                       v
               IMPLEMENT WORKFLOW
                       |
                  Write code
                       |
                  Run checks
                       |
                 Push Git branch
                       |
                  Create Draft PR
                       |
                       v
                REVIEW WORKFLOW
                       |
                Independent review
                       |
             +---------+---------+
             |                   |
             v                   v
         Code fixes         Human decisions
             |                   |
             v                   |
       Automated checks          |
             |                   |
             +---------+---------+
                       |
                       v
               READY FOR HUMAN
                    REVIEW
                       |
                       v
                 HUMAN APPROVAL
                       |
                       v
                    MERGE
```

---

# 13. Important Concepts You Should Understand

Since this course is about building autonomous software engineering systems, pay attention to these concepts.

| Concept | Meaning |
|---|---|
| Event-driven architecture | An event triggers the next workflow |
| Workflow orchestration | Multiple workflows coordinate to complete a task |
| Agent specialization | Different agents have different responsibilities |
| Human-in-the-loop | Humans handle decisions requiring judgment |
| Independent review | A separate agent evaluates implementation quality |
| Evidence-based verification | Screenshots and test results prove behaviour |
| GitHub Actions | Executes the workflows |
| GitHub labels | Act as workflow triggers and status indicators |
| Pull request automation | Agents create, review and update PRs |
| Retrospective | Improve agent behaviour based on previous failures |

## 14. What Is the Bigger Engineering Idea?

The biggest takeaway is that we're not simply building an AI coding assistant.

We're building an **AI-powered software engineering system**.

A normal coding assistant works like this:

```text
Developer → AI Assistant → Code
```

An autonomous software factory works like this:

```text
Issue
  |
  v
Investigation
  |
  v
Requirement clarification
  |
  v
Implementation
  |
  v
Testing
  |
  v
Independent review
  |
  v
Corrections
  |
  v
Human approval
  |
  v
Merge
```

The second approach is much closer to how an actual software engineering organisation operates.

### My three biggest takeaways from this lesson

**1. Agents should have specialised responsibilities.**

Explore shouldn't implement. Implement shouldn't approve its own work. Review should independently validate the implementation.

**2. GitHub can act as the orchestration layer.**

Issues, comments, labels, branches, PRs and GitHub Actions together provide a mechanism for coordinating multiple AI agents.

**3. Human intervention should happen at decision boundaries.**

Humans shouldn't have to inspect every line of generated code. They should focus on ambiguous requirements, product decisions, architectural trade-offs and final approval.

---

## What comes next?

The software factory is now capable of processing an issue, investigating it, implementing it, reviewing it and preparing a PR for human approval.

The next level of engineering would be to make the orchestration smarter:

- Automatically route clear issues to implementation.
- Route ambiguous issues to human clarification.
- Introduce prototype workflows for design-related tickets.
- Automatically retry failed workflows.
- Track agent performance and failure rates.
- Improve workflows through retrospectives.

**The ultimate goal is not to build one powerful coding agent. It's to build a reliable system of specialised agents that collectively perform the software development lifecycle.**
