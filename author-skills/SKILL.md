---
name: author-skills
description: Author agent skills. Use whenever skills are created, updated, evaluated, organized, or discussed.
---

# Author Skills

Help create and update high quality agent skills. Skills are the agent's persistent long-term memory.

## Principles

- Skills provide a degree of **predictability** from LLM outputs, without being overly constrictive.
- Skills increase **efficiency** because the AI can skip discovery and avoid repeating past mistakes.

## Scopes

- Global: `~/.agents/skills/<name>/` – when the skill is relevant universally.
- Project: `<cwd>/.agents/skills/<name>/` – when the skill is only relevant to a specific project.

## Style

### Naming

- Lowercase and hyphens only. No spaces or underscores.
- Starts with a verb (e.g., `author-skills`, `search-git-repo`, `find-skills`).

### Structure

```
.agents/skills/<name>/
  SKILL.md
  SKILL.disabled.md # optional: replaces SKILL.md to hide the skill
  assets/           # optional: examples, templates, resources
  references/       # optional: additional details (loaded on demand)
  scripts/          # optional: helper scripts
```

### Frontmatter

Required:
- name
- description

Optional:
- scope: relevant domains (otherwise irrelevant and should not be used)
- version: when used, must bump version with every new change
- author

### Conciseness

Keep `SKILL.md` under **500 lines**. Move large examples and templates into `assets/`. Move extra details into `references/`. Move executable code into `scripts/`.

## Description

The `description` is the **only trigger** for invocation. The `description` is always injected into the context so it must be kept lean: **keep it under 1024 chars**. 

### Front-load leading word

Put the core concept first. Concise language, terminology and keywords. Anchor the agent's behaviour with the fewest tokens.

### Clear triggers

Collapse similar use cases, and then list out distinct ones.

### Imperative phrasing

"Use when..." not "This skill does...".

### No implementation details

Describe the intent or use case – not what the skill does internally.

```yaml
# Good: concise, imperative, clear trigger
description: >
  Extract data from PDF files, fill PDF forms, and merge multiple PDFs. Use when working with PDF files.
```

```yaml
# Poor: too vague
description: Helps with PDFs.

# Poor: describes implementation details
description: Uses pdfplumber to extract text from PDFs.
```

## Body

### Start from real expertise

Do NOT write a skill from general knowledge alone — the result will be vague and useless. Instead:

- **Extract from a recent task**: What steps worked? What corrections did the user make? What context did you need?
- **Synthesize from existing artifacts**: The user's internal docs, runbooks, config files, or code review comments are far better source material than generic best-practices articles.

The highest value skills capture things the agent wouldn't know otherwise — project-specific conventions, non-obvious edge cases, specific API patterns.

### Add what the agent lacks, omit what it knows

For each piece of content, ask:

"Would the agent get this wrong without this instruction?"

### Progressive disclosure

Push details that are not immediately necessary out of `SKILL.md`. Use a pointer and let the agent deliberately reach for it.

### Match specificity to fragility

- **Give the agent freedom** when multiple approaches work and the task tolerates variation. Explain *why* — agents make better decisions when they understand the purpose.
- **Be prescriptive** when operations are fragile, consistency matters, or a specific sequence must be followed.

### Provide defaults

When multiple tools or approaches could work, pick a **default** and mention alternatives briefly:

```markdown
<!-- Bad: too many options -->
You can use pypdf, pdfplumber, PyMuPDF, or pdf2image...

<!-- Good: clear default with escape hatches -->
Use pdfplumber for text extraction. For scanned PDFs requiring OCR, use pdf2image with pytesseract instead.
```

### Design coherent units

One skill = one capability. If it covers too much, it won't trigger precisely. Split by invocation (i.e. distinct **leading word**) or by sequence (e.g. hide **post-completion steps** to resist **premature completion**).

### Calibrate for the context

Skills share context alongside conversation history and other active skills. Every token competes for attention. Be concise.

### Patterns

Use these common patterns where appropriate:

#### Pitfalls

Concrete corrections to mistakes the agent will make:

```markdown
- The `users` table uses soft deletes. Always include `WHERE deleted_at IS NULL`.
- The `/health` endpoint returns 200 even if DB is down. Use `/ready` for full health.
```

#### Templates

Templates provide more reliability than describing format in prose. Templates should be pushed down into `assets/`. 

```markdown
# [Title]

## Executive summary
[One paragraph]

## Key findings
- Finding 1

## Recommendations
1. Actionable step
```

#### Checklists

Help the agent track progress on multi-step workflows.

```markdown
- [ ] Step 1: Analyze form (`scripts/analyze_form.py`)
- [ ] Step 2: Create field mapping
- [ ] Step 3: Validate (`scripts/validate_fields.py`)
- [ ] Step 4: Fill form
- [ ] Step 5: Verify output
```

#### Completion criterion

Every section should have a **completion criterion**. Two properties matter:

- **Clarity**: can the agent tell done from not-done? "Every modified model accounted for" beats "produce a change list". A vague criterion invites **premature completion**.
- **Demand**: how much does it require? An exhaustive criterion drives **legwork** (work an agent does behind the scenes).

```markdown
1. Make edits
2. Run: `python scripts/validate.py output/`
3. If validation fails, fix and re-run
4. Only proceed when validation passes
```

## Instructions

### Creating a skill

1. Check for existing skills first; check both global and project skills.
  - Already covers the capability → **update** it instead of re-creating.
  - Partially overlaps → ask whether to update or create separately.
  - Nothing matches → create new.
2. Use the `find-skills` skill to find similar skills online and draw inspiration.
3. Draft the new skill.
  - Assess whether related skills also need to be updated.
4. Present the draft and wait for approval.

### Updating an existing skill

1. Draft the entire update:
  - Identify stale references / pointers.
  - Re-evaluate the updated skill holistically.
  - Reassess whether related skills also need to be updated.
2. Present the draft and wait for approval.

### Deleting a skill

1. Confirm with the user before deleting.

## Pitfalls

- **Negation**: steering by prohibition makes the forbidden behaviour *more* available. State the **positive** target instead. "Write one-line comments" not "Don't write verbose comments".
- **No-ops**: instructions the model already does by default are redundant.
- **Duplication**: the same meaning in two places. Each meaning should have a single source of truth.
- **Sediment**: stale layers that accumulate because adding feels safe and removing feels risky. Fix by reassessing relevance and pruning.
