# Getting started with Flappin UFO

Flappin UFO is a Flappy Bird style web game where you pilot a UFO through fields of asteroids. The game has no public deployment, so you run it from source.

## Install and run

Needs Node.js and yarn.

```bash
git clone https://github.com/nirholas/flappin-ufo.git
cd flappin-ufo
yarn
yarn dev
```

Open the local URL Vite prints. Press and hold with the mouse or a finger to thrust up, release to fall.

## Commands

| Command | Runs |
|---|---|
| `yarn dev` | `vite` |
| `yarn build` | `tsc -b && vite build` (static site in `dist/`) |
| `yarn preview` | `vite preview` |
| `yarn lint` | `eslint . --report-unused-disable-directives --max-warnings 0` |
| `yarn test` | `vitest run` |

## Optional: global leaderboard

Without any setup, scores and the ghost run are kept in `localStorage`. To share a leaderboard, copy `.env.example` to `.env.local`, set the Upstash Redis variables, and deploy the `api/` folder to a Node serverless host. See the [README](https://github.com/nirholas/flappin-ufo#leaderboard).

## Next steps

- [Examples](./examples.md) shows the common commands.
- The [README](https://github.com/nirholas/flappin-ufo#readme) is the complete reference.
- Found a problem? [Open an issue](https://github.com/nirholas/flappin-ufo/issues).
