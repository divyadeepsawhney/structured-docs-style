# Structured Docs Style

A Claude plugin with one skill that keeps documentation clean and easy to scan. It is built for Notion first, with other documentation tools such as Confluence planned.

## What it does

When you ask Claude to document something, write it up, or reorganize an existing page, the skill makes Claude follow four rules:

1. **Sub-pages over long pages.** A short parent page links to one sub-page per topic.
2. **Tables over paragraphs.** Steps, settings, owners and other repeating fields go in tables.
3. **Comparison tables.** When options are weighed, they are compared side by side and the decision is stated in one line.
4. **No duplication.** If content already exists elsewhere, Claude links to it with a short summary instead of copying it.

## When it triggers

Ask Claude to document, write up, save, restructure, reorganize, clean up or tidy a page in Notion. For reorganizing, Claude first proposes the new structure and waits for your approval, and it keeps every fact, link and embed.

## What it needs

The plugin has no code, no scripts and no network access of its own. It only adds instructions. To create or edit pages, Claude needs a Notion connection that you set up separately.

## Install

The repository is private, so you need access to it. Keep a local copy of the plugin folder, then add it to Claude Code as a local plugin. Claude Code's plugin documentation explains the current way to do that.

## License

MIT. See the LICENSE file.
