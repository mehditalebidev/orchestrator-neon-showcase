# Crease Atlas — Build Prompt

Build a zero-build, single-file static web application (`index.html`) for **Crease Atlas**, an interactive 3D origami and computational paper engineering laboratory themed around Japanese washi paper craft and bookbinding.

## Architecture & Aesthetic
- Self-contained single `index.html` with inline CSS, JavaScript, and SVG (no external CDNs, fonts, or scripts).
- Tactile Japanese washi & bookbinding palette: washi ivory `#f3eee5`, cotton mat `#e9e2d4`, aizome indigo `#1f3b6e` / `#284a82`, mountain persimmon `#d44d2a`, valley slate-teal `#2a7b88`, ink charcoal `#1c1e22`, sage emerald `#2d7a4f`, and crimson `#b83232`.
- Compact ~44px header (`← mehditalebi.dev`, `Showcase`, `Crease Atlas`, live Maekawa/Kawasaki status pill, gesture-gated paper audio toggle) and discreet footer (`Built with Orchestrator (Neon) · mehditalebi.dev`).

## Core Capabilities
1. **Real-Time 3D WebGL Two-Sided Paper Mesh Renderer** (with a Canvas 2D painter's-algorithm fallback only if WebGL initialization fails):
   - Flat-shaded two-sided washi facets (`gl_FrontFacing` distinguishes ivory front fiber grain from dyed aizome indigo back weave).
   - Multi-light studio diffuse/specular/rim shading plus crisp polygon-offset crease lines.
   - Smooth pointer-drag orbit, wheel & two-finger pinch zoom, keyboard arrow orbit, `0% → 100%` Fold Progress slider, Auto-Fold toggle, `Invert M↔V`, and `Crease Ink` toggle.
2. **Six Iconic Parametric Origami Patterns with Closed-Form / Rigid 3D Kinematics**:
   - **Miura-ori Map Fold** (pre-seeded at 48% partial fold, skew angle α slider).
   - **Waterbomb Tessellation** (staggered alternating bellows contraction, column count slider).
   - **Square Twist Tessellation** (rotating central plateau and corner pleats, core ratio slider).
   - **Yoshimura Diamond Cylinder** (cylindrical diamond-truss compression shell, tier count slider).
   - **Resch Star Tessellation** (hinged hexagonal-triangular dome, petal flare slider).
   - **Classic Bird / Crane Base** (two-stage preliminary collapse and petal-fold kinematics, wing arc slider).
3. **Interactive 2D Crease Pattern & Vertex Theorem Sandbox**:
   - Click interior creases on the 2D SVG crease pattern to cycle `Mountain ↔ Valley ↔ Unfolded`, immediately re-evaluating **Maekawa's Theorem (`|M − V| = 2`)** and **Kawasaki's Theorem (`Σ odd sector angles = 180°`)** at every interior vertex.
   - Dedicated **Theorem Sandbox** protractor tab allowing draggable ray angles, ray count control (3–8 rays), preset configurations, and live 3D spherical cone folding with seam-gap diagnostics.
4. **Export & Persistence**:
   - Download layered plotter/laser-ready `.svg` (`layer-cut`, `layer-mountain`, `layer-valley`), download 3D render `.png`, shareable URL hash (`#pat=...&fold=...`), and saved bookmarks in `localStorage` (`orchestrator-neon:crease-atlas:*`).
