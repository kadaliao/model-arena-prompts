Build "Pocket Arcade": a website that is itself a tiny handheld arcade you can play in the browser. Work in the current directory and deliver a single file, `index.html`.

The page should feel like a real product made by a small, opinionated studio, not a template. A visitor lands on a beautifully designed page with a virtual pocket game console at its center. The console hosts three original mini-games that are actually fun to play for a few minutes each. You choose the games, but they must be meaningfully different from one another, and none of them may copy a specific existing game's name, characters, art or levels.

Requirements
- One self-contained `index.html`: all CSS, JavaScript, graphics and sound live inline. No external requests of any kind (no CDNs, web fonts, images or audio files). Graphics are drawn in code (Canvas, SVG or CSS); sound is synthesized with the Web Audio API.
- The console has a game-select menu, attract/idle animation, pause, and a way back to the menu. Each game has a real fail or end state and can be restarted without reloading.
- Controls work with the keyboard on desktop and with on-screen buttons and touch on phones. The layout works from a 360px-wide phone to a large desktop monitor.
- High scores persist per game in localStorage and are shown on the page, with an initials entry after a new high score.
- Around the console, the site has the sections a real product page would have (for example: what it is, the three games with a short description of each, a scoreboard, a FAQ, a footer). Write real copy, not lorem ipsum.
- Game logic runs independently of frame rate, the page stays smooth at 60 fps, and there are no console errors.
- Respect `prefers-reduced-motion`, keep focus states visible and make the menus keyboard-accessible.

Before you report that you are done, open the page in a real browser, play each game through to its end state, check the phone and desktop layouts, and fix what you find. Judging is by people playing it and looking at it.
