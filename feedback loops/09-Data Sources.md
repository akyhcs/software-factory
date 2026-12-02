# Data Sources in AI Coding Agents — Explained

This lesson introduces an important concept in AI-assisted software development: **an AI agent needs access to information about its environment, not just access to the codebase.**

The author explains that even a powerful AI coding agent cannot reliably verify its work if it cannot observe what is happening in the application.

Let's break it down.

## 1. What are Data Sources?

A data source is anything that provides information to an AI coding agent about the system it is working on.

For example:
- Application logs.
- Database records.
- Production error logs.
- Browser console errors.
- API responses.
- Issue tracker tickets.
- Sentry error reports.
- Client meeting transcripts.

Think of an AI agent as a developer working on your application.

A human developer doesn't just read source code. They also:
1. Run the application.
2. Check the database.
3. Inspect logs.
4. Reproduce bugs.
5. Check API responses.
6. Review production errors.

An AI agent needs similar capabilities.

**The more relevant information the agent can access, the better it can understand and verify its changes.**

---

## 2. Environment Is More Than the Codebase

This is the most important concept in the lesson.

Consider this architecture:

```text
              AI Agent
                 |
                 |
        Development Environment
                 |
      +----------+-----------+
      |          |           |
   Codebase   Database     Logs
      |          |           |
   Source     Records     Errors
    Files
      |
   Tests
```

The environment includes everything the agent can interact with or retrieve information from.

It is not limited to source code.

For example, imagine you're developing an order management application.

A user reports:

"Sometimes, when I place an order, the application shows success, but the order doesn't appear in the database."

The agent can inspect the code and tests, but that might not be sufficient.

It also needs:
- Application logs to identify exceptions.
- Database access to verify whether the order was inserted.
- API logs to understand the request and response.
- Production monitoring to identify the frequency of failures.

Without these sources, the agent might guess the cause.

With them, it can investigate the actual failure.

---

## 3. What Information Might an Agent Be Missing?

The author provides several examples.

Let's understand each one.

| Data source | What the agent can learn |
|---|---|
| Dev server logs | Errors occurring during local development |
| Production logs | Real failures experienced by users |
| Browser console | JavaScript errors and frontend issues |
| Local database | Actual development data |
| Read-only production DB | Real production records without modifying them |
| Issue tracker | Requirements, bugs and feature requests |
| Sentry / Bugsnag | Application exceptions and stack traces |
| Client transcripts | Business requirements and customer feedback |

### Example: Production database

Suppose your agent implements a feature to calculate customer lifetime value.

It writes the following SQL:

```sql
SELECT
    customer_id,
    SUM(order_amount) AS lifetime_value
FROM orders
GROUP BY customer_id;
```

The query executes successfully.

But what if:
- Cancelled orders should be excluded?
- Refunded orders should be deducted?
- Duplicate transactions exist?

The agent needs access to business data and requirements to validate the implementation.

A read-only production database can help it inspect actual records and understand real-world data patterns.

**Important:** Production access should follow least-privilege principles. Prefer read-only credentials, restricted schemas, sensitive-data masking and audit logging.

---

## 4. Blind Agent vs Data-Rich Agent

This is the central comparison of the lesson.

### A. Blind Agent

Imagine an agent has access to only:

```text
Agent
  |
  +-- File System
  |
  +-- Source Code
  |
  +-- Test Suite
```

It can:
- Read code.
- Modify code.
- Run tests.
- Check whether tests pass.

But it cannot:
- Inspect production errors.
- Understand real database records.
- Inspect browser failures.
- Investigate actual customer-reported issues.

This agent is essentially working blind.

### B. Data-Rich Agent

Now imagine the agent has access to:

```text
                    AI Agent
                       |
       +---------------+----------------+
       |               |                |
    Codebase        Database           Logs
       |               |                |
    Test Suite      Local DB        Production Logs
       |               |                |
    Linter         Production DB     Dev Logs
       |
    Typecheck
                       |
              External Integrations
                       |
             +---------+---------+
             |         |         |
           Sentry    Jira      Browser
```

Now the agent can investigate problems using actual information.

For example:

1. Agent modifies an API.
2. Agent runs automated tests.
3. Tests pass.
4. Agent starts the application.
5. Agent checks application logs.
6. Agent sends an API request.
7. Agent inspects the database.
8. Agent checks whether the expected record was created.

This provides much stronger verification.

---

## 5. Data Sources vs Automated Checks

This distinction is particularly important.

The previous lessons discussed automated checks such as:
- Linting.
- Type checking.
- Unit tests.
- Mutation testing.
- Pre-commit hooks.

Now the author introduces data sources.

They serve different purposes.

| Aspect | Automated Checks | Data Sources |
|---|---|---|
| Purpose | Verify whether something satisfies a rule | Provide information about the environment |
| Output | Pass or fail, sometimes with diagnostics | Data, records, logs, events and responses |
| Example | ESLint | Production logs |
| Example | TypeScript typecheck | Production database |
| Example | Mutation testing | Sentry |
| Agent usage | Validate implementation | Investigate and understand the system |

### Example

Suppose an agent changes a payment API.

**Automated check:**

```bash
npm run test
npm run lint
npm run typecheck
```

These checks tell the agent whether the code satisfies predefined conditions.

**Data sources:**

```text
Payment API
    |
    +---- Application Logs
    |
    +---- Database
    |
    +---- Payment Gateway Responses
    |
    +---- Sentry
```

These provide information about what actually happened.

Remember:

- Automated checks tell the agent whether predefined conditions are satisfied.
- Data sources give the agent information to investigate and make informed decisions.

Both are necessary.

---

## 6. Connection to Feedback Loops

This lesson connects everything to feedback loops.

A feedback loop means:

1. Agent performs an action.
2. Environment provides feedback.
3. Agent analyses the feedback.
4. Agent makes corrections.
5. Agent verifies again.

Example:

```text
       Agent
         |
         v
   Modify API Code
         |
         v
   Run Automated Tests
         |
         v
      Tests Pass?
         |
         v
   Start Application
         |
         v
   Inspect Application Logs
         |
         v
   Discover Runtime Error
         |
         v
   Fix the Error
         |
         v
   Run Tests Again
         |
         v
      Verify
```

This is how an AI agent can iteratively improve its implementation.

Without feedback, the agent is relying heavily on its assumptions.

With feedback, it can make decisions based on evidence.

---

# 7. Real-World Application: Building an AI Coding Agent

Let's connect this lesson to an actual agent architecture.

Suppose you're building an AI software engineering agent using Java/Python, LangGraph and MCP.

You could expose different data sources as tools.

| MCP Tool | Responsibility |
|---|---|
| `read_file` | Read source code |
| `run_tests` | Execute automated tests |
| `get_dev_logs` | Retrieve development logs |
| `query_database` | Execute read-only SQL queries |
| `get_sentry_errors` | Retrieve application exceptions |
| `get_jira_ticket` | Retrieve requirements and bug descriptions |
| `browser_inspect` | Inspect frontend behavior |

Your agent can invoke these tools depending on the task.

For example:

**User request:**

"Investigate why the customer registration API is failing."

The agent's workflow could look like this:

```text
              User Request
                   |
                   v
              AI Agent
                   |
          Understand the Issue
                   |
          +--------+--------+
          |        |        |
          v        v        v
        Logs    Sentry    Jira
          |        |        |
          +--------+--------+
                   |
             Identify Error
                   |
                   v
             Inspect Code
                   |
                   v
             Identify Root Cause
                   |
                   v
               Fix Code
                   |
                   v
            Run Automated Tests
                   |
                   v
             Verify the Fix
```

Notice something important:

**MCP is one possible mechanism for exposing data sources to agents.**

MCP itself is not the data source. It provides a standardized way for an agent to interact with external tools and information.

---

# 8. Key Takeaways

Remember these six concepts:

1. **Environment is bigger than the codebase.** It includes databases, logs, APIs, browsers and external systems.

2. **An agent with only filesystem and test access is effectively blind.**

3. **Data sources provide context and evidence.** They help agents understand what is happening in the actual application.

4. **Automated checks and data sources are different.** Checks validate predefined conditions; data sources provide information.

5. **More accessible, relevant information improves verification.** However, access must be controlled securely.

6. **Everything connects to feedback loops.** Agents act, observe, analyse and improve.

---

## 9. Interview Questions

These are useful questions to test your understanding.

**Q1. Why is filesystem access alone insufficient for an AI coding agent?**

Because source code doesn't reveal everything about runtime behaviour, production failures, real database records or customer interactions.

**Q2. What's the difference between a data source and an automated check?**

A data source provides information, whereas an automated check evaluates code against predefined conditions.

**Q3. Is Sentry a data source or an automated check?**

A data source. It provides application errors, stack traces and diagnostic information.

**Q4. Is mutation testing a data source or an automated check?**

An automated check. It evaluates whether tests detect deliberately introduced code changes.

**Q5. How can MCP help an AI coding agent access data sources?**

MCP allows the agent to interact with external systems through standardized tools and resources.

**Q6. Does giving an agent a larger LLM solve the problem of missing data sources?**

No. A larger model might reason better, but it cannot access information that hasn't been provided or made available through tools.

---

### My recommendation

For your AI agent engineering journey, remember this architectural principle:

**An effective AI coding agent needs three things:**

- A capable model for reasoning.
- A harness for controlling execution.
- A rich environment for gathering feedback.

The model provides intelligence, the harness provides control, and the environment provides evidence.

That is the central message of this lesson.
