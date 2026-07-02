## Hardball — The Trivia Negotiation (v0.2.0)

Small local demo of the trivia-negotiation prototype. Two players compete
across a sequence of rounds; each round type uses a different answering
mechanic and awards "leverage" which determines who wins the briefcase.

Quick highlights in v0.2.0
- Player 1 defaults to human, so mouse/keyboard play works out of the box; Player 2 is CPU until joined.
- Unified `InputManager` for gamepad polling with per-controller player assignment.
- Input debug panel (`?debug=true` or backtick key) for tracing gamepad events.
- Pre-select a question bank via `?bank=` URL param; the param stays in sync as you cycle banks.
- Mute remapped to `LB` on controller.

## Running the game

No build step. Open `index.html` in a modern browser.

For local dev, serve the folder so `questions.json` hot-swaps and relative paths resolve correctly:

```bash
python -m http.server 8067
# then visit http://localhost:8067
```

## Audio

Background music and sound effects play automatically once you interact with the page (browser autoplay policy).

**Asset layout** — create an `audio/` folder at the project root:

```
audio/
  music/
    title.ogg     title.mp3      ← title-screen loop
    gameplay.ogg  gameplay.mp3   ← in-game loop
    endgame.ogg   endgame.mp3    ← post-game screen
  sfx/
    click.ogg     click.mp3      ← answer selection
```

Provide OGG and/or MP3; the engine picks the first format the browser supports. WAV sources can be converted with ffmpeg (e.g., `ffmpeg -i src.wav -q:a 4 output.ogg`).

**Mute:** press `M` or click the `♪` icon in the statusbar. Mute state persists across sessions.

## Controls

**Players & joining**
- Player 1 defaults to human (mouse/keyboard); Player 2 defaults to CPU.
- Toggle either slot between human and CPU by clicking its join button on the title screen, or press `Y` on a controller to claim a slot.
- CPU slots are played by a simple AI opponent.

**Mouse**
- Click answer choices during questions; click the ready dot on round-intro modals to begin.

**Keyboard**
- Player 1: keys `1 2 3 4` (A/B/C/D)
- Player 2: keys `7 8 9 0` (A/B/C/D)
- `Escape`: return to main menu
- `M`: toggle mute
- Backtick (`` ` ``): toggle input debug panel

**Gamepad (Xbox-style)**
- Face buttons (A/B/X/Y): answer selection / join / confirm
- D-pad or left stick: navigate menus
- `Y`: join game (title screen)
- `LB`: toggle mute
- `⧉ View`: return to main menu

## Round types (summary)

- Buzz-In — First correct answer wins the entire pot. Wrong buzz locks you out for that question.
- Simultaneous — Players lock in answers secretly; both reveal together. Correct answers earn leverage.
- Three Strikes — Wrong answers add strikes. The round continues with new questions until a player reaches 3 strikes and becomes locked out. Correct answers remove one opponent strike.

Rounds cycle in order: Buzz-In → Simultaneous → Three Strikes.

## Leverage & scoring

- Leverage is a per-round numeric score awarded based on correctness and round type. The player with higher leverage "wins the deal" and receives cash.
- Payout formula used in this demo: `payout = max(20, Math.round(|leverageDiff| * 5))`.
- Negative leverage (for wrong answers or no-shows) can cause small cash losses.

## Using your own question banks

The game accepts banks in the promptukit-friendly schema. Banks are declared in
the `QUESTION_BANKS` array near the top of `js/game.js`. Each entry has a CDN
`url`, a `versionConst` pointing to a version constant, and a `localFallbacks`
list of filenames to try if the CDN is unreachable.

The bank button on the title screen cycles through available banks and displays
the version that actually loaded (`v0.1.550`, `offline copy`, or `built-in`).
You can also pre-select a bank with a URL param, e.g. `index.html?bank=jrb`;
the param updates as you cycle banks, so the URL is always shareable.

**To add a new bank:**
1. Add a version constant: `const MY_BANK_VERSION = "v1.0.0";`
2. Add it to the `VERSIONS` lookup: `const VERSIONS = { ..., MY_BANK_VERSION };`
3. Add an entry to `QUESTION_BANKS` with `versionConst: "MY_BANK_VERSION"` and the CDN url.

**To bump a version:** run `node dev/bump-version.js` for an interactive prompt
that lists all version constants and which banks use each one.

Expected fields: `prompt` (or `q`/`question`), `choices` (array), `answer` (zero-index), `difficulty` (optional), `category` (optional).

## Dev & testing tips

- Auto-test harness: open `index.html?autoTest=simul` to run a quick simultaneous-round smoke test.
- Input debug panel: open `index.html?debug=true` (or press backtick) to see live gamepad button/axis events and input-mapping traces.
- To iterate on questions while serving: run `python -m http.server 8067` and edit `questions.json` or host your JSON bank.

## Next steps (ideas)

- Add clearer in-game help modal explaining leverage numbers and penalties.
- Implement persistent high scores and seeded match replays.
