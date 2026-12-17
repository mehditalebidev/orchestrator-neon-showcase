# Poincaré Atelier

Build a zero-build, single-file interactive hyperbolic geometry and mathematical printmaking studio (`index.html`) for the Orchestrator (Neon) showcase.

## Core Architecture & Mathematical Engine
- **Poincaré Disk Model (`|z| < 1`):** Implement exact hyperbolic trigonometry (`cosh(d_AB) = cot(π/p)cot(π/q)`, `cosh(d_AC) = cos(π/q)/sin(π/p)`) to place the fundamental Schwarz triangle `(π/p, π/q, π/2)` and its three bounding hyperbolic geodesics (two lines through the origin and one unit-orthogonal circle).
- **Supported Tilings (`(p - 2)(q - 2) > 4`):** `{7,3}` (Klein-Escher heptagonal), `{5,4}` (pentagonal right-angle), `{6,4}` (Circle Limit IV family), `{8,3}` (Bolza octagonal), `{4,5}` (order-5 square), and `{5,5}` (self-dual pentagonal).
- **SU(1,1) Möbius & Reflection Group Engine:** Represent both orientation-preserving and orientation-reversing isometries cleanly with `SU(1,1)` matrices plus conjugation parity. Run a priority-ordered BFS around the viewport center to generate ~460–480 deduplicated visible triangles, tracking exact even/odd reflection parity and bipartite word depth for 2-tone and 3-tone alternating Escher coloring.
- **Exact Pullback & Wall-Splitting:** Pull every pointer sample back from anywhere in the Poincaré disk into the fundamental domain `Δ₀`, subdividing strokes and binary-searching wall crossings so continuous curves wind seamlessly across reflection boundaries without tearing.

## Studio Capabilities
- **Pre-seeded Escher Artwork:** Opens immediately with an intricate curved fin, woodblock spine, golden rosette, chalk highlight gouge, and crimson seal motif reflected across the hyperbolic plane.
- **Tools:** Freehand Pullback Brush, Exact Geodesic Line/Arc, Botanical / Fish-Fin / Rosette Stamps with live reflected ghost preview, and Hyperbolic Pan (exact Möbius drag translation) with one-click re-center.
- **Palette & Display:** Delft Cobalt (`#204d8a`), Ochre Gold (`#c78428`), Crimson Seal (`#b83227`), Woodblock Ink (`#191816`), and Chalk Highlight (`#fbf8f0`); nib width slider; Escher Parity Fill (`2-Tone` / `3-Tone`) toggle; Fundamental Grid (`Δ₀`) toggle; Undo / Redo / Clear / Re-seed.
- **Exports & Persistence:** Vector `.svg` export (clipped geodesic arcs and reflected paths), high-resolution `1800×1800` `.png` woodblock print export, local Atelier Strip (`localStorage` namespaced `orchestrator-neon:poincare-atelier:*`), and compact `#pa=...` shareable URL hash encoding.

## Visual Identity & Layout
- **Dutch Woodblock Print & Escher Studio:** Archival laid paper (`#f7f3e8`), matte desk (`#ede6d6`), woodblock charcoal (`#191816`), ink rules (`#cfc6b2`), classic display serif + monospace coordinate HUD.
- **Zero-dependency Single File:** All CSS, JavaScript, and inline SVG icons self-contained in `index.html`, with a compact top navigation bar, discreet footer, keyboard shortcuts (`Ctrl/Cmd+Z`, `Ctrl/Cmd+Y`), `prefers-reduced-motion`, and responsive layout verified for `1440×900` desktop and `390×844` mobile.
