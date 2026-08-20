---
name: search-term-review
description: Review search queries or incoming terms and produce a proposed allow, exclude, or manual-review list without directly changing an account.
---

Use this skill when the user wants to review search terms, queries, leads, tags, or other incoming text against a target scope.

Inputs may include the query list, target scope, allowed categories, exclusion rules, known products or services, exceptions, and the destination list or policy.

For each proposed action:

1. Quote the source term exactly.
2. State the classification and reason.
3. Show the rule or evidence used.
4. Mark uncertain terms for manual review.
5. Check for false exclusions, especially when a term may be valid but lacks a matching page or record.

Return a Markdown review table and a separate change proposal. Keep actual account, list, campaign, routing, or policy changes disabled by default. Require explicit confirmation before any write action.
