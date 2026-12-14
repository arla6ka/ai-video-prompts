# 008 · One Piece IRL

Zoro and Luffy as real people doing their signature moves in ordinary places, filmed like early-2000s camcorder home video. Four 10-second shots.

## How it was made

1. **Character sheet.** Feed the anime art to `gpt-image-2` image edit with the board prompt below. It turns the character into a real person in a real costume. One board per character.
2. **Video.** Give the sheet to `MAGI-2` reference-to-video on fal (`sand-ai/magi-2/reference-to-video`) as `@Image1` with the scene prompt. 10 s, 4:3, 30 FPS.
3. **Edit.** Cut short beats (mostly 1 to 3 seconds) from each clip and keep the music running from the first frame. Song: Mos Def, "Ms. Fat Booty".

| Shot | Character | Video model | Prompt |
|-|-|-|-|
| 1 | Zoro | MAGI-2 | [scenes/01-melon.txt](scenes/01-melon.txt) |
| 2 | Luffy | MAGI-2 | [scenes/02-pizza.txt](scenes/02-pizza.txt) |
| 3 | Luffy | MAGI-2 | [scenes/03-shelf.txt](scenes/03-shelf.txt) |
| 4 | Luffy | MAGI-2 | [scenes/04-meat.txt](scenes/04-meat.txt) |

Tips that made the difference:
- Describe the stretch as a real physical thing ("thin and rubbery, the same width all the way", "twice its normal length"). The hand stays normal size.
- No violence, nobody hurt. Each scene is a small everyday problem and the move solves it.
- For the meat shot, `@Image2` is a plain photo of a roast drumstick with the bone sticking out of both ends.
- One continuous shot, one subject and a LOGIC RULES block. It stops the model from adding a second copy or repeating the payoff.

## Scene prompts

### 01-melon

```text
@Image1 — exact appearance of Roronoa Zoro from One Piece as a real person in a real costume, exactly as in @Image1: a muscular man in his early twenties with short moss-green hair, a vertical scar over his closed left eye, three small gold earrings in his left ear, an open dark-green long coat over a green striped haramaki with a maroon sash, a black band around his left upper arm, black trousers and boots, and three sheathed katanas on his left hip: one white, one red, one black. Preserve the exact design throughout, as a physically real person.
His skill: a single lightning-fast sword draw; he draws, cuts and sheathes in one motion, and the thing he cut falls apart a moment later along a perfectly clean straight line.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Handheld at chest height from across the picnic table, medium shot that shows the whole table, the watermelon, the dad and Zoro. Natural small camera shake. No zooms, no pans.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A sunny city park on a summer afternoon. A wooden picnic table with a plastic tablecloth, paper plates and a big wooden cutting board in the middle. On the board sits one whole huge round green watermelon. Grass and trees behind.
CHARACTERS: A dad in a polo shirt on one side of the table holding a small kitchen knife, both hands off the watermelon. @Image1 standing at the end of the table, one step from the watermelon. Nobody else close.
MOOD: The knife is too small for this melon. Zoro handles it.
TIMELINE:
[0:00–0:02]
The dad looks at the huge watermelon, then at his tiny kitchen knife, and steps back from the table. @Image1 steps up to the board, hand on the white katana's handle, eyes closed.
[0:02–0:04]
In one lightning-fast motion @Image1 draws the white katana, a single blur of steel passes over the watermelon, and he slides the blade back into its sheath with a click. The watermelon still sits whole for a moment.
[0:04–0:06]
The watermelon splits cleanly down the middle and the two halves fall open on the board, showing the bright red flesh with black seeds, the cut faces perfectly flat. The dad picks up his knife, cuts a slice out of one half and takes a bite.
[0:06–0:10]
@Image1 sits down on the bench with his arms crossed. The dad keeps eating.
LOGIC RULES: Only the white katana is drawn, once, and only over the watermelon; it is sheathed again by 0:04 and never points at a person. The watermelon is one whole melon before the cut and exactly two halves after; the halves never rejoin and stay on the board. The other two swords stay sheathed on his hip. No juice spray. Only adults. Everyone treats it as normal.
SOUND: A sharp swish, a sheath click, the soft thud of the halves falling open, birds, a park on a summer day. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no visual effects, no glow, no sparks, no energy trails.
No blood, no injuries, nobody is hit or hurt.
Stable character appearance throughout. Faces stay normal human faces the whole time. No morphing. No deformation. Objects never appear or disappear.
```

### 02-pizza

```text
@Image1 — exact appearance of Monkey D. Luffy from One Piece as a real person in a real costume, exactly as in @Image1: a skinny 19-year-old with messy black hair, a worn straw hat with a red band, a small scar under his left eye, an open red shirt with long flared three-quarter sleeves over an X-shaped scar on his chest, a yellow sash, blue shorts with white fur trim at the cuffs, straw sandals. Preserve the exact design throughout, as a physically real person.
His power: his body is rubber, so his arm can stretch to about twice its normal length. While stretched the arm stays thin, smooth and exactly the same width as a normal arm all the way along, like a long rubber hose with his normal hand on the end. Only the arm stretches; his face, hand and body stay normal size.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Handheld from the side of the table at chest height, side-on wide shot so the whole 2-metre table is visible with Luffy on the right end and the uncle on the left end. Natural small camera shake. No zooms, no pans.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A family kitchen on a weekday evening. A 2-metre wooden dining table. On the left end of the table one open cardboard pizza box with one last slice of pepperoni pizza in it. Soda cups, paper napkins.
CHARACTERS: @Image1 sitting at the right end of the table. An uncle in a flannel shirt sitting at the left end, right next to the pizza box. Only these two people.
MOOD: One slice left. Two people want it.
TIMELINE:
[0:00–0:02]
The uncle slowly reaches toward the last slice in the box. On the right end @Image1 is already looking at it.
[0:02–0:04]
@Image1's right arm stretches along the table to about twice its normal length, thin and rubbery, the same width all the way, and his normal-size hand grips the slice just before the uncle's fingers reach it, lifts it out of the box, and the arm pulls back to normal length carrying the slice.
[0:04–0:06]
@Image1 holds the slice with his normal arm and takes a big bite. His face stays normal. The uncle's hand hovers over the empty box.
[0:06–0:10]
The uncle closes the empty pizza box and picks up his soda. @Image1 keeps eating.
LOGIC RULES: Only his right arm stretches, once, and only to about twice its length; it stays thin and never swells, bulges or becomes a ribbon. His hand stays normal size. The arm passes above the table and never through the uncle's hand. There is exactly one slice; the slice stays whole and in his hand until he bites it; toppings stay on. Everyone treats it as normal.
SOUND: Kitchen evening ambience, a fridge hum, cardboard pizza box, chewing. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no visual effects, no glow, no sparks, no energy trails.
No blood, no injuries, nobody is hit or hurt.
Stable character appearance throughout. Faces stay normal human faces the whole time. No morphing. No deformation. Objects never appear or disappear.
```

### 03-shelf

```text
@Image1 — exact appearance of Monkey D. Luffy from One Piece as a real person in a real costume, exactly as in @Image1: a skinny 19-year-old with messy black hair, a worn straw hat with a red band, a small scar under his left eye, an open red shirt with long flared three-quarter sleeves over an X-shaped scar on his chest, a yellow sash, blue shorts with white fur trim at the cuffs, straw sandals. Preserve the exact design throughout, as a physically real person.
His power: his body is rubber, so his arm can stretch to about twice its normal length. While stretched the arm stays thin, smooth and exactly the same width as a normal arm all the way along, like a long rubber hose with his normal hand on the end. Only the arm stretches; his face, hand and body stay normal size.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Handheld at chest height in the aisle, medium wide shot that shows Luffy, the grandma and the full height of the tall shelf up to the top. Natural small camera shake. No zooms, no pans.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A big warehouse store aisle on a weekday. Very tall metal shelves, three metres high, stocked with plain brown cardboard boxes with no readable text. On the very top shelf, far out of reach, one plain red box.
CHARACTERS: A small grandma in a cardigan stands on tiptoe reaching up toward the red box, her hand nowhere near it. @Image1 stands next to her. Nobody else in the aisle.
MOOD: The top shelf is too high. Luffy helps.
TIMELINE:
[0:00–0:02]
The grandma stretches up on tiptoe, her fingers far below the red box on the top shelf. @Image1 looks up at the box.
[0:02–0:04]
@Image1 raises his right arm and it stretches straight up to about twice its normal length, thin and rubbery, the same width all the way, until his normal-size hand reaches the top shelf, grips the red box and the arm shortens back to normal length bringing the box down.
[0:04–0:06]
@Image1 hands the red box to the grandma. She takes it with both hands, nods to him and walks away down the aisle reading the side of the box.
[0:06–0:10]
@Image1 puts his hands in his pockets and wanders off the other way.
LOGIC RULES: Only his right arm stretches, once, straight up, to about twice its length; it stays thin and never swells or bulges. His hand and face stay normal size. There is exactly one red box; it stays the same size and shape. The shelves stay still and nothing falls. Everyone treats it as normal.
SOUND: Warehouse store ambience, distant beeping scanners, fluorescent hum. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no visual effects, no glow, no sparks, no energy trails.
No blood, no injuries, nobody is hit or hurt.
Stable character appearance throughout. Faces stay normal human faces the whole time. No morphing. No deformation. Objects never appear or disappear.
```

### 04-meat

```text
@Image1 — exact appearance of Monkey D. Luffy as a physically real person: a skinny 19-year-old with messy black hair, a worn straw hat with a red band, a small scar under his left eye, an open red shirt with long flared three-quarter sleeves over an X-shaped scar on his chest, a yellow sash, blue shorts with white fur trim at the cuffs, and straw sandals. Preserve the exact character design throughout.
@Image2 — the exact One Piece meat on the bone: a huge round roast drumstick of browned glazed meat around one thick white bone sticking out of both ends.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Handheld from the middle of the yard, filming sideways so the grill is on the left and the lawn chair is on the right with the whole 15 metres of lawn between them. Natural small camera shake only. The camera does not pan, whip or zoom.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A suburban backyard barbecue on a summer afternoon. A charcoal grill with smoke on the left, a dad in an apron with tongs at the grill, one guest with a paper plate between them, a lawn chair on the far right. Kids splash in a pool far in the background.
CHARACTERS: @Image1 sits on a lawn chair at the right edge of the frame, about 15 metres from the grill. A dad in an apron at the grill. One guest with a paper plate standing in the middle of the lawn.
MOOD: Just a normal family barbecue.
TIMELINE:
[0:00–0:02]
The dad lifts one huge meat on the bone from @Image2 off the grill with his tongs. @Image1 in his lawn chair on the far right is already looking at it, hand open.
[0:02–0:04]
@Image1's right arm shoots across the frame from the lawn chair to the grill, made of rubber, stretching long and thin like a rubber band with the hand open, passing high above the guest's head. The open hand closes around the bone and the arm snaps back along the same path, pulling the meat with it, back to normal length.
[0:04–0:06]
@Image1 holds the meat in his normal-length hand and bites into it with cheeks bulging. On the left the dad is still standing at the grill with his tongs held up around nothing, the guest with the plate staring at him.
[0:06–0:10]
Hold the same wide frame. Nobody moves. The dad slowly lowers the empty tongs.
LOGIC RULES: The arm is one continuous rubber arm attached to his shoulder, the same width all the way, with an open hand; it never punches anything. Only one arm stretches, and only once. It goes over people, never through them. Nobody is hit, nothing breaks, nothing falls. The meat travels with the hand and stays whole until he bites it. The dad keeps the empty tongs. Everyone else stays where they are.
SOUND: Backyard ambience, birds, a sizzling grill, kids far away. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no game interface, no logos.
Stable character appearance throughout. No morphing. No deformation.
```

## Character sheet prompts

### zoro

```text
Photorealistic character reference photo of this exact character as a real muscular man in his early twenties in a real, well-made costume: short moss-green hair, a black cloth bandana tied around his head, a vertical scar over his closed left eye, three small gold earrings in his left ear, an open dark-green long coat over a green striped haramaki belly band, a maroon-purple sash, a black cloth band tied around his left upper arm, black trousers, black boots. Two views side by side on a plain light grey studio background. Left: full body front view standing, three katanas in their sheaths on his left hip, one white with a white handle, one red, one black. Right: his three-sword fighting stance, one katana in each hand and the white-handled katana held between his teeth, all three blades pointing forward and down, knees bent wide and low, eyes closed. Real skin, real fabric, real steel, natural light, no cartoon look, no text.
```

### luffy

```text
Photorealistic character reference photo of this exact character as a real 19-year-old young man in a real, well-made costume: messy black hair, a worn real straw hat with a red band, a small scar under his left eye, an open red shirt with long flared three-quarter sleeves showing an X-shaped scar on his chest, a yellow cloth sash, blue shorts with white fur trim at the cuffs, straw sandals. Skinny, big friendly grin. Two views side by side on a plain light grey studio background: full body front view, and full body side view. Real skin, real fabric, natural light, no cartoon look, no text.
```

---

Fan-made. One Piece belongs to Eiichiro Oda, Shueisha and Toei Animation. Not affiliated.
