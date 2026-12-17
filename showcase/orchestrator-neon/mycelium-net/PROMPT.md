# Mycelium (`mycelium-net`)

Build **Mycelium**, a single-file interactive forest ecology and underground fungal network strategy game in pure HTML, CSS, and vanilla JavaScript with zero external dependencies.

## Concept & Gameplay Mechanics
- **Subterranean Forest Cross-Section:** Render an interactive SVG cross-section showing an above-ground mossy horizon with Mother Tree canopies and understory saplings above dark stratified humus soil containing Mineral Pockets, Granite Boulders, Mycorrhizal Relays, and Creeping Blight nodes.
- **Multi-Source Graph Flow Engine:** On every edit and turn preview, compute capacity-aware lowest-resistance Dijkstra routing across active hyphal strands to distribute **Carbon/Sugar** from Mother Trees and **Phosphorus/Water** from Mineral Pockets to shaded Saplings, deducting network maintenance upkeep and parasitic blight drain.
- **Granite Obstacles & Relays:** Hyphae intersecting granite boulders incur sharp routing resistance and extra Biomass cost; players can sprout **Mycorrhizal Relays** (`Branch Out`) in fertile soil to curve around rock shelves and split flow.
- **Tactical Actions:** Spend seasonal **Biomass Energy** to **Grow Hypha** (click-to-click or drag-to-connect), **Reinforce Highway** (Lv.1 → Lv.2 → Lv.3 higher capacity & blight armor), **Branch Relay**, or **Sever/Prune** infected or wasteful strands. Includes full **Undo** history.
- **7 Escalating Forest Ecosystems & Seasonal Weather:** Progress through 7 hand-crafted levels (*Whispering Glade* through *Elderwood Heart*) with dynamic weather cycles (**Spring Thaw**, **Summer Drought**, **Autumn Leaf Fall**, **Early Frost**, **Bark Beetle Surge**).
- **Win / Lose Loop & Records:** Sustain all saplings across consecutive seasons to maturity (`100% Forest Survival`); avoid total sapling starvation or Mother Tree collapse from blight. Persist best survival percentages and fewest turns in `localStorage` (`orchestrator-neon:mycelium-net:best`).
- **Post-Gesture Web Audio:** Synthesize warm wooden marimba/kalimba plucks for weaving hyphae, harmonic swells when saplings thrive, and low hollow wood taps for pruning or blight warnings—initialized strictly on direct user gesture.

## Visual Identity & Layout
- **Illuminated Mycology Woodcut:** Deep humus `#14120e`, bark `#1f1b15`, golden hyphae `#f0b94d`, chlorophyll sage `#6bc278`, mineral turquoise `#49b6c6`, invasive violet `#c74b8c`, and aged parchment typography (`#efe6d2`) with engraved serif headings and tabular monospace counters.
- **Responsive Shell:** Compact top navigation bar (`← mehditalebi.dev`, `Showcase`, `Mycelium`), dominant interactive SVG stage with live flow particles, tool dock, Forest Ledger sidebar, and discreet footer (`Built with Orchestrator (Neon) · mehditalebi.dev`), cleanly responsive across `1440×900` desktop and `390×844` mobile with zero horizontal overflow.
