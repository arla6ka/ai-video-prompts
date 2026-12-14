# 002 · Fortnite IRL

Fortnite characters and items as real objects, filmed like early-2000s camcorder home video. Four 10-second shots, cut together into one reel.

## How it was made

1. **Character sheets.** Feed a reference image of the character to `gpt-image-2` image edit with the sheet prompt below. 1536x1024, quality high. One sheet per character.
2. **Real props.** The things that have to look real (the blueprint, the ramps, the loot, the glider) are made first with `gpt-image-2` image edit from the game art, using the prompts under "Reference image prompts". They go to the video model as `@Image2` and `@Image3`.
3. **Video.** Give the sheet to `MAGI-2` reference-to-video on fal (`sand-ai/magi-2/reference-to-video`) as `@Image1` with the scene prompt. 10 s, 4:3, 30 FPS.
4. **Edit.** Cut short beats (mostly 1 to 3 seconds) from each clip and keep the music running from the first frame. Song: Kordhell, "Scopin".

| Shot | Subject | Video model | Prompt |
|-|-|-|-|
| 1 | Jonesy | MAGI-2 | [scenes/01-jonesy.txt](scenes/01-jonesy.txt) |
| 2 | Supply Llama | MAGI-2 | [scenes/02-llama.txt](scenes/02-llama.txt) |
| 3 | Peely | MAGI-2 | [scenes/03-peely.txt](scenes/03-peely.txt) |
| 4 | Battle Bus | MAGI-2 | [scenes/04-bus.txt](scenes/04-bus.txt) |

Tips that made the difference:
- Game items look like cartoon icons if you feed them straight in. Turn each one into a real object with an image edit first, then give that photo to the video model.
- Say the real size of every prop and lock it to the reference ("never bigger than in @Image2"), and say what it is not ("never a triangle hang glider, never a parachute").
- Count things in the LOGIC RULES ("exactly two ramps", "the piñata bursts exactly once"). A new build piece flashes blue once, then stays solid wood.
- One continuous shot, one subject and a LOGIC RULES block. It stops the model from adding a second copy or repeating the payoff.

## Scene prompts

### 01-jonesy

```text
@Image1 — exact appearance of Jonesy: blond swept hair, camo tank top with a scarf, fingerless gloves, cargo pants, stylized game look. Preserve the exact character design throughout the entire video, as a physically real person-sized character in the real world. He is 1.85 metres tall.
@Image2 — the Fortnite building blueprint and how it is held: a sheet of bright blue blueprint paper with white line drawings of a ramp, held up in the right hand in front of the chest while the left hand points where to build, exactly like in @Image2. Only the blueprint and the pose come from @Image2; Jonesy keeps the look of @Image1.
@Image3 — top: the exact scene, camera position and look for this video: filmed through the open passenger window of a car stuck in the jam, the dusty grey sedan right beside it, the endless line of real cars ahead. Bottom: the exact size, steepness and position of the two ramps he builds: ramp one starts on the road right in front of the sedan, SHORT and STEEP, a 45-degree square ramp whose footprint is about one car length, rising to 5 metres; ramp two starts exactly at the top edge of ramp one and climbs at the same steep 45 degrees to 10 metres. Each ramp is wider than the sedan. The ramps follow Fortnite's wood ramp design but are photoreal, exactly like the bottom of @Image3: real sawn, weathered construction planks laid across with small gaps, real nails, real side stringers and support beams underneath, real shadows, as if carpenters built it from real lumber. A new piece first appears for a split second as a translucent pale-blue holographic outline of the same shape, then the real planks snap in and it stays solid wood forever.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: Exactly the highway from the top of @Image3: a two-lane highway completely stuck in a traffic jam on a hot afternoon, rows of ordinary cars, heat haze, a guardrail.
CHARACTERS: @Image1 drives a dusty old grey sedan in the lane next to the camera. Ordinary drivers wait in the cars around him.
MOOD: A man who has had enough of traffic and builds his own road.
TIMELINE:
[0:00–0:02.5]
Exactly the scene in the top of @Image3: the camera films through the open passenger window toward the grey sedan in the next lane. @Image1 stands outside next to his open driver door in the heat, looks at the endless line of cars ahead, drops his shoulders, shakes his head. Nothing is built. At about 2 seconds he pulls the blue blueprint from @Image2 out of his back pocket and holds it up in his right hand in front of his chest.
[0:02.5–0:05]
Still standing outside the car, holding the blueprint, he points ahead with his left hand: ramp one appears right in front of his sedan's bumper, blue for a split second, then real wooden planks. He points higher: ramp two appears starting at the top edge of ramp one, blue for a split second, then real wooden planks. That is all he builds while standing: exactly two ramps, nothing else, no floors.
[0:05–0:07]
He jumps into the sedan, slams the door and drives straight up ramp one and over the joint onto ramp two. The two ramps stay solid weathered real wood the whole time, they never turn blue again.
[0:07–0:10]
Only when the front wheels reach the top edge of ramp two does the first level floor tile pop in just ahead of the wheels, blue for a split second then real wooden planks; then the next floor tile, and the next, one by one, each appearing just in time ahead of the front wheels, forming a bridge high above the jammed cars. The sedan drives off along it. The camera whips to a driver below who stares up out of his window.
LOGIC RULES: Exactly two ramps in the whole video, never a third ramp, never a second copy. No floor tile exists until the car reaches the top of ramp two. Once a piece is built it stays solid wood and never flashes, glows, turns blue or rebuilds; only a brand-new piece shows blue, for a split second. Ramps short and steep, 45 degrees, exactly like the bottom of @Image3, never long, shallow or narrow. He holds the blue blueprint whenever he builds. The bridge holds the car's weight; the car never falls or crashes. Every car in the jam stays exactly where it is; no car disappears, moves or gets hit. Only one sedan goes up. The camera stays in its car.
SOUND: Idling engines, a car horn, a paper rustle as the blueprint comes out, quick hollow wooden knocks each time a piece builds, an engine revving, tyres thumping over planks, wood creaking. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no game interface, no logos.
Stable character appearance throughout. No morphing. No deformation.
```

### 02-llama

```text
@Image1 — exact appearance of the Supply Llama piñata: purple, blue and pink striped papier-mâché llama with paper fringe, big round eyes and a grey supply bag on its side. Preserve the exact design, as a physically real papier-mâché piñata about one metre tall.
@Image2 — the exact Supply Llama loot as REAL photorealistic objects: a round glass jar with a wire clasp lid full of blue liquid, small corked glass bottles of blue liquid, rolled white gauze bandages with red bands, short birch logs, terracotta bricks with three holes, short steel I-beam offcuts, a pile of real gold ingots, brass cartridges and red shotgun shells. Real materials, real weight, real scale.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A sunny suburban backyard birthday party. Balloons, a table with a cake, paper plates, a tree.
CHARACTERS: @Image1 hangs from a rope tied to a tree branch. A small kid with a blindfold holds a plastic bat. Other kids and parents stand around in a half circle.
MOOD: An ordinary kid's party where the piñata turns out to be the real thing.
TIMELINE:
[0:00–0:03]
A parent films from the edge of the crowd at a slight diagonal. The blindfolded kid swings the bat and misses, the kids shout. The piñata sways on its rope.
[0:03–0:06]
The kid swings again and hits the piñata hard. It bursts into scraps of purple and blue paper fringe, and the loot from @Image2 pops out in short arcs in every direction and lands on the grass: Shield Potion jars, small shield bottles, bandages, logs, bricks, steel beams, gold bars, a scatter of bullets and red shells. Every item falls with real weight, bounces once and settles on the grass with a real shadow, exactly like the real objects in @Image2. No glow, no hovering, nothing cartoon. The camera makes an abrupt zoom toward the loot.
[0:06–0:10]
The kids scream and dive onto the loot, picking up the real objects with both hands: one girl lifts the heavy glass jar and sloshes the blue liquid, a boy hugs two gold bars, another drags a log. The camera whips to the parents: one dad slowly lowers his phone, mouth open.
LOGIC RULES: The piñata bursts exactly once. Only the items from @Image2 come out; no coins, no jugs of other shapes, no glowing gems, no weapons. Everything is a real physical object with real weight. Items keep their real size: logs and beams are arm length, bricks are brick size. Only one piñata.
SOUND: Kids shouting, a bat whooshing, a hard papery hit, a soft pop as each item lands, glass jars clinking, logs thudding, kids screaming happily. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no game interface, no logos.
Stable character appearance throughout. No morphing. No deformation.
```

### 03-peely

```text
@Image1 — exact appearance of Peely: a tall yellow banana body with a peel flap on top, two black dot eyes, a small smile, thin yellow arms and legs, stylized game look. Preserve the exact character design throughout the entire video, as a physically real character in the real world. He is 2 metres tall.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A city zoo on a sunny weekend. A large monkey enclosure behind a thick glass wall, with ropes, branches and about ten monkeys. Families walk along the path.
CHARACTERS: @Image1 strolls along the path holding an ice cream cone. Families and kids are visitors around him.
MOOD: A banana who just realised he picked the wrong exhibit.
TIMELINE:
[0:00–0:03]
A visitor films from the path at a slight diagonal, the glass and the monkeys on one side. @Image1 strolls up to the glass, licking his ice cream, and looks in.
[0:03–0:06]
One by one every monkey stops what it is doing, turns its head toward him and slowly walks to the glass. They press their faces and hands against the glass, staring at him in total silence. The camera makes an abrupt zoom toward the row of staring monkeys.
[0:06–0:10]
@Image1 freezes, then slowly steps backward, then turns and speed-walks away down the path, his ice cream dripping. One monkey bangs on the glass with both hands. The camera whips after him.
LOGIC RULES: The monkeys are real monkeys with real animal behaviour. The glass stays intact. Only one banana character. He never runs into the glass.
SOUND: Zoo ambience, kids chattering, monkeys hooting then going quiet, hands thudding on glass, fast footsteps. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no game interface, no logos.
Stable character appearance throughout. No morphing. No deformation.
```

### 04-bus

```text
@Image1 — exact appearance of the Battle Bus: a blue bus with red trim and a big blue and white hot-air balloon above it on ropes, stylized game look. Preserve the exact design, as a physically real full-size bus flying high in the real sky.
@Image2 — the exact Fortnite default glider as a REAL built glider at its real compact game size: about 1.7 metres wide, the same as the man's arm span, wing only 40 cm above his fists. Brushed aluminium frame, pale blue fabric wing, yellow-black hazard straps, handles held above the head, exactly like in @Image2. Never bigger than in @Image2.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A quiet suburban street at 8 in the morning. Lawns, parked cars, a sprinkler, and an office worker's front door.
CHARACTERS: @Image1 high in the sky. ONE ordinary man in his forties in a dark business suit with a briefcase, a real person with natural movement. He is the only person who jumps.
MOOD: Just an ordinary morning commute.
TIMELINE:
[0:00–0:03]
Someone on the sidewalk films the sky at a slight diagonal. @Image1 crosses the sky high above the houses, about 300 metres up, tiny under its balloon. Its horn honks. One small figure drops out of its back: the man in the suit. Nobody else.
[0:03–0:06]
The camera makes an abrupt, shaky zoom up toward him. Seen from far below against a pale blue morning sky with the houses' roofs at the bottom of frame, he free-falls belly down like a real skydiver, body arched, arms and legs slightly bent, tie and jacket flapping, briefcase clutched in one hand, small in the frame and dropping fast. Real skydiving footage look, not a studio cut-out.
[0:06–0:10]
About 40 metres above the street the real Fortnite glider from @Image2 snaps open above his back with a mechanical clack, and he glides down in a smooth curve over the rooftops. He lands on his feet on the sidewalk right in front of the camera, the glider folds and retracts into his back in a second, and he straightens his tie and walks to his front door.
LOGIC RULES: The bus stays high in the sky and never comes down. People leave it by falling, not by stepping onto the ground. The skydive comes first, then the glider opens. The glider is exactly the Fortnite glider from @Image2 at the small size from @Image2: never a triangle hang glider, never a parachute, never a rainbow canopy. Only one person in the sky. The man stays an ordinary man in a suit with realistic weight and body motion. Nobody gets hurt.
SOUND: Morning birds, a distant bus horn high above, wind rushing during the fall, a sharp mechanical clack as the glider opens, wind in the fabric, footsteps landing on concrete, a lawn sprinkler. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no game interface, no logos.
Stable character appearance throughout. No morphing. No deformation.
```

## Character sheet prompts

### jonesy

```text
Create a highly consistent professional character reference sheet based exclusively on the character in the uploaded reference image: Jonesy, the default Fortnite soldier: blond swept hair, camo tank top with a scarf, fingerless gloves, cargo pants.
Preserve the exact Fortnite game look: the same stylized 3D shapes, proportions, colours, face and outfit as in the image. Clean stylized game materials exactly like the game. Do not make it photorealistic, do not add realistic skin pores, wear or dirt.
Do not redesign or beautify the character.
Do not create different versions of the same character.
The entire sheet must depict ONE consistent individual. Create a clean studio character sheet containing:
1. full-body front view;
2. full-body three-quarter view;
3. full-body side profile;
4. full-body back view;
5. large three-quarter close-up of the head;
6. frontal close-up of the head;
7. hands and gloves detail;
8. boots detail.
Keep proportions identical across all views.
Use a simple neutral grey studio background with soft even lighting.
No cinematic environment. No dramatic shadows. No props. No text labels. No captions. No numbers. No logos. No additional characters. No duplicate characters inside individual panels.
The result should look like a professional film-production character reference board designed for visual continuity and AI video generation.
```

### llama (Supply Llama)

```text
Create a highly consistent professional character reference sheet based exclusively on the character in the uploaded reference image: the Fortnite Supply Llama piñata: a purple, blue and pink striped papier-mâché llama with fringed paper texture, big round eyes and a grey supply bag on its side. It is a piñata object, about one metre tall, not a living animal.
Preserve the exact Fortnite game look: the same stylized 3D shapes, proportions, colours, face and outfit as in the image. Clean stylized game materials exactly like the game. Do not make it photorealistic, do not add realistic skin pores, wear or dirt.
Do not redesign or beautify the character.
Do not create different versions of the same character.
The entire sheet must depict ONE consistent individual. Create a clean studio character sheet containing:
1. full-body front view;
2. full-body three-quarter view;
3. full-body side profile;
4. full-body back view;
5. large three-quarter close-up of the head;
6. frontal close-up of the head;
7. paper fringe texture detail;
8. supply bag detail.
Keep proportions identical across all views.
Use a simple neutral grey studio background with soft even lighting.
No cinematic environment. No dramatic shadows. No props. No text labels. No captions. No numbers. No logos. No additional characters. No duplicate characters inside individual panels.
The result should look like a professional film-production character reference board designed for visual continuity and AI video generation.
```

### peely

```text
Create a highly consistent professional character reference sheet based exclusively on the character in the uploaded reference image: Peely, the Fortnite banana man: a tall yellow banana body with a peel flap on top, two black dot eyes, a small smile, thin yellow arms and legs.
Preserve the exact Fortnite game look: the same stylized 3D shapes, proportions, colours, face and outfit as in the image. Clean stylized game materials exactly like the game. Do not make it photorealistic, do not add realistic skin pores, wear or dirt.
Do not redesign or beautify the character.
Do not create different versions of the same character.
The entire sheet must depict ONE consistent individual. Create a clean studio character sheet containing:
1. full-body front view;
2. full-body three-quarter view;
3. full-body side profile;
4. full-body back view;
5. large three-quarter close-up of the head;
6. frontal close-up of the head;
7. face detail;
8. hand and foot detail.
Keep proportions identical across all views.
Use a simple neutral grey studio background with soft even lighting.
No cinematic environment. No dramatic shadows. No props. No text labels. No captions. No numbers. No logos. No additional characters. No duplicate characters inside individual panels.
The result should look like a professional film-production character reference board designed for visual continuity and AI video generation.
```

### bus (Battle Bus)

```text
Create a highly consistent professional character reference sheet based exclusively on the character in the uploaded reference image: the Fortnite Battle Bus: a blue school-bus-sized bus with red trim, a big blue and white hot-air balloon attached above it by ropes, and a small thruster on the back.
Preserve the exact Fortnite game look: the same stylized 3D shapes, proportions, colours, face and outfit as in the image. Clean stylized game materials exactly like the game. Do not make it photorealistic, do not add realistic skin pores, wear or dirt.
Do not redesign or beautify the character.
Do not create different versions of the same character.
The entire sheet must depict ONE consistent individual. Create a clean studio character sheet containing:
1. full front view;
2. full three-quarter view;
3. full side profile;
4. full back view;
5. large three-quarter close-up of the front of the bus;
6. frontal close-up of the front of the bus;
7. rear door and back platform detail;
8. balloon and rope rigging detail.
Keep proportions identical across all views.
Use a simple neutral grey studio background with soft even lighting.
No cinematic environment. No dramatic shadows. No props. No text labels. No captions. No numbers. No logos. No additional characters. No duplicate characters inside individual panels.
The result should look like a professional film-production character reference board designed for visual continuity and AI video generation.
```

## Reference image prompts

### jonesy-blueprint

Makes Jonesy holding the blueprint, used as @Image2 in the Jonesy scene. Input is the Jonesy sheet.

```text
Photorealistic photo of this exact character as a real person in real clothes (same blond swept hair, camo tank top with scarf, fingerless gloves, cargo pants), standing on an asphalt road. He holds the Fortnite building blueprint exactly as in Fortnite build mode: a sheet of bright blue blueprint paper with white technical line drawings of a wooden ramp, slightly curled, about A3 size, held up in his right hand in front of his chest, arm bent, eyes on the blueprint, left hand raised forward pointing where he will build. Two views side by side on the same road: front three-quarter and side. Real materials, natural daylight, no cartoon look, no text, no logos.
```

### jonesy-ramps

Makes the real wooden ramps, used as the bottom half of @Image3 in the Jonesy scene. Input is the earlier frame of the traffic jam with the ramps.

```text
Edit this photo. Keep everything exactly the same (camera, window frame, highway, jam, grey sedan, character, the two ramps' position, size, steepness and construction), but make the two wooden ramps PHOTOREAL, as if real carpenters built Fortnite's wood ramp design in real life from real lumber: real sawn pine and weathered construction planks with real wood grain, splinters, knots, slight dirt and sun-bleaching, real galvanised nails and screws, real 2x10 side stringers and real support beams underneath, natural daylight shading and real shadows on the asphalt. Same Fortnite design: wide planks laid across with small gaps, two side stringers, supports underneath, 45 degrees, exactly two ramps end to end, no floor. No cartoon or painted texture, no outline glow; it must look like a real photo of a real wooden structure on the highway.
```

### llama-loot

Makes the real loot, used as @Image2 in the Supply Llama scene. Input is the game loot image.

```text
Turn every item in the uploaded Fortnite loot image into a real, photorealistic physical object, photographed lying on real green backyard grass in afternoon sun, all together in one natural scattered group. Keep each item's exact game shape and colour, but make it look like a real manufactured or natural object a child could pick up:
- the Shield Potion: a real round glass jar with a hinged wire clasp lid, filled with glowing-free bright blue liquid with bubbles, a small purple ribbon tied on the neck;
- small Shield Potions: real small glass bottles with cork stoppers and blue liquid;
- bandages: real rolled white gauze bandages with red bands and metal clips;
- wood: real short birch logs with bark;
- stone: real terracotta bricks with three holes;
- metal: real short steel I-beam offcuts;
- gold bars: real polished gold ingots in a small pile;
- real brass pistol cartridges and real red plastic shotgun shells, scattered small.
Real scale (a log is about 40 cm, a brick is brick size, a gold bar fits in a palm), real shadows and contact with the grass, no glow, no hovering, no cartoon look. No people, no text.
```

### glider

Makes the real glider, used as @Image2 in the Battle Bus scene. Input is the game glider image.

```text
Create a photorealistic photo of the Fortnite default glider from the uploaded image as a real, physically built personal glider, at the SAME compact scale as in the game: the whole glider is only about 1.7 metres wide, the same as the man's outstretched arm span, and sits close above his head like a small backpack wing, never a big aircraft. Brushed aluminium frame with two short tail fins, pale blue technical fabric wing on curved struts, yellow-and-black hazard straps, two handles hanging on short cables. Two views side by side on a plain light grey studio background. Left: an ordinary man in a dark business suit hanging from the handles with arms raised, seen from the front; the wing tips end just past his hands and the fabric is about 40 cm above his fists. Right: the same man and glider seen from the side, gliding forward, body slightly tilted, legs together. Real proportions, real materials, real lighting, no cartoon look, no text.
```

---

Fan-made. Fortnite is a trademark of Epic Games. Not affiliated.
