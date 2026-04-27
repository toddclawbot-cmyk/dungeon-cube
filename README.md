# Dungeon Cube 🧊

A charming pixel-art endless runner platformer game built with pure HTML5 Canvas and JavaScript.

**Play as a tiny glowing cube hero rolling through mysterious dungeon caves!**

## How to Play

- **Jump:** Press `SPACE`, `CLICK`, or `TAP` anywhere on screen
- **Double Jump:** Tap/press again while airborne for a second jump
- **Collect:** Golden gems for bonus points, heart containers for extra lives
- **Avoid:** Lava pits, spike traps, and falling boulders
- **Survive:** The game speeds up over time — how far can you go?

## Features

- 🎮 Auto-scrolling endless runner with procedurally generated levels
- 🧊 Cute cube hero with expressive animations (blinking, happy, surprised, dizzy)
- ✨ Particle effects for gem collection, lava bubbles, landing dust
- 🌋 3 obstacle types: lava pits, spike traps, and falling boulders with warning shadows
- 💫 Parallax scrolling backgrounds (stars, stalactites, mist layers)
- 📱 Mobile-optimized with touch controls
- 💾 High score persistence via localStorage
- 🔊 Retro sound effects (Web Audio API) — muted by default
- 😎 Screen shake on death for extra game feel
- 🏆 Difficulty ramps up over time

## Controls

| Input | Action |
|-------|--------|
| `SPACE` | Jump / Start game |
| `CLICK` | Jump / Start game |
| `TAP` (mobile) | Jump / Start game |
| Sound button (top-right) | Toggle sound on/off |

## Running Locally

Simply open `index.html` in any modern web browser:

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Windows
start index.html
```

Or serve with a local server:

```bash
python -m http.server 8000
# Then visit http://localhost:8000
```

## Tech Stack

- Pure HTML5 Canvas (no libraries)
- Vanilla JavaScript (ES6+)
- Google Fonts (Press Start 2P for retro pixel text)
- Web Audio API for sound effects
- localStorage for high score persistence

## Game States

1. **TITLE** — Press Start screen with high score display
2. **PLAYING** — Active gameplay
3. **GAME_OVER** — Shows final score, high score, tap to retry

## File Structure

```
dungeon-cube/
├── index.html   # Complete game (single file)
└── README.md    # This file
```

## Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge) on desktop and mobile devices.

## License

MIT — Go ahead and modify, share, enjoy!
