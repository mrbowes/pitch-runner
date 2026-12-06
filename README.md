# Pitch Runner

A voice-training game in a rainy, neon-noir pixel-art city. Sing into your mic to jump over and duck under obstacles. Each barrier is a musical interval from the level's root note, so you practice hitting notes in tune.

It's a single `index.html` file with no build step and no dependencies.

## How to play

1. Pick your **voice type** (low, mid, or high) and a **difficulty**, then press Start and allow microphone access.
2. Each level starts in a random major or minor key. You hear a 2-second **root tone**, then a 3-2-1 countdown.
3. The runner moves forward automatically. Sing a note **higher** than the root to jump, or **lower** to duck.
4. Each barrier is a scale step away from the root in the level's key. Sing the exact target note and hold it for a quarter second (within about half a semitone) to clear it.
5. Miss one and you get "Bummer, try again?" and the level restarts.

Obstacles on the ground (cones, trash cans, crates) are intervals **above** the root. Overhead obstacles (signs, laundry) are intervals **below** it. The label on each shows the interval, such as `^3rd` or `v5th`.

| Difficulty | Interval range | Notes |
|---|---|---|
| Easy | 2nd to 4th | The full melody is previewed after the root tone, and the target note shows on the pitch meter |
| Medium | 2nd to 6th | Interval labels only |
| Hard | Up to a full octave | More barriers from the start |

Levels get longer, wider in range, and denser as you progress.

## Run it

Open `index.html` in Chrome, Edge, or Safari. If the browser won't prompt for the mic from a local file, serve the folder instead:

```
python3 -m http.server
```

Then visit `http://localhost:8000`. Headphones work best, so the root tone doesn't leak into your mic.

## Host it with GitHub Pages

In the repo settings, open **Pages**, choose your main branch and the root folder, and save. The game will be live at `https://<your-username>.github.io/<repo-name>/`, and HTTPS means the mic prompt works.

## How it works

- Pitch detection uses autocorrelation on the Web Audio `AnalyserNode`.
- Tones and sound effects are synthesized with Web Audio oscillators.
- Everything is drawn on a 320x200 canvas with rectangles and scaled up for the pixel look.

## License

MIT. See [LICENSE](LICENSE). The Press Start 2P font is loaded from Google Fonts under the SIL Open Font License.
