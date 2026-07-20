---
name: find-skills
description: Discover and install agent skills. Use when looking for a skill that is not currently in context. Triggers include "how do i do X" or "can you do X", and a skill might exist for X.
---

# Find Skills

References to external sources of skills, and guideline on how to install new skills.

## When NOT to use this skill

- Creating or editing a skill. Use `author-skills` instead.

## Private sources

Always prioritise private sources over public sources. Scan the `references/` directory for any sources not listed below.

## Skills by Vercel

Skills by Vercel is an open agent skills ecosystem. If `skills` is installed, then you can access it; if not, treat it as disabled. See [skills-by-vercel.md](references/skills-by-vercel.md).

## Smithery

Smithery hosts a catalogue of skills that can used by the public. If `smithery` is installed, then you can access it; if not, treat it as disabled. See [smithery.md](references/smithery.md).

## Instructions

### Step 1: Understand Requirement

Identify:

1. The domain (e.g., React, testing, design, deployment)
2. The specific task (e.g., writing tests, creating animations, reviewing PRs)

### Step 2: Finding Skills

Follow the steps from the references. Find potential candidate skills to install.

### Step 3: Verify Quality

**Do not recommend a skill based solely on search results.** Always verify:

1. **Install count** — Prefer skills with 1K+ installs. Be cautious with anything under 100.
2. **Source reputation** — Official sources (`vercel-labs`, `anthropics`, `microsoft`) are more trustworthy than unknown authors.
3. **GitHub stars** — Check the source repository. A skill from a repo with <100 stars should be treated with skepticism.

### Step 4: Assess Fit

Assess whether this new skill fits in with the other skills already in context.

1. **Avoid overlap** – The new skill should cover a narrow enough area such that it does not overlap with another skill.
2. **Avoid contradiction** – The new skill can not contradict an existing skill. Specificity is OK.
3. When all requirements can not be satisfied, ask the user on how to resolve.

### Step 5: Present to User

Present suitable skills to the user with:

1. The skill name and short description. Include a link if possible.
2. The install count, last updated, and source.
3. The install command they can run manually.
4. Offer a choice to install automatically: either for the current project or globally.

**Examples:**

```markdown
The [react-best-practices](https://skills.sh/vercel-labs/agent-skills/react-best-practices) skill provides React and Next.js performance optimization guidelines. (185K installs, updated May 2026, by Vercel Engineering)

Install: `skills add vercel-labs/agent-skills@react-best-practices`
```

### Step 6: Install the skill

After the user has approved, determine whether the skill belongs to global context (`$HOME`) or the current project (`cwd`). If unsure, ask the user.

## When No Skills Are Found

If no suitable skills exist:

1. Acknowledge that no existing skill was found.
2. Offer to help with the task directly using your general capabilities.
