---
name: faq-intent-classifier
description: Classify questions into a supplied or proposed intent system and return a Markdown table with confidence, page needs, and review items.
---

Use this skill when the user wants to organize questions, support requests, interview notes, or FAQ entries.

Accept a question list, product or service context when available, and an existing taxonomy. If no taxonomy is provided, propose a small one and mark it as provisional.

For each question, return the original text, primary intent, optional secondary intent, user stage, suggested answer or page type, confidence, and ambiguity note. Keep distinct questions separate unless the evidence supports merging them. Do not rewrite the source questions without preserving the originals.

Return a Markdown table, taxonomy summary, uncertain cases, duplicate candidates, and recommended review order. Do not publish, delete, or rewrite the source FAQ without explicit approval.
