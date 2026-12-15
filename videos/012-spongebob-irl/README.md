# 012 · SpongeBob IRL

SpongeBob characters as cartoons in the real world, each stuck in an ordinary place: Mr. Krabs at an ATM in the wind, Sandy kicking a punching bag across a gym, Plankton trapped under a plastic cup in a kitchen, Patrick under a park boulder, Squidward at his office keyboard on a Monday. Five 10-second shots, filmed like early-2000s camcorder home video.

## How it was made

1. **Character sheets.** One sheet per character, made with `Nano Banana Pro` (`gemini-3-pro-image-preview`) from text only, no input image. The prompt asks for a stylized 3D animated render faithful to the original design, on grey, 16:9. The characters stay cartoons in the real world, one per scene as `@Image1`.
2. **Video.** Give the sheet to `MAGI-2` reference-to-video on fal (`sand-ai/magi-2/reference-to-video`) as `@Image1` (and `@Image2`) with the scene prompt. 10 s, 4:3, 30 FPS.
3. **Edit.** 8 cuts, about 26 seconds. Calm beats: one or two per gag, setup then payoff. The song runs from the first frame and plays once. Song: EsDeeKid, "Rottweiler".

| Shot | Gag | Characters | Video model | Prompt |
|-|-|-|-|-|
| 1 | Mr. Krabs and the loose dollar | Mr. Krabs | MAGI-2 | [scenes/01-atm.txt](scenes/01-atm.txt) |
| 2 | Sandy's spinning kick | Sandy | MAGI-2 | [scenes/02-karate.txt](scenes/02-karate.txt) |
| 3 | Plankton under the cup | Plankton | MAGI-2 | [scenes/03-cup.txt](scenes/03-cup.txt) |
| 4 | Patrick under the rock | Patrick | MAGI-2 | [scenes/04-rock.txt](scenes/04-rock.txt) |
| 5 | Squidward on a Monday | Squidward | MAGI-2 | [scenes/05-office.txt](scenes/05-office.txt) |

Tips that made the difference:
- One character per scene is enough. Each shot has one cartoon figure, a real place and one real person reacting.
- Give every character a real height (Krabs 1.1 m, Sandy 1.2 m, Patrick 1.3 m, Plankton about 5 cm) so the people around them look the right size.
- End on a small human reaction: a cook who puts a cup over Plankton and keeps making burgers, a ranger who lowers the rock back down.
- The crash zoom is written into the prompt (the camera makes an abrupt zoom onto the rock). The model does the zoom itself.

## Scene prompts

### 01-atm

```text
@Image1 — exact appearance of Mr. Krabs from the reference sheet: a red crab with eyes on tall stalks, big claws, a blue shirt and a belt. Preserve the exact character design throughout the entire video, as a physically real cartoon figure in the real world. He is 1.1 metres tall. Keep the exact stylized 3D animated cartoon design from the sheet, as a solid physical figure with real light, real shadows and real weight; everything else is real live-action footage.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A real city street ATM in a wall on a windy afternoon, people walking past.
CHARACTERS: @Image1 stands at the ATM taking out a thick stack of cash.
MOOD: Money is everything.
TIMELINE:
[0:00–0:03]
The camera films from across the pavement. @Image1 takes the cash, hugs it to his chest and kisses it.
[0:03–0:06]
A gust of wind blows one single dollar bill out of his claw. It flutters down the pavement. He sprints after it on his little legs, claws snapping.
[0:06–0:10]
He dives flat on the pavement and traps the bill under a claw. The camera makes an abrupt zoom onto him kissing the bill. A passer-by steps around him.
LOGIC RULES: Only one bill blows away. He holds the rest the whole time.
SOUND: Wind, street noise, claws clacking, a thud. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks.
Stable character appearance throughout. No morphing. No deformation.
```

### 02-karate

```text
@Image1 — exact appearance of Sandy Cheeks from the reference sheet: a brown squirrel in a white air suit with a clear round glass helmet with a pink flower. Preserve the exact character design throughout the entire video, as a physically real cartoon figure in the real world. She is 1.2 metres tall. Keep the exact stylized 3D animated cartoon design from the sheet, as a solid physical figure with real light, real shadows and real weight; everything else is real live-action footage.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A real gym with a row of heavy punching bags on chains, two big gym bros boxing a bag.
CHARACTERS: @Image1 walks up to the free punching bag next to the gym bros.
MOOD: Size doesn't matter.
TIMELINE:
[0:00–0:03]
The camera films from a bench 4 metres away. The gym bros hit their bag hard and smirk at @Image1.
[0:03–0:06]
@Image1 does a spinning karate kick: the heavy bag snaps off its chain and flies across the gym onto a mat.
[0:06–0:10]
The camera whip-pans to the gym bros frozen with their gloves up, then back to @Image1 bowing politely. The camera makes an abrupt zoom onto the bros' faces.
LOGIC RULES: One bag flies off. Nobody is hit.
SOUND: Gloves thumping, a huge thud, a chain rattle. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks.
Stable character appearance throughout. No morphing. No deformation.
```

### 03-cup

```text
@Image1 — exact appearance of Plankton from the reference sheet: a tiny green one-eyed copepod with antennae and a big red eye. Preserve the exact character design throughout the entire video, as a physically real cartoon figure in the real world. He is only 5 centimetres tall. Keep the exact stylized 3D animated cartoon design from the sheet, as a solid physical figure with real light, real shadows and real weight; everything else is real live-action footage.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A real fast-food restaurant kitchen, stainless counters, a cook in a paper hat assembling burgers.
CHARACTERS: @Image1 sneaks along the steel counter toward a jar labelled with nothing, carrying a tiny bag.
MOOD: The secret formula heist.
TIMELINE:
[0:00–0:03]
The camera films from the end of the counter, low. @Image1 tiptoes along the counter, looking left and right.
[0:03–0:06]
The camera makes an abrupt zoom onto him as he reaches the jar. The cook glances down, sees him.
[0:06–0:10]
Without a word the cook places an upside-down clear plastic cup over @Image1, trapping him, and keeps making burgers. @Image1 shakes his tiny fist and bangs on the cup.
LOGIC RULES: One cup. He is tiny the whole time. No text anywhere.
SOUND: Fryer bubbling, a grill sizzle, a tiny tapping on plastic. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks.
Stable character appearance throughout. No morphing. No deformation.
```

### 04-rock

```text
@Image1 — exact appearance of Patrick from the reference sheet: a chubby pink starfish in green flower-print shorts. Preserve the exact character design throughout the entire video, as a physically real cartoon figure in the real world. He is 1.3 metres tall. Keep the exact stylized 3D animated cartoon design from the sheet, as a solid physical figure with real light, real shadows and real weight; everything else is real live-action footage.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A real green city park on a sunny day, a big flat grey boulder on the grass, a park ranger in a khaki uniform walking past.
CHARACTERS: @Image1 is hidden under the boulder; only the edge of the rock is visible.
MOOD: Home sweet home.
TIMELINE:
[0:00–0:03]
The camera films from the path 5 metres away. The ranger stops at the boulder, bends and lifts one edge of it with both hands.
[0:03–0:06]
@Image1 lies underneath, wakes up, looks up at the ranger and waves a little hello.
[0:06–0:10]
The ranger stares for a second, then slowly lowers the rock back down over him and walks away. The camera makes an abrupt zoom onto the rock.
LOGIC RULES: One rock. Patrick is not crushed: the rock rests on the ground over his hollow.
SOUND: Birds, a grunt, a rock thud. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no logos, no watermarks.
Stable character appearance throughout. No morphing. No deformation.
```

### 05-office

```text
@Image1 — exact appearance of Squidward from the reference sheet: a tall pale teal-grey octopus with a big droopy nose, bored half-closed eyes, a brown short-sleeved shirt, about 1.7 m tall. Keep the exact cartoon design as a solid physical figure in the real world, with real light, real shadows and real weight.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Handheld by a coworker 3 metres away, side-on, clear view of the desk.
ENVIRONMENT: A real grey open-plan office with cubicles and a window to a sunny park.
CHARACTERS: @Image1 sits at his cubicle desk at a keyboard, bored.
MOOD: Monday.
TIMELINE:
[0:00–0:04]
@Image1 types slowly, eyes half closed. Loud happy laughter from outside the window.
[0:04–0:06]
He turns his head, looks out at the window, then turns back.
[0:06–0:10]
He slams his face down onto the keyboard in one fast motion, keys jumping, and stays there.
LOGIC RULES: Nothing on the desk except the keyboard and a monitor. His head keeps its shape. Nobody ever looks at the camera.
SOUND: Keyboard clicks, laughter, a loud keyboard smash. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No on-screen text, no logos, no watermarks, no timestamps. No cuts. No slow motion. The @Image characters are stylized 3D animated cartoon characters exactly as in their reference sheets, standing in the real world with real light, real shadows and real weight. Everything else is real live-action footage. No blood, no injuries: anyone knocked over gets up unhurt.
Stable character appearance throughout. No morphing. No deformation.
```

## Character sheet prompts

### mr-krabs

```text
Mr. Krabs from SpongeBob: a red crab with eyes on stalks, big claws, a blue shirt and a belt. Stylized 3D animated feature-film render, faithful to the original design. Character reference sheet on a plain light grey background: front, side, back and a face close-up. No text, no logos.
```

### sandy

```text
Sandy Cheeks from SpongeBob: a brown squirrel in a white air suit with a clear round glass helmet with a pink flower on top, purple bikini visible under. Stylized 3D animated feature-film render, faithful to the original design. Character reference sheet on a plain light grey background: front, side, back and a face close-up. No text, no logos.
```

### plankton

```text
Plankton from SpongeBob: a tiny green single-eyed copepod with antennae and a big red eye, frowning, about 5 cm tall. Stylized 3D animated feature-film render, faithful to the original design. Character reference sheet on a plain light grey background: front, side, back and a face close-up. No text, no logos.
```

### patrick

```text
Patrick Star, the chubby pink starfish with green and purple flower-print shorts, small eyes and thick eyebrows. Character reference sheet on a plain light grey background: the same character shown full body from the front, from the side and from the back, plus one close-up of the face. Stylized 3D animated feature-film render, faithful to the original design, soft studio light, no text, no logos.
```

### squidward

```text
Squidward Tentacles, the tall pale teal-grey octopus with a big droopy nose, half-closed bored eyes, brown short-sleeved shirt, six legs. Character reference sheet on a plain light grey background: the same character shown full body from the front, from the side and from the back, plus one close-up of the face. Stylized 3D animated feature-film render, faithful to the original design, soft studio light, no text, no logos.
```

---

Fan-made. SpongeBob SquarePants is a trademark of Paramount / Nickelodeon. Not affiliated.
