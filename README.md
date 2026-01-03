# Project Template — Next.js 14

This repository is a **clean, minimal, production-safe Next.js 14 template** designed to enforce a disciplined, local-first development workflow.

It intentionally avoids premature complexity and exists to be cloned and extended — **not modified directly** for application work.

---

## Purpose

This template exists to solve the following problems:

- Prevent tool sprawl
- Prevent broken builds reaching GitHub
- Enforce local validation before commits
- Eliminate secret leakage
- Create a repeatable, low-friction starting point for all projects

If something is not required to render a Next.js app, it does not belong here.

---

## What This Template Includes

- Next.js 14 (App Router)
- TypeScript (non-strict by default)
- Tailwind CSS (opt-in usage)
- ESLint (Next.js defaults)
- Node version enforcement via `.nvmrc`
- Cursor enforcement via `.cursor/rules`
- AI guidance via `CLAUDE.md`
- Issue tracking via `ISSUES.md`

---

## What This Template Does NOT Include (By Design)

- Databases
- Authentication
- Backend services
- ORMs
- CI/CD pipelines
- GitHub Actions
- API keys or secrets
- UI frameworks or design systems

Those belong in **derived projects**, not the base template.

---

## Required Workflow (Non-Negotiable)

### 1. Local-First Development
All work must be developed and verified locally.

```bash
npm install
npm run dev
npm run build

If the local build fails, work stops.

⸻

2. GitHub Is a Milestone, Not a Workspace

Code is pushed to GitHub only after:
	•	Local build passes
	•	Linting passes
	•	Manual verification is complete

GitHub is not a testing environment.

⸻

3. Backend Safety Rules

Any backend integration (Supabase, Firebase, APIs, auth, databases) must:
	•	Be tested locally first
	•	Use emulators, mocks, or placeholders
	•	Never commit real secrets or keys
	•	Never assume production connectivity

⸻

4. Issue Documentation

All mistakes, build failures, or incorrect assumptions must be recorded in ISSUES.md, including:
	•	What broke
	•	Why it broke
	•	How it was fixed
	•	How to avoid it next time

This file is mandatory.

⸻

5. Cursor Compliance

Cursor must:
	•	Obey all .cursor/rules
	•	Ask before introducing new tools
	•	Never bypass local validation steps

Violations invalidate the build.

⸻

How to Use This Template

Option A — GitHub (Recommended)
	1.	Click Use this template
	2.	Create a new repository
	3.	Clone the new repo locally
	4.	Begin development

⸻

Option B — Manual Clone

git clone https://github.com/J-u-s-t-J-o-s-h/project-template-nextjs.git my-project
cd my-project
rm -rf .git
git init
git commit -m "chore: initialize from template"


⸻

When to Modify This Template

This repository should only change when:
	•	A repeated failure pattern is identified
	•	The workflow itself needs refinement
	•	A better baseline replaces an existing assumption

If the change is app-specific, it does not belong here.

⸻

Philosophy
	•	Minimalism over convenience
	•	Discipline over speed
	•	Local validation over blind trust
	•	Infrastructure before features

This template exists to remove friction — not create it.

⸻

License

This template is provided as-is for personal and professional use.

**Next step when ready:**  
Save this as `README.md` at the root, then we’ll commit it as **Commit #2**.

Say **`COMMIT README`** when you’re ready to proceed.
