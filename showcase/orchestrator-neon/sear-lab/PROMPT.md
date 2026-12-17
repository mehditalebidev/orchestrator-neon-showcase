# Build Sear & Rest (`sear-lab`)

Create a self-contained, single-file culinary physics and thermal cooking simulator inside `index.html` using a **Cast-Iron Modernist Kitchen Instrument** dark palette (`#191817` cast iron, `#232120` seasoned skillet, `#f3ece1` butcher bone ink, `#a39889` ash, `#e05a2b` ember copper, `#d64b5a` medium-rare rose, `#e2b44f` thermometer brass) with industrial sans and tabular monospace typography.

## Core Capabilities

1. **1D Implicit Finite-Difference Fourier Heat Equation PDE Solver (`∂T/∂t = α·∂²T/∂x²`)**:
   - Discretize protein thickness (`10–85 mm`) into 80 thermal slices solved via Backward-Euler tridiagonal elimination (`solveTridiagonal`).
   - Include cut-specific thermal properties (`ρ`, `c_p`, `k`, `α`, fat-cap dampening, marbling), moisture evaporation clamping around `100°C`, dry-oven evaporative wet-bulb cooling, porous Maillard crust kinetics (`>135°C`), surface Robin boundaries for **Cast-Iron Skillet**, **Oven Convection**, **Sous-Vide Water Bath**, and **Resting Air**, and irreversible peak-temperature tracking `T_peak(x)` for doneness and moisture purge.
   - Auto-tune cook duration / pull core temperature via binary search so post-heat **Carry-Over Heat** lands accurately on the user's target peak temperature, with an optional manual pull-temperature override.
   - Support 6 protein cuts (**Ribeye Steak**, **Wild Salmon Fillet**, **Thick Pork Chop**, **Chicken Breast**, **Duck Breast**, **Prime Standing Roast**) and 3 cooking methods (**Reverse Sear**, **Classic Pan-Sear** with configurable flip cadence, **Sous-Vide + Iron**).

2. **Live Cross-Section Stage & Side-by-Side Comparison (Canvas 2D)**:
   - Open directly into a pre-seeded **38mm Ribeye Reverse Sear vs Classic Pan-Sear** simulation scrubbed to peak perfection.
   - Render a color-mapped protein cross-section paired vertically with an instantaneous temperature depth profile `T(x, t)` and peak ghost curve `T_peak(x)`, plus an interactive pointer/touch depth thermometer probe.
   - Quantify **Edge-to-Edge Rose %**, **Gray Overcooked Band (mm)**, **Crust Maillard %**, **Moisture Loss %**, **Pull → Peak Temp**, and **Cook + Rest Time**, with timeline playback (`1x / 10x / 60x`), stage jump markers, and `°C / °F` unit toggle.

3. **Step-by-Step Kitchen Timer, Presets & Export**:
   - Sync a live step-by-step Cook & Flip Kitchen Timer to the active method's phases with synthesized Web Audio brass chimes and sear cues (initialized strictly inside direct user gesture handlers).
   - Persist custom presets in `localStorage` under `orchestrator-neon:sear-lab:*`, export copyable/printable Cook Cards, and share full recipe state via URL hash parameters.

## Technical Constraints

- Zero build step, zero external CDN links, zero `navigator.serviceWorker`, zero root-absolute `/...` paths, and zero leftover template placeholders.
- Compact top bar (`← mehditalebi.dev`, `Showcase`, `Sear & Rest`, Compare & `°C / °F` toggles) and discreet footer (`Built with Orchestrator (Neon) · mehditalebi.dev`).
- Clean responsive layout at `1440x900` desktop and `390x844` mobile with zero horizontal overflow and `@media (prefers-reduced-motion: reduce)` support.
