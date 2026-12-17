# Orchestrator (Neon) Showcase

Ten original, zero-build, English-language web applications, acoustic instruments, scientific explorables, and playable games built with **Orchestrator (Neon)** for [mehditalebi.dev](https://mehditalebi.dev/).

- **Live Showcase Index:** <https://mehditalebi.dev/showcase/orchestrator-neon/>
- **Portfolio Matrix & Gate Verification:** [ideas.md](./ideas.md)

## Projects (10 Distinct Domains · 10 Bespoke Visual Identities)

| # | Project | Domain | Format | Live URL |
|---:|---|---|---|---|
| 01 | [Vowel Compass](./showcase/orchestrator-neon/vowel-compass/) | Phonetics & Vocal Acoustics | Live instrument & speech lab | <https://mehditalebi.dev/showcase/orchestrator-neon/vowel-compass/> |
| 02 | [Welte Roll](./showcase/orchestrator-neon/piano-roll/) | Music & Mechanical Craft | Local MIDI studio & instrument | <https://mehditalebi.dev/showcase/orchestrator-neon/piano-roll/> |
| 03 | [Ridge Print](./showcase/orchestrator-neon/ridge-print/) | Outdoor Cartography & Topography | Local GPX/KML poster studio | <https://mehditalebi.dev/showcase/orchestrator-neon/ridge-print/> |
| 04 | [Terra Pulse](./showcase/orchestrator-neon/wild-earth/) | Earth Observation & Natural Hazards | Live NASA EONET globe & atlas | <https://mehditalebi.dev/showcase/orchestrator-neon/wild-earth/> |
| 05 | [Truss Craft](./showcase/orchestrator-neon/truss-craft/) | Structural Engineering & Civil Mechanics | Playable 2D FEM physics game | <https://mehditalebi.dev/showcase/orchestrator-neon/truss-craft/> |
| 06 | [Tacking Bay](./showcase/orchestrator-neon/tacking-bay/) | Maritime Sailing & Aerodynamics | Playable real-time sailing game | <https://mehditalebi.dev/showcase/orchestrator-neon/tacking-bay/> |
| 07 | [Mycelium](./showcase/orchestrator-neon/mycelium-net/) | Forest Ecology & Network Optimization | Playable network strategy game | <https://mehditalebi.dev/showcase/orchestrator-neon/mycelium-net/> |
| 08 | [Poincaré Atelier](./showcase/orchestrator-neon/poincare-atelier/) | Hyperbolic Geometry & Mathematical Art | Interactive math drawing studio | <https://mehditalebi.dev/showcase/orchestrator-neon/poincare-atelier/> |
| 09 | [Crease Atlas](./showcase/orchestrator-neon/crease-atlas/) | Origami & Computational Paper Engineering | Interactive 3D WebGL folding lab | <https://mehditalebi.dev/showcase/orchestrator-neon/crease-atlas/> |
| 10 | [Sear & Rest](./showcase/orchestrator-neon/sear-lab/) | Culinary Physics & Heat Transfer | Interactive 1D heat PDE lab | <https://mehditalebi.dev/showcase/orchestrator-neon/sear-lab/> |

## Running Locally

Serve from the repository root over HTTP so `/showcase/orchestrator-neon/{slug}/` subpath routing and Web Audio / `getUserMedia` secure-context features match production:

```bash
python3 -m http.server 8790 --bind 127.0.0.1
```

Then open <http://127.0.0.1:8790/showcase/orchestrator-neon/>.

## Deploying

```bash
npx wrangler deploy
```

## License

MIT License — Copyright (c) 2026 Mehdi Talebi.
