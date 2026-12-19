# Chord Practice Metronome

A single-page guitar practice tool (`index.html`). It keeps time, shows a random chord from your practice list each measure along with its chord diagram, and can listen through your microphone to tell you whether you played the chord correctly.

No install, no build step, no external libraries. All sounds are generated in the browser.

## Quick start

1. Open `index.html` in a browser (see [Microphone access](#microphone-access) if you want chord detection).
2. Set **BPM** and **Time** (time signature).
3. Press **START**. A new chord appears each measure, previewed on the last beat (orange) so you can get your hand ready.
4. Optional: click **🎤 Enable Chord Detection** to have it check what you play.

## Main screen

| Element | What it does |
|---|---|
| **BPM** | Clicks per minute (10–300). Every dot is one click. |
| **Time** | Time signature: 2/4, 3/4, 4/4, 5/4, 6/8, 7/8, 9/8, 12/8 |
| **Beat dots** | Beat 1 lights blue, the first beat of each group lights light blue, the last beat (chord preview) lights orange, all others green. Gaps between dots show the grouping. |
| **Chord + diagram** | The chord to play this measure, with open (○) and muted (✕) strings, finger numbers, barres, and a fret marker (e.g. "3fr") |
| **Chord detection panel** | What the mic heard, ✓ / ✗ against the chord you should be playing, a level meter, and a per-measure score |

## Time signatures

| Time | Felt as | Good for |
|---|---|---|
| 2/4 | 1 2 | Marches, polkas |
| 3/4 | 1 2 3 | Waltzes, country ballads |
| 4/4 | 1 2 3 4 | Most rock, pop, blues |
| 5/4 | 3 + 2 | "Take Five" style |
| 6/8 | 3 + 3 | Ballads, Irish jigs |
| 7/8 | 2 + 2 + 3 | Prog rock |
| 9/8 | 3 + 3 + 3 | Slip jigs |
| 12/8 | 3 + 3 + 3 + 3 | Slow blues, shuffles |

In the /8 meters each dot is an eighth note, so try about three times your 4/4 BPM for the usual feel. You can switch time signatures while playing; the next click starts a fresh measure.

## Settings (⚙️)

**Sound**

- *Clicks:* Electronic Beep, Woodblock, Cowbell, Rimshot, Analog Metronome (tick-tock with a bell on beat 1)
- *Grooves:* Rock Drum Kit, Texas Blues Stomp, Shuffle (swung eighths in x/4 meters; built-in triplet feel in x/8 meters)

Every sound accents beat 1, and accents the start of each group more lightly. Drum grooves follow the time signature (e.g. Rock in 6/8 is kick on 1, snare on 4).

**Subdivide:** Off, Eighths, Triplets or Sixteenths. Quiet high ticks between beats for practicing strumming patterns. They don't interfere with chord detection.

**Root Bass Note:** plays the root of the current chord on beat 1 of each measure (e.g. A for Am). Best with headphones. Through speakers, chord detection pauses for about a second while it sounds.

**Voice Announce:** speaks the next chord name on the preview beat.

**Mic Sensitivity:** moves the trigger line (orange mark on the level meter). Raise it if a quiet guitar rarely reaches the line.

**Using Headphones:** tells chord detection the metronome isn't coming through speakers, so it can listen continuously instead of pausing for clicks.

**Select Practice Chords:** choose which of the 14 chords (A, Am, B, Bm, C, Cm, D, Dm, E, Em, F, Fm, G, Gm) appear.

All settings are remembered in your browser.

## Chord detection

- Detects major and minor chords in any key from the guitar's sound.
- With the metronome running, each measure is scored against the chord shown for it ("Score: 7 / 9 measures"). The score resets when you press START.
- With the metronome stopped, it works as a free-play chord identifier.
- When you turn on the mic, let it hear the room for a second before you strum, so it can learn the background noise.
- Tuned to work with quiet sources such as an unplugged electric guitar.
- The status line under the result says what it's doing: "pausing for the metronome click", "Not sure yet — closest: Am", or "no clear notes — move the mic closer".

**Tips**

- Keep the mic close to the guitar body, especially with an unplugged electric.
- Use headphones and turn on **Using Headphones** for the most reliable results, especially at fast tempos, with subdivisions or with Root Bass Note.
- A ✓ means "right chord," not "perfectly clean." A slightly buzzy note usually still passes, but a muted string that changes the chord (such as the string carrying the third) will read as a different chord.

## Microphone access

Browsers only allow microphone access on `https://` pages or `http://localhost`. Opening the file directly by double-clicking works in Chrome but may be blocked in other browsers. If you get a microphone error, either:

- serve the folder locally: `python -m http.server`, then open `http://localhost:8000`, or
- host it on an `https://` site (for example, GitHub Pages).

## Files

| File | Purpose |
|---|---|
| `index.html` | The app (current version) |
| `oldindex.html` | The original metronome before chord diagrams and detection were added |
