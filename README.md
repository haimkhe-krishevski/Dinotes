# Dino Piano

A tiny browser game I made to practice reading notes on a treble staff. It's the Google Dino runner, but the jump button is a piano — a cactus slides in with a note above it, and you have to play the matching key before it reaches the dino.

Everything lives in a single `index.html`. No build, no npm, no server strictly required.

## Run it

Double-click `index.html` and it opens in your browser.

If you'd rather serve it locally (some browsers are stricter about the Web MIDI and Web Audio APIs over `file://`):

```
python -m http.server 8000
```

Then open <http://localhost:8000/>.

## Controls

- Keyboard: `A S D F G H J K` = `C D E F G A B C5` (Do Re Mi Fa Sol La Si Do)
- Touch / mouse: tap the piano keys at the bottom
- MIDI: plug in a controller, turn MIDI on in Settings, play the middle-C octave
- `Esc` quits back to the menu

## What's in here

- 4 difficulties with different speeds, scoring and hints
- 20 levels that gradually expand the note pool (C-D-E → +F-G → +A-B → +C5)
- A streak multiplier that kicks in every 5 correct notes
- Checkpoints every 5 levels — the Continue button picks up where you left off
- A local high-score table stored in `localStorage`

## Credit

Loosely inspired by [pianopatrol.com](https://pianopatrol.com) — if this clicks for you, go play that one too.
