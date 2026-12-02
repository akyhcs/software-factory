# Setting Up Secrets and Permissions — Explained

This lesson explains how to configure **GitHub Actions, authentication tokens, repository permissions, and security controls** so that an autonomous software factory can operate without requiring manual intervention at every step.

The central idea is:

> We are giving an AI agent the credentials and permissions it needs to read GitHub issues, modify code, create pull requests, and trigger other automated workflows.

Let's break it down.

## 1. First, understand what we are building

In the previous lessons, we learned about autonomous software factories.

A software factory automates the software development lifecycle.

For example:

1. Developer creates a GitHub issue.
2. Developer adds `agent:explore`.
3. AI agent explores the codebase and proposes an implementation.
4. Developer approves the implementation.
5. Developer adds `agent:implement`.
6. AI agent writes code and creates a pull request.
7. Another workflow automatically reviews the implementation.

To achieve this, we need four GitHub Actions workflows.

| Workflow | Responsibility |
|---|---|
| `agent-explore.yml` | Explore the issue and understand the codebase. |
| `agent-implement.yml` | Implement the requested changes. |
| `agent-implement-spec.yml` | Implement changes based on an approved specification. |
| `agent-review.yml` | Review the implementation. |

These workflows live inside:

```text
.github/
   workflows/
      agent-explore.yml
      agent-implement.yml
      agent-implement-spec.yml
      agent-review.yml
```

Each workflow defines what should happen when a particular event occurs.

---

## 2. Why do we need FACTORY_PAT?

This is probably the most important concept in this lesson.

GitHub Actions automatically provides a token called:

`GITHUB_TOKEN`

You might wonder:

**If GitHub already provides an authentication token, why do we need another token?**

Because the built-in `GITHUB_TOKEN` has certain restrictions.

One important restriction is that events generated using this token generally don't trigger new GitHub Actions workflows.

### Let's understand with an example.

Suppose we have the following workflow:

```text
Developer adds agent:implement label
             |
             v
     Implement workflow
             |
             v
       AI writes code
             |
             v
      Creates PR
             |
             v
       Review workflow
```

We want the implementation workflow to automatically trigger the review workflow after creating a pull request.

However, GitHub deliberately prevents the built-in `GITHUB_TOKEN` from triggering another workflow in this situation.

This restriction prevents infinite workflow loops.

For example:

```text
Workflow A triggers Workflow B
Workflow B triggers Workflow A
Workflow A triggers Workflow B
...
```

To overcome this limitation, we create our own Personal Access Token.

This token is called:

**FACTORY_PAT = Factory Personal Access Token**

It allows the factory to perform the required GitHub operations, including triggering subsequent workflows.

### Important distinction

| Token | Purpose |
|---|---|
| `GITHUB_TOKEN` | Used for normal GitHub Actions authentication, including checkout. |
| `FACTORY_PAT` | Used for GitHub operations requiring broader permissions and triggering subsequent workflows. |
| `CLAUDE_CODE_OAUTH_TOKEN` | Authenticates the AI agent with Claude Code. |

These three tokens serve different purposes.

---

## 3. How to create FACTORY_PAT

We need to create a fine-grained Personal Access Token in GitHub.

Navigate to:

GitHub → Settings → Developer Settings → Personal Access Tokens → Fine-grained Tokens.

Select **Generate new token**.

Configure:

- Token name: `cohort factory token`
- Expiration: 90 days
- Repository access: Only select repositories.
- Select your project repository.

Now configure permissions.

The lesson requires the following permissions, all with Read and Write access.

| Permission | Why does the factory need it? |
|---|---|
| Actions | Trigger other GitHub workflows. |
| Issues | Read and update GitHub issues. |
| Pull requests | Create and update pull requests. |
| Contents | Push code changes to the repository. |
| Workflows | Modify GitHub workflow files. |

Everything else should remain at No access.

**Why fine-grained permissions?**

Because we don't want to give an autonomous AI agent unrestricted access to our entire GitHub account.

We want to give it access only to the repository and operations it actually needs.

This follows the principle of least privilege.

---

## 4. Store FACTORY_PAT as a GitHub Secret

Creating a token isn't enough.

We need to make it available to GitHub Actions securely.

Navigate to:

GitHub Repository → Settings → Secrets and Variables → Actions.

Create a repository secret:

```text
Name: FACTORY_PAT
Value: <your generated token>
```

The important thing is that the secret name must match exactly.

Inside the workflow, we can access it like this:

```yaml
- name: Read the ticket
  env:
    GH_TOKEN: ${{ secrets.FACTORY_PAT }}
```

Let's understand what happens here.

1. GitHub stores the PAT securely.
2. When the workflow executes, GitHub retrieves the secret.
3. The secret is assigned to the `GH_TOKEN` environment variable.
4. Commands using the GitHub CLI can authenticate using this token.

For example:

```bash
gh issue view 123
```

The GitHub CLI uses the provided authentication token to interact with GitHub.

**Important:** We should never hardcode tokens directly into YAML files or commit them to GitHub.

---

## 5. Setting up the AI model provider token

Now comes another important distinction.

We have configured GitHub authentication.

But how does the AI agent communicate with Claude?

Remember that the AI agent needs two different types of access:

- GitHub access to read issues, push code, and create PRs.
- Model provider access to communicate with the LLM.

These are separate authentication mechanisms.

### Local agent vs remote agent

Consider two scenarios.

**Scenario A: Agent runs on your local computer**

You log into Claude Code.

Claude Code maintains its authentication state locally.

The agent can use that existing authentication.

**Scenario B: Agent runs on a remote server**

Imagine GitHub Actions starts an agent inside a remote execution environment.

That environment doesn't automatically have your local Claude Code login.

Therefore, we need to provide an authentication token explicitly.

This is why we create:

`CLAUDE_CODE_OAUTH_TOKEN`

### Generate the token

Run this command in your terminal:

```bash
claude setup-token
```

This generates a long-lived authentication token for Claude Code.

According to the lesson, this token lasts one year.

Next, go to:

GitHub Repository → Settings → Secrets and Variables → Actions.

Create another repository secret:

```text
Name: CLAUDE_CODE_OAUTH_TOKEN
Value: <generated Claude token>
```

Now our repository contains two important secrets:

| Secret | Responsibility |
|---|---|
| `FACTORY_PAT` | GitHub authentication. |
| `CLAUDE_CODE_OAUTH_TOKEN` | Claude Code authentication. |

### How does the workflow use this token?

```yaml
- name: Build the ticket
  env:
    CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
  run: npx tsx .sandcastle/agent-workflows/implement/implement.ts
```

Notice something important.

The Claude token is passed only to the agent execution step.

This is better than unnecessarily exposing it to every workflow step.

---

## 6. Why do workflows run from the default branch?

This is another important GitHub Actions concept.

Suppose your repository has:

```text
main
  |
  |------ feature-1
  |
  |------ feature-2
```

You modify `agent-implement.yml` inside `feature-1`.

You then add the `agent:implement` label to an issue.

You might expect GitHub to execute the modified workflow from `feature-1`.

But that's not how the relevant GitHub Actions event workflows operate.

**They use the workflow definition from the repository's default branch.**

In this example, the default branch is `main`.

Therefore, if you want to test workflow modifications:

1. Make the changes.
2. Push them to `main`.
3. Trigger the workflow.
4. Observe the new behaviour.

This explains why sometimes you modify a workflow on a feature branch but the old behaviour still executes.

---

## 7. Repository security and permissions

This is arguably the most important section from a security perspective.

Think about the following situation.

Our software factory starts whenever somebody adds a particular label to a GitHub issue.

What happens if a random person on the internet creates an issue and adds:

```text
agent:implement
```

We don't want an unauthorized person triggering our autonomous coding agent.

The lesson explains that GitHub restricts who can label issues.

By default, people with triage permissions or above can label issues.

This means random visitors cannot simply trigger the factory by adding labels.

### Additional security configuration

For public repositories, the instructor recommends restricting issue and pull request creation to collaborators.

This adds another layer of protection.

### An important security warning

The lesson contains a particularly important observation:

The agent is not sandboxed away from the PAT.

Even if the token is passed to a particular workflow step, the agent runs on the same machine as the steps holding the PAT.

A determined agent could potentially leave something behind that executes in a later step.

Therefore, restricting access to the factory is critical.

The actual security boundary is primarily:

- Who can create issues that the factory reads.
- Whose comments the factory processes.
- Who can apply the approval labels.
- Who is allowed to trigger autonomous operations.

**The key lesson: Never assume that passing secrets only to specific workflow steps creates a complete security boundary.**

---

# 8. Complete architecture: How everything connects

Let's combine all the concepts.

```text
                GITHUB REPOSITORY
                       |
                       |
                Developer creates
                   GitHub Issue
                       |
                       v
              Adds agent:implement
                       |
                       v
              GITHUB ACTIONS
                       |
                       |
              agent-implement.yml
                       |
                       |
             +---------+----------+
             |                    |
             v                    v
         FACTORY_PAT        CLAUDE_CODE_OAUTH_TOKEN
             |                    |
             v                    v
       GitHub Access          Claude Authentication
             |                    |
             |                    v
             |               Claude Code
             |                    |
             |                    v
             |               AI Agent
             |                    |
             |                    v
             |              Writes Code
             |                    |
             +--------------------+
                       |
                       v
                 Push Changes
                       |
                       v
                 Create PR
                       |
                       v
              Trigger Review Workflow
                       |
                       v
                agent-review.yml
                       |
                       v
                 Review Results
```

There are two independent authentication paths:

1. **GitHub authentication:** Allows the factory to interact with GitHub.
2. **LLM authentication:** Allows the agent to communicate with the model provider.

Both are necessary for the remote autonomous factory.

---

# 9. Important concepts to remember

| Concept | What you should remember |
|---|---|
| FACTORY_PAT | Custom GitHub token used by the factory. |
| GITHUB_TOKEN | Automatically provided by GitHub Actions. |
| CLAUDE_CODE_OAUTH_TOKEN | Authenticates Claude Code in remote execution. |
| Fine-grained PAT | Limits token permissions to selected repositories and operations. |
| GitHub Secrets | Securely stores credentials used by workflows. |
| Default branch | Workflow definitions are taken from the default branch for these events. |
| Least privilege | Give the agent only the permissions it needs. |
| Collaborator restrictions | Control who can trigger autonomous workflows. |
| Workflow chaining | One workflow can trigger another using the appropriate authentication. |

---

# 10. Interview and practical understanding: Test yourself

Try answering these questions without looking at the explanations.

**Q1.** GitHub Actions already provides `GITHUB_TOKEN`. Why does the software factory need `FACTORY_PAT`?

A. To authenticate with Claude.  
B. To trigger subsequent GitHub Actions workflows.  
C. To access the main branch.  
D. To execute Python scripts.

**Q2.** What is the purpose of `CLAUDE_CODE_OAUTH_TOKEN`?

A. To push code to GitHub.  
B. To create GitHub issues.  
C. To authenticate the remote Claude Code agent.  
D. To trigger GitHub Actions.

**Q3.** You modify `agent-implement.yml` on a feature branch, but the old behaviour executes when you trigger the workflow. Why?

A. GitHub Actions doesn't support YAML modifications.  
B. Workflows run from the default branch.  
C. Your Claude token expired.  
D. Your repository is public.

**Q4.** Why should we restrict who can add labels to GitHub issues?

A. To reduce GitHub storage costs.  
B. To prevent unauthorized people from triggering autonomous agents.  
C. To improve LLM performance.  
D. To prevent merge conflicts.

**Q5.** Why isn't passing the PAT only to a particular workflow step a complete security boundary?

A. GitHub automatically deletes the token.  
B. The agent runs on the same machine as steps holding the PAT.  
C. The token cannot access GitHub.  
D. Claude Code cannot read environment variables.

**Answers:** 1-B, 2-C, 3-B, 4-B, 5-B.

---

## My key takeaway from this lesson

This lesson is not primarily about writing AI agents. It's about building the **authentication and security infrastructure required to operate autonomous AI agents reliably inside GitHub Actions.**

Think of the architecture in three layers:

1. **Orchestration:** GitHub Actions decides when the agent should run.
2. **Authentication:** PAT and OAuth tokens provide access to GitHub and the LLM.
3. **Authorization and security:** Repository permissions control who can initiate autonomous operations and what the agent can access.

The next important concept to understand is how these workflows execute agents in remote environments and how secrets are exposed during execution.
