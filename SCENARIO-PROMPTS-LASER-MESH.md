# Nano-banana scene prompts — laser-mesh story version

These extend the canonical convention in `SCENARIO-PROMPTS.md` — **same
`laser-mesh-scandinavian-field` register, same palette and canonical hardware,
same NB Pro dispatch, same optional "attach render N, match exactly" clause.**
They are *new scene prompts only* for the reframed "light to see and connect under
denial" story page (`laser-mesh.html`). Do not re-invent the style block — these
inherit it.

## Canonical reminders (from SCENARIO-PROMPTS.md — do not change)
- **Register:** painterly Scandinavian field-concept art (sober Nordic engineering
  illustration — Vantor / Ericsson / Volvo CE / Trimble technical-diagram feel).
  Painterly but precise. NOT photoreal, NOT sci-fi, NOT military, **no weapons**.
- **Palette:** matte grey-bronze + copper-bronze + sage-green + deep-Swedish-blue,
  crisp subarctic light.
- **Canonical hardware:** universal top-rail dock; side handles + safety-orange
  battery latches + cooling fins; telescoping masts (Scout/Relay/Lantern); Lantern
  beacon head = frosted white band + 360° aperture ring + antenna; X650-class quad
  in a fully-motorized drone-in-a-box case.
- **Dispatch:** NB Pro. For hardware fidelity, attach the matching render
  (`scout-v01-sensor-mast.png`, `lantern-v02-omnidirectional-beacon.png`,
  `mule-v02-cargo-deck.png`, `sparrow-chassis-side-v03-drone-in-open-case.png`, …)
  and add "match the hardware in Image N exactly."

## Image-slot map for laser-mesh.html
| Slot in laser-mesh.html | Source |
|---|---|
| Cast cards (Scout/Lantern/Mule/Sparrow/Relay/Hand) | **reuse existing renders** in `assets/images/` |
| `lasermesh-hero-valley-dusk.png` | **NEW — LM-1 below** |
| `lasermesh-node-trail-snow.png` | **NEW — LM-2** (or reuse `SCENARIO-PROMPTS.md` Scenario 2 if you prefer that framing) |
| `lasermesh-sparrow-ondemand-fix.png` | **NEW — LM-3** |
| (optional honesty scene, not yet in page) | **NEW — LM-4** |

---

## LM-1 — HERO: "Ljus för att se och koppla samman" → `lasermesh-hero-valley-dusk.png`
```text
STYLE: Painterly Scandinavian field-concept art in the canonical laser-mesh
register — sober Nordic engineering illustration (Vantor / Volvo CE / Trimble
technical-diagram feel), painterly but precise, crisp subarctic dusk light,
restrained industrial design, readable silhouettes, matte materials, faint
engineering-visualization overlays. Civilian-engineering register. NOT photoreal,
NOT sci-fi, NOT military, no weapons.

SUBJECT: Wide low-angle view of a snow-covered boreal valley at blue-hour dusk.
In the foreground a single compact wheeled UGV with a telescoping sensor mast
(matte grey-bronze body, side handles, safety-orange battery latches). Trailing
back from it toward the tree line, a sparse line of identical standalone Lantern
beacon-nodes (frosted white band + 360° aperture ring), each linked to the next by
a faint, thin, directional optical beam — a mesh of light. A small X650-class
quadcopter hovers low over a mid-distance node, casting a soft downward sensing
cone. A faint aurora in the sky. The mood is calm, capable, denial-resilient — light
doing the work where radio cannot.

COMPOSITION: wide cinematic, foreground robot left-third, beam-linked node trail
receding to center-right, quad upper-center, aurora band across the top.
PALETTE: matte grey-bronze + copper-bronze accents + sage-green + deep-Swedish-blue
sky; the optical beams a restrained warm copper-white. Crisp cold light.
NEGATIVE: no weapons, no muzzle flashes, no soldiers, no sci-fi glow, no neon, no
laser-light-show, no photoreal product-studio look.
```

## LM-2 — Node trail (positioning + relay) → `lasermesh-node-trail-snow.png`
```text
STYLE: [same canonical painterly laser-mesh register as LM-1]

SUBJECT: Mid-shot, low winter sun. A wheeled UGV with sensor mast (canonical
hardware) has just released a small robust Lantern beacon-node into the snow; behind
it a sparse, evenly-spaced trail of identical nodes runs back toward the tree line,
each joined to the next by a faint thin directional optical beam. Subtle
engineering-visualization overlay: small range-rings around two nodes suggesting
positioning references. Documentary calm; this is infrastructure being laid, not a
battle.

COMPOSITION: diagonal trail from lower-left foreground node to upper-right tree line;
the depositing robot foreground-left.
PALETTE: canonical; beams restrained copper-white; snow cool blue-grey.
NEGATIVE: no weapons, no people in the open, no sci-fi, no neon.
REFERENCE: attach `lantern-v02-omnidirectional-beacon.png` + `scout-v01-sensor-mast.png`,
"match the hardware in the attached images exactly."
```

## LM-3 — On-demand Sparrow fix → `lasermesh-sparrow-ondemand-fix.png`
```text
STYLE: [same canonical painterly laser-mesh register]

SUBJECT: A small X650-class quadcopter lifting out of a fully-motorized
drone-in-a-box case mounted on the rear deck of a wheeled UGV, climbing a few metres;
it casts a soft downward sensing cone onto the snow terrain (an absolute position fix)
and a faint thin optical beam relays down to the nearest Lantern node behind the robot.
Dusk, light snow, faint aurora. Brief, purposeful — a pop-up fix, not a loitering
patrol. Robust matte field hardware.

COMPOSITION: robot lower-third, quad rising center, downward sensing cone to terrain,
thin relay beam to a node at frame edge.
PALETTE: canonical; sensing cone and relay beam restrained copper-white.
NEGATIVE: no weapons, no sci-fi FX, no neon, no glossy studio look.
REFERENCE: attach `sparrow-chassis-side-v03-drone-in-open-case.png`,
"match the quad + motorized case in the attached image exactly."
```

## LM-4 — Honest degraded scene (fog) → `lasermesh-fog-degraded.png`  *(optional but on-brand)*
```text
STYLE: [same canonical painterly laser-mesh register]

SUBJECT: The same boreal valley as LM-1 but now socked in dense ice-fog at dusk.
The optical beams between the Lantern nodes are dimmed and broken — visibly NOT
closing through the fog — while small sub-GHz/radio-wave glyph overlays show the RF
fallback links carrying the load instead, and faint range-rings around two nodes show
positioning still holding via node ranging. The UGV sits still, waiting. Honest,
sober: light has limits; the system degrades gracefully rather than failing.

COMPOSITION: same valley framing as LM-1 for a before/after pairing; fog flattening
depth; broken beams mid-frame; subtle RF-link glyphs.
PALETTE: canonical but desaturated, heavy cool grey fog; beams faint and interrupted.
NEGATIVE: no weapons, no alarm-red, no sci-fi, no neon. Keep it calm and matter-of-fact.
```

---

## Note
- LM-1 and LM-4 are intended as a **before/after pair** (clear vs fog) and embody the
  bid's honesty discipline (light-where-radio-fails, RF/node-ranging-where-light-fails).
- If you'd rather not add the fog scene to the page, LM-4 still works as an internal
  honesty illustration.
- Alt-text in `laser-mesh.html` currently says "dokumentär ton"; the canonical register
  is *painterly engineering-illustration*, not documentary photo — tweak the alt text or
  the prompts depending on which look you want consistent with the rest of the site.
