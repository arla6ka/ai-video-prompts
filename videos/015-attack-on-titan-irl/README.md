# 015 · Attack on Titan IRL

Attack on Titan characters in ordinary places: Eren uses his gear to grab paper towels off a top shelf, Annie kicks a stuck snack out of a vending machine, the Beast Titan pitches at a little-league game, Levi cleans a break room after one crumb. Four 10-second takes, filmed like early-2000s camcorder home video.

## How it was made

1. **Character sheets.** `Nano Banana Pro` (`gemini-3-pro-image-preview`) turns official stills of each character (not in this repo) into a photoreal front and side view of a real person in a movie-quality costume, on grey, 16:9. The sheet prompts are below. In the scenes the sheet is `@Image1`, and a second one is `@Image2` when two characters share a shot.
2. **Video.** Give the sheet to `MAGI-2` reference-to-video on fal (`sand-ai/magi-2/reference-to-video`) with the scene prompt. 10 s, 4:3, 30 FPS. One generation per gag.
3. **Edit.** 11 cuts from 4 takes, about 27 seconds. Each take is jump-cut into two or three pieces, and every zoom and whip pan comes from the generation itself. The song runs from the first frame and plays once. Song: Linked Horizon, "Guren no Yumiya".

| Shot | Gag | Characters | Video model | Prompt |
|-|-|-|-|-|
| 1 | Eren and the top shelf | Eren | MAGI-2 | [scenes/01-top-shelf.txt](scenes/01-top-shelf.txt) |
| 2 | Annie's kick | Annie | MAGI-2 | [scenes/02-vending.txt](scenes/02-vending.txt) |
| 3 | The Beast Titan pitches | Beast Titan | MAGI-2 | [scenes/03-pitch.txt](scenes/03-pitch.txt) |
| 4 | Levi and one crumb | Levi | MAGI-2 | [scenes/04-crumb.txt](scenes/04-crumb.txt) |

Tips that made the difference:
- One take per gag. Write the camera moves into the prompt on a cue (the camera makes an abrupt crash zoom onto the ball at 0:02, then zooms back out). The model does the zoom itself, so the edit never fakes one.
- In the edit, jump-cut each take into two or three pieces: setup, the hit, the reaction. That gives 10 to 13 cuts from four generations without adding angles.
- Give every character a real height and say what the people around them do. A bystander who keeps walking or a manager left holding a jacket is the punchline.
- Put the one physical rule of the gag in a LOGIC RULES line (only one crumb on the floor, the ball never touches him). It stops the model from adding props or repeating the gag.

## Scene prompts

### 01-top-shelf

```text
REFERENCES

@Image1 — Exact appearance reference for the scout from the reference sheet: one real young man about 1.70 m tall, shoulder-length dark brown hair tied back, intense green eyes, a short brown jacket with a wings emblem, white trousers, many brown leather straps, knee-high boots, and the metal vertical-maneuvering gear on his hips with two gas canisters and two blade boxes. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real man in a costume in the real world with real weight, real light and real shadows. He is 1.70 metres tall.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a shopper in the aisle of a warehouse store. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Flat fluorescent light or grey daylight, slightly washed-out colours. No cinematic grading.

CAMERA: Entirely handheld by one real person. A shopper stands in the middle of the aisle 6 metres behind @Image1 at chest height, filming straight up the aisle with a lot of bright white ceiling in the upper half of the frame: @Image1 in the middle of the aisle in the lower half, the rack with the paper towels on the right, a store employee with a ladder at the far end. The operator never walks and never moves position: every zoom is an abrupt manual optical zoom from this one spot, with brief focus hunting, and every reframe is a handheld pan or whip from the same spot. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real warehouse club store aisle: steel pallet racks with orange beams on both sides, a pallet of paper towel packs on a rack shelf 4 metres up on the right, a bright white ceiling with one big steel girder crossing above the middle of the aisle, fluorescent lights, concrete floor, an empty shopping cart on the right.

CHARACTERS: @Image1 stands in the middle of the aisle, back three-quarters to the operator. ONE store employee, a real man in a red vest, at the far end, standing beside a tall orange rolling ladder in side profile, both hands on its rail.

PERFORMANCE: @Image1 is focused and intense, like going into battle, deadly serious about paper towels. The employee is deadpan and looks only at the shopping cart and the ladder. Nobody ever faces or looks toward the operator; their eyes stay on each other or on what they are doing.

MOOD: Getting the top shelf.

TIMELINE:

[0:00–0:02]

@Image1 looks up at the paper towels, bends his knees and leans back. Far away the employee pushes the rolling ladder toward him.

[0:02–0:05]

At 2.0s a steel hook shoots from his hip gear straight up with a loud gas hiss and clamps onto the ceiling girder above the aisle with a clank. ONE thick black cable, as thick as a broom handle, now runs from his hip to the girder, a bold black straight line against the white ceiling. The cable jerks tight, his hips are yanked up first, his head, arms and legs lag behind and dangle, and he swings on it like a man on a rope swing, fast and heavy, up to the right onto the shelf. At 3.5s both boots slam onto the shelf edge and it shakes; at that exact moment the camera makes an abrupt, shaky crash zoom up onto him, so he fills the frame, one hand gripping the rack post.

[0:05–0:07.5]

At 5.0s he grabs one pack of paper towels under his arm, steps off and swings back down on the same black cable. The camera zooms back out fast; his boots hit the concrete with a heavy thud, he skids one step, knees bending deep, and dumps the pack into the cart, which rolls a little from the weight.

[0:07.5–0:10]

At 7.5s the camera makes an abrupt zoom past him to the employee at the far end. The employee, in side profile, looks at the cart, shakes his head once, turns his back and walks away to the left pushing the rolling ladder in front of him, its wheels turning, until he is nearly out of the aisle.

LOGIC RULES: The thick black cable is visible in every frame while he is off the floor, attached at his hip and at the girder, straight and tight under his weight. He swings in an arc below the girder; he never floats, jumps or flies. One hook, one cable, one pack of paper towels. The girder and the racks do not break. The ladder moves only because the employee walks and pushes it. Real physics throughout: hands and bodies make real contact, objects have real weight and momentum, every impact follows through and settles, nothing pops in, teleports or disappears. Object counts and sizes never change. Exactly the people described, no duplicates. Nobody is hurt.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. A sharp gas hiss, the cable reel whirring, a loud metal clank, boots slamming on steel, a heavy landing thud, cart wheels rattling, ladder wheels rolling, store hum. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No glow, no flash, no light burst, no sparks, no energy effects, no magic, no lens flare, no light-ups. No actor looks at, smiles at or performs for the lens. No morphing, no extra limbs, no extra fingers, no merged bodies. No blades drawn. No flying, no hovering, no invisible cable. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

### 02-vending

```text
REFERENCES

@Image1 — Exact appearance reference for Annie from the reference sheet: one real small young woman about 1.53 m tall, blonde hair in a messy bun, cold blue eyes, a blank expression, a white hoodie under a short brown jacket, white trousers, leather straps, boots. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real woman in a costume in the real world with real weight, real light and real shadows. She is 1.53 metres tall.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a student filming in a school hallway. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Flat fluorescent light or grey daylight, slightly washed-out colours. No cinematic grading.

CAMERA: Entirely handheld by one real person. A student stands against the opposite wall 4 metres from a snack vending machine at chest height, filming its front at a slight diagonal: the machine in the middle of the frame with empty floor on its left, @Image1 on its right side, a janitor mopping close behind her on the right, 3 metres away. The operator never walks and never moves position: every zoom is an abrupt manual optical zoom from this one spot, with brief focus hunting, and every reframe is a handheld pan or whip from the same spot. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real early-2000s school hallway: grey lockers, a speckled linoleum floor, fluorescent ceiling panels, a tall heavy snack vending machine with bare brown sheet-metal sides, standing free with space on both sides. Behind its big glass window, metal spirals hold small clear see-through plastic bags of yellow popcorn, every bag identical, transparent and completely blank, with no label and no printing. The window reaches almost down to the black dispenser flap at the bottom.

CHARACTERS: @Image1 stands at the right side of the vending machine, facing its right metal side panel. ONE janitor, a real man in his fifties in a grey work shirt, mopping on the right.

PERFORMANCE: @Image1 is blank and done with everything; she never changes expression. The janitor is calm, then wary. Nobody ever faces or looks toward the operator; their eyes stay on each other or on what they are doing.

MOOD: Out of patience.

TIMELINE:

[0:00–0:02.5]

One clear bag of popcorn hangs stuck on the end of its spiral behind the glass, over an empty column. @Image1 taps the glass twice with a finger, looks at the bag, sighs, and takes one step back to the right of the machine.

[0:02.5–0:05]

At 2.5s she plants her left foot, turns her hip and whips her right leg into one fast, heavy roundhouse kick. Her shin slams into the RIGHT METAL SIDE PANEL with a huge metal boom and dents it. The whole heavy machine tips to the left away from her kick, its right feet lifting a hand's width off the floor, every bag inside swings, then it falls back onto its feet with a floor-shaking slam. At the moment of the hit the camera makes an abrupt, shaky crash zoom onto the glass window and the stuck bag: as the machine slams down, the bag shakes loose and drops straight down BEHIND the glass, reflections on the glass passing over it, the same size as the other bags the whole way, and disappears down behind the bottom edge of the window.

[0:05–0:07.5]

At 5.0s the camera zooms back out fast and whips right to the janitor: he flinches, jerks upright with the mop in his hands, stares at the machine, then hurriedly drags his yellow bucket two steps backwards away from @Image1.

[0:07.5–0:10]

At 7.5s the camera whips back: @Image1 bends down, pushes her hand into the dispenser flap, pulls out the clear bag of popcorn, and walks away to the right tearing it open and eating. Hold.

LOGIC RULES: One kick. Her shin hits only the metal side panel, never the glass and never passes through anything. The machine moves only because of the hit, tips away from her and drops back with its full weight. The glass is closed and does not crack; the bag is always inside the machine, behind the glass, until her hand pulls it out of the flap. Exactly one bag falls, straight after the slam. Real physics throughout: hands and bodies make real contact, objects have real weight and momentum, every impact follows through and settles, nothing pops in, teleports or disappears. Object counts and sizes never change. Exactly the people described, no duplicates. Nobody is hurt.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. A finger tapping glass, a huge metal boom, the machine slamming back on the floor, glass rattling, a bag dropping into the tray, a mop clatter, bucket wheels, fluorescent hum. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No glow, no flash, no light burst, no sparks, no energy effects, no magic, no lens flare, no light-ups. No actor looks at, smiles at or performs for the lens. No morphing, no extra limbs, no extra fingers, no merged bodies. No slow motion kick, no broken glass, no leg through the glass, no bag in front of the glass, no readable text, no labels, no logos, no brand names anywhere. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

### 03-pitch

```text
REFERENCES

@Image1 — Exact appearance reference for the Beast from the reference sheet: one real performer about 2.30 m tall in a shaggy light-brown fur ape-like creature suit with very long arms reaching his knees and a calm bearded human-like face. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real performer in a costume in the real world with real weight, real light and real shadows. He is 2.30 metres tall, much taller than everyone.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a parent filming through the backstop at a little-league game. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Flat fluorescent light or grey daylight, slightly washed-out colours. No cinematic grading.

CAMERA: Entirely handheld by one real person. A parent stands behind the chain-link backstop, 4 metres behind home plate and slightly to the first-base side, at chest height, filming at a slight diagonal with the lens already zoomed in: the kid catcher in the lower middle of the frame, the batter and umpire at the right, @Image1 on the mound in the left half, his whole body more than half the frame height, towering over everyone. Chain-link diamonds soft in the near foreground. The operator never walks and never moves position: every zoom is an abrupt manual optical zoom from this one spot, with brief focus hunting, and every reframe is a handheld pan or whip from the same spot. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real neighbourhood little-league baseball field on a grey afternoon: a chain-link backstop, a dirt infield, a chalk batter's box, a few parents on metal bleachers.

CHARACTERS: @Image1 stands on the pitcher's mound holding one real white baseball in his right hand. His thick shaggy brown fur is long and loose and bounces with every move, and his big dark hands are clearly visible at the ends of both arms. ONE kid batter of about ten in a blue helmet, ONE kid catcher of about ten crouched in full catcher's gear, ONE adult umpire in black behind him.

PERFORMANCE: @Image1 is calm and professional like a pro pitcher. The batter is nervous. The catcher is brave and braced. Everyone watches the ball. Nobody ever faces or looks toward the operator; their eyes stay on each other or on what they are doing.

MOOD: A normal little-league game, except the pitcher.

TIMELINE:

[0:00–0:02.5]

The catcher punches his mitt and holds it up. On the mound @Image1 turns side-on, lifts his left knee and draws his very long right arm back behind his shoulder, elbow bent, the white baseball gripped in his hand. The batter takes half a step back in the box.

[0:02.5–0:05]

At 2.5s @Image1 strides forward and whips the arm over. The ball stays in his hand until the arm points straight at the catcher, then leaves his fingertips and flies flat and straight as a white blur, reaching home plate in a fraction of a second and slamming into the catcher's mitt with a violent leather pop and a puff of dust. Only after the ball is in the mitt, the mitt arm is shoved back and the catcher tips backwards out of his crouch onto his back in the dirt, legs up. As he falls the camera makes an abrupt, shaky crash zoom onto him: he lies on his back with the mitt held up and the white ball inside it.

[0:05–0:07.5]

At 5.0s the camera zooms back out fast and whips right to the batter: he is frozen with the bat still on his shoulder, looking down at the catcher, then slowly lowers the bat. The umpire jerks a fist up for a strike.

[0:07.5–0:10]

At 7.5s the camera whips back left and settles wide, a little shaky. The catcher is still lying on his back holding the mitt up. On the mound @Image1 calmly holds out his long arm, palm up, waiting for the ball. Hold.

LOGIC RULES: One ball. It is in his hand, then it crosses in one flat straight line, then it is inside the mitt and stays there. It never goes up into the air. The catcher falls only because the ball hits the mitt: his arm goes back first, then his body, and he lands softly and is fine. Nobody is hit by the ball. @Image1 has two arms and two legs. The fence does not break. Real physics throughout: hands and bodies make real contact, objects have real weight and momentum, every impact follows through and settles, nothing pops in, teleports or disappears. Object counts and sizes never change. Exactly the people described, no duplicates. Nobody is hurt.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. The whoosh of the long arm, a violent leather pop, the catcher landing in the dirt, chain-link rattling, the umpire shouting 'strike', parents gasping. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No glow, no flash, no light burst, no sparks, no energy effects, no magic, no lens flare, no light-ups. No actor looks at, smiles at or performs for the lens. No morphing, no extra limbs, no extra fingers, no merged bodies. No ball floating or hanging in the air, no lob, no second ball, no smoke trail, no fire on the ball, no stiff arms. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

### 04-crumb

```text
REFERENCES

@Image1 — Exact appearance reference for Levi from the reference sheet: one real short man about 1.60 m tall, black undercut hair, cold narrow grey eyes, a blank stern face, a white headscarf, a white cloth mask over his nose and mouth, a white shirt, leather straps, white trousers, knee-high boots, holding a feather duster. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real man in a costume in the real world with real weight, real light and real shadows. He is 1.60 metres tall, shorter than most people.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a coworker standing in the break room doorway. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Flat fluorescent light or grey daylight, slightly washed-out colours. No cinematic grading.

CAMERA: Entirely handheld by one real person. A coworker stands in the break room doorway 4 metres away at chest height, the door frame in the left foreground, filming at a slight diagonal: the office worker standing on the open floor in the middle of the frame, @Image1 behind the counter on the far side, the whole counter top in clear view. The operator never walks and never moves position: every zoom is an abrupt manual optical zoom from this one spot, with brief focus hunting, and every reframe is a handheld pan or whip from the same spot. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real early-2000s office break room: a counter with a coffee machine and a microwave, a laminate table, a plain spotless light-grey linoleum floor, a fridge covered in notes, window blinds.

CHARACTERS: @Image1 stands behind the counter holding, at chest height in plain view, one small wooden hand brush in his right hand and one plain grey metal dustpan in his left hand. ONE office worker, an ordinary heavyset man in his fifties with a bald head, a short grey beard, round wire glasses and a plain dark green polo shirt, stands on the open floor holding one big crumbly chocolate muffin in his right hand, his left hand empty.

PERFORMANCE: @Image1 is cold, precise and deadly serious about the floor. The office worker is relaxed, then frozen mid-chew, cheeks full. Nobody ever faces or looks toward the operator; their eyes stay on each other or on what they are doing.

MOOD: Clean.

TIMELINE:

[0:00–0:02]

The office worker lifts the muffin and takes one big bite. At 1.0s the side of the muffin breaks: four or five dark brown chunks and crumbs fall past his shirt, hit the floor in front of his shoes, bounce once and lie still. Behind the counter @Image1's head snaps toward the crumbs.

[0:02–0:05]

At 2.0s @Image1 plants his left forearm on the counter, pushes off and vaults over it in one quick move, boots first, landing on one knee beside the crumbs with a heavy thud. At the landing the camera makes an abrupt, shaky crash zoom down onto the floor: he sets the dustpan flat against the linoleum and sweeps the brown chunks into it with three fast, hard brush strokes; every chunk and every small crumb rolls into the pan and the floor is left completely clean.

[0:05–0:07.5]

At 5.0s the camera zooms back out fast and whips up to the office worker's face: he has stopped chewing, cheeks full, crumbs on his lips, eyes looking down at @Image1.

[0:07.5–0:10]

At 7.5s the camera zooms back out: @Image1, now standing in side profile close to the office worker, holds the dustpan level right under the man's chin like a plate, staring up at him. The man slowly chews once, and a single crumb drops from his mouth into the dustpan. Neither of them moves. Hold.

LOGIC RULES: One muffin, one brush, one dustpan. The crumbs are solid dry cake pieces that fall straight down, bounce a little and stay where they land until the brush pushes them into the dustpan. The brush and the dustpan stay in his hands the whole time. He vaults by pushing off the counter with his arm, his weight carries him over and his knee takes the landing. The man keeps holding the muffin. Real physics throughout: hands and bodies make real contact, objects have real weight and momentum, every impact follows through and settles, nothing pops in, teleports or disappears. Object counts and sizes never change. Exactly the people described, no duplicates. Nobody is hurt.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. Chewing, crumbs pattering on linoleum, an arm slapping the counter, a thud of a knee on linoleum, fast stiff brush strokes, crumbs rattling in a metal dustpan, microwave hum. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No glow, no flash, no light burst, no sparks, no energy effects, no magic, no lens flare, no light-ups. No actor looks at, smiles at or performs for the lens. No morphing, no extra limbs, no extra fingers, no merged bodies. No resemblance of the office worker to any actor or celebrity. No feather duster. No weapons. No liquid, no stain, no smear on the floor, no dust cloud, no floating crumbs. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

## Character sheet prompts

### eren

```text
Photorealistic character reference photo of a real person in a real, movie-quality costume and wig that match the character in the reference images exactly. Two views side by side on a plain light grey studio background: full body front view and full body side view. Real skin, real fabric, real hair, natural soft light, no anime look, no text, no blood. A young man about 1.70 m tall, shoulder-length dark brown hair tied back loosely, intense green eyes, the exact Survey Corps uniform: short brown jacket with the wings emblem, white trousers, many brown leather straps around the legs and chest, knee-high boots, and the vertical-maneuvering gear on his hips: two metal grip handles, two gas canisters and blade boxes on each thigh.
```

### annie

```text
Photorealistic character reference photo of a real person in a real, movie-quality costume and wig that match the character in the reference images exactly. Two views side by side on a plain light grey studio background: full body front view and full body side view. Real skin, real fabric, real hair, natural soft light, no anime look, no text, no blood. A small young woman about 1.53 m tall, blonde hair in a messy bun with loose side bangs, cold blue eyes, a hooked nose, a blank expression, a white hoodie under a short brown Military Police jacket, white trousers, leather straps, boots.
```

### beast

```text
Photorealistic character reference photo, two views side by side on a plain light grey studio background: full body front and side. One real performer about 2.30 m tall on stilts inside a movie-quality ape-like creature suit matching the creature in the reference images: covered in long shaggy light-brown fur, very long arms reaching the knees, a human-like bearded face with a calm look. Real fur, natural light, no text, family-friendly.
```

### levi

```text
Photorealistic character reference photo of a real person in a real, movie-quality costume and wig that match the character in the reference images exactly. Two views side by side on a plain light grey studio background: full body front view and full body side view. Real skin, real fabric, real hair, natural soft light, no anime look, no text, no blood. A short man about 1.60 m tall, black undercut hair, cold narrow grey eyes, a blank stern face, a white cloth headscarf tied over his hair, a white cloth mask over his nose and mouth, a white cravat, a white shirt, the Survey Corps leather straps, white trousers, knee-high boots, holding a feather duster.
```

---

Fan-made. Attack on Titan is by Hajime Isayama / Kodansha / WIT Studio / MAPPA. Not affiliated.
