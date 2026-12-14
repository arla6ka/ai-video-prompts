# 009 · Mario IRL

Mario as a real man in a real costume, doing one game move per scene in ordinary places, filmed like early-2000s camcorder home video. Four 10-second shots.

## How it was made

1. **Character sheet.** Feed a reference image of Mario to `gpt-image-2` image edit with the sheet prompt below. It makes one real, stocky 1.55 m man in an exact Mario costume.
2. **Props.** Each scene has a second reference (`@Image2`): the green shell, the ? block and coin, the warp pipe, the flagpole. The shell is made with the prompt under "Reference image prompts". The others are reference images.
3. **Video.** Give the sheet to `MAGI-2` reference-to-video on fal (`sand-ai/magi-2/reference-to-video`) as `@Image1` with the scene prompt. 10 s, 4:3, 30 FPS.
4. **Edit.** Cut short beats (mostly 1 to 3 seconds) from each clip and keep the music running from the first frame. Song: Capital Cities, "Safe and Sound".

| Shot | Move | Video model | Prompt |
|-|-|-|-|
| 1 | Koopa shell | MAGI-2 | [scenes/01-shell.txt](scenes/01-shell.txt) |
| 2 | ? block | MAGI-2 | [scenes/02-block.txt](scenes/02-block.txt) |
| 3 | Warp pipe | MAGI-2 | [scenes/03-pipe.txt](scenes/03-pipe.txt) |
| 4 | Flagpole | MAGI-2 | [scenes/04-pole.txt](scenes/04-pole.txt) |

Tips that made the difference:
- Give Mario a real height (1.55 m, cap at an adult's shoulder) and say he is a real man in a real costume, never a mascot suit.
- Every gag has to be a visible physical result: a coin in a slot, pins falling, water draining, a flag coming down.
- One continuous shot, one subject and a LOGIC RULES block. It stops the model from adding a second copy or repeating the payoff.

## Scene prompts

### 01-shell

```text
@Image1 — exact appearance of Mario: one real adult man, about 1.55 metres tall and stocky (the top of his cap reaches an ordinary adult's shoulder), in an exact Mario costume: red cap with a white circle and a red M, thick black moustache, red long-sleeve shirt, blue denim overalls with two big yellow buttons, white gloves, brown work boots. A real person with real skin and real fabric, never a cartoon, never a mascot suit. Preserve his exact face, costume and height throughout.
@Image2 — the exact look of a real green Koopa shell: a hard glossy green domed shell about 40 cm across with a segmented top, a thick white rim and a cream-yellow underside, a solid real object.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A kids' birthday party at an early-2000s bowling alley: glossy wooden lanes, ten white pins standing at the far end of the lane, a glowing scoring monitor overhead, a table with pizza boxes and balloons behind the bowlers.
CHARACTERS: Mario from @Image1 at his real size, plus a dad and two kids at the scoring table who treat him like a normal bowler.
MOOD: Just a birthday party.
TIMELINE:
[0:00–0:01]
The camera films from behind and to the side of Mario, who stands at the foul line of the lane. The green shell from @Image2 rests flat on the lane in front of his boots, ten pins at the far end.
[0:01–0:04]
Mario swings his right boot and kicks the shell like a football. The shell skids flat and fast straight down the middle of the lane, sliding on the wood, never lifting off, and smashes into the pins: a strike, all ten pins scatter into the pit. The camera zooms in on the pins as they fall.
[0:04–0:10]
The camera swings back. Mario turns around and walks back toward the table, and the dad gives him a casual high-five without getting up. A kid keeps eating pizza.
LOGIC RULES: Only one shell, and it slides along the lane like a heavy puck the whole time; it does not fly, does not bounce back, and stays the same size. Exactly ten pins, which only fall when the shell hits them. Mario stays 1.55 m, shorter than the dad. Nobody is hurt. Everyone reacts like this is a normal way to bowl.
SOUND: Bowling alley ambience, the hollow slide of the shell on the lane, a loud crash of pins, kids chattering. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos except the M on the cap.
Stable character appearance throughout. No morphing. No deformation. No objects appearing or disappearing.
```

### 02-block

```text
@Image1 — exact appearance of Mario: one real adult man, about 1.55 metres tall and stocky (the top of his cap reaches an ordinary adult's shoulder), in an exact Mario costume: red cap with a white circle and a red M, thick black moustache, red long-sleeve shirt, blue denim overalls with two big yellow buttons, white gloves, brown work boots. A real person with real skin and real fabric, never a cartoon, never a mascot suit. Preserve his exact face, costume and height throughout.
@Image2 — the exact look of a real yellow ? block (a solid box with a white question mark and four small rivets in the corners) and a real gold coin with an engraved vertical slot line, both physical objects.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A small office break room with a low white drop ceiling, fluorescent lights, a humming snack-and-soda vending machine, a coffee maker on the counter, a fridge covered in notes. The ? block from @Image2 is fixed to the ceiling right beside the vending machine, its bottom about 2 metres above the floor, like an ordinary fixture.
CHARACTERS: Mario from @Image1 at his real size, plus one coworker woman pouring coffee who treats him like a normal colleague.
MOOD: Just a coffee break.
TIMELINE:
[0:00–0:02]
Someone filming in the break room catches Mario standing under the ? block next to the vending machine. He bends his knees and jumps straight up, punching the bottom of the block with one gloved fist. The block jolts up a few centimetres and back, and one gold coin pops out of its top, rises a little and falls.
[0:02–0:05]
Mario catches the falling coin in his glove, steps to the vending machine and pushes the coin into the coin slot.
[0:05–0:10]
A soda can drops into the tray with a thunk. Mario bends, takes the can out and opens it. The coworker keeps pouring her coffee, glances at him and nods.
LOGIC RULES: Only one coin, and it only appears when his fist hits the block. The block stays fixed to the ceiling, the same size the whole time. Mario stays 1.55 m. The coin and the can are real objects with real weight. The coworker reacts like this is how everyone buys a soda.
SOUND: Fluorescent hum, the vending machine buzz, a dull thump on the block, a bright metal coin clink, a can dropping, a can opening with a fizz. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos except the M on the cap.
Stable character appearance throughout. No morphing. No deformation. No objects appearing or disappearing.
```

### 03-pipe

```text
@Image1 — exact appearance of Mario: one real adult man, about 1.55 metres tall and stocky (the top of his cap reaches an ordinary adult's shoulder), in an exact Mario costume: red cap with a white circle and a red M, thick black moustache, red long-sleeve shirt, blue denim overalls with two big yellow buttons, white gloves, brown work boots. A real person with real skin and real fabric, never a cartoon, never a mascot suit. Preserve his exact face, costume and height throughout.
@Image2 — the exact look of a real green warp pipe: a glossy bright-green painted steel pipe about 0.9 metres across with a wider thick rim at the top, sticking straight up about 0.8 metres out of the ground, its opening dark and deep.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A suburban back yard on an overcast morning: a wooden fence, a patio with plastic chairs, a garden hose, wet grass. The warp pipe from @Image2 sticks straight up out of the middle of the lawn like an ordinary drain pipe.
CHARACTERS: Mario from @Image1 at his real size as the plumber on a house call, carrying a red metal toolbox, plus the homeowner, a middle-aged man in a bathrobe and slippers holding a mug, who treats him like any plumber.
MOOD: Just a plumber's visit.
TIMELINE:
[0:00–0:02]
The homeowner, filming, walks Mario across the lawn and points at the pipe. Mario sets his red toolbox down on the grass next to the pipe and steps up onto its rim.
[0:02–0:05]
Mario stands on the rim, squats a little with his arms at his sides, and sinks straight down into the pipe at a slow steady speed, boots first, then overalls, then shoulders, then the red cap, until he is gone.
[0:05–0:10]
The homeowner notices the red toolbox still on the grass, picks it up, walks to the pipe and lowers it down into the dark opening at arm's length. A gloved white hand reaches up from inside and takes it. The homeowner sips his coffee and walks back to the patio.
LOGIC RULES: Only one Mario and one pipe. Mario sinks smoothly and vertically into the pipe, he does not shrink and does not jump. The pipe stays the same size and stays green. The toolbox is the same red toolbox the whole time. The homeowner reacts like this is a normal plumbing job.
SOUND: Birds, a distant lawnmower, a soft metallic slide as Mario sinks, the toolbox clanking. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos except the M on the cap.
Stable character appearance throughout. No morphing. No deformation. No objects appearing or disappearing.
```

### 04-pole

```text
@Image1 — exact appearance of Mario: one real adult man, about 1.55 metres tall and stocky (the top of his cap reaches an ordinary adult's shoulder), in an exact Mario costume: red cap with a white circle and a red M, thick black moustache, red long-sleeve shirt, blue denim overalls with two big yellow buttons, white gloves, brown work boots. A real person with real skin and real fabric, never a cartoon, never a mascot suit. Preserve his exact face, costume and height throughout.
@Image2 — the exact look of a real Super Mario goal flagpole: a thin bright-green painted steel pole about 6 metres tall with a shiny green ball on top, a white triangular flag with a small green round emblem, and the pole set into one large square brown stone block at its base.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: The finish line of a small-town charity 5K run in a park on a sunny morning: an inflatable finish arch, folding tables with paper water cups, a few volunteers in yellow vests, a few tired runners in race bibs walking around in the background. The goal flagpole from @Image2 stands on the grass right next to the finish arch.
CHARACTERS: Mario from @Image1 at his real size, wearing a paper race bib pinned to his overalls, plus one volunteer woman in a yellow vest holding finisher medals, who treats him like any runner.
MOOD: Just a fun run.
TIMELINE:
[0:00–0:01]
A parent filming the finish line catches Mario already hanging on the flagpole about 3 metres up, arms and legs wrapped around it, the white flag just above his head.
[0:01–0:04]
Mario slides straight down the pole at a steady speed, and the white flag slides down the pole just above him the whole way.
[0:04–0:06]
Mario's boots land on the brown stone block at the bottom, the flag stops just above him, and he hops off the block onto the grass.
[0:06–0:10]
The volunteer walks over and hangs a finisher medal around his neck. Mario nods and walks off past the water table, swinging his arms. A runner behind him drinks from a paper cup.
LOGIC RULES: Only one Mario, one pole and one flag. The pole and the stone block stay fixed and the same size. The flag moves down the pole only together with Mario. Mario stays 1.55 m, shorter than the volunteer. Everyone reacts like this is a normal way to finish a race.
SOUND: Park ambience, a squeak of gloves sliding on metal, the thud of boots on stone, people clapping politely in the distance. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos except the M on the cap.
Stable character appearance throughout. No morphing. No deformation. No objects appearing or disappearing.
```

## Character sheet prompts

### mario

```text
Photorealistic character reference sheet of one real adult man, about 1.55 m tall and stocky, wearing an exact, well-made Mario costume copied from the uploaded image: red cotton cap with a white circle and a red M on the front, a thick real black moustache, red long-sleeve shirt, blue denim overalls with two big round yellow buttons, white cotton gloves, chunky brown leather work boots. He is an ordinary real person with a friendly round face, real skin and real fabric, not a cartoon and not a mascot suit. One consistent man in every panel: full-body front view, full-body three-quarter view, full-body side profile, full-body back view, close-up of the face in three-quarter view, frontal close-up of the face. For scale, in the full-body front view he stands next to an ordinary 1.80 m adult in jeans and a grey sweater, whose shoulder is level with the top of his cap. Plain light grey studio background, soft even lighting. No text, no labels, no numbers, no logos except the M on the cap.
```

## Reference image prompts

### koopa-shell

Makes the real Koopa shell, used as @Image2 in the shell scene. Input is the game shell.

```text
Turn the uploaded green Koopa shell into a real, photorealistic physical object photographed on the polished wooden lane of an ordinary bowling alley: a hard glossy green domed shell about 40 cm across, the size of a large bowling-ball bag, with the exact hexagon-segmented top from the image, a thick white rim around the edge and a cream-yellow underside. Real hard plastic material with real reflections. Exactly the game's shape and colours, built for real. No people, no text. Real materials, real shadows, no cartoon look.
```

---

Fan-made. Mario is a trademark of Nintendo. Not affiliated.
