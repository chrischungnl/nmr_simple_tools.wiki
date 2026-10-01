# Overview

This repository demonstrates a simple documentation workflow for teams moving from shared documents such as Google Docs to GitHub.

## Key ideas

- Documentation is stored as Markdown files in `wiki/`.
- Changes can be developed on branches without changing the published Wiki.
- Pull requests provide review and discussion before publication.
- Git history records who changed what and when.
- Merging to `main` automatically publishes the Wiki.

## Google Docs → GitHub

| Google Docs concept | GitHub equivalent |
| --- | --- |
| Shared document | Markdown file |
| Suggesting mode | Branch + pull request |
| Comment/discussion | Pull request discussion |
| Accept suggestion | Merge pull request |
| Version history | Git history |
| Published current copy | Native GitHub Wiki |

For routine edits, contributors only need to understand the branch → edit → pull request → merge workflow.
