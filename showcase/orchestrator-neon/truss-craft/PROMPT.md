# Build Prompt — Truss Craft (`truss-craft`)

Build a single-file, zero-build HTML/CSS/JS playable structural engineering puzzle game and 2D finite-element bridge lab set on a Deep Prussian blueprint drafting table.

## Visual & Shell Requirements
- **Palette:** Vintage Civil Engineering Blueprint — blueprint indigo `#0e2240` / `#08162c`, drafting grid `#17335c`, chalk-white lines `#eef5ff`, muted cyan-slate `#8fb2d9`, tension cyan `#4cc9ff`, compression crimson `#ff4d5a`, fracture amber `#ff9f1c`, and brass divider gold `#e9b949`.
- **Typography:** Technical geometric sans UI paired with crisp `tabular-nums` monospace (`ui-monospace, Menlo, monospace`) for kN axial forces, utilization `%`, `$` cost, and `mm` deflections.
- **Navigation Shell:** Compact top bar (`← mehditalebi.dev`, `Showcase`, `Truss Craft`, level/budget readout, SFX toggle, shortcuts guide) and discreet footer (`Built with Orchestrator (Neon) · mehditalebi.dev`).

## Structural Mechanics & Gameplay
1. **Real 2D Direct Stiffness FEM Solver (`K·u = F`):**
   - Assemble the global stiffness matrix `K` and nodal force vector `F` (self-weight + dynamic axle loads), enforce pin boundary conditions, and solve via scaled partial-pivoting Gaussian elimination with mechanism/singularity and disconnected-component detection.
   - Materials:
     - **Road Deck** (`$160/m`): Continuous driving surface required across the span.
     - **Timber** (`$75/m`): Lightweight, economical truss member with moderate yield and Euler buckling limits (`P_cr = min(Cmax, EI / L^2)`).
     - **Steel Beam** (`$185/m`): High tension/compression stiffness and buckling resistance for primary arches, towers, and heavy spans.
     - **Tension Cable** (`$50/m`): Tension-only wire rope handled via active-set iteration — carries `0 kN` and visibly slackens with a catenary curve under compression.
2. **Rolling Multi-Axle Vehicle Simulation:**
   - **Test Load** drives a 2-, 3-, or 4-axle vehicle smoothly across connected Road Deck segments, projecting live axle point loads onto adjacent deck joints, solving `K·u = F` per frame, exaggerating deformed truss geometry against a dashed phantom wireframe, lighting members from cyan tension to crimson compression to amber fracture, snapping any member exceeding `100%` utilization, and triggering dynamic collapse physics if unstable.
3. **8 Escalating Valleys + Free Sandbox:**
   - Opens immediately in **Level 1 (`TC-01 · First Span`)** pre-seeded with a partial Howe truss and pulsing brass ghost struts so the mechanics are clear in seconds.
   - Progresses through wider spans, center piers, double-height gorges, cable-stayed valleys, deep canyon steel arches, double-pier freight trains, and low-budget master spans, plus a configurable **Free Sandbox** (`TC-SB`).
   - Includes budget targets with 1–3 star efficiency ratings persisted to `localStorage` (`orchestrator-neon:truss-craft:best`), PASS / COLLAPSED result modal, Undo / Redo, Reset, desktop + touch drag/tap-two-node drafting controls, keyboard shortcuts (`1–4`, `E`, `I`, `Space`, `Z`, `Y`, `R`), post-gesture Web Audio SFX (drafting snap, high-stress steel creak, fracture snap, collapse thud, victory brass chord), shareable `#bp=...` URLs, and vector `.svg` blueprint export.
