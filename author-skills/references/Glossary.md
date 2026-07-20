# Glossary — Building Quality Skills

A skill exists to wrangle determinism out of a stochastic system; the root virtue is **Predictability**, and every term below is a lever on it.

The terms are grouped by axis: **Invocation** (how a skill is reached), **Information Hierarchy** (how its content is arranged), **Steering** (how the agent's runtime behaviour is shaped), and **Pruning** (how it is kept lean).

## Predictability

How consistently a skill applies the same process across runs. Output varies (e.g. a brainstorming skill diverges by design); behaviour doesn't.

## Invocation

How a skill is reached, and the trade-offs for each.

### Model-Invoked

A skill that keeps its **description** field. The agent sees it and fires autonomously — and the human can still type its name. Model invocation always includes user reach: a description just adds agent discovery. Pays a permanent **context load** on every turn in exchange.

### User-Invoked

A skill with its **description** stripped. Invisible to the agent, reachable only by the human typing its name. Trades agent-discoverability for zero **context load**.

### Description

The skill's machine-readable trigger, and the one **context pointer** a **model-invoked** skill must keep loaded at all times. Its mere presence _is_ the invocation axis: keep it and the skill is model-invoked (and reachable by other skills); delete it and the skill is **user-invoked**, reachable only by the human.

### Context Pointer

A reference in agent's context that encodes how to reach out-of-context material. The **description** is the top-level pointer; disclosed file pointers are the same construct one level down. Its wording, not the target, decides _when_ and _how reliably_ the agent reaches. A vague pointer creates a variance bug: sharpen the wording
first; inline the material only if that fails.

### Context Load

Tokens and attention that a **model-invoked** skill pays permanently for its **description**.

### Router Skill

A **user-invoked** skill that points at your other user-invoked skills — naming each and when to reach for it — so the human remembers one skill instead of many. It can only hint, never fire them. The cure for cognitive load when user-invoked skills multiply.

### Granularity

How finely you divide skills. Finer division spends one of two loads: more **model-invoked** skills spend **context load** (descriptions crowding the window); more **user-invoked** skills spend cognitive load (more for the human to remember). Two cuts guide the split. By **invocation**: make a skill model-invoked when it has a distinct
**leading word** you actually use in prompts. By **sequence**: split a run of **steps** where a step's **post-completion steps** need hiding, since isolating it in its own context clears what follows. Merging sequences exposes each step's post-completion steps to what follows, inviting premature completion.

## Information Hierarchy

How a skill's content is arranged, ranked by how immediately the agent needs it. The levels:

- **Steps** — in-file, primary
- **Reference**, in-file — secondary
- **Reference**, disclosed — behind a **context pointer**

A skill with no **steps** uses only the bottom two levels — a legitimately flat peer-set, not a smell. The hierarchy is independent of invocation: a skill can be all steps, all reference, or both, model- or user-invoked. When a skill has steps, in-file reference that should be disclosed buries them and turns attending to them into a coin-flip — a variance lever, not just a legibility one. Keep the top legible; push down whatever you can.

### Steps (Instructions)

The ordered actions the agent performs. When a skill has them, they are the primary tier — the part that earns its place in SKILL.md. Not every skill has steps: a skill can be all steps (`tdd`), all **reference** (a review), or both, independent of invocation. Every step ends on a **completion criterion**, clear or vague.

### Reference

Material the agent refers to on demand — definitions, facts, parameters, examples, conditional instructions. When a skill has **steps** it is secondary; when a skill has none it is the entire content; or it lives outside any skill entirely — see **External Reference**. Reached via **context pointers**, prime candidate for **progressive disclosure**.

### External Reference

**Reference** that lives outside the skill system — a plain file, no **description**, no **steps**, not invocable — that any skill can point at. The home for shared reference that needn't fire on its own, and the only shared home two **user-invoked** skills can use (neither has a description, so neither can fire the other).

### Progressive Disclosure

Moving **reference** down the hierarchy — out of SKILL.md and behind a **context pointer** — so the top stays legible. Not primarily token optimisation; it protects the **information hierarchy**. Licensed by **branching**: disclose what only some branches need, inline what every path needs. If a pointer fires unreliably on must-have material, sharpen its wording; pull it back inline only if that fails.

### Co-location

Keeping the material an agent needs at once in one place — a concept's definition, rules, and caveats under a single heading, not scattered — so reading one part brings its neighbours with it. The within-file companion to the **Information Hierarchy**: the hierarchy ranks _how far down_ a piece sits; co-location decides _what sits beside it_ once there. There is no formula for the right format of a body of **reference**; the test is that a skill reads like documentation written for the agent, and grouped material reads that way. Distinct from **Duplication**: that repeats one meaning in two places; scattering fragments one meaning across many.

### Sprawl

_Failure mode._ A skill that is too long — too many lines in SKILL.md — whether stale, repeated, or all live and unique. Even an all-live, all-unique skill can sprawl. It costs readability (the agent wades through more before acting, attention thins), maintainability (every extra line to keep **relevant**), and tokens. Cure: push **reference** down behind **context pointers**; split by **branch** or sequence so each path carries only what it needs. Distinct from **sediment** (length from stale accumulation) and **duplication** (length from repeated meaning) — sprawl is length itself, whatever the cause.

## Steering

The levers that shape the agent's runtime behaviour toward **Predictability**.

### Branch

A distinct invocation path — a case the skill handles — so different runs take different paths through it. A skill with many steps may carry many branches; a linear one has none.

### Leading Word

A compact concept already in the model's pretraining that the agent thinks with while running the skill. Encodes a behavioural principle in fewest tokens by invoking existing priors (e.g. _lesson_, _fog of war_, _tracer bullets_).

Serves **predictability** twice. In the body: anchors **execution** — same behaviour every time the word appears; inside flat reference, focuses attention on what to look for. In the **description**: anchors **invocation** — shared language across prompts, docs, and codebase fires the skill more reliably.

### Completion Criterion

The condition that the agent judges against to know when work is done. Two properties make it a lever:

- **Clarity** (can the agent tell done from not-done?) resists **premature completion** — a vague bound like "understanding reached" lets the agent slip to the next step.
- **Demand** (how much it requires) sets **legwork** — "every modified model accounted for" forces thorough work where "produce a change list" does not.

The strongest criteria are both checkable and exhaustive.

### Legwork

The work an agent does behind the scenes within a single step — reading files, exploring the codebase, making changes — rather than offloading to the user. It lives below the step structure: never written as its own step, latent in the wording, controlled by the agent rather than the skill. The within-step counterpart to **post-completion steps**' across-step pull. Raised by a **leading word** (_comprehensive_, _thorough_) or a **completion criterion** that demands exhaustive work — including the demand axis applied to flat reference, which drives a skill of flat reference to cover all its levels. Goes thin when that demand is missing or when **premature completion** cuts the step short.

### Post-Completion Steps

The **steps** that follow the current step. Visible, they pull the agent forward into **premature completion** — the more it sees, the stronger the tug. The defence: hide them by splitting the sequence of steps into two.

### Premature Completion

_Failure mode._ Ending a step before genuine completion — attention slips to being done, not the work. Between-steps: requires **steps**. A no-step skill that quits early is thin **legwork**, not premature completion.

Tug-of-war: visible **post-completion steps** (pull) vs **completion criterion** clarity (resistance). Fuzziness is necessary — a sharp bound holds regardless of later steps. Two levers in order: **sharpen the bound first** (local, cheap). Only when the criterion is irreducibly fuzzy _and_ you see the rush: **hide the later steps** — requires a real context boundary (user-invoked handoff or subagent dispatch; inline model-invoked calls don't clear). Distinct from thin legwork: legwork can be thin even with full step completion.

### Negation

_Failure mode._ Steering by prohibition — telling the agent what _not_ to do — which drags the forbidden behaviour into context and makes it _more_ available, not less. _Don't think about the pink elephant_, and the elephant is all there is; _never write verbose comments_, and verbosity is the pattern the agent has just read. The negation is a weak modifier the strongly-activated concept overruns; the ban half-reads as an instruction to do the thing. Its **leading word** is the _elephant_: whatever a prohibition names into the frame. Cure: prompt the **positive** — describe the target behaviour ("write one-line comments") so the banned one is never spoken. A prohibition earns its place only as a hard guardrail on a behaviour you cannot phrase positively; even then, pair it with the positive target so attention lands on what to do.

## Pruning

Keeping a skill lean — each remedy paired with the failure it cures.

### Single Source of Truth

The desired state where each meaning lives in exactly one authoritative place, so a change to the skill's behaviour is a change in one place. **Duplication** is its violation.

### Duplication

_Failure mode._ The same meaning given more than one **single source of truth**. Costs maintenance (change one place, you must change the others), costs tokens, and inflates prominence — repeating a meaning weights it on the hierarchy past its real rank. The accidental inverse of a **leading word**, which raises attention on purpose by repeating a token, never the meaning.

### Relevance

Whether a line still bears on what the skill does — the lens for what to keep. A line loses relevance either by never bearing on the task (mere exposition, or a **branch** that should be disclosed) or by going stale: drifting out of date as the behaviour or world it describes changes. Shorter skills are easier to keep relevant: each line is cheaper to check. Distinct from **no-op**: relevance asks whether a line bears on the task, not whether it changes behaviour.

### Sediment

_Failure mode._ Layers of old content that settle in a skill and are never cleared, because adding feels safe and removing feels risky — stale and irrelevant lines accumulate and you must core through them to find what is still live. The default fate of any skill without a pruning discipline; the slow erosion of **relevance**, as opposed to **duplication**'s repeated meaning.

### No-Op

_Failure mode._ An instruction that changes nothing because the model already does it by default — you pay load to tell the agent what it would do anyway. The test: does a line change behaviour versus the default? A line can be **relevant** and still be a no-op. The same priors that make a **leading word** free make a no-op worthless.

A leading word is a _technique_; No-Op is a _verdict_ on a line — and they cross. A leading word too weak to beat the default is a no-op (_be thorough_ when the agent is already thorough-ish), and the fix is a stronger word (_relentless_), not a different technique. So the No-Op test — does it change behaviour versus the default? — is also how you grade whether a leading word is earning its repetitions. This is model-relative, not reader-relative: two people disagree over whether a line is a no-op disagree about the default, and settle it by running the skill, not by debate.
