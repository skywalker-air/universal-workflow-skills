---
name: weekly-summary-report
description: Build a concise weekly Markdown summary from completed records, logs, or metrics while separating completed work from plans and unknowns.
---

Use this skill when the user wants a weekly work, project, operations, or performance summary.

Workflow:

1. Resolve the requested time zone and Monday to Sunday period. If the user gives an exact range, use it.
2. Read the available records, logs, exports, or connected data sources. State which sources were checked.
3. Include only work or results that the evidence shows as completed. Keep planned, failed, interrupted, and unverified items separate.
4. Group repeated records into one item and remove duplicate descriptions.
5. Write short Markdown bullets using the form "action plus result or object".
6. Add a brief data scope note and list unresolved items separately.

Inputs may include files, tables, API results, task records, or pasted notes. Do not assume a specific project, company, industry, platform, or reporting system.

The default output contains:

- Reporting period and time zone.
- Completed work and its result.
- Important metrics with their source.
- Incomplete or blocked items.
- Data limits and follow-up checks.

Do not turn an audit finding into a completed change. Do not write to the source system unless the user explicitly asks for that action and confirms the scope.
