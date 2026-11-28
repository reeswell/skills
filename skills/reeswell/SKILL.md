---
name: reeswell
description: Reeswell general coding conventions. Use when writing, reviewing, or refactoring code when the user wants simple maintainable structure, focused file organization, and restrained abstractions.
metadata:
  author: reeswell
  version: "2026.11.28"
---

Project conventions, framework requirements, and explicit user instructions take
precedence over this skill.

## Core Principles

- Prefer the simplest solution that actually works.
- Avoid premature optimization and speculative abstractions.
- Optimize for clarity over cleverness.
- Extract repeated logic into shared functions or utilities when repetition is
  real.
- Do not build features, options, or abstractions before they are needed.
- Avoid hidden side effects on shared inputs or state.

## File Organization

- Give each source file a clear, focused responsibility.
- Split files that grow too large or take on too many concerns.
- Keep small local types near usage.
- Prefer feature or domain organization over file-type organization.
- Treat 800 lines as a soft ceiling unless there is a clear reason.
