---
name: content-publishing-preflight
description: Check a batch of content records before publication and produce a Markdown preflight, draft plan, and blocking-error list without publishing.
---

Use this skill when the user wants to prepare articles, pages, product records, documentation, or other content for publication.

Accept content files, structured records, a destination schema, and publication requirements. Keep the destination platform optional. Use an adapter only when the user provides platform-specific fields or checks.

Check the supplied requirements, including required fields, duplicate topics, titles, headings, links, media references, metadata, structured data, dates, permissions, and output schema. Do not claim that a check passed when the source was not available.

Return:

- A record-level status table.
- Blocking errors.
- Warnings and suggested fixes.
- A publication plan or draft payload preview.
- A final approval checklist.

Default state is read-only or draft preparation. Do not create, update, schedule, or publish records without explicit approval. After an approved write, read the record back and report the actual result.
