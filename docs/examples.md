# Flappin UFO examples

Commands taken from the [README](https://github.com/nirholas/flappin-ufo#readme).

## Run the game locally

```bash
yarn
yarn dev
```

## Build a static copy

```bash
yarn build
yarn preview
```

`yarn build` writes a static site to `dist/` that any static host can serve.

## Point a dev client at a deployed leaderboard API

```bash
VITE_LEADERBOARD_API=https://your-host.example/api yarn dev
```

## Run the checks

```bash
yarn lint
yarn test
```
