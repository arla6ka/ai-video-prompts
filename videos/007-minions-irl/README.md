# 007 · Minions IRL

Kevin, Stuart and Bob as real creatures on December errands, filmed like early-2000s camcorder home video. Four 10-second shots, cut together into one reel.

## How it was made

1. **Character sheet.** Feed a reference image of the Minions to `gpt-image-2` image edit with the sheet prompt below. One photo of all three for most scenes, one of Bob with his teddy bear Tim for the Santa scene.
2. **Props.** The banana display, the red beacon on Stuart's head and Tim the teddy bear are reference images (`@Image2`).
3. **Video.** Give the sheet to `MAGI-2` reference-to-video on fal (`sand-ai/magi-2/reference-to-video`) as `@Image1` with the scene prompt. 10 s, 4:3, 30 FPS.
4. **Edit.** Cut short beats (mostly 1 to 3 seconds) from each clip and keep the music running from the first frame. Song: Wham!, "Last Christmas".

| Shot | Minion | Video model | Prompt |
|-|-|-|-|
| 1 | Kevin, Stuart and Bob | MAGI-2 | [scenes/01-tree.txt](scenes/01-tree.txt) |
| 2 | Kevin, Stuart and Bob | MAGI-2 | [scenes/02-banana.txt](scenes/02-banana.txt) |
| 3 | Kevin, Stuart and Bob | MAGI-2 | [scenes/03-drill.txt](scenes/03-drill.txt) |
| 4 | Bob | MAGI-2 | [scenes/04-santa.txt](scenes/04-santa.txt) |

Tips that made the difference:
- Give each Minion a height against an adult ("reaching an adult's hip"). The sheet puts a man next to them for scale.
- Everyone treats them like normal customers. Nobody in frame reacts to the Minions, only to what they do.
- One continuous shot, one subject and a LOGIC RULES block. It stops the model from adding a second copy or repeating the payoff.

## Scene prompts

### 01-tree

```text
@Image1 — exact appearance of the Minions Kevin (left, tall and thin, two eyes, sprout of hair, about 1.05 metres, reaching an adult's hip), Stuart (middle, medium, one big eye, combed hair, about 0.9 metres) and Bob (right, short and round, bald, two eyes, one green and one brown, about 0.75 metres, reaching an adult's mid-thigh) as physically real creatures in the real world: smooth glossy yellow capsule bodies, round metal goggles with a black strap, blue denim overalls with a round black G logo on the bib, black rubber gloves and small black boots. Preserve the exact designs throughout, never human-sized.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A small roadside Christmas tree lot at dusk, strings of warm bulbs on wires, rows of cut fir trees leaning on wooden racks, a hand-painted price board, a family station wagon parked by the curb with its hatchback open.
CHARACTERS: Kevin, Stuart and Bob from @Image1 at their real size, carrying one 1.6 metre fir tree on their shoulders, and an ordinary dad in a puffer jacket standing by the open hatchback.
MOOD: Picking up the family Christmas tree.
TIMELINE:
[0:00–0:03]
A parent films the tree lot. A fir tree comes walking down the aisle between the racks. Underneath it Kevin from @Image1 at the front, the tallest, then Stuart, then Bob at the back, the shortest, carry it on their shoulders, the trunk tilting down from Kevin to Bob. Their goggles, gloves and boots show under the branches.
[0:03–0:06]
The dad holds the hatchback open and points inside. The three Minions march straight past the open trunk without stopping, around the car, and keep walking toward the street with the tree.
[0:06–0:10]
The dad looks at the empty trunk, shuts the hatchback and jogs after them.
LOGIC RULES: Exactly three Minions, each one keeps his own height from @Image1. One tree only, 1.6 metres, it stays on their shoulders and is heavy. The car never moves. Nobody is hurt.
SOUND: Traffic hiss, crunching gravel, rustling fir branches, tiny footsteps, a hatchback slam. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos except the G on the overalls.
Stable character appearance throughout. No morphing. No deformation.
```

### 02-banana

```text
@Image1 — exact appearance of the Minions Kevin (left, tall and thin, two eyes, sprout of hair, about 1.05 metres, reaching an adult's hip), Stuart (middle, medium, one big eye, combed hair, about 0.9 metres) and Bob (right, short and round, bald, two eyes, one green and one brown, about 0.75 metres, reaching an adult's mid-thigh) as physically real creatures in the real world: smooth glossy yellow capsule bodies, round metal goggles with a black strap, blue denim overalls with a round black G logo on the bib, black rubber gloves and small black boots. Preserve the exact designs throughout, never human-sized.
@Image2 — the exact look of a real supermarket banana display: a low wooden produce table stacked with a pyramid of ripe yellow banana bunches, the top of the pyramid at an adult's knee-to-hip height.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A suburban supermarket produce section decorated for Christmas, red and green paper bunting across the whole shelf above the fruit, a big cardboard snowman beside the banana table, fluorescent lights, a crate of oranges. The banana pyramid is knee-to-hip high.
CHARACTERS: Stuart and Bob from @Image1 at their real size, each wearing a red Santa hat, plus two ordinary shoppers who treat them like normal customers.
MOOD: Just grocery shopping.
TIMELINE:
[0:00–0:02]
Someone filming their cart drifts the camera onto the produce section. Stuart from @Image1 in a red Santa hat stands frozen in front of the banana pyramid from @Image2, both gloved hands on his cheeks, his one eye huge behind the goggle. Bob in a Santa hat stands next to him.
[0:02–0:06]
Stuart climbs onto the lowest row and hugs the top bunch. The pyramid slides and the bananas tumble to the floor around both of them with real weight. A woman in a winter coat calmly reaches over them, takes one bunch for her cart and walks on.
[0:06–0:10]
Stuart and Bob sit in the heap of bananas on the floor, Stuart holding one bunch up like a trophy.
LOGIC RULES: Only two Minions, Stuart with one eye and Bob with two, both in red Santa hats the whole time. Bananas fall with real weight and stay real bananas; nothing floats. Nobody is hurt. Shoppers react like this happens every day.
SOUND: Fluorescent hum, a shopping cart rattle, bananas thumping onto tile, a gasp. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos except the G on the overalls.
Stable character appearance throughout. No morphing. No deformation.
```

### 03-drill

```text
@Image1 — exact appearance of the Minions Kevin (left, tall and thin, two eyes, sprout of hair, about 1.05 metres, reaching an adult's hip), Stuart (middle, medium, one big eye, combed hair, about 0.9 metres) and Bob (right, short and round, bald, two eyes, one green and one brown, about 0.75 metres, reaching an adult's mid-thigh) as physically real creatures in the real world: smooth glossy yellow capsule bodies, round metal goggles with a black strap, blue denim overalls with a round black G logo on the bib, black rubber gloves and small black boots. Preserve the exact designs throughout, never human-sized.
@Image2 — a real red dome emergency beacon light, the size of a small bowl, strapped on top of Stuart's head with a thin black strap, its light spinning and casting red flashes.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: An open-plan office Christmas party, a decorated fake tree with blinking lights, red and green tinsel on the desks, a table with a punch bowl and a plate of cookies, coworkers in Christmas sweaters.
CHARACTERS: Stuart from @Image1 wearing the red beacon from @Image2 on his head, plus ordinary office workers in Christmas sweaters.
MOOD: An office Christmas party.
TIMELINE:
[0:00–0:03]
The camera pans across coworkers chatting by the punch bowl. Stuart from @Image1 runs through the frame in tiny fast steps with the red light from @Image2 spinning on his head, both arms pumping. The coworkers calmly step aside to let him pass; a woman lifts her cup out of his way, a man keeps talking without looking.
[0:03–0:06]
Stuart reaches the cookie table, stops dead, grabs a cookie with both hands and takes a bite, the red light still spinning and flashing on his head.
[0:06–0:10]
He keeps eating at the table while the party goes on around him.
LOGIC RULES: The red beacon stays on Stuart's head and keeps spinning the whole time. Only one Minion. No fire, no smoke, no alarm. Coworkers treat it as normal.
SOUND: Office party chatter, tiny running footsteps, a soft electric whirr from the beacon, cookie crunch. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos except the G on the overalls.
Stable character appearance throughout. No morphing. No deformation.
```

### 04-santa

```text
@Image1 — exact appearance of the Minion Bob as a physically real creature in the real world: about 0.75 metres tall, short and round, completely bald with no hair at all, two eyes, one green and one brown, smooth glossy yellow capsule body, round metal goggles with a black strap, blue denim overalls with a round black G logo on the bib, black rubber gloves and small black boots. Preserve the exact design throughout, never human-sized.
@Image2 — Tim, Bob's teddy bear: a small brown fuzzy plush bear about 30 cm tall with two light beige button eyes, a dark brown nose and a small pink tongue sticking out, exactly as in @Image2. Tim keeps exactly this colour and look the whole video, with no ribbon or bow.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. A tight shot from the first frame to the last: Bob, Tim and Santa's chest, hands and face fill the frame the whole time. No wide shot, no zoom out, no zoom in.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A suburban shopping mall in December, a Santa's grotto with fake snow and a decorated Christmas tree with lights, a red velvet chair, a velvet-rope line of children with parents.
CHARACTERS: Bob from @Image1 holding Tim from @Image2, a mall Santa in a red suit with a white beard, a few children and parents in line.
MOOD: Visiting Santa.
TIMELINE:
[0:00–0:02]
Tight shot. Bob from @Image1 sits on Santa's knee, boots dangling, and holds Tim from @Image2 out in front of him with both gloved hands, toward Santa. Santa smiles down at him.
[0:02–0:04]
Santa clearly takes Tim into both of his white-gloved hands and holds him up for a moment, Bob's hands empty and reaching.
[0:04–0:05]
Bob snatches Tim straight back with both hands and hugs him tight against his overalls.
[0:05–0:10]
Santa laughs and holds up his empty hands. Bob keeps hugging Tim and leans against Santa's red coat. A camera flash goes off from the side.
LOGIC RULES: Bob is the small size from @Image1, bald, his whole body fits on Santa's knee. Tim stays the same small brown plush bear from @Image2, the same colour, the whole time and is never swapped or duplicated. Santa takes Tim with both hands before Bob takes him back. Everyone reacts like this is a normal child visiting Santa.
SOUND: Mall background chatter, distant shop bells, soft laughter, a camera flash pop. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos except the G on the overalls.
Stable character appearance throughout. No morphing. No deformation.
```

## Character sheet prompts

### trio (Kevin, Stuart and Bob)

```text
Photorealistic reference photo of these three exact Minions as physically real creatures, standing in a row on a plain light grey studio floor next to an ordinary adult man in jeans and a sweater (1.80 m) for scale. Left: Kevin, tall and thin, two eyes, sprout of black hair, about 1.05 m, top of his head at the man's hip. Middle: Stuart, medium, one big eye, combed hair, about 0.9 m. Right: Bob, short and round, bald, two eyes, about 0.75 m, top of his head at the man's mid-thigh, hugging Tim his teddy bear: a small brown fuzzy plush bear with two light beige button eyes, a dark brown nose and a small pink tongue sticking out. All three: smooth glossy yellow skin, round metal goggles with black strap, blue denim overalls with a round black G logo on the bib, black rubber gloves, small black boots. Exact designs from the uploaded images, real materials and real studio lighting, no cartoon look, no text.
```

### bob (Bob with Tim)

```text
Photorealistic reference photo of this exact Minion, Bob, as a physically real creature standing on a plain light grey studio floor next to an ordinary adult man's leg and hip in jeans for scale (Bob is about 0.75 m tall, the top of his head at the man's mid-thigh), hugging Tim his teddy bear: a small brown fuzzy plush bear with two light beige button eyes, a dark brown nose and a small pink tongue sticking out, exactly as in the uploaded image. Bob is bald with no hair at all, two eyes, one green and one brown, smooth glossy yellow skin, round metal goggles with black strap, blue denim overalls with a round black G logo on the bib, black rubber gloves, small black boots. Exact design from the uploaded image, real materials and real studio lighting, no cartoon look, no text.
```

---

Fan-made. Minions belong to Illumination / Universal. Not affiliated.
