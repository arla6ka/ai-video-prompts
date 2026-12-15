# 016 · Frieren IRL

Frieren and her party in ordinary places: a mimic chest at a furniture store swallows Frieren, Stark wins an armwrestle with his eyes shut, Fern drags a sleeping Frieren off a display bed, and Himmel stands on a plinth in a town square until a worker pressure-washes him. Four 10-second takes, filmed like early-2000s camcorder home video.

## How it was made

1. **Character sheets.** `Nano Banana Pro` (`gemini-3-pro-image-preview`) turns official stills of each character (not in this repo) into a photoreal front and side view of a real person in a movie-quality costume, on grey, 16:9. The sheet prompts are below. In the scenes the sheet is `@Image1`, and a second one is `@Image2` when two characters share a shot.
2. **Video.** Give the sheet to `MAGI-2` reference-to-video on fal (`sand-ai/magi-2/reference-to-video`) with the scene prompt. 10 s, 4:3, 30 FPS. One generation per gag.
3. **Edit.** 11 cuts from 4 takes, about 25 seconds. Each take is jump-cut into two or three pieces, and every zoom and whip pan comes from the generation itself. The song runs from the first frame and plays once. Song: YOASOBI, "Yuusha".

| Shot | Gag | Characters | Video model | Prompt |
|-|-|-|-|-|
| 1 | The mimic chest | Frieren, Fern | MAGI-2 | [scenes/01-mimic.txt](scenes/01-mimic.txt) |
| 2 | Stark armwrestles | Stark | MAGI-2 | [scenes/02-armwrestle.txt](scenes/02-armwrestle.txt) |
| 3 | Five more minutes | Frieren, Fern | MAGI-2 | [scenes/03-duvet.txt](scenes/03-duvet.txt) |
| 4 | Himmel's statue | Himmel | MAGI-2 | [scenes/04-statue.txt](scenes/04-statue.txt) |

Tips that made the difference:
- One take per gag. Write the camera moves into the prompt on a cue (the camera makes an abrupt crash zoom onto the ball at 0:02, then zooms back out). The model does the zoom itself, so the edit never fakes one.
- In the edit, jump-cut each take into two or three pieces: setup, the hit, the reaction. That gives 10 to 13 cuts from four generations without adding angles.
- Give every character a real height and say what the people around them do. A bystander who keeps walking or a manager left holding a jacket is the punchline.
- Put the one physical rule of the gag in a LOGIC RULES line (only one crumb on the floor, the ball never touches him). It stops the model from adding props or repeating the gag.

## Scene prompts

### 01-mimic

```text
REFERENCES

@Image1 — Exact appearance reference for Frieren from the reference sheet: one real petite young woman about 1.50 m tall with long pointed elf ears, long silver-white hair in two low twin tails, calm sleepy half-lidded green eyes, a white capelet with gold trim, a white tunic, black tights, brown boots, red teardrop earrings. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real woman in a costume in the real world with real weight, real light and real shadows. She is 1.50 metres tall, shorter than everyone around her. Her elf ears and silver hair never change.
@Image2 — Exact appearance reference for Fern from the reference sheet: one real young woman about 1.65 m tall with long straight purple hair and a butterfly hair ornament, a calm deadpan face, a long black dress with a white collar under a long white coat. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image2. Do not redesign or beautify the character. It is a physically real woman in a costume in the real world with real weight, real light and real shadows. She is 1.65 metres tall.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a shopper standing in the furniture aisle of a warehouse store. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Flat fluorescent store light, warm bar tungsten or grey winter daylight, slightly washed-out colours, the silver hair and the costumes are the brightest things in frame. No cinematic grading.

CAMERA: Entirely handheld by one real person. The operator stands in the furniture aisle 4 metres from the chest at chest height, the arm of a display sofa in the left foreground. The operator never walks: every change of framing is an optical zoom or a pan from the same spot. At 2.6s, the exact moment the lid snaps shut on her, the operator fires a sudden crash zoom onto the chest and her kicking boots. At 5.5s a rapid zoom back out to the wide view as @Image2 walks in. At 8.5s a fast whip pan left to the store employee, then hold. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real early-2000s warehouse club store furniture aisle: display sofas, dining sets with price signs, tall steel racks of boxed furniture, polished grey concrete floor, fluorescent lights. In the middle of the floor sits ONE old wooden treasure chest with iron bands, about 80 cm long, on four little iron feet, its lid closed. ONE store employee in a red vest leans on a pallet jack 6 metres to the left.

CHARACTERS: @Image1 kneels in front of the closed chest. @Image2 stands off frame to the right and walks in later. The employee watches.

PERFORMANCE: @Image1 is calm and curious and never learns. @Image2 is tired and deadpan, she has done this a hundred times. The employee stares, frozen, holding the pallet jack. Nobody performs for the camera. No exaggerated faces.

MOOD: She always opens the chest.

TIMELINE:

[0:00–0:02.5]

Wide handheld view. @Image1 kneels at the closed chest, lifts the heavy lid with both hands and leans in to look. The inside of the lid has a row of big pointed wooden teeth.

[0:02.5–0:05.5]

At 2.6s the lid slams down on her head and shoulders with a heavy wooden clack and pulls her in head-first, her weight tipping forward over the chest until she is in up to the waist, her legs in black tights and brown boots flipping up into the air. Crash zoom on the chest: her boots kick and scissor, the chest rocks and hops on its iron feet with every kick and scrapes across the concrete.

[0:05.5–0:08.5]

At 5.5s the camera zooms back out. @Image2 walks in from the right, bends, grips both of @Image1's ankles with both hands, plants her feet and leans back with her whole body weight. At 6.6s the lid jolts open and @Image1 slides out of the chest on her back in one long pull, her white capelet dragging across the polished floor, silver twin tails trailing. The lid drops shut on the empty chest.

[0:08.5–0:10]

Whip pan left to the employee, frozen on his pallet jack, then back: @Image1 sits up on the floor, silver hair a mess, completely calm, already looking at the chest again. @Image2 lets go and looks at the ceiling.

LOGIC RULES: Exactly one chest, it keeps its size, it moves only when a kick pushes it. Exactly two women and one employee. @Image1 goes in head-first only to the waist and comes out whole, no injury. Her two legs and two boots stay attached to her body. PHYSICS: every touch is real contact, hands visibly grip and press, never hover. Bodies and objects have real weight and momentum, a fall follows through to the floor and settles. Every person and object exists from the first frame and never pops in or vanishes. Counts and sizes stay the same the whole shot.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. The heavy wooden clack of the lid, muffled thumps of boots kicking wood, iron feet scraping concrete, a fabric whoosh as she slides out, store hum, a pallet jack beeping far away. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No glow, no flash, no light burst, no lens flare, no sparkles, no magic light, no energy effects, nothing lights up. No actor ever looks at or performs for the lens. No morphing, no extra arms, legs, hands or fingers. No blood. No second chest. No talking. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

### 02-armwrestle

```text
REFERENCES

@Image1 — Exact appearance reference for Stark from the reference sheet: one real young man about 1.80 m tall, broad and muscular, short spiky red hair, a nervous worried face, a dark sleeveless top under a red jacket, dark trousers, boots. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real man in a costume in the real world with real weight, real light and real shadows. He is 1.80 metres tall. He does not carry his axe in this scene.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a customer standing by the bar. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Flat fluorescent store light, bright afternoon window light or grey winter daylight, slightly washed-out colours, the silver hair and the costumes are the brightest things in frame. No cinematic grading.

CAMERA: Entirely handheld by one real person. The operator stands 3 metres from the table at chest height, side-on so both arm-wrestlers are in profile, @Image1 on the left, the bodybuilder on the right with clear empty floor to the right of his stool, the four standing customers visible behind the table the whole time. The operator never walks: every change of framing is an optical zoom or a pan from the same spot. At 2.8s, the exact moment the hand hits the table, the operator fires a sudden crash zoom onto the pinned hands. At 4.0s a rapid zoom back out to the same wide view, wide enough to see a whole body on the floor. At 7.6s a fast crash zoom to a chest-up view of @Image1 with the customers behind him, then hold. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real early-2000s neighbourhood sports bar at two in the afternoon, BRIGHT: big front windows behind the operator flood the whole room with white daylight, fluorescent ceiling panels are on, cream-painted walls, pale wood floor, a TV showing a game. Everything and everyone is evenly and brightly lit, no dark corners. One small square wooden table, completely bare. Four real men of about 40 in T-shirts stand in a row right behind the table, each holding a beer bottle, watching. The floor to the right of the table is empty.

CHARACTERS: @Image1 sits on a stool facing ONE huge bodybuilder, a real man of about 35 with enormous arms in a tight white tank top, also on a stool. Their right hands are locked, elbows planted on the bare table.

PERFORMANCE: @Image1 is scared stiff: inner eyebrows pushed high up, wide wet eyes fixed on the bodybuilder's arm, mouth pulled into a trembling grimace, sweat on his forehead, shoulders up at his ears, upper body leaning far back away from the man. The bodybuilder is relaxed and bored with a lazy smirk. After the slam @Image1 is horrified at what he did. The four men go quiet and back off. Small real reactions, nobody performs for the camera.

MOOD: He did not mean to.

TIMELINE:

[0:00–0:02.7]

Wide handheld view. @Image1 is already shaking from head to foot, he shakes his head quickly, looks at the huge arm, swallows, then turns his face away from the man and squeezes his eyes shut. The bodybuilder smirks at him. The locked hands stay upright.

[0:02.7–0:04.0]

At 2.8s, with his eyes shut and his face turned away, @Image1 flinches and his arm drives the bodybuilder's hand down in one fast arc, the back of the bodybuilder's hand hits the wood with a heavy bang, the table jolts. Crash zoom on the pinned hands.

[0:04.0–0:07.6]

The camera zooms back out. The same momentum yanks the bodybuilder's shoulder down, his stool tips over and he falls sideways to the right onto the empty floor with a thud, his whole body in clear view, and lies on his back blinking. All four men behind the table tilt their heads down together to look at him on the floor. @Image1 opens one eye, sees him, and slaps both hands over his mouth.

[0:07.6–0:10]

Crash zoom to @Image1 chest-up: wide horrified eyes over his hands, he bows his head again and again in apology toward the floor. Behind him the four men raise their eyes from the floor to him and together take one slow step backward. Hold.

LOGIC RULES: Exactly two arm-wrestlers, two right hands, each with five fingers. Exactly four men behind the table, the same four from the first frame to the last, always in the same place behind the table. One slam only. Nothing on the table. The bodybuilder falls because his arm is pulled down and his stool tips under him. Nobody is hurt. PHYSICS: every touch is real contact, hands visibly grip and press, never hover. Bodies and objects have real weight and momentum, a fall follows through to the floor and settles. Every person and object exists from the first frame and never pops in or vanishes. Counts and sizes stay the same the whole shot.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. Bar chatter, the TV game, a heavy bang of the hand on wood, the table legs scraping, a stool clattering, a body thud, then silence, one shoe scuffing backward. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No glow, no flash, no light burst, no lens flare, no sparkles, no magic light, no energy effects, nothing lights up. No actor ever looks at or performs for the lens. No morphing, no extra arms, legs, hands or fingers. No dark room, no night, no underexposed image. No broken table. No glasses on the table. No talking. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

### 03-duvet

```text
REFERENCES

@Image1 — Exact appearance reference for Frieren from the reference sheet: one real petite young woman about 1.50 m tall with long pointed elf ears, long silver-white hair in two low twin tails, calm sleepy half-lidded green eyes, a white capelet with gold trim, a white tunic, black tights, brown boots, red teardrop earrings. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real woman in a costume in the real world with real weight, real light and real shadows. She is 1.50 metres tall, shorter than everyone around her. Her elf ears and silver hair never change.
@Image2 — Exact appearance reference for Fern from the reference sheet: one real young woman about 1.65 m tall with long straight purple hair and a butterfly hair ornament, a calm deadpan face, a long black dress with a white collar under a long white coat. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image2. Do not redesign or beautify the character. It is a physically real woman in a costume in the real world with real weight, real light and real shadows. She is 1.65 metres tall.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a shopper standing in the mattress department. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Flat fluorescent store light, warm bar tungsten or grey winter daylight, slightly washed-out colours, the silver hair and the costumes are the brightest things in frame. No cinematic grading.

CAMERA: Entirely handheld by one real person. The operator stands in the aisle at the foot of the next display bed, 4 metres away at chest height, filming the bed from the side, a price sign on a stand in the right foreground. The operator never walks: every change of framing is an optical zoom or a pan from the same spot. At 3.6s, the exact moment @Image1 drops off the mattress onto the carpet, the operator fires a sudden crash zoom onto her sleeping face on the floor. At 5.4s a rapid zoom back out as she is dragged along the aisle. At 8.0s a fast whip pan left to the salesman, then hold. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real early-2000s department store mattress section: rows of display beds with white sheets and pillows, price signs on stands, grey carpet, fluorescent lights. One low display bed has a thick white duvet on it. ONE salesman, a real man in his thirties in a shirt and tie, sits at a desk 6 metres to the left typing.

CHARACTERS: @Image1 is fast asleep curled up under the white duvet, both small fists clutching the far edge of the duvet under her chin. @Image2 stands at the side of the bed.

PERFORMANCE: @Image1 stays deeply asleep the whole time, peaceful face. @Image2 is deadpan and done with it. The salesman glances up, then goes back to typing. Nobody performs for the camera. No exaggerated faces.

MOOD: Five more minutes.

TIMELINE:

[0:00–0:02.5]

Wide handheld view. @Image1 sleeps under the duvet, silver hair and elf ears on the pillow, fists clutching the duvet. @Image2 grabs the near corner of the duvet with both hands.

[0:02.5–0:05.4]

At 2.5s @Image2 yanks the duvet and walks backward pulling it. @Image1, still asleep, does not let go, so the taut duvet drags her: she slides across the mattress, over the edge, and at 3.6s drops onto the carpet with a soft thump. Crash zoom on her face on the carpet: eyes closed, still asleep, fists still holding the duvet.

[0:05.4–0:08.0]

At 5.4s the camera zooms back out. @Image2 keeps walking backward down the aisle hauling the duvet like a sled, @Image1 lying on it curled up and asleep, sliding along the carpet behind her.

[0:08.0–0:10]

Whip pan left to the salesman at his desk: he looks up, watches them slide past, then goes back to typing. Hold.

LOGIC RULES: Exactly one bed, one duvet, two women, one salesman. The duvet stays one connected piece of fabric between @Image2's hands and @Image1's fists, pulled taut. @Image1 drops from the low mattress onto the carpet with real weight and is not hurt. She moves only because the duvet pulls her. PHYSICS: every touch is real contact, hands visibly grip and press, never hover. Bodies and objects have real weight and momentum, a fall follows through to the floor and settles. Every person and object exists from the first frame and never pops in or vanishes. Counts and sizes stay the same the whole shot.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. Store hum, the duvet whooshing, bedsprings creaking, a soft body thump on carpet, fabric hissing over carpet, a keyboard clicking. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No glow, no flash, no light burst, no lens flare, no sparkles, no magic light, no energy effects, nothing lights up. No actor ever looks at or performs for the lens. No morphing, no extra arms, legs, hands or fingers. No second duvet. No talking. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

### 04-statue

```text
REFERENCES

@Image1 — Exact appearance reference for Himmel from the reference sheet: one real young man about 1.75 m tall, wavy blue hair, a confident heroic smile, a blue-and-white hero tunic, white trousers, a long cream cape, black boots, a sword at his hip. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real man in a costume in the real world with real weight, real light and real shadows. He is 1.75 metres tall.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a passer-by standing by a lamp post in the town square. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Flat fluorescent store light, bright afternoon window light or grey winter daylight, slightly washed-out colours, the silver hair and the costumes are the brightest things in frame. No cinematic grading.

CAMERA: Entirely handheld by one real person. The operator stands 6 metres from the plinths at chest height, facing them square on. The operator never walks: every change of framing is an optical zoom or a pan from the same spot. At 2.5s, the exact moment the water hits @Image1, the operator fires a sudden crash zoom to a waist-up view of @Image1. At 6.2s a rapid zoom back out to the wide view. At 7.8s a fast whip pan right to the old woman on the bench, then hold. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real small-town square in winter, grey daylight: bare trees, a row of three low stone plinths, wet cobblestones, pigeons on the ground. The left and right plinths hold old weathered bronze statues of generals. ONE real elderly woman of about 75 in a brown wool coat and headscarf sits on a park bench 4 metres to the right of the plinths, exactly one closed black umbrella lying across her lap.

CHARACTERS: @Image1 stands perfectly still on the middle plinth in a heroic statue pose: chin raised, head turned three-quarters to the right, eyes fixed on the far rooftops and never toward the camera, left hand on the hilt of his sheathed sword, right fist on his hip, cape hanging down. ONE city worker, a real man of about 50 in an orange hi-vis jacket and rubber boots, stands on the cobbles in front of the plinths and holds a pressure-washer wand on a long yellow hose.

PERFORMANCE: @Image1 never moves and holds his confident heroic smile no matter what. The worker treats him like one more statue. The old woman is deadpan, she has seen it every spring. No exaggerated faces.

MOOD: Spring cleaning.

TIMELINE:

[0:00–0:02.4]

Wide handheld view. The worker finishes spraying the bronze statue on the left, then swings the wand over to the middle plinth and points it up at @Image1. @Image1 is completely dry, his hair fluffy.

[0:02.4–0:04.2]

At 2.5s the jet hits @Image1 in the middle of his chest and bursts into a big splash over his chin. Crash zoom to waist-up. The blue tunic turns almost black with water.

[0:04.2–0:06.2]

The jet climbs from his chest up over his head and back down. When it leaves his head, all the volume of his hair is gone: the blue hair is soaked dark navy, hanging in long flat strands stuck to his forehead, cheeks and over one eye, water pouring off the tips, off his nose and off his chin. The cream cape is soaked dark brown-grey and clings to his shoulders like a wet towel. His smile has not moved. He spits out one thin stream of water and keeps smiling.

[0:06.2–0:07.8]

The camera zooms back out: the worker swings the jet on to the statue on the right, pigeons scattering. @Image1 stands drenched, flat dark hair, dark heavy cape hanging straight down, water running off him onto the plinth, still in his pose.

[0:07.8–0:10]

Whip pan right to the old woman on the bench as fine spray drifts over her: without any expression she opens the one umbrella from her lap and holds it over her head. Hold.

LOGIC RULES: Exactly three plinths, two bronze statues and one Himmel, one worker, one wand, one hose, one old woman, one single umbrella. Once wet he stays wet: after 4.2s his hair is flat and dark and his cape is dark in every frame. The jet always comes out of the tip of the wand in a straight line and stops when it hits something. His feet stay planted on the plinth. Plain clear tap water. PHYSICS: every touch is real contact, hands visibly grip and press, never hover. Bodies and objects have real weight and momentum, a fall follows through to the floor and settles. Every person and object exists from the first frame and never pops in or vanishes. Counts and sizes stay the same the whole shot.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. The roar of the pressure washer motor, the hiss and slap of the jet on bronze and on fabric, water splattering on cobbles, pigeon wings, the umbrella snapping open. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No glow, no flash, no light burst, no lens flare, no sparkles, no magic light, no energy effects, nothing lights up. No actor ever looks at or performs for the lens. No morphing, no extra arms, legs, hands or fingers. No dry fluffy hair after he is sprayed. No dry cape after he is sprayed. No talking. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

## Character sheet prompts

### frieren

```text
Photorealistic character reference photo of a real person in a real, movie-quality costume and wig that match the character in the reference images exactly. Two views side by side on a plain light grey studio background: full body front view and full body side view. Real skin, real fabric, real hair, natural soft light, no anime look, no text. A petite young woman about 1.50 m tall with long pointed elf ears, long silver-white hair in two low twin tails, calm half-lidded green eyes, a neutral sleepy expression, the exact white-and-gold outfit from the images (white capelet with gold trim, white tunic, black tights, brown boots), red teardrop earrings, holding her wooden staff with a red gem.
```

### fern

```text
Photorealistic character reference photo of a real person in a real, movie-quality costume and wig that match the character in the reference images exactly. Two views side by side on a plain light grey studio background: full body front view and full body side view. Real skin, real fabric, real hair, natural soft light, no anime look, no text. A young woman about 1.65 m tall with long straight purple hair and a butterfly hair ornament, purple eyes, a calm deadpan face, the exact long black dress with a white collar and the white coat from the images, holding a long wooden staff.
```

### stark

```text
Photorealistic character reference photo of a real person in a real, movie-quality costume and wig that match the character in the reference images exactly. Two views side by side on a plain light grey studio background: full body front view and full body side view. Real skin, real fabric, real hair, natural soft light, no anime look, no text. A young man about 1.80 m tall, broad and muscular, short spiky red hair, a nervous worried face, the exact outfit from the images (dark sleeveless top, brown jacket, belt, dark trousers, boots), a big double-bladed battle axe strapped to his back.
```

### himmel

```text
Photorealistic character reference photo of a real person in a real, movie-quality costume and wig that match the character in the reference images exactly. Two views side by side on a plain light grey studio background: full body front view and full body side view. Real skin, real fabric, real hair, natural soft light, no anime look, no text. A young man about 1.75 m tall, wavy blue hair, a confident heroic smile, the exact white-and-blue hero outfit with the cape from the images, a sword at his hip.
```

---

Fan-made. Frieren: Beyond Journey's End is by Kanehito Yamada and Tsukasa Abe / Shogakukan / Madhouse. Not affiliated.
