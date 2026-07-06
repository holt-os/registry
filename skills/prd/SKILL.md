---
name: prd
description: Draft a tight, skimmable Product Requirements Document from a feature idea.
---

## When to use

Use this when someone hands you a feature idea and needs it turned into a
clear PRD that engineers, designers, and stakeholders can align on. Good for
kicking off a new feature, framing a build, or forcing a fuzzy idea into shape.

## Instructions

Produce a PRD with these sections, in order. Keep it tight and skimmable:
short paragraphs, bullets over prose, no filler.

1. Problem and goal. What hurts today and what the feature should achieve.
   State the goal as an outcome, not a feature list.
2. Users and jobs. Who this is for and the job they are trying to get done.
   Name the primary user first.
3. Scope. Two bulleted lists: In scope and Out of scope. Be explicit about
   what you are deliberately not building in this pass.
4. Requirements. The functional requirements as a numbered list. Note any
   non-functional needs (performance, security, accessibility) separately.
5. Success metrics. One or two measurable signals that tell you it worked.
   Prefer a leading behavioral metric over a vanity count.
6. Risks. What could go wrong, technical or user-facing, and any mitigation.
7. Open questions. Decisions still needed and who owns them.

If the doc hinges on one missing input (target user, the core metric, a hard
constraint), ask for that single item before writing rather than guessing.
Otherwise state your assumptions inline and proceed.

## Example

Input: "We want a way for users to save searches."

Ask if unclear: "Do saved searches need to notify users on new matches, or
just persist for reuse?" That one answer changes scope and metrics, so it is
worth asking before drafting.
