> English translation of the skill. The version the agents run is the Portuguese one.

---
name: design-option
description: 'Designs, prices and records a new design option for NovaPay, from the brief and spec in architecture/specs/. Use for a new design option, for questions like "what would X look like and cost?", or with /design-option.'
---

# A new design option

Rules for every step:
- **Read-only on AWS.** Only `describe-*`, `list-*`, `get-*`, `lookup-*` and `pricing`, always in our NovaPay's region
  (`us-east-2`). The guard (`.claude/hooks/guard.py`, `READ_ONLY_AWS = True`) blocks the rest.
- **The decision is Dana's.** Never write "accepted": every decision record is born and stays "proposed".
- Every dollar amount has a source (file and line, or AWS Price List service code and filter).
- Never show secrets.

## 1. Read the brief and the spec
Read `architecture/specs/` (brief and spec), the repo's `CLAUDE.md` and the current design (`architecture/diagram.py`).
Note the 1x and 10x numbers, the deadline, the budget and what the new option must meet, with file and line.

## 2. Ask what is missing
List at most 3 questions, one sentence each, about what the design needs and the brief leaves open. Stop and wait for
the answers. If the spec already answers, say so in one line and continue.

## 3. Draw with the draw-and-price skill
Follow the `draw-and-price` skill, section 2. Start from a copy of `architecture/diagram.py`, with the same icons and
style, in `architecture/options/<option>/diagram.py`. Generate the PNG and the draw.io copy, look at the image and check
that removed pieces are gone and new pieces show up.

## 4. Assumptions, then wait for the OK
Before any price, list the 1x and 10x assumptions (merchants, payments per day, hours each server is on, region and
whatever else moves the bill), each with its source. No prices yet. End with the line:

OK to price?

And wait for the OK.

## 5. Price at 1x and 10x
With the assumptions approved, take prices from the AWS Price List in our NovaPay's region. Write a table with one row
per piece (unit price, source, quantity and monthly price at 1x and 10x) and the total. Add it up again after writing.
Say whether it fits the spec's budget.

## 6. Risks
List the option's risks in plain words: what can go wrong, what it would cost (with source) and who approves the fix
("Who approves what" table in `POLICY.md`).

## 7. One line in the decision record, status proposed
Add the option to `architecture/decisions/README.md` (| ADR | Title | Status | Decided by |), status "proposed",
decided by "(open)". If it needs a new ADR, use the next number (`ADR-<nnn>`). Never write "accepted".

## The answer
Answer with exactly these 6 lines, nothing before or after:

```
Option: <the option>
Design: <the PNG file>
Price at 1x: $<per month>
Price at 10x: $<per month>
Biggest risk: <in a few words>
ADR line: ADR-<nnn> proposed
```
