---
name: performance-anomaly-monitor
description: Compare current and historical metrics, identify meaningful changes, and produce a read-only Markdown anomaly report with evidence and limits.
---

Use this skill when the user wants to monitor traffic, sales, usage, quality, ranking, conversion, or other time-based metrics.

Accept data from files, tables, APIs, dashboards, or pasted exports. Ask for or infer only the smallest useful set of inputs: metric names, current period, comparison period, and alert thresholds.

For each finding:

1. Show the metric, periods, values, and change.
2. Distinguish a measured change from a possible explanation.
3. Check data completeness, period alignment, and obvious tracking changes.
4. Rank findings by size, confidence, and likely action value.
5. State what the data cannot prove.

Return a Markdown report with a summary, evidence table, likely explanations, unknowns, and recommended checks. Keep the workflow read-only. Do not change alerts, dashboards, campaigns, or production settings without explicit approval.
