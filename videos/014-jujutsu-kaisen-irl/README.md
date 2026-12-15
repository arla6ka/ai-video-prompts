# 014 · Jujutsu Kaisen IRL

Jujutsu Kaisen sorcerers in ordinary places: Gojo stops every dodgeball in a school gym, Megumi's shadow dogs catch a purse snatcher, Nanami leaves the office at exactly five, Yuji punches a stuck snack out of a vending machine. Four 10-second takes, filmed like early-2000s camcorder home video.

## How it was made

1. **Character sheets.** `Nano Banana Pro` (`gemini-3-pro-image-preview`) turns official stills of each character (not in this repo) into a photoreal front and side view of a real person in a movie-quality costume, on grey, 16:9. The sheet prompts are below. In the scenes the sheet is `@Image1`, and a second one is `@Image2` when two characters share a shot.
2. **Video.** Give the sheet to `MAGI-2` reference-to-video on fal (`sand-ai/magi-2/reference-to-video`) with the scene prompt. 10 s, 4:3, 30 FPS. One generation per gag.
3. **Edit.** 12 cuts from 4 takes, about 27 seconds. Each take is jump-cut into two or three pieces, and every zoom and whip pan comes from the generation itself. The song runs from the first frame and plays once. Song: King Gnu, "SPECIALZ".

| Shot | Gag | Characters | Video model | Prompt |
|-|-|-|-|-|
| 1 | Gojo at dodgeball | Gojo | MAGI-2 | [scenes/01-dodgeball.txt](scenes/01-dodgeball.txt) |
| 2 | Megumi and the purse snatcher | Megumi | MAGI-2 | [scenes/02-purse.txt](scenes/02-purse.txt) |
| 3 | Nanami at five o'clock | Nanami | MAGI-2 | [scenes/03-five.txt](scenes/03-five.txt) |
| 4 | Yuji and the stuck snack | Yuji | MAGI-2 | [scenes/04-vending.txt](scenes/04-vending.txt) |

Tips that made the difference:
- One take per gag. Write the camera moves into the prompt on a cue (the camera makes an abrupt crash zoom onto the ball at 0:02, then zooms back out). The model does the zoom itself, so the edit never fakes one.
- In the edit, jump-cut each take into two or three pieces: setup, the hit, the reaction. That gives 10 to 13 cuts from four generations without adding angles.
- Give every character a real height and say what the people around them do. A bystander who keeps walking or a manager left holding a jacket is the punchline.
- Put the one physical rule of the gag in a LOGIC RULES line (only one crumb on the floor, the ball never touches him). It stops the model from adding props or repeating the gag.

## Scene prompts

### 01-dodgeball

```text
REFERENCES

@Image1 — Exact appearance reference for Gojo from the reference sheet: one real tall slim young man about 1.90 m tall, spiky white hair standing up, a black cloth blindfold tied over his eyes (a blindfold, NOT sunglasses), a relaxed cocky smile, a high-collared dark navy school uniform. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real man in a costume in the real world with real weight, real light and real shadows. He is 1.90 metres tall, taller than everyone around him. The black cloth blindfold stays on over his eyes the whole time, never sunglasses.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a student sitting on the bottom row of the bleachers. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Hard overhead fluorescent and sodium gym light, slightly washed-out colours, a faint yellow-green cast, shiny varnished wood floor. No cinematic grading.

CAMERA: Entirely handheld by one real person. The operator sits on the bottom bleacher row at the SIDELINE, 3 metres from @Image1 at chest height, filming straight across the court from the side: @Image1 stands LARGE on the RIGHT third of the frame from the knees up, in side profile facing LEFT; the six throwers stand smaller and further away on the LEFT side of the frame, facing RIGHT. At 1.3s, the instant the balls stop in the air, the operator fires a sudden crash zoom in on @Image1's face and the nearest hanging ball. At 3.5s, as the balls drop, a rapid zoom back out to the wide. At 5.5s a fast whip pan right, past @Image1, to the gym teacher, and at 6.0s a second sudden crash zoom in on the teacher until his head and chest fill the frame. The operator never leaves that spot: every move is an optical zoom, a pan or a whip pan from where they stand. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real high-school gym with a dodgeball game: a painted centre line on the wooden floor, folded bleachers, basketball hoops, red rubber playground dodgeballs, a gym teacher standing at the right sideline just 3 metres behind @Image1.

CHARACTERS: @Image1 alone on the right half of the court in strict side profile, face and chest turned left toward the students, hands in his trouser pockets. Six real teenage students in a loose uneven row on the left half, facing right, each with one red dodgeball, six clearly DIFFERENT people in grey gym shirts and red shorts: a tall skinny boy with curly black hair, a short stocky boy with a buzz cut, a girl with a blonde ponytail, a boy with long brown hair and glasses, a girl with dark braids, a red-haired boy. ONE gym teacher, a real man in his fifties with a grey moustache, a completely plain grey cotton sweatshirt with no logo, no stripes and no lettering, and a big shiny silver whistle on a black cord held between his lips.

PERFORMANCE: @Image1 is relaxed and bored, chin up, never reacts. Each student throws in their own way, slightly out of sync. Afterwards they straighten up, arms falling to their sides, look at the balls, look at each other, one takes a step back. The teacher stares at @Image1 in side profile, his eyebrows climb, his jaw slowly drops. Real faces, nothing exaggerated. Everyone watches the action, never the camera.

MOOD: Infinity.

TIMELINE:

[0:00–0:01.3]

The throw is already happening on the first frame: arms whipping through one after another, six red balls leaving the students' hands and flying fast from left to right at @Image1, who stands large on the right with his hands in his pockets.

[0:01.3–0:03.5]

At 1.3s the balls slow smoothly over their last half metre and stop dead in the air just in front of him, the nearest one 5 cm from his nose. Exactly then the operator crash-zooms in until @Image1's face in side profile and the nearest ball fill the frame, a thin gap of air between them, the zoom hunting focus for a moment. The balls still spin slowly in place, trembling slightly. At 2.8s he raises one hand and flicks two fingers.

[0:03.5–0:05.5]

At 3.5s, right after the flick, all six balls drop straight down at once with real weight, smack the wooden floor, bounce lower and lower and roll apart. As they drop the operator rapidly zooms back out to the wide: the six students slowly straighten up from their throws, arms dropping to their sides, staring at the balls rolling on the floor, two of them turning to look at each other, the blonde girl taking one step back.

[0:05.5–0:10]

At 5.5s the operator whip-pans right to the gym teacher standing in side profile, staring left at @Image1, the whistle between his lips. At 6.0s the operator crash-zooms in on him, head and chest filling the frame. At 6.8s his jaw drops open and the big silver whistle falls out of his mouth, drops to the end of its cord and bounces and swings on the middle of his chest. He does not move, mouth open, still staring left. Hold on his face to the end.

LOGIC RULES: The students are always on the left and @Image1 always on the right, facing each other; nobody stands behind him in the line of fire. The balls travel only left to right. Exactly six students and exactly six red balls from the first frame to the last, never more. The balls never touch @Image1: they decelerate, hang, then fall with real weight when released. The whistle is in the teacher's lips BEFORE his jaw drops and falls only after. Real physics everywhere: every object keeps its exact shape, size and colour from the first frame to the last; objects have real weight and momentum, falling things accelerate down and bounce or roll to a stop; when a hand or body hits something there is visible contact and follow-through; anything handed over actually arrives in the other person's hands and its weight pulls them down; the number of people and objects never changes, nothing appears or disappears. Nobody is hurt.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. Sneakers squeaking on the wooden floor, six rubber balls whooshing, the whooshes cutting to dead silence while the balls hang, six rubber bounces echoing in the gym, a whistle clinking on its cord. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No identical students, no twins, no synchronised throw, no students frozen in a bent throwing pose after the balls drop. No brand logo, no sportswear stripes, no lettering on any clothes. No distant tiny teacher. No front view of @Image1, no balls coming from behind. No visible barrier, no blue glow, no ripple in the air. No ball passing through him, vanishing or multiplying. No sunglasses. No glow, no flash, no light burst, no sparks, no energy effect, no aura, no smoke puff, no lens flare, no light-up of any kind. Nobody looks into the lens or performs for the camera. No object appearing from nowhere or popping into frame. No object changing shape, melting or turning into a blob. No morphing faces. No duplicated people, no merged limbs, no extra fingers, no extra arms or legs. No blood, no injuries. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

### 02-purse

```text
REFERENCES

@Image1 — Exact appearance reference for Megumi from the reference sheet: one real slim young man about 1.75 m tall, spiky black hair, a calm serious face, a dark high-collared school uniform, brown boots. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real man in a costume in the real world with real weight, real light and real shadows. He is 1.75 metres tall.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a person sitting on a park bench beside the path. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Flat overcast daylight in a city park, soft shadows, muted greens, slightly washed-out colours. No cinematic grading.

CAMERA: Entirely handheld by one real person. The operator sits on a bench 5 metres to the SIDE of a straight park path, at chest height, filming across the path so people on it move from left to right and everyone is seen in side profile. At 2.2s a fast whip pan left to @Image1. At 4.5s a whip pan right following the dogs, and at 5.0s, at the instant of the tackle, a sudden crash zoom in on the impact. At 7.0s a rapid zoom out and a pan left to the old woman. The operator never leaves that spot: every move is an optical zoom, a pan or a whip pan from where they stand. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real city park in autumn: a straight paved path crossing the frame from left to right, grass on both sides, bare trees, a few joggers far away in the background.

CHARACTERS: On the LEFT of the path @Image1 stands in side profile facing RIGHT, with TWO big dogs sitting at his heels from the first frame, both also in side profile looking right: one big pure-white wolf-like dog and one big pure-black wolf-like dog, real living animals the size of large huskies with real fur, weight and paws. A few metres ahead of him in the middle of the path, ONE old woman in a beige coat with one brown leather handbag on her arm. ONE thief, a real young man in a grey hoodie and jeans.

PERFORMANCE: @Image1 is calm and serious, his eyes locked on the thief running away to the right. The dogs stare at the thief like trained dogs waiting for a command. The old woman is startled, then relieved. The thief is panicked. Real faces, nothing exaggerated. Everyone watches the action, never the camera.

MOOD: Divine Dogs.

TIMELINE:

[0:00–0:02.2]

The old woman walks to the right along the path. The thief runs up beside her, grabs her handbag and yanks it off her arm; she spins half around. He hugs the bag tight against his chest with both arms and sprints away to the right.

[0:02.2–0:04.5]

At 2.2s the operator whip-pans left to @Image1 in side profile, looking right after the thief. He snaps his hands together in front of his chest into a dog-head hand shadow sign. At 3.2s, right after the sign, both dogs spring up and launch to the right down the path, claws scrabbling, stretching into a full gallop.

[0:04.5–0:07]

The operator whips right with the dogs. At 5.0s the black dog leaps and slams both front paws into the thief's back. At that instant the operator crash-zooms in: the thief pitches forward onto the grass, lands on his side and slides to a stop, the bag still clutched in his arms. The white dog plants its front paws on his shoulder and stands over him. He lets go of the bag and raises both hands; the bag rests on the grass beside him.

[0:07–0:10]

At 7.0s the black dog picks the bag up off the grass by its handle. The operator zooms out and pans left with the dog as it trots back with the bag swinging from its mouth to the old woman. She bends and takes the handle with both hands. Hold on them to the end.

LOGIC RULES: Exactly two dogs, one white, one black, and exactly one handbag the whole time. Both dogs are at @Image1's heels from the first frame. The bag is held against the thief's chest during the whole run and the whole fall, it is NEVER thrown and never in the air. The dogs push and pin, they never bite. The thief runs away from @Image1, to the right. Real physics everywhere: every object keeps its exact shape, size and colour from the first frame to the last; objects have real weight and momentum, falling things accelerate down and bounce or roll to a stop; when a hand or body hits something there is visible contact and follow-through; anything handed over actually arrives in the other person's hands and its weight pulls them down; the number of people and objects never changes, nothing appears or disappears.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. Footsteps slapping on pavement, the old woman's short gasp, claws scrabbling then paws thundering on the path, a body thudding into grass, a dog panting. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No one facing the camera, no dog looking at the lens. No flying bag, no floating bag. No shadow creatures, no smoke, no dogs appearing out of thin air. No biting. No third dog. No glow, no flash, no light burst, no sparks, no energy effect, no aura, no smoke puff, no lens flare, no light-up of any kind. Nobody looks into the lens or performs for the camera. No object appearing from nowhere or popping into frame. No object changing shape, melting or turning into a blob. No morphing faces. No duplicated people, no merged limbs, no extra fingers, no extra arms or legs. No blood, no injuries. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

### 03-five

```text
REFERENCES

@Image1 — Exact appearance reference for Nanami from the reference sheet: one real tall serious man about 1.84 m tall, neat swept blond hair, narrow goggle-like glasses, a beige suit, a blue shirt, a leopard-spot patterned tie, a tired professional face. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real man in a costume in the real world with real weight, real light and real shadows. He is 1.84 metres tall.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a coworker sitting at the next desk. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Flat fluorescent office light, slightly washed-out colours, a faint greenish tint, late-afternoon window light at the back. No cinematic grading.

CAMERA: Entirely handheld by one real person. The operator sits at the next desk in an office 3 metres away at chest height, filming @Image1 at his desk with the digital wall clock on the wall above him; a CRT monitor edge in the left foreground for the first seconds. At 2.8s, as the digits change, the operator fires a sudden crash zoom in on the wall clock. At 3.6s a rapid zoom back out to @Image1. At 7.5s a fast whip pan back to the manager. The operator never leaves that spot: every move is an optical zoom, a pan or a whip pan from where they stand. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real early-2000s office in the late afternoon: grey cubicles, beige CRT monitors, one plain rectangular black digital wall clock with large simple red digits, a water cooler, an elevator door at the back.

CHARACTERS: @Image1 sits at his tidy desk. ONE manager, a real heavy-set man in his forties in a short-sleeve white shirt and a striped tie, carrying one tall stack of about twenty thick cardboard folders.

PERFORMANCE: @Image1 is calm, tired and precise, every move efficient. The manager is pushy, then stunned. Real faces, nothing exaggerated. Everyone watches each other, never the camera.

MOOD: Five o'clock.

TIMELINE:

[0:00–0:02.8]

The digital wall clock reads 4:59. The manager walks up and drops the tall stack of folders on @Image1's desk with a heavy thump; the stack wobbles, loose papers riffle. He taps the top folder with one finger.

[0:02.8–0:05]

At 2.8s the digits change from 4:59 to exactly 5:00 and stay on 5:00. The operator crash-zooms in on the digits, focus hunting. At 3.6s a rapid zoom back out: @Image1 is already standing up, chair rolling back behind him. In one smooth move he takes off his glasses, folds them into his breast pocket and pulls his patterned tie loose with one finger.

[0:05–0:07.5]

At 5.0s @Image1 slides both hands under the whole stack, lifts it with real effort and pushes it flat into the manager's arms. The weight drives the manager's arms down and he staggers back one step; two folders slide off the top and slap onto the carpet. @Image1 lifts his jacket off the chair and walks past the operator toward the elevator, out of frame.

[0:07.5–0:10]

At 7.5s the operator whip-pans back to the manager standing alone holding the heavy stack, arms sagging, mouth half open, staring at the elevator. One loose sheet of paper slides off the top and drifts to the floor. Hold on him to the end.

LOGIC RULES: One Nanami, one manager, one stack of folders the same size the whole time. The clock goes only from 4:59 to 5:00 and it shows 5:00 for the rest of the shot. The stack is heavy: it pulls arms down. No weapon. Real physics everywhere: every object keeps its exact shape, size and colour from the first frame to the last; objects have real weight and momentum, falling things accelerate down and bounce or roll to a stop; when a hand or body hits something there is visible contact and follow-through; anything handed over actually arrives in the other person's hands and its weight pulls them down; the number of people and objects never changes, nothing appears or disappears.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. Office hum, keyboards clacking, the folders thumping on the desk, one loud clock click, a chair rolling, folders slapping the carpet, an elevator ding far away. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No weapon, no blade, no fight. No analog clock, no clock hands, no garbled digits, no other time than 4:59 and 5:00. No talking. No glow, no flash, no light burst, no sparks, no energy effect, no aura, no smoke puff, no lens flare, no light-up of any kind. Nobody looks into the lens or performs for the camera. No object appearing from nowhere or popping into frame. No object changing shape, melting or turning into a blob. No morphing faces. No duplicated people, no merged limbs, no extra fingers, no extra arms or legs. No blood, no injuries. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

### 04-vending

```text
REFERENCES

@Image1 — Exact appearance reference for Yuji from the reference sheet: one real fit young man about 1.73 m tall, short pink spiky hair, a friendly face, a dark school uniform with a bright red hood at the collar, white sneakers. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real man in a costume in the real world with real weight, real light and real shadows. He is 1.73 metres tall.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a student leaning on the lockers across the hallway. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Flat fluorescent school-hallway light, slightly washed-out colours, a faint greenish tint, shiny linoleum floor. No cinematic grading.

CAMERA: Entirely handheld by one real person. The operator leans on the lockers across the hallway 4 metres away at chest height, filming diagonally so the machine's side and @Image1 are both in frame. At 1.2s, the instant his fist hits the side of the machine, the operator flinches and fires a sudden crash zoom in on the fist and the dent. At 2.2s a rapid zoom back out to the whole machine. At 5.0s a fast whip pan left to two students standing at the lockers, ending close on them, heads and chests filling the frame. At 7.2s a whip pan back right to @Image1, ending with a quick zoom in on his grinning face and full arms. The operator never leaves that spot: every move is an optical zoom, a pan or a whip pan from where they stand. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real early-2000s school hallway: grey lockers, linoleum floor, one heavy old snack vending machine against the wall with a glass front and a thick smooth side wall of rigid painted steel like a fridge door, rows of metal spirals full of plain single-colour chip bags with no printing. Two students stand at the lockers 3 metres to the left of the machine.

CHARACTERS: @Image1 beside the machine. TWO students: a boy sipping through a straw from a small plain white juice carton with no printing, and a girl hugging exactly ONE thick closed dark-red hardcover book upright against her chest with both arms, the cover facing out; both standing still in side profile, bodies and eyes turned to the right toward the machine.

PERFORMANCE: @Image1 is focused, then happy and completely innocent. The two students are deadpan, then their eyes go wide. Real faces, nothing exaggerated. Everyone watches the machine, never the camera.

MOOD: Black Flash.

TIMELINE:

[0:00–0:01.2]

@Image1 stands at the machine's steel side wall, feet planted wide, right fist already pulled back to his hip, shoulders turning. At 1.2s he drives one straight punch into the steel side wall, hips and shoulder rotating through.

[0:01.2–0:02.2]

His flat closed knuckles land square on the steel and the panel buckles inward into one smooth shallow round dent the size of a dinner plate, like a dent in a car door, the paint cracking in a thin ring around it. His closed fist rests flat at the bottom of the bowl. The operator crash-zooms in on it. The whole heavy machine rocks away and slams back down with weight, the camera jolting.

[0:02.2–0:05]

At 2.2s the operator zooms rapidly back out: he pulls his fist back while behind the glass the snacks tumble off the spirals row after row into the tray, pile up and spill over onto the floor in a big heap around his sneakers. The dent stays.

[0:05–0:07.2]

At 5.0s the operator whip-pans left to the two students, close, in side profile, staring right at the machine. The boy has stopped mid-sip, the straw slips out of his mouth. At 5.9s the girl's arms go slack and her one closed red book slides straight down her front out of the frame and slaps the floor. Neither looks down, neither moves.

[0:07.2–0:10]

At 7.2s the operator whip-pans back right: @Image1 crouches in the heap, scooping big armfuls of snacks against his chest, bags sliding off and falling back. At 8.3s the operator zooms in quickly on his big happy grin over the armful, his eyes on the snacks. Hold on him to the end.

LOGIC RULES: One punch, one machine, one dent that stays exactly where the fist hit. The steel is thick and rigid. The machine stays upright, the glass does not break. The snacks fall with gravity, row by row, never appear from nowhere. The girl has exactly one closed red book, the same from the first frame, and it falls once. The students stay standing where they are, they never walk. Real physics everywhere: every object keeps its exact shape, size and colour from the first frame to the last; objects have real weight and momentum, falling things accelerate down and bounce or roll to a stop; when a hand or body hits something there is visible contact and follow-through; anything handed over actually arrives in the other person's hands and its weight pulls them down; the number of people and objects never changes, nothing appears or disappears.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. A deep metal bang, the machine thudding back down, dozens of snacks clattering and crinkling, one heavy book slapping the linoleum. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No crumpled foil, no thin sheet metal, no cloth-like folds, no fingers pinching or gripping the metal. No open book, no phone, no white object in the girl's hands, no stack of books. No brand names or lettering on packaging. No students walking toward the camera. No black lightning, no red sparks, no electric arc, no cartoon effect lines. No broken glass. No machine falling over. No glow, no flash, no light burst, no sparks, no energy effect, no aura, no smoke puff, no lens flare, no light-up of any kind. Nobody looks into the lens or performs for the camera. No object appearing from nowhere or popping into frame. No object changing shape, melting or turning into a blob. No morphing faces. No duplicated people, no merged limbs, no extra fingers, no extra arms or legs. No blood, no injuries. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

## Character sheet prompts

### gojo

```text
Photorealistic character reference photo of a real person in a real, movie-quality costume and wig that match the character in the reference images exactly. Two views side by side on a plain light grey studio background: full body front view and full body side view. Real skin, real fabric, real hair, natural soft light, no anime look, no text, no blood. A tall slim young man about 1.90 m tall, spiky white hair, a black blindfold over his eyes, a relaxed cocky smile, the exact high-collared dark navy school uniform from the images.
```

### megumi

```text
Photorealistic character reference photo of a real person in a real, movie-quality costume and wig that match the character in the reference images exactly. Two views side by side on a plain light grey studio background: full body front view and full body side view. Real skin, real fabric, real hair, natural soft light, no anime look, no text, no blood. A slim young man about 1.75 m tall, spiky black hair, calm dark-blue eyes, a serious quiet face, the exact dark high-collared school uniform from the images.
```

### nanami

```text
Photorealistic character reference photo of a real person in a real, movie-quality costume and wig that match the character in the reference images exactly. Two views side by side on a plain light grey studio background: full body front view and full body side view. Real skin, real fabric, real hair, natural soft light, no anime look, no text, no blood. A tall serious man about 1.84 m tall in his late twenties, neat swept blond hair, narrow-frame goggle-like glasses, a beige suit, a blue shirt and a leopard-spot patterned tie, a tired professional expression.
```

### yuji

```text
Photorealistic character reference photo of a real person in a real, movie-quality costume and wig that match the character in the reference images exactly. Two views side by side on a plain light grey studio background: full body front view and full body side view. Real skin, real fabric, real hair, natural soft light, no anime look, no text, no blood. A fit young man about 1.73 m tall, short pink spiky hair with a dark undercut, a friendly face, a dark high-collared school uniform with a red hood showing at the collar, white sneakers.
```

---

Fan-made. Jujutsu Kaisen is by Gege Akutami / Shueisha / MAPPA. Not affiliated.
