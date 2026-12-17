# Tacking Bay — Reproducible Build Prompt

Build **Tacking Bay** (`tacking-bay`), a self-contained single-file HTML/CSS/Canvas 2D real-time Mediterranean coastal regatta game with authentic sailboat aerodynamic polar physics.

## Core Requirements
- **Zero-build single-file architecture:** Keep all HTML, CSS, and JavaScript inside `index.html` with no external CDN scripts, stylesheets, or font links, no offline background worker registration, no unexpanded template placeholders, and no root-absolute asset paths.
- **Visual Identity (1960s Mediterranean Yachting Admiralty Chart):**
  - Seafoam water (`#e7f2f1`), bathymetric contour rings (`#b9d8db`), sunlit terracotta islands (`#d6885b`), racing-hull crimson (`#cf352b`), brass telltale gold (`#c7922c`), and deep navy admiralty ink (`#13263a`).
  - Compact ~44px top bar (`← mehditalebi.dev`, `Showcase`, `Tacking Bay`, course picker, live course timer, audio toggle, sailing manual, restart) and discreet footer (`Built with Orchestrator (Neon) · mehditalebi.dev`).
- **Sailboat Polar-Curve Aerodynamics & Environment (Canvas 2D):**
  - Simulate true wind (`TWS`, `TWD`), boat velocity, apparent wind (`AWS`, `AWA`), a ±42° No-Go Zone (Irons) requiring authentic upwind tacking, optimal Close-Hauled / Reach / Run polar curves, and sail sheet trim efficiency (`Optimal`, `Luffing`, `Over-Sheeted Stall`) with animated sail camber, luff flutter, telltales, and wake foam.
  - Islands cast leeward wind-shadow polygons that attenuate local wind speed, accompanied by drifting gust zones, feathered tidal current streams, and animated true-wind streaks.
  - Live Polar Compass Dial HUD displaying True Wind, Apparent Wind, ±42° No-Go wedge, polar envelope, heading, speed (knots), trim efficiency (`%`), and course timer.
- **Playable 6-Course Regatta Loop:**
  - Open directly pre-seeded at Course 1's start line with Course 1 wind and visible buoy gates; start sailing immediately via steering/sheet inputs or `Start Regatta`.
  - Support 6 escalating coastal courses with directional Port/Starboard rounding marks, Personal Best Ghost Boat replay, Course Complete victory summary (`Gold / Silver / Bronze`, split times, tack count, avg trim), instant restart (`R`), and persistent best records in `localStorage` (`orchestrator-neon:tacking-bay:best`).
  - Full desktop keyboard (`A/D` or `←/→` helm, `W/S` or `↑/↓` sheet trim, `Space` quick-tack, `M` chart view, `V` vectors, `R` restart) plus ergonomic touch/pointer controls cleanly fitting both `1440x900` desktop and `390x844` mobile with zero horizontal overflow.
  - Post-gesture procedural Web Audio for apparent-wind ocean rush, tack sail snap, and brass regatta bell chimes.
