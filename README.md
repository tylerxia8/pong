# Pong

A classic two-player Pong game in a single self-contained HTML file. No build step, no dependencies — just open it in a browser.

## Play

Open `index.html` in any modern browser, or play it live via GitHub Pages (enable Pages on the `main` branch in repo settings).

## Controls

| Action | Left player | Right player |
| ------ | ----------- | ------------ |
| Move up | `W` | `↑` |
| Move down | `S` | `↓` |

- `Space` — serve, pause/resume, or restart after a win
- First to **11** points wins

## How it works

- **Fixed-timestep physics** (120 Hz accumulator) — frame-rate independent, no tunneling.
- **Angle-based reflection** — where the ball strikes the paddle sets the bounce angle.
- **Progressive speedup** on each hit, capped to stay playable.
- **Tab-refocus guard** clamps large delta-time jumps.
