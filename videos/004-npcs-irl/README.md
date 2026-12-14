# 004 · NPCs IRL

Four game NPCs in ordinary jobs and errands, filmed like early-2000s camcorder home video. Four 10-second shots, cut together into one reel.

## How it was made

1. **Character sheets.** Feed a reference image of the character to `gpt-image-2` image edit with the sheet prompt below. 1536x1024, quality high. The Villager sheet and its emerald prop are the same prompts as video 001.
2. **Video.** Give the sheet to `MAGI-2` reference-to-video on fal (`sand-ai/magi-2/reference-to-video`) as `@Image1` with the scene prompt. 10 s, 4:3, 30 FPS.
3. **Edit.** Cut short beats (mostly 1 to 3 seconds) from each clip and keep the music running from the first frame. Song: Westside Gunn, "Eggz".

| Shot | Character | Video model | Prompt |
|-|-|-|-|
| 1 | Skyrim guard | MAGI-2 | [scenes/01-guard.txt](scenes/01-guard.txt) |
| 2 | Minecraft Villager | MAGI-2 | [scenes/02-villager.txt](scenes/02-villager.txt) |
| 3 | Toad | MAGI-2 | [scenes/03-toad.txt](scenes/03-toad.txt) |
| 4 | GTA pedestrian and CJ | MAGI-2 | [scenes/04-gta.txt](scenes/04-gta.txt) |

Tips that made the difference:
- Give the character its real in-game height and make the room match it. Toad is about 1 metre tall, so the reception counter is waist height for an adult.
- One job, one place, and the character only does the one thing it does in the game.
- One continuous shot, one subject and a LOGIC RULES block. It stops the model from adding a second copy or repeating the payoff.

## Scene prompts

### 01-guard

```text
@Image1 — exact appearance of the Whiterun guard from Skyrim: full-face iron helmet with narrow eye slits, mustard-yellow hooded tabard over chainmail and leather armour, leather gloves and boots, round wooden shield with a horse emblem on his back. Preserve the exact character design throughout the entire video, as a physically real man in this armour in the real world. He is 1.85 metres tall and never takes the helmet off.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A small, dull job-centre interview room. Grey carpet, a cheap desk, fluorescent ceiling light, a water cooler, a motivational poster with no text.
CHARACTERS: @Image1 sits on a plastic chair across the desk. A tired middle-aged female interviewer in a cardigan holds his one-page CV.
MOOD: The most awkward job interview of the year.
TIMELINE:
[0:00–0:03]
A colleague films from the half-open door at a slight diagonal. The interviewer reads the CV, looks up over her glasses and asks him something. @Image1 sits stiffly, armour creaking.
[0:03–0:06]
He slowly stands, turns his leg toward her and points at his knee with one gloved finger. A real wooden arrow with grey feather fletching is stuck in the leather knee guard. He taps the arrow twice. The camera makes an abrupt zoom toward the arrow in his knee.
[0:06–0:10]
The interviewer stares at the arrow, then slowly writes one word on the CV. He sits back down with a heavy clank, nods once, and folds his gloved hands on his lap. She slides the CV to the edge of the desk.
LOGIC RULES: The arrow is a real arrow stuck only in the leather knee guard; no blood, no wound, he is not in pain. Only one arrow. His helmet stays on. Real office physics: the chair flexes under the armour.
SOUND: Fluorescent hum, armour creaking and clinking, the plastic chair creaking, two dull taps on the arrow shaft, a pen scratching, a heavy metal clank as he sits. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no game interface, no logos.
Stable character appearance throughout. No morphing. No deformation.
```

### 02-villager

```text
@Image1 — exact appearance of the Minecraft Villager: brown robe, arms always folded together in front of its chest, big head with a long nose, one unibrow and green eyes, flat pixel textures. Preserve the exact character design throughout the entire video, rendered as a physically real object in the real world. It is 1.95 metres tall.
@Image2 — exact appearance of the emeralds: real cut emerald gemstones in the tall pointed octagon shape shown, deep translucent green, glossy facets, about 4 cm tall. They are real gemstones, not cubes.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A cluttered small-town pawn shop. Glass display counter with watches and rings, guitars on the wall, a neon OPEN sign with no readable text, a cash register.
CHARACTERS: @Image1 stands at the counter. A bald pawn shop clerk with tattoos and a jeweller's loupe stands behind it.
MOOD: A hard bargain with someone who only knows one word.
TIMELINE:
[0:00–0:03]
A customer films from the side of the shop at a slight diagonal. @Image1 waits at the counter holding one emerald from @Image2 in its folded arms, exactly like a Minecraft villager showing a trade.
[0:03–0:06]
It leans forward and sets the emerald on the glass, then nudges three more emeralds across the counter toward the clerk with the tip of its long nose, one by one, making a low "hmm" grunt. The camera makes an abrupt zoom toward the emeralds on the glass.
[0:06–0:10]
The clerk lifts one emerald and studies it through his loupe, then fans out a few banknotes on the counter. @Image1 slowly shakes its head with a disapproving "hmm" and nudges one more emerald forward with its nose. The clerk sighs and adds more banknotes.
LOGIC RULES: The villager's arms stay folded the entire time and never unfold, exactly like in Minecraft; it moves things only with its nose and folded arms. The emeralds are real gemstones exactly like @Image2. The villager makes only "hmm" grunts, no words.
SOUND: Shop hum, a doorbell chime, gems clicking on glass, the villager's low "hmm" grunts, banknotes rustling, the clerk sighing. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue except the villager's "hmm" grunts. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no game interface, no logos.
Stable character appearance throughout. No morphing. No deformation.
```

### 03-toad

```text
@Image1 — exact appearance of Toad from Super Mario: about 1 metre tall, a big white mushroom cap with large red spots, round beige face with small black eyes, blue vest with yellow trim, white puffy shorts, brown shoes, smooth stylized Nintendo game look. Preserve the exact character design throughout the entire video, as a physically real character in the real world.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: The glossy lobby of a corporate office tower. A LOW white reception counter, only waist height for an adult, a glass wall looking out onto a plaza and the other office towers across the street, potted plants, a security gate.
CHARACTERS: @Image1 works the reception desk, standing ON TOP of the low counter so his whole body is visible from cap to shoes, wearing a small headset. Visitors in business clothes walk up to the desk.
MOOD: The most unhelpful receptionist in the city.
TIMELINE:
[0:00–0:03]
A visitor waiting on the lobby sofa films from the side at a slight diagonal, so the counter, Toad and the glass wall are all in frame. A man in a suit with a briefcase walks up to the desk and asks something. @Image1 listens, then cheerfully shakes his head.
[0:03–0:06]
@Image1 stretches his whole arm out straight and points with one finger through the glass wall at a different office tower across the plaza, holding the point for two full seconds, clearly visible. The man turns, looks, sighs and walks out through the revolving door. The camera makes an abrupt zoom toward @Image1, who smiles politely.
[0:06–0:10]
A woman with a folder walks up to the desk. Before she can finish asking, @Image1 points again, whole arm straight out, at the tower across the plaza, and holds it. Through the glass we see the first man still walking across the plaza toward it. She looks at the camera holder, confused, and leaves too.
LOGIC RULES: Only one Toad, always standing on top of the low counter, his whole body visible. The pointing arm is always clearly visible against the glass. He communicates only by pointing and nodding. The glass wall stays intact. Real office physics and lighting.
SOUND: Lobby echo, footsteps on marble, the revolving door turning, a soft headset beep, a sigh. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no game interface, no logos.
Stable character appearance throughout. No morphing. No deformation.
```

### 04-gta

```text
@Image1 — exact appearance of a GTA San Andreas pedestrian: plain brown sweater, baggy grey jeans, tan shoes, short dark hair, low-polygon blocky game look with flat low-resolution textures. Preserve this exact game look throughout the entire video, as a physically real person-sized character in the real world.
@Image2 — exact appearance of CJ from GTA San Andreas: shaved head, white tank top, light blue jeans, brown belt, the same low-polygon blocky game look with flat textures. Preserve this exact game look throughout the entire video.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A sunny palm-lined street in Los Angeles at noon. Sidewalk, storefronts, a yellow taxi with a roof light.
CHARACTERS: @Image1 holds a folder of printed CVs on his way to a job interview. @Image2 comes running down the sidewalk. A taxi driver.
MOOD: The worst start to a job-hunting day.
TIMELINE:
[0:00–0:03]
A tourist films from across the sidewalk at a slight diagonal. @Image1 raises his arm and waves down a yellow taxi; it pulls over at the curb and he gets into the back seat with his folder.
[0:03–0:06]
Immediately @Image2 runs up, opens the back door and pulls @Image1 out by the collar in one quick move. @Image1 lands sitting on the sidewalk, unhurt, and his CVs scatter into the air. @Image2 jumps into the back seat and slams the door. The camera makes an abrupt zoom toward the taxi.
[0:06–0:10]
The taxi drives off with @Image2 inside. @Image1 sits on the curb surrounded by fluttering papers, slowly stands up, dusts himself off and starts collecting his CVs. The camera whips after the taxi turning the corner.
LOGIC RULES: Comedy, nobody gets hurt: he lands softly on his bottom and gets up fine. No weapons, no punches. Both characters keep the exact low-polygon GTA San Andreas look the whole time while the street, the taxi and the light are real. Only one taxi.
SOUND: Street traffic, a taxi brake squeak, a car door opening, a thud on the sidewalk, papers fluttering, a door slam, the taxi engine driving off. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no game interface, no logos.
Stable character appearance throughout. No morphing. No deformation.
```

## Character sheet prompts

### guard (Whiterun guard)

```text
Create a highly consistent professional character reference sheet based exclusively on the character in the uploaded reference image: a Whiterun city guard from The Elder Scrolls V: Skyrim: full-face iron helmet with narrow eye slits, a mustard-yellow hooded tabard over chainmail and leather armour, leather gloves and boots, a round wooden shield on his back.
Preserve the exact Skyrim game look: the same helmet shape, yellow tabard colour, armour pieces and proportions as in the image. Game-render materials exactly like the game, slightly worn. No sword drawn.
Do not redesign or beautify the character.
Do not create different versions of the same character.
The entire sheet must depict ONE consistent individual. Create a clean studio character sheet containing:
1. full-body front view;
2. full-body three-quarter view;
3. full-body side profile;
4. full-body back view;
5. large three-quarter close-up of the head;
6. frontal close-up of the head;
7. hands detail;
8. feet detail.
Keep proportions identical across all views.
Use a simple neutral grey studio background with soft even lighting.
No cinematic environment. No dramatic shadows. No props. No text labels. No captions. No numbers. No logos. No additional characters. No duplicate characters inside individual panels.
The result should look like a professional film-production character reference board designed for visual continuity and AI video generation.
```

### toad

```text
Create a highly consistent professional character reference sheet based exclusively on the character in the uploaded reference image: Toad from Super Mario: a small mushroom person about 1 metre tall, a big white mushroom cap with large red spots, a round beige face with small black eyes, a blue vest with yellow trim, white puffy shorts and brown shoes.
Preserve the exact Nintendo game look: the same smooth stylized 3D shapes, proportions, colours and face as in the image. Clean stylized materials exactly like the game. Do not make him photorealistic.
Do not redesign or beautify the character.
Do not create different versions of the same character.
The entire sheet must depict ONE consistent individual. Create a clean studio character sheet containing:
1. full-body front view;
2. full-body three-quarter view;
3. full-body side profile;
4. full-body back view;
5. large three-quarter close-up of the head;
6. frontal close-up of the head;
7. hands detail;
8. feet detail.
Keep proportions identical across all views.
Use a simple neutral grey studio background with soft even lighting.
No cinematic environment. No dramatic shadows. No props. No text labels. No captions. No numbers. No logos. No additional characters. No duplicate characters inside individual panels.
The result should look like a professional film-production character reference board designed for visual continuity and AI video generation.
```

### gta-pedestrian

```text
Create a highly consistent professional character reference sheet based exclusively on the character in the uploaded reference image: a pedestrian from Grand Theft Auto: San Andreas: a man in a plain brown sweater, baggy grey jeans and tan shoes, short dark hair.
Preserve the exact early-2000s GTA San Andreas game look: low-polygon body with blocky simplified shapes, flat low-resolution textures, stiff simplified hands and face, exactly like the game render in the image. Do not add realistic detail.
Do not redesign or beautify the character.
Do not create different versions of the same character.
The entire sheet must depict ONE consistent individual. Create a clean studio character sheet containing:
1. full-body front view;
2. full-body three-quarter view;
3. full-body side profile;
4. full-body back view;
5. large three-quarter close-up of the head;
6. frontal close-up of the head;
7. hands detail;
8. feet detail.
Keep proportions identical across all views.
Use a simple neutral grey studio background with soft even lighting.
No cinematic environment. No dramatic shadows. No props. No text labels. No captions. No numbers. No logos. No additional characters. No duplicate characters inside individual panels.
The result should look like a professional film-production character reference board designed for visual continuity and AI video generation.
```

### gta-cj (CJ)

```text
Create a highly consistent professional character reference sheet based exclusively on the character in the uploaded reference image: Carl "CJ" Johnson from Grand Theft Auto: San Andreas: a muscular man with a shaved head and thin moustache, a white tank top, light blue jeans and a brown belt.
Preserve the exact early-2000s GTA San Andreas game look: low-polygon body with blocky simplified shapes, flat low-resolution textures, stiff simplified hands and face, exactly like the game render in the image. Do not add realistic detail.
Do not redesign or beautify the character.
Do not create different versions of the same character.
The entire sheet must depict ONE consistent individual. Create a clean studio character sheet containing:
1. full-body front view;
2. full-body three-quarter view;
3. full-body side profile;
4. full-body back view;
5. large three-quarter close-up of the head;
6. frontal close-up of the head;
7. hands detail;
8. feet detail.
Keep proportions identical across all views.
Use a simple neutral grey studio background with soft even lighting.
No cinematic environment. No dramatic shadows. No props. No text labels. No captions. No numbers. No logos. No additional characters. No duplicate characters inside individual panels.
The result should look like a professional film-production character reference board designed for visual continuity and AI video generation.
```

### villager (same as video 001)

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

### emerald (Villager prop, same as video 001)

```text
Product photo of three real emerald gemstones lying on a plain light grey background. Each one has the exact silhouette of the Minecraft emerald item: a tall vertical octagon, pointed at top and bottom, wider in the middle, with a lighter bevelled facet border around a flat central table. Real cut gemstone material: deep translucent emerald green, glossy polished facets, light passing through it, sharp specular highlights, natural inclusions. About 4 cm tall each. Soft daylight, realistic shadows. No text, no pixels, no cubes.
```

---

Fan-made. All characters belong to their owners (Bethesda, Mojang / Microsoft, Nintendo, Rockstar). Not affiliated.
