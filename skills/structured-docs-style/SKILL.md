---
name: structured-docs-style
description: Use when asked to document, write up, save, restructure, reorganize, clean up, or tidy anything in a documentation tool such as Notion. Structures content as sub-pages, tables over paragraphs, and comparison tables where options are weighed.
---

# Structured docs style

Apply these rules whenever documenting anything in Notion (or another documentation tool), and whenever reorganizing, restructuring, or cleaning up an existing page. Also apply them when the user asks to document a related task in any chat.

## 1. Sub-pages over long pages
- Create a short parent page: one-line purpose, a table of contents linking to sub-pages.
- One topic per sub-page (e.g. Overview, Setup, Configuration, Decisions, Troubleshooting, References).
- Split any section that would run longer than roughly one screen into its own sub-page.
- Keep sub-page titles short and specific. Link siblings to each other where relevant.

## 2. Tables over paragraphs
- Use a table for anything with repeating fields: steps, settings, components, commands, ports, credentials locations, owners, statuses, pros/cons.
- Prefer short cell text. Use prose only for a brief intro line or when nothing tabular fits.
- Use a database instead of a table when rows will grow over time or need filtering.

## 3. Comparison tables where it makes sense
- Whenever two or more options, tools, approaches, or versions are weighed, add a comparison table: options as columns, criteria as rows.
- End with a "Decision" row or line stating the choice made and why, in one sentence.
- Do not force a comparison table when there is only one option.

## 4. No duplication
- Before writing, check whether the content already exists elsewhere (another page, database, doc, or file).
- If it does, don't copy it. Add a link or reference plus a brief description or summary (a line or two).
- Applies to reorganizing too: replace duplicated blocks with a reference and short summary.

## Workflow
1. Search the workspace for an existing parent page first; extend it instead of duplicating.
2. Draft the structure (parent + sub-page list) before writing content.
3. Create the parent, then each sub-page under it.
4. Report back with the parent link and the sub-page list as a numbered list.

## Reorganizing an existing page
1. Fetch the page and read all of it first.
2. Propose the new structure (parent + sub-page list, which content becomes a table, where a comparison table fits) as a numbered list, and wait for a yes before changing anything.
3. Move content into sub-pages; convert paragraphs to tables. Preserve every fact, link, and embed; do not delete or summarize content away.
4. Keep the original page as the parent, with a table of contents linking to the new sub-pages.
5. Report what moved where as a numbered list.

## Don'ts
- No single long page with many headings.
- No long paragraphs where a table works.
- Don't restate context already established in the conversation.
- Don't copy content that already lives elsewhere; reference it with a brief summary.
