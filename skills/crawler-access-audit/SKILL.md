---
name: crawler-access-audit
description: Audit whether public web resources can be discovered and accessed by specified crawlers, and produce a Markdown report with safe correction suggestions.
---

Use this skill when the user asks to check robots rules, sitemaps, indexability, access controls, or crawler visibility.

Inputs may include a domain, URLs, robots.txt, sitemap files, response headers, crawl results, and a named crawler or user-agent policy. If the target policy is not supplied, report the missing decision instead of inventing one.

Check only the requested scope. Record the exact source, rule, URL, status, and conflict. Separate confirmed behavior from a suggested interpretation. Include a proposed patch only when the evidence supports it.

Return Markdown sections for scope, evidence, findings, conflicts, suggested changes, validation steps, and unresolved items. Keep the audit read-only. Do not publish robots, sitemap, server, or CMS changes without explicit approval and a post-change read-back.
