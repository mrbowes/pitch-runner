# Vox Runner

A voice navigation game where you sing into your mic to jump over and duck under obstacles. Each barrier is a musical interval from the level's root note.

It's a single `index.html` file with no build step and no dependencies.

## How to play

1. Pick your **voice type** (soprano, mezzo, alto, tenor, baritone or bass), a **difficulty**, and whether **music** is on, then press Start and allow microphone access.
2. Each level starts in a random major or minor key. You hear a 2-second **root tone**, then a 3-2-1 countdown.
3. The runner moves forward automatically. Sing **higher** than the root to jump or **lower** to duck.

### With music on (default): melody barriers

- A fast electronic arpeggio track plays in the level's key while the runner cruises.
- As a barrier approaches, the music **pauses** and the game plays the barrier's **melody**. Then it is your turn: sing the notes back **in order**. Each note must be held within half a semitone for a quarter second.
- Finish the melody before the timer bar runs out and you clear the barrier. The music kicks back in and the runner jumps or ducks. Miss one and the run is over: you get "Bummer, try again?", your total is banked, and trying again starts a fresh run at level 1.
- Press **M** at any time to mute or unmute the music.

| Difficulty | Melody length | Interval range | What you see |
|---|---|---|---|
| Easy | 2 to 3 notes | 2nd to 4th | Note names, plus the target on the pitch meter |
| Medium | 3 to 4 notes | 2nd to 6th | Interval numbers only |
| Hard | 5 or more notes | Up to a full octave | Question marks until you sing each note |

Levels get more barriers, longer melodies and wider intervals as you progress.

### Themes and bloody mode

Every level picks a random 80s-flavored environment, never the same one twice in a row, each with its own sky, scenery, weather, flying things and obstacles: Neon Rain City, Samurai Dusk, Desert Temple, Machine Wasteland, Glow Rainforest, Frosty Village and Dead City.

Turn **Overkill** on in the settings and a miss makes the runner explode into a shower of gibs that soaks the sides of the screen. It is off by default.

Turn **Opera** on for a Grand Opera house setting and a robot opera singer: the root note and the melody prompts are sung as solfege words (Do, Re, Mi, Fa, Sol, La, Ti), and the lyric is shown on screen. It uses the same leaderboards as normal play.

### Scoring

- Each barrier is worth 100 points per note, plus a speed bonus of up to 200 for finishing early (up to 100 in single-note mode).
- Clearing barriers back to back in a level raises a multiplier, up to x1.5.
- Every cleared level adds a 500-point bonus times the level number.
- It's an arcade run: your score carries from level to level until you miss a barrier. Then the run ends, your total is banked and a new run starts at level 1.
- Your best score is saved in your browser for each difficulty and music setting. Scores are kept on separate boards for easy, medium and hard, with music on and off.

### With music off: single-note barriers

Each barrier is one note, a scale step away from the root. Obstacles on the ground are above the root and overhead ones are below it. Sing the note and hold it to clear the barrier. Easy mode previews the level's notes up front.

## Install it as an app

The game is a progressive web app, so it installs from the browser and works offline after the first visit:

- **iPhone or iPad (Safari):** Share, then **Add to Home Screen**.
- **Android (Chrome):** Menu, then **Install app** or **Add to Home screen**.
- **Desktop Chrome or Edge:** Click the install icon in the address bar.

Turn the phone sideways for the best view. The service worker (`sw.js`) shows the cached copy when you are offline and refreshes it on your next online visit. If you change the core files and want every device to drop its old copy right away, bump the `V` version string at the top of `sw.js`. The online leaderboard still needs a connection.

## Online leaderboard (optional)

The page works fine without it, and shows only your local best. To turn on a shared leaderboard with Firebase's free Firestore database:

1. In the Firebase console, open **Build > Authentication > Sign-in method** and enable **Anonymous**.
2. Open **Build > Firestore Database > Rules**, paste in `firestore.rules` from this repo, and publish.
3. Open **Project settings > Your apps**, register a **Web app**, and copy its `firebaseConfig` values (`apiKey` and `appId`) into `window.FIREBASE_CONFIG` near the bottom of `index.html`. These values are meant to be public.

Cheating protections, all enforced by the security rules:

- Each anonymous user can write only their own single entry per board, and can never delete or lower it.
- A score must be below the highest total that a perfect run could reach at the level reached, worked out per board and level.
- Names are limited to 12 plain characters and the timestamp comes from the server.
- An entry can be updated at most once every 15 seconds.

These checks stop casual tampering and absurd scores, but a determined person can still post a believable fake score, since the game runs in the browser. Delete bad entries by hand in the console.

If you change the scoring or level generation, regenerate the rules with `python3 tools/gen-rules.py`.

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
