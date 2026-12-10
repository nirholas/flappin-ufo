# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

A Flappy Bird style web game where you pilot a UFO through fields of asteroids. Levels get longer and tighter as you progress.

- Project page: https://nirholas.github.io/flappin-ufo/ (served from `docs/` on GitHub Pages; the game itself has no public deployment)
- Source: https://github.com/nirholas/flappin-ufo
- Primary language: TypeScript
- License: proprietary, all rights reserved (see the LICENSE file). Do not copy code out of this repository into other projects.

## Repository layout

- `src/App.tsx`: wiring: refs, rAF tick, phase-driven side effects, recording and ghost
- `src/game/`: `state.ts` (pure reducer for the phase machine), `pillars.ts` (pillar count is `5 + 2 x level`, plus height generation), `recording.ts` (input-edge recording and replay), each with a `*.test.ts` beside it
- `src/lib/leaderboard.ts`: leaderboard client; `localStorage` in dev, `/api` in production builds, falling back to `localStorage` on failure
- `src/components/`: screens and sprites (`TitleScreen`, `GameOverScreen`, `Pillars`, `Player`, `Ghost`, `Leaderboard` and others)
- `api/`: Vercel-style Node functions (`leaderboard.ts`, `ghost.ts`, `runs.ts`) backed by Upstash Redis through `_kv.ts`; type-checked with `tsconfig.api.json`
- `public/`: favicon, manifest, cover image
- `docs/`: the GitHub Pages project page (`index.html`, `cover-photo.png`, `sitemap.xml`) and two short guides. Pages serves this folder, so keep its head tags (canonical, Open Graph, JSON-LD) accurate
- root `index.html`: the Vite entry for the game, not a public page

## Setup

```bash
yarn install
```

## Commands

| Task | Command |
|---|---|
| dev | `yarn run dev` |
| build | `yarn run build` |
| test | `yarn test` |
| lint | `yarn run lint` |

Run the test and lint commands above before you consider a change finished. If a command fails on code you did not touch, say so in your report instead of silently skipping it.

## Conventions

- Input is pointer events only (`pointerdown` and `pointerup` in `App.tsx`). There is no keyboard control; do not document one unless you add it.
- Env vars for the API are `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` (or `KV_REST_API_URL` and `KV_REST_API_TOKEN`); `VITE_LEADERBOARD_API` points a dev client at a deployed API. See `.env.example`.
- Do not edit `.github/workflows/`.
- `.env` files are gitignored; never commit credentials, and read configuration from environment variables.
- Commit messages follow Conventional Commits (`type(scope): summary`), matching the existing history.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/flappin-ufo/issues
- Questions and ideas: https://github.com/nirholas/flappin-ufo/discussions
- Security issues: report privately at https://github.com/nirholas/flappin-ufo/security/advisories/new, never in a public issue.
