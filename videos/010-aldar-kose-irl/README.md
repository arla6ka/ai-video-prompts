# 010 · Aldar Kose IRL

Aldar Kose, the Kazakh folk trickster, as a 3D cartoon standing in a real yurt camp and a real bazaar, running modern hustles on a rich bai: empty jars sold as mountain air, a hen passed off as an eagle, apricot AirPods, a QR code on a sheep, then a coat swap that goes wrong. Nine 10-second shots, filmed like early-2000s camcorder home video.

## How it was made

1. **Character sheets.** Aldar, the bai and his wife are 3D cartoon designs. Each sheet is made with `Nano Banana Pro` (`gemini-3-pro-image-preview`) from the sheet prompt below plus reference stills of the same characters from an existing 3D cartoon of Aldar Kose, which are not in this repo. The prompt tells the model to keep the design exactly and not to turn him into a real person. Output: front and side view on grey, 16:9.
2. **Video.** Give the sheet to `MAGI-2` reference-to-video on fal (`sand-ai/magi-2/reference-to-video`) as `@Image1` (and `@Image2`) with the scene prompt. 10 s, 4:3, 30 FPS.
3. **Edit.** 14 cuts, about 33 seconds. Calm beats: one or two per gag, setup then payoff. The song runs from the first frame and plays once. Song: predayed, "mr popular".

| Shot | Gag | Characters | Video model | Prompt |
|-|-|-|-|-|
| 1 | Jar of mountain air | Aldar, bai | MAGI-2 | [scenes/01-air.txt](scenes/01-air.txt) |
| 2 | Hen in an eagle hood | Aldar | MAGI-2 | [scenes/02-eagle-booth.txt](scenes/02-eagle-booth.txt) |
| 3 | Apricot AirPods | Aldar, bai | MAGI-2 | [scenes/03-airpods.txt](scenes/03-airpods.txt) |
| 4 | QR code on a sheep | Aldar, bai | MAGI-2 | [scenes/04-qr.txt](scenes/04-qr.txt) |
| 5 | Freezing in a holey coat | Aldar, bai | MAGI-2 | [scenes/05-cold.txt](scenes/05-cold.txt) |
| 6 | Coat swap | Aldar, bai | MAGI-2 | [scenes/06-swap.txt](scenes/06-swap.txt) |
| 7 | Bai in the holey coat | Bai | MAGI-2 | [scenes/07-snow.txt](scenes/07-snow.txt) |
| 8 | Empty hitching rail | Bai, wife | MAGI-2 | [scenes/08-empty.txt](scenes/08-empty.txt) |
| 9 | Selfie-stick getaway | Aldar | MAGI-2 | [scenes/09-ride.txt](scenes/09-ride.txt) |

Tips that made the difference:
- Say the character is a stylized 3D cartoon standing in the real world with real light, real shadows and real weight, and that everything else is real live-action footage. Without that line the model turns the whole frame into a cartoon.
- Name who is filming and where they stand, then give the payoff its own beat and say it has to be big and clear (the bai's blissful face over the empty jar).
- Put the trick in a LOGIC RULES line in caps (THE JARS ARE EMPTY, one jar opened). It stops the model from adding props or repeating the gag.
- Gags that read at a glance beat clever ones: a holey coat with snow blowing through, a green tick on a phone, a horse gone from the rail.

## Scene prompts

### 01-air

```text
@Image1 — exact appearance of Aldar Kose from the reference sheet: a short stylized 3D animated cartoon boy, big round head, one black spiky tuft of hair on top, huge toothy grin, rust-orange patched quilted shapan with a dark sash and white undersleeves, dark trousers, grey boots. Keep his exact cartoon design, about 1.40 m tall, as a solid physical figure in the real world.
@Image2 — exact appearance of the bai from the reference sheet: a big stylized 3D animated cartoon man with a huge round belly, blue embroidered skullcap, long navy robe with gold trim over a red shirt, wide studded belt. Keep his exact cartoon design as a solid physical figure in the real world.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Handheld by a shopper standing 3 metres away at the side of the table, both characters side-on in frame, the table edge in the bottom foreground. Small reactive zoom on the bai's blissful face.
ENVIRONMENT: A real Kazakh yurt camp in a green mountain valley on a cold bright day with patches of snow, white yurts with red patterned bands, a wooden hitching rail, a few sheep, a grey horse.
CHARACTERS: @Image1 stands behind a small folding table covered with a red patterned rug. On the table stand six empty clear glass jars with metal lids, each with a plain paper label with a drawn mountain. @Image2 stands in front of the table facing him, side-on to the camera.
MOOD: Premium product.
TIMELINE:
[0:00–0:03]
@Image1 holds up one empty sealed glass jar proudly with both hands, presenting it like a precious jewel. @Image2 squints at it, curious.
[0:03–0:05]
@Image2 hands @Image1 a thick stack of banknotes. @Image1 hands over the jar.
[0:05–0:08]
@Image2 unscrews the lid, holds the open empty jar under his nose and takes a long, deep sniff. His eyes close and his face melts into pure bliss, chin lifted, a big satisfied smile.
[0:08–0:10]
Next to him, @Image1 quickly counts the banknotes with a wide greedy grin, glancing at the bai.
LOGIC RULES: THE JARS ARE EMPTY: THERE IS ONLY AIR INSIDE. The bai's blissful face is the payoff and must be big and clear. One jar opened.
SOUND: Wind, a lid unscrewing, a long loud sniff, a happy sigh, banknotes flicking. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No on-screen text, no logos, no watermarks, no timestamps. No cuts. No slow motion. The @Image characters are stylized 3D animated cartoon characters exactly as in their reference sheets, standing in the real world with real light, real shadows and real weight. Everything else is real live-action footage. No blood, no injuries: anyone knocked over gets up unhurt.
Stable character appearance throughout. No morphing. No deformation.
```

### 02-eagle-booth

```text
@Image1 — exact appearance of Aldar Kose from the reference sheet: a short stylized 3D animated cartoon boy, big round head, one black spiky tuft of hair on top, huge toothy grin, rust-orange patched quilted shapan with a dark sash and white undersleeves, dark trousers, grey boots. Keep his exact cartoon design, about 1.40 m tall, as a solid physical figure in the real world.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Handheld by a third tourist standing 3 metres away behind the tourist couple, their shoulders visible in the bottom foreground. Small reactive zoom on the hen when the hood comes off.
ENVIRONMENT: A tourist viewpoint above a green mountain valley with yurts below. A hand-painted blank wooden board on an easel. Two European tourists, a man and a woman in bright puffer jackets, stand in front of @Image1.
CHARACTERS: @Image1 holds out his right forearm wrapped in a thick leather falconry glove. On the glove sits a big brown hen with a small hood made of brown felt over her head and two long eagle feathers tied to her back with string.
MOOD: Authentic nomad experience, very affordable.
TIMELINE:
[0:00–0:03]
The tourist man takes a photo of the hen on the glove with a modern black touchscreen smartphone, like a new iPhone, held up in landscape. The tourist woman smiles and hands @Image1 a banknote. He pockets it with his left hand, grinning.
[0:03–0:06]
@Image1 pulls the felt hood off. Under it is a normal hen's head with a red comb. The hen looks around and clucks.
[0:06–0:10]
The hen flaps clumsily off the glove and runs away across the grass, the two tied feathers bouncing on her back. The tourists stare. @Image1 keeps grinning and holds his empty glove up like nothing happened.
LOGIC RULES: IT IS A HEN, NOT AN EAGLE. THE TOURIST'S PHONE IS A MODERN TOUCHSCREEN SMARTPHONE, NEVER A BUTTON PHONE. One hen. The two feathers stay tied on her back. The hen runs on the ground, it does not fly high. The hood comes off once.
SOUND: Wind, a camera shutter click, a loud cluck, flapping, the tourists' small surprised gasp. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No on-screen text, no logos, no watermarks, no timestamps. No cuts. No slow motion. The @Image characters are stylized 3D animated cartoon characters exactly as in their reference sheets, standing in the real world with real light, real shadows and real weight. Everything else is real live-action footage. No blood, no injuries: anyone knocked over gets up unhurt.
Stable character appearance throughout. No morphing. No deformation.
```

### 03-airpods

```text
@Image1 — exact appearance of Aldar Kose from the reference sheet: a short stylized 3D animated cartoon boy, big round head, one black spiky tuft of hair on top, huge toothy grin, rust-orange patched quilted shapan with a dark sash and white undersleeves, dark trousers, grey boots. Keep his exact cartoon design, about 1.40 m tall, as a solid physical figure in the real world.
@Image2 — exact appearance of the bai from the reference sheet: a big stylized 3D animated cartoon man with a huge round belly, blue embroidered skullcap, long navy robe with gold trim over a red shirt, wide studded belt. Keep his exact cartoon design as a solid physical figure in the real world.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Handheld by a shopper 3 metres away, both characters side-on, medium shot, a tray of apricots in the bottom foreground. Small push-in on the bai vibing.
ENVIRONMENT: A busy Almaty green bazaar with hanging carpets and huge piles of dried apricots on trays.
CHARACTERS: @Image1 stands in front of @Image2, holding open a small white plastic earphone case. Inside lie two dried apricots.
MOOD: Premium sound.
TIMELINE:
[0:00–0:02]
@Image1 presents the open case proudly. @Image2 peers in, curious.
[0:02–0:04]
@Image2 takes the two dried apricots and pushes one into each of his ears.
[0:04–0:08]
@Image2 closes his eyes and starts nodding his head to an imaginary beat, then sways his shoulders and snaps his fingers, totally vibing, a blissful smile.
[0:08–0:10]
@Image1 holds out his open palm for payment and @Image2, still dancing with his eyes closed, slaps a banknote into it.
LOGIC RULES: ONE APRICOT IN EACH OF THE BAI'S EARS, STAYING THERE. No real earphones. He is HAPPY and vibing, not angry. No music plays. Nobody looks at the camera.
SOUND: Bazaar noise, finger snaps, a happy hum. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No on-screen text, no logos, no watermarks, no timestamps. No cuts. No slow motion. The @Image characters are stylized 3D animated cartoon characters exactly as in their reference sheets, standing in the real world with real light, real shadows and real weight. Everything else is real live-action footage. No blood, no injuries: anyone knocked over gets up unhurt.
Stable character appearance throughout. No morphing. No deformation.
```

### 04-qr

```text
@Image1 — exact appearance of Aldar Kose from the reference sheet: a short stylized 3D animated cartoon boy, big round head, one black spiky tuft of hair on top, huge toothy grin, rust-orange patched quilted shapan with a dark sash and white undersleeves, dark trousers, grey boots. Keep his exact cartoon design, about 1.40 m tall, as a solid physical figure in the real world.
@Image2 — exact appearance of the bai from the reference sheet: a big stylized 3D animated cartoon man with a huge round belly, blue embroidered skullcap, long navy robe with gold trim over a red shirt, wide studded belt. Keep his exact cartoon design as a solid physical figure in the real world.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Handheld by a villager 3 metres away, all three side-on in a medium shot, the sheep in the middle, a fence post in the left foreground.
ENVIRONMENT: A real Kazakh yurt camp in a green mountain valley on a cold bright day with patches of snow, white yurts with red patterned bands, a wooden hitching rail, a few sheep.
CHARACTERS: @Image1 stands on the LEFT holding a fat white sheep by a rope; a white card printed with one big black-and-white QR code hangs on the sheep's side. @Image2 stands on the RIGHT in clear profile facing the sheep, holding a modern black touchscreen smartphone.
MOOD: Payment accepted.
TIMELINE:
[0:00–0:03]
@Image2 bends down and holds his smartphone over the QR card on the sheep, concentrating, tongue poking out.
[0:03–0:05]
The phone beeps and its screen turns white with a big green tick. @Image2 straightens up, looks at the screen and nods, very satisfied, then pats the sheep proudly.
[0:05–0:08]
The sheep turns its head and bleats loudly right in @Image2's face. @Image2 flinches back, offended.
[0:08–0:10]
@Image1 bows politely like a shop assistant, a big smug grin.
LOGIC RULES: THE QR CARD IS VISIBLE THE WHOLE TIME. THE PHONE IS A MODERN SMARTPHONE. The bai's face is clearly visible in profile. Nobody looks at the camera.
SOUND: A phone beep, a loud sheep bleat, wind. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No on-screen text, no logos, no watermarks, no timestamps. No cuts. No slow motion. The @Image characters are stylized 3D animated cartoon characters exactly as in their reference sheets, standing in the real world with real light, real shadows and real weight. Everything else is real live-action footage. No blood, no injuries: anyone knocked over gets up unhurt.
Stable character appearance throughout. No morphing. No deformation.
```

### 05-cold

```text
@Image1 — exact appearance of Aldar Kose from the reference sheet: a short stylized 3D animated cartoon boy, big round head, one black spiky tuft of hair on top, huge toothy grin, rust-orange patched quilted shapan with a dark sash and white undersleeves, dark trousers, grey boots. Keep his exact cartoon design, about 1.40 m tall, as a solid physical figure in the real world.
@Image2 — exact appearance of the bai from the reference sheet: a big stylized 3D animated cartoon man with a huge round belly, blue embroidered skullcap, long navy robe with gold trim over a red shirt, wide studded belt. Keep his exact cartoon design as a solid physical figure in the real world.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Handheld by a friend standing 3 metres in front of @Image1, medium shot from the knees up, the bai visible behind him. A slow push-in on @Image1's face for the grin.
ENVIRONMENT: A real Kazakh yurt camp in a green mountain valley on a cold bright day with patches of snow, white yurts with red patterned bands, a wooden hitching rail, a few sheep, a grey horse. Light snow is falling.
CHARACTERS: @Image1 stands in the foreground on the LEFT, facing the camera, in his patched quilted shapan full of small holes. @Image2 stands 6 metres behind him on the RIGHT, warm in a huge thick brown fur coat, sipping tea from a bowl.
MOOD: Freezing, then a plan.
TIMELINE:
[0:00–0:03]
A strong gust of wind hits @Image1. Snowflakes blow straight in through the holes of his shapan, little puffs of snow come out the other side. His black tuft of hair whips sideways.
[0:03–0:06]
He hugs himself and shivers violently, teeth chattering, knees knocking, face scrunched up in misery.
[0:06–0:08]
He stops shivering. His eyes slowly slide to the side toward @Image2 and the fur coat behind him.
[0:08–0:10]
A slow, sly scheming grin spreads across his face. He rubs his hands together.
LOGIC RULES: THE BIG EMOTION CHANGE MUST BE CLEAR: MISERABLE SHIVERING, THEN A SLY SCHEMING GRIN. Snow goes through the holes. The bai stays calm in the background and never notices.
SOUND: Howling wind, teeth chattering, a slow sneaky hum. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No on-screen text, no logos, no watermarks, no timestamps. No cuts. No slow motion. The @Image characters are stylized 3D animated cartoon characters exactly as in their reference sheets, standing in the real world with real light, real shadows and real weight. Everything else is real live-action footage. No blood, no injuries: anyone knocked over gets up unhurt.
Stable character appearance throughout. No morphing. No deformation.
```

### 06-swap

```text
@Image1 — exact appearance of Aldar Kose from the reference sheet: a short stylized 3D animated cartoon boy, big round head, one black spiky tuft of hair on top, huge toothy grin, rust-orange patched quilted shapan with a dark sash and white undersleeves, dark trousers, grey boots. Keep his exact cartoon design, about 1.40 m tall, as a solid physical figure in the real world.
@Image2 — exact appearance of the bai from the reference sheet: a big stylized 3D animated cartoon man with a huge round belly, blue embroidered skullcap, long navy robe with gold trim over a red shirt, wide studded belt. Keep his exact cartoon design as a solid physical figure in the real world.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld by a friend filming. Natural human camera shake, imperfect framing, small manual zooms. No stabilization, no robotic movement.
ENVIRONMENT: A real Kazakh yurt camp in a green mountain valley on a cold bright day with patches of snow, white yurts with red patterned bands, a wooden hitching rail, a few sheep, a grey horse.
CHARACTERS: @Image1 and @Image2 face each other in front of a yurt. @Image2 wears a huge brown fur coat.
MOOD: The deal.
TIMELINE:
[0:00–0:04]
@Image2 takes off his big fur coat and hands it over. @Image1 takes off his patched holey shapan and holds it out like a precious robe.
[0:04–0:10]
They swap. @Image1 wraps himself in the warm fur coat and sighs happily. @Image2 puts on the patched shapan and stands proudly with his chest out, belly forward, adjusting the collar.
LOGIC RULES: Exactly two coats, swapped once. The patched shapan keeps its holes.
SOUND: Wind, fabric rustling, a satisfied sigh. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No on-screen text, no logos, no watermarks, no timestamps. No cuts. No slow motion. The @Image characters are stylized 3D animated cartoon characters exactly as in their reference sheets, standing in the real world with real light, real shadows and real weight. Everything else is real live-action footage. No blood, no injuries: anyone knocked over gets up unhurt.
Stable character appearance throughout. No morphing. No deformation.
```

### 07-snow

```text
@Image1 — exact appearance of the bai from the reference sheet: a big stylized 3D animated cartoon man with a huge round belly, blue embroidered skullcap, long navy robe with gold trim over a red shirt, wide studded belt. Keep his exact cartoon design as a solid physical figure in the real world.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld by a friend filming. Natural human camera shake, imperfect framing, small manual zooms. No stabilization, no robotic movement.
ENVIRONMENT: A real Kazakh yurt camp in a green mountain valley on a cold bright day with patches of snow, white yurts with red patterned bands, a wooden hitching rail, a few sheep, a grey horse. Heavy snow is falling.
CHARACTERS: @Image1 stands alone outside the yurt wearing a patched rust-orange shapan full of holes.
MOOD: Regret.
TIMELINE:
[0:00–0:04]
@Image1 stands proudly in the snowfall, chest out.
[0:04–0:10]
Snow blows in through the holes in the sleeves and back. His proud face slowly falls. He starts shivering, hugs himself, and looks around for someone.
LOGIC RULES: He is wearing the holey shapan, not a fur coat. Gentle comedy only.
SOUND: Wind, falling snow, his teeth chattering. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No on-screen text, no logos, no watermarks, no timestamps. No cuts. No slow motion. The @Image characters are stylized 3D animated cartoon characters exactly as in their reference sheets, standing in the real world with real light, real shadows and real weight. Everything else is real live-action footage. No blood, no injuries: anyone knocked over gets up unhurt.
Stable character appearance throughout. No morphing. No deformation.
```

### 08-empty

```text
@Image1 — exact appearance of the bai from the reference sheet: a big stylized 3D animated cartoon man with a huge round belly, blue embroidered skullcap, long navy robe with gold trim over a red shirt, wide studded belt. Keep his exact cartoon design as a solid physical figure in the real world.
@Image2 — exact appearance of the bai's wife from the reference sheet: a stout stylized 3D animated cartoon woman with a white embroidered headdress and a green velvet dress with gold patterns and white fur trim. Keep her exact cartoon design as a solid physical figure in the real world.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Handheld by a neighbour 5 metres away, both characters full body, the empty rail in the middle. Small reactive zoom on the bai's shocked face.
ENVIRONMENT: A real Kazakh yurt camp in a green mountain valley on a cold bright day with patches of snow, white yurts with red patterned bands, an EMPTY wooden hitching rail, a few sheep.
CHARACTERS: @Image1, wearing @Image1's old small patched orange quilted shapan full of holes, much too small for him, his big belly in a red shirt bulging out of it, NOT his navy robe, and @Image2 step out of a yurt door on the LEFT and walk to the empty hitching rail in the middle of the frame.
MOOD: Robbed.
TIMELINE:
[0:00–0:02]
@Image1 shivers in the tiny holey coat, walks to the rail and stops dead, staring at the EMPTY rail where his horse was.
[0:02–0:04]
His jaw drops, eyes huge, both hands slap onto his cheeks in total shock.
[0:04–0:07]
He rips the blue skullcap off his bald head, throws it on the ground and stomps on it, belly bouncing out of the tiny coat.
[0:07–0:10]
@Image2 turns her head and glares at him, arms crossed, then shakes her head and walks back into the yurt.
LOGIC RULES: THE BAI WEARS THE TINY TORN ORANGE COAT THE WHOLE TIME, NEVER THE NAVY ROBE. The rail stays empty. No horse anywhere. Nobody looks at the camera.
SOUND: Wind, a loud gasp, muffled angry shouting, two stomps. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No on-screen text, no logos, no watermarks, no timestamps. No cuts. No slow motion. The @Image characters are stylized 3D animated cartoon characters exactly as in their reference sheets, standing in the real world with real light, real shadows and real weight. Everything else is real live-action footage. No blood, no injuries: anyone knocked over gets up unhurt.
Stable character appearance throughout. No morphing. No deformation.
```

### 09-ride

```text
@Image1 — exact appearance of Aldar Kose from the reference sheet: a short stylized 3D animated cartoon boy, big round head, one black spiky tuft of hair on top, huge toothy grin, rust-orange patched quilted shapan with a dark sash and white undersleeves, dark trousers, grey boots. Keep his exact cartoon design, about 1.40 m tall, as a solid physical figure in the real world.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Handheld by a villager standing by the path 4 metres away, a fence post in the left foreground, small pan following the horse.
ENVIRONMENT: A real Kazakh yurt camp in a green mountain valley on a cold bright day with patches of snow, white yurts with red patterned bands, a wooden hitching rail, a few sheep. A grey horse with a fancy embroidered saddle and a gold-trimmed blue saddle blanket.
CHARACTERS: @Image1, wearing a huge thick brown fur coat far too big for him, sits on the grey horse riding away from the yurt camp at a calm walk.
MOOD: Getaway.
TIMELINE:
[0:00–0:04]
@Image1 rides the grey horse past the camera at a walk, sitting proudly in the huge fur coat, the sleeves hanging past his hands.
[0:04–0:07]
He takes out a smartphone on a selfie stick, holds it up and grins into the phone screen, making a peace sign.
[0:07–0:10]
He turns and gives one cheeky wink straight at the camera, then rides on toward the valley.
LOGIC RULES: One horse, one rider. No backpack. The fur coat is huge on him. The wink to camera happens once, at the end only.
SOUND: Hooves on grass, wind, a happy whistle. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No on-screen text, no logos, no watermarks, no timestamps. No cuts. No slow motion. The @Image characters are stylized 3D animated cartoon characters exactly as in their reference sheets, standing in the real world with real light, real shadows and real weight. Everything else is real live-action footage. No blood, no injuries: anyone knocked over gets up unhurt.
Stable character appearance throughout. No morphing. No deformation.
```

## Character sheet prompts

### aldar

```text
Character reference sheet. Keep this exact animated character design from the reference image exactly as it is: same stylized 3D cartoon proportions, face, hair, clothes and colours, as a physical figure with real texture and soft real light. Two views side by side on a plain light grey studio background: full body front view and full body side view. One consistent character. Do not redesign, do not make him a real human. No text. The character is the smiling boy in the centre front: Aldar Kose, big round head, black spiky tuft of hair on top, huge grin, rust-orange patched quilted shapan with a dark sash and white undersleeves, dark trousers.
```

### bai

```text
Character reference sheet. Keep this exact animated character design from the reference image exactly as it is: same stylized 3D cartoon proportions, face, hair, clothes and colours, as a physical figure with real texture and soft real light. Two views side by side on a plain light grey studio background: full body front view and full body side view. One consistent character. Do not redesign, do not make him a real human. No text. The character is the large man on the left: the bai, huge belly, blue embroidered skullcap, long navy robe with gold trim over a red shirt, wide belt.
```

### bai-wife

```text
Character reference sheet. Keep this exact animated character design from the reference image exactly as it is: same stylized 3D cartoon proportions, face, hair, clothes and colours, as a physical figure with real texture and soft real light. Two views side by side on a plain light grey studio background: full body front view and full body side view. One consistent character. Do not redesign, do not make him a real human. No text. The character is the stout woman in the white headdress and green velvet dress.
```
