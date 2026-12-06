# Pitch Runner

A voice-training game in a rainy, neon-noir pixel-art city. Sing into your mic to jump over and duck under obstacles. Each barrier is a musical interval from the level's root note, so you practice hitting notes in tune.

It's a single `index.html` file with no build step and no dependencies.

## How to play

1. Pick your **voice type** (soprano, mezzo, alto, tenor, baritone or bass), a **difficulty**, and whether **music** is on, then press Start and allow microphone access.
2. Each level starts in a random major or minor key. You hear a 2-second **root tone**, then a 3-2-1 countdown.
3. The runner moves forward automatically. Sing **higher** than the root to jump or **lower** to duck.

### With music on (default): melody barriers

- A fast electronic arpeggio track plays in the level's key while the runner cruises.
- As a barrier approaches, the music **pauses** and the game plays the barrier's **melody**. Then it is your turn: sing the notes back **in order**. Each note must be held within half a semitone for a quarter second.
- Finish the melody before the timer bar runs out and you clear the barrier. The music kicks back in and the runner jumps or ducks. Run out of time and you get "Bummer, try again?".
- Press **M** at any time to mute or unmute the music.

| Difficulty | Melody length | Interval range | What you see |
|---|---|---|---|
| Easy | 2 to 3 notes | 2nd to 4th | Note names, plus the target on the pitch meter |
| Medium | 3 to 4 notes | 2nd to 6th | Interval numbers only |
| Hard | 5 or more notes | Up to a full octave | Question marks until you sing each note |

Levels get more barriers, longer melodies and wider intervals as you progress.

### With music off: single-note barriers

Each barrier is one note, a scale step away from the root. Obstacles on the ground are above the root and overhead ones are below it. Sing the note and hold it to clear the barrier. Easy mode previews the level's notes up front.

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
