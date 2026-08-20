---
name: knowledge-base-change-review
description: Compare source documents with a knowledge base and produce a Markdown difference report and proposed updates while preserving source authority.
---

Use this skill when the user wants to synchronize manuals, product files, policies, research notes, or other source material with a knowledge base.

Inputs may include source files, target notes, a date range, naming rules, categories, and an authority order. Establish which source wins before resolving conflicts. Preserve the original source text and cite the source location for each proposed change.

Return:

- New items.
- Changed items.
- Removed or obsolete items.
- Conflicts and unresolved questions.
- Proposed target updates.
- A review checklist.

Do not write to the knowledge base by default. Require approval for each update group when the change affects facts, policy, product data, or records used by other workflows.
