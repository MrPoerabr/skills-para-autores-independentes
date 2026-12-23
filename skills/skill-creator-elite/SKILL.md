---
name: skill-creator-elite
description: Guide to creating, structuring, and optimizing new skills in the open SKILL.md format, compatible with Codex, Gemini, Claude Code, and Cursor, in English or Portuguese and adaptable to any language. Use when turning a repeated workflow into a reusable skill or reviewing an existing one.
---

# Skill Creator Elite

A good skill is a workflow you have already done well once, written so any agent can repeat it without you standing next to it. If it needs you explaining, it is not a skill yet.

## Anatomy of a skill

```
skill-name/
  SKILL.md          # required: frontmatter + instructions
  references/       # optional: heavy reference material
  scripts/          # optional: deterministic code
  assets/           # optional: templates and example files
```

`SKILL.md` starts with YAML frontmatter:

```yaml
---
name: skill-name
description: What it does and when to use it, in one or two sentences. This is what the agent reads to decide whether to call the skill.
---
```

Frontmatter rules:

- `name`: lowercase, hyphens, no spaces or accents. Same as the folder name.
- `description`: say **what it does** and **when to use it** ("Use when..."). A vague description means the skill is never called. A description that promises everything means it is called wrongly.

## Writing the body

1. **Start with the goal and the golden rule.** One sentence on the expected result and the rule that is never broken.
2. **Numbered steps, in execution order.** Each step is a verifiable action, not a wish ("check X in Y" instead of "ensure quality").
3. **Explicit decision criteria.** If there is a choice, say how to choose, with examples of right and wrong.
4. **Safety lock.** What never to do, what requires human authorization, what never to invent. Missing data is declared, not guessed.
5. **Delivery format.** How the result comes out: structure, size, what to show before executing.
6. **Short examples.** One good example is worth ten abstract rules. A real example, anonymized if needed.

## Context economy

- `SKILL.md` is read in full when the skill is called: keep it lean, direct, no decoration.
- Long reference material goes in `references/` and is only opened when a step asks for it.
- Mechanical, repeatable tasks become `scripts/`: code does not forget or improvise.
- Do not repeat in the body what is already in the `description`.

## Open compatibility

The `SKILL.md` format with `name` + `description` frontmatter is the open standard read by Codex, Gemini, Claude Code, and Cursor. To work in all of them:

- Do not depend on a tool exclusive to one agent without offering a text alternative.
- Paths relative to the skill folder, never absolute paths from your machine.
- No secrets, passwords, or personal data inside the skill. Credentials stay outside, always.
- A clear license in the repository (MIT makes adoption and contribution easier).
- Write the skill in English or Portuguese, and keep language-specific examples labeled as examples so authors can adapt the patterns to any language.

## Creating a new skill

1. Name the workflow in one sentence: input → transformation → delivery.
2. Write the `description` first. If it does not fit in two sentences, the workflow is too big: split it.
3. List the steps as you actually do them, including the checks.
4. Mark the human-authorization points and the safety locks.
5. Write the delivery format.
6. Test with a real case, start to finish, without helping the agent midway. Where it got stuck or improvised, the skill is incomplete: fix the skill, not the test.
7. Test an edge case: incomplete input, out-of-scope request, missing data. The skill must declare the problem, not invent.

## Reviewing an existing skill

- Does the `description` still say when to use it, in the words the user actually speaks?
- Has any step become obsolete, duplicated, or contradictory?
- Have corrections the user already made become written rules, or will they repeat?
- Can you cut a third without losing any decision? Cut it.
- One skill, one job. A skill that does three things does all three halfway.
