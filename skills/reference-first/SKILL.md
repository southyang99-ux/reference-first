---
name: reference-first
description: Force a reference-scouting step before building anything new. Use when the user starts a new project or product, adds a new feature, interaction paradigm, or page type to an existing project, or enters an unfamiliar domain (new algorithm, category, or platform). Produces a short reference brief — a pair of references (near-domain + far-domain), a structured comparison, and a 3–5 line conclusion — before any code or design work begins. Skip for bug fixes, changes that follow existing in-project patterns, and pure copy tweaks.
---

# Reference First — scout before you build

New things built from a blank page converge on the generic. This skill inserts one cheap step between "let's build X" and building X: find two existing solutions, compare them, extract what transfers. The method below encodes findings from analogy research and design-fixation research — follow the steps as written; each guardrail exists to counter a documented failure mode.

## Step 0 — Confirm the trigger

Run this skill when the task is: a new project, a new feature or interaction paradigm in an existing project, or an unfamiliar domain.

Do NOT run it for: bug fixes, changes that follow an existing in-project pattern, copy tweaks. If unsure, ask the user: "Should we run the reference step this time?" Never silently skip, never silently force.

## Step 1 — Name the core uncertainty

Before searching, state in one line what kind of unknown dominates this task. Pick 1–2:

- Interaction pattern (how the user operates it)
- Information architecture (how content is organized and navigated)
- Visual style (how it looks and feels)
- Data structures & algorithms (how it works inside)
- Copy tone (how it speaks)
- Pricing & monetization (how it charges)

The reference type must match the uncertainty type. Looking at visual references when the real unknown is information architecture produces confident-looking wrong answers.

## Step 2 — Write the query

Query quality determines reference quality. Do not search for "good examples of X". Formulate the query around the structural problem:

- Weak: "good onboarding examples"
- Strong: "how do low-frequency tools solve the 6-months-later recall problem"

Template: "how do [adjacent or analog category] products solve [the structural problem]" — the act of naming the structural problem is itself half the design insight.

## Step 3 — Assemble a pair (never a single reference)

Find exactly two references:

1. **Near-domain**: a direct competitor or same-category product
2. **Far-domain**: a product from a different field that faces an isomorphic problem. State the analogy logic explicitly: "Y in domain X is structurally the same problem because…"

Why a pair: comparing two cases extracts the shared principle; studying one case teaches only that case (analogical encoding — Gentner, Loewenstein & Thompson 2003). Why far-domain: near-domain-only references cause convergence on the incumbent's design, flaws included (design fixation — Jansson & Smith 1991).

Use web search, browser tools, or design-reference MCPs (Mobbin, Design Inspiration) to fetch the references. For code, use up-to-date-docs tools (Context7) or repo-Q&A tools (DeepWiki) rather than memory.

For new-product tasks, also glance at the graveyard: discontinued apps and failure post-mortems in the category are the cheapest failure data available — live references alone carry survivorship bias.

Scouting discipline:

- **Budget**: 2–3 searches, minutes not hours. This is a checkpoint, not a research project.
- **Verify existence**: every reference must be confirmed through tools (search results, live pages, MCP data). If no verification tool is available, say so and ask the user to supply references — never cite a product or feature from memory alone.
- **Empty results are information**: if 2–3 searches surface no solid near-domain reference, state that plainly and say what you think it means (genuinely novel idea, or the category goes by a different name). Lean harder on the far-domain analog or proceed without — never pad the brief with a weak reference to fill the slot.

## Step 4 — Compare (this is the actual work)

Answer these questions explicitly, in writing:

1. What structure do BOTH references get right? (shared structure = likely a real constraint of the problem, not a style choice)
2. Which parts are transferable principles, and which are surface style that belongs to their context, not yours?
3. What do both get wrong or leave unsolved? (do not import their flaws; fixation research shows people copy example flaws without noticing)
4. How have products like this actually fared — alive, growing, abandoned? Who tried something similar and died, and of what? (references are also base-rate evidence on whether the thing is worth building at all — the outside view)

## Step 5 — Reference conclusion, then build

Compress the findings into 3–5 lines and put them at the top of the plan:

- **Steal**: which structure/principle to adopt
- **Avoid**: which pitfall both references reveal
- **Deliberately not copy**: which visible feature you are consciously rejecting, and why

Only after this conclusion exists may design or code begin.

## Guardrails against fixation

- If the near-domain is crowded and mature, weight the far-domain reference more heavily
- When the task is creative (visual, naming, concept), have the user sketch their own first take BEFORE deep-diving references — exposure order matters
- Keep the conventional/novel balance: most of the design should follow category conventions; inject the atypical element in one or two deliberate places, not everywhere (Uzzi et al. 2013)

## Escape hatches

- The user can say "skip references" at any time — comply immediately, once
- The user can ask you to scout on their behalf — do the search, but present the comparison questions back to them; the conclusions are theirs to make

## Grounding

- Gentner, D. (1983). Structure-mapping: A theoretical framework for analogy. *Cognitive Science*, 7(2).
- Gentner, D., Loewenstein, J., & Thompson, L. (2003). Learning and transfer: A general role for analogical encoding. *Journal of Educational Psychology*, 95(2).
- Jansson, D. G., & Smith, S. M. (1991). Design fixation. *Design Studies*, 12(1).
- Uzzi, B., Mukherjee, S., Stringer, M., & Jones, B. (2013). Atypical combinations and scientific impact. *Science*, 342(6157).
- Gavetti, G., Levinthal, D. A., & Rivkin, J. W. (2005). How strategists really think: Tapping the power of analogy. *Harvard Business Review*, 83(4).
- Kahneman, D., & Lovallo, D. (1993). Timid choices and bold forecasts: A cognitive perspective on risk taking. *Management Science*, 39(1).
