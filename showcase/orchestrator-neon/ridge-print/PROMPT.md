# Ridge Print — Reproducible Build Prompt

Build **Ridge Print**, a single-file, zero-dependency, browser-only outdoor cartography and topographic poster lithograph studio styled in a **Swiss Federal Topographic Lithograph (Light)** aesthetic.

## Core Requirements

1. **Zero-Build Single-File Architecture**
   - Self-contained `index.html` with inline CSS, vanilla JavaScript, and live-generated inline SVG artwork.
   - No external fonts, scripts, stylesheets, or CDN dependencies; use system Neo-Grotesk sans and tabular monospace font stacks.
   - All `localStorage` keys namespaced under `orchestrator-neon:ridge-print:*` wrapped in `try/catch`.

2. **100% Local GPX & KML Parsing**
   - Drag-and-drop dropzone plus `<input type="file" accept=".gpx,.kml,.xml">` using browser `DOMParser`.
   - Support GPX (`<trkpt>`, `<rtept>`, `<wpt>`, `<ele>`, `<time>`, `<name>`) and KML (`<LineString><coordinates>`, `<gx:Track>` `<gx:coord>` + `<when>`, `<Placemark><name>`), displaying a `"100% local — zero upload"` badge.

3. **Real Geospatial Processing**
   - Haversine cumulative distance (`km` / `mi`), cumulative ascent and descent with configurable hysteresis deadband (`0–25 m`), min/max elevation, rolling steepest grade (`%`), Naismith hiking time (`5 km/h + 600 m/h ascent`), 1D Gaussian elevation smoothing (`0–5 σ`), and local-meter Douglas-Peucker route simplification (`0–80 m`) protecting min/max peak pins.
   - Synthetic scalar terrain field around the track bounding box contoured via Marching Squares into index and minor elevation rings.

4. **Five Pre-Seeded Iconic Global Tracks**
   - *Tour du Mont Blanc — Chamonix Col Loop* (loaded immediately on start)
   - *Inca Trail — Dead Woman's Pass*
   - *Mount Fuji — Yoshida Summit Ascent*
   - *Milford Track — Mackinnon Pass*
   - *Grand Canyon — Rim to River Loop*

5. **Interactive SVG Poster Stage & Export**
   - Three layout modes: **2.5D Ridge Curtain**, **3D Axonometric Terrain Ribbon**, and **Classic Topographic Route + Elevation Profile**.
   - Four Swiss ink palettes: *Federal Ivory*, *Glacier Cyan*, *Nocturne Contour*, and *Terracotta Ridge*.
   - Editable poster title, subtitle, edition stamp, Metric/Imperial units toggle, layer visibility toggles, shareable URL query state, standalone `.svg` download, and high-resolution (`2100×2800`) `.png` offscreen-canvas export.

6. **Responsive Shell & Accessibility**
   - Compact ~44px header (`← mehditalebi.dev / Showcase / Ridge Print`) and discreet footer (`Built with Orchestrator (Neon) · mehditalebi.dev`), cleanly fitting `1440×900` desktop and `390×844` mobile with zero horizontal overflow.
