# Midnight Bakery Blasters — Build Plan

## Brief & Decisions
- **Theme:** Zap rogue meringue puffs and rogue macarons off the display racks before the morning rush hits.
- **Game type:** Fixed-screen shooting gallery (aim with mouse, click to shoot).
- **Round length:** 60 seconds (high-score chase, compact end overlay at `0:00` with Final Score + Restart button).
- **Pastry behavior:** Slide/pop up from behind the rack, pause briefly, then drop back down.
- **Scoring:** No penalty on misses. Tiny macarons and golden croissants are worth more than standard meringue puffs.
- **Feel & visuals:** Custom bakery reticle + brief zap flash and crumb burst on hit.
- **Viewport:** Fixed 960×540 aspect ratio scaled to fit desktop, with a friendly `"Best on a computer"` message on phone-sized screens.
- **Leave for later:** Sound effects (Web Audio API), sugar-rush combos, multi-tier shelves, local high-score storage.

## Technical Rules
- One single file called `index.html` containing all HTML, CSS, and JavaScript.
- No libraries, no frameworks, no downloads, no external image or sound files.
- Draw with the HTML `<canvas>` and make future sounds with the Web Audio API.
- Must run by double-clicking `index.html` (no server, no install).

---

## Step 1: First Playable (Scene + Core Action Only)
Build the fixed 960×540 midnight bakery canvas scaled cleanly on desktop, draw the display rack, draw your custom reticle, and get meringue puffs, tiny macarons, and golden croissants sliding up from behind the rack, pausing briefly, ducking back down, and bursting with a zap flash and crumbs when clicked. No score, no timer, no health, and no end/result overlay yet.

### Acceptance Checks
- [ ] Double-clicking `index.html` opens the bakery scene in your browser with no broken-image icons or console errors blocking the canvas.
- [ ] Moving the mouse moves the custom reticle smoothly across the rack, and clicking a popped-up pastry makes it vanish with a brief zap flash and crumb burst.
- [ ] Unclicked pastries stay up for a short moment and then slide back down behind the rack on their own.

---

## Step 2: The Full Game (Scoring, 60s Timer, End Overlay, Restart)
Add the live score counter (with higher point values for tiny macarons and golden croissants, and zero penalty on misses), the 60-second countdown timer, the compact end-of-round overlay at `0:00` showing final score and a **Restart** button, and full state reset so a new round starts with clean timers, score `0`, and no leftover pastries.

### Acceptance Checks
- [ ] Clicking meringue puffs, tiny macarons, and golden croissants raises the live score, and the tiny macarons/golden croissants visibly award more points than standard puffs while clicking empty rack space costs nothing.
- [ ] The timer counts down from `60` toward `0`, and when it hits `0:00` the compact overlay appears with your final score and a **Restart** button.
- [ ] Clicking **Restart** hides the overlay, resets the score to `0` and timer back to `60`, and lets you immediately shoot newly popping pastries.

---

## Step 3: Ready to Share (Polish, Controls, Credits, Mobile Guard)
Set the browser tab title to `Midnight Bakery Blasters`, add a concise on-screen controls line (`Aim with mouse · Click to zap`) and credits line, and add a friendly `"Best on a computer"` message on narrow/phone-sized viewports where the fixed-aspect gallery isn't ideal.

### Acceptance Checks
- [ ] The browser tab displays **Midnight Bakery Blasters**, and the page shows a short controls line and credits line without crowding the rack.
- [ ] Resizing the browser window on desktop scales the 960×540 scene cleanly without clipping buttons or overlays.
- [ ] Narrowing the window to phone width (or viewing in DevTools mobile size) reveals the friendly `"Best on a computer"` message instead of a broken, cramped layout.