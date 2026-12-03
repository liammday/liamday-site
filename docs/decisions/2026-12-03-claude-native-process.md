# Adopt the shared process standard

**Date:** 2026-12-03

## Decision

liamday-site follows the shared process standard (the `process` skill in agent-tooling):

- Repo docs are canonical: `docs/guides/` and `docs/decisions/`, indexed by `docs/INDEX.md`.
- The GitHub wiki is retired. Its one page now lives in `docs/guides/` and its Home page points here.
- A short `CLAUDE.md` holds what agents need in every session.
- Issues use the standard labels (type, three areas, state) and `Later` as the only milestone, because the site deploys continuously and has no releases.

## Why

- Cloud sessions cannot read the wiki.
- Agents work in this repo but had no instructions file, so rules such as "a push to `main` deploys the live site" lived only in the README.

## What it replaces

- The `wiki-migrate` policy of moving narrative docs into the wiki.
- GitHub's default labels and the `epic` and `codex` labels.
