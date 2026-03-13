# CLAUDE.md

## Project Overview

A minimal static HTML project serving a "Hello, World!" page. The site uses Korean (`ko`) as its primary language.

## Repository Structure

```
.
├── CLAUDE.md        # AI assistant guidelines (this file)
└── index.html       # Main HTML page
```

## Tech Stack

- **Static HTML5** — no build tools, bundlers, or frameworks
- No JavaScript or CSS dependencies

## Development Workflow

### Running Locally

Open `index.html` directly in a browser — no server or build step required.

### Branching Conventions

- Feature branches: `claude/<description>-<id>` (e.g., `claude/html-hello-world-Vv0bq`)

### Commit Messages

- Use clear, descriptive messages summarizing the change
- Append the Claude Code session URL on a separate line

## Code Conventions

- HTML files use UTF-8 encoding (`<meta charset="UTF-8">`)
- Use `lang="ko"` on the `<html>` element for Korean language support
- Follow standard HTML5 document structure (`<!DOCTYPE html>`, `<head>`, `<body>`)
- Use 2-space indentation in HTML files

## Testing

No automated testing framework is configured. Verify changes by opening HTML files in a browser.

## Linting / Formatting

No linting or formatting tools are configured. Maintain consistent 2-space indentation and valid HTML5 markup.
