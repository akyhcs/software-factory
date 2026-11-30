Based on our previous Wayfinder discussions and the course repository, these are the slash commands and skills we have identified.

## 1. Wayfinder slash commands

| Slash command | Purpose | Status |
|---|---|---|
| `/wayfinder` | Main orchestrator. Starts a Wayfinder workflow or processes a GitHub ticket. | Confirmed |
| `/grill-me` | Conducts requirement discovery through questions and discussions. | Confirmed |
| `/to-spec` | Converts discovery discussions into a structured technical specification. | Confirmed |
| `/prototype` | Builds prototypes to validate technical approaches. | Confirmed |
| `/research` | Investigates technical questions and unknowns. | Confirmed |
| `/wizard` | Helps with interactive, human-guided setup and implementation workflows. | Identified; invocation depends on repository setup |

### Important usage example

**Process a GitHub ticket:**

```text
/wayfinder #123
```

Wayfinder reads the ticket, identifies relevant skills and executes the appropriate workflow.

## 2. Typical developer workflow

```text
/grill-me
     |
     v
/to-spec
     |
     v
/research
     |
     v
/prototype
     |
     v
Implementation tickets
     |
     v
/wayfinder #123
     |
     v
Development and review
```

## 3. Commands that still need verification

I previously mentioned these:

- `/to-tickets`
- `/grill-with-docs`

However, I don't have sufficient evidence that these are actual slash commands in your Wayfinder repository.

**One important distinction:** Agent Skills and slash commands are related, but not every skill is necessarily exposed as a manually invoked slash command. Some skills are automatically selected by the agent.

## 4. Where to find the complete list

In your repository, inspect:

```text
.agents/
   skills/
      wayfinder/
      prototype/
      research/
      wizard/
      to-spec/
      grill-me/
```

Each `SKILL.md` contains the instructions for that skill.

**My recommendation:** Share the complete `.agents/skills/` directory or its file listing. I can build a definitive command reference covering every skill, its invocation, dependencies, inputs, outputs, and when a developer should use it.
