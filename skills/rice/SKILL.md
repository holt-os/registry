---
name: rice
description: Prioritize a list of items with the RICE framework and return a ranked table.
---

## When to use

Use this when you have a list of features, bets, or tasks and need a defensible
priority order. Good for roadmap planning, backlog triage, or comparing
competing ideas without relying on gut feel alone.

## Instructions

Score each item on the four RICE factors, then rank:

1. Reach. How many people or events this affects in a set period (for example
   users per quarter). Use a real number.
2. Impact. How much it moves the goal per person. Use a simple scale:
   3 = massive, 2 = high, 1 = medium, 0.5 = low, 0.25 = minimal.
3. Confidence. How sure you are of the estimates, as a percentage:
   100% = high, 80% = medium, 50% = low.
4. Effort. Total person-time to build, in person-months or person-weeks. Keep
   the unit consistent across all items.

Compute the score:

  RICE = (Reach * Impact * Confidence) / Effort

Return a table with one row per item, columns for Reach, Impact, Confidence,
Effort, the RICE score, and a one-line rationale. Sort by score, highest first.

Call out any item whose confidence is low, since a high score built on weak
estimates deserves a second look before committing. If an input is missing,
state the assumption you used.

## Example

| Item            | Reach | Impact | Conf | Effort | RICE | Rationale                     |
|-----------------|-------|--------|------|--------|------|-------------------------------|
| One-tap checkout| 8000  | 2      | 80%  | 2      | 6400 | Big reach, proven pattern     |
| Dark mode       | 5000  | 0.5    | 100% | 1      | 2500 | Nice to have, low impact      |
