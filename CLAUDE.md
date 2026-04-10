# CLAUDE.md — AI Assistant Guide for awesome-osint

## Project Overview

This is **awesome-osint**, a curated list of open-source intelligence (OSINT) tools and resources maintained as a community-driven Markdown document. The project follows the [awesome list](https://github.com/sindresorhus/awesome) convention. There is no application code, build system, or test suite — the primary artifact is `README.md`.

The repository is published as a GitHub Pages site using the `jekyll-theme-hacker` theme (configured in `_config.yml`).

## Repository Structure

```
awesome-osint/
├── README.md          # The list itself — the only file contributors typically edit
├── CONTRIBUTING.md    # Contribution guidelines for pull requests
├── _config.yml        # Jekyll/GitHub Pages theme config (theme: jekyll-theme-hacker)
├── osint_logo.png     # Logo image referenced in README.md
├── LICENSE.txt        # Creative Commons BY-SA 4.0
└── CLAUDE.md          # This file
```

## README.md Structure and Conventions

### Entry Format

Every entry follows this exact format:

```
* [Tool Name](https://example.com) - Brief description ending with a period.
```

- Use `*` (asterisk) as the list bullet, never `-`
- Link text is the tool/resource name, title-cased
- One space between the closing `)` and the dash ` - `
- Description is a short sentence ending with a period
- No trailing whitespace

### Section Structure

- Top-level sections use `## [↑](#-table-of-contents) Section Name`
- The `[↑]` link points back to the Table of Contents
- Sub-sections (only under "Social Media Tools") use `### [↑](#-table-of-contents) Platform Name`
- The Table of Contents at the top lists all sections with anchor links

### Alphabetical Ordering

Entries within each section **must be sorted alphabetically** by the display name (the link text). The article "The" (or foreign-language equivalents) is **not** considered when sorting.

### Table of Contents

The ToC uses anchor links derived from the section heading. When adding a new section, add its entry to the ToC in the correct alphabetical position and ensure the `## ` heading uses the `[↑](#-table-of-contents)` back-link pattern.

## Contribution Workflow

All changes go through pull requests. One PR per tool addition is the convention.

### Adding a New Tool

1. Find the correct section in `README.md` (or create a new section if truly warranted)
2. Insert the entry in alphabetical order within that section
3. Use the format: `* [Name](URL) - Description.`
4. Update the Table of Contents if adding a new section
5. Open a PR with a descriptive title (e.g. `Add ToolName to Section Name`)

### Adding a New Section

1. Add the `##` heading following the `[↑](#-table-of-contents) Section Name` pattern
2. Add the section to the Table of Contents in the correct position
3. Add at least one entry to the section

### Updating an Existing Entry

Common reasons: URL changed, tool renamed, description outdated.
- Keep the same alphabetical position unless the name changed
- PR title convention: `Update ToolName entry in Section Name`

## Key Rules (from CONTRIBUTING.md)

- Search for duplicates before adding anything
- Each PR should contain a single suggestion
- Titles must be capitalized (title case)
- Disclose any affiliation with a tool you're adding
- Check spelling and grammar
- Set your editor to strip trailing whitespace
- Ask yourself: "how would this help people doing OSINT?" — if the answer isn't obvious, it may not belong here

## Git Branch Conventions

- `master` is the main branch
- Feature/contribution branches follow the pattern: `username/description` or `claude/description`
- PR merge commits use the message: `Merge pull request #NNN from branch/name`
- Direct commits to master by maintainers use short imperative messages (e.g. `Update README.md`, `Add ToolName to Section`)

## What AI Assistants Should and Should Not Do

**Do:**
- Add new OSINT tools/resources in the correct section, in alphabetical order, with the correct format
- Fix broken links, typos, or formatting inconsistencies
- Update outdated URLs (e.g. domain changes)
- Improve descriptions for clarity and grammar
- Ensure new sections are reflected in the Table of Contents

**Do not:**
- Introduce code files, scripts, or automation tooling unless explicitly requested
- Reformat or reorganize entire sections without a clear reason
- Add tools that are not publicly available or require non-public access
- Add tools that are not relevant to OSINT (open-source intelligence from publicly available sources)
- Create additional Markdown files beyond what already exists unless explicitly asked

## Development Branch

When working in this repo via the Claude Code harness, develop on `claude/add-claude-documentation-Buqmp` and push to that branch. Do not push directly to `master`.
