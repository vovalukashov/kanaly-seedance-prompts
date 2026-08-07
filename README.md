# «Каналы»: все промпты (Higgsfield + ElevenLabs)

Мини-фильм: человек на диване жмёт пульт, и мир вокруг меняется. Сгенерирован в Seedance 2.5 (720p), музыка в ElevenLabs, сборка в Claude Code. Ниже все промпты в порядке производства.

Настройки: картинки в Nano Banana Pro (16:9), видео в Seedance 2.5 (720p, 16:9, 10 секунд, финальная сцена 8, звук включён). Каждую карточку после генерации сохраняем как Element и прикрепляем к видео-промптам через @имя (в текстах ниже @LUKA, @SOFA, @REMOTE, @ROOM). К карточке персонажа прикрепляются 4 ваших фото: лицо анфас, три четверти, улыбка, полный рост.

## 1. Карточка персонажа (Element: luka)

```
SCENE CONTEXT
A character reference sheet of the man from the reference photos, three views in a clean studio on a seamless neutral light-grey cyclorama: a tight face portrait, a full-length front view, and a full-length back view.

ACTIVE REFERENCES
Ref 1 = face, frontal (identity source — 100% match). Ref 2 = face, three-quarter. Ref 3 = face, smiling. Ref 4 = body proportions and height source ONLY — the wardrobe is replaced by the outfit described below; NOT the street environment, NOT the backpack, NOT the dog.

CHARACTER ANCHORS (identity lock)
Man in his early 30s, fair skin with a warm undertone and light freckles. Dark brown unruly curly hair with scattered natural grey strands, worn loose and tousled. Blue-grey eyes, strong brows, light reddish-brown stubble mustache and chin beard, small silver hoop earring in the left ear. Calm neutral expression, lips relaxed. Realistic skin texture with visible pores, no retouching, no glasses. 100% consistent identity across all three views.

WARDROBE (identical in front and back views)
Contemporary oversized streetwear, tasteful and muted. Hero piece: an oversized boxy heavyweight crew-neck sweatshirt in washed ecru/cream, dropped shoulders, thick loopback cotton with visible texture, sleeves slightly pushed up, hem sitting low. Wide-leg heavy cotton trousers in washed charcoal-graphite, relaxed drape, long hem stacking over the shoes. Chunky retro-runner sneakers in grey-beige with gum soles. A thin silver chain at the collar, the small silver hoop earring from the face refs. Fabrics read as real heavy cotton with folds and weight — lived-in, not showroom. No backpack, no bag, no logos, nothing in the hands.

SHOT 1 — FACE PORTRAIT: tight close-up, head and shoulders, face centered and fully readable. 29° field of view, short-telephoto portrait character, camera 4 m back, razor-sharp skin texture.
SHOT 2 — FULL-LENGTH FRONT: full figure head to feet, standing relaxed facing camera, arms natural at sides, outfit fully readable. 47° normal lens, camera 4–5 m back, zero distortion, deep focus.
SHOT 3 — FULL-LENGTH BACK: full figure from directly behind, same pose, showing the back of the sweatshirt, hair and trousers. Same 47° lens, same distance and height as Shot 2.

BACKGROUND
All three views on a clean seamless neutral light-grey cyclorama, no visible corners or horizon line, no props, no environment.

LIGHTING
Even soft studio softbox key from front-upper, broad wraparound fill, shadowless gradient on the grey sweep, soft contact shadow at the feet in the full-length views. ~5500K neutral white balance.

POSITIVE LOCKS
The man is clearly the same person as the reference photos — same curly grey-flecked dark hair, blue-grey eyes, stubble, silver hoop earring. Same face, hair and wardrobe consistent across all three views. Single subject, no extra people, no text, no watermark. Photoreal editorial studio photography.
```

## 2. Диван (Element: sofa)

```
SCENE CONTEXT
A single three-seat sofa with a throw blanket, presented as a clean three-view furniture reference: front view, true side profile, and back view. No people, no environment, object only on a flat neutral medium-grey seamless background.

OBJECT
A mid-century three-seat sofa in muted terracotta (burnt-orange) woven fabric with visible weave texture, slightly worn and lived-in. Low wooden legs in dark oak. Two seat cushions gently dented from use, one loose lumbar cushion in the same terracotta fabric sitting against the left armrest. A crumpled cream wool throw blanket draped over the right armrest, half sliding off, with soft folds and real fabric weight.

LAYOUT
Three identical sofas arranged left to right on the same baseline, evenly spaced, equal scale: front view fully readable, strict side profile showing depth and seat sag, rear view showing the back panel and blanket overhang. Generous equal margins, no overlap, no cropping.

OPTICS + CAMERA
47° field of view, camera 4 m back, eye-level, locked static, dead-on orthographic framing per view, zero distortion, deep depth of field.

LIGHTING
Even soft studio softbox key from front-upper, shadowless gradient on the grey background, soft contact shadow under each sofa. Terracotta fabric reads warm and matte, cream wool reads soft with visible fibers.

POSITIVE LOCKS
Same sofa, same blanket position, same scale and lighting in all three views. The throw blanket stays on the right armrest in every view. No people, no text, no watermark. Photoreal product reference.
```

## 3. Пульт (Element: remote)

```
SCENE CONTEXT
A single minimalist TV remote control, presented as a clean three-view product reference: front face, true side profile, and back shell. No hands, no environment, object only on a flat neutral medium-grey seamless background.

OBJECT
Slim minimalist remote, matte-black soft-touch body, rounded corners, tapered thickness. Reduced button set, top to bottom: one round power button top-right, a large central circular navigation ring with a glossy black OK key and thin chrome rim, a volume rocker (+/−) left and a channel rocker (up/down chevrons) right below the ring. Lots of empty matte-black space, no logos, no text except small VOL/CH labels and arrow glyphs. Back shell smooth with a recessed battery cover.

LAYOUT
Three identical remotes left to right on one baseline, evenly spaced, equal scale: front view fully readable, edge-on side profile with buttons in silhouette, back view. Generous margins, no overlap.

OPTICS + CAMERA
47° field of view, camera 3 m back, eye-level, locked static, orthographic framing, deep depth of field, all three views razor-sharp.

LIGHTING
Even soft softbox key from front-upper, soft contact shadow under each remote, matte reads matte, chrome ring shows one thin clean highlight. No blown speculars.

POSITIVE LOCKS
Buttons limited to: power, navigation ring with OK, volume rocker, channel rocker. No app shortcut buttons, no mic. No hands, no logos, no watermark. Flat neutral grey background in all views.
```

## 4. Гостиная (Element: room)

К этому промпту прикрепляется элемент sofa. Если модель дорисует человека, добавьте в конец: «Empty room, no people».

```
Modern cozy living room at dusk, 3/4 angle wide shot. A lived-in but tidy space: @sofa — the exact sofa from the element, cream throw over its right armrest — stands in the midground facing a large flat-screen TV (~65") mounted on the far wall, screen off, black. Low oak coffee table between sofa and TV with a matte-black minimalist remote resting on it and one ceramic mug. A large window frame-left with thin curtains letting in the last blue-hour daylight; a warm floor lamp glowing beside the sofa frame-right; a doorway leading off frame-right into an unlit hallway. Wooden floor with a soft area rug slightly bunched, a few books stacked on the floor by the sofa, a plant in the corner. Generic unbranded objects, no logos, no visible text anywhere. Natural dusk light from the window mixing with warm lamp light. Photorealistic, contemporary European apartment. 16:9.
```

## Сцена 1: гостиная (10 с, элементы: luka, sofa, remote, room)

```
SCENE CONTEXT
Dusk. @LUKA settles onto his sofa facing the TV, picks up the remote from the coffee table and switches the TV on — one unbroken take ending as the screen's glow blooms over his face.

ACTIVE REFERENCES
@LUKA — man at the end of his day, at ease in his own home. 100% matches the reference.
@SOFA — his terracotta sofa with the cream throw on the right armrest. 100% matches the reference.
@REMOTE — matte-black minimal remote, resting on the coffee table at the start. 100% matches the reference.
@ROOM — STYLE REFERENCE ONLY, not a fixed keyframe; the model extends the world naturally.

LOCATION MAP
Foreground: low oak coffee table with @REMOTE on it. Midground: @SOFA facing forward toward the TV on the far wall. A window frame-left with fading blue dusk light; a warm floor lamp frame-right. Faint haze in the air.

FIRST FRAME / BLOCKING
Non-empty opening frame: @LUKA mid-motion lowering himself onto the sofa, one hand on the armrest, the dark TV screen visible on the far wall ahead. Asymmetric framing, subject already moving.

FORMAT MODE
One continuous shot — the camera does not cut on its own. No transitions.

OPTICS
Opens MS at 47° from three-quarter front, eases tighter to an MCU at 29° on his hands and face as the screen ignites. Rectilinear, prime-lens character, 180° shutter motion blur. No drift mid-move.

CAMERA
Single handheld take, live operator breathing, organic micro-drift. Eye-level, drifting slowly from three-quarter front toward him as he sits, dropping slightly to waist level as his hand closes on @REMOTE, then rising to hold face and hands together for the click. Camera on the shadow side, operator axis from window side.

ACTION
Subject: sits down with a settling exhale, shoulders dropping; reaches to the table, hand closes around @REMOTE; lifts it, aims at the TV, a half-beat pause, thumb presses — soft click — the screen ignites and a cool white glow washes over his face, brightening through the final second.
Camera: one continuous approach described in CAMERA, no self-cuts.

PERFORMANCE
End-of-day quiet: slow exhale with visible chest rise, jaw unclenching, eyes drifting to the dark screen, then catching its first light — pupils adjusting, a small stillness. Pore-level skin realism, wet living eyes with screen catch-lights.

PHYSICS
@REMOTE carries real weight. The seat cushion compresses as he sits, the throw blanket shifts slightly. Correct contact shadows on sofa and floor. Nothing floats.

LIGHTING
Natural mix: fading blue dusk key from the window frame-left, warm floor-lamp fill from frame-right, camera on the shadow side. As the TV ignites, its cool glow becomes a rising second key from directly ahead, growing to a soft white bloom that lifts overall exposure in the last second. WB locked 4300K.

AUDIO
SFX only, no music: quiet room tone, cushion compression, a soft remote click, the low hum of the TV waking, a faint electrical rise as the glow blooms.

STYLE
Photorealistic naturalistic cinematography, fine film grain, shallow ambient haze.

OUTPUT SETTINGS
16:9, real-time throughout, no slow motion.

POSITIVE LOCKS
One continuous shot, the camera does not cut on its own. The TV stays on the far wall in his eyeline, screen content stays abstract plain glow — no logos, no UI. @REMOTE stays normal household size. Wardrobe from the @LUKA reference stays identical throughout. The final second holds the brightening white glow on his face. Eyes stay natural, no eye glow.
```

## Сцена 2: снежный хребет (10 с, элементы: luka, sofa, remote)

```
SCENE CONTEXT
A high snow-covered mountain ridge in cold blue daylight. @LUKA sits calmly on his living-room sofa, which stands improbably on the ridge in the open snowfall. He takes in the vast landscape, then aims the remote forward and clicks — the shot ends on the click.

ACTIVE REFERENCES
@LUKA — the same man, calm, unhurried, at home in the impossible. 100% matches the reference.
@SOFA — the same terracotta sofa with the cream throw on the right armrest, standing level on packed snow. 100% matches the reference.
@REMOTE — in his right hand from the start. 100% matches the reference.

LOCATION MAP
Foreground: wind-carved snow ripples and drifting spindrift. Midground: @SOFA with @LUKA on the ridge crest. Background: layered snow peaks receding into cold haze, a steep drop to a shadowed valley frame-left. Light comes from a low pale sun high frame-right.

FIRST FRAME / BLOCKING
The first frame opens on near-white: dense drifting snow filling the frame at 80% density, the dark silhouette of @SOFA and @LUKA already faintly readable at center through the whiteout. Within the first second the gust thins to 30% and the scene resolves — @LUKA seated center, remote in hand, plaid blanket flapping.

FORMAT MODE
One continuous shot — the camera does not cut on its own.

OPTICS
Opens WS at 84° to read the full ridge and scale, eases to MS at 47° as the camera settles in front of him. Rectilinear, no drift mid-move.

CAMERA
Slow forward glide at walking pace, 3 km/h, from front-left arcing to dead front, eye-level with the seated figure, ending 2 m from the sofa. Steadied handheld with faint drift. Camera on the shadow side of the sun.

ACTION
Snowfall thins from 80% to 30% density over the first second, revealing the scene. @LUKA sits with the remote resting in his right hand on his knee, breath steaming; he turns his head slowly left across the valley, then right toward the peaks, unhurried; the cream throw blanket flaps against the armrest in the wind; loose snow streams off the sofa cushions in thin ribbons. In the final second he raises @REMOTE, aims it straight at the camera-forward horizon, and presses — a soft click against the wind.

PERFORMANCE
Calm wonder without fear: steady breathing visible as steam, eyes narrowed slightly against the wind, snowflakes catching in his hair and stubble and not melting immediately. Small true movements only.

PHYSICS
Wind at 30 km/h from frame-left: blanket and hair stream right, spindrift snakes across the snow surface, snowflakes land on the terracotta fabric and his sweatshirt and accumulate. The sofa sits heavy, legs pressed into packed snow. Breath steam whips away in the gusts.

LIGHTING
Cold overcast-bright key from the high pale sun frame-right, broad soft fill from the snowfield bounce below, blue shadowed side. WB 8500K, near-monochrome blue-white except the muted terracotta of @SOFA; his cream sweatshirt reads a step warmer than the snow.

AUDIO
SFX only, no music: layered wind, hissing spindrift, fabric flapping, his slow steaming breaths, and the single soft remote click at the end.

STYLE
Photorealistic naturalistic cinematography, fine grain, high-altitude clarity between gusts.

OUTPUT SETTINGS
16:9, real-time, no slow motion.

POSITIVE LOCKS
One continuous shot, no self-cuts. @LUKA stays seated on @SOFA the whole shot. The sofa is the same terracotta sofa with the cream throw on the right armrest. Wardrobe identical to the @LUKA reference, plus snow accumulation. The shot ends exactly on the click. No other people, no buildings, no animals.
```

## Сцена 3: джунгли (10 с, элементы: luka, sofa, remote)

```
SCENE CONTEXT
A colossal ancient rainforest, trees rising like towers into golden mist. @LUKA sits on his sofa on the mossy forest floor among giant roots, warm light after the cold. He looks up along the trunks, a butterfly passes close, he almost smiles — then aims the remote and clicks.

ACTIVE REFERENCES
@LUKA — the same man, warmed and quietly awed. 100% matches the reference.
@SOFA — the same terracotta sofa with the cream throw, standing on moss between two giant roots. 100% matches the reference.
@REMOTE — in his right hand. 100% matches the reference.

LOCATION MAP
Foreground: ferns and drifting spores catching light. Midground: @SOFA with @LUKA between two moss-covered buttress roots wider than the sofa itself. Background: colossal pillar-trunks receding into golden haze, canopy invisible above. Sun rakes down in volumetric god-rays from high frame-right.

FIRST FRAME / BLOCKING
Non-empty first frame: @LUKA seated center-left on @SOFA, head already beginning to tilt back, god-rays crossing the frame diagonally, one large blue butterfly mid-air frame-right drifting toward him.

FORMAT MODE
One continuous shot — the camera does not cut on its own.

OPTICS
MS at 47° easing to MCU at 29° on his upturned face, then relaxing back to MS for the click. Rectilinear, no drift mid-segment.

CAMERA
Slow orbital drift, 2 km/h, quarter-circle from front-left to dead front at seated eye-level, gentle handheld breathing. Camera on the shadow side of the god-rays.

ACTION
Melted snow still darkens patches of his sweatshirt shoulders and the sofa cushions, steaming faintly in the warmth. @LUKA tilts his head back, following a trunk upward out of frame; birdsong answers around him; the large blue butterfly crosses the frame and lands briefly on the backrest of @SOFA, wings flexing twice, then lifts away; his mouth softens toward a smile without completing it. In the final second he levels his gaze, raises @REMOTE forward, presses — soft click.

PERFORMANCE
Quiet awe: lips parting slightly, eyes tracking real distances up the trunk, a slow blink in the warmth. Skin shows warm light wraparound, tiny beads of melted snow in his hair catching the god-rays.

PHYSICS
Moss compresses under the sofa legs. Spores and dust drift in the light shafts with real air movement. The butterfly has weight — the backrest fabric dents micro-subtly where it lands. Damp fabric steams faintly.

LIGHTING
Warm golden key in volumetric shafts from high frame-right, deep green ambient fill from the foliage, pockets of shadow between roots. WB 5200K. Emerald, jade and gold as material and light, the terracotta sofa glowing warm against the green.

AUDIO
SFX only, no music: layered birdsong, insect hum, a distant waterfall wash, the papery flutter of butterfly wings close to the lens, his slow exhale, the single remote click at the end.

STYLE
Photorealistic naturalistic cinematography, fine grain, dense atmospheric depth.

OUTPUT SETTINGS
16:9, real-time, no slow motion.

POSITIVE LOCKS
One continuous shot, no self-cuts. @LUKA stays seated on @SOFA throughout. Same sofa, same throw blanket, wardrobe identical with damp patches carried from the snow. Trees stay colossal — trunks wider than the sofa is long. The shot ends exactly on the click. No other people, no animals except birds at depth and the one butterfly.
```

## Сцена 4: ночной океан (10 с, элементы: luka, sofa, remote)

```
SCENE CONTEXT
A vast calm ocean at night under a full moon. @LUKA sits on his sofa, which floats impossibly level on the black water in the middle of the moon path. The quietest shot of the film: he does almost nothing, and that is the point. At the end he raises the remote and clicks.

ACTIVE REFERENCES
@LUKA — the same man, stilled. 100% matches the reference.
@SOFA — the same terracotta sofa with the cream throw, resting level on the water surface as if on a floor. 100% matches the reference.
@REMOTE — in his right hand on his knee. 100% matches the reference.

LOCATION MAP
Foreground: black water with slow glassy swells. Midground: @SOFA dead center on the moon path. Background: open horizon, a low full moon frame-center-right, star field above thin cloud. Light comes only from the moon and its reflection.

FIRST FRAME / BLOCKING
Non-empty first frame: @SOFA centered low in frame on the silver moon path, @LUKA seated, silhouette rimmed in moonlight, concentric ripples already spreading slowly from the sofa legs.

FORMAT MODE
One continuous shot — the camera does not cut on its own.

OPTICS
Opens WS at 63° low over the water, eases to MS at 47°. Rectilinear, slight anamorphic-character flare on the moon reflection only. No drift mid-move.

CAMERA
Very slow push-in, 1 km/h, skimming 40 cm above the water surface straight down the moon path toward the sofa front. The camera's own faint wake ripples lead the frame bottom. Locked horizon.

ACTION
Ripples spread from the sofa in slow rings, crossing the moon path as bands of light. @LUKA sits still, hands at rest, the remote flat on his knee; only his breathing moves him; he watches the moon, then lowers his gaze to its reflection; a fish breaks the surface far frame-left with a single soft plip. In the final second he lifts @REMOTE without hurry, aims it at the moon, presses — the click reads loud in the silence.

PERFORMANCE
Complete stillness as presence, not absence: visible slow breathing, an unhurried blink, moonlight catch-lights in the eyes. The face at rest, unperformed.

PHYSICS
The sofa displaces water — a shallow meniscus around each leg, rings expanding at real speed. The cream throw hangs dead still in the windless air. Water behaves as deep calm ocean: glassy micro-swells, no chop.

LIGHTING
Single cold key from the low moon, silver rim light on his hair and shoulders, the moon path as the only bright material in frame. Faint starlight fill. WB 4000K. Deep blue-black palette, terracotta reading as dark umber.

AUDIO
SFX only, no music: near-silence — slow water lapping against the sofa legs, one distant soft fish splash, his breathing, and the final click, dry and close.

STYLE
Photorealistic naturalistic night cinematography, fine grain, long tonal range in the blacks.

OUTPUT SETTINGS
16:9, real-time, no slow motion.

POSITIVE LOCKS
One continuous shot, no self-cuts. The sofa floats level and stable the entire shot — no sinking, no tilting. Same sofa, same throw, wardrobe identical and dry again. The moon stays frame-center-right with an unbroken reflection path to the sofa. The shot ends exactly on the click. No boats, no land, no other people.
```

## Сцена 5: возвращение (8 с, элементы: luka, sofa, remote, room)

```
SCENE CONTEXT
The living room again, now fully night. The TV screen dies to black in the first instant of the shot. @LUKA sits in the sudden dark, lit only by the warm floor lamp, exhales, puts the remote down on the cushion and stays. The film ends on this stillness.

ACTIVE REFERENCES
@LUKA — the same man, returned. 100% matches the reference.
@SOFA — the same terracotta sofa, cream throw on the right armrest. 100% matches the reference.
@REMOTE — in his right hand at the start, set down on the cushion mid-shot. 100% matches the reference.
@ROOM — STYLE REFERENCE ONLY, extended naturally, now in night state.

LOCATION MAP
Same geography as the first shot: coffee table foreground, @SOFA midground facing the TV on the far wall, window frame-left now dark blue-black, warm floor lamp frame-right as the only light.

FIRST FRAME / BLOCKING
First frame: the TV's white glow already collapsing to black within the first 0.5 s, @LUKA seated centered on @SOFA, remote still raised from the click, his face passing from cool screen light into warm lamp light as the glow dies.

FORMAT MODE
One continuous shot — the camera does not cut on its own.

OPTICS
Static MCU at 29° on him and the sofa, the dead TV out of frame ahead. Rectilinear, no movement of framing.

CAMERA
Locked-off at seated eye-level, 2.5 m back, dead front. The stillest camera of the film — no handheld drift.

ACTION
The screen glow dies; the room settles into warm lamp light and silence. @LUKA lowers the remote slowly, looks at it for a beat, places it on the cushion beside him without looking away from the dark screen; leans back into the sofa, shoulders sinking; one long exhale; his eyes stay open, reflecting the small warm lamp. Hold the stillness to the end.

PERFORMANCE
The exhale carries the whole film: chest falling, jaw loosening, the softening around the eyes of someone who has been somewhere far. No smile, no sadness — settledness. Pore-level realism, warm lamp catch-lights.

PHYSICS
The cushion accepts the remote's small weight with a soft dent. The sofa fabric creases as he leans back. Contact shadows deepen in the low light.

LIGHTING
Warm tungsten floor-lamp key from frame-right, falling off fast into darkness; dark blue window rim from frame-left; no TV light after the first half-second. WB 3200K. Warm amber against deep shadow.

AUDIO
SFX only, no music: the TV hum cutting to true room silence in the first half-second, the soft fabric sound of the remote set down, the long exhale, a clock ticking somewhere off-frame, faint.

STYLE
Photorealistic naturalistic night-interior cinematography, fine grain, deep soft blacks.

OUTPUT SETTINGS
16:9, real-time, no slow motion.

POSITIVE LOCKS
One continuous static shot, no self-cuts, no camera movement. The TV stays off — no glow returns. @REMOTE ends on the cushion, not the table. Same sofa, same throw, wardrobe identical. The film ends on his open-eyed stillness. No other people, no music.
```

## Музыка (ElevenLabs Music)

```
Modern cinematic electronic track, instrumental, no vocals, 22 seconds.
Minimal and hypnotic: a deep soft synth bass pulse around 96 BPM, airy
evolving pads, subtle side-chained breathing. Starts sparse and mysterious
for the first 3 seconds, then a muted kick and pulse enter and the energy
builds steadily in clear 4-second waves, each wave slightly bigger — rising
shimmering textures, gentle percussive ticks. Peak intensity around 15
seconds, then everything falls away at once into a warm airy afterglow with
a single soft resolving chord, fading to silence by the end. Dreamlike,
surreal, elegant, widescreen — like drifting between worlds. No drums fills,
no risers with white noise, no EDM drop, no melody hook — texture and pulse.
```

## Монтаж, коротко

Клик пультом в конце каждой сцены служит точкой склейки. Переход: уход в белое 0,15 секунды на клике и проявление из белого в новой сцене. Музыка сдвигается так, чтобы нарастание начиналось на первом клике, а спад лёг на последний. Вертикаль 9:16: широкий кадр целиком по центру, сверху и снизу размытая затемнённая копия того же кадра.
