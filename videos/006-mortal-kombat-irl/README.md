# 006 · Mortal Kombat IRL

Mortal Kombat fighters as real neighbours with one signature move each, filmed like early-2000s camcorder home video. Four 10-second shots, cut together into one reel.

## How it was made

1. **Character sheet.** Feed a reference image of the fighter to `gpt-image-2` image edit with the sheet prompt below. It turns the character into a real person in a real costume. One sheet per fighter.
2. The "Toasty" voice on Liu Kang's fireball is a short voice clip added in the edit. The video model is told not to speak.
3. **Video.** Give the sheet to `MAGI-2` reference-to-video on fal (`sand-ai/magi-2/reference-to-video`) as `@Image1` with the scene prompt. 10 s, 4:3, 30 FPS.
4. **Edit.** Cut short beats (mostly 1 to 3 seconds) from each clip and keep the music running from the first frame. Song: BigXthaPlug, "I Like It".

| Shot | Character | Video model | Prompt |
|-|-|-|-|
| 1 | Scorpion | MAGI-2 | [scenes/01-scorpion.txt](scenes/01-scorpion.txt) |
| 2 | Raiden | MAGI-2 | [scenes/02-raiden.txt](scenes/02-raiden.txt) |
| 3 | Sub-Zero | MAGI-2 | [scenes/03-subzero.txt](scenes/03-subzero.txt) |
| 4 | Liu Kang | MAGI-2 | [scenes/04-liukang.txt](scenes/04-liukang.txt) |

Tips that made the difference:
- Put the fighter in a boring neighbour job (dead battery, frozen windshield). The move is the payoff, everyone else acts like it is normal.
- Describe each effect at real size ("short, sharp and real like an electrical spark", "a small round ball of orange fire").
- One continuous shot, one subject and a LOGIC RULES block. It stops the model from adding a second copy or repeating the payoff.

## Scene prompts

### 01-scorpion

```text
@Image1 — exact appearance of Scorpion from Mortal Kombat as a real person in a real costume, exactly as in @Image1: bright yellow-and-black quilted ninja suit, black hood, yellow lower face mask, blank white eyes, black wrist guards, black belt, yellow shin guards. Preserve the exact design throughout the entire video. He is 1.88 metres tall.
His fire breath, as in the games: he pulls his mask down from his face and breathes a steady, controlled stream of orange fire from his mouth.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, spontaneous camera reactions. No stabilization, no robotic movement, no zooms.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A suburban driveway on a frozen December morning. Frost on the lawn, breath visible in the cold air, an old sedan with its windshield completely iced over, a garage door, a mailbox.
CHARACTERS: A man in a puffy winter jacket and beanie scraping the iced windshield with a credit card, getting nowhere. @Image1 is his neighbour walking past on the sidewalk.
MOOD: A frozen windshield, late for work. The neighbour helps.
TIMELINE:
[0:00–0:02]
A family member films from the porch. The man scrapes uselessly at the thick ice with a credit card. @Image1 steps up beside the car, pulls his yellow mask down off his face and breathes a controlled stream of orange fire across the windshield with a deep roar.
[0:02–0:06]
The ice melts in one second and runs off the glass in streams of water and steam, the windshield clear. Nothing burns. @Image1 pulls his mask back up. The man looks at the clear glass, then at the credit card in his hand.
[0:06–0:10]
@Image1 walks on down the sidewalk. The man gets into the car and drives off out of the driveway.
LOGIC RULES: The fire only touches the windshield glass, never a person, and stops after two seconds. Nothing catches fire; the car paint and wipers are fine. The man stands back to the side while it happens. Everyone treats it as normal.
SOUND: A credit card scraping ice, a deep roar of fire, hissing steam, water dripping, a car door, an engine starting, tyres on wet asphalt. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no game interface, no logos, no health bars.
No blood, no injuries, nobody is hit or hurt.
Stable character appearance throughout. No morphing. No deformation.
```

### 02-raiden

```text
@Image1 — exact appearance of Raiden from Mortal Kombat as a real person in a real costume, exactly as in @Image1: wide conical straw hat, long white hair, glowing white eyes, classic white-and-blue robes. No staff. Preserve the exact design throughout the entire video. He is 1.95 metres tall.
@Image1 also shows his lightning: bright blue-white electric arcs crackling from his open hand, short, sharp and real like an electrical spark.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, spontaneous camera reactions. No stabilization, no robotic movement, no zooms.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A suburban driveway on a grey weekday morning. An old sedan with the hood up, a garage door, a mailbox.
CHARACTERS: A man in a work jacket at the open engine bay holding a pair of jumper cables, frustrated. @Image1 is his neighbour, holding a coffee mug.
MOOD: A dead battery on a Monday. The neighbour helps.
TIMELINE:
[0:00–0:02]
A family member films from the driveway. The man drops the useless jumper cables on the ground. @Image1 sets his mug on the car roof, places one palm on the car battery, and a burst of lightning arcs across the battery terminals with a loud electric crack, his eyes flash white.
[0:02–0:06]
The engine turns over and starts on the first try, the headlights flick on, exhaust puffs from the tailpipe. The man stares at the running engine, then shrugs and nods.
[0:06–0:10]
@Image1 picks his mug back up from the roof and walks off down the driveway. The man closes the hood.
LOGIC RULES: The lightning only goes into the battery, never at a person. Nothing catches fire or explodes. The car just starts normally. Everyone treats it as normal.
SOUND: A loud electric crack and buzzing arcs, a starter turning, an engine catching and idling, birds, a dog barking far away. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no game interface, no logos, no health bars.
No blood, no injuries, nobody is hit or hurt.
Stable character appearance throughout. No morphing. No deformation.
```

### 03-subzero

```text
@Image1 — exact appearance of Sub-Zero from Mortal Kombat as a real person in a real costume, exactly as in @Image1: the classic Mortal Kombat Sub-Zero costume: plain blue-and-black cloth ninja suit with blue sleeveless vest, blue cloth mask over the nose and mouth, black hood, pale frosty eyes, black belt and boots, no armour plates, no metal. Preserve the exact design throughout the entire video, as a physically real person in the real world. He is 1.85 metres tall.
His freeze: a pale blue icy blast from both open palms. It is ice, not steam: sharp white ice crystals and thick white frost visibly spread across the cooler, the cans and the water surface within one second, crusting everything in solid ice, with only a little cold vapour.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, spontaneous camera reactions. No stabilization, no robotic movement, no zooms.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A suburban backyard barbecue on a scorching July afternoon. A folding table, a few lawn chairs, a grill smoking, an open red cooler of soda cans sitting in warm water.
CHARACTERS: @Image1 is one of the guests, holding a paper plate. A man next to the cooler. A few adults in lawn chairs fanning themselves.
MOOD: Too hot. The drinks are warm. Sub-Zero quietly fixes it.
TIMELINE:
[0:00–0:02]
A guest films. The man lifts a can out of the open red cooler, grimaces at the warm water dripping off it. @Image1 steps in and blasts the freeze from both palms into the open cooler with a crackling hiss.
[0:02–0:06]
Frost visibly creeps across the cooler lid edge, the water and every can, white ice crystals forming and spiking up, the cans coated in thick glittering ice, a little cold vapour spilling over the edge. The man pulls out a frosted can, cracks it open and drinks, delighted.
[0:06–0:10]
The others keep chatting. @Image1 picks his paper plate back up and takes a bite, vapour still drifting off his gloves.
LOGIC RULES: The freeze only hits the cooler, never a person. The ice stays solid. Only adults. Everyone treats it as normal.
SOUND: A crackling icy hiss and freezing crunch, cans clinking on ice, a can cracking open, a grill sizzling, adults chatting. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no game interface, no logos, no health bars.
No blood, no injuries, nobody is hit or hurt.
Stable character appearance throughout. No morphing. No deformation.
```

### 04-liukang

```text
@Image1 — exact appearance of Liu Kang from Mortal Kombat as a real person in a real costume, exactly as in @Image1: long black hair with a red headband, bare chest, black martial arts trousers with a red sash, white wrist wraps. Preserve the exact design throughout the entire video. He is 1.80 metres tall.
@Image1 also shows his dragon fireball: a small round ball of orange fire thrown from his palms, trailing a short flame tail, burning for one second.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, spontaneous camera reactions. No stabilization, no robotic movement, no zooms.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A suburban backyard barbecue on a Sunday afternoon. A kettle charcoal grill full of cold coals that will not light, neighbours in lawn chairs a few metres away.
CHARACTERS: A dad in an apron clicking a lighter over the grill. @Image1 is a neighbour standing a few metres to the side of the grill, holding a paper plate.
MOOD: The grill won't light. Liu Kang lights it.
TIMELINE:
[0:00–0:02]
A neighbour films. The dad clicks the lighter over the coals, nothing catches, he steps back and sighs. @Image1 sets his plate on the table, drops into a low stance, brings both palms together at his hip and throws the fireball into the grill with a whoosh.
[0:02–0:06]
The coals burst into a big roaring flame and settle into a steady red glow. The dad looks at the lighter in his hand, then at @Image1, and shrugs.
[0:06–0:10]
@Image1 bows slightly, picks his plate back up and walks to a lawn chair. The dad starts putting burgers on the grill.
LOGIC RULES: The fireball only goes into the grill, never near a person. Nothing else catches fire. Everyone treats it as normal.
SOUND: A lighter clicking, a whoosh, coals roaring into flame, crackling, a grill sizzling, neighbours chatting. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no game interface, no logos, no health bars.
No blood, no injuries, nobody is hit or hurt.
Stable character appearance throughout. No morphing. No deformation.
```

## Character sheet prompts

### scorpion

```text
Photorealistic character reference sheet of Scorpion from Mortal Kombat as a real adult man in a real, high-quality costume, in his most recognisable classic look: bright yellow ninja suit with black trim, black hood, black cloth lower face mask, blank white glowing eyes, black wrist guards, black belt. Four panels on a plain light grey studio background: front, side, back, and one action panel where he flicks one open palm forward and a heavy steel kunai spearhead on a thick pale rope shoots out from his hand. Real fabric, real stitching, real skin around the eyes, natural studio light. No text, no logos, no cartoon look.
```

### raiden

```text
Photorealistic character reference sheet of Raiden from Mortal Kombat as a real tall adult man in a real, high-quality costume, in his most recognisable classic look: wide conical straw hat, long straight white hair, glowing white eyes, classic white robes with blue trim and a blue sash, no staff. Four panels on a plain light grey studio background: front, side, back, and one action panel where he holds out one open palm and short bright blue-white electric arcs crackle from it. Real fabric, real straw, natural studio light. No text, no logos, no cartoon look.
```

### subzero (Sub-Zero)

```text
Photorealistic character reference sheet of Sub-Zero from Mortal Kombat (the classic 1995 / Mortal Kombat 9 look) as a real adult man in a real, high-quality costume. Redesign the person in the input image: keep his pose idea but replace all armour with the classic suit. Plain blue ninja suit with black trim, blue hood, blue cloth mask over the nose and mouth, pale frosty eyes, black belt and boots, absolutely no armour plates, no silver metal, no helmet. Four panels on a plain light grey studio background: front, side, back, and one action panel where he pushes both open palms forward and a pale blue icy blast with white frost and ice crystals comes out of them. Real fabric, real stitching, natural studio light. No text, no logos, no cartoon look.
```

### liukang (Liu Kang)

```text
Photorealistic character reference sheet of Liu Kang from Mortal Kombat as a real athletic adult man in a real costume, in his most recognisable classic look: long black hair with a red headband, bare chest, black martial arts trousers with a red sash, white wrist wraps, black kung fu shoes. Four panels on a plain light grey studio background: front, side, back, and one action panel where he pushes both palms forward from his hip and throws a small round ball of orange fire with a short flame tail. Natural studio light. No text, no logos, no cartoon look.
```

---

Fan-made. Mortal Kombat is a trademark of Warner Bros. Games / NetherRealm. Not affiliated.
