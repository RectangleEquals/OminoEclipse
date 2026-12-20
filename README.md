# Omino Eclipse

*The sun is going out. You have twenty-one days.*

Omino Eclipse is a polyomino city-management mini-RTS set on a dying world beneath an eclipsing black sun. Explore the land, choose where to found your city, fit oddly shaped buildings inside its walls, keep the light burning, and command your people against what rises in the dark.

> **Status:** early development, pre-prototype. Nothing here is playable yet.

## Highlights (planned)

- **Shape & place:** every building is a polyomino with RTS-style placement logic (add-ons, build-on-top upgrades, range requirements, wall and neighbour bonuses).
- **Light is labor:** a movable beacon of light decides what works; nights and eclipses change everything.
- **Command, not micro:** give orders (scout, guard, patrol, hunt, raid) and let units fight on their own.
- **HD-2D:** animated pixel art in a lit 3D world, with modern lighting, glow and bloom.
- **Gamepad and mouse/keyboard** as equal first-class inputs.
- **Modes:** a single-player campaign against AI rivals, roguelite expeditions, asynchronous PvPvE and live PvP.

## Technology

- **Engine:** [Godot 4.8](https://godotengine.org/) (.NET 10 / C#)
- **Simulation:** a deterministic, engine-agnostic C# core (fixed-point math, seeded randomness, fixed tick), shared by the game client, headless tools and tests
- **Data:** game content defined in versioned JSON with JSON Schema validation

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the repository layout and design principles.

## Building

Build instructions will arrive with the first code.

## Disclaimer

Development of this project is assisted by AI tools. All design direction, review and final decisions are human.

## License

Copyright © 2026 RectangleEquals. All rights reserved. See [LICENSE](LICENSE).
