# Contributing a skill

Thanks for adding to the Holt community skill registry. A skill is prompt text
only: it teaches Holt how to do a task. It contains no code and executes
nothing. Keep skills generic and useful to anyone, not tied to a specific
company or person.

## Steps

1. Add your skill folder and file:

   ```
   skills/<your-skill>/SKILL.md
   ```

2. Append an entry to `registry.json` with the subpath `source`:

   ```json
   {
     "name": "<your-skill>",
     "description": "One line on what it does.",
     "source": "https://github.com/holt-os/registry#skills/<your-skill>",
     "author": "<you>",
     "tags": ["tag1", "tag2"]
   }
   ```

   The `name` must match the folder name, and `source` must end with
   `#skills/<your-skill>`.

3. Open a pull request.

## SKILL.md format

Each `SKILL.md` has YAML frontmatter followed by a Markdown body:

```
---
name: your-skill
description: One line on what it does.
---

## When to use

When this skill applies and when it does not.

## Instructions

Concrete, numbered steps the model should follow.

## Example

A short example (include where it helps).
```

The frontmatter `name` must match the folder name. This is the same format as
Holt's built-in skills.

## Rules

- Skills are prompt text only. No code execution, no scripts, no network calls.
- ASCII only. No em-dashes and no other non-ASCII characters anywhere in the
  file. Use a plain hyphen or reword.
- Keep it generic and provider-neutral. No personal or company-specific content.
- Aim for roughly 25 to 50 lines: concrete instructions over filler.
- `registry.json` must stay valid JSON with 2-space indent and a trailing
  newline.
