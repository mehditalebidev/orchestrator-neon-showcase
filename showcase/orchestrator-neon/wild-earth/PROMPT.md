# Terra Pulse — Geological Survey Relief Atlas

Build **Terra Pulse** (`wild-earth`), a self-contained single-file static web application styled as a **1970s Geological Survey Relief Atlas** for real-time global natural hazard telemetry and offline geographic exploration.

## Architecture & Core Requirements

- **Single-File Zero-Build Delivery:** Keep all CSS, JavaScript, and inline SVG iconography self-contained inside `index.html`. Use local serif, sans-serif, and tabular monospace font stacks with zero external CDN dependencies, zero `serviceWorker` registration, and strictly relative navigation links (`https://mehditalebi.dev/` and `../`).
- **Live Keyless Telemetry + 22-Event Offline Fallback:**
  - On load, fetch open natural hazard events from the keyless CORS-enabled NASA EONET v3 endpoint: `https://eonet.gsfc.nasa.gov/api/v3/events?status=open&limit=60`.
  - Embed a comprehensive **22-event global fallback dataset** spanning severe storms (multi-point cyclone tracks), active volcanoes, wildfires, drifting icebergs, and floods.
  - Display an immediate pre-seeded interactive view on first paint. Whenever the live fetch fails/times out/is blocked OR the user enables **Offline Sample Mode**, fall back cleanly to the embedded snapshot and show an unmistakable **`Sample / Simulated data`** status badge (or **`Live NASA EONET`** with UTC timestamp when live telemetry succeeds).
- **Canvas 2D Atlas (Orthographic 3D Globe & Equirectangular Flat Map):**
  - Embed compact low-poly vector outlines for all continents and major islands (North America, South America, Eurasia, Africa, Australia, Greenland, Antarctica, Great Britain, Ireland, Iceland, Baffin Island, Cuba, Hispaniola, Madagascar, Sri Lanka, Japan, Taiwan, Philippines, Sumatra, Java, Borneo, Sulawesi, New Guinea, Tasmania, and New Zealand) with 3D spherical horizon clipping so zero external map tiles are needed.
  - Support pointer-drag globe rotation with inertia, scroll/button zoom, click-to-focus on hazard markers, live cursor coordinate readouts (`LAT / LON`), and PNG plate / JSON ledger export.
- **Multi-Point Track Scrubber, Filters, Watchlist & URL Hash Sync:**
  - Render animated dashed trajectory paths with waypoint ticks for multi-point cyclones and drifting icebergs, controlled by an interactive timeline scrubber (play/pause, step prev/next, range slider, latest fix jump) updating tabular `UTC` / coordinate / magnitude readouts.
  - Provide live search, category filter pills (`All`, `Wildfires`, `Volcanoes`, `Severe Storms`, `Icebergs`, `Floods`), a persistent `Watchlist` stored under `localStorage` key `orchestrator-neon:wild-earth:watchlist`, and URL hash sync (`#event=...&view=globe|map`).

## Visual Identity

- **Palette:** Sea-parchment `#e4ecea`, ocean grid tint `#d5e2e0`, landmass olive-sand `#d9d4c1`, coastline sepia `#7a7462`, dark ink `#1b2426`, volcanic ember `#d13b27`, cyclone cobalt `#1c4f9c`, wildfire ochre `#d96b1f`, iceberg cyan `#1c8aa3`, flood slate-green `#266b5c`.
- **Chrome & Accessibility:** Compact ~44px top bar (`← mehditalebi.dev`, `Showcase`, `Terra Pulse`, live/sample badge, offline toggle), discreet footer (`Built with Orchestrator (Neon) · mehditalebi.dev`), zero horizontal overflow at `1440x900` desktop and `390x844` mobile, crisp `:focus-visible` rings, and `prefers-reduced-motion` support.
