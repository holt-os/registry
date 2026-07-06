---
name: user-story
description: Write user stories with Given/When/Then acceptance criteria and split epics into small vertical slices.
---

## When to use

Use this when a feature or epic needs to become implementable user stories
that a team can estimate, build, and test. Good for backlog grooming, sprint
planning, or breaking a large idea into shippable pieces.

## Instructions

Write each story in the standard form:

  As a <role>, I want <capability>, so that <benefit>.

For every story, add acceptance criteria in Given/When/Then form:

  Given <starting context>
  When <action happens>
  Then <expected outcome>

Rules to follow:

1. Keep stories small and vertical. Each story should deliver a thin slice of
   real user value end to end, not a technical layer. If a story cannot ship
   on its own, split it.
2. Split epics. When given an epic, break it into a short list of small
   stories, each independently valuable and testable.
3. Cover the important paths. Include acceptance criteria for the happy path
   and at least the obvious error or empty states.
4. Flag assumptions. When you infer a role, permission, or edge case that was
   not stated, call it out explicitly so it can be confirmed.

Keep the language plain. Avoid solutioning inside the story; describe the need
and the outcome, not the implementation.

## Example

As a returning shopper, I want to save items to a wishlist, so that I can buy
them later without searching again.

Given I am signed in and viewing a product
When I tap Save to wishlist
Then the item appears in my wishlist and the button shows a saved state.
