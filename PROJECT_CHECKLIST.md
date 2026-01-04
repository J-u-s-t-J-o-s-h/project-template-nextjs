# PROJECT_CHECKLIST.md
## Authoritative Workflow Checklist for This Template

This checklist MUST be followed, in order, for every new project created from this template.

No steps may be skipped.
If a step fails, STOP and fix it before continuing.

---

## PHASE 0 — REPOSITORY CREATION

- [ ] Create new repository using "Use this template"
- [ ] Repository name matches project intent (no placeholders)
- [ ] Visibility confirmed (private/public intentional)
- [ ] Clone repository locally
- [ ] cd into project root

---

## PHASE 1 — ENVIRONMENT VERIFICATION (MANDATORY)

- [ ] Correct Node version installed (must match .nvmrc):

    nvm install
    nvm use
    node -v

- [ ] Confirm Node version matches .nvmrc
- [ ] npm is functional:

    npm -v

- [ ] No global tools assumed or required

---

## PHASE 2 — CLEAN INSTALL

- [ ] Install dependencies:

    npm install

- [ ] No install errors
- [ ] No peer dependency warnings ignored
- [ ] node_modules exists and is populated

---

## PHASE 3 — LOCAL BUILD VERIFICATION (HARD STOP)

- [ ] Run development server:

    npm run dev

- [ ] App loads in browser
- [ ] No runtime errors
- [ ] No console errors
- [ ] No ESLint errors

If ANY issue occurs:
- [ ] Document it immediately in ISSUES.md
- [ ] Resolve it before proceeding

---

## PHASE 4 — BASELINE CONFIRMATION

- [ ] Confirm no files were auto-generated unexpectedly
- [ ] Confirm no new dependencies were added
- [ ] Confirm no config files were modified unintentionally
- [ ] Confirm .gitignore is intact

---

## PHASE 5 — INITIAL PROJECT DEFINITION

- [ ] Update README.md:
  - [ ] Project purpose
  - [ ] What the project is
  - [ ] What the project is NOT

- [ ] No backend assumptions added
- [ ] No auth assumptions added
- [ ] No database assumptions added

---

## PHASE 6 — AI / CURSOR RULE ACKNOWLEDGEMENT

Before using any AI tooling:

- [ ] Read .cursor/rules/*
- [ ] Read CLAUDE.md
- [ ] Confirm AI understands:
  - [ ] No speculative files
  - [ ] No tool additions without approval
  - [ ] No silent refactors
  - [ ] No backend additions without justification
  - [ ] No secrets, ever

If AI violates rules:
- [ ] STOP
- [ ] Correct immediately
- [ ] Document in ISSUES.md

---

## PHASE 7 — FIRST PROJECT COMMIT

- [ ] git status is clean and intentional
- [ ] All changes reviewed manually
- [ ] Commit message is clear and scoped
- [ ] No experimental code committed

Example commit:

    git add -A
    git commit -m "chore: initialize project from template"

---

## PHASE 8 — OPTIONAL (PROJECT-SPECIFIC ONLY)

These steps are NOT allowed in the template, but may occur in derived projects:

- [ ] Backend integration (Supabase, Firebase, etc.)
- [ ] Authentication
- [ ] CI/CD
- [ ] UI frameworks
- [ ] Third-party SDKs

Each requires:
- [ ] Justification
- [ ] Explicit documentation
- [ ] Isolated commits

---

## FAILURE RULES (NON-NEGOTIABLE)

If something breaks:
- [ ] Do NOT guess
- [ ] Do NOT stack changes
- [ ] Do NOT "try things"
- [ ] Document → Diagnose → Fix → Verify

---

## COMPLETION CRITERIA

This checklist is complete only when:

- [ ] Local dev runs clean
- [ ] Build is stable
- [ ] Changes are intentional
- [ ] Rules are respected
- [ ] Velocity is preserved without chaos

---

## FINAL REMINDER

This template exists to:
- Reduce cognitive load
- Prevent entropy
- Enable long-term speed

Discipline now saves weeks later.
