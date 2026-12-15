# 018 · Grinch IRL

The Grinch as a real man in a fur suit on Christmas Eve: he drops down a chimney in a Santa outfit, rips the lights off a house, rides a shopping cart down a car park, and slips on an icy porch while holding a pie up out of harm's way. Four 10-second takes, filmed like early-2000s camcorder home video.

## How it was made

1. **Character sheets.** `Nano Banana Pro` (`gemini-3-pro-image-preview`) turns official stills of each character (not in this repo) into a photoreal front and side view of a real person in a movie-quality costume, on grey, 16:9. The sheet prompts are below. In the scenes the sheet is `@Image1`, and a second one is `@Image2` when two characters share a shot.
2. **Video.** Give the sheet to `MAGI-2` reference-to-video on fal (`sand-ai/magi-2/reference-to-video`) with the scene prompt. 10 s, 4:3, 30 FPS. One generation per gag.
3. **Edit.** 10 cuts from 4 takes, about 19 seconds. Each take is jump-cut into two or three pieces, and every zoom and whip pan comes from the generation itself. The song runs from the first frame and plays once. Song: "You're a Mean One, Mr. Grinch".

| Shot | Gag | Characters | Video model | Prompt |
|-|-|-|-|-|
| 1 | Down the chimney | Grinch in Santa outfit, Max | MAGI-2 | [scenes/01-chimney.txt](scenes/01-chimney.txt) |
| 2 | The house lights | Grinch | MAGI-2 | [scenes/02-lights.txt](scenes/02-lights.txt) |
| 3 | The shopping-cart sleigh | Grinch, Max | MAGI-2 | [scenes/03-cart.txt](scenes/03-cart.txt) |
| 4 | The icy porch | Grinch | MAGI-2 | [scenes/04-pie.txt](scenes/04-pie.txt) |

Tips that made the difference:
- One take per gag. Write the camera moves into the prompt on a cue (the camera makes an abrupt crash zoom onto the ball at 0:02, then zooms back out). The model does the zoom itself, so the edit never fakes one.
- In the edit, jump-cut each take into two or three pieces: setup, the hit, the reaction. That gives 10 to 13 cuts from four generations without adding angles.
- Give every character a real height and say what the people around them do. A bystander who keeps walking or a manager left holding a jacket is the punchline.
- Put the one physical rule of the gag in a LOGIC RULES line (only one crumb on the floor, the ball never touches him). It stops the model from adding props or repeating the gag.

## Scene prompts

### 01-chimney

```text
REFERENCES

@Image1 — Exact appearance reference for the Grinch in his homemade Santa disguise from the reference sheet: one real adult performer about 1.80 m tall in the same lime-green fur creature costume with the sly closed-mouth smile, a red velvet Santa hat, a fluffy white fake beard below his green chin, a red Santa coat with white fur trim and a black belt, green furry legs and black boots. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real performer in a costume in the real world with real weight, real light and real shadows. He is 1.80 metres tall. He keeps his mouth closed the whole time.
@Image2 — Exact appearance reference for Max from the reference sheet: one real small scruffy reddish-brown mixed-breed dog the size of a beagle, long floppy ears, a messy tuft of fur on top of his head, a red studded collar. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image2. Do not redesign or beautify the character. It is a physically real dog in the real world with real weight, real light and real shadows. He is a real dog about 40 cm tall at the shoulder.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by the mom sitting in the armchair across the living room. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Natural light only: blue winter dusk with warm Christmas bulbs, or warm tungsten indoor lamps, or flat grey winter daylight. Slightly washed-out colours, the lime-green fur is the most saturated thing in frame. No cinematic grading.

CAMERA: Entirely handheld by one real person. The operator is the mom, sitting in an armchair across the living room 4 metres from the fireplace at seated chest height; the fabric armrest of her chair stays in the bottom-left foreground. She starts on a wide view with the fireplace on the left and the couch on the right. At 2.3s, the moment the boots hit the ash, she makes a sudden aggressive crash zoom into the firebox. At 6.0s she zooms back out fast and whip-pans right to the couch, then at 7.8s whip-pans back to the fireplace. Every zoom is a real optical zoom of the handheld camcorder from the operator's fixed spot, never the camera physically flying toward the subject: the background stays compressed and parallel, with a brief focus hunt after each zoom lands. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real cosy American living room at night on Christmas Eve: a brick fireplace with NO fire, only cold grey ash in the firebox, stockings on the mantel, a decorated tree with lights, a beige couch, a coffee table with a plate of cookies and a glass of milk, warm lamp light.

CHARACTERS: ONE dad, a real man in his forties in flannel pajamas, sits on the couch holding a white mug. @Image1 comes down the chimney with ONE big red sack. @Image2 follows him down.

PERFORMANCE: The dad is completely deadpan and never gets up. @Image1 is careful, then caught, then sly. Nobody looks at the lens. No exaggerated faces, no open mouths.

MOOD: He came down the chimney.

TIMELINE:

[0:00–0:02.3]

Wide and quiet. The dad sips from his mug. A thin trickle of black soot rattles down into the cold firebox, a second trickle, the stockings sway slightly.

[0:02.3–0:06]

At 2.3s two black boots drop down the flue and slam into the ash, the knees bending deep to take the weight. At that exact moment the camera crash-zooms into the firebox. A grey cloud of ash bursts out from under the boots, grows over a second and rolls across the hearth. @Image1 crouches out of the firebox bent double, the red sack scraping out behind him over the bricks, stands up to his full height and slaps soot off his red coat.

[0:06–0:07.8]

At 6.0s @Image1 freezes mid-step with the sack over his shoulder. The camera zooms out fast and whip-pans right to the couch: the dad sits still with the mug at his chin, stares toward the fireplace, and takes one slow sip.

[0:07.8–0:10]

At 7.8s the camera whip-pans back to the fireplace and settles on a medium-wide hold: @Image1 stands frozen by the hearth with the sack, ash still settling around his boots, and @Image2 drops down into the ash behind him with a small soft puff, lands on his four paws, shakes the soot out of his fur and sits beside the boots.

LOGIC RULES: One performer, one red sack, one dog, one dad, one mug. The fireplace never has flames. The ash cloud starts at the boots, grows, and settles over the following seconds. @Image2 lands on his paws unhurt. The dad stays seated the whole time. Hands and objects make real contact: fingers visibly close around what they hold, nothing hovers. Every object has real weight and momentum; falls follow through and land, and things that land bounce once and settle. Dust, ash, slush and snow puffs grow from the point of contact over about a second and settle, never pop in. Object counts and sizes stay the same from the first frame to the last. Nothing appears or vanishes.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. Soot rattling down the flue, a heavy thump of boots in ash, a soft whoosh of ash, the sack scraping the bricks, the dog's collar jingling, a slurp from the mug, a clock ticking, the tree lights buzzing softly. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No fire, no flames, no embers, no smoke from a fire. No injuries. No talking. No glow, no flash, no light burst, no energy effect, no sparkles, no lens flare bloom, no light-up of any kind. No character looking at or performing for the lens. No hand hovering above an object without touching it. No object appearing in a hand from nowhere. No morphing, no prop changing shape. No extra limbs, no extra fingers, no merged bodies, no duplicate people, no second Grinch. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

### 02-lights

```text
REFERENCES

@Image1 — Exact appearance reference for the Grinch from the reference sheet: one real adult performer about 1.80 m tall, thin with long arms and long fingers, in a movie-quality full-body lime-green shaggy fur creature costume, the exact sly green face with heavy brows and a closed-mouth smile, a long curly tuft on top, a red-and-white diagonally striped necktie knotted at the collar, black boots. He is NOT carrying the candy cane from the sheet. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real performer in a costume in the real world with real weight, real light and real shadows. He is 1.80 metres tall, taller than an average adult. He keeps his mouth closed the whole time.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a neighbour standing on the sidewalk across the street. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Natural light only: blue winter dusk with warm Christmas bulbs, or warm tungsten indoor lamps, or flat grey winter daylight. Slightly washed-out colours, the lime-green fur is the most saturated thing in frame. No cinematic grading.

CAMERA: Entirely handheld by one real person. The operator is a neighbour standing on the sidewalk across the street, about 15 metres from the house, at chest height; the snowy roof of a parked car stays in the bottom foreground. She starts on a wide shot of the whole front of the house. At 2.5s, the moment the first clip snaps, she crash-zooms onto the gutter and follows the rip along the roofline to the ladder. At 4.5s she zooms out fast to the wide shot and pans left after @Image1. At 7.5s she whip-pans back to the ladder, zoomed in to a medium shot of the neighbour, and holds. Every zoom is a real optical zoom of the handheld camcorder from the operator's fixed spot, never the camera physically flying toward the subject: the background stays compressed and parallel, with a brief focus hunt after each zoom lands. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real suburban American two-storey house at blue dusk in December: white siding, a dark shingle roof with a straight white gutter along the front, light snow on the lawn and roof, a driveway, a bare maple, neighbours' houses with Christmas lights along the street.

CHARACTERS: ONE string of large old-fashioned multicoloured C9 Christmas bulbs runs along the whole front gutter, held by small white plastic clips, lit. ONE neighbour, a real cheerful heavy man in his fifties in a red puffy jacket, a knitted hat and work gloves, stands on an aluminium extension ladder leaned against the right end of the gutter. @Image1 stands on the front lawn below the left end of the gutter, holding the plain bare dark-green lead cable of the string, 3 metres of cable with NO bulbs on it, which hangs down from the first bulb on the gutter to his hands. There are never any bulbs in his hands or against his body, so his fur is lit only by the dim blue dusk.

PERFORMANCE: @Image1 is focused and sly. The neighbour is cheerful, then completely still and deadpan. Nobody looks at the lens. No exaggerated faces, no open mouths.

MOOD: He takes the lights, all of them.

TIMELINE:

[0:00–0:02.5]

Wide on the house. The whole roofline glows with the bulbs. On the ladder at the right end, the neighbour clips the last bulb onto the gutter and pats it. @Image1 stands on the lawn below the left end, wraps the bare lead cable twice around his fist and grips it with both hands.

[0:02.5–0:04.5]

At 2.5s @Image1 leans his whole weight back and runs backwards across the lawn toward the street, the string snapping taut as a cable. At that exact moment the camera crash-zooms onto the gutter: the bulbs tear out of their clips one after another from left to right in a fast zipper, each white clip jerking and swinging empty, small puffs of snow knocked off the gutter. The zoom follows the rip to the ladder: at 4.0s the last section is yanked out of the neighbour's gloved hands and slides away.

[0:04.5–0:07.5]

At 4.5s the camera zooms out fast to the wide shot and pans left: @Image1 stumbles to a stop at the curb as the string goes slack, the whole lit string lying across the snowy lawn behind him. He slings the bare lead cable over his shoulder, turns his back and runs away down the sidewalk to the left, leaning into the weight, and the whole lit string slides off the lawn after him like a long tail, every bulb still lit, until the last bulb leaves the lawn.

[0:07.5–0:10]

At 7.5s the camera whip-pans back to the house, stays zoomed in and holds on the ladder in a medium shot from the knees up, the lawn out of frame: the neighbour still has both gloved hands raised to an empty gutter lined with empty white clips. He slowly lowers his hands to the ladder rails and stays there.

LOGIC RULES: One house, one gutter, one string of bulbs, one neighbour on one ladder. The bulbs stay attached to the string and stay the same lit bulbs; only the clips release, pulled by the visibly taut cord. The rip travels in one direction, left to right. The string is always one continuous cable from the gutter to @Image1's hands. The neighbour never falls off the ladder. Hands and objects make real contact: fingers visibly close around what they hold, nothing hovers. Every object has real weight and momentum; falls follow through and land, and things that land bounce once and settle. Dust, ash, slush and snow puffs grow from the point of contact over about a second and settle, never pop in. Object counts and sizes stay the same from the first frame to the last. Nothing appears or vanishes.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. Plastic clips snapping in a fast rattling run, the light string whipping and slapping the snow, boots crunching on frozen grass, the aluminium ladder creaking, a distant dog barking. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No bulbs exploding, no sparks, no fire. No ladder falling. No glowing bundle of bulbs in his hands, no bright light on his chest, no unlit string. No bulbs fading, dissolving or disappearing. No talking. No glow, no flash, no light burst, no energy effect, no sparkles, no lens flare bloom, no light-up of any kind. No character looking at or performing for the lens. No hand hovering above an object without touching it. No object appearing in a hand from nowhere. No morphing, no prop changing shape. No extra limbs, no extra fingers, no merged bodies, no duplicate people, no second Grinch. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

### 03-cart

```text
REFERENCES

@Image1 — Exact appearance reference for the Grinch from the reference sheet: one real adult performer about 1.80 m tall, thin with long arms and long fingers, in a movie-quality full-body lime-green shaggy fur creature costume, the exact sly green face with heavy brows and a closed-mouth smile, a long curly tuft on top, a red-and-white diagonally striped necktie knotted at the collar, black boots. He is NOT carrying the candy cane from the sheet. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real performer in a costume in the real world with real weight, real light and real shadows. He is 1.80 metres tall, taller than an average adult. He keeps his mouth closed the whole time.
@Image2 — Exact appearance reference for Max from the reference sheet: one real small scruffy reddish-brown mixed-breed dog the size of a beagle, long floppy ears, a messy tuft of fur on top of his head, a red studded collar. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image2. Do not redesign or beautify the character. It is a physically real dog in the real world with real weight, real light and real shadows. He is a real dog about 40 cm tall at the shoulder.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a shopper standing by the store's exit doors. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Natural light only: blue winter dusk with warm Christmas bulbs, or warm tungsten indoor lamps, or flat grey winter daylight. Slightly washed-out colours, the lime-green fur is the most saturated thing in frame. No cinematic grading.

CAMERA: Entirely handheld by one real person. The operator is a shopper standing just outside the warehouse store's exit doors at chest height, looking down the sloping parking lot; the edge of a steel cart corral stays in the right foreground. She starts wide. At 5.0s, the moment the snowman box slips off, she crash-zooms onto the box. At 6.5s she zooms out fast and pans after the cart. At 8.5s she whip-pans left to a woman loading her car and holds. Every zoom is a real optical zoom of the handheld camcorder from the operator's fixed spot, never the camera physically flying toward the subject: the background stays compressed and parallel, with a brief focus hunt after each zoom lands. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real warehouse club store exit and its huge parking lot on a grey December afternoon: wet asphalt with patches of slush, piles of ploughed snow, rows of cars; the lot slopes gently downhill away from the store.

CHARACTERS: ONE long flat orange platform cart stacked higher than a man with the whole Christmas aisle: boxed artificial trees, wreaths, light sets and ONE big flat cardboard box printed with a snowman picture on the very top, strapped with one bungee cord. @Image1 pushes it. @Image2 sits on the front of the platform. ONE shopper, a real woman in her thirties in a parka, loads grocery bags into her car boot a few rows away.

PERFORMANCE: @Image1 is gleeful and reckless, @Image2 is happy with ears flapping. The shopper is deadpan. Nobody looks at the lens. No exaggerated faces, no open mouths.

MOOD: The sleigh.

TIMELINE:

[0:00–0:02.5]

@Image1 runs out past the camera pushing the towering cart down the slope, @Image2 sitting on the front of the platform, the stack swaying.

[0:02.5–0:05]

At 2.5s he jumps and plants both boots on the cart's rear frame, riding it like a sleigh; the cart picks up speed down the slope, wheels throwing slush, the stack leaning back and forth over every bump. At 4.0s he drags one boot on the asphalt to steer, spraying slush, and the cart curves left; the whole stack leans right, against the turn.

[0:05–0:06.5]

At 5.0s, on the curve, the snowman box on top slides out from under the bungee and tumbles off. At that exact moment the camera crash-zooms onto it: the box hits the wet asphalt corner first, bounces twice end over end, slides through a slush puddle and stops on its side.

[0:06.5–0:08.5]

At 6.5s the camera zooms out fast and pans after the cart: it rolls on down the lot and slows, @Image1 dragging both boots, and stops beside a tiny old hatchback.

[0:08.5–0:10]

At 8.5s the camera whip-pans left to the shopper at her open car boot, holding a grocery bag mid-air, staring slowly from the cart to the snowman box on the asphalt. She blinks once and puts the bag in the boot. The camera holds.

LOGIC RULES: One cart, one stack, one dog, one snowman box that stays one flat cardboard box after it lands, one shopper. The cart keeps all four wheels on the ground and never tips. The stack leans opposite to every turn. Only the snowman box falls. Hands and objects make real contact: fingers visibly close around what they hold, nothing hovers. Every object has real weight and momentum; falls follow through and land, and things that land bounce once and settle. Dust, ash, slush and snow puffs grow from the point of contact over about a second and settle, never pop in. Object counts and sizes stay the same from the first frame to the last. Nothing appears or vanishes.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. Hard plastic cart wheels roaring on wet asphalt, slush hissing, the boxes creaking, the dog's collar jingling, a cardboard box thudding and bouncing, a car boot lid, distant car doors. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No car crash. No one hit. No inflated snowman, no giant white inflatable figure, nothing inflated. No talking. No glow, no flash, no light burst, no energy effect, no sparkles, no lens flare bloom, no light-up of any kind. No character looking at or performing for the lens. No hand hovering above an object without touching it. No object appearing in a hand from nowhere. No morphing, no prop changing shape. No extra limbs, no extra fingers, no merged bodies, no duplicate people, no second Grinch. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

### 04-pie

```text
REFERENCES

@Image1 — Exact appearance reference for the Grinch from the reference sheet: one real adult performer about 1.80 m tall, thin with long arms and long fingers, in a movie-quality full-body lime-green shaggy fur creature costume, the exact sly green face with heavy brows and a closed-mouth smile, a long curly tuft on top, a red-and-white diagonally striped necktie knotted at the collar, black boots. He is NOT carrying the candy cane from the sheet. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real performer in a costume in the real world with real weight, real light and real shadows. He is 1.80 metres tall, taller than an average adult. He keeps his mouth closed the whole time.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by the dad of the family standing in his own front doorway. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Natural light only: blue winter dusk with warm Christmas bulbs, or warm tungsten indoor lamps, or flat grey winter daylight. Slightly washed-out colours, the lime-green fur is the most saturated thing in frame. No cinematic grading.

CAMERA: Entirely handheld by one real person. The operator is the dad, standing just inside the open front door at chest height, filming out onto the porch and the icy steps; the edge of the door frame stays in the left foreground. He starts wide on the steps. At 2.2s, the moment the boot shoots out on the ice, he crash-zooms onto @Image1. At 5.0s he whip-pans right, through the archway, to the dinner table. At 7.0s he whip-pans back left to the porch and holds. Every zoom is a real optical zoom of the handheld camcorder from the operator's fixed spot, never the camera physically flying toward the subject: the background stays compressed and parallel, with a brief focus hunt after each zoom lands. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A suburban American front porch at dusk in December: Christmas lights on the railing, a wreath on the door, icy wooden front steps with a little snow, a doormat. To the right of the door, inside the house, an open archway leads to a warm dining room with a set dinner table and tungsten light.

CHARACTERS: @Image1 comes up the steps holding ONE homemade pie in a glass dish with both hands. Inside, at the dinner table: exactly three people, a real mom in her forties in a red sweater, a real grandma in her seventies with glasses and a cardigan, and a real teenage son in a hoodie, forks in hand.

PERFORMANCE: @Image1 is hopeful, then falling, then proud. The family is deadpan. Nobody looks at the lens. No exaggerated faces, no open mouths.

MOOD: He dressed up for dinner.

TIMELINE:

[0:00–0:02.2]

The door swings open. Wide on the steps: @Image1 climbs the icy steps carefully, the pie held out in front of him in both hands.

[0:02.2–0:05]

At 2.2s his lead boot lands on black ice on the top step and shoots forward. At that exact moment the camera crash-zooms onto him. His other leg follows, his back arches, and both arms push the pie straight up above his head, both hands flat under the glass dish. Over about 1.5 seconds he drops in one continuous heavy motion and at 3.6s his rear slams down on the doormat and he ends sitting upright, back vertical, head up and face fully visible below the pie, legs straight out in front of him, with one visible bounce; a small puff of loose snow kicks up from his boots and settles. The pie stays level above his head in both hands.

[0:05–0:07]

At 5.0s the camera whip-pans right through the archway: at the dinner table all three family members have frozen, forks in the air, heads turned toward the door; the grandma's fork stops right at her mouth.

[0:07–0:10]

At 7.0s the camera whip-pans back out to the porch and settles on a medium shot: @Image1 still sits upright on the doormat, his head turned well to the side toward the archway at the right edge of the frame, face in three-quarter profile, eyes fixed on the family off-screen. He lowers the pie into his lap in one hand, and at 8.3s with the other hand tugs his red-and-white striped tie straight and lifts his chin with a small hopeful closed-mouth smile. His head stays turned toward the archway until the end and his eyes never cross the camera.

LOGIC RULES: One performer, one pie in one glass dish that stays in his hands the whole time and never falls, one tie. His bottom hits the doormat and stops there; he never lies on his back and his head is never hidden. The tie is red and white in every light, never blue or purple. Exactly three people at the table. The snow puff grows from the impact. Hands and objects make real contact: fingers visibly close around what they hold, nothing hovers. Every object has real weight and momentum; falls follow through and land, and things that land bounce once and settle. Dust, ash, slush and snow puffs grow from the point of contact over about a second and settle, never pop in. Object counts and sizes stay the same from the first frame to the last. Nothing appears or vanishes.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. A door creak, a boot squeak on ice, a heavy thump on the wooden porch, the glass dish clinking, cutlery going silent, wind, distant TV inside. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No pie floating above his hands, no hands letting go of the dish, no windmilling arms, no kneeling landing, no lying flat, no feet above his head. No frontal stare into the lens. No pie falling or splattering. No injury. No teleport from standing to sitting, no instant pose change, no smear frames. No talking. No glow, no flash, no light burst, no energy effect, no sparkles, no lens flare bloom, no light-up of any kind. No character looking at or performing for the lens. No hand hovering above an object without touching it. No object appearing in a hand from nowhere. No morphing, no prop changing shape. No extra limbs, no extra fingers, no merged bodies, no duplicate people, no second Grinch. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

## Character sheet prompts

### grinch

```text
Photorealistic character reference photo, two views side by side on a plain light grey studio background: full body front view and full body side view. Real materials, natural soft light, no cartoon rendering, no text. Turn the character in the uploaded images into one real adult performer, 1.80 m, thin with long arms and long fingers, in an exact, movie-quality full-body Grinch suit matching the 2018 film design: bright lime-green dense shaggy fur all over, a pot belly, the exact face from the images (heavy green brows, yellow-green eyes with red-tinted rims, a small dark nose, the wide sly smile with lips closed), a long curly tuft of fur on top of the head. He wears only one red-and-white diagonally striped necktie around his bare furry neck, nothing else. Real fur, not CGI, but faithful to the film face.
```

### grinch-santa

```text
Photorealistic character reference photo, two views side by side on a plain light grey studio background: full body front view and full body side view. Real materials, natural soft light, no cartoon rendering, no text. The same real performer in the exact movie-quality Grinch suit from the images (lime-green shaggy fur, the exact Grinch face with a sly closed-mouth smile, long curly tuft), wearing his homemade Santa disguise from the 2018 film: a red velvet Santa hat with white fur trim, a fluffy white fake beard hanging below his green chin, a red Santa coat with white fur trim and a black belt, green furry legs and black boots, holding a tall red-and-white striped candy cane.
```

### max

```text
Photorealistic character reference photo, two views side by side on a plain light grey studio background: full body front view and full body side view. Real materials, natural soft light, no cartoon rendering, no text. Turn the cartoon dog in the uploaded images into one real living dog: a small scruffy reddish-brown mixed-breed dog the size of a beagle, long floppy ears, a tuft of messy fur sticking up on top of the head, big friendly brown eyes, a red collar with small silver studs. Real fur, a real animal, not a cartoon.
```

---

Fan-made. The Grinch is by Dr. Seuss Enterprises. Not affiliated.
