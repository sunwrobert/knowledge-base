---
name: engineering-vocabulary
description: >-
  Reverse-lookup glossary that turns a vague engineering ask into the precise
  term ("make this check unnecessary" → obviate; "full audit" → exhaustive;
  "the test just restates the code" → tautological test). Use when the user
  asks "what's the word for…", describes a verification, design, or process
  move without its name, or wants the right word to prompt an agent with.
  For naming the move, not doing the work.
metadata:
  version: 1.0.0
---

# Engineering Vocabulary

Turn a vague description of an engineering move into the precise term, so the
user can ask an agent for what they mean.

## Quick Start

The user describes the move loosely. Return the matching term in this format:

```
**Obviate** — Make a step, check, or workaround unnecessary by changing the design so the problem cannot arise.
```

If several terms could fit, list the best match first, then 1–2 alternates
with a one-line note on how they differ.

## Instructions

1. **Read for intent, not keywords.** Users describe the outcome they want
   ("check every one", "don't let this slip back", "same as the old system"),
   not the term of art. Map the intent to the glossary below.
2. **Quote the glossary verbatim.** Its descriptions are authoritative. Use
   them as-is.
3. **Disambiguate close terms.** When two compete (_exhaustive_ vs _census_,
   _oracle_ vs _tautological test_, _ablate_ vs _elide_, _ratchet_ vs
   _mechanical enforcement_), contrast them so the user can pick.
4. **When nothing matches exactly,** name the closest term and say it is an
   approximation, or describe the move in the glossary's vocabulary.
5. **Stay within this glossary.** If a term is not here, say so rather than
   inventing one. You may still explain the concept with these words.
6. **Keep it tight.** A naming question wants a name. Lead with the term;
   expand only if asked.

## Examples

**Example 1 — full audit**
User: "What's the word for a full audit, where nothing is sampled?"
Output:

```
**Exhaustive** — Covering every case in the declared domain, with none sampled, skipped, or left to chance.
```

**Example 2 — disambiguation**
User: "The test just copies what the function does and checks that."
Output:

```
**Tautological test** — A test whose expected value is computed the same way as the implementation, so it restates the code and cannot catch a wrong implementation.

Close alternates:
- **Vacuously true** — if the assertion holds because the interesting case never ran.
- **Oracle** — if they need an independent source of the expected answer.
```

**Example 3 — design move**
User: "I don't want a retry loop. I want the failure to be impossible."
Output:

```
**Obviate** — Make a step, check, or workaround unnecessary by changing the design so the problem cannot arise.
```

## Glossary

### Design moves — changing the shape of the work

- **Obviate** — Make a step, check, or workaround unnecessary by changing the design so the problem cannot arise.
- **Elide** — Leave out a detail, field, or step that the current context does not need, without changing the meaning of what remains.
- **Subsume** — Cover a narrower case, check, or requirement inside a broader one, so the narrower one need not be handled separately.
- **Canonicalize** — Convert equivalent inputs to one standard form so later comparison, lookup, or storage does not depend on spelling, order, or alias.
- **Ablate** — Remove one part of a system and measure what changes, to learn whether that part was doing useful work.
- **Parse, don't validate** — Convert raw input into a typed value once, then pass the typed value; do not re-check the same facts at every layer.
- **Make illegal states unrepresentable** — Structure the data so entire classes of bugs cannot be expressed.

### Completeness — how much of the space was actually covered

- **Exhaustive** — Covering every case in the declared domain, with none sampled, skipped, or left to chance. The word for a full audit.
- **Census** — A complete inventory: every item in a set is listed and counted, with no sampling.
- **Forensic** — Reconstructing what actually happened from evidence (logs, diffs, traces, artifacts) after the fact, rather than from recollection or intent.

### Verification — how a claim is checked

- **Oracle** — A trusted source of the expected answer, independent of the implementation under test.
- **Tautological test** — A test whose expected value is computed the same way as the implementation, so it restates the code and cannot catch a wrong implementation.
- **Vacuously true** — A claim that holds because its condition never occurs, not because the interesting case was checked. "Every item in an empty list is valid" is vacuously true.
- **Behavioral parity** — Two implementations produce the same observable behavior for the same inputs, even if their internals differ.
- **Characterization test** — A test that records current behavior of existing code so later changes can be compared against it.
- **Differential testing** — Run the same inputs through two implementations and compare outputs.
- **Hermetic** — Isolated from the host and the network: a build or test sees only declared inputs, so the result does not depend on the machine it ran on.

### Enforcement — how a rule stays true

- **Mechanical enforcement** — A rule that a tool (typechecker, linter, CI gate, schema) rejects violations of, rather than a convention people are asked to follow.
- **Ratchet** — A constraint that may tighten and must not loosen: once a quality bar, test count, or lint floor is raised, later work cannot drop it.
- **Invariant** — A property that must hold in every reachable state.
- **Fail closed** — When a check cannot run or is unsure, deny rather than allow.
- **Idempotent** — Doing it again has the same effect as doing it once.

### Concurrency — what must remain true while work overlaps

- **Linearizability** — Concurrent operations appear to take effect at a single instant between their start and end, in an order consistent with real time.
- **Liveness** — Something good eventually happens: the system does not stall forever.
- **Deadlock freedom** — The system cannot reach a state where every participant is waiting on another and no progress is possible.
