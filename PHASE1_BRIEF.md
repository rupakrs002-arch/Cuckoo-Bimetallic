# Phase 1: Brief Lock-In — *Cuckoo Bimetallic*

**Format:** Single-file 2D HTML5 Canvas/JS game  
**Genre:** Nature (carved oak clockmaker attic, brass/copper clockwork, forest motifs, botanical inlays, carved cuckoo birds)  
**Difficulty:** Medium

---

## 1. Game Objects

### Player-Controlled / Primary Rig
- **Heat Torch / Brass Bellows Cursor:** Moves along the rig (mouse/pointer or keyboard) to apply focused warmth directly to bimetallic strips. Includes an active heat glow/ember trail when engaged.
- **Pendulum-Chime Rig (Central Frame):** Anchored swinging brass pendulum with a carved leaf bob. Dictates the attic's mechanical beat (tempo) and drives the chime cadence.

### Interactive Mechanisms
- **Bimetallic Strips (Brass-Steel Arcs):** Paired metal strips anchored near latches. Each has a temperature meter (cool → warm → bending → overheated). Heating bends the strip smoothly toward its paired latch; cooling lets it spring back.
- **Spring Latches (Carved Wooden Pawls):** Mechanical catches positioned along the strip bend arcs. When a strip bends to the latch threshold at the right pendulum beat, the latch trips cleanly and releases a chime note.
- **Chime Bells (Tuned Brass Tubes):** Linked to each latch. Ring with visual sound ripples and a harmonic tone when tripped; contribute to the hourly song sequence.
- **Pressure Relief Valve (Manual Vent):** A small brass release lever/key the player can tap to bleed excess steam/pressure from the central boiler-gauge at the cost of briefly cooling nearby strips.

### Hazards & Dynamic Obstacles
- **Central Pressure Gauge (Dial + Needle + Redline Zone):** Tracks total attic thermal/steam pressure (0% to 100%, with redline at 85%+). Climbs continuously as heat is applied or when latches misfire.
- **Cuckoo Weights (Pinecone & Acorn Counterweights):** Hanging carved weights on brass chains that drop and rise cyclically. Each weight has a visual phase indicator (synchronized = warm gold glow, unsynchronized/out-of-phase = erratic jitter + crimson outline).
- **Steam Puffs / Draft Gusts:** Occasional attic window breezes (nature motif) that drift across the canvas, briefly cooling any bimetallic strip they pass over.

### Environment & Ambient (Nature Theme)
- **Carved Attic Backdrop:** Timber beams, rose-window light shafts, drifting dust motes/pollen, and carved vine/owl motifs.
- **Cuckoo Doors & Carved Cuckoo Bird:** Perched at the top of the clock face; emerges briefly with a flap/chirp animation on successful hourly chimes or as a warning rattle when pressure nears redline.

### HUD / UI Elements
- **Chime Progress Bar / Hourly Dial:** Shows how many synchronized latches have been tripped toward completing the current attic shift (e.g., 12-chime cycle).
- **Sync / Integrity Pips (3 carved leaves or brass gears):** Remaining tolerance for unsynchronized weight strikes or missed critical beats.
- **Score & Streak Counter:** Tracks consecutive on-beat latch trips.
- **Pause / Mute / Restart Controls:** Minimal icon buttons in the corner.

---

## 2. Core Rules & Mechanics

1. **Heating & Bending:** Holding the heat input over a bimetallic strip raises its temperature and curves it toward its target latch. Releasing heat lets it cool and straighten gradually.
2. **Tripping Latches on the Beat:** A latch only trips cleanly when its strip reaches full bend angle **while** the pendulum crosses its chime zone (bottom center arc or highlighted side markers).
   - **On-beat trip:** Plays a clear chime, adds progress toward the win goal, builds streak multiplier, and releases a small amount of safe pressure.
   - **Off-beat trip (forced/late):** Triggers a dull clunk, stalls the strip briefly, and spikes central pressure.
3. **Pressure Gauge Management:**
   - Applying heat steadily increases central pressure.
   - Venting the relief valve drops pressure rapidly, creates a brief steam hiss, and slightly cools all strips.
   - Entering the redline zone (85%–99%) triggers a warning rattle, pulsing red vignette, and audible ticking.
4. **Cuckoo Weight Synchronization:**
   - Weights bob on fixed or subtly shifting phase cycles tied to the pendulum.
   - When a weight swings out of sync with the pendulum beat (marked by jitter + red rim), **tripping a latch near that weight** or **letting it collide with a bent strip** counts as an unsynchronized strike (costs 1 integrity pip and bumps pressure).
   - Waiting for the weight to re-align—or venting to briefly nudge its cycle back—keeps the rig safe.
5. **Escalating Difficulty (Medium):** As the chime count climbs (e.g., Hours 1–12), pendulum swing tempo tightens slightly, draft gusts appear more often, and more weights alternate phases, requiring steady pacing between heating, timing, and venting.

---

## 3. Win State

- **Condition:** Complete the full **12-chime attic sequence** (all required synchronized latches tripped) before pressure hits 100% and with at least **1 integrity pip** remaining.
- **Outcome:** The attic cuckoo doors swing open, the carved cuckoo bird performs a celebratory chime song with falling golden sawdust/petals, and the victory overlay displays final score, best streak, peak pressure survived, and a **Play Again** button.

---

## 4. Lose States

The player loses if **either** condition occurs:
1. **Boiler Overpressure (Redline Breach):** Central pressure reaches **100%** (stays maxed past the redline threshold). The gauge shatters with a burst of steam and the rig locks up.
2. **Desync Collapse:** All **3 integrity pips** are lost from unsynchronized cuckoo weight collisions or strikes. The chains tangle, the pendulum stalls, and the game over overlay appears.
