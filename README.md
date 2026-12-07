# WILDERNESS: Beastmasters

A 3D creature-collecting RPG in a single HTML file. Every creature is a real animal and every habitat is a real biome. You play a Ranger: befriend and catch animals, earn badges from the 8 Habitat Wardens, shut down the Iron Snare poacher syndicate, and take on the Summit League.

## Running it

Open `index.html` in a desktop or mobile browser. You don't need a build step or a local server. Three.js loads from `cdn.jsdelivr.net`, so the first load needs an internet connection. Everything else is generated in code: the 3D models, textures, music and sound effects. There are no image or audio files.

The game needs WebGL (WebGL2 recommended). If Three.js can't load, or WebGL isn't available, the game shows an error message instead of a blank page.

## Controls

| Action | Desktop | Touch |
| --- | --- | --- |
| Move / look | WASD + mouse (click to capture the mouse) | Left stick / drag on the right side |
| Run | Shift | 🏃 button (toggle) |
| Jump / climb / rise | Space | ⤒ button |
| Dive / descend | Z or Ctrl | ⤓ button |
| Interact / talk | E or Enter | 👆 button |
| Engage nearby animal | Q | Context button |
| Ride or fly on your companion | R | Context button |
| Fish | F (face the water) | Context button |
| Camp | C | Context button |
| Photo Mode | P | Context button |
| Whistle for your companion | G | — |
| Menu / Map / Bag / Party / Zoo-Dex / Quests | Esc or Tab / M / B / I / N / J | ☰ button |

Battles use the on-screen menu or the number keys. To catch an animal, aim and release while the shrinking ring is small: you get Nice, Great or Excellent depending on timing. On touch screens, swipe up to throw. If you'd rather skip the throwing minigame, turn on **Auto-Catch** in Settings.

## Features

- **World:** a 7 km continent with 14 biomes and blended borders, including grassland, temperate forest, taiga, rainforest, savanna, desert, arctic, alpine, swamp, mangrove, ocean and coral reef, the deep-sea trench, caves, and rivers and lakes.
  - 10 towns and 17 landmarks.
  - A day/night cycle with sun, moon, stars and the Milky Way, plus seasons.
  - Weather: rain, storms, snow, sandstorms and fog.
  - Swimming, diving, a submersible, and two explorable caves.
- **Animals:** 269 real species. Each has a procedural model and animation based on its body plan, real relative size, a fact, habitats and active hours.
  - 14 types with a type chart.
  - Rarity tiers and 12 legendaries tied to particular places and conditions.
  - Golden, albino, melanistic and regional variants.
- **Collecting:** 11 kinds of ball, a timing-based throw, a catch formula with shakes and a star hint, nicknames, genders, natures and hidden potential. You carry a party of 6 and can store more in 12 Sanctuary boxes, with sorting and filters.
- **Battles:** turn-based, fought in the 3D world around you, with a cinematic camera.
  - Moves with status effects, stat stages, priority, multi-hit, drain, recoil, weather and protection.
  - Abilities, held items, XP and level-up moves, and evolution you can cancel.
  - Double battles, opponent AI at three difficulty levels, and the endless Battle Tower.
- **Story and NPCs:**
  - 8 Habitat Wardens, each with a puzzle to solve first.
  - Poacher camps where you free caged animals.
  - The Elite Four and the Champion.
  - A rival, roaming trainers who spot you, shops, Vet Clinics and the Nursery for breeding.
- **Side activities:** 16 side quests (rescues, reunions, habitat restoration, photo safaris, migrations), fishing, Photo Mode with filters, camping and cooking, riding and flying on any companion (each species has its own ride speed, from its Speed stat), achievements, daily challenges and a record book.
- **Luck events:** Golden animals ("IT'S GOLDEN?!"), 7-7-7 jackpots, one-shot catch replays, rare-find reveals, treasure chests, a Luck meter that triggers Lucky Streaks (a rainbow road with dancing capybaras), and some absurd extras: a flamingo conga, raining fish, a giant rubber duck, a disco-ball sun, a moonwalk, and a pelican delivering a Mystery Gift. Tap or press Space to skip any of them. Turn on **Reduced Effects** for calmer versions.
- **Accessibility:** a colour-blind palette with patterns, four text sizes, reduced motion, a one-handed touch layout, adjustable text speed and invertible camera.
- **Saving:** the game autosaves to `localStorage` every minute and on important events. If storage is blocked, for example in private browsing, it keeps your progress in memory for the session. Use Continue, New Game or Delete Save from the title screen.
- **Performance:** Low, Medium and Ultra quality presets. The world streams in chunks, vegetation is instanced, and an optional governor lowers detail automatically when the frame rate drops.

## Code layout

`index.html` is one ES module, split into numbered sections:

0. Core utilities, noise, tweens, type chart, moves and items
1. Species data
2. Biomes, towns, Wardens, quests and achievements
3. Save system, procedural audio and music
4. Renderer, post-processing (bloom, god rays, vignette, grain, depth of field) and canvas textures
5. Terrain, chunks and world map
6. Sky, weather and water
7. Vegetation, grass and towns
8. Landmarks, caves and the world API
9. Animal and human model builders, plus procedural animation
10. Input, camera, player, companion, wild animals, NPCs and interactions
11. Battle engine, catching and evolution
12. Cinematics, luck events, dialog, HUD, menus, shops, Sanctuary and Zoo-Dex
13. Game state, story, quests, fishing, photo, camping, Nursery, main loop and boot

There's a debug handle, `window.WB`, for automated testing.
