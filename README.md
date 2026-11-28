# Letting a language model write, without letting it make things up

This is a write up of a drafting engine I built for a set of free planning tools. A founder answers six questions and gets a first draft of a three year plan, a scorecard, a 90 day sprint or a team check, written for their company. The code is private because it was built for a client.

## The problem

A plan that reads well and contains one invented number is worse than no plan. A model asked to "draft a plan" will happily produce a growth rate nobody gave it.

## The rule

**Code owns every number. The model only writes words, and its words are checked.**

```mermaid
flowchart TD
  A[Six answers] --> B[Code computes every figure]
  B --> C[Model drafts the wording]
  C --> D{Validator}
  D -- passes --> G[Draft shown]
  D -- fails --> E[One repair call]
  E --> F{Validator}
  F -- passes --> G
  F -- line still fails --> H[That line replaced by a rules written line]
  H --> G
  C -- model unavailable --> I[Whole draft written by rules]
  I --> G
```

## How the check works

- **A closed list of allowed numbers.** Before the model is called, code works out every figure the draft may contain: the growth tier, the multiple, the margin note, which areas unlock first. A number in the model's reply that is not on that list fails the line.
- **Word rules.** Lines are checked for length, banned phrases and shape.
- **One repair.** A failing draft goes back once with the specific failures.
- **Line by line substitution.** A line that still fails is replaced by a line written by plain rules. If more than half the lines had to be replaced, the whole draft falls back to the rules version.
- **A rules draft always exists.** Every failure path still returns a usable draft. The visitor never sees an error because a model had a bad minute.
- **The browser checks the shape again** with the same validator the server uses.

## Limits and cost

- 15 seconds for the draft, 6 for the repair, 21 in total.
- A daily cap on model drafts, a per address hourly limit, and a screen for injection attempts before any model call.
- Roughly half a cent to a cent per plan.

## What it does not solve

The validator proves that a number was allowed. It cannot prove that a sentence inferred about the visitor's company is true. Lines that describe "where you are today" are the weak point, and I would label those as observations to confirm, not facts.

## Tests

646 automated tests pass, including 83 on the engine and an evaluation harness that saves real outputs for comparison between versions.

## Films from the real page

Each tool has a 25 second film. They are not screen recordings. A script steps the working page frame by frame off an injectable clock and captures each frame, so the film is exactly what the tool does and can be regenerated when the tool changes.

## How it was made

I direct AI coding agents and verify with tests and the rendered result. The stack is React, TypeScript, Vite, serverless functions and Remotion.
