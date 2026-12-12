# mjr-portfolio

Personal portfolio of [Marcelo Junior](https://www.marcelojunior.dev), software engineer based in
São Paulo, Brazil.

**Live:** [www.marcelojunior.dev](https://www.marcelojunior.dev) · English version at
[/en/](https://www.marcelojunior.dev/en/)

The site presents Marcelo's projects as written case studies, his professional experience and how
to reach him. It is statically rendered, bilingual (Brazilian Portuguese and English) and built to
be found and cited correctly by search engines and AI assistants, not only read by people.

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Scripts](#scripts)
- [Project structure](#project-structure)
- [Routes](#routes)
- [Updating content](#updating-content)
- [SEO and machine-readable data](#seo-and-machine-readable-data)
- [Design and motion](#design-and-motion)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [Documentation](#documentation)
- [License](#license)

## Features

- **Bilingual by route.** Portuguese is served at the root, English under `/en/`. URL segments are
  translated (`/projetos` and `/en/projects`), project slugs are not. Every page links to its twin
  with `hreflang`.
- **Case pages.** Each project has its own page with an overview, technical decisions and what each
  one cost, results and lessons, and a gallery, written in MDX for both languages.
- **Locale parity enforced at build time.** A project that exists in one language and not in the
  other fails the build.
- **Static first.** Pages are plain HTML. React runs in only two small islands: the custom cursor
  and the theme toggle.
- **Light and dark themes.** The device preference is used on the first visit; the visitor's choice
  is kept in a cookie and applied before the first paint.
- **Machine-readable.** `llms.txt`, JSON-LD (`Person` on every page, plus a case schema on project
  pages), a localised sitemap and `robots.txt` are generated from the same sources as the pages.
- **Measured.** Vercel Web Analytics and Speed Insights.

## Tech stack

| Area | Choice |
| --- | --- |
| Framework | [Astro 7](https://astro.build), static output |
| Interactive islands | React 19 (`@astrojs/react`) |
| Content | MDX content collections (`@astrojs/mdx`), validated with Zod schemas |
| Styling | Tailwind CSS v4 through `@tailwindcss/vite`, scoped `<style>` blocks, CSS design tokens |
| Language | TypeScript 6 (strict) |
| Images | Astro image pipeline with `sharp` |
| Icons | `simple-icons` |
| SEO | `@astrojs/sitemap`, generated `robots.txt` and `llms.txt`, JSON-LD |
| Hosting | Vercel, with `@vercel/analytics` and `@vercel/speed-insights` |
| Package manager | pnpm 10 |

TypeScript is pinned to 6.x on purpose: `astro check` relies on an API that TypeScript 7 does not
expose yet.

## Getting started

### Prerequisites

- Node.js **22.12 or newer** (required by Astro 7)
- pnpm **10.28** (the version is pinned in `package.json`; `corepack enable` installs it)

### Run locally

```bash
git clone https://github.com/marcelojjunior/mjr-portfolio.git
cd mjr-portfolio
pnpm install
pnpm dev
```

The dev server runs at <http://localhost:4321>. No environment variables are needed.

## Scripts

| Command | What it does |
| --- | --- |
| `pnpm dev` | Starts the dev server with hot reload |
| `pnpm build` | Type-checks with `astro check`, then builds the static site to `dist/` |
| `pnpm preview` | Serves the built `dist/` locally |
| `pnpm astro <command>` | Runs any Astro CLI command |

`pnpm build` must pass before any commit.

## Project structure

```
.
├── .claude/skills/        Spec Kit, copywriting and humanizer skills (versioned)
├── .specify/              Spec Kit setup and the project constitution
├── docs/adr/              Architecture decision records
├── public/                Static files served as is (favicons, Open Graph image, project media)
├── src/
│   ├── assets/            Images processed by Astro (portrait, project screenshots)
│   ├── components/        Astro components; React only under islands/
│   │   └── islands/       Cursor.tsx, ThemeToggle.tsx
│   ├── config/
│   │   ├── site.ts        Canonical URL, locales, URL segments, person data, project order
│   │   ├── experience.ts  Professional experience, newest first
│   │   ├── skills.ts      Skill groups shown on the about page
│   │   └── stack.ts       Technologies shown in the home marquee
│   ├── content/
│   │   ├── projects/      One MDX case per project per locale (pt/, en/)
│   │   └── pages/         Standalone pages (about), per locale
│   ├── content.config.ts  Content collection schemas
│   ├── i18n/ui.ts         UI strings in both languages
│   ├── layouts/           BaseLayout: metadata, hreflang, JSON-LD, theme, analytics
│   ├── lib/               Localised paths, content queries, icons, structured data
│   ├── pages/             Thin route wrappers, mirrored per locale, plus robots.txt and llms.txt
│   └── styles/global.css  Design tokens: the only place a colour is defined
├── AGENTS.md              Full guide for contributors and AI agents
├── CLAUDE.md              Short summary of AGENTS.md
├── CONTEXT.md             Domain vocabulary (Project, Case, Experience, Locale...)
├── astro.config.mjs       Astro, i18n, integrations
└── vercel.json            Long-lived cache headers for built assets
```

## Routes

| Page | Portuguese | English |
| --- | --- | --- |
| Home | `/` | `/en/` |
| Project listing | `/projetos` | `/en/projects` |
| Case | `/projetos/[slug]` | `/en/projects/[slug]` |
| About | `/sobre` | `/en/about` |
| Not found | `/404` | |
| Generated | `/robots.txt`, `/llms.txt`, `/sitemap-index.xml` | |

The canonical host is `https://www.marcelojunior.dev`. The apex domain and the `vercel.app` address
redirect to it in Vercel's domain settings.

## Updating content

Every fact lives in one place, and the pages, `llms.txt` and JSON-LD read from it. Change the
source, never a generated output.

| To change | Edit |
| --- | --- |
| Name, e-mail, city, GitHub, LinkedIn, job title | `PERSON` and `JOB_TITLE` in `src/config/site.ts` |
| Education, languages, years of experience | `PROFILE` in `src/config/site.ts` |
| Professional experience | `src/config/experience.ts` (newest first) |
| Skills on the about page | `src/config/skills.ts` |
| Technologies in the home marquee | `src/config/stack.ts` |
| Interface text | `src/i18n/ui.ts`, both languages |
| About page text | `src/content/pages/pt/about.mdx` and `src/content/pages/en/about.mdx` |

Some prose repeats these facts by hand (the about text, the home hero and the home meta
description). Update it in the same change.

### Adding a project

1. Create `src/content/projects/pt/<slug>.mdx` and `src/content/projects/en/<slug>.mdx` with the
   same slug. The frontmatter schema is in `src/content.config.ts`; every image needs `alt`.
2. Keep the three body sections every case uses, in this order: Overview, Technical decisions,
   Results and lessons. See `src/content/CLAUDE.md`.
3. Add the slug to `PROJECT_ORDER` in `src/config/site.ts`. A project not listed there is not
   rendered, even if its MDX exists.
4. Never invent a metric or outcome. An unknown number stays marked `placeholder: true`.

After any content change, run `pnpm build` and check `dist/llms.txt` and the JSON-LD block in
`dist/sobre/index.html`.

## SEO and machine-readable data

- Each page sets its own title, description, canonical URL and `hreflang` pair through
  `BaseLayout`.
- JSON-LD builders live in `src/lib/jsonld.ts`.
- `src/pages/llms.txt.ts` and `src/pages/robots.txt.ts` are endpoints, so they always match the
  build.
- The sitemap is generated by `@astrojs/sitemap` with the locale map from `astro.config.mjs`.
- Content is visible without JavaScript and without scrolling: there are no scroll-triggered
  reveals hiding text from crawlers.

## Design and motion

- Colours, fonts, durations and easings are tokens in `src/styles/global.css`. A literal colour in
  a component is treated as a bug, because it breaks one of the two themes.
- The site uses four motion behaviours and no more: the cursor, the card hover, the timeline
  progress and the page transitions.
- Every animation stops under `prefers-reduced-motion: reduce`, leaving the final state visible.
  Decorative elements also disappear on touch devices.

## Deployment

The site is deployed on [Vercel](https://vercel.com).

- `main` is production. Every merge into `main` is deployed to
  [www.marcelojunior.dev](https://www.marcelojunior.dev).
- Every pull request gets a Vercel preview deployment and a status check.
- There is no `develop` branch.

## Contributing

Changes arrive only through pull requests. `main` is protected: direct pushes, force pushes and
branch deletion are blocked.

1. Branch from an up-to-date `main`: `feat/<slug>`, `fix/<slug>` or `chore/<slug>`.
2. Pick the track:
   - **New page, component, island, schema change, SEO behaviour, animation or dependency:** the
     full [Spec Kit](https://github.com/github/spec-kit) cycle, `/speckit-specify` →
     `/speckit-clarify` → `/speckit-plan` → `/speckit-checklist` → `/speckit-tasks` →
     `/speckit-analyze` → `/speckit-implement` → `/speckit-converge`, with `spec.md` committed
     first.
   - **Bug:** `/speckit-bug-assess` → `/speckit-bug-fix` → `/speckit-bug-test`.
   - **Content update, typo, image swap or dependency bump:** a direct pull request.
3. Write commits as `<type>(<optional-scope>): <imperative description>`, in English.
4. Run `pnpm build` and say in the pull request what you verified and how.
5. Pull requests are merged with a merge commit; the branch is deleted after the merge.

The rules are in [`.specify/memory/constitution.md`](.specify/memory/constitution.md), which wins
any conflict, and in [`AGENTS.md`](AGENTS.md). Spec Kit is pinned at 1.2.5.

**Language:** everything in the repository is written in English. Portuguese appears only in
visitor-facing content (`src/content/**/pt/` and the `pt` half of `src/i18n/ui.ts`).

## Documentation

- [`AGENTS.md`](AGENTS.md): stack, architecture rules, routes, SEO requirements and workflow
- [`CONTEXT.md`](CONTEXT.md): domain vocabulary
- [`src/content/CLAUDE.md`](src/content/CLAUDE.md): how to write a case
- [`src/components/CLAUDE.md`](src/components/CLAUDE.md): Astro or React, styling, motion
- [`docs/adr/`](docs/adr/): why the architecture is the way it is
  - [0001: Astro with React islands, replacing the Vite SPA](docs/adr/0001-astro-with-react-islands.md)
  - [0002: Bilingual content as per-locale MDX, with translated URL segments](docs/adr/0002-bilingual-content-and-url-strategy.md)

## License

This repository has no open-source license. The code, text and images belong to Marcelo Junior;
ask before reusing them.

**Contact:** [LinkedIn](https://www.linkedin.com/in/marcelojjunior) ·
[GitHub](https://github.com/marcelojjunior) · [www.marcelojunior.dev](https://www.marcelojunior.dev)
