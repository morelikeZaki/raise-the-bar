# Keyword list: say the technique, not the wish

How to use it: look at what you got, find the flaw in the left column, and paste the middle column into your next message.
Don't paste a whole table at the start. In my test, 15 keywords pasted up front scored slightly below a plain request. The words
work best as fixes, after looking at the result.

The 3D table comes from ten keyword reels by @ali.builds.things, @simualtions3d and @twentyai.xyz. The other tables apply the
same idea to other formats and are standard craft terms, not from the reels.

---

## Any format or niche: let Claude write the list

> You are a senior [JOB, e.g. wildlife documentary editor]. List the 12 things that make amateur [THING] look amateur, worst first.
> For each: the flaw > the proper name of the technique that fixes it > what I will notice when it is fixed. No adjectives, only
> techniques I could search for. Then apply the 8 that matter most to this piece: [PIECE].

---

## 3D scenes and games (three.js, Blender)

Work down the table: shape first, glow last.

| What looks wrong | Say this | What you get |
|---|---|---|
| Boxy, sharp toy shapes | bevel + subdivision | smooth, rounded edges |
| A house or temple is just a box | procedural modeling / shape grammar | built piece by piece: logs, beams, railings |
| Flat ground, smooth rocks | noise displacement; signed distance fields for cliffs | hills, cracks, real cliffs |
| Ball-on-a-stick trees | fractal branching / space colonization | real branches |
| Sparse, copy-paste nature | GPU instancing, instanced foliage, alpha-masked leaves | thousands of leaves, grass, petals |
| An empty world | world dressing | lamps, flags, people, clutter |
| Everything looks like plastic | PBR materials + roughness map | wood looks like wood, chrome splits from rust |
| Surfaces too smooth close up | normal mapping; parallax occlusion mapping for roads | cracks, grain, bumps |
| Everything looks brand new | weathering | moss, rust, worn paint |
| Dull car paint | clearcoat flake shader + dynamic reflections | gloss that mirrors the world |
| Objects seem to float | soft directional shadows (PCSS), cascaded shadow maps | things sit on the ground |
| Corners look flat | ambient occlusion | darker gaps and contact points |
| Light feels fake | global illumination, image-based lighting | the sky lights everything, colors bounce |
| Leaves, paper, cloth look solid | subsurface scattering / translucency | light glows through |
| Glass looks like grey plastic | glass transmission + refraction | glass that bends what is behind it |
| Water is a blue sheet | Gerstner waves + Jacobian foam (sea); flow map (river, waterfall) | swell, white crests, current |
| Can't see into the water | refraction + depth absorption + caustics | visible bottom, dancing light |
| Still water has no mirror | planar reflection | the scene doubled |
| Boats cut through the waves | buoyancy | ships climb and roll |
| The air is empty | volumetric light (god rays), height fog, volumetric clouds | sunbeams, haze, depth |
| No life in the scene | GPU particle system, wind simulation, cloth simulation | snow, petals, spray, moving sails |
| Smoke looks like white balls | volumetric smoke, soft particles, heat haze distortion | smoke that catches light |
| Creatures and arms look stiff | inverse kinematics | they reach and grab |
| Things vanish when hit | Voronoi fracture | they break into pieces |
| Fire and lamps look painted | emissive materials + bloom | they really glow |
| Fast things don't feel fast | per-object motion blur | speed, with the hero sharp |
| Colors look like a video game | ACES filmic tone mapping + color grading | film contrast |
| The eye doesn't know where to look | depth of field, Fresnel rim light | the subject separates |

**Only want seven?** Across the ten reels these ideas kept coming back: built geometry, instancing, PBR materials, soft shadows with
ambient occlusion, volumetric light, particles, and tone mapping with bloom.

---

## AI images and thumbnails

| What looks wrong | Say this |
|---|---|
| Waxy "AI" skin | visible pores and fine hair, unretouched, hard side light |
| Flat light | one motivated key light, name its direction and color, deep falloff |
| No focus | 85mm lens, f/1.8, one subject, background two stops darker |
| Busy frame | one focal point, negative space on the [left/right], 3 elements at most |
| Unreadable at phone size | must read at 160 px wide: subject fills 40-60% of the frame, 0-4 words |
| Weak contrast | complementary palette, name 2 colors and 1 accent; check it in grayscale |
| No story | a frozen moment one second before something happens |
| Stock-photo feel | candid documentary photo, imperfect framing, specific place and time of day |

## AI video clips

| What looks wrong | Say this |
|---|---|
| Random drifting camera | one named move: slow dolly in, locked-off tripod, handheld follow, crane up |
| Too much happens | one shot, one action, one subject |
| Faces and objects morph | start from a still image (image-to-video), keep it short, small movement |
| Floaty motion | weight and contact: feet plant, dust kicks up, cloth lags behind the body |
| Clips don't match | same lens, light direction, palette and time of day in every prompt |
| Looks generated | real camera limits: shutter blur, slight focus breathing, natural exposure shift |

## Short-form video edits

| What feels wrong | Say this |
|---|---|
| Slow start | cold open: the strangest visual moving on frame 1, no intro |
| People leave after 5 seconds | open loop: raise the question early, pay it off at the end |
| Picture and voice don't match | literal B-roll: show the noun as it is said, cut on the word |
| Same energy all the way | pattern interrupts, varied shot lengths, one breath before the payoff |
| Dead air | J-cuts and L-cuts, breaths trimmed on the waveform, never through a word |
| Captions fight the picture | 1-3 words at a time, one keyword color, clear of the app's buttons |
| Weak ending | end on the payoff, or loop the last line into the first |

## Scripts and stories

| What reads wrong | Say this |
|---|---|
| Generic hook | concrete anomaly: a specific person, object or number that shouldn't be true |
| "And then... and then" | but / therefore causality between every beat |
| Tells instead of shows | concrete nouns, active verbs, one image per sentence |
| No tension | stakes by line 3: who loses what if this goes wrong |
| Everything explained too early | withhold the answer, plant a clue, reveal late |
| Sounds like AI | read-aloud test, contractions, uneven sentence lengths, no "not X, but Y", no summary ending |
| Made-up detail | two sources per claim; mark anything unverified |

## Long-form video

| What feels wrong | Say this |
|---|---|
| The title promise arrives late | confirm the promise in the first 15 seconds |
| Sagging middle | escalation: each segment beats the last; best one last, second best first |
| Segments feel separate | a through-line question, and a bridge that opens the next loop before closing this one |
| Wall-to-wall talking | let natural sound and interviews breathe; music drops out before the big moment |
| No reset | a new location, voice or visual style every 60-90 seconds |

## Motion graphics

| What looks wrong | Say this |
|---|---|
| Robotic movement | ease-out on entry, ease-in on exit, custom bezier curves, no linear moves |
| Everything moves at once | staggered entrances 40-80 ms apart, one lead element |
| No weight | anticipation, overshoot and settle, follow-through |
| Hard jumps between scenes | match cut, shared-element transition, mask wipe |
| PowerPoint feel | a grid, one type family in 2 weights, a 3-color palette, motion blur |

## Websites and landing pages

| What looks wrong | Say this |
|---|---|
| Looks like every AI site | commit to one art direction; ban purple gradients, Inter, three equal cards |
| Weak hierarchy | type scale of 1.333 or more, one dominant element per screen |
| Cramped or random spacing | 8-point spacing system, 12-column grid, generous section padding |
| Timid colors | one dominant color, one sharp accent, tinted neutrals, contrast of 4.5:1 |
| Feels dead | one staged page-load reveal, hover and focus states, no scattered effects |
| Breaks on phones | check at 390, 768 and 1440 px, 44 px touch targets, no sideways scroll |
| Vague copy | real copy: what it does, for whom, the proof; no lorem ipsum |

## App screens

| What feels wrong | Say this |
|---|---|
| Works only when everything is perfect | design the empty, loading, error, offline and very-long-text states |
| Dead taps | press states, spring physics, haptics, a response within 100 ms |
| Boring loader or toggle | a real-object metaphor: the control behaves like the thing it stands for |
| Fake glass | refraction, edge highlight and a live background, not only blur |

## Sound, music and voice

| What sounds wrong | Say this |
|---|---|
| Cheap effects | real recorded foley, layered: transient + body + tail |
| Sounds pasted on | match the room: same reverb, distance and stereo position as the picture |
| Music buries the voice | sidechain ducking, a dip at 2-4 kHz in the music, -14 LUFS, -1 dBTP |
| Constant noise | dynamic contrast, and silence before the biggest hit |
| Flat voiceover | direct it line by line: pace, pause, stressed word |

## Articles, emails and sales copy

| What reads wrong | Say this |
|---|---|
| Slow start | lead with the conclusion (BLUF) |
| Vague claims | a number, a name or an example for every claim |
| About you, not them | one reader, one problem, one next step |
| Padded | cut 30%, one idea per paragraph, verbs instead of nouns |

## Slides, documents and charts

| What looks wrong | Say this |
|---|---|
| Topic titles | action titles: the takeaway as a full sentence |
| Bullet walls | one idea per slide, a visual that proves the title |
| Confusing chart | direct labels, no legend, gray for everything except the point |

## Code and apps

| What goes wrong | Say this |
|---|---|
| Demo that breaks | handle empty, huge, wrong and slow inputs; show me each one running |
| "It should work" | run it, use it like a user, and show me the output |
| Overbuilt | the simplest design that meets these requirements, no extra features |
| Hides problems | fix the root cause, no silent fallbacks, tell me what is untested |
