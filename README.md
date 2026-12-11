# SigmaGame
Exploring github for the first time
hello

## Мурвиль — 3D-город кошкомальчиков

Папка `catcity/` — 3D-игра в открытом городе: гуляй, угоняй машины, развози рыбу,
собирай 40 золотых рыбок и убегай от полиции (до 5 звёзд, на 4+ прилетает вертолёт).
Смена дня и ночи, тени, отражения, трафик и пешеходы.

- Открыть: `catcity/index.html` через веб-сервер (GitHub Pages, Netlify или `npx serve`).
- `catcity/three-bundle.js` — библиотека Three.js, собранная в один файл, интернет для игры не нужен.
- Управление: WASD, мышь, Shift, Пробел, F (машина), ЛКМ (толчок), Q (мяу/гудок), T (быстрее время), Esc (пауза).
  На телефоне — джойстик слева и кнопки справа.

## Grand Theft Auto VII: Alien Warehouse Riot (fan-made parody)

Folder `alienwarehouse/` is a single-file HTML5 canvas wave shooter. It needs no assets or libraries: all graphics are drawn in code and all sound (gunfire, lasers, explosions, synth music) is synthesized with Web Audio.

- Open `alienwarehouse/index.html` straight in a browser (double-click works, no server needed).
- Choose 1 of 9 heroes. The rest of the squad (FNAF crew, SCP-173/682/096, Creeper) fights as AI, while Godzilla and King Kong brawl in the background and hit UFOs.
- Controls: WASD/arrows move · mouse aim, LMB shoot · RMB/V melee · Shift dash · Space jump · 1-9/Tab switch hero ·
  Q Atomic Breath · E Creeper Blast (at cursor) · F SCP-096 Rage · R reload · P/Esc pause · M mute.
- Waves raise the wanted level up to 6 stars. Every 6th wave brings a mothership.
- Mobile: play in landscape. The left thumb moves; the right thumb drags to aim and fire (tap without dragging for auto-aim). On-screen MELEE / DASH / JUMP / RELOAD buttons, tap the ultimate icons or the squad bar to use them.

### 3D edition (`alienwarehouse/3d.html`)

A separate realistic 3D version built on Three.js, which is inlined so the file works offline as one ~1 MB HTML file. The 2D version above is unchanged.

- Open `alienwarehouse/3d.html` in a browser. A desktop GPU is recommended; on phones, quality drops automatically (no shadows, fewer lights).
- Graphics: physically based materials, real-time shadows, bloom, ACES tone mapping, fog, rain through the skylights, wet reflective puddles, volumetric light shafts, swinging lamps, and a city skyline with two kaiju (Magmasaur and a giant ape).
- Third-person shooter camera over the shoulder. Click to capture the mouse.
- Controls: WASD move · mouse look · LMB shoot · RMB aim · V melee · Shift dash · Space jump · R reload · 1-9/Tab switch hero ·
  Q Magma Breath · E Boomer Strike · F SCP-096 Rage · P/Esc pause · M mute.
- Mobile: play in landscape. The left side of the screen is the move stick and the right side drags to look. On-screen FIRE / MELEE / DASH / JUMP / RELOAD buttons, ultimates and the squad bar.
- The 3D cast uses original characters (Dr. Hazard, Sparky, The Diver, Ranger, Rusty, Boomer, Amp, Chef-Bot, Hookjaw, Scrapjack, Phantom) instead of franchise characters, plus the SCP-173/682/096 (CC BY-SA). Characters are stylized, not photoreal likenesses.
- Best wave is saved in the browser (localStorage).
