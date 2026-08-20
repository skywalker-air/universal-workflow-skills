---
name: google-ads-optimizer
description: Analyze Google Ads accounts, campaigns, keywords, search terms, budgets, conversions, and landing-page fit; produce Markdown reports and preview proposed changes. Use when the user mentions Google Ads, AdWords, GAQL, search terms, negative keywords, budgets, campaign performance, conversion tracking, or ad optimization.
---

Use this skill for Google Ads analysis and optimization work across projects, industries, and account types.

## Scope

1. Read the active project's instructions and data sources before using account-specific rules.
2. Accept data from the official Google Ads API client, an approved MCP server, Google Ads Scripts exports, spreadsheets, CSV files, or pasted reports.
3. Resolve the account, customer ID, date range, time zone, campaign scope, and comparison period before analysis.
4. Treat real business outcomes as separate from platform micro-conversions. State the source used for each conclusion.

## Analysis order

1. Check account, campaign, ad group, ad, keyword, and conversion status.
2. Check spend, clicks, conversions, cost per conversion, search terms, devices, locations, and time periods when available.
3. Check keyword to search-term fit and possible negative-keyword conflicts.
4. Check landing-page fit only when the page inventory or URL evidence is available.
5. Separate measured facts, likely explanations, recommendations, and unknowns.
6. Return no more than three high-priority next actions unless the user asks for a full backlog.

## Default output

Return a concise Markdown report with:

- Scope, sources, and time range.
- Account and campaign status.
- Key findings with evidence.
- Search-term and keyword review.
- Conversion and measurement limits.
- Recommended actions with expected effect and risk.
- Proposed changes that need approval.
- Follow-up checks.

## Write safety

Analysis and report generation are read-only by default. Do not change budgets, bids, keywords, negative keywords, campaign status, ads, audiences, locations, devices, conversion settings, or URLs unless the user explicitly approves the exact change set.

Before an approved write:

1. Produce a change manifest with account, object IDs, old values, new values, reason, and scope.
2. Run a dry-run or `validate_only` check when the tool supports it.
3. Stop on missing credentials, ambiguous intent, possible valid product or service terms, conflict with enabled positive keywords, or incomplete data.
4. Apply only the approved manifest.
5. Read the affected objects back and report the actual result.

Never print, copy, commit, or include developer tokens, OAuth secrets, refresh tokens, customer data, or account credentials in reports, prompts, logs, or generated files.

## Invocation boundary

This skill may be selected automatically for future chats whose request clearly concerns Google Ads. It does not retroactively change old chats. For an existing chat, invoke it explicitly with `$google-ads-optimizer` when needed.
