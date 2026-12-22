# CORE!Frisk × Error!Sans redesign — design

## Intent
The seated pair under the tree does not look like the characters, especially CORE!Frisk
(the mouth reads as skull teeth, hair/sweater colors are off, everything is round blobs).
Goal: make both characters match the "La La / Ok Ok" reference art as closely as the
ASCII grid allows, with a mature (non-chibi) build, clearly structured clothes and arms.

## Goals
- Match the reference design: colors, hair shape, face features, clothes layering.
- Mature proportions: head ≈ 1/4 of seated height, longer torso, wider shoulders;
  Frisk slightly shorter than Sans.
- Arms read as arms during every interaction beat: upper arm + forearm with an elbow,
  cuff band, mitten-shaped hand with a thumb.
- Still blends into the ASCII scene (same mode-1 glyph stamping, contact shadows).

## Non-goals
- No seated-pose change (Sans cross-legged, Frisk legs forward). The 18 s cycle, click
  bubbles, hearts and glitch FX stay; beat details change only as listed under Interactions.
- No change to the tree, background, snow, UI.

## Anti-goals
- Chibi look (big head, stubby body).
- Pure black sticker outlines (rejected earlier).
- Blue cheek marks on Frisk / yellow cheek marks on Sans (removed earlier, stay removed).
- Glasses or purple scarf (that was a different reference).

## Approaches
- A. Keep ellipse/polygon drawing, retune colors and proportions. Cheapest, but stays blobby.
- B. Full hand-drawn pixel sprites. Most control, but arms freeze; interactions need many frames.
- **C. Hybrid (picked).** Head, torso and legs are palette-indexed pixel sprites written as
  text maps in the code; face parts that animate (eyes, pupils, lids, blink, teeth tuck) and
  both arms stay procedural, driven by the existing pose values. Picked because it gives
  sprite-level control where the design lives and keeps the interaction code intact.

## Design
### Rendering
- Sprite format: array of strings, one char per buffer pixel, `.` = transparent,
  other chars index a per-character palette. A `stampSprite(sprite, palette, x, y, who)`
  helper writes into the existing `cR/cG/cB/cMask/cWho` buffer via `cpx`.
- Layer order (back → front): Sans legs, Sans torso + scarf tail, Sans arms, Sans head,
  Sans scarf front, Sans face; Frisk legs, Frisk torso, Frisk head, Frisk face, Frisk arms
  (Frisk's hands sit in front when clasped / holding).
- Head sprites are stamped at `pose.*HeadX/Y` so bobbing, cuddle lean and startle hop still work.
- Outline: after drawing, contour pixels are darkened to ~55% of their own color
  (replaces the current rim tweak), giving the inked look without black.
- Buffer grows ~15% (124×88 → 142×101) and the pose coordinates are scaled by the same
  factor, so the pair appears larger with the same seat position and timings.

### CORE!Frisk (from reference)
- Hair: warm brown bob `#6b5650`-ish, darker under-layer, straight-cut bangs just above the
  eyes, side locks to the jaw, 1 large + 3 small light-blue highlight dots on the upper left.
- Face: pale lavender-white, two large tall black oval eyes, small open smile
  (dark line + tiny white teeth row, small — must not read as a skull grin).
- Sweater: grey turtleneck with a folded collar (lighter fold band + dark crease line),
  two pale lavender-grey stripes across the chest, slightly darker side shading.
- Hands: white mittens with a thumb, grey ribbed cuffs.
- Legs (pose unchanged): dark shorts, pale legs, knee band-aid, grey-brown cuffed socks, boots.

### Error!Sans (from reference)
- Skull: dark charcoal-brown, rounded, faint lighter top rim.
- Eyes: red half-lidded sockets with a darker red edge; left pupil small white, right
  yellow ring; 3 blue tear streaks under each eye; small yellow teeth oval above the scarf.
- Scarf: large royal-blue wrap covering the lower face, lighter fold highlights,
  darker crease lines, tail trailing on the snow (existing sway kept).
- Clothes: black jacket, blue sleeves/panel with dark seam lines, red shirt, wavy yellow trim.
- Hands: dark charcoal with yellow fingertips.

### Interactions (same 18 s cycle and beat order, tuned to the characters' personalities)
Research (fandom, no canon for the pair): Error!Sans has haphephobia (touch → glitch/crash,
only a trusted few may touch him), is gruff but visibly flustered, uses blue strings from
his fingertips; CORE!Frisk is calm, gentle, protective, and is that trusted exception.
User asked for intimate interaction that stays in character; beats approved by me on their behalf:
1. **Offer & hold (≈3–7 s):** Frisk offers a hand first; Error freezes, small glitch, eyes
   wide, then slowly lays his hand on hers. (Was: instant hand-hold.)
2. **Scarf fix (≈7–11 s):** unchanged — Frisk adjusts the scarf, Error startles with a glitch.
3. **Lean (≈11–15 s):** Frisk leans on his shoulder; Error stiffens ~0.5 s with one small
   glitch tick, then relaxes (lids soften) and the hearts start.
4. **String star (≈15–18 s):** Error pulls a blue string from his fingertip and ties a small
   floating star in front of them; both look up at it. (Was: generic stargaze.)
- Each arm = shoulder → elbow → hand, elbow placed by a simple bend toward the body, drawn
  as two tapered segments with a seam shadow line; cuff band; mitten/hand shape at the end.

## Builder calls (made during implementation)
- Sprites only where shape detail matters: Frisk head/eyes/mouth/collar, Error scarf front, string star. Torso, legs and skull use the existing polygon/ellipse helpers with explicit fold lines, which kept them crisp without hand-typing large maps.
- Arms use a 2-bone helper with a softened elbow (`soft`), and Error's hand is redrawn over Frisk's while holding hands.

## Left to the builder
- Exact pixel art of each sprite and exact palette values (match the reference by eye).
- Elbow bend amount per arm.

## Verification
- Open `index.html` in the browser, screenshot each beat (t ≈ 2, 5, 9, 13, 16.5 s) on a
  laptop-size viewport and a portrait phone-size viewport, compare side by side with the reference.
- No console errors; frame rate not worse than before.

## Revision 2 (2026-12-23, after user review)
Feedback: Frisk did not look like the reference and lost its cuteness, Error's lap showed the tree
through a gap, the head slid off the neck when leaning, and the animation was unreadable with little emotion.
- Frisk: head enlarged to ~1/3 of the seated height (25×23 sprite: round bob, straight bangs, 1 big + 3 small
  blue dots), bell-shaped slouchy sweater, folded collar over the chin, upper arms along the sides with the
  forearms coming to the front (explicit elbows), expressive face: void eyes / happy arcs, blue blush marks
  only in emotional beats, smile / open / shiver mouths.
- Error: solid lap polygon (no see-through gap), bigger skull, navy jacket panel vs brighter sleeves vs royal
  scarf so arms read, yellow blush only when flustered, teeth hide in the scarf when shy.
- Lean = row-wise shear from the chest with the head moving as one block plus a slight tilt (no neck break).
- Story plays once (Replay restarts) and rests in a cozy final state instead of rewinding:
  1. hum & sway (♪ notes) while Error sits arms crossed and glances at her;
  2. Frisk shivers (fast breath puffs); Error notices, sighs, uncrosses and wraps his scarf end around her neck;
  3. Frisk offers her hand; Error freezes ("!" + glitch), then slowly lays his hand on hers, blushing;
  4. Frisk leans on him; Error stiffens ("!"), then melts (soft lids), hearts;
  5. Error pulls a blue string from his fingertip and ties a star; both look up; star stays floating.
- Verification moved to full-timeline contact sheets (every 0.25–1 s) plus ASCII frames, not single cuts.
