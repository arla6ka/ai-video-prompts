# 017 · Resident Evil IRL

Resident Evil monsters doing errands: Lady Dimitrescu dunks without jumping, Mr. X walks through a runaway shopping cart, a zombie first in line on Black Friday gets spun round by the crowd, the Merchant opens his coat at a garage sale and a grandmother opens hers. Four 10-second takes, filmed like early-2000s camcorder home video.

## How it was made

1. **Character sheets.** `Nano Banana Pro` (`gemini-3-pro-image-preview`) turns official stills of each character (not in this repo) into a photoreal front and side view of a real person in a movie-quality costume, on grey, 16:9. The sheet prompts are below. In the scenes the sheet is `@Image1`, and a second one is `@Image2` when two characters share a shot.
2. **Video.** Give the sheet to `MAGI-2` reference-to-video on fal (`sand-ai/magi-2/reference-to-video`) with the scene prompt. 10 s, 4:3, 30 FPS. One generation per gag.
3. **Edit.** 13 cuts from 4 takes, about 26 seconds. Each take is jump-cut into two or three pieces, and every zoom and whip pan comes from the generation itself. The song runs from the first frame and plays once. Song: Eurythmics, "Sweet Dreams (Are Made of This)".

| Shot | Gag | Characters | Video model | Prompt |
|-|-|-|-|-|
| 1 | Dimitrescu dunks | Lady Dimitrescu | MAGI-2 | [scenes/01-dunk.txt](scenes/01-dunk.txt) |
| 2 | Mr. X and the shopping cart | Mr. X | MAGI-2 | [scenes/02-cart.txt](scenes/02-cart.txt) |
| 3 | First in line on Black Friday | Zombie | MAGI-2 | [scenes/03-black-friday.txt](scenes/03-black-friday.txt) |
| 4 | What are you selling | Merchant | MAGI-2 | [scenes/04-garage-sale.txt](scenes/04-garage-sale.txt) |

Tips that made the difference:
- One take per gag. Write the camera moves into the prompt on a cue (the camera makes an abrupt crash zoom onto the ball at 0:02, then zooms back out). The model does the zoom itself, so the edit never fakes one.
- In the edit, jump-cut each take into two or three pieces: setup, the hit, the reaction. That gives 10 to 13 cuts from four generations without adding angles.
- Give every character a real height and say what the people around them do. A bystander who keeps walking or a manager left holding a jacket is the punchline.
- Put the one physical rule of the gag in a LOGIC RULES line (only one crumb on the floor, the ball never touches him). It stops the model from adding props or repeating the gag.

## Scene prompts

### 01-dunk

```text
REFERENCES

@Image1 — Exact appearance reference for Lady Dimitrescu from the reference sheet: one real extremely tall elegant woman about 2.20 m tall, pale skin, dark wavy hair, red lipstick, a cool amused smile, a long white dress with a black belt, a pearl necklace, long black gloves, a huge wide-brimmed white hat. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real woman in a costume in the real world with real weight, real light and real shadows. She is 2.20 metres tall, far taller than every person around her, with very long arms. She always moves slowly and elegantly.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a friend filming the pickup game from the sideline. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Flat fluorescent light or grey daylight, slightly washed-out colours, a faint greenish tint under fluorescent tubes. No cinematic grading.

CAMERA: Entirely handheld by one real person. The operator stands on the sideline of the court 5 metres from the hoop at chest height and never leaves that spot; nothing blocks the view. Every zoom is a real optical zoom from the operator's fixed spot, not a camera physically moving closer: the background stays compressed and the operator never walks. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real public outdoor basketball court in a city park on a grey afternoon: cracked green asphalt with white lines, ONE hoop with a metal backboard and an orange rim with a white nylon net, chain-link fence, trees and parked cars behind.

CHARACTERS: Exactly four real teenage boys of about 16 in t-shirts and shorts stand around the hoop on the left. @Image1 is already striding in from the right, close to the hoop, at the very first frame.

PERFORMANCE: The boys are sweaty and competitive, then stunned. @Image1 is calm, elegant, amused, and looks only at the ball and the hoop. No exaggerated faces.

MOOD: Height wins.

TIMELINE:

[0:00–0:03]

Handheld wide. A boy in a red t-shirt fumbles a pass and the ball bounces away to @Image1. At 0.8s she scoops it up in one long gloved hand without breaking stride, her fingers wrapped around it. In the same continuous movement she takes one long step to the hoop, sweeps her arm up above the rim and at 2.2s, flat-footed, slams the ball straight down INTO the open top of the orange ring. The ball is inside the ring, then inside the white net, stretching it, then drops out of the bottom of the net.

[0:03–0:05]

EXACTLY on the slam the operator does a sudden, aggressive crash zoom in on the rim and her glove, the frame shaking: the orange ball fills the white net and bursts out of the bottom of it, the rim rattles and the net whips up. She lifts her glove straight up and away from the rim. The camera tilts up past the shaking rim to her amused face under the wide hat brim.

[0:05–0:07]

The operator whip pans left with motion blur to the boys in a medium shot: heads tilted far back, staring up at her; the boy in red slowly lowers his arms, one boy takes a step back.

[0:07–0:10]

The operator rapidly zooms back out to the full court: @Image1 walks away from the hoop to the right along the baseline, dusting her gloves together, her dress swinging with each step, the boys turning their heads to follow her. The ball is already rolling slowly along the ground and comes to a stop.

LOGIC RULES: One woman, four boys, one ball, one hoop. The ball goes through the hoop only once, from her hand, from above: first inside the ring, then inside the net, then out below. Her hand and arm stay ABOVE the ring the whole time; her arm is never inside or behind the net. It is a solid orange basketball, the same size all the time; it falls fast with real gravity, and in the last shot it only rolls on the ground. Her feet never leave the ground. The hoop never breaks. She and the boys keep moving naturally; nobody freezes like a statue. PHYSICS: every touch is real contact, hands and objects visibly touch and press before anything moves. Every object has real weight and momentum: things that fall accelerate, hit the ground, bounce once and settle; nothing floats, hovers or slides by itself. Every object stays the same size, shape and count from first frame to last and never pops in, disappears or melts. Each person is one body with two arms and two legs; nobody merges with another person or an object, and nobody is duplicated.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. Sneakers squeaking, the slap of the ball into her glove, a loud rim clang, the rim rattling, the net snapping, the ball bouncing away, distant traffic. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: The ball never falls in front of or beside the rim. No arm through the net. Nobody shoots at the hoop except her. No ball hovering or hanging in mid-air. No pause before the dunk. No jumping. No flying. No talking. No glow, no glowing eyes, no flash, no light burst, no lens flare, no energy, no sparks, no visual effects of any kind. Nobody looks at, poses for or performs for the lens. No object appearing out of nowhere or vanishing. No floating objects. No morphing. No extra limbs, no extra fingers, no merged limbs. No duplicate people. No blood, no gore, no injuries. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

### 02-cart

```text
REFERENCES

@Image1 — Exact appearance reference for Mr. X from the reference sheet: one real huge bald man about 2.20 m tall and very broad, pale grey skin, a blank stern face, a long dark green-grey leather trench coat with a shoulder cape and a belt, black leather gloves, black buckled boots, a dark grey fedora hat. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real man in a costume in the real world with real weight, real light and real shadows. He is 2.20 metres tall, a full head and shoulders taller than everyone around him, and very heavy. He always moves at the same slow heavy pace and never shows emotion.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a shopper standing by the bread shelf across from the dairy coolers. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Flat fluorescent light or grey daylight, slightly washed-out colours, a faint greenish tint under fluorescent tubes. No cinematic grading.

CAMERA: Entirely handheld by one real person. The operator stands 4 metres away at chest height, filming the cart and the man side-on in profile, and never leaves that spot. Every zoom is a real optical zoom from the operator's fixed spot, not a camera physically moving closer: the background stays compressed and the operator never walks. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real early-2000s American supermarket on a weekday: the wide back aisle in front of a long wall of dairy coolers, white tiled floor, bright fluorescent tubes.

CHARACTERS: Everything happens left to right. LEFT: ONE teenage boy of about 16, a real person in a red hoodie and jeans, rides a full metal shopping cart toward the right, both feet on its back rail, already rolling at full speed at the very first frame. RIGHT: @Image1 is already in the cart's path at the very first frame, facing left toward the cart. The order on screen is always: the boy, then the cart, then @Image1; none of them hides another.

PERFORMANCE: @Image1 is completely calm and blank, looking down at the cart. The boy is having fun, then frozen. No exaggerated faces. Nobody ever looks toward the operator.

MOOD: The unstoppable man.

TIMELINE:

[0:00–0:02]

Handheld side view, the camera panning fast to keep up. The boy on the cart speeds in from the left at sprinting speed, wheels rattling hard, hair and hoodie blown back. @Image1 takes one heavy step and plants himself in the cart's path.

[0:02–0:04]

At 1.8s the front of the cart smashes head-on into @Image1's shins at full speed with a violent metal crash. The cart stops dead in an instant, its back wheels kick up high off the floor and slam down, the boy is thrown forward over the handle, and four oranges fly out over the front and scatter across the tiles. @Image1's feet do not move. In the SAME instant as the crash the jolt throws the fedora clean off his head: it tumbles down through the air in front of his coat and lands on the tiles by his boots in half a second, leaving his bald head bare. EXACTLY on the crash the operator does a sudden, aggressive crash zoom in to @Image1 from the knees up and the front of the cart, the whole frame shaking.

[0:04–0:06]

The camera, still zoomed in, jerks down to the fedora lying on the tiles beside his black boots. His gloved hand comes straight down into the frame and grips the brim.

[0:06–0:10]

The camera tilts up with the hat in his hand as he straightens, to a medium shot of him from the waist up: he sets the fedora back on his bald head with one hand, tugs the brim down once and lowers his arm, blank-faced, looking down at the boy. At 8.0s the operator rapidly zooms back out to the side view of both: @Image1 stands still in front of the stopped cart while the boy steps off and backs away to the left, quicker and quicker. The camera holds, breathing sway only.

LOGIC RULES: One Mr. X, one boy, one cart, one fedora, four oranges. The front of the cart touches Mr. X's shins at the crash. Mr. X is far heavier than the cart: the cart stops, he does not. The hat leaves his head completely in the moment of the crash, never slides over his face, never sticks to him, falls only once, fast, like a real felt hat, and comes up only in his hand. PHYSICS: every touch is real contact, hands and objects visibly touch and press before anything moves. Every object has real weight and momentum: things that fall accelerate, hit the ground, bounce once and settle; nothing floats, hovers or slides by itself. Every object stays the same size, shape and count from first frame to last and never pops in, disappears or melts. Each person is one body with two arms and two legs; nobody merges with another person or an object, and nobody is duplicated.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. Fast rattling cart wheels, a violent metal crash, the boy's grunt, oranges thudding and rolling, the soft pat of the hat, leather creaking, fridge hum. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No slow cart. No fighting. No talking. Mr. X never stumbles or steps back. No cart passing through him or past his side. No hat covering his face, rising upward or hanging in mid-air. No glow, no glowing eyes, no flash, no light burst, no lens flare, no energy, no sparks, no visual effects of any kind. Nobody looks at, poses for or performs for the lens. No object appearing out of nowhere or vanishing. No floating objects. No morphing. No extra limbs, no extra fingers, no merged limbs. No duplicate people. No blood, no gore, no injuries. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

### 03-black-friday

```text
REFERENCES

@Image1 — Exact appearance reference for the zombie from the reference sheet: one real actor in clean zombie makeup, about 1.75 m tall, pale grey-blue skin, milky tired eyes, messy hair, a torn dirty white shirt and grey trousers, slumped shoulders. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real man in makeup in the real world with real weight, real light and real shadows. He is 1.75 metres tall and moves slowly and stiffly. No blood and no wounds, ever.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a store employee standing inside near the entrance. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Flat fluorescent light or grey daylight, slightly washed-out colours, a faint greenish tint under fluorescent tubes. No cinematic grading.

CAMERA: Entirely handheld by one real person. The operator stands inside the store 3 metres from the glass sliding doors at chest height, slightly to the left of the doorway, and never leaves that spot. Every zoom is a real optical zoom from the operator's fixed spot, not a camera physically moving closer: the background stays compressed and the operator never walks. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real early-2000s big-box electronics store on Black Friday at dawn: glass sliding entrance doors, a red sale banner above them, a waist-high pallet of boxed televisions on the floor inside, immediately to the RIGHT of the doors, bright fluorescent light inside, grey dawn and a parking lot outside. Each TV box is plain cardboard with a large printed picture of a flat television on its side and no words.

CHARACTERS: @Image1 stands at the very front of the line outside, both grey hands pressed flat on the glass, his tired face tipped down and to the side. Behind him a crowd of exactly eight real shoppers in winter jackets of different colours, every one of them staring sideways at the TV pallet on the right.

PERFORMANCE: @Image1 is slow, tired and lost; his eyes are always on the floor, on his own hands or on the shoppers passing beside him. The shoppers are frantic and greedy and see only the TV boxes. Nobody reacts to him being a zombie. Nobody ever looks toward the operator. No exaggerated faces.

MOOD: Who's the real zombie.

TIMELINE:

[0:00–0:02]

Handheld medium shot of @Image1 pressed against the glass, the impatient crowd shoving behind him. The doors slide open and his hands slip off the glass.

[0:02–0:05]

At 1.8s the shoppers burst through. A big bald man in an orange jacket rams his shoulder into @Image1's shoulder, and @Image1 is spun all the way round on the spot, arms swinging loose, and staggers. EXACTLY on that shoulder hit the operator does a sudden, aggressive crash zoom in on @Image1, the frame shaking. The shoppers stream past both sides of him and out of frame, knocking him left and right; he sways, his head turning slowly after them.

[0:05–0:07]

The operator whip pans right with motion blur to the pallet beside the doors: the big man in the orange jacket and a woman in a pink jacket both grip the same TV box and yank it hard back and forth, the box jerking a full arm's length each way, both leaning back with their whole weight.

[0:07–0:10]

The operator whip pans left again, back to the doorway, the same medium framing as the opening: @Image1 stands just inside the open doors, from the knees up, filling the frame, looking down at his own empty grey hands. At 8.0s one last shopper, a woman in a yellow jacket, runs in from behind and bumps hard past his shoulder; he is turned a half-turn by the bump and, with his head hanging, slowly shuffles off after her to the right, toward the pallet. The camera follows him a little, handheld.

LOGIC RULES: One zombie, nine shoppers in total, two glass doors. Shoppers run around him; nobody passes through him. Each shoulder hit is real contact that turns his body. The TV box moves only while hands grip it. The doors slide on their track and stay intact. PHYSICS: every touch is real contact, hands and objects visibly touch and press before anything moves. Every object has real weight and momentum: things that fall accelerate, hit the ground, bounce once and settle; nothing floats, hovers or slides by itself. Every object stays the same size, shape and count from first frame to last and never pops in, disappears or melts. Each person is one body with two arms and two legs; nobody merges with another person or an object, and nobody is duplicated.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. Doors sliding, a stampede of sneakers and boots, jackets rustling, panting, a heavy shoulder thud, cardboard scraping, a soft slow groan, store beeps. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No eye contact with the operator from anyone. No biting. No horror. No talking. No punching. No dark frame, nobody blocking the lens. No glow, no glowing eyes, no flash, no light burst, no lens flare, no energy, no sparks, no visual effects of any kind. Nobody looks at, poses for or performs for the lens. No object appearing out of nowhere or vanishing. No floating objects. No morphing. No extra limbs, no extra fingers, no merged limbs. No duplicate people. No blood, no gore, no injuries. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

### 04-garage-sale

```text
REFERENCES

@Image1 — Exact appearance reference for the Merchant from the reference sheet: one real hunched trader about 1.75 m tall, face hidden under a purple bandana and a dark hood with only two small eyes visible in the shadow, a long dark trench coat whose inside lining holds rows of rifles and pistols strapped in place, a big canvas rucksack on his back. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real man in a costume in the real world with real weight, real light and real shadows. He is 1.75 metres tall. His face always stays hidden in shadow under the hood.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a customer standing in front of the sale table. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Flat fluorescent light or grey daylight, slightly washed-out colours, a faint greenish tint under fluorescent tubes. No cinematic grading.

CAMERA: Entirely handheld by one real person. The operator stands on the driveway on the customer side of a long folding table, 3 metres away at chest height, and never leaves that spot; the edge of a table lamp stays in the left foreground for the first seconds. Every zoom is a real optical zoom from the operator's fixed spot, not a camera physically moving closer: the background stays compressed and the operator never walks. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real suburban garage sale on a grey Saturday morning: an open garage behind, one long folding table with old lamps, vinyl records, kitchenware and a box of VHS tapes, hand-written price stickers.

CHARACTERS: Two rival sellers stand next to each other BEHIND the long table, 1.5 metres apart, the fronts of their bodies toward the operator, heads turned to each other. LEFT: @Image1 in his dark trench coat, closed. RIGHT: ONE grandmother of about 75, a real person with white curly hair, in a long grey knitted cardigan, closed.

PERFORMANCE: @Image1 is a confident pro trader, then outclassed. The grandmother is calm, unimpressed and sharp. They look only at each other. No exaggerated faces.

MOOD: What are YOU selling.

TIMELINE:

[0:00–0:03]

Handheld view of both. On the left @Image1 grips both lapels of his heavy coat and pulls them open, showing off the rows of rifles and pistols strapped in the lining; they rattle and settle. He turns his hood to the grandmother, proud. She watches him flatly, hands on the closed edges of her cardigan.

[0:03–0:06]

At 3.0s the grandmother, on the right, yanks both front edges of HER OWN grey cardigan wide open with both hands. The inside of her cardigan, left and right of her flowered blouse, is lined with rows of small jam jars in elastic loops and colourful crocheted potholders, which swing and clink and settle. EXACTLY as her cardigan opens the operator does a sudden, aggressive crash zoom in on her open cardigan and her flat, proud face, the frame shaking and the focus hunting for a moment.

[0:06–0:08]

The operator whip pans left with motion blur to @Image1 in a medium shot: he leans over toward her, stares at the jars, then looks down at his own guns.

[0:08–0:10]

The operator rapidly zooms back out to both. @Image1 slowly closes his coat and bows his hood to her. She holds her cardigan open and raises her chin. The camera holds, breathing sway only.

LOGIC RULES: One merchant on the left, one grandmother on the right. Guns are ONLY in his coat. Jam jars and potholders are ONLY in her cardigan, and they are already there when it opens. His coat never contains jars or knitted items. Nobody lifts, holds or points a gun. Each garment opens only because hands pull it, and hangs by gravity like real fabric. PHYSICS: every touch is real contact, hands and objects visibly touch and press before anything moves. Every object has real weight and momentum: things that fall accelerate, hit the ground, bounce once and settle; nothing floats, hovers or slides by itself. Every object stays the same size, shape and count from first frame to last and never pops in, disappears or melts. Each person is one body with two arms and two legs; nobody merges with another person or an object, and nobody is duplicated.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. Coat fabric rustling, metal clinking softly in straps, knitted fabric rustle, glass jars clinking, birds, a car passing. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No shooting. No gun in anyone's hand. No talking. No jars or knitting in his coat. No coat standing out stiffly like panels. No glow, no glowing eyes, no flash, no light burst, no lens flare, no energy, no sparks, no visual effects of any kind. Nobody looks at, poses for or performs for the lens. No object appearing out of nowhere or vanishing. No floating objects. No morphing. No extra limbs, no extra fingers, no merged limbs. No duplicate people. No blood, no gore, no injuries. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

## Character sheet prompts

### dimitrescu

```text
Photorealistic character reference photo of a real person in a real, movie-quality costume that matches the character in the reference images exactly. Two views side by side on a plain light grey studio background: full body front view and full body side view. Real skin, real fabric, natural soft light, no video-game render look, no text, no blood. An extremely tall elegant woman about 2.10 m tall in heels, pale skin, dark wavy shoulder-length hair, red lipstick, a cool amused smile, a long flowing white dress with a black belt, a pearl necklace, long black gloves, and a huge wide-brimmed white sun hat.
```

### mrx

```text
Photorealistic character reference photo of a real person in a real, movie-quality costume that matches the character in the reference images exactly. Two views side by side on a plain light grey studio background: full body front view and full body side view. Real skin, real fabric, natural soft light, no video-game render look, no text, no blood. A huge bald man about 2.20 m tall and very broad, pale grey skin, a stern blank expression, a long dark-green-grey trench coat buttoned to the neck, black leather gloves, black boots, a dark grey fedora hat.
```

### zombie

```text
Photorealistic character reference photo of a real person in a real, movie-quality costume that matches the character in the reference images exactly. Two views side by side on a plain light grey studio background: full body front view and full body side view. Real skin, real fabric, natural soft light, no video-game render look, no text, no blood. A classic movie zombie played by a real actor in clean professional makeup, no blood and no wounds: a middle-aged man about 1.75 m tall, pale grey-blue skin, tired milky eyes, messy hair, a torn dirty white shirt and grey trousers, slumped shoulders, arms hanging.
```

### merchant

```text
Photorealistic character reference photo of a real person in a real, movie-quality costume that matches the character in the reference images exactly. Two views side by side on a plain light grey studio background: full body front view and full body side view. Real skin, real fabric, natural soft light, no video-game render look, no text, no blood. A hunched mysterious trader about 1.75 m tall, face hidden under a purple bandana and a dark hood with only glowing eyes in the shadow, a long dark trench coat whose inside lining holds rows of real rifles and pistols, a big rucksack on his back.
```

---

Fan-made. Resident Evil is a trademark of Capcom. Not affiliated.
