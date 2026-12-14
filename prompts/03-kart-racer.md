Build an original 3D cartoon kart racing game with three.js that runs in the browser. Work in the current directory; the entry point must be `index.html`.

three.js r187 is already provided in `./vendor/three/` (`three.module.js`, `three.core.js`, and the official add-ons in `addons/`). Load it with an import map pointing at those local files. Use no other libraries and make no network requests: every model, texture and sound is generated in code (procedural geometry, canvas textures, Web Audio). The game, its characters, karts and tracks must be your own original designs; do not copy any existing game's name, characters, tracks or art.

The game must include
- A title screen, a character/kart select screen with at least four distinct drivers whose karts differ in handling (top speed, acceleration, grip), and a pause menu.
- At least two closed-circuit tracks with distinct themes, real curves, elevation changes, track-side scenery, boundaries you cannot drive through, and at least one shortcut or risky line. Races are three laps.
- Seven computer-controlled opponents that follow a racing line, brake for corners, avoid and bump each other and the player, recover after being knocked off course, use items intelligently, and are close enough in pace that a race is actually contested (rubber-banding is fine, cheating teleports are not).
- Arcade drifting: hold a drift through a corner to charge a mini-turbo boost in visible stages; release to boost. Plus boost pads on the track.
- Item boxes on the track that respawn, with at least five items that change a race: for example a speed boost, a forward projectile, a dropped trap, a homing attack aimed at the leader or the kart ahead, and a shield. Items have clear visual and audio feedback, and the item you get depends on your race position.
- Kart physics with collisions against walls and other karts, a short spin-out or stun when hit, and no falling through the track.
- A chase camera that feels good, with speed effects. A HUD with race position, lap counter, lap and total time, the held item, a speedometer, a minimap showing all racers, a 3-2-1-GO countdown, wrong-way detection and a results screen with final standings and best lap that lets you restart or pick another track.
- Engine, drift, item and UI sounds plus music, all synthesized with Web Audio, with a mute toggle.
- Keyboard controls (with an on-screen key guide) and gamepad support.
- Smooth performance: target 60 fps on a laptop, with physics stepped at a fixed rate independent of frame rate, and no console errors.

Before you report that you are done, serve the directory locally, play complete races on every track in a real browser, and fix what you find. Judging is by people playing it.
