# CORE!Frisk × Error!Sans Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Redraw both seated characters to match the "La La / Ok Ok" reference with mature proportions, structured arms, and personality-true interaction beats.

**Architecture:** All code stays in `index.html` (single-file page). The character buffer grows to 142×101; heads/scarf use palette-indexed text sprites, simple panels use the existing polygon/ellipse helpers, arms use a 2-bone limb helper. `getCharacterPose` keeps the 18 s cycle and gains the new beat values.

**Tech Stack:** HTML5 Canvas, vanilla JS. Verification: headless Helium screenshots of a copy of the page frozen at time `t` (scratch script, not committed).

**Spec:** `docs/superpowers/specs/2026-12-23-character-redesign-design.md`

## Global Constraints
- No new files served, no dependencies, no build step.
- Characters still stamped as mode-1 ASCII cells via `stampCharactersIntoGrid`; no pure black outlines.
- No cheek marks on either character; no glasses; scarf royal blue.
- Seated pose, 18 s cycle length, click bubbles, hearts, glitch FX keep working.

## Review Focus
- Portrait phone viewport (COLS < 165): pair must still fit and scale (cellScale formula uses CHAR_W).
- Click hitbox / bubbles / hearts / "ERROR" text placed by `charBox` fractions must still land on the right character after the resize.
- Sprite rows of unequal length or unknown palette chars → must fail loudly (console.assert at load), not draw garbage.
- Glitch slice rows (`sliceRow` range 10..62) must still cover Error's head/body in the taller buffer.
- Pause / Replay / R key mid-beat must not leave a stuck pose (pose is a pure function of t, keep it that way).

---

### Task 1: Buffer resize, sprite helper, outline pass
**Files:** Modify `index.html` (character buffer section, `stampCharactersIntoGrid`)
**Produces:** `CHAR_W=142`, `CHAR_H=101`, `GROUND_Y=92`; `stampSprite(rows: string[], pal: Record<string,[r,g,b]>, left: number, top: number, who: number)`; `cLimb(x0,y0,x1,y1,r0,r1,col,edgeCol,who)`; `drawArm(sx,sy,hx,hy,len,bend,r0,r1,col,edgeCol,who) -> {ex,ey}` (2-bone IK elbow); `applyCharOutline()` (outer contour ×0.55, who-boundary ×0.65, interior noise).
- [ ] Sprite self-check: `console.assert` every sprite row length equals row 0 and every char is in its palette or `.`.
- [ ] Anchor uses `GROUND_Y / CHAR_H` instead of `80 / CHAR_H`.
- [ ] Verify: headless shot at t=2 renders, no console errors (`--enable-logging=stderr`).

### Task 2: CORE!Frisk redesign
**Consumes:** Task 1 helpers. Head sprite 17×18 (brown bob, straight bangs, 1 big + 3 small blue dots), procedural 4×5 void eyes (look offset ±1, happy = 4 tall), tiny triangle smile; turtleneck with folded collar + crease, two lavender stripes, rib hem; shorts, legs, band-aid, cuffed socks, boots; mitten hands with thumb + cuff.
- [ ] Verify: shots at t=2 (clasp), t=6.5 (hold), t=9 (scarf reach) compared to reference.

### Task 3: Error!Sans redesign
Skull (dark charcoal-brown + rim), red half-lid sockets with dark-red edge, white/yellow-ring pupils, 3 tear streaks per eye, yellow teeth over the scarf, scarf front sprite 28×11 + swaying tail, blue/red/black jacket with fold lines and wavy yellow trim, cross-legged legs, dark hands with yellow fingertips.
- [ ] Verify: shots at t=2, t=8.6 (startle), t=13.5 (soft lids).

### Task 4: Interaction beats
`getCharacterPose(t, boostTime)` adds `offer`, `hesitate`, `stiff`, `heartsOn`, `starK`; Frisk offers first (3.0–4.0), Error freezes + glitch 0.4 (4.0–5.3), slow hold (5.2–6.6); scarf beat unchanged; lean stiffen 11.6–12.9 with glitch 0.3 then soft; hearts only when `heartsOn`; string star 15.0–17.6 drawn from Error's right fingertip to a 5×5 star above the pair, both look up.
- [ ] Verify: shots at t=4.6 (hesitate), t=12.2 (stiff), t=16.8 (star); portrait 430×900 at t=16.8.

### Task 5: Finish
- [ ] Full-cycle visual check landscape + portrait, no console errors.
- [ ] Commit on `feat/character-redesign`, merge to `main`, push (solo project → GitHub Pages updates).
