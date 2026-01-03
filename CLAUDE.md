# Project Doctrine (MANDATORY)

This repository is governed by strict build and validation rules.

## Core Principles

1. LOCAL-FIRST
All development, testing, and validation MUST occur locally.
Nothing is pushed to GitHub unless the local build passes cleanly.

2. NO ASSUMPTIONS
If a dependency, tool, or integration is not verified locally, it is not considered valid.

3. BACKEND SAFETY
Any backend (Supabase, Firebase, APIs, auth, DB) MUST:
- Be tested locally first
- Use local emulators or placeholders
- NEVER push secrets or real keys to GitHub

4. GITHUB IS A MILESTONE, NOT A WORKSPACE
GitHub is only used AFTER:
- Local build passes
- Tests (if present) pass
- Linting passes
- Manual verification is complete

5. CHANGE DOCUMENTATION
All bugs, build failures, or incorrect assumptions MUST be recorded in ISSUES.md with:
- What broke
- Why it broke
- How it was fixed
- How to avoid it next time

6. CURSOR COMPLIANCE
Cursor MUST:
- Follow .cursor/rules strictly
- Ask before introducing new tools
- Never bypass local validation steps

Violation of these rules invalidates the build.
