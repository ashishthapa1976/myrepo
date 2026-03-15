# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working with this repository.

## Repository Overview

This is a minimal Git repository currently containing a single plain-text file. It has no build system, dependencies, or application framework.

## Repository Structure

```
myrepo/
├── CLAUDE.md      # This file
└── file.txt       # Plain text file with sample content
```

## File Descriptions

- **file.txt** — A plain text file containing line-by-line content. Currently holds three lines (`line1`, `line2`, `line3`).

## Git Configuration

- **Default branch:** `master`
- **Remote:** configured as `origin`
- Commits are signed with an SSH key

## Development Workflow

Since this repository has no build system or dependencies, the workflow is straightforward:

1. Make changes to files directly
2. Stage changes: `git add <file>`
3. Commit with a descriptive message: `git commit -m "description"`
4. Push to the remote: `git push -u origin <branch-name>`

## Conventions

- Use clear, descriptive commit messages
- Branch names for AI-assisted work follow the pattern: `claude/<description>-<session-id>`
- No linting, formatting, or test requirements currently exist

## Notes for AI Assistants

- This repository is minimal by design; do not assume any framework or tooling is present
- There are no tests to run before committing
- There is no CI/CD pipeline to worry about
- If adding code in the future, update this file to reflect the new structure, language, build steps, and conventions
