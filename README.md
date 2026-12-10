# Flappin UFO

Flappin UFO is a Flappy Bird style web game, built with React and TypeScript, where you pilot a UFO through fields of asteroids. Levels get longer and tighter as you progress, and a ghost UFO replays the best run so you can race it.

![Flappin UFO cover art](public/cover-photo.png)

The source license reserves all rights (see [LICENSE](LICENSE)), so this is a public repository, not open source software.

## Quick start

Needs Node.js and yarn.

```bash
git clone https://github.com/nirholas/flappin-ufo.git
cd flappin-ufo
yarn
yarn dev
```

Then open the local URL Vite prints.

## Hosting

There is currently no public deployment. The previous `flappin-ufo.vercel.app` host is offline, so the source in this repository is the canonical location while the game is being migrated to new hosting. A short project page lives at <https://nirholas.github.io/flappin-ufo/>.

`yarn build` emits a fully static site to `dist/`, which any static host or CDN can serve. The leaderboard in [api/](api/) is the only part that needs a serverless runtime; without it the game still runs and falls back to a `localStorage` leaderboard.

## Tech

React 19 + TypeScript 5.7, Vite 7, Tailwind CSS 4, ESLint 9 (flat config), Vitest.

## Scripts

- `yarn dev`: start the Vite dev server
- `yarn build`: type-check and build for production
- `yarn preview`: preview the production build
- `yarn lint`: run ESLint
- `yarn test`: run the Vitest suite once
- `yarn test:watch`: run Vitest in watch mode

## How to play

Press and hold (mouse button or touch) to thrust upward; release to fall. The game listens for pointer input only, so there is no keyboard control. Avoid the asteroids and reach the end of each level. Each cleared pillar adds to your score; clearing them all advances to the next level. Level 1 has 7 pillars and every level adds 2 more.

A ghost UFO of the current top run replays alongside you so you can race against the best.

## Leaderboard

In dev, the leaderboard and ghost are stored in `localStorage` with zero setup. In production builds (and any build run with the right env vars) the same UI talks to a small serverless API backed by Upstash Redis, and falls back to `localStorage` if a call fails.

To enable the global leaderboard:

1. Create an Upstash Redis database (or a Vercel KV store, which is Upstash under the hood).
2. Copy [.env.example](.env.example) to `.env.local` and fill in `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` (or the equivalent `KV_REST_API_*` pair).
3. Deploy the [api/](api/) directory to any host that runs Node serverless functions (the handlers use the `@vercel/node` request types), and serve `dist/` as the static site alongside it.

The API surface:

- `GET /api/leaderboard?limit=N`: top N runs (no recording payload)
- `GET /api/ghost`: top run including its recording (used to render the ghost)
- `POST /api/runs`: submit `{ name, score, level, recording }`

## Project layout

- [src/App.tsx](src/App.tsx): wiring: refs, rAF tick, phase-driven side effects, recording, ghost
- [src/game/state.ts](src/game/state.ts): phase state machine (`title`, `idle`, `playing`, `crashing`, `levelEnding` and more) as a pure reducer
- [src/game/pillars.ts](src/game/pillars.ts): pillar count and height generation per level
- [src/game/recording.ts](src/game/recording.ts): compact event-edge recording and replay lookup
- [src/lib/leaderboard.ts](src/lib/leaderboard.ts): leaderboard client (localStorage in dev, fetch in prod, with fallback)
- [src/components/](src/components/): `TitleScreen`, `GameOverScreen`, `LevelUpOverlay`, `Pillars`, `Player`, `GameplayBackground`, `Ghost`, `Leaderboard`, `NameInput`
- [src/useRequestAnimationFrame.ts](src/useRequestAnimationFrame.ts): rAF hook driving the per-frame check
- [src/AnimatedBackground.tsx](src/AnimatedBackground.tsx): title and game-over backdrop
- [src/images/](src/images/): sprites (alien, asteroid, flame, starfield)
- [public/](public/): favicon, PWA manifest, social cover image
- [api/](api/): Node serverless functions for the leaderboard, backed by Upstash Redis
- [docs/](docs/): the project page served on GitHub Pages, plus getting-started and examples
- [.github/workflows/ci.yml](.github/workflows/ci.yml): lint, test and build on every push and PR

## FAQ

### What is Flappin UFO?

A Flappy Bird style browser game written in React 19 and TypeScript. You steer a UFO through pillars of asteroids, and each level has more pillars than the last.

### Can I play it online?

Not right now. The earlier Vercel deployment is offline. Run it yourself with `yarn dev`, or build a static copy with `yarn build` and serve `dist/`.

### How do I control the UFO?

Press and hold with a mouse or finger to thrust up, and release to fall. Only pointer events are handled, so keyboard keys do nothing.

### Does it need a backend?

No. Without the API, scores and the ghost run are kept in your browser's `localStorage`. The Upstash Redis API in `api/` is only needed for a shared global leaderboard.

### How do I turn on the global leaderboard?

Set `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` (or `KV_REST_API_URL` and `KV_REST_API_TOKEN`), deploy `api/` to a Node serverless host, and serve the built site next to it. In dev, set `VITE_LEADERBOARD_API` to point the client at a deployed API.

### How many pillars are in each level?

`5 + 2 x level`, so 7 in level 1, 9 in level 2, and so on (`pillarCount` in `src/game/pillars.ts`).

### What is the ghost UFO?

A recording of the current top run, stored as compact input edges, that replays next to you so you can race it.

### Can I reuse the code?

Check [LICENSE](LICENSE) first. It reserves all rights, so you need permission from the author.

### How do I run the tests?

`yarn test` runs the Vitest suite once; `yarn lint` runs ESLint and `yarn build` type-checks.

## Documentation

- [Project page](https://nirholas.github.io/flappin-ufo/)
- [Getting started](docs/getting-started.md) covers install and first run.
- [Examples](docs/examples.md) has copy-paste snippets.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/flappin-ufo&type=Date)](https://www.star-history.com/#nirholas/flappin-ufo&Date)

<!-- three.ws:growth -->
## Support the project

If flappin-ufo saves you time, **[star it on GitHub](https://github.com/nirholas/flappin-ufo)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=flappin-ufo%3A%20A%20Flappy%20Bird-style%20web%20game%20where%20you%20pilot%20a%20UFO%20through%20fields%20of%20asteroids&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fflappin-ufo) · [Share on Bluesky](https://bsky.app/intent/compose?text=flappin-ufo%3A%20A%20Flappy%20Bird-style%20web%20game%20where%20you%20pilot%20a%20UFO%20through%20fields%20of%20asteroids%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fflappin-ufo) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fflappin-ufo) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fflappin-ufo&t=flappin-ufo%3A%20A%20Flappy%20Bird-style%20web%20game%20where%20you%20pilot%20a%20UFO%20through%20fields%20of%20asteroids) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fflappin-ufo&title=flappin-ufo%3A%20A%20Flappy%20Bird-style%20web%20game%20where%20you%20pilot%20a%20UFO%20through%20fields%20of%20asteroids)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/flappin-ufo` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/flappin-ufo/issues) or [start a discussion](https://github.com/nirholas/flappin-ufo/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/flappin-ufo)](https://github.com/nirholas/flappin-ufo/graphs/contributors)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
