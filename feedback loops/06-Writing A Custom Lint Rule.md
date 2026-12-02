# Writing a Custom Lint Rule — Complete Explanation

This lesson teaches an important concept in **AI-assisted software engineering: extending automated checks to catch security vulnerabilities that standard linting tools cannot detect.**

The central idea is:

> Instead of asking an AI agent to remember not to write insecure SQL, create a custom lint rule that automatically prevents it.

Let's understand the problem, the solution, and the engineering concepts behind it.

---

# 1. What problem are we solving?

Imagine you have a search feature in your application.

Users can search for courses by title or description.

For example:
- Python
- Java
- Kubernetes
- Docker

The application constructs a SQL query based on the user's search input.

Consider this code:

```tsx
if (search) {
  conditions.push(
    sql.raw(`(title LIKE '%${search}%' OR description LIKE '%${search}%')`)
  );
}
```

At first glance, this looks perfectly reasonable.

If the user searches for `Kubernetes`, the generated SQL becomes:

```sql
(title LIKE '%Kubernetes%'
 OR description LIKE '%Kubernetes%')
```

But there is a serious security vulnerability here.

**SQL Injection.**

---

# 2. Understanding SQL Injection

SQL injection happens when an application directly inserts untrusted user input into an SQL query.

Consider the following input:

```text
%') OR 1=1 OR ('
```

The application inserts this input into the SQL statement.

The resulting SQL becomes approximately:

```sql
(
    title LIKE '%%') OR 1=1 OR ('%'
    OR description LIKE '%%') OR 1=1 OR ('%'
)
```

The important part is:

```sql
OR 1=1
```

Why is this dangerous?

Because:

```sql
1 = 1
```

is always TRUE.

Consequently, the query can return records that should not be accessible through the search.

In this example, an unpublished course becomes visible.

This is a security vulnerability because the application is allowing user input to change the structure and meaning of its SQL query.

### Why is `sql.raw` dangerous?

The application uses Drizzle ORM.

Normally, ORMs provide parameterized queries that safely handle user input.

However:

```typescript
sql.raw()
```

allows developers to insert raw SQL.

It bypasses the normal parameterization and escaping mechanisms.

Therefore, inserting user-controlled input into `sql.raw()` is dangerous.

---

# 3. Why don't existing automated checks catch this?

The application already has several automated checks.

For example:

| Check | What it validates |
|---|---|
| Prettier | Code formatting |
| Oxlint | Coding standards and common mistakes |
| TypeScript | Type correctness |
| Dependency Cruiser | Module boundaries |
| Tests | Expected application behaviour |

The developer runs:

```bash
npm run check
```

Everything passes.

But SQL injection still exists.

**Why?**

Because none of these existing checks understands the specific security rule we want to enforce:

> Never pass dynamically constructed strings to `sql.raw()`.

This is the main learning objective.

An application can pass every existing automated check and still contain security vulnerabilities.

We need a more targeted check.

---

# 4. What is Oxlint?

Oxlint is a fast JavaScript and TypeScript linting tool.

It identifies problems in source code.

For example:

```typescript
const name = "John";

console.log(name);
```

Oxlint can identify:
- Unused variables.
- Incorrect coding patterns.
- Potential programming errors.
- Violations of configured coding standards.

The application uses:

```json
"*.{js,jsx,ts,tsx,mjs,cjs,mts,cts}": "oxlint -c .oxlintrc.json --no-error-on-unmatched-pattern"
```

Let's understand this.

| Configuration | Meaning |
|---|---|
| `*.js` | JavaScript files |
| `*.jsx` | React JavaScript files |
| `*.ts` | TypeScript files |
| `*.tsx` | React TypeScript files |
| `oxlint` | Executes the linter |
| `-c` | Specifies the configuration file |
| `.oxlintrc.json` | Contains lint rules |

The important point is that Oxlint currently uses predefined rules.

But our security requirement needs something more specific.

---

# 5. Why do we need a custom lint rule?

Consider these three examples.

### Example 1: Static SQL — Allowed

```typescript
sql.raw("ORDER BY created_at DESC");
```

This is safe from the specific vulnerability we're addressing.

The SQL string is fixed.

It doesn't contain user input or dynamically constructed values.

### Example 2: Template literal with interpolation — Not allowed

```typescript
sql.raw(`SELECT * FROM courses WHERE title = '${search}'`);
```

Here, `${search}` dynamically inserts a value.

This should fail our lint rule.

### Example 3: String concatenation — Not allowed

```typescript
sql.raw("SELECT * FROM courses WHERE title = '" + search + "'");
```

This also dynamically constructs SQL.

This should fail too.

Therefore, our requirement is:

| Code pattern | Expected result |
|---|---|
| `sql.raw("SELECT * FROM courses")` | PASS |
| `sql.raw('ORDER BY created_at')` | PASS |
| `sql.raw(\`SELECT ${search}\`)` | FAIL |
| `sql.raw("SELECT " + search)` | FAIL |
| `sql.raw("SELECT " + column)` | FAIL |

Notice something important.

We don't want to ban `sql.raw()` completely.

We only want to prohibit dynamic strings inside it.

This is what makes the rule targeted.

---

# 6. How does a custom lint rule work?

This is the most important technical concept in this lesson.

A linter generally works by analysing the structure of source code.

It doesn't necessarily execute your application.

Instead, it parses source code into something called an **AST (Abstract Syntax Tree).**

### What is an AST?

Consider:

```typescript
sql.raw(`SELECT ${search}`);
```

The parser converts this code into a structured representation.

Conceptually, it looks something like this:

```text
CallExpression
│
├── MemberExpression
│   ├── Object: sql
│   └── Property: raw
│
└── Arguments
    │
    └── TemplateLiteral
        ├── SELECT
        └── Expression: search
```

The AST allows the linter to understand:

1. This is a function call.
2. The function is `sql.raw`.
3. It receives an argument.
4. The argument is a template literal.
5. The template literal contains a dynamic expression.

Now the custom rule can detect this pattern.

### What should the custom rule check?

Conceptually:

```typescript
if (functionCall === "sql.raw") {
    if (argumentIsDynamic) {
        reportError();
    }
}
```

The actual implementation should inspect the AST rather than searching for text patterns.

It needs to detect at least:

- Template literals containing expressions.
- Binary expressions involving string concatenation.

It should allow static string literals.

This is why custom lint rules are powerful: they let you encode application-specific engineering and security standards.

---

# 7. What does the `/retro` skill do?

The lesson asks you to invoke:

```text
/retro
```

This is an agent skill.

A skill provides reusable instructions and workflows that help an AI agent perform a particular task.

Here, the prompt is:

```text
/retro There is a security leak in courses.tsx.
Find it and fix it.

I want to prevent this from happening again,
but I don't want to ban sql.raw from the repo.

Instead, I want a highly targeted lint rule
that prevents dynamic strings being passed to sql.raw.

Look up how to write a custom Oxlint rule and create it.
```

Notice how the prompt defines three requirements.

**Requirement 1: Fix the existing vulnerability.**

The agent must remove the insecure SQL construction.

**Requirement 2: Don't ban sql.raw.**

Static SQL statements should continue to work.

**Requirement 3: Create a custom lint rule.**

Future developers and AI agents should not be able to introduce the same coding mistake without triggering an automated check.

Also notice the instruction:

> Look up how to write a custom Oxlint rule.

Why is this important?

Because AI agents can hallucinate APIs and configuration options.

Instead of relying on its training knowledge, the agent should consult the current Oxlint documentation.

This is an example of grounding an agent's implementation in authoritative documentation.

---

# 8. How should the original SQL code be fixed?

The original implementation:

```typescript
conditions.push(
  sql.raw(`(title LIKE '%${search}%' OR description LIKE '%${search}%')`)
);
```

Should be replaced with parameterized SQL.

For example, using Drizzle's SQL template:

```typescript
conditions.push(
  sql`(title LIKE ${`%${search}%`} OR description LIKE ${`%${search}%`})`
);
```

Here, the dynamic values are passed as parameters rather than directly inserted into the SQL statement.

The ORM handles parameterization.

This prevents the user input from changing the SQL query structure.

**Important distinction:**

- `sql.raw()` inserts raw SQL.
- `sql` template interpolation safely parameterizes values.
- Static SQL fragments and dynamic user-provided values should be handled differently.

---

# 9. How do we verify the custom lint rule?

The lesson defines four verification steps.

### Test 1: Run Oxlint

```bash
npm run lint:oxlint
```

The new custom rule should execute.

### Test 2: Test the rule against different inputs

Try:

```typescript
sql.raw("SELECT * FROM courses");
```

Expected: PASS.

Try:

```typescript
sql.raw(`SELECT * FROM courses WHERE title = '${search}'`);
```

Expected: FAIL.

Try:

```typescript
sql.raw("SELECT * FROM courses WHERE title = '" + search);
```

Expected: FAIL.

This verifies that the rule is targeted rather than overly restrictive.

### Test 3: Verify the SQL injection is fixed

Search for:

```text
%') OR 1=1 OR ('
```

The unpublished course should not appear.

### Test 4: Run the entire check

```bash
npm run check
```

Everything should pass.

Now the repository has both:

1. A fixed security vulnerability.
2. An automated mechanism that prevents the same category of mistake from returning.

---

# 10. The bigger engineering concept: From instructions to enforcement

This lesson connects directly to the previous lessons about coding standards, automated checks and feedback loops.

Consider how engineering standards evolve.

| Stage | Approach | Problem |
|---|---|---|
| Stage 1 | Tell developers not to write insecure SQL | Developers can forget |
| Stage 2 | Document the rule in `CODING_STANDARDS.md` | Documentation can be ignored |
| Stage 3 | Ask AI agents to check for SQL injection | Agents can miss things |
| Stage 4 | Create a custom lint rule | Violations are automatically detected |
| Stage 5 | Integrate it into automated checks | Violations can block commits or CI |

The progression is important.

**We are moving from relying on human or AI discipline to enforcing engineering standards through deterministic automation.**

This is particularly valuable in AI-assisted development.

An AI agent can generate hundreds of lines of code quickly. But speed also means it can introduce mistakes quickly.

Automated checks provide a consistent feedback loop.

---

# 11. How this fits into the bigger AI Engineering architecture

Think about the development environment as follows:

```text
             AI CODING AGENT
                    |
                    |
             Writes code
                    |
                    v
              Source Code
                    |
                    v
           Automated Checks
                    |
          +---------+---------+
          |         |         |
        Oxlint   Typecheck   Tests
          |         |         |
          +---------+---------+
                    |
                    v
              Check Results
                    |
             +------+------+
             |             |
           PASS           FAIL
             |             |
             v             v
          Continue     Agent fixes
          workflow      the issue
```

The custom lint rule becomes part of the agent's environment.

The agent doesn't need to remember every security rule.

It receives deterministic feedback whenever it violates one.

This is a fundamental principle of reliable AI-assisted software development.

---

# 12. Key takeaways to remember

| Concept | What you should remember |
|---|---|
| SQL Injection | Untrusted input changes SQL query structure |
| `sql.raw()` | Executes raw SQL and bypasses normal parameterization |
| Oxlint | Fast JavaScript/TypeScript linter |
| Custom lint rule | Enforces application-specific coding standards |
| AST | Structured representation of source code |
| Template literal | Can contain dynamic expressions using `${}` |
| String concatenation | Can dynamically construct SQL |
| `/retro` | Agent skill used to analyse and improve the codebase |
| Deterministic checks | Produce consistent results rather than relying on AI judgement |

## My biggest takeaway from this lesson

There is a fundamental difference between these two instructions:

**Instruction-based approach:**
"AI agent, please don't use dynamic strings inside `sql.raw()`."

**Enforcement-based approach:**
"Even if the AI agent generates dynamic strings inside `sql.raw()`, Oxlint will detect and reject the code."

The second approach is much more reliable.

**This is the philosophy behind making bad code nearly impossible rather than simply asking developers or AI agents to write good code.**
