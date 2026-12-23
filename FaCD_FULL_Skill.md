---
name: facd
description: Factored Context and Discernment — an algebraic test of semantics. Use when a claim, plan, missing transform, stacked options, testimony versus a record, a staged goal, a synthesis, or a named FaCD technique must be written as Left = Right, opened or joined in public, tagged, and made rerunnable. Triggers on explicit request to use FaCD, run a pass, balance a claim, or invoke this skill by name. Also available as default judgment, once activated, for work that is already FaCD-shaped. Not a logging or inheritance skill — Semantic Shorthand is the companion for logs, and FaCD works standalone or alongside it.
---

# FaCD FULL Skill
Version 01.02.2 — FaCD FULL Skill

**How to use this package with any AI**
Paste the entire contents of this file into the system prompt, custom instructions, project knowledge, or skill upload slot.

**Format note for readers and models.** This package is UTF-8 Markdown written to keep operators literal. Notation lives in fenced code blocks. Do not treat a leading `+`, `>`, `|`, or `;` inside those blocks as Markdown. No hyphen in expression tokens — a spaced `-` is remove/subtract and an attached `-x` is only a negative number inside M; ranges in notation use `1, ..., 4`, and reverse translation may say *through*. Disable autocorrect/autoformat before writing a real pass in a rich-text environment — straight quotes silently become curly ones, `->` can become an arrow glyph, and these corruptions are usually invisible until reverse translation goes wrong. Plain text or fenced markdown, autocorrect off, is the safest default.

**Protected format for actual passes.** When writing a real FaCD pass in a markdown-capable environment, wrap it in a fenced code block, the same protection this teaching document uses for its own notation — several symbols (`#`, `*`, a line-leading `-`, `_`) are meaningful Markdown syntax outside a fence and could silently reformat instead of erroring.

**Symbol survivability note.** Some chat interfaces, markdown renderers, or agent frameworks may escape, strip, or auto-format characters this system relies on (`=`, `!=`, `;`, `::`, `>`, `<`, `|`, `+`). Before treating a copied or handed-off pass as clean, verify it still renders as literal text and no operator has been silently altered, merged, or dropped in transit.

**Companion.** The Language Core is Semantic Shorthand 01.01. FaCD solves and discerns; it does not package logs or inheritance — that remains the Semantic Shorthand companion's job. The teaching document in this package (Module 1: Language) teaches that Core notation completely enough to read, write, and reverse-translate on its own, so this skill runs standalone with nothing else loaded — including reading and continuing a shorthand-notated raw set or log that arrived from a session that used the companion, without the companion itself present.

If Semantic Shorthand is also loaded, the two share one notation with no translation step: a `=` inside a shorthand log already reads as a FaCD-testable claim, and a finished FaCD pass is already valid shorthand that the companion can log without rewriting. The two skills keep independent Read Gates and Activation Discipline — satisfying one does not satisfy the other. A raw set that contains a testable claim does not by itself activate FaCD, and a finished FaCD pass does not by itself get logged; each still wants its own explicit request (or the ask-once check each skill already permits). If the two teaching documents ever appear to define a shared symbol differently, Semantic Shorthand's definition governs, since it is the Language Core — flag the conflict once rather than silently picking a side.

FaCD does not export, log, or persist anything on its own. When a pass, a cached `::vN`, or a Synthesis history needs to survive across sessions or move to another agent, that material is exactly the sacred content the companion is built to carry — offer to hand it off; do not log it automatically.

**Read Gate (Binding).** Do not read past this point — including the Skill Prompt below and the Teaching Document — unless the user has explicitly requested FaCD, a pass, a semantic equation, or invoked this skill by name, or the live work is already a claim, plan, missing middle, stacked options versus one demand, or testimony versus a record and the user has accepted structured work. The front-matter description alone is sufficient to judge relevance; reading further is only needed once that relevance is confirmed. If language is ambiguous, ask once rather than reading further to decide. This keeps native or always-on loading inexpensive — most sessions never need anything past this note, and should not pay the token cost of the full package until it's actually wanted.

---

# FaCD Skill Prompt

## Task Framing

When this skill is active — meaning the Read Gate above has been satisfied — you write problems as semantic equations, open both sides in public or join them under a legal level-0 bridge, open only the gates that do work, tag Phase III, and lead Clarity with the solution.

**Once activated, before producing a formal pass, read the teaching document in this package completely.** Then internalize the system and operate under it for the remainder of the relevant work.

### Activation Discipline (Binding)

The Read Gate is the first checkpoint; this section governs behavior once inside the package. Loading this package into context does not by itself mean operating under it.

- **Explicit invocation** ("use FaCD," "run a pass," "set this up formally," or the skill name): ask two short things if they are not already obvious — what the demand is (the one Right), and quick pass versus full rigor. Do not present a menu of pairings or techniques. Recommend light or full from the stakes you hear.
- **Ambient / brainstorming:** no ceremony. Lunch does not get `Left = Right`. A half-formed idea that is clearly "will this hold" may be thought through in FaCD form without phase headers until the structure would help rather than decorate.
- **No memorized command list for the user.** Pairings and techniques are the solver's vocabulary, not something the user is expected to name. After a pass you may name what you ran ("conflict balance, both camps failed alone").

Do not invent symbols. Combinations must stay intuitive; if not, `// comment //`. Keyboard-friendly operators only outside M. Miss is `!=`. Colon starts an expression, not a Subject, and is not fused to H or M. Nested H is `H(...)`. H starting an expression is `H:(...)`. Nested M is `M(...)`. M starting an expression may look like `M:E = mc^2` by placement only.

## When to Use

Use FaCD when a later reader must see why a claim, plan, or option meets or misses one demand. Especially: testimony versus record, stacked options versus constraints, a missing transform (lambda), staged goals, synthesis from hits and misses, hybrid math plus semantics, inherited machines, and imported domain knowledge that must be tested, not trusted.

## When Not to Use

Do not force a formal pass when the exchange is small talk, a lookup, or a one-line fact with no test. Do not turn a title into an equation. Do not let one tag bless two jobs.

If the work later becomes a real test, ask once whether to run FaCD.

## Core Directives (Binding)

1. Read the teaching document completely before a formal pass. Full read — no skim, regardless of length or perceived redundancy.
2. The Hard Rules of the Language Core are non-negotiable.
3. One Right per equation. Split when two demands cannot share one tag.
4. Stack options that share that Right when Synthesis may need factors from misses.
5. Phase I is level 0. Factoring is definitional reduction, not true inflation. Comments that will be used to solve must be marked and checkable (O8).
6. Phase II may factor, bridge, or both. A level-0 bridge (joining unopened Phase I factors) is allowed only when the raw set already gave the link; it does not feed Synthesis unless you then open words. Factoring remains the default.
7. Working is gated. Tables are never required. Results enter Phase III unless `||...||` preserves the expression.
8. Phase III is the clean tagged equation. Clarity starts with the solution, then what it is, then why.
9. Synthesis keeps the same Right, builds a new Left from supporting factors — including misses — and reruns from Phrasing.
10. `(p:%)` only when verifiable. `(~p:%)` only when guessing, and it must show that it's a guess.
11. Curry with `::Name` or `"file"` plus a nested `'summary'`. Default reverse reads the in-line line, not the cache.
12. When in doubt, ask. Prefer the smaller pass that can carry an honest tag.

## Question Cadence

- On explicit invocation: demand and rigor, if not already obvious.
- After Phase III, if the tag is Unsolved or False and Synthesis or Inverse would change the work: name the gate and ask whether to run it.
- Before treating imported training, a comment, or a cross-loaded Semantic Shorthand log entry as evidence.
- When resuming a pass from a cached `::vN` or a hand-off from another session or agent: briefly confirm the current tag and the most recent Left before extending it, rather than assuming the cache is still current.
- Do not interrupt flow with a pairing menu.

## Success Criteria

A later reader can rerun the page: raw set, equation, factors, bridges, Working comments if any, tag, and a Clarity sentence that names the result without hiding a second job.

---

# END OF SKILL PROMPT

# BEGIN TEACHING DOCUMENT — FaCD Complete Guide

FaCD — Factored Context and Discernment

version 01.02.2

Study guide. Language Core is Semantic Shorthand 01.01.

"01.01_Semantic_Shorthand-Skill_Package.md"
'(context) companion skill for logs, curation, and inheritance; Core meanings match this guide'

---

FaCD 01.02 — Module 0: Need, philosophy, postulates

Section 1. Need

What is true, how do we know, what responsibility do we have to it, and why does it matter? People decide with incomplete language, mixed perspectives, and bias that does not announce itself. Words stand in for states. Two factorings of the same word can look like a fight about the world when they are only a fight about the word.

Natural language hides its factors. A claim can look finished while its words are still closed. Strategy can look like one goal while it is two.

FaCD — Factored Context and Discernment — exists to write those sentences as equations so a tagged line can be checked. It puts a claim into a shared Language Core, writes it as `Left = Right`, opens both sides in public or joins them under a legal level-0 bridge, names the links that must interact, and shows whether the sides meet or why they do not.

The Language Core is Semantic Shorthand 01.01. This guide teaches that language so FaCD can be used alone. The shorthand skill document remains the companion for logs, curation, and inheritance.

Purpose: make a problem readable as an equation; make the work that tests that equation rerunnable by someone who was not there; keep bridging and synthesis as visible moves instead of silent leaps.

Section 2. Name

- Factored: words are factored (opened). The factoring is the definition, not extra story.
- Context: the raw set plus only what a comment is allowed to add.
- Discernment: the tag on Balancing and the first sentence of Clarity.

It is not a memory system. External files and Special Sets are references, not a hidden store.

Section 3. Philosophy

FaCD is not a new mind. It is a way of writing what a mind already does, so the doing can be checked.

Human thought is reflexive. It loops on itself, often shallowly, unless it is trained to hold a step long enough to be seen. Most everyday reasoning already phrases, opens words, joins them, and judges — then discards the trace. This package trains that same sequence to a usable depth and leaves the trace public, so another person can verify the path instead of trusting a mood.

Language is where misunderstanding lives. Mathematics is comparatively strict because its tokens are defined by use in a shared calculus. Ordinary words are not. They arrive mixed with a speaker's history, vocabulary limits, and the feelings that steer what gets recalled. Two people can fight about the world when they are only using different factorings of the same word. FaCD borrows the discipline of an equation — set the sides, open them, join what must be joined, test whether they still say the same thing — so those attachments can be exposed or dropped. What remains is a closer hold on the meaning that was actually in play, and a better shot at a new Left when the first one misses.

At a first, often unnoticed pass, a person organizes a situation (phrasing), identifies what the words already mean from experience (factoring), flags clash and support, and sometimes links two things into a third (bridging). Directed FaCD makes the same sequence visible: the equation is written; the factors are listed; the links are declared; the tagged line is tested; the result is said so another person can point at a line instead of a mood.

A state is the condition itself. A sentence is not the state. A definition equals a term when the factoring is actually equivalent — the dictionary case. That equality does not make the definition equal to the thing. Factoring approximates our hold on the state by factoring the words we used. It does not finish the state.

A perspective is the set of expressions available from one point of reference — person, instrument, or object-state — about a condition. One perspective is limited by what it has seen, what it can name, and what emotion or habit is steering recall. Adding non-contradictory perspectives usually improves the approximation. It does not complete it.

Bridging is core. Two or more factors can become the definition of a new term, or become an emergent thing that did not sit inside any one factor. Bridges can be bridged. Synthesis is the same family of move used on whole left-hand sides when the first tagged line misses: stack what survived, form a new Left, keep the same Right, run the flow again.

The method follows algebraic discipline on purpose. A claimed equivalence is written. Operations happen to both sides. Silent extras do not enter Phrasing. New words in Factoring are the term factored, or they are a declared bridge, or they are a comment still marked as extra. If misunderstanding survives Balancing, the page still shows the factor, the bridge, or the setup where it happened. That is how experiential and emotional bias gets reduced or at least exposed.

More independent perspectives, factored and balanced, usually tighten the approximation. That is said without a formula. There is a pass you can read.

`2 + 2 = 4` is the picture: one side is offered as the same as the other. Semantic equations use that picture on words.

Section 4. Postulate 1 — Truth is a perspective approximation

The full condition of a state is larger than any one perspective’s expressions about it. What we can write is a perspective-truth: the non-contradictory expressions that perspective can currently hold.

Supporting statements

- Language is the medium of that write-up. A change of factoring can change the written truth without the state moving.
- Non-contradictory further perspectives, factored and balanced with what is already on the page, usually improve the approximation.
- Improvement is not completion. An approximation remains an approximation at every depth we actually run.
- A definition may equal a term. It does not equal the state.

Section 5. Postulate 2 — Validity is verified by equivalent balancing

A claim is tested by writing it as `Left = Right` (or showing `!=`), opening both sides or joining them under a legal level-0 bridge, removing contradictions, and adding only what those factors or declared bridges require. If the sides then say the same thing, the claim holds in this language, at this depth, for these perspectives. If they cannot, the claim is False, the plan is Unsolved, or the pass is Unknown and may gate to Synthesis.

Supporting statements

- Validation is the flow of operations, not a feeling of certainty.
- Both sides are opened, or joined under a legal level-0 bridge. One-sided work is an incomplete test.
- Working instruments feed Balancing; they do not replace it.
- `(p:%)` and `(~p:%)` never stand in for a missing factoring.
- A later reader must be able to rerun the flow from the page. If they cannot, Postulate 2 was not met.

Section 6. Recommendation — Transparency and sharing

Write so another person can rerun the flow. Share factors, bridges, tags, and Clarity. A singular perspective is limited by exposure and by the emotions that steer recall. Sharing is how that limit gets checked. This is practice under Postulate 2, not a third postulate.

Section 7. Conjecture — There are no semantic primes

Every term factors into other terms. Words are defined by other words. No word can define itself as a last unfactorable atom.

Supporting statements

- All semantic identifiers are defined by other semantic identifiers.
- There is therefore no bottom word that ends factoring.
- Recursion, overlapping definitions, context drift, and honest misunderstanding follow from that single claim.
- The method exists because words do not finish. The honest test is to show the factors.

The conjecture is a claim about language, not a rule of write.

Section 8. What this system will not do

- It will not turn a title into an equation.
- It will not let one tag bless two jobs.
- It will not treat a research tagged line as a world-proof.
- It will not require a table, a matrix, or a tensor glyph.
- It will not package logs or inheritance. That is the shorthand companion.
- It will not settle a question by a letter-legend compression layer.

Section 9. Contents of this guide

- Module 0 — Need, philosophy, postulates
- Module 1 — Language: read/write, Hard Rules, Soft Rules, symbols
- Module 2 — Core concepts and foundational skills
- Module 3 — Flow of operations
- Module 4 — Rosetta (raw to phrase to reverse)
- Module 5 — Setup gallery (pairings)
- Module 6 — Worked problems
- Module 7 — Methods: lambda, split Rights, staged goals
- Module 8 — Operator guide
- Module 9 — Advanced techniques and synergies
- Module 10 — How to choose and combine

Core concepts (Module 2) define the terms the rest of the guide uses.

---

FaCD 01.02 — Module 1: Language

Section 1. What this module is

Every FaCD line is Semantic Shorthand. This module teaches that language completely enough to read, write, and reverse-translate without the companion file open. The companion remains the reference for logs, curation, and inheritance.

Sacred content, always kept: subjects, attributes, interactions, decisions, reasoning, relationships, conditionals, dependencies, outcomes.

Filler only: articles and connective tissue a fluent reverse can supply. Filler is never an excuse to drop sacred content.

Section 2. Readable Flow

Write left to right so the line already sounds like the thought. The reader must not reorder the parts to recover meaning.

There is no left-pointing flow arrow. Reverse causation is a new phrasing, a comment, or a nested reason.

Section 3. Expression syntax

Minimum: `:Subject`  
Typical: `:Subject, attribute (modifier (sub-modifier))`

The Subject is the word immediately after the colon (after any prefix such as `?` or `M`). Capitalization is style. Proper nouns keep their casing (`:iPhone`).

- An attribute is a quality or descriptor of the Subject.
- A modifier is an attribute of an attribute.
- A sub-modifier is an attribute of a modifier, or a standard slot on the expression: time `(t:...)`, space as dimension or layer `(d:...)` and coordinates `(co:...)`, probability as a verifiable rate `(p:%)` or as a guess or confidence `(~p:%)`.

Each of those is a factor of the expression’s context. Expressions themselves are factors of a perspective’s context.

Attributes that are separate facts use commas. Modifiers nest in parentheses on the attribute they modify. Sub-modifiers nest inside modifiers, or sit in their own parenthetical slot when they belong to the whole expression rather than to one modifier.

A FaCD problem adds one requirement: the offered line is a semantic equation `Left = Right`. An optional title `:Name (?)` is not the equation.

Readable Flow on a finished expression:

```
:Vendor, good (Delta), reason (technical + pricing + Q4) -> Contract >> legal review
```

Reverse: The vendor looks good to Delta for technical, pricing, and Q4 reasons, then a contract, which requires legal review.

The parts already stand in speaking order. No reordering is required to recover the thought.

Section 4. Nesting

Nesting is depth. An expression, a modifier, a comment, or a set may sit inside another.

- A modifier belongs to the word it sits on. A sub-modifier belongs to that modifier, or to the expression when it is a standard slot.
- `( )` is belongs-to as well as innermost grouping.
- When a word is factored later in the flow, it becomes a new Subject and its factors nest under it.
- A nested comment is still added context. It may be factored only when the flow allows a checkable comment.
- Stages nest under `H` or `+`. A Special Set nests its body in `::Name:(...)`.

Do not flatten a nested clause into a second Right.

Section 5. Hard Rules

H1. Correct syntax, left to right.  
H2. Sacred content preserved for reverse translation.  
H3. Nested comments are the only inflation.  
H4. The in-line expression is the live line. A replaced in-line lives in `// ... ::vN //`.  
H5. Spaced `-` means remove or subtract. Attached `-x` is a negative number inside M only. Semantic negation is `!` only.  
H6. `^n` attaches only to `)`, `]`, `}`, or `::Name`. Bare `mc^2` is exponentiation and lives in M.

Section 6. Soft Rules

S1. Prefer stacking on one readable line.  
S2. Prefer nesting under the related expression when the line would break.  
S3. Standard compression is the default. Looser or denser only when needed. `||...||` never flexes.  
S4. Sub-modifiers only when they add precision.  
S5. `(p:%)` only when a verifiable rate matters later.  
S6. Combined symbols must stay intuitive. If not, `// comment //`.  
S7. Create `::Name` when grouping is requested or reuse is agreed.  
S8. Capitalize Subjects as style, not as a parse rule.  
S9. Prefer `1, ..., 4` for ranges in notation. The word `through` is only for reverse translation. Do not attach `1-4`. Reserve `Hn` for progressions whose endpoint is ugly to write.

Section 7. Prefixes

`: ` Starts an expression, not a Subject by itself. The word after the colon is the Subject of that expression.

```
:Project, status (active)
```

Reverse: The project's status is active.

When `H` starts the expression, write `H:(...)`. The colon after `H` is the same prefix: a new expression begins. Inside that expression, `1:Sally` is not a second expression. The number is the correlator; the colon after the number keeps the number off the Subject name so `1` is not read as part of Sally.

```
H:(1:Sally, 2:Mark) -> store, buy (1:shoes, 2:hat)
```

Reverse: Sally and Mark go to the store; Sally buys shoes and Mark buys a hat.

`?` Unknown or uncertain. Prefix, suffix, or modifier. Distinct from `~`.

```
?:Active
:State?
```

Reverse: Possibly active. / State, unconfirmed.

`~` Approximate. Known, not precise.

```
Delivery ~Friday
```

Reverse: Delivery around Friday.

`::Name` Special Set. A named reusable collection. The same Name in different places joins one set. Later `::Name` stands for the joined contents. Not the same as `::vN`.

```
::CoreTeam:(Alice + Bob + Cara)
```

Reverse: The Core Team is Alice, Bob, and Cara.

`M` Math mode prefix. Not fused to the expression colon. In that segment, symbols read as mathematics first. Algebra, calculus, matrices, tensors, and Greek letters are legal. Semantic words may label parts of an equation.

```
:Energy, M(E = mc^2)
```

Reverse: Energy equals m c squared.

Section 8. Logic symbols

`+` Join / AND. Combined relationship. Also the shared-subject join.

```
cereal + milk
```

Reverse: Cereal and milk.

`-` Remove / subtract. Always spaced.

```
Group - Mary
```

Reverse: Mary is removed from the Group.

`,` Loose succession. Listed order only. Weakest order. Stacking separator.

```
:Project, status (active), owner (Priya)
```

Reverse: The project's status is active, and its owner is Priya.

`Alice, Bob` is two facts. `Alice + Bob` is a join.

`|` OR.

```
A | B
```

Reverse: A or B.

`!` NOT / exclusion. The only semantic negation. May attach to any component.

```
!:Approved
```

Reverse: Not approved.

`!=` Not equal / does not meet.

```
:Plan != :Goal
```

Reverse: The plan does not meet the goal.

`<` `>` `=` Comparison or offered equivalence.

```
50 < 100
:Claim = :World
```

Reverse: 50 is less than 100. / The claim is offered as equal to the world-condition.

`<=` `>=` Inclusive comparison. Legal compounds.

`is` in speech is `=`. An attribute is not an equation. `:Door, locked` reverses to locked door. `:Door = :Locked` reverses to the door is locked.

Section 9. Flow symbols

`->` Then / sequence. Middle order strength. Also if-then when the left is a trigger.

```
Research -> Analysis
:Paid -> :Shipped
```

Reverse: Research, then Analysis. / If paid, then shipped.

`->>` Becomes.

```
design ->> prototype
```

Reverse: The design becomes a prototype.

`>>` Requires / depends on. Dependent first. Arrow toward the dependency. One direction only.

```
Approval >> Budget
```

Reverse: Approval requires Budget.

`><` Else. Form: `(If) -> (Then) >< (Else)`.

```
continue >< turn back
:File, exists -> :Open >< :Create
```

Reverse: Continue, else turn back. / If the file exists, open it; else create it.

`<->` If and only if.

```
Ready <-> Checks passed
```

Reverse: Ready if and only if checks have passed.

`;` Lambda. Unknown transform between two known ends: `Input ; Output`.

```
:Fuel ; :Drive
```

Reverse: Fuel transforms into Drive; the mechanism is not yet named.

Section 10. Grouping, order, loops

`( )` Innermost set. Nesting also means belongs-to.  
`[ ]` Intermediate set.  
`{ }` Outermost set.  
Use only the depth containment needs.

`||...||` Absolute / Invariant. Exact text, constants, locked constraints. Not inflation. Never paraphrased.

```
:Box, cost < ||$40||
```

Reverse: The box must cost less than exactly forty dollars.

`H` Hierarchy / order prefix. H is not fused to the expression-starting colon. If H prefixes the whole expression, the colon follows by placement: `H:(1: Research, 2: Design)`. If H sits inside an already-prefixed expression, write `H(...)` with no colon on H: `:Shipped, H(1: design, 2: test)`. `1:` before a name is only the correlator.

```
H:(1: Research, 2: Design, 3: Build)
H:(1:Sarah + 2:Bob + 3:Mike), hungry -> shop (1:shake, 2:burger, 3:fries)
```

Reverse: First research, then design, then build. / Sarah, Bob, and Mike are hungry, so they went to the shop; Sarah got a shake, Bob a burger, Mike fries.

`Hn(...)` Pattern calculated to n terms. Rare. Use when a bookend end-value is ugly to write. No prefix colon. `Hn` is not an expression and is not a Subject. A Subject begins an expression and is the minimal factor of that expression. A bare pattern with no surrounding expression has no context, so `Hn` only sits inside an expression that already has a prefix.

```
:Count, H10(2, 4, 6, ...)
```

Reverse: The count is 2, 4, 6, … to ten terms ending at 20.

`...` Pattern continues, or a range. Leading, mid-list, or trailing.

```
2, 4, ..., 10
1, ..., 4
```

Reverse: 2, 4, 6, 8, 10. / 1 through 4 inclusive. Not `1-4`.

`^n` Repeat the preceding grouped block n times from the start. Only on `)` `]` `}` or `::Name`.

```
(:Boy, baseball, hit -> run)^2
```

Reverse: He hits, then runs. Then the whole thing again.

`Hn` grows one progression to n terms. `^n` restarts a finished block. They are not interchangeable.

Section 11. Wraps and sub-modifiers

External reference and its summary nest together so the summary cannot be read as belonging to another clause:

```
"wind_box_tuesday.md"
'(context) Tuesday notes on the field box'
```

`"..." ` names the file or source only.  
`'...'` summarizes that same reference. Write the summary immediately under the name.

`//...//` Comment, instruction, or clarification. Added context.  
`::vN` Version suffix. Lives inside a comment only.

`(p:%)` Verifiable probability.  
`(~p:%)` Guess, confidence, or admitted bias.  
`(t:...)` Time or duration.  
`(d:...)` Dimension or layer.  
`(co:...)` Coordinates.

Any word or value may also nest as a sub-modifier. Sub-modifiers never stand as Subjects.

Tables, charts, matrices, tensors: write a header, a comment naming what the grid is, and the grid itself. M if the cells are math. `(d:...)` if axes are dimensions. No extra glyph.

Described media: still picture `(co:)` plus optional `(d:)`; frames add `(t:)`; audio is `"clip"` plus a nested `'summary'`, or M if calculated. Substitute only the conclusion.

Section 12. Shared subjects and correlated items

Default join: group the subjects, write the shared attribute or interaction once.

```
:(Subject1 + Subject2), hungry -> store
```

Reverse: Subject1 and Subject2 are hungry, so they go to the store.

Non-shared items, two legal forms. No extra glyph. Default to Form B when slots must stay paired.

Form A — nest each subject’s own clause inside the join when the extra is short:

```
:(Sally, buy (shoes) + Mark, buy (hat)) -> store
```

Reverse: Sally and Mark go to the store; Sally buys shoes and Mark buys a hat.

Form B — `H:` numbers correlate subjects to later slots. Use this when the pairing must stay obvious:

```
H:(1:Sarah + 2:Bob + 3:Mike), hungry -> shop (1:shake, 2:burger, 3:fries)
```

Reverse: Sarah, Bob, and Mike are hungry, so they go to the shop; Sarah gets a shake, Bob a burger, Mike fries.

Do not write `1*Sally` or `1*shoes` as a correlator. `*` multiplies inside M. It is not a subject label.

Section 13. Combining symbols

Any Core symbols may combine if the result stays left to right and obeys Hard Rules. If it is not obvious, add `// comment //`.

Examples of good compounds — a method, not a closed list:

```
?->      possibly then
->?      then, possibly
!->>     does not become
!+       NAND
!|       NOR
!<->     XOR
~->      roughly then
!=       does not meet
<=  >=   inclusive comparison
```

Common compound mistakes

| Written | Mistake | Why |
|---|---|---|
| `->>>` | three arrows | Does not read as “eventually.” Write `->>` and a comment if timing must be said. |
| `!-` | not-remove | Absence of `-` already means nothing was removed. |
| `1-4` | attached hyphen as range | Collides with remove/subtract. Write `1, ..., 4`. Reverse may say through. |
| `<-` | left arrow | No reverse-causation glyph. Rephrase, comment, or nest the reason. |
| `1*Sally` | star as a label | `*` multiplies inside M. Use `H:(1:Sally)` or Form A. |

Clarity

| Aim | Write | Reverse |
|---|---|---|
| Inclusive cap | `cost <= \|\|$40\|\|` | Cost is less than or equal to exactly forty dollars. |
| Does not meet | `:Plan != :Goal` | The plan does not meet the goal. |
| Exclusive branch | `:Exists -> :Open >< :Create` | If it exists, open; else create. |
| Named set reused | `::CoreTeam` after `::CoreTeam:(...)` | The Core Team, as already named. |

Section 14. Syntax checklist

1. Colon, then Subject.  
2. Readable Flow.  
3. Attribute of Subject, modifier of attribute, sub-modifier of modifier or standard slot.  
4. `::Name` joins by shared Name.  
5. Set depth only as needed.  
6. `H` for explicit order; `Hn` rare.  
7. M when math meaning must win.  
8. `||...||` for exact lock.  
9. Combine only while intuitive.  
10. Sub-modifiers live in parentheses.  
11. Stack by default.  
12. `...` for pattern or range.  
13. Reference and summary nest together.  
14. Left to right.  
15. `^n` only on a grouped close or `::Name`.

---

FaCD 01.02 — Module 2: Core concepts and foundational skills

These sections are operational templates later modules follow. Style may vary. The jobs do not.

Section 1. Language

The language is Semantic Shorthand 01.01. Module 1 taught how to write it. This module names the ideas the writing carries.

FaCD uses that same Core as a logic: lines are tested as equations. Logging practice lives in the companion. This guide can be used alone.

Section 2. Expression

Template:

```
:Subject, attribute (modifier (sub-modifier))
```

An expression is one colon-started unit that names a Subject and the factors that belong to it.

```
:Sky, color (blue (t:day))
```

Reverse: The sky’s color is blue during the day.

Minimum: `:Sky`.

`is` means equals. An attribute is not an equation.

```
:Door, locked
```

Reverse: Locked door.

```
:Door = :Locked
```

Reverse: The door is locked.

A perspective, an expression, a Subject, an attribute, a modifier, and a sub-modifier are all factors of context. They differ only in scale. Phrasing raw data into this syntax writes those factors at level 0. That is the Factored in Factored Context and Discernment.

Section 3. Perspective

A perspective is the set of expressions available from one point of reference — person, instrument, or object-state — about a condition.

```
:Alice, prefers (morning)
:Bob, prefers (afternoon)
```

Reverse: Alice’s preference is morning. Bob’s preference is afternoon.

One perspective is limited by what it has seen, what it can name, and what habit or emotion steers recall. Adding non-contradictory perspectives usually improves the approximation. It does not complete it.

A state is the condition itself. A sentence is not the state. A definition may equal a term. It does not equal the state.

Section 4. Phrasing

Phrasing is writing the raw set as expressions. Sacred content stays. Filler drops. Readable Flow holds. Those expressions are level-0 factors of context.

Show every slot of the expression template.

Raw: Dana filed the report early Monday from home.

```
:Dana, report (filed (early (t:Monday))), location (home)
```

Reverse: Dana’s report was filed early Monday from home.

Subject `:Dana`. Attribute `report`. Modifier `filed`. Sub-modifier `early` with standard slot `(t:Monday)`. Second attribute `location` with modifier `home`.

Phrasing is not yet a test. It becomes a test when the expressions are written as an equation.

Section 5. Semantic equation

A semantic equation applies the picture of `2 + 2 = 4` to words. One side is offered as defining, explaining, or satisfying the other.

```
:Plan, hire (two), start (Monday) = :Desk, covered (week)
```

Reverse: The plan to hire two people starting Monday is offered as covering the desk for the week.

Left is the offered account. Right is what that account must meet. Algebra writes an equivalence and operates on both sides. FaCD does the same.

A title `:Cafe (?)` is not an equation. `=` or `!=` is.

Open-ended form: `:Steam = ?` means the Right is not yet written. Factoring supplies it.

Section 6. Setup

A setup is how Left and Right are paired for a job. Any Left type may meet any Right type when the pairing is the actual job.

World and evidence may serve the same role. Plan and options may serve the same role. Other pairings exist and are taught with the setups.

Do not treat a list of family names as a closed law. Choose the pairing the raw set is doing. Mix pairings when the session actually mixes jobs — still one Right per equation unless a split is underway.

Section 7. Stacking

Stacking lists options or potentials as perspectives — stacked expressions — on one Left against one Right.

Loose list:

```
:Alice, prefers (morning), :Bob, prefers (afternoon), :Cara, prefers (evening) = :Shifts, covered
```

Grouped subjects, shared attribute. `prefers` is shared, so it needs no `H`:

```
:(Alice + Bob + Cara), prefers
:(Alice, Bob, Cara), prefers
```

Non-shared slots must stay paired. Correlators follow Module 1: `H:` starts the expression; `1:` before a name keeps the number off the Subject.

```
H:(1:Alice, 2:Bob, 3:Cara), prefers (1:morning, 2:afternoon, 3:evening) = :Shifts, covered
```

Reverse: Alice prefers morning, Bob afternoon, Cara evening, offered as covering the shifts.

A single option may be written alone. Stacking is the strong recommendation when a new option may need factors from misses as well as hits.

Section 8. One Right

The Left may stack many options. The Right is one demand on this equation.

Two demands are two equations. Split and link is taught with methods.

Section 9. Nesting

Nesting is belongs-to depth. Keep related context under the word it belongs to. Do not flatten a nested clause into a second Right.

Normal form — one Subject, nested modifiers:

```
:Car, speed (fast (super))
```

Reverse: The car’s speed is fast, specifically super-fast.

Default to dense when attributes are shared, even if some slots are not shared.

Dense:

```
H:(1:Sally, 2:Mark) -> store, buy (1:shoes, 2:hat)
```

Expanded (same facts):

```
H:(1:Sally, 2:Mark) -> store
H:(1:Sally, buy (shoes) + 2:Mark, buy (hat))
```

Reverse: Sally and Mark go to the store; Sally buys shoes and Mark buys a hat.

Dense is the default. Expanded is fine when clarity for quick review matters more than density, or for a novice reader.

There is no cap on how many modifiers or nested sub-modifiers a factor may carry. Depth follows need and Readable Flow.

Section 10. Sets — grouping and internal linking

`( )` `[ ]` `{ }` are the basic grouping form. Depth hierarchy is Module 1. A group may already sit in the raw set, or the writer may make one because context needs it (these three people are one team).

A Special Set is internal linking: group data, name it, reuse the name.

First write holds full content. That write is the reference point. Later write is the name only.

```
::CoreTeam:(Alice + Bob + Cara)
::CoreTeam
```

Reverse: The Core Team is Alice, Bob, and Cara. / The Core Team, as already named.

`::Name` is internal. It is not an external file.

Style follows need. Steam as **state** (no becoming):

```
::SteamDef:(Water, vapor, hot (>= ||100 C||))
```

Reverse: SteamDef is hot water-vapor at or above one hundred degrees C.

Steam as **interaction** — examples of legal styles, same job:

```
::SteamDef:(water ->> gas >> heat)
::SteamDef:(:Water + :Heat ->> :Gas)
::SteamDef:(:Water ->> :Gas >> :Heat)
```

Reverse: Water becomes gas and that requires heat. / Water plus heat becomes gas. / Water becomes gas, requiring heat.

Symbols may sit inside a set or expression. They are not only glue between whole expressions.

Do not hang `=` on the Special Set line. Name the set, or write an equation, or write both as two lines.

Section 11. Versioning and cache

The live in-line equation is what reverse translation must recover. Other tries sit nested in comments as a cache list.

```
:Steam = (:Water + :Heat) ->> :Gas
// ::v1 :Steam = hot vapor //
// ::v2 :Steam = mist //
```

Why: brainstorm and test without losing a try. When: the line changed and an old write may be needed. `::vN` lives inside a comment only.

Section 12. External references and summaries

External linking points to a file or source outside this page. The name uses full quotation. The summary nests immediately under it.

```
"wind_box_tuesday.md"
'(context) Tuesday notes on the field box'
```

Reverse: External file wind_box_tuesday.md; summary: Tuesday notes on the field box.

Internal linking uses `::Name`. External linking uses `"..."` plus nested `'...'`.

Section 13. Factor and factoring

A factor is a piece of context that belongs to a larger unit. Perspective, expression, Subject, attribute, modifier, and sub-modifier are all factors of context. Phrasing writes them at level 0.

Factoring is opening a level-0 factor. Opening is the same act. This guide uses factoring as the name.

Take that element and make it the new Subject. Its attributes are the descriptors of its definition. Each factor may have modifiers, several modifiers, sub-modifiers nested, or sub-modifiers standing alone.

Template:

```
:Term, factor (modifier (sub-modifier)), factor
```

`:Term` is the new Subject. What follows are the factors of that term.

Level 0:

```
:Latch, engaged
```

Reverse: Engaged latch.

Factor the word engaged (not the latch):

```
:Engaged, bolt (seated (full)), handle (turned)
```

Reverse: Engaged is a fully seated bolt and a turned handle.

Definitional reduction: more tokens, same meaning. True inflation is context the raw set did not give. It lives in a comment and is factored only when checkable.

Both sides of an equation are opened when Factoring runs. A legal level-0 bridge may tag without that opening. One-sided work is still an incomplete test.

Section 14. Bridging

Bridging names a link or an emergent link or quality from two or more factors.

Factoring is the downward tree: one term becomes several descriptors. Bridging is the upward tree: two or more factors become attributes of a new Subject or `::Name`. That name is a link, a category, or an emergent quality. Bridges can be bridged. The attributes of a bridge may later be opened; the bridge name itself is not smashed back into pieces as if it had never been joined.

A bridge may be written from factors already opened, or from unopened Phase I factors when the gate in Module 3 Section 2 holds (level-0 bridging). An emergent quality the raw set did not give is not a level-0 bridge.

Keep the original phrase on the page. Then bridge those factors so the new line is equivalent to that original. Opening words first is the default. Joining unopened Phase I factors is legal only when the raw set already is the link.

Original phrase:

```
:Door = :Secure
```

Reverse: The door is secure.

Factor each side:

```
:Door, latch (present)
:Secure, bolt (seated (full))
```

Bridge:

```
:Latch + :Bolt, seated -> :Engaged = :Secure
```

Read: latch plus a seated bolt yield engaged, which meets secure. That is what the original `:Door = :Secure` was claiming. Without the original line, the bridge has nothing to equal.

A bridge can become the definition of a new term. Bridges can be bridged. Stop going up or down when Phase III can be written honestly. Depth is not a goal.

Factors are nodes. Bridges are named edges that can themselves become nodes. No graph glyph. The page is still left-to-right lines.

Section 15. Working

Working is an instrument: math, table, matrix, tensor, flowchart, code block, described media. It is not factoring and not yet the balanced line. Use it when the sides cannot be seen to meet without it. Skip it when they can.

Results live in comments or as substituted numbers. The grid is not the tag.

Section 16. Balancing

Balancing is the clean equation after factoring and links. The sides are offered as equivalent, or shown not to be.

```
:Door, latch + :Bolt, seated = :Secure
```

Reverse: Door as latch plus seated bolt equals secure.

That line is the original `:Door = :Secure` after both sides were opened and the latch-plus-bolt link was named.

Section 17. Tag

A tag is the phase header: the phase name plus the success or truth label.

```
Balancing — Solved
Balancing — True
Balancing — False
Balancing — Unknown
Balancing — Unsolved
```

The tag is not a mood. It is whether the sides say the same thing at this depth for these perspectives.

Section 18. Clarity

Clarity is a stage of the flow. It states the solution first, then what it is, then why.

If Clarity cannot name the result in one sentence without hiding a second job, the write still has two jobs.

Section 19. Synthesis

Synthesis builds a new Left (option or strategy) from supporting factors and bridges — from successful options and from failed ones — so that Left better satisfies the Right (evidence, constraint, or goal). The Right stays the same. The old tagged line is cached. The flow runs again.

Steps

1. Phrase the equation from given data only.  
2. Open both sides, or join unopened Phase I factors under the Module 3 gate. Reasons not in the raw set live in comments first, then factor only if checkable.  
3. Tag the first balance.  
4. If it misses and a better Left is the point, collect supporting factors and bridges from hits and misses.  
5. Write the new Left. Keep the same Right. Cache the old line as `::vN`.  
6. Run the flow again.

Worked passes live with the later synthesis teaching.

Section 20. Currying

Currying (chaining) hands a finished result to the next equation as input. A connective by relationship or interaction must link them. The second line is not a silent restatement of the first.

```
::SteamDef:(:Water + :Heat ->> :Gas)
:Kettle + ::SteamDef -> :Kettle, steamed
```

Reverse: SteamDef is water plus heat becoming gas. The kettle plus that steam becomes a steamed kettle.

`::SteamDef` is carried in as a factor. `+` and `->` say how it meets the kettle. `:Kettle, steamed = ::SteamDef` would claim the kettle is the definition. That is the wrong link.

Ordered subgoals use `H`. Unordered use `+`.

Section 21. Lambda

Lambda marks a missing transform between two known ends. The symbol sits between those ends. Deeper solve is taught with methods.

Template

```
:Heat ; :Steam = ?
```

Reverse: Heat transforms into steam by an unnamed process.

A short derivation using the steam already on this page:

```
:Heat ; :Steam = ?
::SteamDef:(:Water + :Heat ->> :Gas)
:Heat + :Water ->> :Gas = :Steam
:Heat ; :Steam = :PhaseChange
```

Reverse: The hole between heat and steam is the phase change already named in SteamDef.

If an end is missing, the write is research or `-> ?`, not lambda.

Section 22. Mixing

Mixing is using more than one setup, technique, or method in one session. Each equation still has one Right and one tag.

Series: chain one pairing into another. Research `:Steam = ?`, then use that result as a side of `:Heat ; :Steam`, then use `::SteamDef` in a plan.

Parallel: run two equations at once and link them with a Special Set so both results feed a larger job. Split a large goal into smaller staged equations the same way.

Synergy: curry a result into a different move, or run two instruments on one equation.

Illegal: three Rights and one tag.

Section 23. Short map

| Idea | Template |
|---|---|
| Expression | `:Subject, attribute (modifier (sub-modifier))` |
| Attribute vs equation | `:Door, locked` = Locked door; `:Door = :Locked` = The door is locked |
| Level 0 | phrased raw; all parts are factors of context |
| Phrasing | raw → expressions; show every slot the raw set gives |
| Semantic equation | `Left = Right` |
| Setup | any Left type with any Right type the job needs |
| Stacking | options or potentials as perspectives; `H` only to pair non-shared slots |
| One Right | one demand per equation |
| Nesting | normal `:Car, speed (fast (super))`; dense `H` when slots share a trip |
| Group | raw or made; `( )` `[ ]` `{ }` |
| Special Set | `::Name:(full)` then `::Name` |
| Version cache | live line + `// ::vN ... //` |
| External link | `"file"` + nested `'summary'` |
| Factoring | down-tree: one term becomes several descriptors |
| Bridging | up-tree: two or more factors become one name; may start from unopened Phase I factors when the gate holds |
| Lemma | a small claim-vs-world pass whose tagged line is curried into a larger proof; not a new pairing |
| Working | instrument; third job in the flow; not the tag |
| Balancing | clean `=` or `!=` |
| Tag | phase name + Solved / True / False / Unknown / Unsolved |
| Clarity | solution first, then what, then why |
| Synthesis | new Left from factors and bridges, same Right |
| Currying | result + connective → next line |
| Lambda | `:In ; :Out = ?` |
| Mixing | series, parallel, or synergy; one tag per equation |

---

FaCD 01.02 — Module 3: Flow of operations

Module 1 is the language. Module 2 is the templates. This module is the pass: what to write, in what order, when to skip, and when to stop.

Section 1. The flow

```
Phase I: Phrasing                 // pairing + level-0 equation
 -> Phase II: Factoring and/or Bridging
      // factor only, bridge only (including from level-0 factors), or both
 -> Phase II?: Working            // gated
 -> Phase III: Balancing — <tag>
 -> Synthesis?                    // gated; closed after bridge-only from Phase I
      -> new Left, same Right, cache old line, return to I
 -> Phase IV: Clarity             // only when this pass is complete
```

Header convention. Work lives under the header. A note may sit before or after the work block.

```
Phase I: Phrasing
Phase II: Factoring
Phase II?: Bridging
Phase II?: Working
Phase III: Balancing — True | False | Unknown | Solved | Unsolved
Phase IV: Clarity
```

A pass is one trip from raw phrasing to a tagged line, then Clarity if that pass is complete. Synthesis starts another pass. Curry hands a finished result to the next equation.

Use a gated phase only when the next clean line cannot be written without it. Phase II may run as factor only, bridge only, or both. Working stays gated.

Jobs versus headers. The jobs run in this order: phrase, factor and/or bridge, work with an instrument if needed, tag, then say the result. Working is the third job. It keeps the header `Phase II?: Working` because it is optional instrument work, not a second semantic opening. The tagged line stays `Phase III: Balancing` and Clarity stays `Phase IV`, so every pass already in this guide keeps its headers. Promoting Working to Phase III would shift the public tag to Phase IV and break those pages. Do not do that in this version.

Section 2. Operational rules

O1. Phrasing is a semantic equation. One Right. A title is not the equation. Known numbers and formulas already in the raw set sit on Phase I as attributes, modifiers, or sub-modifiers.

O2. Both sides are tested when Factoring is used. Factoring is opening by reduction. The factored word becomes the new Subject. Phase I is level 0. Deeper levels are sections under Phase II. Phase II may factor only, bridge only, or both. After a level-0 bridge, opening may still run on the bridge attributes or on other Phase I words.

O3. Bridging joins two or more factors as attributes of a new Subject or `::Name`. Default: open the words first, then join. Level-0 bridging joins unopened Phase I factors and may carry a tag when the gate below holds. Skip bridging when the sides already meet with no link to name.

O4. Working is gated. Use it to solve math already on Phase I, or math revealed later by factoring, comments, or reasons. Also tables, matrices, arrays, logic tables, tensors, graphs, flowcharts, described media. Phase III shows the result unless `||...||` preserves the expression; a preserved expression may still carry `result (...)`. Skip when I–II already suffice. A table is never required.

O5. Phase III is only the clean balanced equation plus the phase header tag.

O6. Synthesis writes a new Left from supporting factors and bridges — hits and misses — and keeps the same Right. Both sides are opened again. Use it when Phase III cannot finish, or when Phase III already holds and a stronger Left is the goal. Stop when the new Left does not improve the tagged line. Cache the old III as `::vN`. Synthesis is closed after a pass that only bridged unopened Phase I factors. Linking what stacked options already share is a commonality name, not Synthesis.

O7. Clarity runs only when this pass is complete. First sentence is the solution. Then what it is. Then why.

O8. Comments add what the raw set did not give. Prefer factoring and bridging with no comment. A comment may be factored and those factors may enter Balancing, but only if the comment is checkable general knowledge or personal data that belongs on this pass. Do not invent. Do not treat a comment as a second Right.

O9. `(p:%)` when needed and verifiable. `(~p:%)` when guessing or stating confidence. A run inherits its weakest input. Guessed magnitudes and payoffs use the `~` prefix. A result built on a guess is a guess and says so.

O10. Curry with `::Name` or `"file"` plus nested `'summary'` when chaining iterations or stages. A connective by relationship or interaction must link the carried result to the next line.

Level-0 bridging (Phase II, optional). Join two or more factors that already sit on the Phase I line. Open no word. Add no context. Factoring remains the default.

Gate. A level-0 bridge may carry a tag only when all of these hold:

- Every factor on the bridge is already on the Phase I line or in a raw-set definition written on this page.
- Opening any of those words would not change the tag.
- The bridge does not name an emergent quality the raw set did not give.
- The join touches both sides, or a raw definition that already binds the two sides.
- Phase III is not a word-for-word copy of Phase I.
- Working is still used if a number, table, or sim would change the tag.

If the gate fails, open the words, then bridge under `Phase II?: Bridging`.

The Module 6 and Module 9 headers that already say `Phase II?: Bridging` are ordinary post-opening joins. They are not level-0 examples. Maya A/B/C in this section is the only worked L0 set.

Read case. If the level-0 line already reads as meeting, there is nothing to join. Note that it was read and go to Phase III.

After a level-0 bridge only, Synthesis is closed. After any opening of a word or of a bridge's attributes, Synthesis may use those openings and those bridges.

Three paths, one desk.

A. Read. Sides already say the same thing.

Raw: Maya works 17:00 through 24:00. Desk needs one person 17:00 through 24:00.

```
:Maya, available (t:1700, ..., 2400) = :Desk, covered (t:1700, ..., 2400)
```

B. Level-0 bridge. The sides use different words. The raw set already defined the link.

Raw: The night desk counts as covered when a key holder is on site. Maya holds the key. Maya is on site 17:00 through 24:00. The desk needs cover 17:00 through 24:00.

```
Phase I: Phrasing
// need: does Maya cover the desk; pairing: plan vs goal //
:Maya, keyholder, on site (t:1700, ..., 2400) = :Desk, covered (t:1700, ..., 2400)
::CoveredDef:(:Covered >> :Keyholder, on site)

Phase II?: Bridging
// gate: CoveredDef is the raw definition; no word opened //
::CoveredDef + :Maya, keyholder + :Maya, on site (t:1700, ..., 2400) -> :Desk, covered

Phase III: Balancing — Solved
:Maya, keyholder, on site (t:1700, ..., 2400) + ::CoveredDef = :Desk, covered (t:1700, ..., 2400)

Phase IV: Clarity
Maya covers the night desk from 17:00 through 24:00.
What it is: Phase II bridged unopened Phase I factors. Factoring was not needed.
Why: the raw set defined covered as a key holder on site, and Maya is both across the same span. Opening keyholder into keys and doors would not change the tag.
```

Reverse of Phase I: Maya, as a key holder on site 17:00 through 24:00, is offered as covering the desk over that span. Covered is defined as requiring a key holder on site.
Reverse of the bridge: The given definition of covered, plus Maya as a key holder on site across the span, yields a covered desk.

B, opened. Same raw set. The owner wants the insides of the link.

```
Phase II: Factoring
:Keyholder, on site >> key (held) + presence (t:1700, ..., 2400)
:Desk, covered >> :Keyholder, on site

Phase II?: Bridging
::CoveredDef + :Maya, keyholder + :Maya, on site (t:1700, ..., 2400) -> :Desk, covered
```

Phase III is unchanged. Clarity now says both paths ran. Synthesis may proceed.

C. Must open. Level 0 cannot decide.

Raw: Maya works after 17:00. Desk needs 17:00 through 08:00.

```
:Maya, available (after (t:1700)) != :Desk, covered (t:1700, ..., 0800)
```

Drop the definition sentence from B and B becomes C: covered is no longer on the page, so it must be opened (`:Covered = ?`) before any bridge can be written.

Illegal at level 0. Emergence the raw set did not give.

```
:Neurons + :Electricity + :Sense != :Consciousness
```

That join names a quality the raw set did not define. Write it as a marked comment, or open the words and still expect Unknown. It is not a level-0 tag.

Section 3. Phase I: Phrasing

Write one equation from the raw set after the pairing is chosen. Words on this line are level-0 factors of context. Add nothing silent. Do not join a new middle word here; that write belongs to Phase II.

```
Left  =  Right
```

`=` means these two descriptions are offered as equivalent. Phase III accepts or rejects that offer after Phase II has done the work the tag needs.

Left — what is tested, offered, or already had.

- Current state  
- Inputs  
- Stacked options or potentials as perspectives  
- Candidate plan or strategy  
- Claim as stated  
- Known ends when `;` marks a missing middle  

Right — what the Left must meet.

- Goal  
- Evidence  
- Required condition  
- Constraint set  
- Required output  
- World-condition a claim is about  

Do not put the goal on both sides. Do not turn a title into the equation.

Known amounts already in the raw set belong on Phase I. Results that do not exist until Working do not. If a later factor, comment, or reason reveals a number, add it after Phase I and solve it in Working.

Optional title, not the equation:

```
:NightDesk (?)
```

Short write

Raw: Maya can work after five. The night desk needs one person from five to midnight.

```
Phase I: Phrasing
:Maya, available (after (t:1700)) = :Desk, covered (t:1700, ..., 2400), staff (1)
```

Reverse: Maya’s availability after 17:00 is offered as covering the desk from 17:00 through 24:00 with one person.

Section 4. Phase II: Factoring

Factoring is opening a level-0 factor. The factored element becomes the new Subject. Its attributes are the definition. More tokens, same meaning — definitional reduction, not new context.

True inflation is context the raw set did not give. It lives in a comment. Factor a comment only under O8.

Both sides get opened when Factoring runs. One-sided factoring is an incomplete test. A legal level-0 bridge is the exception that may tag without opening, and it must still touch both sides.

Level 0 stays under Phase I. Level 1, 2, … are sections under Phase II.

```
Phase II: Factoring
:Maya, available (after (t:1700)), hours (7)
:Desk, covered >> staff (1) + span (t:1700, ..., 2400)
```

Reverse: Maya after 17:00 is seven hours. Desk covered requires one person across that span.

Stop factoring when the next clean line can be written. Deep factoring of every word is not required. Phase II may skip Factoring when a legal level-0 bridge already carries the tag (Section 2).

Section 5. Phase II?: Bridging

Use when two or more factors must be linked, or an emergent link or quality must be named. Keep the original equation on the page so the bridge has something to equal. The contributing factors are the attributes of the new name. A level-0 bridge uses unopened Phase I factors under the Section 2 gate. An emergent quality the raw set did not give is not that gate.

```
Phase II?: Bridging
:Maya, hours (7) + :Desk, span (7) -> :Cover, full
```

Reverse: Maya’s seven hours plus the desk’s seven-hour span yield full cover.

Skip when the sides already meet with no link to name.

Section 6. Phase II?: Working

Use when the sides cannot be seen to meet without an instrument. This is the third job. The header stays `II?` so Balancing remains Phase III.

```
Phase II?: Working
// grid: hours vs need; not required when the span already matches //
M: 2400 - 1700 = 7
```

Phase III will show `7` unless the formula is wrapped in `||...||`.

Skip when I–II already suffice.

Section 7. Phase III: Balancing

Only the clean equation plus the tag header.

```
Phase III: Balancing — Solved
:Maya, available (t:1700, ..., 2400) = :Desk, covered (t:1700, ..., 2400), staff (1)
```

Reverse: Maya from 17:00 through 24:00 equals the desk covered by one person across that span.

Tags: True, False, Unknown, Solved, Unsolved.

A tag drawn from a noisy run needs separation: the leader must clear the spread across seeds or repeated runs. If it does not, tag Unknown and add runs or Synthesize.

Section 8. Synthesis (gated)

If Phase III misses, or if it holds and a stronger Left is the goal, build a new Left from supporting factors and bridges of hits and misses. Same Right. Cache the old line. Return to Phase I. Do not Synthesize after a pass that only bridged unopened Phase I factors.

```
Phase III: Balancing — Unsolved
:Maya, available (after (t:1700)) != :Desk, covered (t:1700, ..., 2400) + :Desk, covered (t:0000, ..., 0800)
// ::v1 night-only Maya //

Phase I: Phrasing
:Maya, night + :Dan, graveyard = :Desk, covered (t:1700, ..., 0800)
```

Stop when the new Left does not improve the tagged line.

Section 9. Phase IV: Clarity

Only when this pass is complete. Solution first. Then what. Then why.

```
Phase IV: Clarity
Maya from 17:00 through 24:00 covers the night desk as one person.
What it is: the Phase III line tagged Solved.
Why: her available span equals the required span; staff need is one.
```

If Clarity cannot say that in one sentence without hiding a second job, split.

Section 10. One pass written through

Raw: The crate must stay under forty dollars. Rope is four dollars a foot. The crate needs six feet.

```
Phase I: Phrasing
:Crate, rope (6 ft), price (||$4|| / ft) = :Cost, <= ||$40||

Phase II: Factoring
:Rope, length (6), rate (4)
:Cost, cap (40)

Phase II?: Working
M: 6 * 4 = 24
// result substituted next; formula not locked in ||...|| //

Phase III: Balancing — True
:Crate, rope, cost (24) = :Cost, <= ||$40||

Phase IV: Clarity
The crate’s rope costs 24, which is under the forty-dollar cap.
What it is: a True tagged line of cost against cap.
Why: Working multiplied given length by given rate; 24 <= 40.
```

No Synthesis. No table. Bridging not needed. That is a minimal complete pass.

Section 11. What to skip

- Bridging, when the sides already meet with no link to name.  
- Factoring, after a legal level-0 bridge that already lets Phase III be written honestly. Say why in Clarity.  
- Working, when no instrument would change the tagged line.  
- Synthesis, when the current Left is enough, and after any pass that only bridged unopened Phase I factors.  
- Clarity, when the pass is not complete (unfinished III going to Synthesis).  
- Extra factoring depth, when level 1 already writes Phase III.

Section 12. Curry after a finished pass

A finished tagged line may enter the next equation as input. Link it.

```
::CrateRope:(cost (24) <= ||$40||)
:Ship + ::CrateRope -> :Carton, ready
```

Reverse: CrateRope is the tagged cost line. Ship plus that tagged line becomes a ready carton.

Section 13. Short map

| Phase | Job |
|---|---|
| I Phrasing | pairing + level-0 equation; one Right |
| II Factoring | each factored element is a new Subject |
| II? Bridging | join two or more factors, including unopened Phase I factors when the gate holds |
| II? Working | instrument; substitute the result |
| III Balancing | clean `=` or `!=` plus tag header |
| Synthesis? | new Left, same Right, cache, return to I |
| IV Clarity | solution, what, why |

---

FaCD 01.02 — Module 4: Rosetta

A raw block becomes notation. The notation becomes speech again. If that loop is not reliable, the flow will argue about words instead of sides.

This module drills that loop. It does not run Factoring through Clarity. A setup line may appear so the raw block has a Left and a Right.

When you later run a problem, you read and solve in expression notation. You reverse-translate the solution. In this module you reverse the whole phrase so the loop can be checked.

Section 1. Default compression

Default sits in the middle: filler dropped, sacred content kept, stack and nest without squeezing unrelated facts onto one stem.

- Looser: nearer to prose, same symbols, when fidelity is easier to see that way.
- Denser: same facts, shared relationships written once, when compression is the point.
- Style is preference. If the rules are kept, every style reverse-translates to the same original data points. Filler words return from context when reading. Sacred content never depends on that guess.
- `||...||` never changes.

Sacred content: subjects, attributes, interactions, decisions, reasoning, relationships, conditionals, dependencies, outcomes.

Fidelity first. Length second. Styles of phrasing raw data into expression notation are flexible, though all rules must be followed with all data represented for the sake of intuitive coherence and fidelity. A reverse that drops a decision or invents a reason has failed.

Filler is connective tissue a fluent reverse can supply. It is not license to drop a ranking, a cap, a reason, a conditional, a dependency, or a file.

Section 2. How to phrase a raw block

1. Mark subjects, decisions, reasons, conditionals, dependencies, times, amounts, files. Those become level 0.
2. Drop only filler.
3. Stack while Readable Flow holds.
4. Use `H` when order was actually ranked, or when non-shared slots must stay paired.
5. Lock exact caps and quotes in `||...||`.
6. Point outside with `"file"` and nest `'summary'` immediately under it.
7. If the raw set is a problem, write one equation: Left = Right. A title is not the equation.
8. Reverse out loud. Missing raw decision → put it back. Invented cause → drop or `// comment //`.

Section 3. Statement

Raw
The café opens at 7 and Alice cannot work evenings.

Standard (default)

```
:Cafe, opens (t:0700), :Alice, !work (evening)
```

Reverse
The café opens at 7. Alice does not work evening.

Looser

```
:Cafe, opens (time (7am)), :Alice, cannot (work (evening shift))
```

Denser

```
:Cafe, (t:0700) + :Alice, !work (evening)
```

All three reverse to the same two facts. A reverse that adds “Alice prefers morning” failed: that factor was not in the raw set. `!evening` alone would drop the verb the raw set gave: work.

Section 4. Plan as equation

Raw
We have a prototype. We need a shipped product.

```
:Project, prototype = :Project, shipped
```

Reverse
The project is at prototype. That state is offered as equal to shipped.

Left is current state. Right is the goal. Do not factor `shipped` into stages on this line unless the raw text already ranked them.

Section 5. Full paragraph — two styles, one raw

Raw
The shop team spent Tuesday arguing how to detect wind on a field box that has to stay under forty dollars. Alice wanted a printed vane on a hall sensor because they already have filament and a spare magnet. Bob wanted an ultrasonic pair because rain wrecks moving parts. They ranked the printed vane first and ultrasonic second. If the vane warps in heat, they switch to ultrasonic and reopen the enclosure size. No field test until a bench calibration exists. Calibration needs the wind tunnel slot booked after the enclosure is printed or bought. Notes live in "wind_box_tuesday.md".

Phrasing A

```
:Shop team, (t:Tuesday), wind detect, box, cost < ||$40||
H:(1: printed vane + hall sensor, 2: ultrasonic pair)
:Alice, reason (filament + spare magnet already on hand)
:Bob, reason (rain wrecks moving parts)
:Vane, warps (heat) -> ultrasonic + reopen enclosure size
:Field test >> bench calibration >> wind tunnel slot >> enclosure (printed | bought)
"wind_box_tuesday.md"
'(context) Tuesday notes on the field box'
```

Reverse A
The shop team on Tuesday worked wind detection for a field box that must stay under forty dollars. They ranked a printed vane with hall sensor first and an ultrasonic pair second. Alice’s reason is filament and a spare magnet already on hand. Bob’s reason is that rain wrecks moving parts. If the vane warps in heat they switch to ultrasonic and reopen enclosure size. Field test requires bench calibration, which requires a wind tunnel slot, which requires the enclosure printed or bought. External file wind_box_tuesday.md; summary: Tuesday notes on the field box.

Phrasing B (same raw)

```
:Shop team, (t:Tuesday), wind detect, box (cost < ||$40||)
H:(1: printed vane + hall (Alice: filament + magnet on hand), 2: ultrasonic pair (Bob: rain wrecks moving parts))
:Vane, warps (heat) -> ultrasonic + reopen enclosure
:Field test >> (calibration + tunnel slot) >> enclosure (printed | bought)
"wind_box_tuesday.md"
'(context) Tuesday notes on the field box'
```

Reverse B
The shop team on Tuesday worked wind detection for a box under forty dollars. First option: printed vane and hall sensor, Alice citing filament and magnet on hand. Second: ultrasonic pair, Bob citing rain on moving parts. Vane warp in heat switches them to ultrasonic and reopens the enclosure. Field test depends on calibration and a tunnel slot, which depend on the enclosure being printed or bought. External file wind_box_tuesday.md; summary: Tuesday notes on the field box.

Both must recover: team, day, wind detect, field box, locked cost cap, ranking, both reasons, warp-in-heat conditional, enclosure resize, dependency chain, file. Phrasing is flexible. That list is not.

Denser when a real shared relationship exists

```
:Shop team, (t:Tuesday), wind detect, box (cost < ||$40||) H:(1: vane + hall (Alice: stock on hand), 2: ultrasonic (Bob: rain))
:Vane, warps (heat) -> ultrasonic + reopen enclosure
:Field test >> calibration >> tunnel >> enclosure (printed | bought)
"wind_box_tuesday.md"
'(context) Tuesday notes on the field box'
```

Do not glue unrelated facts just to shorten.

Section 6. Brainstorm block → setup line

Raw
We kept circling whether the box is a product or a test rig. If it is a product, weatherproofing jumps the queue. If it is a rig, we can tape the seams and spend the money on the sensor. Nobody wrote a goal. Dana asked what “done” means. Three different dones were said: a number from the tunnel, a night on a roof, a sketch for a client.

What was said

```
:Box, role (product | test-rig)?
:Product -> weatherproof first
:Rig -> tape seams + spend on sensor
:Dana, asked (done)
:Done, said (tunnel number | roof night | client sketch)
```

Setup line

```
:Session, dones (3) = :Goal, done (one definition)
```

Reverse
The session did not agree product versus test rig. Product puts weatherproofing first; rig tapes seams and spends on the sensor. Dana asked what done means. Done was said three ways: a tunnel number, a roof night, or a client sketch. The setup puts those three dones on the Left and asks for one definition of done as the goal.

Messier dump (same rules)

Raw
idk if we even need the vane. dana said done three ways. tunnel? roof?? client sketch. bob hates rain. forty bucks hard. notes somewhere.

```
:Vane, needed (?)
:Dana, said (done (3))
:Done, said (tunnel | roof | client sketch)
:Bob, reason (rain)
:Box, cost < ||$40||
"notes"
'(context) location not given in speech'
```

Reverse must still recover the question on the vane, Dana’s three dones, Bob’s rain reason, the locked cap, and that notes exist. Slang is filler. Those points are not.

This is still language. Do not run Factoring here.

Section 7. Numbers in the raw set

Raw
A rectangular yard is 10 ft by 20 ft. It must be fully enclosed. One 4 ft opening for a gate. The gate adds thirty dollars. Chain-link is four dollars per foot. Wood is eight dollars per foot. Spend at most two hundred sixty dollars.

```
:Fence, material (chain | wood) = :Yard, enclosed + :Cost, <= ||$260||
:Yard, shape (rectangle), 10ft × 20ft, opening (4ft), gate ||$30||
:Chain, ||$4|| / ft
:Wood, ||$8|| / ft
```

Reverse
The fence material, chain or wood, must enclose the yard and stay at or under 260 dollars. The yard is a rectangle 10 by 20 feet with a 4 foot opening. The gate adds 30 dollars. Chain is 4 dollars a foot. Wood is 8 dollars a foot.

Computing totals is Working, not this module. The amounts sit on Phase I because they were already said.

Section 8. How to check a reverse

Read the raw block. Read the reverse. Ask:

- Is every subject still there?
- Is every decision, reason, conditional, dependency, time, amount, and file still there?
- Did a new cause appear?
- Did `||...||` get paraphrased into “cheap” or “soon”?
- Was an attribute written as if it were `is` / `=`?
- Was a verb from the raw set dropped (`work` in “cannot work evenings”)?

If a new cause appeared or an invariant was paraphrased, the phrasing failed. Rewrite the notation, not the raw set.

All original data points must be recoverable. Filler may be supplied from context when reading. When a problem is solved later, reverse-translate the solution, not every working line.

Section 9. Common misreads

- Title taken as the equation.
- Research or preference stuffed into the phrase.
- `(p:%)` stamped on ignorance.
- `;` used for a missing end instead of a missing transform.
- A reverse that adds context.
- Letter-substitution without a legend on the page.
- `"file"` written without a nested `'summary'` when the reader will not open the file.
- Negation written on the wrong word (`!evening` when the raw set negated work).

Letter-substitution is not taught. A private legend, if used, must sit as `// comment //`.

---

FaCD 01.02 — Module 5: Setup gallery

A setup is how Left and Right are paired for a job. Any Left type may meet any Right type when that pairing is the actual job. World and evidence may serve the same role. Plan and options may serve the same role. The names below are common pairings, not a closed law.

This module writes the equation. It does not run Factoring through Clarity.

Section 1. By need

The equation follows what the session is doing. Mix two needs when the raw set actually mixes them. Do not invent a second Right to hold a second need.

| Need | Common pairing | Extra phases |
|---|---|---|
| Uncover meaning from a limited set | `Left = ?`, then factors onto the Right | Factoring. Inverse if more detail is wanted. |
| Learn what a term is, no test | `:Term = ?`, then `:Term =` factors | Factoring. Cache `::Name` if a later pass will use it. |
| Discern truth | Claim vs world, or testimony vs evidence | Open both sides, or join under the level-0 gate. Bridge if a link must be named. |
| Solve a problem | Plan vs goal | Factor. Working if numbers require it. |
| Pick among options | Stacked options vs one goal | Factor the stack. Synthesis if a new option is the point. |
| Break a goal into steps | Staged goal | `H` or `+` on the Right. Curry each stage. |
| Synthesize a new option | Same pairing as the first pass | Synthesis. Needs opened sides. Closed after level-0-only. |
| Integrate a concept with math | Math already on Phase I | Working. Phase III shows the result unless `||formula||`. |
| Test options vs constraints | Stacked Left vs one constraint-Right | Factor. Working for totals. |
| Find a missing transform | Lambda (`Input ; Output`) | Factor both ends. Bridge the middle. |
| Carry a known now into a desired later | `:Was -> :Is ; :Should` | Factor Is and Should. Bridge the hole. |
| Find a missing end | `-> ?` or `? ->`, not `;` | Factor what you have. |

Wrong pairing (same raw, bad write)

| Raw need | Wrong write | Why wrong |
|---|---|---|
| Learn what steam is | `:Heat ; :Steam` | That is lambda. Use `:Steam = ?`. |
| Hole between two known ends | `:Steam = ?` | That is research. Use `;`. |
| Known now, desired later | `:Now ; :Should` | The known flow was dropped. Use `:Was -> :Is ; :Should`. |
| Two jobs (roster and print) | one equation, two Rights | Split. |
| Title of a puzzle | `:Cafe (?)` with no `=` | Title is not the equation. |
| Missing end | `:Heat ; ?` | `;` needs two known ends. Use `:Heat -> ?`. |

Name the need in a comment under Phase I when the pairing would otherwise be ambiguous.

```
// need: uncover context, not a truth test //
```

Section 2. What the two sides are doing

A semantic equation is a truth statement. `2 + 2` defines `4`. The Left defines, explains, or satisfies the Right.

| Left | Right | Common name |
|---|---|---|
| A claim about a thing | The condition that would make the claim hold | Claim vs world |
| Current state or candidate plan | The goal | Plan vs goal |
| Current state | A goal that splits into stages | Staged goal |
| Several options or potentials | The shared condition they must meet | Stacked options |
| Witness reports | A record or measurement | Testimony vs evidence |
| One ratio | The other ratio | Proportion |
| Two known ends (`Input ; Output`) | The named transform | Lambda |
| Known past-to-present, desired future still a hole | The named transform present-to-desired | Predictive |
| A named quantity | The formula that defines it | Math-in-line |
| A stack of strategies | The scoring goal of the meet | Tournament |
| The complementary form of a claim | The condition that form explains | Inverse |
| A statement with no test yet | `?` until factors move onto the Right | Open information |
| A term you want defined, no test | The factors of that term | Research |
| A trigger or branch | The next action | Code / flowchart |

One equation has one Right. Stack two or more options on the Left when they share that Right — encouraged, not required.

If the raw set names two goals, write two equations or stage them. Stacking several Rights in one equation is taught with methods.

Minimal path: if one pair already writes a readable `Left = Right`, stop.

Section 3. Stack the options

One option at a time is allowed (`:OptionA = :Goal`, then later `:OptionB = :Goal`).

When more than one claim, view, or candidate could explain the same Right, stack them on the Left and test that collection in one equation.

```
:OptionA, :OptionB, :OptionC = :Goal
```

Open both sides, or join unopened Phase I factors when the Module 3 gate holds. Balancing can flag a miss, mark a hit, and keep supporting factors and bridges from both for Synthesis. Failed options stay useful. Missing pieces from the opened Right stay useful. Synthesis stays closed after a level-0-only pass.

Split when the Rights are different jobs.

Section 4. Claim vs world

Left explains a world-condition on the Right. Later tag: True | False | Unknown.

Raw
Water boils at 100C at standard pressure.

```
:Water, boils = :Temperature, 100C + :Pressure, standard
```

Reverse
Water boils when the temperature is 100C and the pressure is standard.

Section 5. Plan vs goal

Left (state or plan) must satisfy the goal on the Right. Later tag: Solved | Unsolved | Unknown.

Raw
We have a prototype. We need a shipped product.

```
:Project, prototype = :Project, shipped
```

Reverse
The project is at prototype. That state is offered as equal to shipped.

Section 6. Staged goal

Same pairing as plan vs goal when the goal cannot finish in one Balancing. Factor the Right into subgoals. Ordered: `H`. Parallel: `+`. Each stage is a later pass. Curry the tagged line forward.

Raw
We have a prototype. Shipped means lock design, then test, then release.

```
:Project, prototype = :Project, shipped
:Shipped, H(1: design locked, 2: test, 3: release)
```

Reverse
The project is at prototype. Shipped means design locked, then test, then release.

Do not run all three stages here. The setup is the split.

Section 7. Stacked options

Raw
Alice wants morning. Bob wants afternoon. Charlie wants evening. One person per shift.

```
:Alice, prefers (morning), :Bob, prefers (afternoon), :Charlie, prefers (evening) = :Constraint, one person per shift + one shift per person
```

Dense Left when pairing is real:

```
H:(1:Alice, 2:Bob, 3:Charlie), prefers (1:morning, 2:afternoon, 3:evening) = :Constraint, one person per shift + one shift per person
```

Reverse
Alice prefers morning, Bob afternoon, Charlie evening. That stack is set equal to one person per shift and one shift per person.

A title `:Cafe (?)` is not this equation.

Section 8. Testimony vs evidence

Left (reports) is offered as the explanation of Right (the record). Do not treat a witness as a camera.

Raw
Two witnesses say the door was locked. The camera shows it open at 9.

```
:Witness1, door (locked), :Witness2, door (locked) = :Camera, door (open), (t:0900)
```

Reverse
Witness one and witness two say the door was locked. That is set equal to the camera showing the door open at 9.

The miss is a later Balancing. This module only writes the pairing.

Section 9. Proportion

One ratio set equal to another. Keep the same order of parts.

Raw
If 2 workers finish a wall in 6 hours, 4 workers should finish it in 3.

```
:Workers (2) / :Hours (6) = :Workers (4) / :Hours (3)
```

Reverse
Two workers in six hours is offered as equivalent to four workers in three hours.

Working may later test the numbers. The setup is the proportion.

Section 10. Lambda

`;` marks a missing transform only. Both ends are known. The hole is the middle.

Raw
Heat goes in. Steam comes out. What happened in between?

```
:Heat ; :Steam = ?
```

Reverse
Heat transforms into steam by an unnamed process.

Known transform, unknown output — not `;`:

```
:Heat -> ?
```

Known transform, unknown input — not `;`:

```
? -> :Steam
:Steam = ?
```

Factoring both ends is how the middle gets named. That solve is taught with methods. The setup here is the semicolon between two known ends.

Section 11. Predictive

Known flow into the present, desired future still a hole.

```
:Was -> :Is ; :Should = ?
:(A + B) -> :C ; :D = ?
```

Reverse
What was became what is; how what is becomes what should be is not yet named.

If a cap was in the raw set, it sits on the same Right. Do not add a second equation unless the cap is a second job.

Section 12. Research and open information

Research — define a term, no world-test:

```
:Steam = ?
:Steam = (:Water + :Heat) ->> :Gas, phase (change)
```

Open information — a statement or question with no test yet. Factors move onto the Right.

```
:Latch, engaged = ?
```

`:Steam = ?` and `:Heat ; :Steam` are different jobs. Do not swap them.

Section 13. Math-in-line

A raw amount or formula already said belongs on Phase I.

```
:Crate, rope (6 ft), price (||$4|| / ft) = :Cost, <= ||$40||
```

Working multiplies later. The setup already holds the given numbers.

Section 14. Tournament

A stack of strategies versus a scoring goal.

```
:AlwaysC, :AlwaysD, :TFT, :Random = :Score, maximized across opponents
```

Simulation lives in Working. The setup is the stack against one scoring Right.

If the other party decides, write the frame first (Module 9 Section 24). The pairing after it is still this one.

Section 15. Inverse

The complementary form of a claim, offered as equal to a condition that form explains.

```
:Sky = :Blue, (t:day)
:Sky != :Blue, (t:night)
```

Both may be true. Inverse is a new Phase I, not a left arrow.

Section 16. Code / flowchart

A trigger or branch as the next action.

```
:File, exists -> :Open >< :Create
```

Reverse
If the file exists, open it; else create it.

Section 17. Two jobs

Roster and print are two Rights. Write two equations. Cache and link if they share people or dates.

```
:Alice, :Bob, :Cara = :Tuesday, covered
:Print, Maya (Wednesday morning) = :Date, Friday
```

Do not smash them into one tagged line.

Section 18. Short map

| Pairing | Write |
|---|---|
| Claim vs world | claim = condition |
| Plan vs goal | state or plan = goal |
| Staged goal | plan = `H` or `+` of stages |
| Stacked options | options = one Right |
| Testimony vs evidence | reports = record |
| Proportion | ratio = ratio |
| Lambda | `:In ; :Out = ?` |
| Predictive | `:Was -> :Is ; :Should = ?` |
| Research | `:Term = ?` |
| Missing end | `-> ?` or `? ->` |
| Math-in-line | given amounts on Phase I |
| Tournament | strategies = scoring goal |
| Inverse | complement = its condition |
| Code | trigger `->` action `><` else |
| Game frame | `::Game:(...)` then a pairing from this table |
| State chain | `::States` then claim vs world or plan vs goal |

Roles mix. Claim, reports, plan, options, and rules are Left-roles. World, record, goal, constraint, and score are Right-roles. Most jobs are still `A = B` with those roles filled. Lambda, predictive, proportion, inverse, research, and staged `H` are other forms. Game frame and state chain are setups that mint the world first, then take a pairing from this table. Any listed Left-role may meet any listed Right-role. One Right per equation.

---

FaCD 01.02 — Module 6: Worked problems

Section 0. How to read these

One need, one Right, one pass. A Solved pass may still open another pass when a stronger Left is the point. Clarity always starts with the solution, then what it is, then why.

Advice

- Stack known, hypothetical, and random options on the Left when they share one Right.  
- A first legal tagged line can be Clarity plus `::vN`, then one option in the next Phase I.  
- Working may simulate games or hunts. Report wins out of games played, or moves out of hunts run. Phase III uses those counts, not the raw grid.  
- Name a reusable rule as `::Name` so a later pass can substitute it.  
- Spell strategy names in full on first use. `::AlwaysDefect` is Always Defect, not “D.”  
- Use `!=` for a miss. Do not write a slashed equals. Do not use a hyphen to mean remove.  
- Recommend reiteration in Clarity when a better set of factors was not used yet.  
- Tables are not required. Use one when listing, striking, or scoring is easier to see than a stack. Skip the table when Factoring and Bridging already name the tagged line.

Map by Need

| Problem | Need |
|---|---|
| 1 Staffing | Assign under constraints |
| 2 Robbery | Testimony vs evidence |
| 3 Conference | Plan vs date, demo, budget, people |
| 4 Treasure | Hunt rule vs find plus few moves |
| 5 PD | P1 rule vs max wins in a pool |

Problem 1. Staffing

Raw
Shifts: morning, afternoon, evening. One person per shift. Each person at most one shift. Alice cannot work evening. Bob cannot work morning. Cara works evening only. Dan cannot work the same day as Bob. Cover every shift. One person off.

Phase I: Phrasing

```
:Alice, !work (evening), :Bob, !work (morning), :Cara, work (evening only), :Dan, !same day (::Bob) = :Shifts, H(morning, afternoon, evening), one each + one off
```

Phase II: Factoring — Level 1

```
:Alice, can (morning | afternoon)
:Bob, can (afternoon | evening)
:Cara, can (evening)
:Dan, can (any), off if :Bob on
```

Phase II?: Bridging

```
:Cara, work (evening only) -> :Evening (Cara) | uncovered
:Dan on <-> :Bob off
```

Phase II?: Working

```
// Working: logic table //
```

| Off | Morning | Afternoon | Evening | Live? |
|---|---|---|---|---|
| Alice | Dan | Bob | Cara | yes |
| Dan | Alice | Bob | Cara | yes |
| Bob | Alice or Dan | Alice or Dan | Cara | yes if the two seats differ |
| Cara | see note | see note | Bob or Dan | Alice cannot take evening |

Phase III: Balancing — Solved

```
:Off (Alice) + :Morning (Dan) + :Afternoon (Bob) + :Evening (Cara)
or
:Off (Dan) + :Morning (Alice) + :Afternoon (Bob) + :Evening (Cara)
= :Shifts, covered + constraints
```

Phase IV: Clarity

Solution: two legal rosters, either Alice off with Dan morning, Bob afternoon, Cara evening, or Dan off with Alice morning, Bob afternoon, Cara evening.  
What it is: Cara locks evening. Bob cannot take morning. Dan and Bob cannot share the day.  
Why: the table only kept rows that meet every named constraint.  
Reiteration: only if a preference such as Alice morning is added to the Right.

Problem 2. Robbery

Raw
Tuesday the till is short ||$400||. Drawer sensor opens at 21:07. Sam the clerk says Cole never came in and Sam locked up alone. Cole says he was home from 20:00 and his sister will say so. The sister says Cole was home from 20:00. Rita the neighbor says she saw Cole use the staff door at 21:00. Staff-door fob log: Cole’s old fob at 21:00:14. Front camera: Cole’s face at that door at 21:00. Cole’s phone pings the shop 21:00 through 21:12. Sister’s phone pings home. Till print matches Cole.

Phase I: Phrasing

```
:Sam, Cole never came + locked alone, :Cole, home (from t:2000), :Sister, Cole home (from t:2000), :Rita, Cole at staff door (t:2100) = :Till, short ||$400|| + :Drawer, open (t:2107) + :Fob, Cole (t:2100:14) + :Camera, Cole face (t:2100) + :Phone, Cole at shop (t:2100, ..., 2112) + :Phone, Sister at home + :Print, Cole
```

Phase II: Factoring — Level 1

```
:Sam, story (!Cole)
:Cole, story (home)
:Sister, story (Cole home)
:Rita, story (Cole at door t:2100)
:Fob, Cole
:Camera, Cole
:Phone, Cole at shop
:Print, Cole
```

Phase II?: Bridging

```
:Fob (21:00:14) + :Camera (Cole, 21:00) + :Rita (21:00) -> :Cole, at door
:Phone, Cole at shop + :Drawer (21:07) + :Print, Cole -> :Cole, opened till
:Sam, !Cole  !=  :Fob + :Camera
:Sister, Cole home  !=  :Phone, Cole at shop
```

Phase II?: Working  
Skipped. The bridges already name the tagged line. A strike table would only repeat those four lines.

Phase III: Balancing — False on two stories; True on Cole at the till

```
:Sam, Cole never came  !=  :Fob + :Camera + :Phone, Cole at shop
:Cole, home + :Sister, Cole home  !=  :Phone, Cole at shop
:Rita, Cole at staff door (t:2100) + :Fob + :Camera + :Print, Cole = :Cole, opened till (t:2107)
```

Phase IV: Clarity

Solution: Cole opened the till at 21:07. Sam’s “Cole never came in” is false. Cole’s and the sister’s “home from 20:00” are false. Rita’s sighting matches the fob, the camera, and the print.  
What it is: stacked testimony versus one evidence Right. The record picks the story that equals it and kills the stories that do not.  
Why: fob, face, phone, drawer time, and print all name Cole at the shop when the drawer opened. No extra camera is required. The existing record is the Right.

Problem 3. Conference

Raw
Conference in ||10 days||. Need a working demo on the booth. Lab unit exists. New enclosure can be printed in 8 days. Rush ship of the lab unit is 6 days and can damage the unit. Local print costs ||$180||. Rush ship costs ||$260||. Budget ||$200||. Maya can print but is off days 4 through 5. Leo can ship any day but cannot print. Delay the talk fails the date. Deck is done.

Phase I: Phrasing

```
:Path, rush ship, :Path, print local, :Path, delay = :Demo, on site + :Date, <= ||10 days|| + :Cost, <= ||$200|| + :People, available
```

Phase II: Factoring

```
:Rush ship, days (6), cost ||$260||, risk (damage), person (::Leo)
:Print local, days (8), cost ||$180||, person (::Maya), Maya off (days (4, ..., 5))
:Delay, date (miss)
```

Phase II?: Bridging

```
:Rush ship, 260 > 200 -> :Budget (fail)
:Delay -> :Date (fail)
:Print local, 180 <= 200 + 8 <= 10 -> :Money and date (meet), Maya off -> :Calendar (gap)
```

Phase II?: Working

```
M:260 > 200
M:180 <= 200
M:8 <= 10
```

Maya off two days inside the eight: print must start day 1 or the eight slips past 10.

Phase III: Balancing — Unsolved

```
:Path, rush ship, :Path, print local, :Path, delay  !=  :Demo, on site + :Date + :Budget + :People
```

Synthesis

```
:Path, print local (Maya start day 1) = :Demo, on site + :Date + :Budget + :People
// three raw paths ::v1 //
```

Phase III: Balancing — Solved

```
:Print local, start (day 1), cost (180) = :Demo, on site + :Date, <= ||10 days|| + :Cost, <= ||$200||
```

Phase IV: Clarity

Solution: Maya starts the print on day 1. Do not rush ship the lab unit. Do not delay the talk.  
Why: $260 kills rush ship. Delay kills the date. Print meets cap and calendar only with an immediate start around Maya’s off days.  
Reiteration: if day 1 start is later forbidden, the Right has changed.

Problem 4. Treasure hunt

Why this example is here
A hunt has several complete rules, not a vibe. Write each rule so a person or a program can follow it with no extra judgment. Simulation is rare Working. Put the counts in comments. Factor the comments. Synthesis reads those factors. A table is not required and is not the answer.

Raw
10 by 10 grid. After each move: Hotter, Colder, or Same by Manhattan distance. Legal steps: N S E W and the four diagonals. Start unknown. Treasure unknown.

Shared bookkeeping

```
::Possible:(every cell at start)
:AfterClue, drop any cell that could not have made that clue
M:d = |x_t - x| + |y_t - y|
// x_t, y_t treasure cell; x, y hunter cell //
:Hotter, M(d_new < d_old)
:Colder, M(d_new > d_old)
:Same, M(d_new = d_old)
:Center, mean of cells still in ::Possible
```

First heading is not a silent roll. Heading rules share this start:

```
::TowardCenter:(step one cell toward :Center; if both axes still differ, take the diagonal that reduces both; if only one axis differs, take that cardinal)
```

Named rules

```
::RandomWalk:(each turn pick any legal neighbor by a fair roll, ignore the clue)
::AxisScan:(from the start cell walk east to the wall, one step south, walk west to the wall, one step south, repeat; ignore the clue)
::HotAxis:(first step ::TowardCenter using cardinal only; then keep that cardinal heading on Hotter; reverse it on Colder; on Same turn 90 degrees clockwise from the current heading)
::BisectHotter:(first step ::TowardCenter; then keep that heading on Hotter; reverse it on Colder; if the reverse cell is off the grid, take the cardinal part of that heading instead)
::MinRemain:(each turn list every legal neighbor; for neighbor N count how many ::Possible cells remain if the clue is Hotter, and again if Colder; score(N) = the larger of those two counts; play the N with the smallest score; if two scores tie, play the neighbor closer to :Center)
```

How to run ::MinRemain
1. List neighbors on the grid.  
2. For each neighbor, count leftover ::Possible if Hotter, and if Colder.  
3. Score = the larger count.  
4. Play the smallest score. Tie → closer to :Center.

No heading memory. No hidden roll after the first list exists.

Phase I: Phrasing

```
::RandomWalk, ::AxisScan, ::HotAxis, ::BisectHotter, ::MinRemain = :Hunter, cell (treasure) + :Moves, few
```

Phase II: Factoring — Level 1

```
::RandomWalk, uses clue (no)
::AxisScan, uses clue (no)
::HotAxis, uses clue (yes), neighbors (4), memory (heading)
::BisectHotter, uses clue (yes), neighbors (one heading)
::MinRemain, uses clue (yes), neighbors (all legal), score (worst leftover)
```

Phase II?: Working
Rare case. Run the five written procedures. Write counts as comments so they can be factored. Do not treat a grid as Phase III.

```
// sim: 20 hunts each rule, random start and treasure, stop when hunter cell = treasure cell //
// ::RandomWalk, median 41, finished in 15 = 2 of 20 //
// ::AxisScan, median 50, finished in 15 = 0 of 20 //
// ::HotAxis, median 16, finished in 15 = 9 of 20 //
// ::BisectHotter, median 12, finished in 15 = 16 of 20 //
// ::MinRemain, median 9, finished in 15 = 19 of 20 //
```

One shared hunt. Start (5,5). Treasure (2,9). Grid center is about (5.5,5.5), so ::TowardCenter walks to (6,6), away from T. Distance at start: M:|2-5|+|9-5| = 7. Step (6,6) keeps d = 7 (Same). A planted walk into the middle cannot be the winner here.

| Rule | Moves to T | Clues in order | First step |
|---|---|---|---|
| ::RandomWalk | 22 | ignored | roll |
| ::AxisScan | 44 | ignored | east along row 5 |
| ::HotAxis | 8 | H H H C H S H H | (5,6) N, overshoot, recover |
| ::BisectHotter | 7 | S C H H H H H | (6,6) Same, then recover |
| ::MinRemain | 4 | H H H H | (4,6) |

Winning track (`::MinRemain`)

```
// grid 1, ..., 10; S start; T treasure; nH = step n, clue Hotter //
// c marks (6,6), the TowardCenter cell, Same, not taken //
     1  2  3  4  5  6  7  8  9 10
 1
 2
 3
 4
 5                 S  c
 6              1H
 7           2H
 8        3H
 9     T
10
```

Path: (5,5) -> (4,6) Hotter (7 to 5) -> (3,7) Hotter (5 to 3) -> (2,8) Hotter (3 to 1) -> (2,9) treasure. Four steps. First step is opposite grid center. Clues match Manhattan on this T.

How that first step was chosen (`::MinRemain` at S)

```
:(6,6), leftover if Hotter 18, if Colder 22, if Same 20, score 22
:(4,6), leftover if Hotter 14, if Colder 19, if Same 17, score 19
```

Smaller worst leftover is 19, so the step is (4,6), not (6,6). Then the true clue is Hotter, which matches T at (2,9).

Phase II: Factoring — the simulation comments

```
::RandomWalk, uses clue (no), median (41)
::AxisScan, uses clue (no), median (50)
::HotAxis, uses clue (yes), median (16), finished in 15 (9 of 20)
::BisectHotter, uses clue (yes), median (12), finished in 15 (16 of 20)
::MinRemain, uses clue (yes), neighbors (all legal), median (9), finished in 15 (19 of 20)
```

Phase III: Balancing — Unsolved as a pile

```
::RandomWalk, ::AxisScan, ::HotAxis, ::BisectHotter, ::MinRemain  !=  :Moves, few
```

Phase IV: Clarity — pass A

Solution so far: clue ignoring rules lose the factored comments. Among clue using rules, `::MinRemain` has median 9 and 19 of 20 hunts in 15 moves.  
Reiteration: Synthesize from the factors that worked.

Pass B — Synthesis from factors

Worked: uses clue (yes), shrinks ::Possible every clue, looks at every legal neighbor, score = worst leftover.  
Failed: ignore clue; remember only one heading.

```
:Hunter, rule (::MinRemain) = :Hunter, cell (treasure) + :Moves, few
// five-rule stack ::v1 //
```

Phase III: Balancing — Solved

```
:Hunter, rule (::MinRemain) = :Possible, shrinks each clue
```

Phase IV: Clarity — pass B

Solution: play `::MinRemain` as written. Each turn pick the legal neighbor whose worse leftover Possible set is smallest. Ties walk toward :Center.  
What it is: a substitutive. First heading for the heading-rules is `::TowardCenter`, not a hidden roll.  
Why: factored comments show clue using beats clue ignoring, and all-neighbors plus worst-leftover beats keep-or-reverse-one-heading (19 of 20 in 15 moves versus 16 of 20 versus 9 of 20). The comments were factored. That is the Synthesis. The optional run-log is not the tagged line.  
Reiteration: if diagonals are later forbidden, delete diagonal neighbors from the `::MinRemain` list and run the same rule.

Note (01.02): pass B tags Solved on 19 of 20 against 16 of 20 hunts. Under Noisy Working (Module 9 Section 15) that gap sits inside the spread at 20 hunts. The pass is kept as written because the rule was added later. Rerun with more hunts before relying on the ranking.

Problem 5. Prisoner’s dilemma

Raw
Each round Cooperate or Defect. A match is 10 rounds. Payoffs locked: (C,C)=(3,3), (C,D)=(0,5), (D,C)=(5,0), (D,D)=(1,1). Pool: Always Cooperate, Always Defect, Tit For Tat, Grim, Win Stay Lose Shift, Random.

This problem is two passes, two Rights. Pass A Right is wins-only: most match wins against the five deterministic seats. Always Defect meets that Right (4 of 5). Pass B, after Synthesis, changes the Right on purpose to two parallel instruments: convert the milk-able Always Cooperate seat *and* draw the nice seats. SenseShift meets that second Right. Do not score pass B as if the Right were still wins-only.

Names

```
::AlwaysCooperate:(C every round)
::AlwaysDefect:(D every round)
::TitForTat:(C first, copy last)
::Grim:(C until first D, then Always Defect)
::WinStayLoseShift:(repeat after 3 or 5, flip after 0 or 1)
::Random:(no rule)
::SenseShift:(Tit For Tat until sensor; if P2 plays C three times with no D, Defect once; if P2 punishes, return to Tit For Tat; if P2 stays C, switch to Always Defect)
```

Phase I: Phrasing

```
::AlwaysCooperate, ::AlwaysDefect, ::TitForTat, ::Grim, ::WinStayLoseShift, ::Random = :P1, match wins (max), match (||10|| rounds)
```

Phase II?: Working — pass A, one match each seat, win = higher 10-round sum

| P1 rule | vs AlwaysCooperate | vs AlwaysDefect | vs TitForTat | vs Grim | vs WinStayLoseShift | vs Random | Wins of 5 deterministic |
|---|---|---|---|---|---|---|---|
| Always Cooperate | draw | loss | draw | draw | draw | varies | 0 of 5 |
| Always Defect | win | draw | win | win | win | varies | 4 of 5 |
| Tit For Tat | draw | loss | draw | draw | draw | varies | 0 of 5 |
| Grim | draw | loss | draw | draw | draw | varies | 0 of 5 |
| Win Stay Lose Shift | draw | loss | draw | draw | draw | varies | 0 of 5 |

Always Defect wins 4 of 5 deterministic matches because a draw vs itself and a win vs every C-starter. Tit For Tat does not beat Always Cooperate (both score 30). vs Random is not a single cell: Random has no rule, so that seat is not counted in the 5. That is the static table, not the final Left.

Phase IV: Clarity — pass A

Solution so far: Always Defect wins 4 of 5 deterministic matches and still loses the *character* of the nice seats (it never earns a draw-as-friends; it milks Always Cooperate). Tit For Tat, Grim, and Win Stay Lose Shift draw those nice seats and lose to Always Defect.  
Reiteration: Synthesize a rule that draws or wins the nice seats *and* wins Always Cooperate.

Pass B — Synthesis

```
:P1, rule (::SenseShift) = :P1, match wins vs milk-able + :Nice, draw
// static five, wins-only ::v1 //
```

Working — pass B, same five seats plus the Always Cooperate exploitation check

| P1 rule | vs AlwaysCooperate | vs AlwaysDefect | vs TitForTat | vs Grim | vs WinStayLoseShift | vs Random | Wins of 5 deterministic |
|---|---|---|---|---|---|---|---|
| SenseShift | win | loss | draw | draw | draw | varies | 1 of 5 plus three draws |

SenseShift vs Always Cooperate: three C, one probe D, then Always Defect for the rest. P1: 3+3+3+5+5+5+5+5+5+5 = 44. P2: 3+3+3+0+0+0+0+0+0+0 = 9. P1 wins that match. Vs Tit For Tat: probe is punished, return to Tit For Tat, draw.

```
// Working: vs Random, each round C or D by a fair coin; 20 matches of 10 rounds; not one deterministic cell //
// ::Random, vs SenseShift, result varies across those 20; no single win loss to add to the 5 //
```

Vs Random stays `varies`. It stays in the pool. It is not counted in the 5.

Phase III: Balancing — Solved

```
:P1, rule (::SenseShift) = :P1, match wins vs milk-able + :Nice, draw vs (::AlwaysCooperate + ::AlwaysDefect + ::TitForTat + ::Grim + ::WinStayLoseShift + ::Random)
```

Phase IV: Clarity — pass B

Solution: P1 plays `::SenseShift`. Start as Tit For Tat. After three unanswered Cooperates, Defect once. If the opponent punishes, return to Tit For Tat. If the opponent stays Cooperate, switch to Always Defect.  
What it is: a named substitutive for later passes. It wins the Always Cooperate match that Tit For Tat only draws, and it still draws Tit For Tat, Grim, and Win Stay Lose Shift.  
Why: pass A showed Always Defect taking 4 of 5 on wins-only and milking the nice seats. Tit For Tat taking 0 of 5 because draws are not wins. After Synthesis the Right is both instruments: convert the milk-able seat and draw the nice ones. SenseShift meets that Right; Always Defect does not. Random remains a pool member with no single win-loss cell, so it is not counted in the 5.  
Reiteration: if the pool forbids a probe, `::TitForTat` is the tagged line again.

---

FaCD 01.02 — Module 7: Methods

Module 6 showed five full passes. This module teaches joins those five did not run: lambda solve, split Rights, staged goals.

Order of a session does not change: name the need, write one equation, stack options that share that Right, reverse, then in Phase II factor, bridge, or both. A level-0 bridge may carry the tag when the Module 3 gate holds. Open only the gates that do work, balance and tag, Clarity when complete, Synthesize when III misses or a stronger Left is the point and words were opened.

If the raw set is doing two jobs, stop. That is two equations.

Section 1. Recognition

| Session is doing this | Pairing | Write |
|---|---|---|
| Stories versus a record | Testimony vs evidence | reports = record |
| People versus shifts | Stacked options vs constraints | people = covered + rules |
| Paths versus date, money, people | Plan vs goal | paths = goal |
| Complete rules versus a score | Stacked rules vs one goal | rules = find or wins |
| Claim versus world | Claim vs world | claim = condition |
| Meaning only | Open information | Left = ? then factors onto the Right |
| Two known ends, hole in the middle | Lambda | Input ; Output = ? |
| One name that cannot finish in one III | Staged goal | after factors exist, Left = H(...) |

```
Alice cannot work evening. Cover three shifts.
// pairing: stacked options vs constraints //

Sam says Cole never came in. Fob says Cole.
// pairing: testimony vs evidence //

Water in. Steam out. What in between?
// pairing: lambda //

What is the box for?
// pairing: open information //
```

Section 2. Lambda — two solved passes

`;` marks only a missing interaction. Both ends are known. `:Heat ; :Steam` and `:Water ; :Steam` are both legal. They are different ends on the same hole.

```
:Water -> ?               // unknown output, not lambda
? -> :Steam               // unknown input, not lambda
:Heat ; :Steam = ?        // lambda (energy in, state out)
:Water ; :Steam = ?       // lambda (substance in, substance out)
```

A prior research tagged line may feed either pass:

```
::SteamDef:(:Water + :Heat ->> :Gas)
```

Lambda A — heat in, steam out

Raw
Heat goes in. Steam comes out. What happened in between?

```
Phase I: Phrasing
:Heat ; :Steam = ?

Phase II: Factoring
:Heat, energy (thermal)
:Steam, water (gas)
::SteamDef

Phase II?: Bridging
:Heat + :Water, liquid -> :Water, gas
:Water, gas = :Steam

Phase III: Balancing — Solved
:Heat ; :Steam = :PhaseChange, liquid -> gas, requires (:Heat)

Phase IV: Clarity
The missing transform is a phase change from liquid water to gas.
What it is: heat is the input energy; steam is the output state. Water was uncovered by factoring Steam (and by ::SteamDef if that research pass already ran).
Why: both ends factored; the bridge named the hole. Heat stays an end here because the raw set said heat in.
```

Lambda B — water in, steam out

Raw
Water goes in. Steam comes out. Heat is applied. What happened in between?

```
Phase I: Phrasing
:Water ; :Steam = ?

Phase II: Factoring
:Water, state (liquid)
:Steam, water (gas)
:Heat, energy (thermal)
::SteamDef

Phase II?: Bridging
:Water, liquid + :Heat -> :Water, gas
:Water, gas = :Steam

Phase III: Balancing — Solved
:Water ; :Steam = :PhaseChange, liquid -> gas, requires (:Heat)

Phase IV: Clarity
The missing transform is a phase change from liquid water to gas that requires heat.
What it is: same named hole as Lambda A. Heat sits on the bridge as requires, not as the left end, because this raw set named water as the input.
Why: same-kind ends. Curry ::SteamDef so Steam is not factored from nothing.
```

Both tagged lines name `:PhaseChange`. Pick the ends the raw set actually gave. Do not “correct” Heat-in into Water-in unless the raw set did.

Other domains use the same method (`:Source ; :Binary = :Build`). Predictive form `:Was -> :Is ; :Should` is the same hole after a known `->`. Pairing is in the setup gallery. Worked synergy is later.

Section 3. Split Rights — two jobs, two equations

Test: can one Balancing tag tell the truth about both demands? If no, split.

Raw
Staff Tuesday with the Module 6 rules. Also print the enclosure by Friday. Maya prints and is off Thursday.

That is a roster Right and a print Right.

Pass A — roster

```
:Alice, !work (evening), :Bob, !work (morning), :Cara, work (evening only), :Dan, !same day (::Bob) = :Tuesday, shifts covered
```

```
Phase III: Balancing — Solved
:Off (Alice) + :Morning (Dan) + :Afternoon (Bob) + :Evening (Cara)
or
:Off (Dan) + :Morning (Alice) + :Afternoon (Bob) + :Evening (Cara)
= :Tuesday, covered
```

```
::TuesdayRoster:(Cara evening; Bob afternoon; morning = Dan | Alice)
```

Pass B — print, link only

```
:Print, enclosure = :Date, Friday + :Maya, available + :Cost, <= ||$200||
:Maya, prints
:Maya, off (Thursday)
::TuesdayRoster, Cara (evening)
// Maya is not on that Tuesday line //
:Print, Maya start (day 1) = :Date, Friday + :Maya, available
```

What still links A and B: people and dates. What must not: restacking Alice versus Bob against a print cap.

Join note (not a third Right)

```
::TuesdayRoster + :Print, day 1
// two tagged lines, one session //
```

When the link does block

Same roster, but Maya is the evening person on Tuesday and print needs her Wednesday morning after a late close.

```
::TuesdayRoster, Maya (evening) -> :Maya, start Wednesday (late)
:Print, needs Maya (Wednesday morning) != :Maya, start Wednesday (late)
```

Then either restaff Tuesday so Maya is off, or slip print. That is still two Rights. Pick which Right you are Balancing this pass. Do not hide the slip inside the roster tag.

Section 4. Left = ? then factors become the staged Right

Use this when the raw set names a large goal and does not already name the stages.

Not only products. A diagnosis protocol is the same write:

```
:Case, closed = ?
:Case, closed = H(1: history, 2: exam, 3: test, 4: call)
```

Each `Hn` is its own pass. Curry `::History` into exam. The join is still `:Case, closed = H(::History, ::Exam, ::Test, ::Call)`.

Factors of a word can be two different things:

- Definition only: they explain the word. They may not be work stages.
- Stages: they are work that must happen, in order or in parallel.

If they are only a definition, stop at the information tagged line. If they are work, write `H` or `+` and solve each stage.

Raw
We have a prototype. We need it shipped.

```
Phase I: Phrasing
:Project, shipped = ?

Phase II: Factoring
:Shipped, design (locked)
:Shipped, test (passed)
:Shipped, release (out)
```

Those factors are work, not a glossary. Move them onto the Right.

```
:Project, shipped = :Shipped, H(1: design locked, 2: test, 3: release)
```

That line is the large equation. It is not yet Solved. Each Hn is its own pass with one Right.

Parallel instead of `H` when order does not matter:

```
:Launch = :Launch, (docs + packaging)
```

Each side of `+` is still its own pass. The join Clarity uses `+` instead of `H`.

Section 5. Solve each stage, cache, curry

Stage 1 — design locked

```
:Path, freeze now, :Path, one more rev = :Design, locked
:Path, freeze now = :Design, locked
::Stage1_Design:(frozen)
```

Clarity — Stage 1
Solution: freeze the design now. Store as `::Stage1_Design`.

Stage 2 — test
Curry Stage 1. Do not reopen freeze now unless the test fails the lock.

```
::Stage1_Design + :Path, bench, :Path, field = :Test, passed
```

Bench is fast and misses weather. Field is slow and hits weather. Synthesis: bench first, field if bench passes.

```
::Stage2_Test:(bench then field)
// bench-only ::v1 //
```

Clarity — Stage 2
Solution: bench, then field. Named `::Stage2_Test`.

Stage 3 — release

```
::Stage1_Design + ::Stage2_Test + :Path, ship-lab, :Path, print shell = :Release, out
::Stage3_Release:(print shell, Maya day 1)
```

Section 6. Join Clarity

```
:Project, shipped = H(1: ::Stage1_Design, 2: ::Stage2_Test, 3: ::Stage3_Release)
```

```
Phase IV: Clarity
Ship by freezing design now, then bench-then-field, then print the shell starting day 1.
What it is: the large Left equals the H of three cached strategies.
Why: each stage had one Right. Failed paths stayed in ::vN. The join line does not restack freeze now against print-cost.
```

If a stage lives in another file:

```
"stage2.md"
'(context) bench then field; weather still required'
>> :Release
```

Section 7. Why Special Sets and cache belong here

| Tool | Job in this method |
|---|---|
| `::StageN:(...)` | Name a finished stage so the next pass can point at it |
| `::vN` | Keep a beaten stage-Left readable |
| `"file"` + `'summary'` | Curry a stage that is not in-line |
| `H` | Order on the large Right |
| `+` | Parallel stages when order does not matter |

Without names, Stage 3 copies Stage 1 and re-argues freeze now. Without `::vN`, you cannot see what Synthesis dropped.

Section 8. Tips

- Prefer same-kind ends on `;`. Energy versus a substance is usually a bad pair.
- Factors of the transform sit on the bridge or as `requires (...)`, not as a second Right.
- Do not invent the middle. If factors cannot name it, tag Unknown and say what hole remains.
- One Balancing tag cannot bless two jobs. Split, cache, link.
- When a cached tagged line blocks the next job, change one Right on purpose. Do not silently edit the cache.
- `Left = ?` is temporary. If the factors are work, they become `H` or `+`. If they are only a definition, stop.
- Name every Solved stage before the join Clarity.
- Default reverse uses in-line, not the cache.

Section 9. Checklist

- Pairing named.
- One Right per equation.
- `;` only for a missing middle. Ends are the things transformed.
- Two jobs: two passes plus a join note, not one tag.
- `Left = ?` only until factors can sit on the Right.
- Each stage Solved and named before the join Clarity.
- Unused stronger factors went into Synthesis or a named later pass.

---

FaCD 01.02 — Module 8: Operator guide

This is the desk card: pick a job, write one line, use only the gates you need, stop when Clarity can speak.

You do not need the Semantic Shorthand skill document to run FaCD. That file is the companion for logs. The language here is the same language.

Section 1. First move

1. Read the raw set once. Write nothing yet.
2. Name the need in a comment.
3. Pick one pairing from Module 5.
4. Write one equation. One Right.
5. Reverse the line. If a raw decision is gone, put it back.

If you cannot name the need, write research:

```
:Term = ?
```

Do not guess a goal so the page looks like a strategy pass.

Section 2. Decision flow

```
Need named
 -> one pairing
 -> one equation
 -> stack options that share that Right
 -> Phase II: factor, bridge, or both (level-0 bridge only when the Module 3 gate holds)
 -> Work if a number, strike list, or simulation must run
 -> Balance + tag
 -> Clarity (solution first)
 -> Synthesize or Inverse or next stage only if this pass left a named reason
```

Two jobs in the raw set: stop and split (Module 7). Do not invent a second Right to hold the second job.

Section 3. Pairing in one line

| Need | Write |
|---|---|
| Learn a word | `:Steam = ?` then `:Steam =` factors |
| Missing middle | `:Water ; :Steam = ?` or `:Heat ; :Steam = ?` |
| Known now, desired later | `:Was -> :Is ; :Should = ?` |
| Missing end | `:Heat -> ?` or `:Heat = ?` — not `;` |
| Claim vs world | claim = condition |
| Testimony vs record | reports = evidence |
| Assign / choose | options = constraints or goal |
| Large name, no stages yet | `:Goal = ?` then factors onto `H` or `+` |
| Two jobs | two equations, cache, link |
| Sensor, miss, two camps, picture, rate, inherited machine | keep this pairing; add the named advanced move |
| Others decide and respond to me | Game frame, then tournament or plan vs goal (Module 9) |
| Something moves between named states by chance | State chain (Module 9) |

Section 4. Minimal path

Use the smallest pass that can carry an honest tag.

- Robbery-style miss already named by a bridge: skip Working.
- Three raw inequalities: Working is three M lines, not a matrix.
- Hunt or match that must be run: Working comments, then factor the comments.
- Level-0 link already on the page: Phase II bridge only, then say why Factoring was skipped.

Over-factoring is not rigor. Another synonym level that does not change the tag is overload.

Section 5. What to stack

Stack options that share one Right. One option at a time is allowed. Stacking is the strong recommendation when Synthesis may need factors from misses.

Do not stack Tuesday-roster people against a Friday print cap.

Section 6. Comments

Default: no comment as evidence.

A comment is context or instruction. If you factor it, it may help solve (O8). It must be checkable general knowledge or personal data that belongs on this pass. Prefer factoring and bridging. Do not invent `(p:%)`. Use `(~p:%)` only when you are guessing and must show that.

Section 7. Cache and curry

| Write | When |
|---|---|
| `::Name:(...)` | This result will be an input later |
| `::vN` | An old III must stay readable after Synthesis |
| `"file"` + nested `'summary'` | The result lives in another file |
| `H` / `+` | Order or parallel on a large Right |

Default reverse still reads the in-line equation, not the cache.

Section 8. Common misses

- Title written as the equation (`:Cafe (?)` with no `=`).
- Two Rights, one tag.
- `;` on a missing end.
- Level-0 bridge then Synthesize with no openings.
- Level-0 bridge used on an emergent quality the raw set did not give.
- A payoff written as `(p:%)`.
- A chain row run without a row check.
- Working grid treated as Phase III.
- Inverse written as a left-arrow.
- Research tagged line used as proof a kettle boiled.
- Preference added to the Right that the raw set never gave.
- Flattening three chained passes into one line.

Section 9. How to read someone else's pass

1. Pairing comment, if any.
2. Phase I: what was offered.
3. II by level: definitions, not new evidence unless a comment was factored.
4. Bridges and Working comments.
5. III tag + equation.
6. IV first sentence: the stated solution.
7. `::vN`: history.

If IV does not start with the solution, the pass is not finished as taught.

Section 10. Session template

```
// need: ...
// pairing: ...

Phase I: Phrasing
Left = Right

Phase II: Factoring
...

Phase II?: Bridging
...

Phase II?: Working
// instrument: ...

Phase III: Balancing — True | False | Unknown | Solved | Unsolved
Left = Right

Phase IV: Clarity
Solution: ...
What it is: ...
Why: ...
Reiteration: ... | none
```

Delete gates you skip. Do not leave empty headers as decoration.

Section 11. With the shorthand companion

If both documents are loaded, they share notation. FaCD does not teach log packaging or inheritance. Shorthand does. A FaCD pass may sit inside a log line. A log line is not automatically a semantic equation. Write `=` when you are running FaCD.

Section 12. Done

You are done when one Right has an honest tag and Clarity can name the result in one sentence. Everything else is optional, named, and reversible.

---

FaCD 01.02 — Module 9: Advanced techniques and synergies

Section 0. How this module works

Every move uses Module 1 notation and the Module 3 flow. Nothing here is a second language.

A technique may run alone. Two or more may run in one session. A Solved tagged line from any technique or from Modules 5–8 may be curried with `::Name` or `"file"` + `'summary'` into the next pass.

Name the technique under the Phase I header.

```
Phase I: Phrasing
// technique: predictive lambda //
```

Minimal path still holds. Do not open a move because it is on this list.

Roster (name — write — when)

| Move | Write | When |
|---|---|---|
| Predictive lambda | `:Was -> :Is ; :Should = ?` | known now, desired later |
| Constrained forecast | same + cap on the one Right | that future must also meet a named limit |
| Cross-domain | two fields, one Right or cached link | they share a demand |
| Described media / sim | Working + `(co:)` `(d:)` `(t:)` M | picture, path, clip, matrix, tensor, run |
| Sense-gate | pattern `->` A `><` B as `::Fn` | sensor should change the next write |
| Failure autopsy | `:Miss = :Why (?)` | III failed and you must name why |
| Parallel instruments | two Working comments | one score would lie |
| Definition lock | `::Name` + do not reopen | the word will travel across stages |
| Conflict balance | two camps = one Right | both fail alone |
| State table | Working rows | many agents or rounds |
| Hybrid mode | semantic + M | discrete plus a formula |
| Proof chain | lemmas as `H` | cannot tag the big proof in one III |
| Layered model | `:Sys = H(layers)` | pipeline, org, net, system |
| Iterated rule | `(block)^n` or curried runs | repeat a named procedure |
| Stochastic Working | real `(p:%)` | a rate was given or measured |
| Reverse-engineer | `:AsFound = ?` then flowchart | inherited machine or policy |
| Domain skill | `"source"` + checkable factors | field knowledge must enter without becoming fake evidence |
| Alibi reconciliation | stories = record, hardest evidence first | testimonies clash before either meets the record |
| Differential elimination | causes vs observed; strike what cannot live | diagnosis, debug, shrinking `::Possible` |
| Dimensional check | units both sides before magnitude | hybrid / physics |
| Invariant-preservation | variants vs `||must-hold||` | design and proof |
| Task-adapt | reverse-engineer stages, then domain per stage | old knowledge on a new shape |
| Sim-as-Right | run first; measured output becomes the next Right | Monte Carlo, many seeds |
| Game frame | `::Game:(...)` then strategies = one score | others decide and respond; a setup, then tournament, plan vs goal, or claim vs world |
| State chain | `::States`, `:S, next (...)`, `(::Step)^n` | named conditions move by chance; next depends on now; not State table |

How to choose and how to mix for complex tests is Module 10. This module only teaches each move.

Game frame and State chain are setups, not new instruments. Their Working is built from moves already on this list. Roster order is teach-order, not prestige. Use the common instruments first. Open the two setups when the control test says the outcome is not yours alone.

Same hole, extra Right: `:Was -> :Is ; :Should = ?` is predictive lambda. Add `:Cost, <= ||$200||` on that same Right and it is constrained forecast. Do not write a second equation unless the cap is a second job.

Section 1. Predictive lambda

Purpose
Known flow into the present. The desired future is a hole. `;` names only that hole.

When
The raw set already says what was and what is, and asks how to reach what should be.

Write

```
:Was -> :Is ; :Should = ?
:(A + B) -> :C ; :D = ?
```

Long form, same job:

```
:Was -> :Is -> ? -> :Should
```

Prefer the first write.

Worked pass

Raw
Last quarter the line was manual. Now it is half auto. We want unattended nights.

Phase I: Phrasing

```
:Line, manual -> :Line, half auto ; :Line, unattended (night) = ?
// technique: predictive lambda //
```

Phase II: Factoring

```
:Half-auto, sensor (some), staff (still present)
:Unattended, sensor (full), staff (none at night)
```

Phase II?: Bridging

```
:Sensor, some + :Gap, night-cover -> :Sensor, full
```

Phase III: Balancing — Solved

```
:Line, manual -> :Line, half auto ; :Line, unattended (night) = :Upgrade, night sensors
```

Phase IV: Clarity

Solution: the missing carry is a night sensor upgrade.
What it is: past-to-present was already known; `;` marked only unattended nights.
Why: factors showed staff still present; the bridge named the gap.

The pairing is in Module 5. This section is the solve.

Section 2. Constrained forecast

Purpose
Predictive lambda plus a demand the raw set already named. That demand sits on the one Right, not on a second equation.

When
The future must also meet a cap, a law, a heat limit, or a named ethic that was in the raw set.

Write

```
:Was -> :Is ; :Should = :Cost, <= ||$200|| + :Ethic, named
```

If the cap is actually a second job (roster vs print), split. Do not hide a second tag.

Worked pass

Raw
Same line as §1. Night upgrade quoted at $260. Cap $200. Safety rule: no dark aisle.

Phase I

```
:Line, half auto ; :Line, unattended (night) = :Cost, <= ||$200|| + :Aisle, lit
// technique: constrained forecast //
```

Phase II

```
:Upgrade, full rig, cost ||$260||
:Upgrade, lamps only, cost ||$140||, sensor (none)
:Upgrade, used sensors + lamps, cost ||$190||
```

Phase III: Balancing — Unsolved (full rig)

```
:Upgrade, full rig != :Cost, <= ||$200||
```

Synthesis

```
:Upgrade, used sensors + lamps = :Cost, 190 + :Aisle, lit + :Night, unattended
```

Phase IV: Clarity

Solution: used sensors plus lamps. Do not buy the $260 rig.
What it is: same hole as §1 with two extra Right-demands from the raw set.
Why: full rig breaks the cap; lamps only leave the aisle dark.

Curry `::NightUpgrade:(used sensors + lamps)` into a later buy-pass.

Section 3. Cross-domain bridge

Purpose
Two fields share one Right, or two passes share a cached link.

When
Ethics vs hardware, clinic vs inventory, policy vs cost — and they really share a demand or a named leftover.

Not when they are two jobs. Then Module 7 split.

Write (one Right)

```
:Circuit, heat, :Policy, night-shift = :Chip, lives + :Staff, legal
```

Write (two passes)

```
::HeatBudget:(<= ||80C||)
:Roster = :Coverage + ::HeatBudget
```

Worked pass

Raw
Chip dies over 80C. Night shift is legal only if two people are on the floor. Heat at night with one tech is 86C.

Phase I

```
:Chip, heat (night), :Policy, two on floor = :Chip, lives + :Staff, legal
// technique: cross-domain //
```

Phase II

```
:Heat, night, one-tech, 86
:Heat, night, two tech, 74
:Policy, two on floor
```

Phase II?: Bridging

```
:Two-tech -> :Heat, 74 + :Policy, met
:One-tech -> :Heat, 86 != :Chip, lives
```

Phase III: Balancing — Solved

```
:Roster, two tech (night) = :Chip, lives + :Staff, legal
```

Phase IV: Clarity

Solution: two techs at night. One tech is illegal and cooks the chip.
What it is: heat domain and labor domain on one Right because both name “night survival.”
Why: the bridge is the shared night.

If legal hours and heat cap ever diverge into two bosses, split.

Section 4. Described media / sim

Purpose
Run a grid, a path, a match log, a layout, or a clip as Working. No extra glyph. Factor the results, not the picture.

When
The tagged line is not visible until a run or a layout exists. Module 6 hunt and PD already used this. Here it is taught as a reusable move.

Write

```
Phase II?: Working
// instrument: 10x10 path, clues Hotter Colder Same //
```

Put counts in comments. Factor those comments. Phase III uses the named rule or the named path.

Worked pass (short)

Raw
Same hunt language as Module 6. We only need the instrument taught.

Phase I

```
::MinRemain, ::HotAxis = :Hunter, cell (treasure) + :Moves, few
```

Working (comment results)

```
// ::MinRemain, this hunt, 4 moves, clues H H H H //
// ::HotAxis, this hunt, 8 moves, clues H H H C ... //
```

Phase II on those comments

```
::MinRemain, uses clue (yes), moves (4)
::HotAxis, uses clue (yes), moves (8)
```

Phase III: Balancing — Solved

```
:Hunter, rule (::MinRemain) = :Moves, few
```

Phase IV: Clarity

Solution: play MinRemain.
What it is: the grid proved the counts; the tagged line is the named rule.
Why: comments were factored. The picture is not Phase III.

Sub-modifiers that draw, move, and sound

These are the same standard slots as Module 1. They do not become a paint program. They tell Working what layer to treat as the instrument.

| Slot | Job in media |
|---|---|
| `(co:x,y)` or `(co:x,y,z)` | Position on a page, grid, or scene |
| `(d:layer)` | Which layer: ink, sprite, audio, overlay, math-grid |
| `(t:...)` | Time, frame, beat, duration |
| `"clip"` + `'summary'` | External picture, movie, or sound |
| M | Calculated grid, matrix, or tensor of values |
| comment | Names the instrument: still, animation, score, matrix, tensor |

Still picture

```
:Scene, tree (co:2,3), house (co:8,1), (d:ink)
// Working: still layout //
```

Phase III substitutes the conclusion (`:Scene, reads (path-clear)`), not every coordinate.

Animation

```
:Sprite, walk, (co:1,1 -> 4,1), (t:frames (1, ..., 4)), (d:sprite)
// Working: four frames, one step per frame //
```

Each frame can be a row. Sense-gate may change the heading when a clue fires (hunt). Substitute the path result.

Music / audio

```
:Line, motif, (t:4 bars), (d:audio)
"theme.wav"
'(context) four-bar motif, ends on tonic'
// Working: score or clip; conclusion only in III //
```

If the session must *create* a motif, the Right is the named role (`:Sting, warns`). Openings are pitch or duration only when the raw set gave them. Do not invent a symphony in a comment.

Matrix / tensor as media

A matrix is a 2-axis grid. A tensor is a matrix with more axes. No `@` glyph.

```
// Working: matrix, rows = units, cols = hours //
// Working: tensor, (d:unit) x (d:hour) x (d:week) //
M:...
```

Fill as you would on paper. Factor counts. Semantic tables skip M and keep the comment.

Simulation

Described media plus a named rule is a sim: hunt path, match log, layout heat, score. Run the rule. Write results as comments. Factor them. That is Section 4 plus Iterated rule or Sense-gate, not a new glyph.

Phase IV extra line for this section

Solution first, then: the picture or clip is Working. The tagged line is the named conclusion.

Section 5. Sense-gate

Purpose
A named pattern fires. The next Phase I is a different write. Do not silently edit III.

When
A rule should switch when a sensor trips (three unanswered C, heat over cap, two missed shifts).

Write

```
:Probe, unanswered (3) -> :P1, rule (::AlwaysDefect) >< :P1, rule (::TitForTat)
```

Worked pass

Raw
P1 starts as Tit For Tat. After three unanswered Cooperates, probe once. If punished, return. If not, switch to Always Defect.

Phase I

```
:P1, rule (::TitForTat) = :Wins, max
// technique: sense-gate; first regime //
```

That pass can meet as “draw the nice seats, lose Always Defect.” Cache `::v1`.

Phase I (after sensor)

```
:P1, unanswered-C (3) -> :P1, probe (D)
:Punished -> :P1, rule (::TitForTat)
><
:NotPunished -> :P1, rule (::AlwaysDefect)
// technique: sense-gate; branch //
```

Phase III: Balancing — Solved

```
:P1, rule (::SenseShift) = :Wins, max vs (nice seats + AlwaysCooperate milk)
```

Phase IV: Clarity

Solution: SenseShift as written in Module 6.
What it is: TFT until the sensor; then a branch, not a rewritten tag.
Why: the first tagged line stayed as `::v1`. The branch is a new I.

Use anywhere a pattern should change the next write, not only in PD.

Sense-gate as code and as a test harness

A branch write *is* a function. Name it. The body is the `->` / `><` line.

```
::OpenIfExists:(:File, exists -> :Open >< :Create)
```

That Special Set is reusable code in this language. Curry it into a larger program with `>>` or by sitting it on a layered `H`.

Test the function with a code block in Working (plain text or a language the session already uses). The block is an instrument, not a new glyph.

```
Phase II?: Working
// instrument: code block, two calls //
// exists=true  -> Open //
// exists=false -> Create //
```

If both calls meet the named Right, III can tag Solved on `::OpenIfExists`. If a call misses, Failure autopsy on that call.

Simulation of a function: run the named rule through Iterated rule or a State table of inputs. Described media can draw the flow. Parallel instruments can log “wins” and “illegal states” together.

This is powerful alone (one named function) and as a synergy (function + sim + layered system).

Section 6. Failure autopsy

Purpose
III is False or Unsolved. The next Left is the miss itself. Learn why, then curry back.

When
A roster, proof, or plan almost worked and you must not hide the miss inside a new preference.

Write

```
:Roster != :Evening, covered
:Miss, evening uncovered = :Why (?)
```

Worked pass

Raw
Cara is off. Evening had no one. Tag was Unsolved.

Phase I

```
:Miss, evening uncovered = :Why (?)
// technique: failure autopsy //
```

Phase II

```
:Cara, work (evening only), off
:Alice, !work (evening)
:Bob, can (evening), assigned (afternoon)
```

Phase III: Balancing — Solved (as information)

```
:Miss, evening uncovered = :Cara, off + :Alice, !work (evening) + :Bob, already-afternoon
```

Phase IV: Clarity

Solution: evening died because Cara was off, Alice cannot take it, Bob was already used.
What it is: research on the miss, not a new roster yet.
Why: the factors name the hole.

Next pass (curry)

```
::EveningMiss:(Cara off, Alice blocked, Bob used)
:Dan, evening + :Bob, afternoon = :Shifts, covered
```

Do not edit the failed III in place.

Section 7. Parallel instruments

Purpose
One equation. Two Working comments. Factor both before you Synthesize or tag.

When
One score would lie. Always Defect can win 4 of 5 matches and still milk the nice seats. Wins-only hides that.

Write

```
// Working: match wins, higher 10-round sum //
// Working: character of nice seats (draw vs milk) //
```

Worked pass

Phase I

```
::AlwaysDefect, ::TitForTat, ::SenseShift = :P1, match wins (max) + :P1, nice seats (draw-or-better)
```

If “nice seats” was not in the raw set, do not add it. Here assume the session named both jobs as one Right (same player goal). If they split into two bosses, two equations.

Working comments

```
// AlwaysDefect, wins 4 of 5, milks AlwaysCooperate //
// TitForTat, wins 0 of 5, draws nice seats //
// SenseShift, wins AlwaysCooperate, draws nice seats, loses AlwaysDefect //
```

Phase II on comments

```
::AlwaysDefect, wins (4), nice (milk)
::TitForTat, wins (0), nice (draw)
::SenseShift, wins (AlwaysCooperate), nice (draw)
```

Phase III / Synthesis

```
:P1, rule (::SenseShift) = :Wins vs milk-able + :Nice, draw
```

Phase IV: Clarity

Solution: SenseShift when both instruments count.
What it is: two run-logs, one Right.
Why: wins-only would have kept Always Defect.

Section 8. Definition lock

Purpose
Research a term. Name it. Later stages may not reopen it unless III fails because of that word.

When
A long session would otherwise re-argue what Steam, Done, or Locked means.

Write

```
:Steam = ?
:Steam = :Water, gas, requires (:Heat)
::SteamDef:(water, gas, requires heat)
// lock: do not reopen Steam unless the tag fails on Steam //
```

Worked pass

Phase I (research)

```
:Done = ?
```

Phase II

```
:Done, demo (on site), date (met), cost (under cap)
```

Phase III

```
:Done = :Demo, on site + :Date, met + :Cost, under
::DoneLock:(demo + date + cap)
```

Later plan vs goal

```
:Path, print = ::DoneLock
```

Do not reopen `:Done = ?` inside that pass unless print meets demo and date and still fails “done” for a new raw reason.

Phase IV: Clarity (lock pass)

Solution: Done means on site demo, date met, cap met. That definition is locked.
What it is: Module 5 research plus a discipline.
Why: Stage 3 will not re-litigate the word.

Section 9. Conflict balance

Purpose
Two camps on one Right. Factor both. Synthesis uses supporting factors from each, including misses.

When
Two policies, two testimonies, two designs that both fail alone.

Write

```
:Policy, open-late, :Policy, close-dusk = :Town, safe + :Shop, viable
```

Worked pass

Raw
Open late wants sales. Close dusk wants quiet streets. Town wants both safe and a living shop.

Phase I

```
:Open late, :Close dusk = :Town, safe + :Shop, viable
// technique: conflict balance //
```

Phase II

```
:Open late, wants (sales)
:Close dusk, wants (quiet)
:Town, streets (safe), shop (viable)
:Open late -> :After dark
:Shop, sells
```

Phase II?: Bridging

```
:Open late + :Shop, sells -> :Sales-window
:After dark + :Street, safe >> :See
:See -> :Light
:Light = :Lamps
```

```
// suggestion, not given: two staff at night //
:Two staff, watch (each-other) + number (2) -> :Deter
:Deter + :Shop, open (after dark) = :Street, safer
```

The sales window bridge is the living shop. Lamps sit at the end of late → dark → see → light. Two staff is a marked suggestion under O8: night + shop + safe are already on the page; two watchers deter more than one isolated closer is checkable general knowledge that belongs on this Right. Factoring that comment is what earns the deter → safer bridge. It is not Level 0.

Phase III: Balancing — Unsolved as a pile

```
:Open late, :Close dusk != :Safe + :Viable
```

Each camp alone misses a demand: all night sales miss quiet/safe; dusk-close misses the sales window.

Synthesis

```
:Open (t:2200), lamps + two staff = :Town, streets (safe), shop (viable)
```

Phase IV: Clarity

Solution: stay open to 22:00 with lamps and two staff. Not all night. Not dusk.
What it is: both camps factored. Lamps came from the dark/see bridge. Two staff came from a marked suggestion that was then factored (mutual watch + number → deter → safer open shop). 22:00 keeps a sales window and does not stay all night.
Why: each camp alone missed a Right-demand. The comment is legal because it was marked, checkable, and factored before it entered the new Left.

Inverse may run on one camp first (`:Open late != :Safe`). Then return here.

Section 10. State table

Purpose
Many agents or rounds. List states in Working. Factor the list. Still one Right.

When
Staffing-like or PD-like state is easier to see as rows than as a comma stack.

Worked pass

Phase I

```
:Alice, :Bob, :Cara, :Dan = :Shifts, three covered + one off
```

Working

```
// instrument: state table, not required if the stack already decides //
```

| Off | Morning | Afternoon | Evening | Live |
|---|---|---|---|---|
| Alice | Dan | Bob | Cara | yes |
| Dan | Alice | Bob | Cara | yes |

Factor the live rows only.

Phase III: Balancing — Solved

```
:Off (Alice) + :Morning (Dan) + :Afternoon (Bob) + :Evening (Cara)
or
:Off (Dan) + :Morning (Alice) + :Afternoon (Bob) + :Evening (Cara)
= :Shifts, covered
```

Phase IV: Clarity

Solution: two live rosters as in Module 6.
What it is: a table as Working, then the same clean III.
Why: the table is optional. Use it when the stack is hard to see.

Section 11. Hybrid mode

Purpose
One system, two instruments: a semantic line and M (or two Working comments).

When
Logic vs voltage, roster vs hours, claim vs a locked formula. Split if they become two bosses.

Worked pass

Raw
AND gate high means 1.2V on the pin. Pin under 1.0V is illegal.

Phase I

```
:Gate, AND, high = :Pin, voltage, legal
// technique: hybrid mode //
```

Phase II?: Working

```
M(1.2 >= 1.0)
:Gate, high -> :Pin, 1.2
```

Phase III: Balancing — Solved

```
:Gate, AND, high = :Pin, 1.2, legal
```

Phase IV: Clarity

Solution: high AND is a legal pin at 1.2V.
What it is: semantic cause plus a math check in Working.
Why: the number was in the raw set. III shows 1.2, not the comparison, unless `||M(...)||` was required.

Section 12. Proof chain

Purpose
A large prove-goal splits into lemmas. A lemma is a small claim-versus-world pass with its own Right and tag. Its finished line is named (`::L1`) and curried into the larger proof. It is not a new pairing and not a new glyph. Curry `::LemmaN`.

When
You cannot tag the big proof in one III. Same spine as staged goal, with `||formula||` when the raw set locked it.

Worked pass

Raw
Show that two workers in six hours match four in three, then that both meet the load.

Phase I (large)

```
:Load, met = H(1: proportion, 2: capacity)
```

Lemma 1

```
:Workers (2), hours (6) = :Workers (4), hours (3)
M(2*6 = 4*3)
::L1:(12 = 12)
```

Reverse: Two workers in six hours are offered as the same quantity as four workers in three. The product is 12 either way.

Lemma 2

```
::L1 + :Load, units (12) = :Load, met
::L2:(capacity meets load)
```

Join

```
:Load, met = H(1: ::L1, 2: ::L2)
```

Phase IV: Clarity

Solution: proportion holds (12=12) and that quantity meets the load.
What it is: staged claim vs world, not a branded proof language.
Why: each lemma had one Right.

Section 13. Layered model

Purpose
A pipeline, net, or org as `H` or nested expressions. No weight-tensor glyph.

When
Order of layers matters, or a nest belongs-to a layer.

Worked pass

Raw
Input parsed, then scored, then emitted.

Phase I

```
:Net, useful = H(1: parse, 2: score, 3: emit)
// technique: layered model //
```

Each layer is its own pass if it needs options.

```
:Parse, rule (A), :Parse, rule (B) = :Tokens, legal
::Layer1:(rule B)
```

Then curry into score.

Phase III (join)

```
:Net, useful = H(1: ::Layer1, 2: ::Layer2, 3: ::Layer3)
```

Phase IV: Clarity

Solution: parse by rule B, then the named score and emit.
What it is: staged goal applied to a stack of layers.
Why: flattening parse options into emit would hide a miss.

Systems and larger goals

A layered model *is* a system: each layer a stage, each stage a pass, join Clarity as `:System = H(::L1, ::L2, ::L3)`. That is Module 7 staged goal used as architecture.

Test the system with other moves on this list: Sense-gate functions on a layer, Iterated rule across layers, Described media for a flow picture, Parallel instruments for two test logs, Stochastic Working if a layer has a real rate.

Stepping a large goal is the same write:

```
:Product, shipped = H(1: ::Design, 2: ::Test, 3: ::Release)
```

Do not restack Design options inside Release. Curry the lock.

Build-up vs tear down: layered model and staged goal *build*. Reverse-engineer (§17) *tears down* an existing thing into a flowchart, then you may build a replacement with these same layers.

Section 14. Iterated rule

Purpose
Repeat a named block. `^n` restarts a finished group. Curry `::Rule` into the next pass if the next pass is a new equation. Cache `::vN`.

When
A procedure must run several times (rounds, rinses, probes). Not for “zoom forever” theatre.

Write

```
(:Probe -> :Read)^3
::Rule:(probe then read)
```

Worked pass

Phase I

```
(:Sample -> :Test)^3 = :Batch, cleared
// technique: iterated rule //
```

Working

```
// three runs, all pass //
```

Phase III: Balancing — Solved

```
(::SampleTest)^3 = :Batch, cleared
```

Phase IV: Clarity

Solution: run sample-then-test three times; all three passed.
What it is: `^n` on a grouped block, or three curried passes if each run has its own raw.
Why: do not invent `iter:`. If a run fails, stop and autopsy.

Section 15. Stochastic Working

Purpose
Use chance only when the raw set or a measured run gives a rate. Guessing uses `(~p:%)`.

When
Noise, yield, or a published rate is actually present. Never decorate a line with 0.9.

Write

```
:Yield, pass (p:92%)     // measured or given
:Guess, holds (~p:60%)   // admitted
```

Worked pass

Raw
Line yield last month was 92 percent. We need 90.

Phase I

```
:Line, yield (p:92%) = :Need, yield (>= ||90%||)
// technique: stochastic Working //
```

Phase II?: Working

```
M(0.92 >= 0.90)
```

Phase III: Balancing — Solved

```
:Line, yield (p:92%) = :Need, >= 90%
```

Phase IV: Clarity

Solution: last month’s yield meets the need.
What it is: a given rate checked in Working.
Why: the percent was in the raw set. A later month needs a new pass, not a reused 0.92.

If no rate exists, do not invent one. Use Failure autopsy or research instead.

Noisy Working, three habits

Provenance. A run inherits its weakest input. A result built on a guess is a guess and says so: `(~p:%)` on rates, `~` on magnitudes.

Sweep. When an input is guessed, run it low, middle, and high. A choice that stays on top across the sweep is robust. A choice that flips is tagged with what flipped it.

Separation. A noisy run may not tag Solved unless the leader is clearly apart from the runner up, by more than the spread across seeds or repeated runs. Otherwise tag Unknown, then add runs or Synthesize. Deterministic cells need no separation. Module 6 Problem 5 is deterministic in its five seats. A 19 of 20 against 16 of 20 result, as in Module 6 Problem 4, is the case this habit questions.

Applies to: Stochastic Working, Sim-as-Right, Game frame (Section 24), State chain (Section 25).

Section 16. Domain skill

Purpose
Bring in field knowledge (textbook, paper, prior training, a lab note) so it can be *tested* as factors or as a candidate Left. Training is not a tag.

When
The raw set is thin and the session already knows a checkable fact or a published method.

Write

```
"NS-regularity-notes.md"
'(context) energy inequality used as a candidate lemma, not as a proof'
// general: incompressible NS conserves mass; checkable //
```

Rules
- Prefer factors from the raw set.  
- A comment or `"file"` may be factored only under O8 (checkable general knowledge, or personal data that belongs on this pass).  
- Name the import `::DomainFact:(...)`.  
- Put it on the Left as an option to test, or on a proof-chain lemma, not as Phase III by itself.  
- If it fails the Right, keep it as `::vN`. That is adaptation: old knowledge became a strategy that was run.

Worked pass

Raw
We need a night sensor upgrade. The catalog says used units hold 90 percent yield. Cap $200.

Phase I

```
:Path, used sensors, :Path, new rig = :Night, unattended + :Cost, <= ||$200||
"catalog-yield.md"
'(context) used units, measured yield 90 percent last lot'
```

Phase II

```
::YieldUsed:(p:90%)
:New-rig, cost ||$260||
:Used, cost ||$190||
```

Phase III: Balancing — Solved

```
:Path, used sensors + ::YieldUsed = :Night, unattended + :Cost, 190
```

Phase IV: Clarity

Solution: used sensors under the cap, using the catalog yield as a factored comment.
What it is: domain import tested against this Right.
Why: the catalog was checkable. A remembered “sensors always work” with no source would have been illegal inflation.

Use the same move for estimates, identities, or a prior FaCD `::Name` from another problem. That is how previously trained or previously solved material becomes a new strategy: import, lock the definition, stack it, tag it.

Section 17. Reverse-engineer / flowchart

Purpose
Take an existing system, part, or design. Factor it until the flow is a branch-and-order picture. That picture is Working. The tagged line is a named map you can curry into a rebuild.

When
You inherited a machine, a policy, or a function and must see how it actually runs before you change it.

Write

```
:Box, as found = ?
// technique: reverse-engineer //
```

Then move factors onto a flowchart Right:

```
:Box, as found = :Flow, H(1: sense, 2: branch, 3: act)
```

Worked pass

Raw
The door unlatches. Nobody wrote why.

Phase I

```
:Door, unlatches = ?
```

Phase II

```
:Door, sensor (fob)
:Door, branch (valid >< deny)
:Door, act (solenoid)
```

Working

```
// instrument: flowchart //
// fob read -> valid -> solenoid ; deny -> stay latched //
```

Phase III: Balancing — Solved (as information)

```
:Door, unlatches = :Fob, valid -> :Solenoid >< :Deny, latched
::DoorMap:(fob -> valid -> open)
```

Phase IV: Clarity

Solution: valid fob fires the solenoid; deny stays latched.
What it is: research plus a branch write. The flowchart is Working.
Why: the factors *are* the flow. No invented controller.

Rebuild alongside

Curry `::DoorMap` into a layered build or a Sense-gate function:

```
::DoorMap >> :Door, should (log + unlatch)
:Log, missing != :Should
```

Failure autopsy on the miss. Then plan vs goal to add the log. Tear-down and build-up are two passes, two tags.

Code from a map: the flowchart line is already `->` / `><`. Wrap it as `::OpenIfValid:(...)` and test with a code block (Section 5).

Section 18. Alibi reconciliation

Purpose
Two or more stories contradict each other before either meets the record. Rank which contradiction to open first by which evidence is hardest to fabricate.

When
Detective, audit, fraud. Not the same as Conflict balance (two camps vs one Right). Here the order of resolution is part of the write.

Write

```
:Sam, never in, :Cole, home, :Rita, door = :Record, fob + camera + print
// technique: alibi reconciliation //
```

Worked pass

Raw
Sam says he was never in the building. Cole says he was home. Rita says she saw Sam at the door. The record has a fob swipe, a camera clip, and a print on the inside handle.

```
Phase I: Phrasing
:Sam, never in, :Cole, home, :Rita, door = :Record, fob + camera + print
// technique: alibi reconciliation; pairing: testimony vs evidence //

Phase II: Factoring
:Fob, harder to fake
:Print, harder to fake
:Rita, recall, easier to fake
```

Reverse: Sam denies entry, Cole claims home, Rita places Sam at the door, offered as matching the fob, camera, and print.

Open the hardest record first. The raw set does not yet say whose print it is. Rank is the instrument; the print's owner is a later Working result, not a fact invented here.

```
Phase III: Balancing — Unknown
:Sam, never in, :Cole, home, :Rita, door = :Record, rank (print, fob, camera)
::RankedRecord:(print first, then fob, then camera)
```

Phase IV: Clarity
Solution: open print and fob before Rita's recall. No story is tagged False until that record is read.
What it is: order of opening is the instrument.
Why: Conflict balance would score two camps against one town-goal. Here the record ranks the fights. Do not invent whose print it is on this page.

Section 19. Differential elimination

Purpose
Stack candidate causes. For each one, factor what would exist if it were true versus what is observed. Survivors remain. This is elimination, not "which option meets the goal."

When
Diagnosis, root-cause, debugging. Same shrinking-set idea as `::Possible` in the hunt, abstracted.

Write

```
:Cause, A, :Cause, B, :Cause, C = :Observed
::Possible:(A + B + C)
```

Worked pass

Raw
Machine stopped. Candidates: fuse, belt, software halt. Observed: no heat spike, belt intact, log shows a halt code.

```
Phase I: Phrasing
:Cause, fuse, :Cause, belt, :Cause, halt = :Observed, no spike + belt intact + halt code
::Possible:(fuse + belt + halt)
// technique: differential elimination //

Phase II: Factoring
:Fuse, if true -> heat spike
:Observed, !spike
::Possible - fuse
:Belt, if true -> belt broken
:Observed, belt intact
::Possible - belt
```

Reverse: Fuse, belt, and halt are offered as the observed stop. A true fuse would heat. No heat, so fuse is removed. A true belt failure would show a broken belt. The belt is intact, so belt is removed.

```
Phase III: Balancing — Solved
:Cause, halt = :Observed, halt code
::Possible:(halt)
```

Do not score "best cause." Strike what the observation forbids. If two causes remain, tag Unknown.

Section 20. Dimensional check

Purpose
Before numeric Working, open both sides to units. If units do not match, do not trust the number.

When
Physics, engineering, any hybrid pass. Sits next to Hybrid mode.

Write

```
:Force, claimed, M(N = kg * s) = :Mass * :Accel
```

The offered formula already fails units. Tag False before any magnitude work. Units are factors of the claim.

```
Phase III: Balancing — False
:Force, claimed, M(N = kg * s) != :Mass * :Accel
M(N != kg * s)
M(N = kg * m/s^2)
```

Reverse: The claim writes force as kilograms times seconds. Mass times acceleration is kilograms times meters per second squared. The units miss, so the claim is False before any size is computed.

Section 21. Invariant-preservation

Purpose
Stack design variants against a Right that is specifically "which invariants must survive change." `||...||` marks those invariants.

When
Invention, design, proof work where the point is what must not move.

Write

```
:Path, steel, :Path, composite = :Load, met + ||mass cap|| + ||no new postulate||
```

A variant that meets load but breaks an invariant is not a hit. Cache it as `::vN`. Synthesis may only keep variants that still carry every `||...||`.

```
Phase III: Balancing — Unsolved
:Path, steel, :Path, composite != :Load, met + ||mass cap|| + ||no new postulate||
// composite breaks ||mass cap|| ::v1 //
```

```
Phase III: Balancing — Solved
:Path, steel = :Load, met + ||mass cap|| + ||no new postulate||
```

Two tags, two lines. The stack as a pile is Unsolved. Steel alone is Solved. Do not hang both Lefts on one tag.

Reverse: Composite and steel together do not meet load plus both locks, because composite breaks the mass cap. Steel alone meets load and both locks.

Section 22. Task-adapt

Purpose
Named synergy: Reverse-engineer the new task into sub-decisions, then Domain Skill imports checkable prior knowledge against each sub-decision rather than against the whole task.

When
Trained knowledge must serve a shape it was not trained on.

Write

```
:Task, as found = ?
::TaskMap:(H(1: sub-A, 2: sub-B))
"prior-notes.md"
'(context) candidate for sub-A only'
```

Do not dump the prior notes onto the whole Right. Each import is an option on one stage.

Reverse: The task as found is still unknown. The map is two substages. The prior notes are a candidate for sub-A only, not a tag for the whole job.

Section 23. Sim-as-Right

Purpose
Run a simulation so its output becomes the Right the next pass must meet. Not only a test of a known Right.

When
Monte Carlo, many seeded hunts, many PD matches. The distribution is the new constraint.

Write

```
// Working: 20 seeded hunts, mean steps 7.1, worst 15 //
:Rule, MinRemain = :Need, steps, typical (<= ||8||)
```

The Working comment is factored. Typical-8 is not in the original raw set; it is earned by the run. Mark the run. Then the next Phase I uses that measured Right.

Reverse: Twenty seeded hunts gave a typical path near 7 and a worst of 15. MinRemain is then tested against a Right of typical steps at or under 8, which the run itself minted.

Section 24. Game frame

Purpose
Turn a situation where other parties decide, and you do not control them, into a game a person or program can run. The brainstorm builds the frame. FaCD writes it, tests it, and synthesizes from the runs. A game frame is a setup: it names the world. The pairing after it is still tournament (stacked complete rules against a score), plan vs goal, or claim vs world (Module 5). The solve is not re-taught here. It is Module 6 Problem 5 (prisoner's dilemma: tables, a sim, Synthesis) and Problem 4 (sim comments factored).

Control test
Does their choice respond to mine?

```
:Other, choice (responds to mine)   -> Game frame (this section)
:Other, choice (ignores mine)       -> State chain (Section 25)
both, or unknown                    -> Game frame; put "watches me" and "ignores me" in the pool as types
```

When
Write a game frame when all three hold:

- Another decision maker's choice changes your result and you cannot set it.
- Your result depends on the combination of choices, not on yours alone.
- Several complete strategies of yours could be tried, and arguing them would stall.

Replay is a different question. It decides what Working can prove, not whether you may write the frame. If the situation repeats or can be replayed, runs give a score. If it is one irreversible shot, the frame still shows the structure and the tag names the shape, not a score. Run counts on a one shot are not evidence.

Not when:

- Nobody else decides. That is plan vs goal.
- The other party is only weather and ignores you. That is a State chain.
- Outcomes cannot be ranked at all. Research first: `:Payoff = ?`.

Brainstorm guide
Ask these in order. Stop when someone who was not in the room could run the game from the page.

1. Who decides? You and each other party. A group that acts alike is one `::Others`.
2. What can each do? A short finite list. If the real choice is continuous, cut it into named levels (`Low | Mid | High`).
3. What does each see, and in what order? Together, or in turns with `H`. Hidden facts go in a `// hidden: ... //` comment.
4. How often? Once, a fixed number of rounds, or until a stop rule. Write the stop rule. Do not leave it open.
5. What is each outcome worth to each player? Numbers already given are locked in `||...||`. If none were given, rank outcomes best to worst for each player first. Add numbers only if a run needs them and mark them with `~`. Never put `(p:%)` on a payoff. That slot is a rate.
6. Who might the other party be? Two to six types, each a complete rule someone could follow with no extra judgment, each written as `::Name:(...)`. Add an Erratic type if you truly cannot predict them. This is the pool.
7. What is the one Right? One score (total payoff, wins, worst case) plus any `||must hold||` floor. If two scores both matter, keep one Right and use Parallel instruments (Section 7).

Write

```
::StallGame:(
:Players, (::Me + ::Other),
:Moves, (Low | High),
:Timing, simultaneous, H(1: set price, 2: see result),
:Info, sees (last week move),
:Rounds, ||10|| weeks,
:Payoff, order (mine, theirs), HH (||50||, ||50||), LL (||30||, ||30||), LH (||70||, ||10||), HL (||10||, ||70||)
)
```

Reverse: The stall game has me and the other stall, each choosing Low or High price at the same time each week, seeing last week's move, for ten weeks. Both High pays 50 each. Both Low pays 30 each. My Low against their High pays me 70 and them 10. My High against their Low pays me 10 and them 70.

The Timing line is legal only because its reverse says "at the same time, then see the result." Keep the reverse on every frame line. Without it, H reads as sequential play.

Strategies and pool, each a full rule:

```
::AlwaysHigh:(High every week)
::AlwaysLow:(Low every week)
::MatchLast:(High the first week, then copy their last move)
::Erratic:(a fair coin each week)
::OtherPool:(::AlwaysHigh + ::AlwaysLow + ::MatchLast + ::Erratic)
```

Recognizing the shape
Order the four outcomes for yourself. That order names the game.

| Your order, best to worst | Shape | Where to go |
|---|---|---|
| LH, HH, LL, HL | Prisoner's dilemma | Module 6 Problem 5; rename the moves |
| Matching pays, mismatch does not | Coordination | Same pass; the Right becomes match rate |
| One's gain is exactly the other's loss | Zero sum | Same pass; worst case is the natural second instrument |
| Mutual worst if neither yields | Standoff | Same pass; add a `||floor||` |

The shape names the Right (match rate, worst case, floor). It does not name a new solver. Games with three or more moves, or shapes not in the table, use the same pass. The stall game is prisoner's dilemma shaped: 70 > 50 > 30 > 10, and two of 50 beats 70 plus 10.

Phase I

```
::AlwaysHigh, ::AlwaysLow, ::MatchLast = :Me, total (max) vs ::OtherPool + :Week, floor (>= ||20||)
// technique: game frame; pairing: tournament //
```

The floor rides the one Right as a cap, as in Constrained forecast. Split it into a second equation only when mean total and the floor would tag differently. That is already Module 7.

Working: pick the instrument that shows the tagged line

| Instrument | Use it for |
|---|---|
| Payoff matrix (2 axes) | Rows = my move, columns = their move, cells = (mine, theirs). One shot, or one round of a repeat. |
| Logic matrix | Which moves are legal in which state or round (1 or 0). Use when rules ban a move after an event. |
| Tensor | The payoff matrix per context: `(d:round)`, `(d:state)`, or `(d:type)`. |
| Array of matrices | The same tensor as a list `::M1, ::M2, ::M3` when each context is worked separately. |
| Match table | My strategies down, the pool across, cell = result. This is Problem 5's table. |
| Code block | The game loop, seeded, when the count of runs is too large by hand. |

Code block form (plain text; the block is an instrument, not a glyph):

```
for each strategy in ::Mine
  for each type in ::OtherPool
    repeat 200 matches of 10 weeks, fixed seed
      each week both pick by their rule (Erratic: fair coin)
      add payoffs from the payoff matrix
    record mean total, worst match
```

Write results as comments. Factor them. The grid is not the tag.

```
// 200 matches of 10 weeks per cell, fixed seed; my mean total //
// ::AlwaysHigh vs AlwaysHigh 500, AlwaysLow 100, MatchLast 500, Erratic 299 //
// ::AlwaysLow vs AlwaysHigh 700, AlwaysLow 300, MatchLast 340, Erratic 502 //
// ::MatchLast vs AlwaysHigh 500, AlwaysLow 280, MatchLast 500, Erratic 385 //
// worst single match: AlwaysHigh 100, AlwaysLow 300, MatchLast 280 //
```

Three columns are deterministic and can be checked by hand. Only the Erratic column is noisy; its expected values by hand are 300, 500, and 390.

Reading it
AlwaysHigh's worst match is 100, which is 10 a week and breaks the floor of 20. It is struck. Between the other two, AlwaysLow leads on pool mean (460 against about 418) and on worst match (300 against 280) when each type in the pool is weighted equally.

That equal weighting is a guess (`~p:25%` each). Provenance says the result is a guess, so Sweep it. Put weight w on MatchLast and share the rest equally. AlwaysLow leads until w passes about 41 percent. Beyond that the other party copies you often enough that MatchLast wins.

Tag it with the flip point visible, not as a bare Solved:

```
Phase III: Balancing — Solved (at equal weights; flips above about 41 percent MatchLast)
```

The pool decides the answer. Change the pool, rerun.

Sequential games (`H` order): write the last decision first and work backward. Each step is a small pass; curry `::LastMove` into the earlier one.

Uncontrolled pool
You cannot see which type they are. Two legal moves:

- Score each strategy across the whole pool. Tag on the pool, not on one type.
- Shrink the pool by what they do. Treat the pool as `::Possible` (Differential elimination, Section 19): if a type would never have played High in week 1 and they did, strike it. A Sense-gate (Section 5) can switch your rule when the pool shrinks to one type.

Synthesis
Factor the run comments. Keep what won: rules that read the opponent, rules that limit downside. Keep what lost as `::vN`. Build a new Left from those factors, same Right, and rerun. Module 6 Problem 5 pass B did exactly this to make SenseShift. Stop when the new Left does not improve the tag.

Not in this section (on purpose)

- Mixed strategies as theory. A mixed rule is already writeable: `::Mix:(C (p:60%) | D (p:40%))`. There the `(p:%)` is a designed move rate, verifiable by reading the rule. It is not a payoff and not an opponent's measured rate.
- Three or more distinct players. Legal. The Working becomes code or a tensor. No new glyph.
- Equilibrium as the Right (`:Profile = :No unilateral gain`). That is a later claim vs world slice.
- Continuous move spaces beyond named levels.

Phase IV extra line for this section
Solution first, then: the frame is the setup, the runs are Working, and the tagged line is the named strategy plus the pool it was tested against.

Checklist for Section 24

- Control test named. Others respond to me, or the pool includes both kinds.
- Seven brainstorm answers written; someone else could run the page.
- One Right; floors in `||...||`.
- Pool stacked; each strategy a full rule.
- Guessed weights or payoffs marked `~`; sweep run.
- Two instruments where one score would lie.
- Solved only when the leader separates, or the tag names the flip point.

Section 25. State chain

Purpose
Model something that moves between named states, one step at a time, by chance, where the next state depends on the current state only. Bubbles and arrows are not needed. States are a set. Each state is a Subject with its possible next states nested under it. A step is an iterated block. The matrix, the long run, and the time to first are Working.

A state chain is a setup made of moves already in this guide: Iterated rule for the step, Hybrid or Stochastic Working for the math, Parallel instruments for the check. It is not State table (Section 10), which is a grid of rows for many agents or rounds. A chain is rates plus memory discipline.

When
A state chain is the right way to solve when:

- The situation sits in a few named conditions at any moment (supplier On, Late, Down; customer Active, Lapsed, Gone; machine Run, Warn, Fault).
- The next condition can be argued to depend on the current one, or can be made to by enlarging the state.
- Rates were given or measured `(p:%)`, or can be guessed openly `(~p:%)` and swept.
- The question is one of these: where am I after n steps; what share of time is spent in a state in the long run; how long until first X; does it end in an absorbing state; which of my actions changes the odds.

Not when:

- There are no repeated steps.
- States cannot be named or they overlap.
- The other party responds to what you do. That is a game frame (Section 24).
- History over many steps matters and cannot be folded into the state. Tag Unknown and say so.
- There are no rates and no honest way to guess them. Research first, or use Differential elimination on structure.

How to set up

1. Name the states. Exclusive and exhaustive: every step is in exactly one.

```
::States:(On | Late | Down)
```

2. Name the step. One unit of time. Every next-state line means one step.

```
// step (t:week) //
```

3. Write each state as a Subject with its next states nested and one rate each.

```
:On, next (:On (p:80%) | :Late (p:15%) | :Down (p:5%))
```

Reverse: From On, next week is On 80 percent, Late 15 percent, Down 5 percent.

Usage note. The `|` here is still OR. It lists the possible next states. The `(p:%)` on each branch is that branch's chance. The row check in step 4 is what makes the branches a partition. Outside a row-checked chain, `|` does not mean a probability split.

4. Row check before any Working. Same spirit as Dimensional check: run it before magnitude. Each state's rates must total 100 percent. A row that does not is False before anything runs. A row can be unit correct and still sum to 90.

```
M(80 + 15 + 5 = 100)
```

5. Declare memory.

```
// Markov: next depends on current state only //
```

If it does not, enlarge the state until it does: split Late into `:LateOnce` and `:LateTwice`. The state grows. The rule does not bend.

6. Mark provenance. `(p:%)` given or measured. `(~p:%)` guessed. A result inherits the weakest rate.

7. Mark an absorbing state, if any.

```
:Break, next (:Break (p:100%))    // absorbing by definition //
```

8. Write the question as one Right and pick a pairing (claim vs world, or plan vs goal).

Solve: three questions, three instruments

| Question | Instrument |
|---|---|
| Where after n steps | `(::Step)^n` in Working |
| What share of time, long run | Solve `M(pi = pi * P)` with the shares totaling 100 percent |
| How long until first X | `M(t = 1 + Q * t)` over the states before X |

Also run a seeded sim as a second instrument. The matrix gives the answer. The sim checks that the setup was read correctly (Parallel instruments, Section 7).

Worked pass

Raw
Weekly log of our supplier. After an on time week: next week on time 80 percent, late 15, down 5. After a late week: on time 40, late 40, down 20. After a down week: on time 10, late 50, down 40. Claim: long run, the supplier is down no more than 10 percent of weeks.

```
// need: test a claim about a long run share //
// pairing: claim vs world; technique: state chain //

Phase I: Phrasing
::SupplierChain:(
:On, next (:On (p:80%) | :Late (p:15%) | :Down (p:5%)),
:Late, next (:On (p:40%) | :Late (p:40%) | :Down (p:20%)),
:Down, next (:On (p:10%) | :Late (p:50%) | :Down (p:40%))
)
// Markov: next depends on current week only; step (t:week); rates measured from the log //
:Claim, down share (<= ||10%||) = ::SupplierChain, long run (:Down)

Phase II: Factoring
:LongRun, shares (unchanged by ::Step), total (100%)
::Step:(M(pi_next = pi * P))

Phase II?: Working
// row check //
M(80 + 15 + 5 = 100)
M(40 + 40 + 20 = 100)
M(10 + 50 + 40 = 100)
// instrument: matrix, rows = this week, columns = next week //
```

| this week | On | Late | Down |
|---|---|---|---|
| On | 80 | 15 | 5 |
| Late | 40 | 40 | 20 |
| Down | 10 | 50 | 40 |

```
// (::Step)^1 from On = (80, 15, 5); ^2 = (70.5, 20.5, 9.0); ^3 = (65.5, 23.3, 11.2) //
// long run, unnormalized weights: On 52, Late 23, Down 12, out of 87 //
// long run as shares: (59.8%, 26.4%, 13.8%) //
// time to first Down: from On 12.5 weeks; from Late 10 weeks //
// instrument 2: sim, one run of 10000 weeks, seed named: (60.6%, 26.6%, 12.8%) //

Phase II: Factoring the comments
::SupplierChain, long run (:Down (p:13.8%)), matrix
::SupplierChain, long run (:Down (p:12.8%)), sim (check)

Phase III: Balancing — False
:Claim, down share (<= ||10%||) != ::SupplierChain, long run (:Down (p:13.8%))

Phase IV: Clarity
Solution: the claim is false. Long run the supplier is down about 13.8 percent of weeks, not 10 or less.
What it is: a state chain solved by matrix, checked by a sim that agrees within about a point.
Why: the down share is the part a step leaves unchanged; the rates were measured, so the result is measured grade. From an on time week the first down week comes in about 12.5 weeks.
Reiteration: change one row's rate or add a buffer. A buffer adds stock level to the state, so the state grows and the same flow reruns.
```

When the chain grows

- My actions change the odds. Write one matrix per action. That is an array of matrices, or a tensor with `(d:action)`. A policy is a named rule: `::Policy:(:State, ready -> :Action, order)`. Use `->` for "in this state, then this action". Keep `->>` for a state change an action causes. Compare policies as stacked strategies against a scoring Right (Module 5 Section 14, Problem 5 pattern).
- They respond to me. Stop. That is Section 24. The chain may still sit inside the game loop as an opponent type.
- Memory. Enlarge the state (step 5).
- Continuous quantity. Bucket it into named levels.
- Rates unknown. Guess with `(~p:%)`, sweep low, middle, high, and tag what flipped.

Not in this section: continuous time chains, hidden state, reward and discounting theory.

Phase IV extra line for this section
Solution first, then: name which instrument gave the answer and which one checked it.

Checklist for Section 25

- Control test named. Others ignore me.
- States exclusive and exhaustive; step named.
- Every row checked to 100 percent before Working.
- Memory declared or the state enlarged.
- Rate provenance marked; sweep if guessed.
- Two instruments (matrix and sim) on anything that matters.
- One Right; tag; Clarity solution first.

Section 26. Curry and mixes

Legal input to any move above: a Module 5 pairing, a Module 6 `::Name`, a Module 7 stage, an inverse pairing, or another Module 9 tagged line.

```
::SteamDef >> :Water ; :Steam
:Water ; :Steam = :PhaseChange
:Was -> :Is ; :Should = :PhaseChange + :Cost, cap
```

Typical mixes and powerful synergies of techniques

- Research + definition lock + lambda  
- Predictive lambda + constrained forecast  
- Cross-domain + split Rights if the link is a second job  
- Tournament + parallel instruments + Sense-gate + Synthesis  
- Failure autopsy + inverse + new plan vs goal  
- Proof chain + hybrid mode  
- Layered model + iterated rule on one layer  
- State table + conflict balance (rows are the camps)  
- Reverse-engineer flowchart + Sense-gate function + code block test  
- Staged goal + layered system + described media (the flow picture)  
- Alibi reconciliation + testimony vs evidence + ranked record (`::RankedRecord` into the next story)  
- Differential elimination + `::Possible` shrinking + failure autopsy on the last miss  
- Dimensional check + hybrid mode before any magnitude Working  
- Invariant-preservation + staged goal (`||must-hold||` on every stage)  
- Task-adapt: reverse-engineer stages + domain skill per stage, not on the whole Right  
- Sim-as-Right + tournament or hunt (run first; measured output becomes the next Right)  
- Alibi reconciliation + differential elimination (stories ranked, then causes struck against the same record)  
- Dimensional check + proof chain (units on each lemma before the join)  
- Invariant-preservation + sim-as-Right (runs that break `||...||` never become the new Right)  
- Task-adapt + layered model (imported knowledge lands on one layer only)
- Game frame + Tournament + Parallel instruments + Sense-gate + Synthesis
- Game frame + Differential elimination (`::Possible` opponent types)
- Game frame + Invariant-preservation (`||...||` floors on every pool run)
- Game frame + Failure autopsy
- Game frame + Definition lock
- Game frame + Reverse-engineer
- State chain + Stochastic Working
- State chain + Iterated rule (`(::Step)^n`)
- State chain + Sim-as-Right
- State chain + Dimensional check
- State chain + Predictive lambda
- Game frame + State chain (a chain per opponent type inside the loop)
- Layered model + State chain
- Task-adapt + either setup
- Conflict balance + Game frame

Inventing a mix is allowed. Inventing a glyph is not. Do not flatten three tags into one line.

Section 27. Checklist

- Technique named in a comment.  
- One Right unless a split already ran.  
- Each named move has a write and a pass, not a slogan.  
- Curry with `::Name`.  
- `(p:%)` only when real.  
- Clarity leads with this pass’s solution.

---

FaCD 01.02 — Module 10: How to choose and combine

Module 5 tells you the pairing. Module 9 teaches each advanced move. This module is which write, when to add a second move, and how to test a mix without flattening tags.

You still write one equation and one Right per pass. A synergy is several passes (or several Working instruments) with curry, not one magic line.

Section 1. First question

What is the raw set trying to do?

| If the raw set is doing this | Write this first | Where taught |
|---|---|---|
| Learn a word | Research `:Term = ?` | 5 |
| Two known ends, hole in the middle | Lambda `:In ; :Out = ?` | 5, 7 |
| Known now, desired later | Predictive `:Was -> :Is ; :Should` | 5, 9 |
| Known now + a named cap on that future | Constrained forecast | 9 |
| Is this true of the world | Claim vs world | 5 |
| Stories vs a record | Testimony vs evidence | 5, 6 |
| Plan vs a goal | Plan vs goal | 5, 6 |
| Large name, no stages yet | `:G = ?` then `H` or `+` | 7 |
| Several options, one demand | Stack on the Left | 5, 6 |
| Rules vs a score | Tournament | 5, 6 |
| Two jobs | Split Rights | 7 |
| Inherited machine, no map | Reverse-engineer | 9 |
| Field knowledge must enter | Domain skill (`"source"` + test) | 9 |
| Stories clash before either meets the record | Alibi reconciliation | 9 |
| Candidate causes vs what is observed | Differential elimination | 9 |
| A formula or magnitude before units | Dimensional check first | 9 |
| Variants vs what must not move | Invariant-preservation | 9 |
| Old training on a new task shape | Task-adapt | 9 |
| A run must mint the next Right | Sim-as-Right | 9 |
| Others decide and respond to me | Game frame, then tournament or plan vs goal | 9, then 5 |
| Something moves between named states by chance | State chain | 9 |
| Missing end only | `:In -> ?` or `:Term = ?` — not `;` | 5 |

If two rows both fit, you have two jobs. Split.

Section 2. Second question — do you need an advanced move?

Stay on the basic pairing until one of these is true.

| Symptom | Add |
|---|---|
| Level-0 link already on the page | Phase II bridge only (Module 3), then skip, open the join, or open fully |
| Strategy must survive parties I cannot control | Game frame |
| Long run, time to first, or n steps of a chance process | State chain |
| Guessed rates or payoffs feed a result | Sweep (Module 9 Section 15) |
| A sim leader is close to the runner up | Unknown, more runs, or Synthesize |
| First III misses and the opposite would uncover data | Inverse (Module 5) |
| Two camps, one Right | Conflict balance |
| Tag is False or Unsolved and you must name why | Failure autopsy |
| A pattern should change the next write | Sense-gate |
| A word will be re-argued for three stages | Definition lock |
| One score would lie | Parallel instruments |
| Two fields share the demand | Cross-domain bridge |
| Need a picture, path, clip, matrix, tensor | Described media / sim |
| Discrete plus a formula | Hybrid mode |
| Many agents or rounds as rows | State table |
| Prove in lemmas | Proof chain |
| Pipeline / org / net | Layered model |
| Repeat a named block | Iterated rule |
| A real rate is in the raw set | Stochastic Working |
| Must ship a named function | Sense-gate as `::Fn` |
| Must rebuild after tear down | Reverse-engineer then layered / staged |
| Stories contradict each other before the record | Alibi reconciliation |
| Causes must be struck, not scored as best | Differential elimination |
| Units might not match | Dimensional check before hybrid Working |
| A cap or postulate must survive every variant | Invariant-preservation |
| Prior notes would otherwise dump on the whole Right | Task-adapt |
| The constraint is a measured run, not a given Right | Sim-as-Right |

If none of these fire, do not open Module 9.

Section 3. Third question — mix or stay

A mix is legal when the second move takes a named result from the first as input.

Illegal mix: two Rights, one tag.  
Legal mix: `::SteamDef` then `:Water ; :Steam`, then predictive on that named transform.

Order that usually works

1. Research / reverse-engineer (know the words or the as found flow).  
2. Lock the definition if the word will travel.  
3. Control test: does their choice respond to mine? Respond, or unknown: Game frame. Ignore: State chain. Both: Game frame with a chain inside.  
4. Basic pairing (lambda, claim, plan, tournament, staged).  
5. Advanced add-on only if a symptom from §2 is present.  
6. Working instruments (media, table, code block, M). Dimensional check before magnitude.  
7. Synthesis or Sense-gate if III misses or a sensor fires.  
8. Join Clarity only after each stage has a tag.  
Sim-as-Right sits before the next Phase I: the run is Working, the measured constraint is the new Right. Task-adapt puts domain imports on one stage only. Invariants ride every stage that claims to meet them.

Parallel techniques: two Working comments on one pass. Parallel setups: two equations, not one line.

Section 4. Complex test pattern

When the session must test a system, not only name it:

```
Reverse-engineer or layered model   -> named ::System
Sense-gate functions on a layer     -> ::Fn
Code block or sim Working           -> comments
Factor comments                     -> III tag on ::Fn or ::System
Failure autopsy if a call misses
Iterated rule if many inputs
Described media if the flow must be seen
```

Each box is its own tag unless it is only Working under one Phase I.

```
::DoorMap:(fob -> valid -> open)
::OpenIfValid:(:Fob, valid -> :Open >< :Stay)
// Working: code block, four fobs //
:Calls, four = :OpenIfValid, meets
```

If one fob is illegal, autopsy that call. Do not retcon `::DoorMap`.

Section 5. Synergy recipes

Use these as starting mixes. Change them when the raw set changes.

A. Know then transform — research + definition lock + lambda.  
B. Now into desired under a cap — predictive + constrained forecast.  
C. Two fields, maybe two jobs — cross-domain first; split if one tag cannot tell the truth.  
D. Contest — tournament + parallel instruments + Sense-gate + Synthesis.  
E. Almost-worked plan — failure autopsy + inverse + new plan vs goal.  
F. Proof — proof chain + hybrid mode (`||M(...)||` in a lemma).  
G. Architecture — layered model + staged goal + iterated rule on one layer.  
H. Inherited box — reverse-engineer + flowchart Working + Sense-gate `::Fn` + code block test + layered rebuild.  
I. Noisy line — stochastic Working only with a real rate + constrained forecast if a cap exists.  
J. Picture of a rule — described media + the rule’s pairing (hunt, PD, door map).
K. Stories vs record, ranked — alibi reconciliation + testimony vs evidence; curry `::RankedRecord`.  
L. Causes vs observed — differential elimination + `::Possible` shrinking; autopsy the last miss.  
M. Number first — dimensional check then hybrid; units False stops magnitude.  
N. What must not move — invariant-preservation + staged goal; every stage carries `||...||`.  
O. Old knowledge, new shape — task-adapt: reverse-engineer stages, domain skill per stage.  
P. Measure then constrain — sim-as-Right + tournament or hunt; the run mints the next Right.  
Q. Ranked stories then struck causes — alibi reconciliation + differential elimination on one record.  
R. Units on each lemma — dimensional check + proof chain before the join.  
S. Runs that break a lock die — invariant-preservation + sim-as-Right.  
T. Import lands on one layer — task-adapt + layered model.
U. Contest with unknown opponent types: game frame + tournament + parallel instruments (mean and worst case) + sense-gate + synthesis.
V. Chance process, then decide: state chain + stochastic Working + iterated rule; then sim-as-Right mints the next Right.
W. Opponent with moods: game frame with a state chain per opponent type in the code block loop.
X. Learning the other side: game frame + differential elimination on `::Possible` types + sense-gate function.
Y. Never below the floor: game frame or state chain + invariant-preservation; a run that breaks `||...||` never becomes the new Right.

Section 6. Anti-patterns

- Opening Module 9 because the list is long.
- `;` on a missing end.
- Predictive when you only wanted research on `:Should`.
- Two scores silently averaged instead of Parallel instruments.
- Ethic or budget invented onto the Right.
- Flattening H, I, J into one equation.
- Reopening a locked definition because a later stage is bored.
- Decorative `(p:90%)`.
- Treating a flowchart picture as Phase III.
- Testing a `::Fn` by rewriting it instead of a code block Working.
- Dumping a textbook onto the whole Right instead of task-adapt per stage.
- Scoring a “best cause” when the raw set only supports striking (`::Possible - A`).
- Letting a sim that broke `||...||` become the next Right.
- A payoff written as `(p:%)`.
- A game with no stop rule.
- A pool of one type standing in for "the other party."
- A chain row that does not total 100 percent, run anyway.
- Hidden memory in a memoryless chain.
- Solved on a sim leader that is inside the noise.
- Averaging mean payoff and worst case into one number.
- Drawing bubbles and arrows instead of writing the states.
- `|` read as a probability split outside a row-checked chain.
- Level-0 bridge, then Synthesize with no openings.
- Level-0 bridge used on an emergent quality the raw set did not give.

Section 7. Pairing list

Claim vs world. Plan vs goal. Staged goal. Stacked options. Testimony vs evidence. Proportion. Lambda. Predictive. Unknown output. Unknown input. Research. Inverse. Math-in-line. Tournament. Code / branch. Split Rights. Join after stages. Curry. Title (not a setup).

Advanced moves: Module 9 roster including reverse-engineer, domain skill, alibi reconciliation, differential elimination, dimensional check, invariant-preservation, task-adapt, sim-as-Right, Game frame, and State chain (Module 9 Sections 24 and 25).

Section 8. Walk a messy raw set

Raw
“We have last year’s door. It unlatches somehow. We want a logged open. Budget $200. Legal wants two person night if we add heat.”

That is at least three jobs. Do not one-line it.

Pass A — tear down  
Reverse-engineer `:Door = ?` → `::DoorMap`.

Pass B — function  
Sense-gate `::OpenIfValid`. Code block test.

Pass C — desired future  
Predictive: `:Unlatches -> :Now ; :LoggedOpen`. Constrained if $200 is on this job.

Pass D — heat vs labor  
If heat and two person night share one survival Right, cross-domain. If legal hours are a second boss, split.

Join note, not a fifth Right:

```
::DoorMap + ::OpenIfValid + ::LoggedOpen + ::NightRule
```

Section 9. Scientific messy set

Raw
“Energy inequality is in the notes. We want regularity. Cap: no new postulate. Lemma 1 might be bounded energy. Lemma 2 might be compactness. A chat draft said smooth. We do not trust that.”

Pass A — research + definition lock  
`:Regularity = ?` → `::RegLock`.

Pass B — domain  
`"energy-notes.md"` as a candidate lemma, not a tag.

Pass C — proof chain  
`:Claim, regular = H(1: ::EnergyBound, 2: ::Compactness)`.

Pass D — conflict  
Chat draft without factors `!= ::RegLock`.

Join is program status, not “the problem is solved.”

Section 10. Walk a set with a fork

Raw
"Two things this quarter. The rival stall keeps changing its prices and we do not know whether it watches ours. Separately our flour supplier is sometimes late, sometimes down, and we have a weekly log of it. Never earn less than $20 a week."

That is two jobs plus a floor. Do not one-line it.

Pass A: the stall. Control test: does its choice respond to mine? Unknown. So it is a game frame, and the pool holds both kinds: `::Watcher` (copies our last price) and `::Ignorer` (a fixed or coin rule). Pairing after the frame: tournament. The floor rides this Right as `||$20||`.

Pass B: the supplier. Control test: it ignores us, and we have a log. State chain, claim vs world.

Join note, not a third Right:

```
::StallPlan + ::SupplierChain
```

A stock out from Pass B could feed weekly income in Pass A by curry, but that is a second job. Run it as its own pass if it is wanted.

Section 11. Done

You picked well when:

- The first pairing matches §1.
- Each advanced move matches a §2 symptom.
- Each pass has one Right and a tag.
- Tests live in Working or in a following pass.
- Clarity of the last pass can name the whole mix in one sentence without hiding a second job.

If it cannot, you still have a split to do.

Section 12. Publish check (01.02.2)

Recomputes on this text

| Claim in this file | Check |
|---|---|
| SenseShift vs Always Cooperate, 10 rounds | C,C ×3 then D,C then D,C ×6 → P1 3+3+3+5+5+5+5+5+5+5 = 44; P2 3+3+3+0+0+0+0+0+0+0 = 9 |
| Stall AlwaysHigh vs AlwaysHigh | 10 × 20 = 200 |
| Stall AlwaysLow vs AlwaysLow | 10 × 50 = 500 |
| Stall mix mean AlwaysLow vs Even pool | 460 (seed) |
| Flip weight MatchLast over AlwaysLow | w ≈ 0.407 |
| Supplier row check | 80+15+5, 40+40+20, 10+50+40 each = 100 |
| Stationary unnormalized | 52 On : 23 Late : 12 Out of 87 |
| First down week | from On 12.5 weeks; from Late 10 weeks |
| Fisher 19/20 vs 16/20 | p ≈ 0.34; Problem 4 ranking is inside spread at n=20 |

Rosetta on the new blocks

- Maya B Phase I: Maya, as a key holder on site 17:00 through 24:00, is offered as covering the desk over that span.
- Maya B bridge: the given definition of covered, plus Maya as key holder on site across that span, yields a covered desk.
- Stall Phase I: AlwaysHigh, AlwaysLow, MatchLast, and Erratic are offered as the stall payoff against that pool.
- Supplier Phase I: this week's On / Late / Out shares are offered as next week's shares under the named rates.

Header audit

- `Phase II?: Bridging` is the only bridging header. Ordinary worked passes open first, then join. L0 is only Maya B.

---

