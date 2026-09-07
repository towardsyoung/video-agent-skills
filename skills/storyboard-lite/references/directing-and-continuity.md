# Directing, Acting, and Continuity

Use this reference for scene maps, first-frame blocking, dialogue acting, physics, lighting, and multi-shot continuity.

Write all generated directing, acting, blocking, physics, lighting, and audio instructions in Chinese unless the user explicitly requests another language. Structural prompt headings may remain in English.

## First Frame

Unless the user explicitly requests an empty opening:

- The first visible frame already contains every character and critical prop required at the opening. A scripted later entrance remains a later entrance.
- Everyone starts in the correct screen position, world position, state, facing, and gaze.
- The main spatial relationship is immediately readable.
- Do not spend the opening on an empty landscape, random insert, or delayed reveal.

For a complex action, start from a strong readable state such as mid-throw, mid-impact, mid-run, or a door already beginning to break. Separate the approach or wind-up when it overloads the beat.

## Spatial Blocking

For every important subject, define:

- Frame-left, frame-right, center, foreground, midground, or background.
- World position relative to a fixed location anchor.
- Measurable distance when proximity matters.
- Torso direction.
- Gaze target.
- Movement direction and destination.
- Correct prop hand and contact.

Body direction and eye direction are separate. Avoid weak placement such as `near`, `beside`, or `around` when the exact relationship matters.

## Acting

Acting is behavior under pressure, not an emotion display.

For each active character, determine:

1. Objective: what they want from a specific partner now.
2. Obstacle and stakes: what blocks them and the cost of failure.
3. Tactic: the physical and verbal method used now.
4. Beat change: the visible moment the tactic changes.
5. Subtext: what the body fails to hide while the text says something else.

Write visible evidence:

- Listening reactions begin before the partner finishes when natural.
- A difficult answer has a micro-pause containing assessment or decision.
- Give the hands a real task: folding paper, wiping a glass, repairing, cooking, counting, gripping, sorting.
- Stopping that task is punctuation and should happen for a reason.
- Distance changes reveal pressure, refusal, dominance, or retreat.
- High status often appears as stillness, slower movement, quieter speech, and unbroken space ownership.
- Low status often appears as fidgeting, self-touch, broken rhythm, filler laughter, and permission-seeking gaze.
- Eye life includes target changes, micro-saccades, blink changes, eyes leading the head, and a live catchlight.
- State has inertia. Breath, tears, shaking, injury, wetness, dirt, fatigue, and posture do not reset after a line or cut.

For close-ups, reduce behavior to thought in the eyes, breath, jaw, throat, fingers, or a small posture shift. Avoid theatrical grimaces and eyebrow acting.

## Voice and Dialogue

- Paste the character's fixed voice prompt verbatim when they speak.
- Only quoted scripted text is spoken.
- Dialogue appears in AUDIO, not duplicated in ACTION.
- Non-speaking characters listen silently; lips do not move as if ad-libbing.
- A listener may react before a line ends.
- State voice, exact dialogue, speaking behavior, then after-line reaction.
- Duck ambience under important dialogue and restore it afterward.
- Use prior audio context only when needed for an edit seam; do not visualize inactive names or objects from that context.

## Physics

Add only applicable controls:

- Walking: heel contact, weight transfer, hip shift, toe push-off, body mass settling.
- Running: ground contact, torso lean, varied stride, opposing arm swing.
- Held objects: visible mass in shoulder, elbow and wrist; acceleration, deceleration and follow-through.
- Collision: contact point, body reaction, transferred momentum, fragments and settling.
- Cloth and hair: delayed response after body movement.
- Liquid and blood: gravity, viscosity, cling, smear, drip, pool and residue.
- Smoke, dust, snow, fire: wind direction, depth layers, accumulation and heat response.

No floating bodies, frictionless feet, weightless props, teleportation, rubbery collision, or object-state reset.

## Lighting

Define:

- Primary source.
- Direction and temperature.
- Camera side relative to the source.
- Shadow direction.
- Background brightness.
- Exposure priority and allowed highlights.

Use one consistent scene-level lighting logic. In a deliberate backlit shot, keep the camera on the shadow side and let rim light, bounce, eye glints, or speculars reveal detail. Do not let an inherited reference introduce an opposing key light.

## Single Take or Multi-Shot

Choose take structure during storyboard design. During grouping, preserve the storyboard’s shot boundaries and combine compatible consecutive shots into a controlled multi-shot generation request. A single continuous take is a deliberate shot design, not the default format for every video group. Follow the main skill’s grouping and single-shot exception rules.

Use a controlled multi-shot sequence when:

- The user requests cuts or montage.
- Geography, reaction, and detail cannot be shown clearly from one camera position.
- Different content classes require meaningfully different framing.
- A key insert, reverse angle, or simultaneous reaction is essential.

For every internal cut preserve:

- Active character list and exact count.
- Identity and visual state.
- Location geography and camera side.
- Screen direction, body orientation, and gaze target.
- Light direction.
- Wardrobe, wounds, dirt, wetness, props, prop hand, and object state.
- Action progress, breath, and emotional residue.

Never allow the model to invent unspecified cuts, people, props, or state changes.

## Shot-Level Checks

- All references listed are active and used.
- All opening subjects exist in frame one; later entrants appear at their assigned time.
- Character, prop, and crowd counts are exact.
- Positions, facing, gaze, landmark distance, and prop hand are unambiguous.
- Timing blocks are contiguous and total the declared duration.
- Each block has one primary action and no contradictory commands.
- Dialogue is exact and assigned to the correct speaker.
- Fixed voice identity is unchanged.
- Relevant physics and light direction are explicit.
- The final pose, gaze, hand, prop, sound, and state can connect to the next group.
