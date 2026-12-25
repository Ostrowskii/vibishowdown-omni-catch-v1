# VibiShowdown

A turn-based multiplayer battle game for the browser, written in TypeScript. Each player leads a team of monsters and tries to predict the opponent's next move.

[Technical notes in Portuguese](README.pt-BR.md)

## How it is built

- **Deterministic engine:** both clients calculate the battle on their own and must reach the same result. Battle state uses only integers, to avoid differences between machines.
- **Multiplayer:** players' actions are synchronized with the `vibinet` library.
- **Automated checks:** the engine, stats, lobby and game data each have their own test script.

| Path | What it does |
| --- | --- |
| `src/engine.ts` | Battle rules |
| `src/int_math.ts` | Integer math helpers |
| `src/data/` | Monsters, moves and passives |
| `src/client.ts` | Network connection |
| `vibishowdown/index.ts` | Interface |

## Run locally

```bash
npm install
npm run dev
```

Then open http://localhost:8080.

## Tests

```bash
npm run check:engine
npm run check:stats
npm run check:lobby
npm run check:integrity
```

With contributions from [Leon-nis](https://github.com/Leon-nis).
