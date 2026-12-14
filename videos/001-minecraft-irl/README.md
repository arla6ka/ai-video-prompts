# 001 · Minecraft IRL

Minecraft mobs filmed like early-2000s camcorder home video. Five 10-second shots, cut together into one reel.

## How it was made

1. **Character sheet.** Feed a reference image of the mob (the Minecraft Wiki render works) to `gpt-image-2` image edit with the sheet prompt below. 1536x1024, quality high. One sheet per mob.
2. **Video.** Give the sheet to the video model as `@Image1` with the scene prompt. 10 s, 4:3.
   - Creeper, Iron Golem, Enderman, Villager: **MAGI-2** reference-to-video on fal (`sand-ai/magi-2/reference-to-video`).
   - Ghast: **Seedance 2.5** (480p, audio on).
3. **Edit.** Cut 1 to 2 second beats from each clip, keep the music running from the first frame. Song: Meyhem Lauren & Action Bronson, "Black Pinot".

The sheet prompts are generic. Swap the description after "the uploaded reference image:" and they work for any blocky character.

| Shot | Mob | Video model | Prompt |
|-|-|-|-|
| 1 | Creeper | MAGI-2 | [scenes/01-creeper.txt](scenes/01-creeper.txt) |
| 2 | Iron Golem | MAGI-2 | [scenes/02-golem.txt](scenes/02-golem.txt) |
| 3 | Enderman | MAGI-2 | [scenes/03-enderman.txt](scenes/03-enderman.txt) |
| 4 | Villager | MAGI-2 | [scenes/04-villager.txt](scenes/04-villager.txt) |
| 5 | Ghast | Seedance 2.5 | [scenes/05-ghast.txt](scenes/05-ghast.txt) |

Tips that made the difference:
- Give the real height in metres. Without it the mobs come out toy-sized.
- One continuous shot, one creature, and a LOGIC RULES block. It stops the model from adding a second creeper or letting the explosion happen twice.
- Lock the camera position ("the camera never leaves the porch"). Handheld zooms read as real, walking cameras drift.
- The Villager's emeralds are a second reference image (`@Image2`), made with `gpt-image-2` from [sheets/emerald.txt](sheets/emerald.txt). Without it the model draws green cubes.

## Scene prompts

### 01-creeper

```text
@Image1 — exact appearance of the Creeper: green body with NO arms, four short square legs, square head with the black frowning face, flat green pixel textures. Preserve the exact character design throughout the entire video, rendered as a heavy, physically real object in the real world with real weight, real shadows and real reflections in the puddles. It is 1.70 metres tall, its head level with the young man's shoulders.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
ENVIRONMENT: A narrow urban alley between brick buildings on an overcast, drizzly day. Wet asphalt with puddles. The brick wall on the RIGHT side of the alley is covered in a big colourful graffiti piece.
CHARACTERS: A young man in a black hoodie stands at the RIGHT wall, spray-painting, his back to the alley. @Image1 stands far down the alley.
MOOD: A quiet afternoon that goes wrong in one second.
TIMELINE:
[0:00–0:04]
The camera films from behind the corner of a building at the alley entrance, at a slight diagonal. The corner of the brick wall is visible in the near left foreground. The young man paints. Far behind him the creature shuffles toward him along the right wall: its four short legs take small, quick, heavy steps, its body sways slightly side to side, its feet splash in the puddles and leave wet prints. The camera makes a slow, unsteady zoom toward it.
[0:04–0:06]
The creature stops right behind the young man and hisses. Its body swells a little and flashes white twice. The young man freezes, spray can still in his raised hand, and slowly turns his head.
[0:06–0:10]
The explosion is a real demolition blast, not a movie fireball: one blinding white flash, a hard shockwave that ripples the puddles and shakes the camera, then a thick grey cloud of brick dust and concrete powder rolling down the alley. Real bricks and chunks of mortar fly out and bounce and skid across the wet asphalt with real weight. Small green blocky pieces of the creature scatter among them. A car alarm starts in the distance. Pigeons burst off the rooftops.
The young man is thrown sideways off his feet and lands hard on the wet asphalt against the right wall, rolls once and stays down, coughing, covered in grey dust, unhurt. The camera operator flinches, the picture jerks and drops for a moment, then lifts back up and zooms shakily into the dust: a big round hole has been blown through the right wall, right where the creature stood, through the graffiti.
LOGIC RULES: Everything happens at the right wall. The young man stays on the right side of the alley. The hole appears exactly where the creature exploded. The creature explodes exactly once and is gone after it. Only one creature. It never has arms. The camera never walks into the alley. All motion obeys real weight and gravity.
SOUND: Spray can hissing, drizzle, small heavy footsteps splashing, a fuse-like hiss, one deep concussive boom that clips the camera microphone, bricks clattering, a distant car alarm, pigeons flapping, the young man coughing. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering. No fireball.
Stable character appearance throughout. No morphing. No deformation.
```

### 02-golem

```text
@Image1 — exact appearance of the Iron Golem: blocky grey iron body, long nose, red eyes, very long arms reaching its knees, green vines, flat pixel textures. Preserve the exact character design throughout the entire video, rendered as a physically real iron object in the real world that weighs about 1,000 kilograms. It is 2.70 metres tall.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
ENVIRONMENT: An outdoor public basketball court in a city park in late-afternoon sun. Cracked asphalt, faded lines, one hoop on a metal pole with a glass backboard, an orange rim and a worn white net.
CHARACTERS: @Image1 holds a basketball in both hands at the three-point line. Four teenagers in t-shirts and shorts stand on the court.
MOOD: Teenagers who just let the wrong player into their pickup game.
TIMELINE:
[0:00–0:03]
The camera films from a bench outside the court, through the chain-link fence, at a slight diagonal, with the creature and the hoop in frame. The creature runs at the hoop holding the ball in both hands, heavy steps cracking the asphalt. It jumps and slams the ball down through the rim with both hands and hangs on the rim.
[0:03–0:07]
Still hanging on the rim, its full iron weight pulls the hoop down: the pole creaks and bends forward, slowly at first, then faster, and the creature falls together with the whole hoop, still holding the rim, all the way to the ground. It crashes onto the asphalt with the backboard and pole on top of it. The backboard glass shatters, dust and asphalt chips jump, the ground shakes.
The camera tilts down and follows it all the way down, zooming in abruptly on the crash.
[0:07–0:10]
The creature lies on the ground under the bent pole for a moment, then pushes the backboard off and sits up, still holding the torn rim with the net attached. The ball rolls away. The teenagers stand frozen.
LOGIC RULES: The creature holds the ball until the dunk; it never throws it. It never lets go of the rim while falling: the hoop and the creature fall together in one continuous motion. Only one ball, one hoop, one creature. The camera stays behind the fence.
SOUND: Heavy metal footsteps, asphalt cracking, the ball through the net, a long metal creak, glass shattering, a huge metal crash, the chain-link fence rattling, birds. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering. No fireball.
Stable character appearance throughout. No morphing. No deformation.
```

### 03-enderman

```text
@Image1 — exact appearance of the Enderman: very tall, very thin black body, arms and legs as thin as broom handles, small black cube head with two purple eyes, flat pixel textures. Preserve the exact character design throughout the entire video, rendered as a physically real object in the real world. It is 2.90 metres tall.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
ENVIRONMENT: A golf putting green on a sunny afternoon. A normal small golf hole with a red flag on a flagstick. A white golf cart at the edge of the green.
CHARACTERS: @Image1 stands on the green holding a normal putter behind a white golf ball, five metres from the hole. Two middle-aged golfers in polo shirts watch from the far edge of the green.
MOOD: A sore loser who cheats and acts like nothing happened.
TIMELINE:
[0:00–0:04]
The camera films from beside the golf cart at a slight diagonal, with the creature, the ball and the hole all in frame. The creature putts. The ball rolls toward the hole, slows down and stops completely about thirty centimetres short of the hole.
[0:04–0:07]
The creature instantly teleports, with a tiny puff of purple square particles, to stand right beside the stopped ball. It nudges the ball into the hole with the tip of its putter. The ball drops into the cup. The camera makes an abrupt zoom toward the hole.
[0:07–0:10]
The creature instantly teleports back, with another tiny purple puff, to exactly where it putted from, and stands still holding the putter as if nothing happened. The camera whip-pans to the two golfers, who look at each other.
LOGIC RULES: The ball stops before the hole and stays still until the creature nudges it. The creature teleports exactly twice: to the ball, then back to its starting spot. Each teleport is instant, it never walks. Only one creature, one ball, one hole.
SOUND: Birds, light wind, the putter tapping the ball, the ball rolling on grass, a short soft whoosh on each teleport, a small tap, the ball dropping into the cup. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering.
Stable character appearance throughout. No morphing. No deformation.
```

### 04-villager

```text
@Image1 — exact appearance of the Villager: brown robe, arms folded together in front of its chest, big head with a long nose, one unibrow and green eyes, flat pixel textures. Preserve the exact character design throughout the entire video, rendered as a physically real object in the real world. It is 1.95 metres tall.
@Image2 — exact appearance of the emeralds: real cut emerald gemstones in the tall pointed octagon shape shown, deep translucent green, glossy facets, about 4 cm tall. They are real gemstones, not cubes.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
ENVIRONMENT: A supermarket checkout under flat fluorescent light. Conveyor belt, card terminal, a metal counter, shelves of snacks behind.
CHARACTERS: @Image1 stands at the checkout with its arms folded and a loaf of bread on the belt, its face turned toward the cashier in three-quarter view. A tired cashier, a real woman in her forties in a store polo shirt, stands behind the counter.
MOOD: A customer who pays the only way it knows.
TIMELINE:
[0:00–0:03]
The camera is held by the next customer in line, at a slight diagonal so the creature's face is visible in profile. Their shopping basket is in the near foreground. The cashier scans the bread with a beep and points at the card terminal.
[0:03–0:06]
The creature leans forward. Three emeralds from @Image2 drop from its folded arms onto the metal counter, bounce and clatter to a stop, catching the light. The camera makes an abrupt zoom toward the emeralds.
[0:06–0:10]
The cashier picks up one emerald, holds it up to the light and squints at it, then looks slowly up at the creature. The creature makes one low "hmm" and nods once. The camera whip-pans to the cashier's face as she sighs and drops the emeralds into the cash drawer.
LOGIC RULES: The arms stay folded together the whole time; it never holds a card or cash. Exactly three emeralds, always the shape from @Image2. The cashier is a real human woman. Only one creature.
SOUND: Supermarket ambience, the scanner beep, three gems clattering on metal, one low "hmm", the cash drawer closing. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering.
Stable character appearance throughout. No morphing. No deformation.
```

### 05-ghast

```text
REFERENCES
@Image1 — Exact appearance reference for the Ghast. Preserve 100% of its look: big white cube body with a sad face and nine straight white tentacles hanging below, flat pixel textures, colours and every distinctive visual detail.
The Ghast's cube is as big as a house.
There is exactly one Ghast in the scene.
FORMAT
10 seconds. 4:3 aspect ratio. Ultra-photorealistic live-action footage.
ONE CONTINUOUS SHOT. No cuts or transitions.
STYLE
Candid early-2000s MiniDV camcorder home video. Low resolution, edge-sharpening halos, oversaturated colors, blown-out highlights, crushed blacks, a slightly greenish auto white balance and faint chroma noise.
Raw, authentic handheld footage, as if a neighbour on a front porch is filming.
Natural handheld shake, imperfect framing with a slight horizon tilt, spontaneous camera reactions, abrupt handheld zooms, slight autofocus hunting and realistic motion blur.
No stabilization, no cinematic tracking movements, no artificial slow motion.
COLOR
Warm dusk, orange sky, realistic skin tones, natural shadows and slightly imperfect camera exposure.
No cinematic color grading.
ENVIRONMENT
A quiet suburban street at dusk. Houses with lawns. A silver sedan parked in a driveway across the street.
A middle-aged man in a bathrobe waters his front lawn with a garden hose.
The Ghast from @Image1 floats above the roofs across the street, its nine tentacles hanging below.
CAMERA POSITION — CRITICAL
The camera is held by a neighbour standing on a front porch across the street.
The wooden porch railing remains visible in the near foreground.
All zooms are performed from the porch.
The camera NEVER leaves the porch.
TIMELINE
[0:00–3:00]
The man waters his lawn. The Ghast floats slowly over the roof across the street with its eyes closed.
[3:00–6:00]
The Ghast opens its eyes and mouth, lets out a high crying screech and shoots one fireball of real orange fire and black smoke down at the silver sedan.
The fireball hits the sedan. A real explosion of fire and black smoke flips the car onto its roof, burning.
The camera reacts with a spontaneous handheld shake and a brief startled zoom.
[6:00–10:00]
The man in the bathrobe does not run. He calmly turns the garden hose toward the burning car and sprays it, standing still.
The Ghast drifts slowly away over the roofs.
AUDIO
Only natural sounds of visible actions and the location.
Evening suburban ambience, the garden hose hissing, a high crying Ghast screech, the whoosh of the fireball, one heavy explosion, metal crashing, crackling fire.
No music. No dialogue. No voiceover.
CONSTRAINTS
The entire video must be filmed handheld.
ONE CONTINUOUS SHOT.
Only one fireball. The sedan lands upside down and stays upside down.
The man never runs.
The porch railing must remain visible in the foreground.
The Ghast keeps exactly the same size and look from @Image1 for the whole shot.
No additional Ghasts, no subtitles.
Realistic anatomy, object physics and physical interactions.
No morphing. No deformation.
```

## Character sheet prompts

### creeper

```text
Create a highly consistent professional character reference sheet based exclusively on the character in the uploaded reference image: the Minecraft Creeper: NO arms, a tall green body on four short square legs, a square head with the black frowning face, flat green pixel textures.
Preserve the exact game look: the same blocky cube shapes, proportions, colours, face, pixel texture layout as in the image. Clean flat pixel-art textures on clean cubes, exactly like the game. Do not add realistic detail, wear, rust, dirt or scratches.
Do not redesign or beautify the character.
Do not create different versions of the same character.
The entire sheet must depict ONE consistent individual. Create a clean studio character sheet containing:
1. full-body front view;
2. full-body three-quarter view;
3. full-body side profile;
4. full-body back view;
5. large facial three-quarter close-up;
6. frontal facial close-up;
7. detailed eye / upper-face close-up;
8. torso detail;
9. arm / hand detail;
10. foot detail.
Keep body proportions identical across all views.
Use a simple neutral grey studio background with soft even lighting.
No cinematic environment. No dramatic shadows. No props. No text labels. No captions. No numbers. No additional people. No duplicate characters inside individual panels.
The result should look like a professional film-production character reference board designed for visual continuity and AI video generation.
```

### golem

```text
Create a highly consistent professional character reference sheet based exclusively on the character in the uploaded reference image: the Minecraft Iron Golem.
Preserve the exact game look: the same blocky cube shapes, proportions, colours, face, long nose, long arms reaching its knees, green vines and pixel texture layout as in the image. Clean flat pixel-art textures on clean cubes, exactly like the game. Do not add realistic detail, wear, rust, dirt or scratches.
Do not redesign or beautify the character.
Do not create different versions of the same character.
The entire sheet must depict ONE consistent individual. Create a clean studio character sheet containing:
1. full-body front view;
2. full-body three-quarter view;
3. full-body side profile;
4. full-body back view;
5. large facial three-quarter close-up;
6. frontal facial close-up;
7. detailed eye / upper-face close-up;
8. torso detail;
9. arm / hand detail;
10. foot detail.
Keep body proportions identical across all views.
Use a simple neutral grey studio background with soft even lighting.
No cinematic environment. No dramatic shadows. No props. No text labels. No captions. No numbers. No additional people. No duplicate characters inside individual panels.
The result should look like a professional film-production character reference board designed for visual continuity and AI video generation.
```

### enderman

```text
Create a highly consistent professional character reference sheet based exclusively on the character in the uploaded reference image: the Minecraft Enderman: very tall, very thin black body, very long straight thin black arms and legs, a small black cube head with two purple eyes, flat pixel textures.
Preserve the exact game look: the same blocky cube shapes, proportions, colours, face, pixel texture layout as in the image. Clean flat pixel-art textures on clean cubes, exactly like the game. Do not add realistic detail, wear, rust, dirt or scratches.
Do not redesign or beautify the character.
Do not create different versions of the same character.
The entire sheet must depict ONE consistent individual. Create a clean studio character sheet containing:
1. full-body front view;
2. full-body three-quarter view;
3. full-body side profile;
4. full-body back view;
5. large facial three-quarter close-up;
6. frontal facial close-up;
7. detailed eye / upper-face close-up;
8. torso detail;
9. arm / hand detail;
10. foot detail.
Keep body proportions identical across all views.
Use a simple neutral grey studio background with soft even lighting.
No cinematic environment. No dramatic shadows. No props. No text labels. No captions. No numbers. No additional people. No duplicate characters inside individual panels.
The result should look like a professional film-production character reference board designed for visual continuity and AI video generation.
```

### villager

```text
Create a highly consistent professional character reference sheet based exclusively on the character in the uploaded reference image: a Minecraft Villager: brown robe, arms always folded together in front of its chest, a big head with a long nose, one unibrow and green eyes, flat pixel textures.
Preserve the exact game look: the same blocky cube shapes, proportions, colours, face, pixel texture layout as in the image. Clean flat pixel-art textures on clean cubes, exactly like the game. Do not add realistic detail, wear, rust, dirt or scratches.
Do not redesign or beautify the character.
Do not create different versions of the same character.
The entire sheet must depict ONE consistent individual. Create a clean studio character sheet containing:
1. full-body front view;
2. full-body three-quarter view;
3. full-body side profile;
4. full-body back view;
5. large facial three-quarter close-up;
6. frontal facial close-up;
7. detailed eye / upper-face close-up;
8. torso detail;
9. arm / hand detail;
10. foot detail.
Keep body proportions identical across all views.
Use a simple neutral grey studio background with soft even lighting.
No cinematic environment. No dramatic shadows. No props. No text labels. No captions. No numbers. No additional people. No duplicate characters inside individual panels.
The result should look like a professional film-production character reference board designed for visual continuity and AI video generation.
```

### ghast

```text
Create a highly consistent professional character reference sheet based exclusively on the character in the uploaded reference image: the Minecraft Ghast: a big white cube with a sad closed-eyes face and nine straight white tentacles hanging below, flat pixel textures.
Preserve the exact game look: the same blocky cube shapes, proportions, colours, face, pixel texture layout as in the image. Clean flat pixel-art textures on clean cubes, exactly like the game. Do not add realistic detail, wear, rust, dirt or scratches.
Do not redesign or beautify the character.
Do not create different versions of the same character.
The entire sheet must depict ONE consistent individual. Create a clean studio character sheet containing:
1. full-body front view;
2. full-body three-quarter view;
3. full-body side profile;
4. full-body back view;
5. large facial three-quarter close-up;
6. frontal facial close-up;
7. detailed eye / upper-face close-up;
8. torso detail;
9. arm / hand detail;
10. foot detail.
Keep body proportions identical across all views.
Use a simple neutral grey studio background with soft even lighting.
No cinematic environment. No dramatic shadows. No props. No text labels. No captions. No numbers. No additional people. No duplicate characters inside individual panels.
The result should look like a professional film-production character reference board designed for visual continuity and AI video generation.
```

### emerald (Villager prop, text-to-image)

```text
Product photo of three real emerald gemstones lying on a plain light grey background. Each one has the exact silhouette of the Minecraft emerald item: a tall vertical octagon, pointed at top and bottom, wider in the middle, with a lighter bevelled facet border around a flat central table. Real cut gemstone material: deep translucent emerald green, glossy polished facets, light passing through it, sharp specular highlights, natural inclusions. About 4 cm tall each. Soft daylight, realistic shadows. No text, no pixels, no cubes.
```

---

Fan-made. Minecraft is a trademark of Mojang / Microsoft. Not affiliated.
