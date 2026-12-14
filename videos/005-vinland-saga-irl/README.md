# 005 · Vinland Saga IRL

Vinland Saga characters as real people in everyday 2000s places, filmed like early-2000s camcorder home video. Four 10-second shots, cut together into one reel.

## How it was made

1. **Character sheet.** Feed the anime character design to `gpt-image-2` image edit with the sheet prompt below. It turns the design into a real person in a real costume. One sheet per character.
2. **Video.** Give the sheet to `MAGI-2` reference-to-video on fal (`sand-ai/magi-2/reference-to-video`) as `@Image1` with the scene prompt. 10 s, 4:3, 30 FPS.
3. **Edit.** Cut short beats (mostly 1 to 3 seconds) from each clip and keep the music running from the first frame. Song: Hideyoshi, "Jitsuryoku" (feat. Leon Fanourakis & ralph).

| Shot | Character | Video model | Prompt |
|-|-|-|-|
| 1 | Thorfinn and Askeladd | MAGI-2 | [scenes/01-duel.txt](scenes/01-duel.txt) |
| 2 | Thorkell | MAGI-2 | [scenes/02-thorkell.txt](scenes/02-thorkell.txt) |
| 3 | Thors | MAGI-2 | [scenes/03-thors.txt](scenes/03-thors.txt) |
| 4 | Thorfinn (season 2) | MAGI-2 | [scenes/04-noenemies.txt](scenes/04-noenemies.txt) |

Tips that made the difference:
- Most scenes name a year (2002, 2003) and a mundane place, so the footage reads as old home video.
- The sheet prompt says real leather, wool, linen and metal. That is what makes the costume read as a costume and not a render.
- One continuous shot, one subject and a LOGIC RULES block. It stops the model from adding a second copy or repeating the payoff.

## Scene prompts

### 01-duel

```text
@Image1 — exact appearance of Thorfinn from Vinland Saga as a real, physically present teenage boy: messy short blond hair, furious amber eyes, sleeveless tan hooded tunic over dark under-sleeves with fur cuffs, leather belt with a pouch, cord-wrapped brown boots, two wide leaf-shaped daggers. Preserve the exact design throughout the entire video.
@Image2 — exact appearance of Askeladd from Vinland Saga as a real, physically present man in his forties: short blond hair receding at the temples, thin blond goatee, sly half-closed eyes, black sculpted leather cuirass, long straw-yellow tabard skirt hanging from the belt, red-trimmed sleeves, brown boots, a sheathed sword over his shoulder. Preserve the exact design throughout the entire video.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: The car park of a small insurance office at lunch break in 2003: a few parked sedans, a long thick green hedge along the back wall, two coworkers in shirts and ties sitting on a low wall eating sandwiches.
CHARACTERS: @Image1 and @Image2 in their exact costumes. Two ordinary coworkers in shirts and ties in the background.
MOOD: Thorfinn loses another duel, and nobody at the office is surprised.
TIMELINE:
[0:00–0:03]
A coworker films from the low wall. The hedge is in frame the whole time. @Image2 leans against a parked sedan sipping a coffee, relaxed. @Image1 marches straight at him, jaw clenched, eyes wide with rage, a dagger in each hand held in reverse grip with the blades pointing down, and lets out a furious wordless yell.
[0:03–0:06]
@Image1 charges. @Image2 does not put his coffee down and does not touch his sword. He takes one small step sideways and sticks out one foot. @Image1 trips over it and dives face-first into the thick hedge, only his boots sticking out.
[0:06–0:10]
@Image2 sips his coffee and glances at the coworkers. One coworker nods in approval and takes a bite of his sandwich. The boots in the hedge kick angrily.
LOGIC RULES: The daggers stay pointed at the ground and never touch anyone. The sword stays sheathed over Askeladd's shoulder the whole time. Thorfinn lands in the soft hedge unhurt. No blood. Nobody is hurt. Only one trip, one dive.
SOUND: Car park ambience, distant traffic, footsteps on asphalt, a furious wordless yell, a scuffle of boots, leaves crashing as he hits the hedge, a coffee slurp, a sandwich bite. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no game interface, no logos.
Stable character appearance throughout. No morphing. No deformation.
```

### 02-thorkell

```text
@Image1 — exact appearance of Thorkell from Vinland Saga as a real, physically present giant man, about 2.3 metres tall and very broad: spiky blond hair, red headband, short blond stubble, a huge manic joyful grin, chainmail vest over a green linen tunic, brown fur-trimmed leather apron and belt, thick brown boots. Real human skin with visible pores, fine wrinkles, sun-weathered uneven tone and stubble, a real actor's face, never smooth or waxy. Two huge double-headed battle axes are crossed on his back and he never touches them. Preserve the exact design throughout the entire video.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Handheld at eye level, a dad filming from a few steps away. Natural slight camera shake. The camera stays at Thorkell's eye level for the entire video and never tilts up; the whole tower, the brass bell on top and Thorkell stay in frame the whole time. No zoom into his face.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A small-town county fair on a summer evening in 2002: a classic carnival high striker strength tester with a tall red-and-white tower, a brass bell on top and a big wooden mallet, string lights, a cotton-candy stand, families in shorts.
CHARACTERS: @Image1. A carnival worker in a striped shirt, a few families watching.
MOOD: The happiest man at the fair finds the strongest game.
TIMELINE:
[0:00–0:02]
@Image1 stands at the high striker, ducking under the string lights and laughing loudly, the two crossed axes on his back. The carnival worker in a striped shirt hands him the big wooden mallet, which looks like a toy hammer in his huge hands. The whole tower with the brass bell on top is in frame.
[0:02–0:05]
@Image1 swings the mallet down once with a massive joyful grin. The puck shoots up the tower and hits the brass bell, which rings loudly and swings on its bracket at the top of the tower, firmly attached the whole time. Streamers pop. The camera stays level, the tower stays in frame.
[0:05–0:10]
@Image1 throws his head back and laughs. The carnival worker takes a giant teddy bear down from the prize shelf, already in his arms, and hands it to @Image1, who takes it with both hands and hugs it, still laughing. The bear is large, brown and plush, and is visible on the prize shelf before it is handed over.
LOGIC RULES: The axes stay on his back the whole time and are never drawn or swung. The mallet is the only thing he swings, once. The bell stays attached to the top of the tower and only rings and swings. The teddy bear is on the prize shelf from the start and the worker hands it over; it never appears from nowhere. Nobody is hurt. He stands next to the tower and is clearly much taller than the carnival worker.
SOUND: Fair crowd, generator hum, a booming mallet strike, a huge bell clang, his loud belly laugh, kids gasping. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no game interface, no logos.
Stable character appearance throughout. No morphing. No deformation.
```

### 03-thors

```text
@Image1 — exact appearance of Thors from Vinland Saga as a real, physically present man: very tall and broad, long black hair tied back, thick black beard, calm serious eyes, blue-grey long tunic with a dark leather strap across the chest, belt, brown boots, a sheathed sword on his belt that he never touches. Preserve the exact design throughout the entire video.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: The front entrance of a big-box electronics store at 5 AM on Black Friday 2003: dark car park, bright fluorescent light from inside, automatic glass doors standing open.
CHARACTERS: @Image1. Six ordinary shoppers in winter jackets.
MOOD: The Black Friday rush meets a man who cannot be moved.
TIMELINE:
[0:00–0:03]
A shopper at the back films. Six shoppers sprint toward the open doors, shouting. @Image1 stands calmly in the doorway, one open palm raised at chest height, his face completely calm.
[0:03–0:06]
The first shopper runs into his open palm and stops dead as if he hit a wall. The other five pile into each other behind him and bounce backward. @Image1 has not moved an inch.
[0:06–0:10]
The six shoppers stand there stunned, catching their breath, staring at him. @Image1 stays exactly where he is, palm still raised, calm as a statue. One shopper slowly backs away.
LOGIC RULES: He never punches, kicks or grabs anyone. One open palm, nothing else. His sword stays sheathed on his belt and he never touches it. Nobody falls or gets hurt. The glass doors never break. He does not move his feet at all.
SOUND: Car park ambience, shoes slapping on asphalt, shouting, a heavy thud as the first shopper stops, jackets bumping, then quiet, heavy breathing. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no game interface, no logos.
Stable character appearance throughout. No morphing. No deformation.
```

### 04-noenemies

```text
@Image1 — exact appearance of adult Thorfinn from Vinland Saga season 2 as a real, physically present man: short swept-back blond hair, light stubble, calm tired eyes, faded pink-brown short-sleeve linen tunic with a lace-up collar, leather belt, cream trousers, brown boots, carrying a wooden farm hoe. Preserve the exact design throughout the entire video.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A two-lane country road beside a huge golden wheat field on a summer afternoon. A shiny SUV is parked on the verge.
CHARACTERS: @Image1. An angry middle-aged man in a golf polo and sunglasses.
MOOD: Road rage meets a man who has no enemies.
TIMELINE:
[0:00–0:03]
The passenger of the SUV films through the windshield. The angry man jumps out, slams his door, storms up to @Image1 shouting and waving his arms, and shoves him in the chest with both hands. @Image1 does not move at all.
[0:03–0:06]
@Image1 looks at the man with completely calm, kind eyes, slowly lowers his hoe to the ground, and holds out a handful of golden wheat ears picked from the field. The angry man freezes mid-shout, arms still raised.
[0:06–0:10]
The man's shoulders drop and he takes the wheat. @Image1 picks up his hoe and walks off into the wheat field, the wind moving the wheat around him, while the man stands on the road holding the wheat.
LOGIC RULES: Thorfinn never raises a hand, never fights back, never bows and never gets angry. Only one light shove, nobody falls or gets hurt. Only one car.
SOUND: A car door slam, muffled angry shouting, wind over the wheat field, a soft thud as the hoe is lowered, wheat stalks rustling, birds, then quiet wind. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds and the muffled shouting.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no game interface, no logos.
Stable character appearance throughout. No morphing. No deformation.
```

## Character sheet prompts

### thorfinn (Thorfinn (teen))

```text
Create a photorealistic character reference sheet of this exact anime character as a real live-action person in a real, physically made costume, as if photographed for a film costume test: same hair, face shape, expression, every costume piece, colours and materials as the uploaded design, made of real leather, wool, linen and metal. Three full-body views side by side on a plain light grey studio background: front, three-quarter, and back. Natural soft studio light, real skin, no cartoon look, no text, no logos. The character is a 16-year-old boy with messy blond hair and furious amber eyes; he holds his two wide leaf-shaped daggers in reverse grip, blades pointing down.
```

### askeladd

```text
Create a photorealistic character reference sheet of this exact anime character as a real live-action person in a real, physically made costume, as if photographed for a film costume test: same hair, face shape, expression, every costume piece, colours and materials as the uploaded design, made of real leather, wool, linen and metal. Three full-body views side by side on a plain light grey studio background: front, three-quarter, and back. Natural soft studio light, real skin, no cartoon look, no text, no logos. A man in his forties with receding short blond hair and a thin goatee; his sword rests sheathed over his shoulder.
```

### thorkell

```text
Create a photorealistic character reference sheet of this exact anime character as a real live-action person in a real, physically made costume, as if photographed on a film costume test with a real camera: same hair, face shape, expression, every costume piece, colours and materials as the uploaded design, made of real leather, wool, linen and metal. Three full-body views side by side on a plain light grey studio background: front, three-quarter, and back. Natural soft studio light. Real human skin with visible pores, fine wrinkles, uneven sun-weathered tone, stubble, slight shine and imperfections, a real actor's face, never smooth, waxy, airbrushed or 3D-rendered. Light photographic grain, no cartoon look, no text, no logos. A giant man about 2.3 metres tall with a huge manic grin and a red headband; in all three views the two double-headed battle axes are crossed and strapped on his back, hands empty.
```

### thors

```text
Create a photorealistic character reference sheet of this exact anime character as a real live-action person in a real, physically made costume, as if photographed for a film costume test: same hair, face shape, expression, every costume piece, colours and materials as the uploaded design, made of real leather, wool, linen and metal. Three full-body views side by side on a plain light grey studio background: front, three-quarter, and back. Natural soft studio light, real skin, no cartoon look, no text, no logos. A very tall broad man with a thick black beard and calm eyes; his sword is sheathed on his belt and his hands are empty and relaxed.
```

### thorfinn-adult (Thorfinn (adult, season 2))

```text
Create a photorealistic character reference sheet of this exact anime character as a real live-action person in a real, physically made costume, as if photographed for a film costume test: same hair, face shape, expression, every costume piece, colours and materials as the uploaded design, made of real leather, wool, linen and metal. Three full-body views side by side on a plain light grey studio background: front, three-quarter, and back. Natural soft studio light, real skin, no cartoon look, no text, no logos. An adult man around 20 with short swept-back blond hair and light stubble, calm tired eyes, holding a wooden farm hoe.
```

---

Fan-made. Vinland Saga belongs to Makoto Yukimura and its publishers. Not affiliated.
