# Vowel Compass

Build a self-contained, single-file interactive acoustic phonetics and vocal-tract laboratory (`index.html`) styled as a mid-century phonetics drafting chart.

## Concept & Core Capabilities
- **Calibrated Inverted IPA F1/F2 Vowel Trapezoid:** Render a high-DPI millimeter-grid F1/F2 acoustic chart (`F2: 2600 → 600 Hz` front-to-back left-to-right; `F1: 200 → 1000 Hz` close-to-open top-to-bottom) with a Linear Hz / Perceptual Bark axis toggle and 16 clickable/draggable IPA vowel targets (`/i/ fleece`, `/ɪ/ kit`, `/e/ café`, `/ɛ/ dress`, `/æ/ trap`, `/a/ papa`, `/ɑ/ palm`, `/ɔ/ thought`, `/o/ eau`, `/ʊ/ foot`, `/u/ goose`, `/ʌ/ strut`, `/ə/ comma`, plus front rounded `/y/ tu`, `/ø/ peu`, `/œ/ peur`).
- **Animated Sagittal Vocal-Tract SVG:** Synchronize an inline SVG cross-section of the human vocal tract (tongue height, tongue front-back advancement, jaw opening, upper/lower lip protrusion, front-view lip aperture oval, and glottal pulse waves) in real time with the cursor or detected formants, alongside tabular `F1`, `F2`, `F3`, `F0`, nearest IPA match, and articulator readouts.
- **Live Microphone LPC Formant Extraction & Synthetic Fallback:**
  - Support `navigator.mediaDevices.getUserMedia({ audio: true })` with `AudioContext` + `AnalyserNode` (`fftSize = 4096`), running autocorrelation F0 detection and 14-pole Levinson-Durbin LPC spectral envelope peak extraction for F1/F2/F3 and real-time F1/F2 trace ribbons.
  - Provide a built-in Web Audio 4-pole parallel formant synthesizer driven by a custom glottal periodic wave (created/resumed strictly inside a user gesture) that activates when clicking/dragging the chart, clicking **"Play Synthetic Demo"**, or automatically falling back when microphone access is denied or unavailable, accompanied by a clear inline status pill.
  - Seed the page on load with an initial vowel trace and gentle silent visual tracer (respecting `prefers-reduced-motion`).
- **Language Overlays, 6-Round Challenge & Export:**
  - Overlay acoustic hulls and diphthong vectors for **All IPA (16)**, **General American**, **Southern British RP**, **French (Front Rounded)**, and **Spanish (5-Vowel)**.
  - Include a 6-round **Target Vowel Challenge** (monophthongs and diphthong glides) with target auditioning, blind ear mode, dwell-to-lock accuracy scoring, and persistent best score in `localStorage` under `orchestrator-neon:vowel-compass:best`.
  - Support **Export PNG** (annotated acoustic postcard with trapezoid, traced ribbon, and sagittal vocal tract) and **Share Link** (`#f1=...&f2=...&round=...&sys=...`).

## Visual & Technical Constraints
- Mid-century lab palette: `#ebe4d3` warm cream backdrop, `#f5f0e3` ivory graph card, `#181a1e` drafting charcoal, `#585d66` muted graphite, `#d63d24` vermilion live cursor, `#2c587c` acoustic slate-blue, and `#d9d0be` millimeter rulings.
- Zero external CDN assets or build steps; keep all CSS, SVG, and JS inline inside `index.html`, maintain responsive layout across `1440×900` desktop and `390×844` mobile with zero horizontal overflow, and include a compact top navigation bar and discreet footer.
