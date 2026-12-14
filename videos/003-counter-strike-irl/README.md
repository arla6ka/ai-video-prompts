# 003 · Counter-Strike IRL

Counter-Strike skins as real objects in ordinary places, filmed like early-2000s camcorder home video. Four 10-second shots, cut together into one reel.

## How it was made

1. **Real items.** Each skin is turned into a photo of a real collector's replica with `gpt-image-2` image edit, using the game image as the input and the prompt under "Reference image prompts". That photo goes to the video model as `@Image1`. The case-opening strip in the first scene is a plain game screenshot (reference image).
2. **Video.** Give the real item photo to `MAGI-2` reference-to-video on fal (`sand-ai/magi-2/reference-to-video`) as `@Image1` with the scene prompt. 10 s, 4:3, 30 FPS.
3. **Edit.** Cut short beats (mostly 1 to 3 seconds) from each clip and keep the music running from the first frame.

| Shot | Item | Video model | Prompt |
|-|-|-|-|
| 1 | Weapon case | MAGI-2 | [scenes/01-case.txt](scenes/01-case.txt) |
| 2 | AWP Dragon Lore | MAGI-2 | [scenes/02-attic.txt](scenes/02-attic.txt) |
| 3 | Karambit Fade | MAGI-2 | [scenes/03-trade.txt](scenes/03-trade.txt) |
| 4 | Karambit Case Hardened | MAGI-2 | [scenes/04-vault.txt](scenes/04-vault.txt) |

Tips that made the difference:
- Each prompt calls the item a collector's replica in a sealed display case and gives its real dimensions, so it is a solid object and not a game effect.
- Put it in a boring place with normal people around. The gag is how seriously everyone handles it.
- One continuous shot, one subject and a LOGIC RULES block. It stops the model from adding a second copy or repeating the payoff.

## Scene prompts

### 01-case

```text
@Image1 — exact real objects: the gold-yellow CS:GO weapon case with the pentagon emblem, its pentagon-head key, the horizontal strip of square skin cards with coloured rarity stripes and one gold card with a laurel wreath and a question mark, and the curved Karambit knife. Preserve their exact look throughout the video as physically real objects.
@Image2 — the Counter-Strike case-opening strip: a row of square item cards sliding sideways past a thin yellow centre line, blue cards most common, purple, pink and red rarer, the gold card rarest.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A suburban garage sale on a sunny Saturday. A worn wooden folding table covered in old junk, a driveway, a garage door, a few neighbours browsing.
CHARACTERS: A small grandmother in a cardigan and glasses sits at the table. Her adult son and two teenage grandsons stand behind her. Ordinary people.
MOOD: A boring garage sale that turns into the luckiest day of the family's life.
TIMELINE:
[0:00–0:03]
The son films from beside the table at a slight diagonal. Grandma pushes the pentagon key from @Image1 into the gold CS:GO case and turns it. The lid clicks and swings open.
[0:03–0:07]
A long strip of square cards from @Image1 shoots out of the case and slides fast across the table from right to left, rattling, cards flicking past under a thin yellow line marker stuck on the case lid, exactly like the case-opening strip in @Image2. The strip slows down, ticking card by card: blue, blue, purple, blue, then it stops with the shiny gold laurel card exactly under the yellow line. The camera makes an abrupt zoom onto the gold card.
[0:07–0:10]
Grandma lifts the gold card and under it lies the curved Karambit from @Image1. She holds it up by its ring, turning it in the sun. The grandsons scream and grab their heads, the son shouts, a neighbour drops a lamp.
LOGIC RULES: The strip moves only sideways and slows down smoothly to a stop, like the game. Exactly one gold card, and it stops exactly under the yellow line. The knife only appears from under the gold card and nobody points it at anyone. Grandma stays seated.
SOUND: Garage sale chatter, a key turning, a heavy click of the lid, a fast rattling tick of cards that slows tick, tick, tick, a bright chime when the gold card stops, family screaming. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no game interface, no logos.
Stable character appearance throughout. No morphing. No deformation.
```

### 02-attic

```text
@Image1 — the exact real collector's replica of the Counter-Strike AWP Dragon Lore: cream and gold body with the red-orange and green dragon artwork along the stock, dark barrel, scope, inside a black foam-lined hard case, exactly as in @Image1. Preserve its exact look throughout.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A cramped, dusty attic of an old family house on moving day. Bare light bulb, cardboard boxes labelled with marker, an old rocking chair, a narrow wooden staircase going down.
CHARACTERS: A young mover in a grey company t-shirt and work gloves. A small grandmother in a cardigan holding a bundle of old curtain rods. Ordinary people.
MOOD: A boring moving job that turns sacred.
TIMELINE:
[0:00–0:03]
His coworker films from the top of the stairs. The mover drags out a long black hard case from under the eaves, flips the two latches and opens the lid, bored.
[0:03–0:06]
Inside lies the Dragon Lore from @Image1. The mover freezes completely, mouth open. The camera makes an abrupt zoom onto the dragon artwork on the stock. Grandma stands behind him holding her curtain rods and says nothing.
[0:06–0:10]
Very slowly, with both hands, the mover lifts it out flat and level, barrel pointing down at the floorboards, and lays it gently on an old wool blanket on the floor like a sleeping baby. He tucks the blanket over it, pats it twice, and stays kneeling beside it. Grandma tilts her head.
LOGIC RULES: It is a collectible display piece. It is held flat and level or lies on the floor, always pointed at the floor or the wall, never at anyone. Nobody aims it or holds it like a weapon. The dragon artwork stays exactly as in @Image1. One case, one object.
SOUND: Attic creaks, latches snapping, a long silence, a floorboard creak, the soft rustle of the wool blanket, a distant truck reversing outside. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no game interface, no logos.
Stable character appearance throughout. No morphing. No deformation.
```

### 03-trade

```text
@Image1 — the exact real collector's replica of the Counter-Strike Karambit Fade: curved claw blade with the smooth pink-magenta-purple-gold fade, black ribbed grip, silver finger ring, sealed in a clear rigid plastic display sleeve with a white backing card, exactly as in @Image1. Preserve its exact look throughout.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A suburban driveway on a grey weekday afternoon. A tidy family sedan, a basketball hoop, the kitchen window of the house beside the driveway.
CHARACTERS: The boy's dad, a middle-aged man in a polo shirt. A stranger in his twenties with a backpack. Ordinary people. Nobody else on screen.
MOOD: A completely normal trade that only the dad is excited about.
TIMELINE:
[0:00-0:02]
A friend films from the sidewalk. The dad and the stranger stand at the end of the driveway beside the family sedan. The dad hands the stranger a car key with a key fob. The stranger hands over the sealed sleeve from @Image1.
[0:02-0:05]
The stranger gets into the family sedan, starts it, backs out and drives away down the street, fully visible leaving the driveway. The dad stays standing on the driveway, not following the car.
[0:05-0:10]
The dad holds the sleeve up flat in both hands, tilting it so the fade blade catches the light, grinning and looking only at the knife. The camera makes an abrupt zoom onto the pink to gold fade inside the sleeve. The empty driveway is behind him.
LOGIC RULES: The knife stays sealed inside the clear plastic sleeve the whole time and is never taken out or pointed at anyone. Exactly one car, it drives away normally. The dad stays on the driveway and looks only at the knife. The fade colours stay exactly as in @Image1.
SOUND: Suburban quiet, a dog barking far away, keys jingling, the crinkle of rigid plastic, a car engine starting, tyres on the driveway, the engine fading down the street. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no game interface, no logos.
Stable character appearance throughout. No morphing. No deformation.
```

### 04-vault

```text
@Image1 — the exact real collector's replica of the Counter-Strike Karambit Case Hardened Blue Gem #387: curved claw blade almost entirely deep royal-blue and cobalt, black ribbed grip, finger ring, lying on a dark red velvet tray under a small glass lid, white cotton gloves beside it, exactly as in @Image1. Preserve its exact look throughout.
STYLE: Authentic amateur home video recorded on an early-2000s consumer MiniDV camcorder. Low-resolution digital footage, visible compression artifacts, digital noise, slightly washed-out colors, imperfect white balance, natural motion blur, limited dynamic range and occasional exposure fluctuations. Raw, unpolished documentary realism. Absolutely no modern cinematic aesthetic.
CAMERA: Entirely handheld. Natural human camera shake, imperfect framing, abrupt manual zooms and spontaneous camera reactions. No stabilization, no robotic movement.
FORMAT: 10 seconds / ONE CONTINUOUS SHOT / 4:3 aspect ratio / 30 FPS.
ENVIRONMENT: A small bank safe-deposit vault room. Walls of numbered brass deposit boxes, a heavy round vault door open behind, a wooden table under a green desk lamp.
CHARACTERS: A bank clerk in a suit vest. A collector in his thirties in a hoodie, pulling on white cotton gloves. A uniformed security guard. Ordinary people.
MOOD: Treated like the crown jewels.
TIMELINE:
[0:00–0:03]
The collector's friend films from the vault doorway. The clerk wheels a small cart to the table and sets down the velvet tray under its glass lid. The guard stands by the door.
[0:03–0:06]
The collector pulls on the white gloves, finger by finger, and lifts the glass lid with both hands. The deep blue blade from @Image1 shines on the red velvet. The camera makes an abrupt zoom onto the blue pattern.
[0:06–0:10]
All three lean in over the table in silence. The guard leans closer and slowly takes off his cap. The clerk whispers something to the collector, who nods without looking up. The knife never moves from the velvet.
LOGIC RULES: The knife lies still on the velvet the whole time; nobody picks it up or points it. The blade stays deep blue exactly as in @Image1. Everyone whispers.
SOUND: Vault hum, the squeak of the cart wheels, the click of the glass lid, cotton gloves stretching, hushed whispers, a fluorescent light buzz. Authentic low-quality early-2000s camcorder microphone audio.
No dialogue. No music, no melodies, no background score. Only natural diegetic sounds.
No character looking directly into the camera. No cuts. No slow motion. No cartoon rendering of the real world. No text, no game interface, no logos.
Stable character appearance throughout. No morphing. No deformation.
```

## Reference image prompts

### case

Makes the weapon case and key as real objects, used as @Image1 in the case scene. Input is the Counter-Strike case images.

```text
Using the uploaded Counter-Strike images as the exact design reference, create a photorealistic reference board of these as REAL physical objects, photographed in daylight on a worn wooden folding table at a suburban garage sale. No people, no text overlays, no UI.
Three panels:
1. The CS:GO weapon case as a real object: a gold-yellow painted metal footlocker about 60 cm long with ribbed lid, side handles, a padlock hasp and the black-and-white pentagon CS:GO emblem with a star on the front, exactly like the uploaded case. Next to it the real case key: a steel key with a pentagon-shaped yellow and black emblem head, exactly like the uploaded key.
2. The case-opening roulette strip as a real physical object: a long horizontal belt of about twelve square cardboard cards lying in a row across the table, each card printed with a coloured weapon skin picture and a coloured rarity stripe along its bottom edge: mostly blue, some purple, a pink one, a red one, and one shiny gold card with a gold laurel wreath and a question mark, exactly like the uploaded game strip. A thin yellow line marker stands in the middle of the strip above the gold card.
3. The Karambit knife with the Blue Steel finish as a real object lying on a folded cloth: curved blue-black tempered steel blade with a mottled blue sheen, black ribbed handle with a finger ring, exactly like the uploaded knife.
Real materials, real shadows, realistic scale, no cartoon look.
```

### dragon-lore

Makes the AWP Dragon Lore replica, used as @Image1 in the attic scene. Input is the game image.

```text
Create a photorealistic product photo of a full-size collector's display replica of the Counter-Strike "AWP | Dragon Lore" from the uploaded image, as a real physical object made of real materials: the exact same skin, a pale cream and gold body with the red-orange and green Chinese dragon artwork wrapped along the stock and receiver, the green-gold scale pattern, the dark barrel and scope exactly as in the image. Shown lying flat inside an open black hard foam-lined carrying case on a dusty attic floorboard, seen from above at an angle, soft window light, plus a second smaller view of the same replica lying on a folded wool blanket. It reads as an expensive collectible art piece, not a weapon in use. Real materials, real scuffs, real lighting, no text, no logos, no people.
```

### karambit-fade

Makes the Karambit Fade replica, used as @Image1 in the trade scene. Input is the game image.

```text
Create a photorealistic product photo of a real collector's display replica of the Counter-Strike "Karambit | Fade" knife from the uploaded image: the exact curved claw blade with the smooth fade gradient from pink and magenta through purple to gold and yellow at the tip, the black ribbed grip and the silver finger ring, exactly as in the image. Show it sealed inside a clear rigid plastic collector's display sleeve with a white backing card, held flat in two open palms in a suburban driveway in daylight, plus a second close-up of the sleeve lying on a car hood. A collectible art piece in its packaging, never pointed at anyone. Real materials, real reflections, no text, no logos.
```

### karambit-case-hardened

Makes the Karambit Case Hardened replica, used as @Image1 in the vault scene. Input is the game image.

```text
Create a photorealistic product photo of a real collector's display replica of the famous Counter-Strike "Karambit | Case Hardened" Blue Gem pattern #387 from the uploaded image: the exact curved claw blade shape, black ribbed grip and finger ring as in the image, but with the blade almost entirely covered in a deep saturated royal-blue and cobalt case-hardened pattern with only small hints of gold, the most valuable blue gem look. It lies on a dark red velvet tray inside a bank safe-deposit vault room, under a small glass lid, next to a pair of white cotton gloves, seen from above at an angle with warm lamp light, plus a second close-up of the blue blade on the velvet. A priceless collectible in a vault, nobody holding it. Real materials, real reflections, no text, no logos.
```

---

Fan-made. Counter-Strike is a trademark of Valve. Not affiliated.
