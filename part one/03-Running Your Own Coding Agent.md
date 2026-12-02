# Running Your Own Coding Agent — Explained Simply

This lesson explains how to **replace Claude Code with another coding agent (Codex, OpenCode, Pi, or GitHub Copilot) in your Autonomous Software Factory.**

The main idea is that your software factory should not be tightly coupled to one AI coding agent. You should be able to change the agent, model, and API credentials without rewriting all your workflows.

Let's break it down.

## 1. First, understand the architecture

Your Autonomous Software Factory has multiple workflows:

- Build
- Explore
- Implement
- Other development workflows

Each workflow needs an AI coding agent to execute coding tasks.

Instead of configuring Claude Code separately in every workflow, Sandcastle provides a shared configuration.

The architecture looks like this:

```text
          Autonomous Software Factory
                     |
          GitHub Actions Workflows
                     |
        +------------+------------+
        |            |            |
      Build        Explore     Implement
        |            |            |
        +------------+------------+
                     |
               common.ts
                     |
             claudeAgent()
                     |
              Sandcastle
                     |
             Coding Agent
                     |
              AI Model
```

**Important:** `common.ts` is the central configuration point.

You change the agent in one place, and all workflows using `claudeAgent()` automatically use the new agent.

Source: Pasted text(20261202-133306).txt

---

## 2. Where does the factory select its agent?

The configuration is located at:

```text
.sandcastle/
    agent-workflows/
        shared/
            common.ts
```

Initially, it looks like this:

```typescript
export const claudeAgent = () =>
  sandcastle.claudeCode("claude-opus-5-5", {
    env: {
      CLAUDE_CODE_OAUTH_TOKEN: required("CLAUDE_CODE_OAUTH_TOKEN"),
    },
  });
```

Let's understand each component.

| Component | Meaning |
|---|---|
| `claudeAgent` | Shared agent configuration |
| `sandcastle.claudeCode` | Selects Claude Code as the harness |
| `claude-opus-5-5` | Model being used |
| `env` | Environment variables passed to the agent |
| `CLAUDE_CODE_OAUTH_TOKEN` | Authentication credential |
| `required()` | Ensures the required environment variable is available |

### What happens internally?

When a workflow executes:

1. It imports `claudeAgent()`.
2. Sandcastle initializes Claude Code.
3. Claude Code receives the configured model.
4. The authentication token is passed through the environment.
5. The agent starts executing the assigned coding task.

The important concept is **separation of configuration from execution**.

---

## 3. What is a Harness?

A harness is the software environment or interface that runs and manages an AI coding agent.

Think of it this way:

- Model = Brain
- Harness = Interface through which the brain interacts with the coding environment.
- Environment = Computer, repository, terminal, tools and files.
- Agent = The AI system performing the coding task.

Sandcastle supports these harnesses:

| Harness | Purpose |
|---|---|
| Claude Code | Anthropic's coding agent |
| Codex | OpenAI's coding agent |
| OpenCode | Coding agent supporting multiple model providers |
| Pi | Lightweight coding agent supporting multiple providers |
| GitHub Copilot | GitHub's AI coding agent |

The benefit is that you can replace Claude Code without rebuilding your entire software factory.

---

# 4. Switching from subscription to API-key authentication

This is an important distinction.

There are two ways to pay for Claude Code.

### Option A: Subscription

You pay for a Claude subscription.

Authentication:

```text
CLAUDE_CODE_OAUTH_TOKEN
```

### Option B: API key

You pay Anthropic based on API usage.

Authentication:

```text
ANTHROPIC_API_KEY
```

The configuration changes from:

```typescript
export const claudeAgent = () =>
  sandcastle.claudeCode("claude-opus-5-5", {
    env: {
      CLAUDE_CODE_OAUTH_TOKEN: required("CLAUDE_CODE_OAUTH_TOKEN"),
    },
  });
```

To:

```typescript
export const claudeAgent = () =>
  sandcastle.claudeCode("claude-opus-5-5", {
    env: {
      ANTHROPIC_API_KEY: required("ANTHROPIC_API_KEY"),
    },
  });
```

But changing `common.ts` isn't sufficient.

You must also change the environment variables in GitHub Actions workflows.

For example:

```yaml
env:
  ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

Finally, add `ANTHROPIC_API_KEY` to:

GitHub → Repository → Settings → Secrets and variables → Actions.

**Why three changes?**

Because:
1. `common.ts` tells Sandcastle which credential the agent expects.
2. GitHub Actions passes that credential to the workflow.
3. GitHub Repository Secrets securely stores the actual credential.

---

# 5. Switching from Claude Code to Codex

Now comes the interesting part.

Suppose you want to use OpenAI Codex instead of Claude Code.

You need to change three things.

### Change 1: Change the agent in common.ts

Before:

```typescript
sandcastle.claudeCode("claude-opus-5-5", {
```

After:

```typescript
sandcastle.codex("gpt-5.4", {
  env: {
    CODEX_API_KEY: required("OPENAI_API_KEY"),
  },
});
```

Notice something important:

There are two different environment variable names.

| Variable | Purpose |
|---|---|
| `OPENAI_API_KEY` | Name of the GitHub repository secret |
| `CODEX_API_KEY` | Name that Codex expects inside its environment |

This is an important implementation detail.

The API key itself is the same. Only the environment variable name changes when passing it to Codex.

### Change 2: Install Codex instead of Claude Code

Previously:

```yaml
- name: Install Claude Code
  run: npm install -g @anthropic-ai/claude-code
```

Now:

```yaml
- name: Install Codex
  run: npm install -g @openai/codex
```

Why?

Because the GitHub Actions runner needs the correct CLI installed before executing the workflow.

### Change 3: Update the workflow environment

Previously:

```yaml
env:
  CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

Now:

```yaml
env:
  OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
```

Then add `OPENAI_API_KEY` to GitHub Repository Secrets.

---

# 6. Understanding the four-step agent replacement process

Regardless of which harness you select, the process is the same.

| Step | What you change | Why |
|---|---|---|
| 1 | Identify environment variables | Understand authentication requirements |
| 2 | Modify `common.ts` | Select the agent and model |
| 3 | Modify GitHub workflows | Install the correct CLI |
| 4 | Modify workflow environment keys | Pass the correct credentials |

This is the central learning of this lesson.

---

# 7. The Swap Script — Automating Everything

Manually modifying multiple workflow files is error-prone.

The lesson introduces a script:

```text
.git/swap-agent.mjs
```

This script automates switching between coding agents.

Instead of manually modifying multiple files, you execute one command.

For example, switching to Codex:

```bash
node .git/swap-agent.mjs \
  --agent codex \
  --model gpt-5.4 \
  --env CODEX_API_KEY=OPENAI_API_KEY \
  --install @openai/codex \
  --name Codex
```

Let's understand the parameters.

| Parameter | Meaning |
|---|---|
| `--agent` | Sandcastle agent implementation |
| `--model` | Model identifier |
| `--env` | Agent environment variable and repository secret |
| `--install` | NPM package to install |
| `--name` | Name of the installation step |

### What does the script actually modify?

It makes three categories of changes.

**1. Updates common.ts**

Replaces the existing `claudeAgent` configuration with the new agent configuration.

**2. Updates GitHub Actions workflows**

Replaces:
- Installation step name.
- NPM package.
- Environment variable names.

**3. Performs safety checks**

Before writing files, it checks whether the expected configuration exists.

If something doesn't match, it stops rather than partially modifying your repository.

This is important because automated configuration changes should be predictable.

### Why is the script inside `.git`?

Normally, Git tracks files inside your repository.

However, `.git` is Git's internal directory.

Therefore:

- Git doesn't commit this script.
- It remains available locally.
- It doesn't become part of your application source code.

---

# 8. Supported agent configurations

The lesson provides ready-to-use commands for five harnesses.

| Agent | Harness | Model example | Secret |
|---|---|---|---|
| Claude Code | `claudeCode` | `claude-opus-5-5` | `ANTHROPIC_API_KEY` |
| Codex | `codex` | `gpt-5.4` | `OPENAI_API_KEY` |
| OpenCode | `opencode` | `anthropic/claude-opus-5-5` | `ANTHROPIC_API_KEY` |
| Pi | `pi` | `anthropic/claude-opus-5-5` | `ANTHROPIC_API_KEY` |
| GitHub Copilot | `copilot` | `claude-opus-5.5` | `COPILOT_GITHUB_TOKEN` |

### Example: OpenCode

```bash
node .git/swap-agent.mjs \
  --agent opencode \
  --model anthropic/claude-opus-5-5 \
  --env ANTHROPIC_API_KEY \
  --install opencode-ai \
  --name OpenCode
```

An interesting feature of OpenCode is that it supports models from multiple providers.

For example:

| Provider | Model | API key |
|---|---|---|
| Anthropic | `anthropic/claude-opus-5-5` | `ANTHROPIC_API_KEY` |
| OpenAI | `openai/gpt-5.5` | `OPENAI_API_KEY` |
| OpenCode Zen | `opencode/big-pickle` | `OPENCODE_API_KEY` |

You can switch providers by changing the model identifier and corresponding API key.

---

# 9. Why cherry-pick instead of reset?

This is another important lesson.

From this point onward, the instructor recommends using:

```bash
npm run cherry-pick
```

Instead of:

```bash
npm run reset
```

What's the difference?

| Command | Behaviour |
|---|---|
| `npm run reset` | Resets your repository and deletes existing changes |
| `npm run cherry-pick` | Applies the latest lesson changes while preserving your existing work |

### Example

Imagine:

1. You start with Claude Code.
2. You switch to Codex.
3. You modify `common.ts` and GitHub workflows.
4. A new lesson introduces additional commits.

If you run `npm run reset`, you can lose your Codex configuration.

If you run `npm run cherry-pick`, the latest lesson changes are applied while preserving your existing work.

**This matters because your agent configuration is now a persistent customization.**

---

# 10. Important commands to remember

After switching agents, validate your changes:

```bash
git diff
```

This shows which files changed.

Then run:

```bash
npx tsc --noEmit -p .sandcastle/agent-workflows
```

This checks TypeScript files inside the Sandcastle agent workflows.

Why not simply run `npm run typecheck`?

Because the normal project typecheck doesn't cover the `.sandcastle` directory.

After validation:

```bash
git commit -am "Swap the factory's agent"
git push
```

Set your repository secret:

```bash
gh secret set OPENAI_API_KEY
```

If you no longer need the old token:

```bash
gh secret delete CLAUDE_CODE_OAUTH_TOKEN
```

---

# 11. How this connects to your Autonomous Software Factory

Let's connect this lesson with the bigger architecture.

Imagine you're building an autonomous software engineering system.

You have:

- GitHub Actions orchestrating workflows.
- Sandcastle managing agent execution.
- Codex or Claude Code performing coding tasks.
- An LLM providing intelligence.
- A GitHub repository containing your application.
- Automated tests validating the generated code.

Your architecture becomes:

```text
                GitHub Repository
                       |
                       |
                GitHub Actions
                       |
                Factory Workflows
                       |
                  Sandcastle
                       |
               Shared Agent Config
                  common.ts
                       |
             +---------+---------+
             |         |         |
          Claude     Codex    OpenCode
             |         |         |
             +---------+---------+
                       |
                   LLM Model
                       |
              Coding Environment
                       |
                Application Code
                       |
                Automated Tests
                       |
                  GitHub PR
```

The major architectural benefit is **agent independence**.

Your factory's orchestration logic doesn't need to be rewritten every time you change the coding agent.

You can experiment with different harnesses and models while retaining the same workflow architecture.

---

## 12. What you should remember for interviews and practical implementation

There are five important takeaways.

1. **Centralized agent configuration:** `common.ts` is the single place to configure the agent used by factory workflows.

2. **Harness abstraction:** Sandcastle allows you to switch between Claude Code, Codex, OpenCode, Pi and Copilot.

3. **Credential separation:** Repository secrets store credentials, GitHub Actions passes them, and the harness receives them through environment variables.

4. **Automation:** `swap-agent.mjs` automates configuration changes across multiple workflows.

5. **Preserving customizations:** Use cherry-pick instead of reset when subsequent lessons introduce new commits.

## 13. Test your understanding

Try answering these three questions:

**Q1.** You have switched from Claude Code to Codex in `common.ts`. However, GitHub Actions still installs Claude Code. What happens?

**Q2.** Why does Codex receive `CODEX_API_KEY` while GitHub Repository Secrets stores `OPENAI_API_KEY`?

**Q3.** You have customized your factory to use Codex. A new lesson introduces additional commits. Why should you use `npm run cherry-pick` instead of `npm run reset`?

These questions test whether you understand the architecture rather than simply memorizing commands.

**My recommendation:** Pay particular attention to the relationship between `common.ts`, GitHub Actions, environment variables and repository secrets. This is the most important engineering concept in this lesson.
