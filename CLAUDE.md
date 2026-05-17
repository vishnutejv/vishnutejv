# CLAUDE.md — AI Assistant Guide

## Repository Overview

This is **`vishnutejv/vishnutejv`**, a special GitHub profile repository. GitHub automatically renders `README.md` from this repo as the profile page at [github.com/vishnutejv](https://github.com/vishnutejv). There is no application code, build system, or test suite — the primary deliverable is the `README.md` profile page.

## Repository Structure

```
vishnutejv/
├── README.md       # GitHub profile page (auto-rendered by GitHub)
└── CLAUDE.md       # This file — AI assistant guide
```

Additional assets (images, badges, config files) may be added as the profile grows.

## Purpose & Goals

- Showcase Vishnu Tej V's skills, projects, and professional identity to visitors
- Serve as a living document updated as projects and experience evolve
- Be visually appealing and informative in both GitHub's rendered Markdown view and plain-text

## Development Workflow

### Making Changes

1. Edit `README.md` directly — no build step required
2. Preview changes with a local Markdown renderer or GitHub's preview tab
3. Commit with a clear message describing what section changed and why
4. Push to the feature branch and open a PR to `main`

### Branching Convention

| Branch pattern | Purpose |
|---|---|
| `main` | Production — what visitors see on the profile |
| `claude/<description>` | AI-assisted changes |
| `feat/<description>` | Human-authored feature work |

### Commit Messages

Write short, imperative messages that describe the section touched:

```
update skills section with recent tech additions
add GitHub stats widget to profile
fix broken badge links in README
```

Do **not** include model names, ticket numbers, or session IDs in commit messages.

## README.md Conventions

### Markdown Style

- Use ATX-style headings (`#`, `##`, `###`) — never underline style
- Prefer tables over long bullet lists for structured data (e.g., skills, tools)
- Wrap lines at ~100 characters for readable raw diffs
- Use relative links for local assets; absolute links for external resources
- Do not add HTML comments as placeholders — write real content or omit the section

### Badges

- Source badges from [shields.io](https://shields.io) or [img.shields.io](https://img.shields.io)
- Group related badges on a single line, separated by spaces
- Every badge must have meaningful alt text
- Prefer `flat` or `flat-square` badge style for visual consistency

### Images & Assets

- Store local images in an `assets/` directory at the repo root
- Keep image files under 200 KB; use SVG for logos and icons where possible
- Reference images with relative paths: `![alt](assets/image.png)`

### Section Order (recommended)

1. Header / intro — name, tagline, and a one-liner about focus area
2. About me — brief professional background (3–5 sentences max)
3. Skills / tech stack — technologies, languages, tools
4. Featured projects — 2–4 pinned highlights with short descriptions
5. GitHub stats — activity widgets if desired
6. Connect / contact — social links, email, LinkedIn

## What AI Assistants Should and Should Not Do

### Do

- Edit `README.md` to add, update, or restructure sections as requested
- Keep tone professional yet approachable — first person is fine
- Suggest or implement shields.io badges for technologies mentioned
- Ensure all external links are plausible and non-broken before committing
- Follow the section order and Markdown style conventions above

### Do Not

- Add placeholder text like "Coming soon" or "TODO" — omit incomplete sections instead
- Invent projects, credentials, or facts about Vishnu Tej V that are not provided
- Introduce HTML beyond what GitHub Markdown natively renders (e.g., no `<script>`)
- Add emojis unless explicitly requested
- Create additional files (configuration, scripts) unless explicitly asked

## Key Constraints

- **No build pipeline** — there is nothing to compile, lint, or test
- **No secrets** — never commit tokens, credentials, or personal contact details beyond what the owner has approved for public display
- **GitHub Markdown flavour** — use GFM features (tables, task lists, fenced code blocks) but avoid extensions that only render in other tools (e.g., Mermaid diagrams are supported on GitHub but test rendering before committing)
