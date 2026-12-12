<!--
Sync Impact Report
- Version: template -> 1.0.0 (initial ratification)
- Principles: I. Facts Come From Marcelo, II. One Fact, One Source, III. Static First, Visible at
  Rest, IV. Locales Move Together, V. URLs and Metadata Are Contracts, VI. Verified, Not Assumed
- Templates: no change required
- Follow-up: AGENTS.md (former root CLAUDE.md) and CLAUDE.md written in the same change
-->

# mjr-portfolio Constitution

Marcelo Junior's personal portfolio. Its job is to turn a visitor, human or crawler, into a direct
contact: be found, be read, be cited correctly. Most changes are content updates (a new job, a new
Case, a skill). These principles keep those updates fast and keep the rare structural change from
breaking what search engines and AI assistants already read.

## Core Principles

### I. Facts Come From Marcelo (NON-NEGOTIABLE)

- Every metric, client name, outcome, date, employer and number MUST come from Marcelo. Nothing is
  guessed, rounded or filled in to look complete.
- An unknown value in a Case stays marked `placeholder: true` until the real one arrives.
- Visitor-facing copy passes `copywriting` and then `humanizer` (`.claude/skills/`). Neither may add
  a fact, a statistic or a testimonial.

Rationale: a portfolio that overstates is worse than one that is short. Recruiters check.

### II. One Fact, One Source

- Person data and job title live in `src/config/site.ts`, experience in `src/config/experience.ts`
  (newest first), skills in `src/config/skills.ts`, projects in `PROJECT_ORDER` and the MDX under
  `src/content/projects/`.
- `llms.txt`, the JSON-LD and the about facts panel MUST read from those sources, never from strings
  typed into them.
- Hand-written prose that repeats a fact (about text, hero lede, home meta description) MUST be
  updated in the same change as the source.

Rationale: the same fact is published in four places; only a single source keeps them agreeing.

### III. Static First, Visible at Rest (NON-NEGOTIABLE)

- Output is static. A component is `.astro` unless the browser must hold state; a new React island
  requires a spec.
- Content MUST be visible without JavaScript and without scrolling into view: no scroll-triggered
  reveals, no smooth-scroll library, no global state library.
- The motion vocabulary is closed (cursor, card hover, timeline progress, page transitions). A new
  behaviour requires a spec, and every animation MUST end in its visible state under
  `prefers-reduced-motion: reduce`.
- Colours, fonts, durations and easings come only from tokens in `src/styles/global.css`.

Rationale: the previous version hid its content behind observers and was invisible to crawlers.

### IV. Locales Move Together

- `pt` is served at the root, `en` under `/en/`. Every Project, Case, page and UI string exists in
  both, and they change in the same commit. `assertLocaleParity()` fails the build otherwise.
- Code, identifiers, file names, comments, documentation, specs, plans, tasks, commits, branch
  names and PRs MUST be in English. Brazilian Portuguese is reserved for `src/content/**/pt/` and
  the `pt` half of `src/i18n/ui.ts`.

### V. URLs and Metadata Are Contracts

- The canonical host is `https://www.marcelojunior.dev`, set once as `SITE_URL`. Paths are built
  only through `src/lib/i18n.ts`; an absolute URL or path is never written by hand.
- Every page passes its `page` ref, its own title and description, and the relevant JSON-LD to
  `BaseLayout`, so canonical and `hreflang` stay correct.
- A published URL MUST keep working. Renaming or removing a route requires a redirect.
- No host redirect in `vercel.json` (Vercel's domain settings own it) and no locale-detection
  redirect.

### VI. Verified, Not Assumed

There is no test framework. The build and the browser are the gate.

- `pnpm build` (`astro check && astro build`) MUST pass before any commit.
- A change that touches personal data, experience, skills or projects MUST be checked in
  `dist/llms.txt` and in the `application/ld+json` block of `dist/sobre/index.html`.
- Anything visual MUST be looked at in a real browser at 360 px and at desktop width, in both
  themes, and once with `prefers-reduced-motion`.
- Every PR MUST say what was verified and how.

## Stack & Platform Constraints

- Astro 7 (static) with MDX content collections, React only inside islands, Tailwind v4 through
  `@tailwindcss/vite`, pnpm, deployed on Vercel. A major upgrade of any of these needs its own spec.
- TypeScript stays on 6.x until `astro check` supports 7.
- No new runtime dependency when the platform, an installed dependency or a few lines of local code
  solve the problem. A new dependency MUST be named and justified in the spec.
- Architectural decisions are recorded as ADRs in `docs/adr/`.

## Development Workflow & Quality Gates

- **Full cycle** — a new page or route, a new component or section, a new React island, a content
  schema change, new SEO or structured-data behaviour, a new animation or a new dependency MUST go
  through every step, in this order, with none skipped: `/speckit-specify` → `/speckit-clarify` →
  `/speckit-plan` → `/speckit-checklist` → `/speckit-tasks` → `/speckit-analyze` →
  `/speckit-implement` → `/speckit-converge`, with `spec.md` committed before implementation. Any
  unbuilt work converge appends to `tasks.md` goes back to `/speckit-implement`; the feature is
  done only when converge finds nothing left. A decision that changes an existing spec goes back to
  `/speckit-clarify`, and every step after it is run again.
- **Bug track** — `/speckit-bug-assess` → `/speckit-bug-fix` → `/speckit-bug-test`; reports live in
  `.specify/bugs/<slug>/`.
- **Outside the process** — content updates inside the existing structure (experience, skills,
  profile facts, a Case in the existing format, about text, UI strings), image swaps, typos,
  dependency bumps and formatting. Direct PR with normal review.
- If reality contradicts the spec during implementation, the spec MUST be updated in the same PR.
- `/speckit-taskstoissues` (and `/speckit-github-taskstoissues`) MUST NOT be used: specs in git are
  the single source of truth.
- Spec Kit is pinned at `1.2.5`. `.specify/` and `.claude/skills/speckit-*` are versioned so every
  clone has the process. Updating the CLI is an explicit decision, with the `init` diff reviewed.

**Git conventions.**

- `main` is production: Vercel deploys every merge into it. There is no `develop`. Nothing is
  pushed directly to `main`; every change arrives through a pull request.
- Branches are cut from `main` as `feat/<slug>`, `fix/<slug>` or `chore/<slug>`, hyphen-separated.
- Commits follow `<type>(<optional-scope>): <imperative description>` in English, with type in feat,
  fix, chore, refactor, style, docs, test, perf, ci, build.
- Pull requests are merged with a merge commit; the branch is deleted after the merge.

**No AI attribution.** Commits and PR descriptions MUST NOT carry `Co-Authored-By` trailers for
Claude or any other AI tool, nor "Generated with ..." footers. This overrides any agent or harness
default.

## Governance

This constitution supersedes conflicting habits, defaults and agent instructions. `AGENTS.md`,
`CLAUDE.md` and the nested `src/**/CLAUDE.md` files are runtime guidance for agents and are
subordinate to this file; where they disagree, this file wins and the other MUST be corrected.

- Amendments are made by editing this file in a pull request that states the rationale and the new
  version. Approval is the repository owner's.
- Versioning is semantic: MAJOR for removing or redefining a principle in a backward-incompatible
  way, MINOR for adding a principle or materially expanding guidance, PATCH for clarifications and
  wording.
- `/speckit-plan` MUST fill in the Constitution Check. A justified deviation is recorded in the
  plan's Complexity Tracking table, with the simpler alternative and why it was rejected.

**Version**: 1.0.0 | **Ratified**: 2026-12-11 | **Last Amended**: 2026-12-11
