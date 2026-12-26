# Lighthouse on a cliff in a storm: working notes

## 1. The bar
Read about, plus what I already know of them. I did not open the original photo files.
- **Jean Guichard, La Jument series (21 Dec 1989).** Shot from a helicopter. One tower, one wave, one moment. Check: spray at least half the tower's height; the tower is the only upright in frame; a small sign of people gives scale.
- **"The Technical Art of Sea of Thieves" (SIGGRAPH 2018 talk).** Water colour blends a deep colour with a subsurface colour, driven by view, sun and a wave-peak mask; foam comes from wave chop, lingers and then disperses, and increases in storms. Check: foam starts on crests and trails behind them; green light only in thin crests.
- **South Stack, Anglesey.** Tower about 28 m, one white flash every 10 s, revolving first-order lens. Check: tower about 28 m to the vent; a slow, regular flash.

## 2. Techniques (amateur flaw > technique > what you see)
1. Leaning tower, tiny subject > vertical lens shift, 40 degree lens at 150 m > tower sides stay parallel, headland fills the width
2. Lumpy noise rock > bedding planes + joint sets, each block on its own tilted plane > ledges, corners, overhangs
3. Toy scale > human-scale cues > 1.15 m gallery rail, door, lit rooms, cottage, grass
4. Sine-wave sea > 10 summed Gerstner waves, 3-82 m long, total steepness kept under 1 > sharp crests, flat troughs, no folding
5. Foam painted at random > Jacobian whitecaps sampled now and 0.7 / 1.7 / 3 s ago > foam is born on crests and left behind
6. Blue plastic water > Fresnel reflection + crest-only subsurface light + reflected cliff > dark water, green only in thin crests
7. Smoke-puff splashes > ballistic spray with drag, noise-eroded sprites, depth-soft edges > ragged crown, hang, wind drift
8. Cone-mesh beam > closed-form in-scatter of a Gaussian shaft > smooth beam that brightens as it swings toward you
9. Flat sky > ray-marched Perlin-Worley cloud deck with directional light > lumps with a lit and a dark side
10. White sticks for rain > motion-blurred streaks, lit by the beam > slanted rain that turns gold inside the shaft
11. Everything mid-grey > key/fill ratio, light tower on dark cloud, one warm accent > the lamp is the first thing you see
12. Random events > choreographed timing > sea hits at 2.9 s, lightning at 4.3 s, beam faces the lens at 6 s (scene clock)

## 3. Rounds (worst first; what fixed it)
**Round 0, structure:** cliff, tower and lens accepted.

**Round 1**
- No rain or spray at all: quads were back-face culled > double-sided
- Sky was a flat camouflage pattern > ray-marched volume (also fixed the wrong camera position in the sky pass)
- Lightning whited out the frame > flash energy cut

**Round 2**
- Sea was salt-and-pepper glints, wormy ripples, teal plastic > lower normal strength, darker body, lingering whitecaps, wind streaks
- Haze hid the cliff foot > less fog and mist
- Tower base hung over the turf > ground graded up to the plinth

**Round 3**
- Flat, milky values > lower fill, stronger key, S-curve
- Hairy beam > smooth core, mist drifting along the shaft
- Out-of-focus clouds > distance-guided steps, denser edges
- Pale "mortar" outlines on wet rock > highlight clamped and occluded
- My first rock fix made honeycomb lumps: rejected > one tilted plane per joint block

**Round 4**
- Beam facing us buried the lantern and browned the sky > near-lamp fade, less glow
- Lightning landed on the beam flash > strikes moved between flashes
- Dark fringe on wave crests > depth-aware upsample of the half-size spray buffer

**Round 5**
- A near wave showed a cut edge > steepness lowered, sea mesh now starts behind the camera
- Dotted cloud edges > wider sky filter
- Lamp glitter turned rust brown as the beam left > the glitter shrinks instead of dimming
- Wide windows showed the edge of the set > portrait frame, centred

## 4. Left as is
- A low bank of spray mist always sits at the cliff foot, so the waterline is rarely clean.
- Spray is sprites, not fluid: at full size the thin top of a plume can look like cut-out flecks.
- The far coast at left is a flat haze shape.
