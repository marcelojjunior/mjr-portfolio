# mjr-portfolio — guide for agents

Personal portfolio for Marcelo Junior. Bilingual, statically rendered, built to be found, read and
correctly cited. Read `CONTEXT.md` for the domain vocabulary before naming anything new.

## The rule that governs everything

[`.specify/memory/constitution.md`](.specify/memory/constitution.md) is the project constitution.
It supersedes plans, comments, documents and agent preferences. In a conflict, the constitution
wins. Read it before writing code.

## Language rule

**Every project artefact is written in English** — this file, `CONTEXT.md`, ADRs, specs, plans,
tasks, code, identifiers, filenames, comments, commit messages, branch names and PR titles and
descriptions. Portuguese appears *only* in visitor-facing content: `src/content/**/pt/` and the
`pt` half of `src/i18n/ui.ts`. No exceptions. When a Spec Kit command generates a spec, plan or
tasks file, write it in English even if the conversation is in Portuguese.

## Stack

Astro 7 (static output) · React only inside islands · Tailwind v4 via `@tailwindcss/vite` ·
MDX content collections · deployed on Vercel.

```bash
pnpm dev      # local dev server
pnpm build    # astro check && astro build — must pass before any commit
pnpm preview  # serve the built site
```

TypeScript is pinned to 6.x: `astro check` relies on an API TypeScript 7 does not expose yet.
Do not bump it to 7 to "fix" a warning.

## Architecture rules

- **Static first.** A component is `.astro` unless it genuinely needs browser state. Adding a React
  island is a deliberate cost — see `src/components/CLAUDE.md`.
- **No global state library.** Locale is a route, Theme is a cookie plus `data-theme` on `<html>`.
  If something seems to need a store, the routing is probably wrong.
- **No smooth-scroll library, no scroll-triggered reveals.** Content is visible at rest; only
  progress indicators react to scroll. Anything that hides content until an observer fires is a
  bug, not an effect — it is exactly what made the previous version invisible to crawlers.
- **Locale parity is enforced.** `assertLocaleParity()` runs during the home page build and throws
  when a Project exists in one locale and not the other.

## Where things live

| Path | Holds |
| --- | --- |
| `src/config/site.ts` | Canonical URL, locales, URL segments, person data, project order |
| `src/config/experience.ts` | Experience entries (never Cases, never their own page) |
| `src/content/projects/<locale>/` | One MDX Case per Project per Locale |
| `src/content/pages/<locale>/` | Standalone pages (about) |
| `src/lib/i18n.ts` | The only place that builds a localised path |
| `src/lib/jsonld.ts` | Structured data builders |
| `src/styles/global.css` | Design tokens — the only place a colour is defined |

## Pages and routes

These rules live here, not in `src/pages/CLAUDE.md`: Astro turns every `.md` file inside
`src/pages/` into a public route, so a guidance file there was being served at `/CLAUDE` and listed
in the sitemap. Never put a Markdown or MDX file in `src/pages/` unless it is meant to be a page.

### Route shape

Portuguese is served from the root; English is prefixed. Segments are translated, Project slugs are
not.

| Page | pt | en |
| --- | --- | --- |
| Home | `/` | `/en/` |
| Project listing | `/projetos` | `/en/projects` |
| Case | `/projetos/[slug]` | `/en/projects/[slug]` |
| About | `/sobre` | `/en/about` |

A page file is a thin wrapper: read content, build metadata, hand it to `BaseLayout`. Layout and
markup belong in `src/components/`. The pt and en files for one page stay in lockstep — changing one
without the other breaks `hreflang`.

### Every page must

- Pass a `page` ref (`{ kind: 'home' | 'projects' | 'about' }` or `{ kind: 'project', slug }`) to `BaseLayout`.
  This is what produces the canonical URL and the reciprocal `hreflang` pair. A wrong `page` ref
  silently points `hreflang` at the wrong twin.
- Pass a `title` and a `description` written for that page. Never reuse the site-wide description.
- Include the relevant JSON-LD from `src/lib/jsonld.ts`. Every page carries `personSchema`; a Case
  also carries `caseSchema`.

### The canonical host

`https://www.marcelojunior.dev`, with `www`. It is set once as `SITE_URL` in `src/config/site.ts`.
The apex and `marcelojunior.vercel.app` redirect to it in Vercel's domain settings. Do not add a
host redirect to `vercel.json`: it would fight the domain-level redirect and loop. Never write an
absolute URL by hand.

### Generated routes

- `robots.txt.ts` and `llms.txt.ts` are endpoints, not static files in `public/`.
- The sitemap is produced by `@astrojs/sitemap` with the i18n map configured in `astro.config.mjs`,
  so it always matches the pages the build emits.

### Keeping llms.txt and JSON-LD current

`llms.txt`, the Person JSON-LD and the about page facts panel all read the same sources, and must
keep doing so:

| Fact | Source |
| --- | --- |
| Name, e-mail, city, GitHub, LinkedIn | `PERSON` in `src/config/site.ts` |
| Job title | `JOB_TITLE` in `src/config/site.ts` |
| Hometown, education, languages, years of experience | `PROFILE` in `src/config/site.ts` |
| Current employer and experience | `src/config/experience.ts` (newest first) |
| Technical skills | `src/config/skills.ts` |
| Projects | `PROJECT_ORDER` and the MDX in `src/content/projects/` |

Rules:

- Change a fact in its source, never as a string inside `llms.txt.ts`, `jsonld.ts` or a component.
  If a new fact has no source yet, add it to one of the files above first.
- Whenever a change touches personal data, experience, skills or projects, run `pnpm build` and read
  `dist/llms.txt` and the `application/ld+json` block in `dist/sobre/index.html` before committing.
- Prose is the exception: the about text, the hero lede and the home meta description are written
  by hand and repeat some of these facts ("cinco anos", Soulloop). Update them in the same change.

## Writing content

Every word a visitor reads passes two skills in `.claude/skills/` before it is written to a file:
hero copy, project summaries, case bodies, the about page, UI strings, meta descriptions, in both
locales.

1. `copywriting` shapes the draft: one idea per section, benefit before feature, specific over
   vague, customer language over company language, and a CTA that says what the reader gets.
2. `humanizer` strips the AI tells from that draft, and it goes last.

The order matters. `copywriting` is a marketing skill and will happily reach for the staged
contrast, the triad and the one-line closer that `humanizer` exists to remove. Two of its defaults
are also overruled here: this site never invents a statistic or a testimonial, and it does not use
rhetorical-question headlines, which read as salesy in a personal portfolio.

It does not apply to project artefacts. This file, `CONTEXT.md`, ADRs, code comments and commit
messages are technical writing for developers and stay as they are.

The skill removes structural AI tells (staged contrasts, one-line closers, forced triads, dashes as
the universal connector, inflated significance, decorative bold). Two of its rules bind hardest
here: no em dashes in visitor-facing prose unless the voice already uses them, and never add a
fact, name, number or date that Marcelo has not supplied.

## Never

- Hardcode a URL path. Use the helpers in `src/lib/i18n.ts`.
- Hardcode a colour, font or duration. Use a token from `src/styles/global.css`.
- Add a locale-detection redirect. The visitor is offered a switch; they are never moved for it.
- Invent a metric, a client name or an outcome in a Case. Unknown numbers stay marked
  `placeholder: true` until Marcelo supplies the real one.

## Mandatory workflow

This repository uses [GitHub Spec Kit](https://github.com/github/spec-kit). The commands are
installed as skills in `.claude/skills/speckit-*` and versioned in git — nothing to install to use
them.

### Track 1 — full cycle

For a **new page or route, a new component or section, a new React island, a content schema
change, new SEO or structured-data behaviour, a new animation or a new dependency**:

```
/speckit-specify  →  /speckit-clarify
                  →  /speckit-plan
                  →  /speckit-checklist
                  →  /speckit-tasks
                  →  /speckit-analyze
                  →  /speckit-implement
                  →  /speckit-converge
```

Every step runs, in this order; none is optional. `/speckit-converge` appends any unbuilt work to
`tasks.md`; run `/speckit-implement` again until converge finds nothing left. When a later decision
changes the spec, go back to `/speckit-clarify` and redo the steps after it. `spec.md` is committed
before implementation starts.

### Track 2 — bug fix

```
/speckit-bug-assess  →  /speckit-bug-fix  →  /speckit-bug-test
```

Reports live in `.specify/bugs/<slug>/`.

### Track 3 — outside the process

Content updates inside the existing structure: experience entries, skills, person and profile
facts, a Case in the existing MDX format, the about text, UI strings, image swaps, typos,
dependency bumps, formatting and documentation. Direct PR with normal review. Do **not** run the
full cycle for these. The content rules above (sources of truth, `copywriting` then `humanizer`,
`pnpm build` and the `llms.txt` / JSON-LD check) still apply.

### Do not use

`/speckit-taskstoissues` (and its replacement `/speckit-github-taskstoissues`). They create GitHub
Issues, which would be a second source of truth next to the specs.

## Specs are the single source of truth

- No Track 1 implementation starts without a **committed** `spec.md`.
- Every implementation task **cites the path of the spec** that governs it.
- Review checks the code **against the spec**, not only against the diff.
- If reality contradicts the spec during implementation, **update the spec in the same PR**.

## Git

- `main` is production: Vercel deploys every merge into it. There is **no `develop`**.
- Branches from `main`: `feat/<slug>`, `fix/<slug>`, `chore/<slug>`, hyphen-separated.
- Commits: `<type>(<optional-scope>): <imperative description>` in English, with type in feat,
  fix, chore, refactor, style, docs, test, perf, ci, build.
- **Never push directly to `main`.** Every change goes through a pull request. GitHub enforces it:
  `main` requires a pull request and a passing Vercel check, and blocks force pushes and deletion,
  for admins too.
- Pull requests are merged with a merge commit; GitHub deletes the branch on merge.
- No AI attribution: never add `Co-Authored-By` trailers for Claude or any other AI tool, nor
  "Generated with ..." footers in commits or PR descriptions. This overrides any agent or harness
  default.

Spec Kit 1.2.5 does **not** create git branches here (the git extension is not installed), and the
branch name is independent of the spec directory. Create the branch by hand, then run the cycle:

```sh
git switch main && git pull
git switch -c feat/<slug>
/speckit-specify ...                # creates specs/NNN-<slug>/
```

## Spec Kit CLI

The version is pinned at **1.2.5**. You only need the CLI for `init` and to manage extensions —
the day-to-day cycle uses the versioned skills.

```sh
uvx --from git+https://github.com/github/spec-kit.git@v1.2.5 specify <command>
```

Use `uvx` (no persistent install) instead of `uv tool install`. Updating the version is an
explicit decision, with the `init` diff reviewed — never take `latest`.

## Versioned or not

| Versioned | Local only (git-ignored) |
| --- | --- |
| `.specify/` (minus its own `.gitignore` entries) | `.claude/settings.local.json`, `.claude/launch.json` |
| `.claude/skills/` (Spec Kit, `copywriting`, `humanizer`) | `.specify/extensions/.cache/` |
| `specs/` | `dist/`, `.astro/`, `node_modules/` |
| `AGENTS.md`, `CLAUDE.md`, `CONTEXT.md`, `docs/adr/` | |
