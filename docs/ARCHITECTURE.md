# Architecture

This document describes how the Omino Eclipse repository is organised and the principles the code follows. Folders are created as content arrives, so some of the layout below is still planned.

## Principles

| Principle | Meaning |
|---|---|
| **Simulation first** | All gameplay rules live in a deterministic simulation that never references the engine. The client sends commands and renders state. |
| **Determinism** | Fixed-point math, seeded random streams, a fixed tick, and stable iteration order. The same seed and commands always produce the same game, which enables replays, lockstep multiplayer and reproducible bug reports. |
| **Data-driven** | Every tunable number lives in versioned content data validated against schemas, never in code. |
| **Text over binary** | Scenes, resources and data are text so changes can be reviewed. Large binary assets go through Git LFS. |
| **Small, single-purpose modules** | Each project and folder has one responsibility; dead code and stale files are removed. |

## Layout

```text
.
├─ docs/            public documentation
├─ src/
│  ├─ Omino.Sim/            deterministic simulation (no engine references)
│  ├─ Omino.Sim.Analyzers/  compile-time determinism checks (e.g. no floating point in the simulation)
│  ├─ Omino.Content/        content schemas and loader
│  └─ Omino.Tools/          command-line tools: content validator, balance runner, replay checker
├─ tests/           simulation unit tests and golden replays
├─ content/         game data (JSON) and its schemas
├─ client/          Godot 4.8 .NET project: presentation, input, UI, audio, effects
│  └─ assets/       exported sprites, models and textures (Git LFS)
├─ art/             source art (Git LFS): sprite sources, 3D sources, palettes
└─ tools/           asset export and validation scripts
```

## Data Flow

```mermaid
flowchart LR
    Content["content/ (JSON)"] --> Sim["Omino.Sim"]
    Input["client input<br/>(gamepad / mouse & keyboard)"] --> Commands["commands"] --> Sim
    Sim --> State["read-only state"] --> View["client views & UI"]
    Sim --> Headless["headless hosts:<br/>tests · balance runs · replay validation"]
```

## Conventions

- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`, `build:`, `ci:`).
- **Branches:** short-lived feature branches merged into `main` through pull requests.
- **Versions:** SemVer (`0.MINOR.PATCH` until 1.0); content carries its own `contentVersion`.
- **Assets:** exported by script from their sources in `art/`, never by hand.
