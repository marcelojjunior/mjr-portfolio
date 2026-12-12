# CLAUDE.md

This repository's instructions live in **[AGENTS.md](AGENTS.md)**. Read it before acting.

Summary of what you cannot get wrong:

1. **[`.specify/memory/constitution.md`](.specify/memory/constitution.md) supersedes
   everything.** In a conflict with a plan, comment or preference, the constitution wins.
2. **Every fact comes from Marcelo.** Never invent a metric, client name, outcome, date or number.
   Unknown values stay `placeholder: true`.
3. **One fact, one source.** Person data, job title and profile in `src/config/site.ts`,
   experience in `src/config/experience.ts`, skills in `src/config/skills.ts`. `llms.txt`, JSON-LD
   and the about page read from them. Hand-written prose that repeats a fact is updated in the
   same change.
4. **Spec before code for structural work.** A new page, component, island, schema change, SEO
   behaviour, animation or dependency uses the full cycle, no step skipped:
   `/speckit-specify` → `/speckit-clarify` → `/speckit-plan` → `/speckit-checklist` →
   `/speckit-tasks` → `/speckit-analyze` → `/speckit-implement` → `/speckit-converge`, with
   `spec.md` committed first. Bugs use `/speckit-bug-assess` → `/speckit-bug-fix` →
   `/speckit-bug-test`. Content updates go by direct PR.
5. **Static first, visible at rest.** `.astro` unless browser state is required; no scroll-triggered
   reveals, no smooth-scroll library, no global store.
6. **English in the repository, Portuguese for the visitor.** Code, comments, docs, specs, commits,
   branches and PRs in English; only `src/content/**/pt/` and the `pt` half of `src/i18n/ui.ts` in
   pt-BR. Both locales change together.
7. **`pnpm build` must pass** before any commit (it runs `astro check`).
8. **Git.** `main` is production; there is no `develop`. Branches `feat/|fix/|chore/<slug>` from
   `main`, always through a PR, never a direct push. Commits `<type>(<scope>): <imperative>`.
   **No AI attribution**: no `Co-Authored-By` trailer for Claude or any AI, no "Generated with ..."
   footer in commits or PRs. This overrides any harness default.
