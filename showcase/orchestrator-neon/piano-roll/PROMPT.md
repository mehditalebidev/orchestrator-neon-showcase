# Welte Roll (`piano-roll`)

Build a zero-build, single-file static web application (`index.html`) portraying **Welte Roll**, a 1912 Welte-Mignon reproducing piano roll studio and acoustic instrument in a warm dark walnut, mahogany, aged cream paper, Prussian ink, and burnished brass aesthetic.

## Functional Specification
- **Pre-seeded Built-in Rolls (6 arrangements):**
  1. Erik Satie — *Gymnopédie No. 1* (default loaded on start)
  2. Scott Joplin — *The Entertainer*
  3. J.S. Bach — *Prelude in C Major (BWV 846)*
  4. Frédéric Chopin — *Prelude in E Minor (Op. 28 No. 4)*
  5. Claude Debussy — *Arabesque No. 1 (Opening)*
  6. Traditional / Original — *Music Box Waltz (Original)*
- **100% Browser-Only Standard MIDI I/O (`DataView`):**
  - Pure-JS binary SMF Format 0 & Format 1 parser handling `MThd`, `MTrk`, variable-length delta times, running status, Note On/Off, CC64 sustain pedal, Set Tempo (`0x51`), Track Name (`0x03`), and Time Signature (`0x58`), with drag-and-drop and `<input type="file" accept=".mid,.midi">` plus clear inline rejection banners for invalid files.
  - Pure-JS binary SMF Format 1 `.mid` exporter compiling the active roll (including user-punched edits and tempo multiplier) into a downloadable `.mid` file.
- **Interactive Canvas 2D Roll & Brass Tracker Bar:**
  - Vertically descending cream perforated paper roll (`#efe4cc`) with sprocket margins, measure barlines, sustain pedal track, and hand-coded (`#8c2d2d` Left Hand / `#1e4a7a` Right Hand) or classic Prussian ink (`#1e2d40`) slot holes.
  - 88-port burnished brass tracker bar (`#c99b49`) with live illuminated ports and a playable 88-key ivory/ebony miniature keyboard beneath.
  - Dual modes: **Audition / Scrub** (drag or wheel to scrub playhead) and **Punch Notes** (click-drag snapped perforations, click existing holes to patch/erase, Undo, Clear Roll, Reset Roll).
- **Web Audio Acoustic Piano Engine (Gesture-Activated Only):**
  - Lazily initialized exclusively on user gesture (`click`, `pointerdown`, `keydown`), combining multi-harmonic additive oscillators, velocity-sensitive lowpass brightness sweep, felt hammer noise transient, synthetic wooden soundboard convolver reverb, sustain pedal resonance, Left/Right hand Mute & Solo toggles, and `0.5x–2.0x` tempo multiplier.
- **Persistence & Shell:**
  - Persist roll state and user settings under `orchestrator-neon:piano-roll:*` in `localStorage` wrapped in `try/catch`.
  - Include compact top bar (`← mehditalebi.dev`, `Showcase`, `Welte Roll`), discreet footer (`Built with Orchestrator (Neon) · mehditalebi.dev`), zero external CDNs, zero root-absolute `/...` paths, and clean responsive layout for `1440x900` desktop and `390x844` mobile.
