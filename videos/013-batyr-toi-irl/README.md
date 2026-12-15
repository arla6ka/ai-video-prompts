# 013 · Batyr toi IRL

Two batyrs in full armour at a modern Kazakh wedding (toi): one rides a horse into the lobby, one throws a shield full of sweets over the couple, one armwrestles a grandmother, both give a saddle and sword as a gift and both finish in the dance circle. Five 10-second shots, filmed like early-2000s camcorder home video by a guest.

## How it was made

1. **Character sheets.** Text only, no input image. `Nano Banana Pro` (`gemini-3-pro-image-preview`) makes a photoreal front and side view on grey, 16:9, from the sheet prompt below: Batyr Red, a bearded archer, and Batyr Blue, a moustached heavy with a bazooka. In the scenes the sheet is `@Image1`, and a second one is `@Image2` when two characters share a shot.
2. **Video.** Give the sheet to `MAGI-2` reference-to-video on fal (`sand-ai/magi-2/reference-to-video`) as `@Image1` (and `@Image2`) with the scene prompt. 10 s, 4:3, 30 FPS.
3. **Edit.** 13 cuts, about 24 seconds. Calm beats: one or two per gag, setup then payoff. The song runs from the first frame and plays once. Song: BigXthaPlug and Tay Money, "Thick".

| Shot | Gag | Characters | Video model | Prompt |
|-|-|-|-|-|
| 1 | Riding into the lobby | Batyr Red | MAGI-2 | [scenes/01-entrance.txt](scenes/01-entrance.txt) |
| 2 | Shashu, sweets over the couple | Batyr Red | MAGI-2 | [scenes/02-shashu.txt](scenes/02-shashu.txt) |
| 3 | Armwrestling a grandmother | Batyr Red | MAGI-2 | [scenes/03-armwrestle.txt](scenes/03-armwrestle.txt) |
| 4 | Saddle and sword gift | Batyr Red, Batyr Blue | MAGI-2 | [scenes/04-gift.txt](scenes/04-gift.txt) |
| 5 | Kara zhorga in the circle | Batyr Red, Batyr Blue | MAGI-2 | [scenes/05-dancering.txt](scenes/05-dancering.txt) |

Tips that made the difference:
- Time the beats inside the prompt (at 0.6 s the horse's head appears, at 1.2 s he rides in). The timestamps worked.
- Write the operator into the scene: a guest at a front table, abrupt zooms, focus hunting, a late reframe. It makes the shot read as wedding video.
- Ban music and singing in the SOUND block in plain words. The clip audio stays natural and the song goes on in the edit.
- Keep the hosts calm: the groom keeps a frozen polite smile, guests clap with confused faces, the batyrs stay completely serious.

## Scene prompts

### 01-entrance

```text
REFERENCES

@Image1 — Exact appearance reference for Batyr Red from the reference sheet: a broad Kazakh warrior of about 30 with a short black beard, a pointed steel helmet with a tall red horsehair plume, rust-red quilted armour under a steel lamellar vest, a round leather shield. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real man in the real world with real weight, real light and real shadows. He is 1.85 metres tall, a real human actor in real armour. He wears this armour the whole time: no suit, no modern clothes.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a wedding guest standing in the hotel lobby. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Warm tungsten chandelier light with yellow-orange skin tones, white tablecloths slightly blown out, gold reflections on the chairs; the red horsehair plume is the strongest colour in frame. No cinematic grading.

CAMERA: Entirely handheld by one real person. The operator stands still in the marble lobby 6 metres from the entrance, at a diagonal to the doors, filming at chest height; the edge of a tall flower arrangement on the left stays in the foreground for the first seconds. The camera never goes outside. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: The real marble lobby of a fancy banquet hall at night: tall double glass doors wide open to the dark street, a red carpet from the doors to the hall, a doorman in a black suit and white gloves beside the doors, six guests in evening clothes holding phones.

CHARACTERS: ONE doorman in his fifties, a real person. @Image1 rides in on ONE real brown horse with white ribbons braided in its mane.

PERFORMANCE: The doorman keeps a professional deadpan; only his eyebrows rise, then he bows slowly. Guests react naturally, small steps back, phones up. No exaggerated faces, no wide-open eyes, no open mouths. @Image1 is calm and dignified, never waves.

MOOD: A grand entrance nobody planned for.

TIMELINE:

[0:00–0:03]

Wide diagonal view of the open doors, the flower arrangement soft in the left foreground. At 0.6s the horse's head appears in the doorway from the dark street; at 1.2s @Image1 rides in at a slow walk, hooves clacking on the marble, plume brushing the top of the door frame. At 2.0s the operator makes an abrupt optical zoom in toward the horse's hooves on the red carpet, focus hunts for a moment.

[0:03–0:06]

At 3.2s the operator zooms back out to the wide and tilts up to show @Image1 sitting tall in the saddle. At 4.0s the guests step back and raise their phones. Only after the horse stops in front of the doorman, at 4.6s, does the doorman slowly bow deeply, one white-gloved hand on his chest. At 5.2s the camera makes a quick crash zoom onto the doorman's bowed head.

[0:06–0:10]

At 6.4s the camera whip-pans right, catching up a beat late, as @Image1 rides past the operator close enough that the horse's flank and ribbons fill and swipe across the frame. At 7.6s the camera pulls back to a wide again as he nods once to the doorman and rides on toward the hall doors. The camera settles on the doorman still bowing for the last second.

LOGIC RULES: One horse, one rider, one doorman. The doors are already open, nothing breaks. The horse walks only, never runs or rears. The rider stays in the saddle the whole time.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. Horseshoes clacking slowly on marble, the horse snorting once, leather creaking, guests' quiet murmurs, the swish of the doorman's sleeve as he bows, distant clinking glasses from the hall. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No horse rearing. No horse inside the doorman. No second horse. No modern clothes on @Image1. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

### 02-shashu

```text
REFERENCES

@Image1 — Exact appearance reference for Batyr Red from the reference sheet: a broad Kazakh warrior of about 30 with a short black beard, a pointed steel helmet with a tall red horsehair plume, rust-red quilted armour under a steel lamellar vest, a round leather shield. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real man in the real world with real weight, real light and real shadows. He is 1.85 metres tall, a real human actor in real armour. He wears this armour the whole time: no suit, no modern clothes.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a cousin standing at the edge of the dance floor. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Warm tungsten chandelier light with yellow-orange skin tones, white tablecloths slightly blown out, gold reflections on the chairs; the red horsehair plume is the strongest colour in frame. No cinematic grading.

CAMERA: Entirely handheld by one real person. The operator stands at the edge of the dance floor 5 metres from the couple, low at waist height, with the back of a gold chair in the bottom-left foreground for the first two seconds. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real Kazakh wedding banquet hall (toi) in Almaty at night: round tables with white tablecloths crowded with plates of beshbarmak, salads, fruit and bottles, gold-painted chairs, crystal chandeliers, a stage with a white-and-gold balloon arch at the far end, a polished dance floor in the middle, about eighty guests in suits and sparkly evening dresses. The bride in a white gown and the groom in a dark suit stand together in the middle of the dance floor; guests stand in a circle around them.

CHARACTERS: @Image1 stands at the edge of the circle holding his round leather shield flat like a tray, piled high with wrapped sweets, small coins and baursak.

PERFORMANCE: The bride and groom smile politely, then laugh and cover their heads. Guests drop instantly to the floor to grab sweets, which is the tradition, and laugh. @Image1 stays completely serious and proud, nodding once. No exaggerated faces.

MOOD: The shashu blessing, batyr style.

TIMELINE:

[0:00–0:03]

Wide view of the circle around the couple, guests clapping in rhythm. At 0.8s the operator makes an abrupt zoom in on the shield: the sweets are piled impossibly high, a few slide off the top. At 2.2s the zoom snaps back out to the wide as @Image1 steps into the circle.

[0:03–0:06]

At 3.2s @Image1 grips the shield with both hands, bends his knees and swings it up in one big arc. At 3.8s the whole pile launches high over the couple's heads. The camera tilts up fast to follow the cloud of sweets and coins under the chandeliers, exposure pumping toward the bright lights, then at 4.8s everything rains down on the couple, who laugh and cover their heads.

[0:06–0:10]

At 6.2s the camera whip-pans down to the floor: a dozen guests dive and scramble on the parquet, grabbing sweets, laughing, an aunt stuffing them in her handbag. At 8.0s the camera crash-zooms back to @Image1, who nods once, proud, the empty shield at his side. The camera settles on him for the last second.

LOGIC RULES: Exactly one shield. Sweets and coins fall softly and nobody is hurt. The shield never leaves his hands. The bride and groom stay standing.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. Rhythmic clapping, a huge rustling whoosh of sweets, hundreds of wrapped sweets and coins pattering on the parquet, laughter, guests scrambling, chairs scraping. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No sweets floating in the air. No shield flying away. No confetti instead of sweets. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

### 03-armwrestle

```text
REFERENCES

@Image1 — Exact appearance reference for Batyr Red from the reference sheet: a broad Kazakh warrior of about 30 with a short black beard, a pointed steel helmet with a tall red horsehair plume, rust-red quilted armour under a steel lamellar vest, a round leather shield. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real man in the real world with real weight, real light and real shadows. He is 1.85 metres tall, a real human actor in real armour. He wears this armour the whole time: no suit, no modern clothes.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a guest sitting at the next table. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Warm tungsten chandelier light with yellow-orange skin tones, white tablecloths slightly blown out, gold reflections on the chairs; the red horsehair plume is the strongest colour in frame. No cinematic grading.

CAMERA: Entirely handheld by one real person. The operator sits at the next table 2.5 metres away, filming over the shoulder of a guest whose dark jacket fills the right edge of the frame for the first seconds. The camera stays seated. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real Kazakh wedding banquet hall (toi) in Almaty at night: round tables with white tablecloths crowded with plates of beshbarmak, salads, fruit and bottles, gold-painted chairs, crystal chandeliers, a stage with a white-and-gold balloon arch at the far end, a polished dance floor in the middle, about eighty guests in suits and sparkly evening dresses. One round table pushed clear of plates in the middle; guests crowd around it.

CHARACTERS: @Image1 sits at the table facing a tiny Kazakh grandmother of about 80 in a white headscarf (kimeshek) and a velvet vest, sitting very straight. Their right hands are locked in an arm-wrestle on the tablecloth, elbows down. ONE grandmother, a real person.

PERFORMANCE: @Image1 strains for real: veins on his neck, teeth clenched, plume trembling. The grandmother is completely calm, expressionless, not even looking at her hand, chewing slowly. Guests watch with tight, held-in smiles. No exaggerated faces, no open mouths.

MOOD: Family honour.

TIMELINE:

[0:00–0:03]

Medium view of both at the table. At 0.5s @Image1 pushes hard; their hands stay exactly in the middle, shaking slightly. At 1.6s the operator zooms in slowly on the locked hands: his huge hand, her small wrinkled hand, neither moves.

[0:03–0:06]

At 3.2s the camera zooms out and tilts up to @Image1's face, red and straining. At 4.4s the grandmother, still looking away and chewing, slowly and calmly bends his arm all the way down and presses the back of his hand onto the tablecloth. Only after his hand touches the table, at 5.2s, do the guests explode in cheers.

[0:06–0:10]

At 6.2s the camera whip-pans across the cheering crowd, catching up a beat late, then whips back at 7.4s: the grandmother pats @Image1's cheek twice and pours him a cup of tea. @Image1 stares at his hand. The camera crash-zooms onto his stunned, deadpan face and settles there.

LOGIC RULES: Exactly two arms in the contest, two people. Elbows stay on the table. The grandmother wins, never the batyr. Nobody is hurt. One teapot, one cup.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. Fabric creaking, the table creaking under pressure, @Image1 grunting, a soft thump as his hand touches the table, a roar of cheering, tea pouring into a cup. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No third arm. No hands merging. No table breaking. The grandmother never strains. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

### 04-gift

```text
REFERENCES

@Image1 — Exact appearance reference for Batyr Red from the reference sheet: a broad Kazakh warrior of about 30 with a short black beard, a pointed steel helmet with a tall red horsehair plume, rust-red quilted armour under a steel lamellar vest, a round leather shield. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real man in the real world with real weight, real light and real shadows. He is 1.85 metres tall, a real human actor in real armour. He wears this armour the whole time: no suit, no modern clothes.
@Image2 — Exact appearance reference for Batyr Blue from the reference sheet: a big Kazakh warrior of about 35 with a thick moustache, a pointed steel helmet with a white horsehair plume, dark-blue quilted armour under chain mail. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image2. Do not redesign or beautify the character. It is a physically real man in the real world with real weight, real light and real shadows. He is 1.90 metres tall, a real human actor in real armour. He wears this armour the whole time: no suit, no modern clothes.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a guest at a front table. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Warm tungsten chandelier light with yellow-orange skin tones, white tablecloths slightly blown out, gold reflections on the chairs; the red horsehair plume is the strongest colour in frame. No cinematic grading.

CAMERA: Entirely handheld by one real person. The operator stands beside the stage, 4 metres from the couple's head table, at a diagonal, the edge of the balloon arch occasionally swaying into the top of the frame. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real Kazakh wedding banquet hall (toi) in Almaty at night: round tables with white tablecloths crowded with plates of beshbarmak, salads, fruit and bottles, gold-painted chairs, crystal chandeliers, a stage with a white-and-gold balloon arch at the far end, a polished dance floor in the middle, about eighty guests in suits and sparkly evening dresses. The bride and groom sit at the long head table on the stage; a host in a shiny suit holds a microphone.

CHARACTERS: @Image1 and @Image2 walk up to the head table carrying a big gift between them.

PERFORMANCE: The groom keeps a polite, frozen smile. The bride covers her mouth with one hand. Guests applaud with confused faces. @Image1 and @Image2 are completely proud and serious. No exaggerated faces, no wide-open eyes.

MOOD: Every toi has a gift moment.

TIMELINE:

[0:00–0:03]

Wide view of the head table. @Image1 and @Image2 walk in from the left carrying something long wrapped in red cloth with a gold bow, one at each end. At 1.8s the operator zooms in on the bow.

[0:03–0:06]

At 3.0s they lay it on the table in front of the couple and @Image2 pulls the red cloth away in one move. At 3.6s it is revealed: a full-size real wooden saddle with silver decorations and a long curved sword lying on top. The camera makes an abrupt crash zoom onto the sword, focus hunting, then onto the groom's frozen smile at 4.8s.

[0:06–0:10]

At 6.0s @Image1 lifts the groom's arm and claps him on the back so hard he nearly falls forward. At 7.2s the camera pulls back to the wide as the guests applaud. The camera settles on the saddle on the table for the last second.

LOGIC RULES: One saddle, one sword, one red cloth. The sword stays on the saddle, nobody draws it. The table holds the weight.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. Footsteps on the stage, the swish of cloth pulled away, a heavy wooden thud as the saddle lands on the table, metal clink of the sword, polite applause, a slap on the back. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No weapon pointed at anyone. No gift box instead of a saddle. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

### 05-dancering

```text
REFERENCES

@Image1 — Exact appearance reference for Batyr Red from the reference sheet: a broad Kazakh warrior of about 30 with a short black beard, a pointed steel helmet with a tall red horsehair plume, rust-red quilted armour under a steel lamellar vest, a round leather shield. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image1. Do not redesign or beautify the character. It is a physically real man in the real world with real weight, real light and real shadows. He is 1.85 metres tall, a real human actor in real armour. He wears this armour the whole time: no suit, no modern clothes.
@Image2 — Exact appearance reference for Batyr Blue from the reference sheet: a big Kazakh warrior of about 35 with a thick moustache, a pointed steel helmet with a white horsehair plume, dark-blue quilted armour under chain mail. Preserve 100% of the facial features, body proportions, skin and surface texture, clothing and overall identity from @Image2. Do not redesign or beautify the character. It is a physically real man in the real world with real weight, real light and real shadows. He is 1.90 metres tall, a real human actor in real armour. He wears this armour the whole time: no suit, no modern clothes.

FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.

STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder by a cousin dancing in the ring with the camera. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations, including a brief auto-exposure pump whenever the camera swings toward a bright light. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic, no shallow depth of field, no cinematic color grading.

COLOR: Warm tungsten chandelier light with yellow-orange skin tones, white tablecloths slightly blown out, gold reflections on the chairs; the red horsehair plume is the strongest colour in frame. No cinematic grading.

CAMERA: Entirely handheld by one real person. The operator is inside the ring of dancing guests at chest height, 3 metres from the centre, bouncing slightly to the rhythm; dancers' shoulders and sleeves cross the foreground. The camera stays inside the ring the whole time and never goes high or wide. Natural human camera shake and breathing sway, imperfect framing, the operator sometimes catches up with the action a beat late, abrupt manual optical zooms in and out with brief focus hunting, fast whip pans with motion blur, spontaneous reframing. No stabilization, no gimbal, no drone, no dolly, no robotic or cinematic tracking movement, no slow motion.

ENVIRONMENT: A real Kazakh wedding banquet hall (toi) in Almaty at night: round tables with white tablecloths crowded with plates of beshbarmak, salads, fruit and bottles, gold-painted chairs, crystal chandeliers, a stage with a white-and-gold balloon arch at the far end, a polished dance floor in the middle, about eighty guests in suits and sparkly evening dresses. The lights are dimmed and coloured party lights sweep the polished dance floor; about thirty guests stand in a tight circle clapping.

CHARACTERS: @Image1 and @Image2 dance the Kazakh kara zhorga side by side in the centre of the ring: shoulders shaking fast, fists held forward like holding reins, knees bouncing like riding a horse. ONE tiny Kazakh grandmother of about 80 in a white headscarf (kimeshek) and a dark velvet vest, the same one who won the arm-wrestle, a real person.

PERFORMANCE: Both batyrs dance with total seriousness and perfect timing, plumes bouncing. The grandmother is calm and expressionless, chewing slowly, and dances better than both of them with small precise shoulder shakes. The guests clap and grin. No exaggerated faces, no open mouths.

MOOD: The real party starts.

TIMELINE:

[0:00–0:03]

Medium shot at chest height of @Image1 and @Image2 doing the kara zhorga in sync in the centre of the ring, plumes bouncing, armour plates rattling, guests clapping all around. At 1.2s the operator makes a quick optical zoom in on their shaking shoulders and the bouncing plumes, then at 2.2s zooms back out to the medium shot.

[0:03–0:06]

At 3.0s the grandmother steps into the ring between the two batyrs, still chewing, and starts the same shoulder shake, smaller and faster and perfectly in rhythm. At 3.8s the camera makes a crash zoom onto her calm face and shaking shoulders. At 4.6s a clapping guest's shoulder swipes across the lens.

[0:06–0:10]

At 6.0s the camera pulls back to the medium shot: only after they see her do both batyrs glance at each other and copy her exact move, now three in a row. At 7.4s the guests cheer and three more join the line behind them. The camera bounces with the rhythm and settles on the three of them dancing for the last second.

LOGIC RULES: Exactly two batyrs and one grandmother in the centre. The grandmother is the same person the whole time. Everyone does the same shoulder dance. Nobody falls. The camera stays at chest height inside the ring.

SOUND: NO BGM. No music of any kind: no score, no soundtrack, no instrumental, no underscore, no ambient pad, no drone, no tone bed, no swell, no sting, no humming, no singing, no whistling, no lyrics. Only natural diegetic sounds of what is visible. Armour plates rattling in rhythm, stomping feet on the parquet, the crowd clapping in rhythm, whoops and laughter, a chair scraping. Authentic low-quality early-2000s camcorder microphone audio, slightly muffled, with handling noise when the operator moves. No dialogue. No subtitles.

NEGATIVE PROMPT: No breakdancing. No duplicated dancers. No high wide shot. No music. No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks. No extra limbs, no merged bodies, no duplicated characters.

Stable face throughout. Stable character appearance throughout. No morphing. No deformation.
```

## Character sheet prompts

### batyr-red

```text
Photorealistic character reference photo of a real person in a real, well-made traditional costume. Two views side by side on a plain light grey studio background: full body front view, and full body side view. Real skin, real fabric, natural soft light, no cartoon look, no text. A broad strong Kazakh warrior of about 30, 1.85 m, a short black beard, calm serious face. A pointed steel helmet with a tall red horsehair plume, rust-red quilted armour coat under a steel lamellar vest, a round leather shield with brass studs on his back, a leather quiver of arrows on his hip, a recurve bow in his hand, tall leather riding boots.
```

### batyr-blue

```text
Photorealistic character reference photo of a real person in a real, well-made traditional costume. Two views side by side on a plain light grey studio background: full body front view, and full body side view. Real skin, real fabric, natural soft light, no cartoon look, no text. A big heavy Kazakh warrior of about 35, 1.88 m, a thick black moustache, a cocky grin. A pointed steel helmet with a white horsehair plume, a dark-blue quilted armour coat under a chain-mail shirt, a wide leather belt, tall leather boots, an olive-green modern bazooka resting on his shoulder.
```
