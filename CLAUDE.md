# liamday-site

Liam's portfolio and case-study site, live at https://www.liamday.co.uk. Astro 6 with React 19 islands, Tailwind CSS v4 and GSAP, deployed to GitHub Pages. The repo is **public**.

The shared process standard (the `process` skill in agent-tooling) governs issues, labels, milestones, docs and the friction log. This file only adds what is specific to this site.

## Build and check

- `npm install`, then `npm run dev` (http://localhost:4321; `.claude/launch.json` has `dev` and `preview`).
- `npm run build` must pass before a PR: it is the only check (there is no test suite). Preview the built site with `npm run preview` and look at the pages you changed, in both light and dark themes.
- Storybook: `npm run storybook`. The component library bundle for design-sync: `npm run build:lib`.

## Rules for every change

- **Never push to `main`.** A push to `main` deploys the live site (`.github/workflows/deploy.yml`). Work on a branch and open a pull request, ready for review; Liam merges.
- **Public repo.** Nothing private goes in code, content, issues or PRs: no personal contact details beyond what the site already shows, no secrets, no client-confidential detail.
- **Peaking legal pages.** `src/pages/peaking/privacy.md` and `support.md` are linked from the App Store listing. Change them only when asked, and keep them true to what the Peaking app does.
- **Rallying legal pages.** `src/pages/rallying/privacy.md` and `support.md` are linked from Rallying's App Store listing and its Settings, About screen. The source of truth is `AppStore/Site/` in the Rallying repo: change them there first, then here, and only when asked.
- **Design tokens.** Use only the colour families and idioms in `.design-sync/conventions.md`. Both themes must work (`[data-theme]`), and motion honours `prefers-reduced-motion`.
- **Components.** A changed or new component in `src/components/ui/` gets its Storybook story updated in the same PR. Before a design-sync, read `.design-sync/NOTES.md`.
- **Islands.** Content pages stay static HTML; interactive React ships only through `client:*` islands.
- **Docs move with code.** Update the doc for the area in the same PR.
- **Writing:** British English, no em dashes, in content, issues, PRs and comments.

## Issues

Follow the `process` skill: type, area, milestone; state only when true; `## Problem` / `## Done when` bodies.

- **Type:** `bug`, `feature`, `tech-debt`.
- **Area (one or two):** `design` (visual, UX, components, motion, accessibility), `content` (posts, project updates, case studies, CV data, Peaking pages), `platform` (build, deploy, performance, SEO, Storybook and design-sync).
- **State:** `needs-liam` (first body line starts `Decide:`, `Device QA:` or `Visual QA:`), `blocked`, `urgent`.
- **Milestones:** `Later` only. The site deploys continuously and has no releases.

## Where everything lives

| Path | What |
| --- | --- |
| `src/pages/` | Routes: home, `projects/`, `posts/`, `peaking/`, `defence/`, `style-guide`, `feed.xml` |
| `src/content/` | Case studies (`projects/*.mdx`), posts, and per-project `updates/`, typed in `src/content.config.ts` |
| `src/components/ui/` | The React component library, with Storybook stories |
| `src/components/diagrams/` | Inline architecture SVGs |
| `src/data/` | `cv.yml`, `app_projects.yml`, `site.ts` and other typed data |
| `src/styles/global.css` | Tailwind v4 `@theme` tokens; light and dark via `[data-theme]` |
| `.design-sync/` | Design-sync config, conventions and notes (written by the design-sync tooling) |
| `docs/INDEX.md` | Every doc in the repo, including the [process decision](docs/decisions/2026-12-03-claude-native-process.md) |
