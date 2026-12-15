# 011 · Batyr IRL

A Kazakh batyr in full armour in modern life: a bazooka hit on his shield, an airport X-ray, a gym, a drive-thru on horseback, a taxi that sags under him, an eagle that takes down a delivery drone, a steppe supercar stuck behind a horse herd. Ten 10-second shots, filmed like early-2000s camcorder home video.

## How it was made

1. **Character sheets.** Text only, no input image. `Nano Banana Pro` (`gemini-3-pro-image-preview`) makes a photoreal front and side view on grey, 16:9, from the sheet prompt below: Batyr Red, a bearded archer, and Batyr Blue, a moustached heavy with a bazooka. In the scenes the sheet is `@Image1`, and a second one is `@Image2` when two characters share a shot.
2. **Video.** Give the sheet to `MAGI-2` reference-to-video on fal (`sand-ai/magi-2/reference-to-video`) as `@Image1` (and `@Image2`) with the scene prompt. 10 s, 4:3, 30 FPS.
3. **Edit.** 15 cuts, about 34 seconds. Calm beats: one or two per gag, setup then payoff. The song runs from the first frame and plays once. Song: The Notorious B.I.G., "Big Poppa".

| Shot | Gag | Characters | Video model | Prompt |
|-|-|-|-|-|
| 1 | Bazooka hits the shield | Batyr Red, Batyr Blue | MAGI-2 | [scenes/01-bazooka.txt](scenes/01-bazooka.txt) |
| 2 | Head pops out of the haystack | Batyr Red | MAGI-2 | [scenes/02-haystack.txt](scenes/02-haystack.txt) |
| 3 | Airport X-ray | Batyr Red | MAGI-2 | [scenes/03-xray.txt](scenes/03-xray.txt) |
| 4 | Shield curls | Batyr Red | MAGI-2 | [scenes/04-gym.txt](scenes/04-gym.txt) |
| 5 | Drive-thru on horseback | Batyr Red | MAGI-2 | [scenes/05-drivethru.txt](scenes/05-drivethru.txt) |
| 6 | Big man, small taxi | Batyr Red | MAGI-2 | [scenes/06-taxi.txt](scenes/06-taxi.txt) |
| 7 | Eagle takes the delivery drone | Batyr Blue | MAGI-2 | [scenes/07-berkut.txt](scenes/07-berkut.txt) |
| 8 | Horse herd blocks the road | Batyr Red | MAGI-2 | [scenes/08-herd.txt](scenes/08-herd.txt) |
| 9 | One whistle clears the road | Batyr Red | MAGI-2 | [scenes/09-whistle.txt](scenes/09-whistle.txt) |
| 10 | Drive off into the sunset | Batyr Red | MAGI-2 | [scenes/10-driveoff.txt](scenes/10-driveoff.txt) |

Tips that made the difference:
- Treat the batyr as a real man in real armour and keep it on him the whole time. Tell the model in the character line that he wears it throughout, no modern clothes.
- Write the physics as a chain with its order: the car sits level, and only at the moment his weight drops onto the seat does the rear sink. Say which way smoke blows and which way a rocket flies. Without the order the bazooka points backwards or the car never sags.
- Say which side of the frame everything is on (the gym guy is 2 metres to the right). It keeps props and people from swapping places mid-shot.
- Re-roll the weak takes. The taxi, gym and X-ray scenes are later versions of earlier prompts (01c, 05d, 04c).

## Scene prompts

### 01-bazooka

```text
@Image1 — exact appearance of Batyr Red, a real broad Kazakh warrior of about 30 with a short black beard: a pointed steel helmet with a tall red horsehair plume, rust-red quilted armour under a steel lamellar vest, a round leather shield on his back, a quiver, a recurve bow, tall leather boots.
@Image2 — exact appearance of Batyr Blue, a real big Kazakh warrior of about 35 with a thick moustache: a pointed steel helmet with a white horsehair plume, dark-blue quilted armour under a chain-mail shirt, a wide belt, tall leather boots.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Handheld by a friend standing 15 metres to the side, halfway between them, filming the whole duel side-on so Blue is on the left and Red on the right. Tall dry grass in the bottom foreground. A small reactive shake on the hit.
ENVIRONMENT: A dry golden steppe field on a bright windy afternoon. Three round haystacks, a line of old wooden fence posts, two white yurts far away, low brown hills on the horizon.
CHARACTERS: @Image2 (Batyr Blue) stands on the LEFT side of the frame in profile facing RIGHT, the bazooka on his shoulder with its FRONT muzzle pointing RIGHT straight at @Image1, its REAR end sticking out behind him to the LEFT. @Image1 (Batyr Red) stands on the RIGHT side of the frame, 15 metres away, in profile facing LEFT, holding his big round shield up in front of his chest. A round haystack stands 3 metres BEHIND @Image1 on the far right.
MOOD: Cartoon action stunt.
TIMELINE:
[0:00–0:02]
Both stand in profile facing each other. @Image1 raises his shield, confident.
[0:02–0:03]
@Image2 fires. White smoke blows out of the rear end to the LEFT. The rocket flies RIGHT in a straight line and hits the middle of @Image1's round shield. A big puff of brown dust and smoke bursts from the shield.
[0:03–0:06]
The impact launches @Image1 backwards to the RIGHT through the air like a cartoon, still holding the shield, legs flailing, helmet staying on. He flies 3 metres and crashes deep into the haystack. A big cloud of straw bursts up.
[0:06–0:10]
Straw floats down. Only his two boots stick out of the haystack and wiggle. @Image2 lowers the bazooka and nods.
LOGIC RULES: THE ROCKET FLIES RIGHT AND HITS @Image1's SHIELD. SMOKE ONLY FROM THE REAR END OF THE BAZOOKA, TO THE LEFT. @Image1 FLIES RIGHT INTO THE HAYSTACK BEHIND HIM. NOBODY LOOKS AT THE CAMERA. Dust and smoke, no fire, no blood. He is unhurt.
SOUND: A whoosh, a loud metal bang, a dusty boom, a soft straw thump. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No on-screen text, no logos, no watermarks, no timestamps. No cuts. No slow motion. No cartoon rendering. No blood, no injuries: anyone knocked over gets up unhurt.
Stable character appearance throughout. No morphing. No deformation.
```

### 02-haystack

```text
@Image1 — exact appearance of Batyr Red, a real broad Kazakh warrior of about 30 with a short black beard: a pointed steel helmet with a tall red horsehair plume, rust-red quilted armour under a steel lamellar vest, a round leather shield on his back, a quiver, a recurve bow, tall leather boots.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Handheld by a friend standing 5 metres from the haystack, three-quarter side-on, a wooden fence post in the left foreground. Small push-in on his face when it pops out.
ENVIRONMENT: A dry golden steppe field on a bright windy afternoon. Round haystacks, a line of old wooden fence posts, two white yurts far away, low brown hills.
CHARACTERS: @Image1 is buried inside a big round haystack in the middle of the frame, completely hidden, straw still floating down around it.
MOOD: The comeback.
TIMELINE:
[0:00–0:02]
The haystack sits still, straw drifting down.
[0:02–0:04]
@Image1's head bursts out of the side of the haystack, helmet crooked, red plume bent, his face and beard covered in straw.
[0:04–0:07]
He spits out a mouthful of straw, blinks, and looks dazed toward the LEFT side of the frame where the blast came from.
[0:07–0:10]
He slowly raises one hand out of the straw and gives a shaky thumbs up toward the LEFT, a proud stubborn grin.
LOGIC RULES: His head and one arm come out of the haystack, the rest of him stays inside. He is unhurt. He never looks at the camera: his eyes stay on the prop or the other person.
SOUND: Rustling straw, a loud spit, wind. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No on-screen text, no logos, no watermarks, no timestamps. No cuts. No slow motion. No cartoon rendering. No blood, no injuries: anyone knocked over gets up unhurt.
Stable character appearance throughout. No morphing. No deformation.
```

### 03-xray

```text
@Image1 — exact appearance of Batyr Red, a real broad Kazakh warrior of about 30 with a short black beard: a pointed steel helmet with a tall red horsehair plume, rust-red quilted armour under a steel lamellar vest, a round leather shield on his back, a quiver, a recurve bow, tall leather boots.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Handheld by a traveller in the queue 3 metres behind the conveyor, the monitor and the officer and @Image1 all in frame, a tray edge in the bottom foreground.
ENVIRONMENT: A bright airport security checkpoint in Almaty. A grey X-ray conveyor machine with a large monitor screen facing the camera on top of it. A security officer in a dark uniform stands at the monitor.
CHARACTERS: @Image1 in his rust-red quilted coat and lamellar vest, without his helmet, stands at the end of the conveyor. His bow, quiver of arrows, round shield and helmet lie in grey plastic trays going into the machine.
MOOD: Random check.
TIMELINE:
[0:00–0:03]
The trays roll into the X-ray machine. On the large monitor, a black-and-white X-ray image appears showing the clear outline of a bow, a full quiver of arrows, a round shield and a pointed helmet.
[0:03–0:06]
The security officer stares at the monitor, then slowly turns his head to @Image1, eyebrows raised, completely speechless.
[0:06–0:10]
@Image1 shrugs with both palms up, totally innocent, looking at the officer.
LOGIC RULES: THE MONITOR SHOWS THE X-RAY OUTLINES OF THE BOW, ARROWS, SHIELD AND HELMET, CLEARLY VISIBLE. The officer's shocked stare is the payoff. He never looks at the camera: his eyes stay on the prop or the other person.
SOUND: Conveyor hum, one long beep, airport announcements. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No on-screen text, no logos, no watermarks, no timestamps. No cuts. No slow motion. No cartoon rendering. No blood, no injuries: anyone knocked over gets up unhurt.
Stable character appearance throughout. No morphing. No deformation.
```

### 04-gym

```text
@Image1 — exact appearance of Batyr Red, a real broad Kazakh warrior of about 30 with a short black beard: a pointed steel helmet with a tall red horsehair plume, rust-red quilted armour under a steel lamellar vest, a round leather shield on his back, a quiver, a recurve bow, tall leather boots.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Handheld by a gym friend 4 metres away, both men side-on in frame, a bench in the bottom foreground.
ENVIRONMENT: A modern gym in Almaty with big windows, snowy mountains outside, a mirror wall and dumbbell racks. A muscular gym guy in a tank top stands 2 metres to the RIGHT of @Image1 holding a small pink 5 kg dumbbell.
CHARACTERS: @Image1 in full armour, helmet with red plume, stands in profile facing RIGHT, his round leather shield hanging from his right hand by its handle.
MOOD: Arm day.
TIMELINE:
[0:00–0:02]
@Image1 curls the heavy shield up to his shoulder with one arm, slow and powerful, elbow pinned to his side.
[0:02–0:05]
He lowers it and curls it again. The gym guy next to him stops mid-rep with his tiny pink dumbbell and stares at the shield, mouth open.
[0:05–0:10]
The gym guy slowly looks down at his small pink dumbbell, then quietly puts it back on the rack and walks away, embarrassed.
LOGIC RULES: ONLY THE RIGHT FOREARM MOVES ON EACH CURL; THE SHIELD STAYS IN HIS RIGHT HAND. The gym guy's embarrassment is the payoff. He never looks at the camera: his eyes stay on the prop or the other person.
SOUND: Gym music faint, armour creaking, a dumbbell clinking on the rack. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No on-screen text, no logos, no watermarks, no timestamps. No cuts. No slow motion. No cartoon rendering. No blood, no injuries: anyone knocked over gets up unhurt.
Stable character appearance throughout. No morphing. No deformation.
```

### 05-drivethru

```text
@Image1 — exact appearance of Batyr Red, a real broad Kazakh warrior of about 30 with a short black beard: a pointed steel helmet with a tall red horsehair plume, rust-red quilted armour under a steel lamellar vest, a round leather shield on his back, a quiver, a recurve bow, tall leather boots.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld by a friend filming. Natural human camera shake, imperfect framing, small manual zooms. No stabilization, no robotic movement.
ENVIRONMENT: A fast-food drive-thru lane at night in Almaty, Kazakhstan, today, with snowy mountains on the horizon. No brand signs.
CHARACTERS: @Image1 riding a bay horse in the drive-thru lane behind a car.
MOOD: Dinner.
TIMELINE:
[0:00–0:10]
@Image1, already mounted, walks his horse up to the drive-thru window. A worker in a cap hands up a paper bag and a drink. He takes it and passes a fry down to the horse, which eats it. The car behind them waits with its headlights on.
LOGIC RULES: One horse standing calmly. No brand logos.
SOUND: Engine idling, a speaker crackle, the horse chewing. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No on-screen text, no logos, no watermarks, no timestamps. No cuts. No slow motion. No cartoon rendering. No blood, no injuries: anyone knocked over gets up unhurt.
Stable character appearance throughout. No morphing. No deformation.
```

### 06-taxi

```text
@Image1 — exact appearance of Batyr Red, a real broad Kazakh warrior of about 30 with a short black beard: a pointed steel helmet with a tall red horsehair plume, rust-red quilted armour under a steel lamellar vest, a round leather shield on his back, a quiver, a recurve bow, tall leather boots.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Handheld by a pedestrian on the opposite pavement 8 metres away, filming the car exactly side-on at wheel height so the gap above the rear tyre is clearly visible, a lamp post in the left foreground. Fixed position.
ENVIRONMENT: A busy avenue in Almaty on a grey day, snowy mountains behind. A tiny white hatchback taxi (Daewoo Matiz type, no logos) is parked at the curb, its LEFT side facing the camera, its rear left door open.
CHARACTERS: @Image1 in full armour, helmet with tall red plume, round shield on his back, stands on the pavement next to the open rear door. A taxi driver sits at the wheel.
MOOD: Big man, small car.
TIMELINE:
[0:00–0:03]
The car sits level and high on its wheels, a clear hand's-width gap between the top of the rear tyre and the wheel arch. @Image1 bends down and squeezes into the back seat head first, his plume folding flat against the door frame.
[0:03–0:06]
At the exact moment his full weight drops onto the back seat, the rear of the car sinks DOWN slowly and heavily: the gap above the rear tyre disappears, the rear bumper drops close to the road, and the nose of the car tilts UP so the front tyre gap grows.
[0:06–0:10]
The car stays sunk at the back and tilted nose-up. His helmet is pressed against the inside of the roof, the plume bent sideways against the rear side window. The driver slowly turns to look back at him.
LOGIC RULES: THE CAR SINKS AT THE BACK ONLY WHEN HE SITS, AND STAYS SUNK UNTIL THE END. Slow heavy sag, no bouncing. The car stays whole. Nobody looks at the camera.
SOUND: Traffic, armour scraping on the door frame, suspension groaning loudly. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No on-screen text, no logos, no watermarks, no timestamps. No cuts. No slow motion. No cartoon rendering. No blood, no injuries: anyone knocked over gets up unhurt.
Stable character appearance throughout. No morphing. No deformation.
```

### 07-berkut

```text
@Image1 — exact appearance of Batyr Blue, a real big Kazakh warrior of about 35 with a thick moustache: a pointed steel helmet with a white horsehair plume, dark-blue quilted armour under a chain-mail shirt, a wide belt, tall leather boots.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Handheld by a relative standing next to the yurt 5 metres away, the yurt's red patterned door frame in the left foreground. Side-on view so the eagle flies across the frame from left to right. A small reactive zoom when the eagle grabs the drone.
ENVIRONMENT: A yard in front of a white yurt on the steppe on a bright cold day. A small white quadcopter delivery drone with four spinning propellers hovers at head height 3 metres in front of @Image1, a flat white pizza box hanging under it from a short cord.
CHARACTERS: @Image1 stands side-on to the camera, his left arm raised and bent in a thick leather falconry glove. A golden eagle sits on the glove wearing a leather hood over its head.
MOOD: Old tech beats new tech.
TIMELINE:
[0:00–0:02]
The drone hovers, propellers buzzing, the pizza box swaying gently under it. @Image1 calmly pulls the leather hood off the eagle's head with his right hand.
[0:02–0:04]
The eagle looks at the drone, opens its wings and launches off the glove in one beat.
[0:04–0:07]
The eagle grabs the drone's body from above with both feet, wraps its wings around it, and carries it down to the grass 2 metres away. The propellers stop. The pizza box lands flat on the grass, still closed.
[0:07–0:10]
The eagle stands on top of the drone on the grass, wings half open, like on a caught hare. @Image1 walks over, picks up the pizza box and tucks it under his arm.
LOGIC RULES: ONE EAGLE, ONE DRONE, ONE PIZZA BOX. The eagle grabs the drone with its feet only, never touches the propellers' blades while spinning. The pizza box stays closed. Nobody is hurt. The eagle stays whole: two wings, two feet, one head.
SOUND: Drone buzzing, a wing beat, a plastic clack, the buzzing stopping, wind. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No on-screen text, no logos, no watermarks, no timestamps. No cuts. No slow motion. No cartoon rendering. No blood, no injuries: anyone knocked over gets up unhurt.
Stable character appearance throughout. No morphing. No deformation.
```

### 08-herd

```text
@Image1 — exact appearance of Batyr Red, a real broad Kazakh warrior of about 30 with a short black beard: a pointed steel helmet with a tall red horsehair plume, rust-red quilted armour under a steel lamellar vest, a round leather shield on his back, a quiver, a recurve bow, tall leather boots.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Handheld by a passenger who got out, standing on the road 8 metres BEHIND the car, filming over the car's rear toward the horses. Small natural shake, fixed position.
ENVIRONMENT: A straight empty asphalt road across the open Kazakh steppe at golden hour, yellow grass, low hills. 15 metres AHEAD of the car, a herd of six brown horses stands still across the road, blocking it.
CHARACTERS: A bright orange Italian-style supercar with no badges is stopped in the middle of the road, its FRONT facing AWAY from the camera toward the horses. @Image1 sits in the driver's seat; through the rear window you see his helmet and tall red plume bent against the roof.
MOOD: Traffic jam.
TIMELINE:
[0:00–0:04]
The supercar idles, facing the horses ahead. The six horses stand across the road in front of it, chewing grass, ignoring it. Exhaust shimmer rises from the twin pipes at the rear of the car, nearest the camera.
[0:04–0:07]
The car creeps forward one metre and stops. One horse in the middle lifts its head, looks at the car, and goes back to chewing.
[0:07–0:10]
The driver's arm in a red quilted sleeve comes out of the side window and waves at the horses. None of them moves.
LOGIC RULES: THE CAR FACES THE HORSES. THE HORSES ARE IN FRONT OF THE CAR, NEVER BEHIND IT. The camera sees the rear of the car. Six horses, standing still. No logos.
SOUND: Engine burbling, wind, a horse snorting. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No on-screen text, no logos, no watermarks, no timestamps. No cuts. No slow motion. No cartoon rendering. No blood, no injuries: anyone knocked over gets up unhurt.
Stable character appearance throughout. No morphing. No deformation.
```

### 09-whistle

```text
@Image1 — exact appearance of Batyr Red, a real broad Kazakh warrior of about 30 with a short black beard: a pointed steel helmet with a tall red horsehair plume, rust-red quilted armour under a steel lamellar vest, a round leather shield on his back, a quiver, a recurve bow, tall leather boots.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Handheld by a passenger standing on the road 6 metres behind and to the side of @Image1, filming past him toward the horses, the car's rear corner in the left foreground.
ENVIRONMENT: A straight asphalt road across the golden Kazakh steppe at sunset. A herd of six brown horses stands across the road, blocking a bright orange supercar with no badges stopped behind them.
CHARACTERS: @Image1 has stepped out of the supercar and stands on the road next to its open door, in three-quarter view, facing the horses ahead of him.
MOOD: Old school.
TIMELINE:
[0:00–0:02]
@Image1 looks at the horses, annoyed, then puts two fingers in his mouth.
[0:02–0:04]
He gives one sharp, loud whistle, cheeks puffed. Instantly every horse lifts its head, ears straight up, and looks at him.
[0:04–0:08]
The whole herd turns and trots off the road to both sides, clearing it completely.
[0:08–0:10]
@Image1 dusts off his hands, gets back into the supercar and shuts the door.
LOGIC RULES: THE HORSES REACT TO THE WHISTLE AT ONCE AND CLEAR THE ROAD. Six horses. The car stays still. He never looks at the camera: his eyes stay on the prop or the other person.
SOUND: Wind, a piercing whistle, hooves on asphalt, a car door slam. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No on-screen text, no logos, no watermarks, no timestamps. No cuts. No slow motion. No cartoon rendering. No blood, no injuries: anyone knocked over gets up unhurt.
Stable character appearance throughout. No morphing. No deformation.
```

### 10-driveoff

```text
@Image1 — exact appearance of Batyr Red, a real broad Kazakh warrior of about 30 with a short black beard: a pointed steel helmet with a tall red horsehair plume, rust-red quilted armour under a steel lamellar vest, a round leather shield on his back, a quiver, a recurve bow, tall leather boots.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Handheld by a friend standing on the road 5 metres behind the car, filming the car from the rear three-quarter, his head and plume visible, staying in place as the car drives away.
ENVIRONMENT: A straight empty asphalt road across the open Kazakh steppe at sunset, yellow grass, low hills, the road clear of horses.
CHARACTERS: @Image1 in full armour sits in the driver's seat of a bright orange Italian-style supercar with no badges and its roof open. His tall red helmet plume sticks up above the windscreen.
MOOD: Gone.
TIMELINE:
[0:00–0:02]
The supercar sits on the road. @Image1 grips the wheel, looks ahead with a cool proud face and puts on black sunglasses over his eyes under the helmet.
[0:02–0:04]
The engine roars, the rear tyres spin and smoke, and the car launches forward down the road.
[0:04–0:08]
The car speeds away along the straight road into the sunset, the red plume whipping in the wind, getting smaller.
[0:08–0:10]
The car is a tiny orange dot on the horizon, a trail of dust behind it.
LOGIC RULES: THE CAR DRIVES AWAY FROM THE CAMERA DOWN THE ROAD. One car. Sunglasses stay on. The roof is open so his helmet and plume are visible. No logos.
SOUND: A huge engine roar, tyre screech, the engine fading into the distance, wind. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No on-screen text, no logos, no watermarks, no timestamps. No cuts. No slow motion. No cartoon rendering. No blood, no injuries: anyone knocked over gets up unhurt.
Stable character appearance throughout. No morphing. No deformation.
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
