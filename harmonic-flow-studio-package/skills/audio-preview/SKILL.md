# Audio Preview Skill

## Purpose
This skill defines how audio preview should behave in Harmonic Flow Studio.

## Goal
Users must be able to hear chords and progressions quickly while exploring harmonic ideas.

## Technical Direction
Preferred library:
- Tone.js

## MVP Audio Features
### 1. Single Chord Playback
Users should be able to click and hear:
- the selected chord
- the selected inversion if active
- clean, simple voicing

### 2. Progression Playback
Users should be able to play the current progression:
- in sequence
- with consistent timing
- with basic tempo awareness

### 3. Playback Controls
At minimum:
- play chord
- play progression
- stop playback

## Sound Design for MVP
Keep the sound simple and neutral.
Good options:
- soft synth-like tone
- electric piano style tone
- simple poly synth

Avoid overdesigned sound presets in MVP.
The goal is auditioning harmony, not final production quality.

## Behavior Rules
1. Playback should feel immediate.
2. Chord preview should be clearly tied to UI selection.
3. Progression playback should reflect current chord order.
4. Inversion changes should affect playback.
5. Playback logic should be easy to extend later.

## Future Expansion
Later the system may support:
- different voicing styles
- genre-aware chord playback
- arp preview
- pad mode
- pluck mode
- MIDI export

## Avoid
- building a full DAW-like transport too early
- adding too many sound options in MVP
- complicating the playback engine before core chord playback works
