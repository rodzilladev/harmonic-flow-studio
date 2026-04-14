# Harmonic Engine Skill

## Purpose
This skill defines the core harmonic logic for Harmonic Flow Studio.

## Core Harmonic Objects
The system should support at minimum:
- notes
- intervals
- triads
- suspended chords
- inversions
- progressions
- chord-to-chord connections

## Initial Chord Support
MVP chord families:
- major
- minor
- diminished
- augmented
- sus2
- sus4
- dominant 7 (optional in MVP if architecture supports it cleanly)

## Required Behaviors
### 1. Chord Representation
Each chord should store:
- root
- quality
- pitch classes / note set
- display label
- inversion options
- optional style tags

### 2. Inversions
Each chord should support inversion generation.
At minimum:
- root position
- 1st inversion
- 2nd inversion
For 4-note chords later:
- 3rd inversion

### 3. Chord Connections
For each pair of chords, the system should be able to calculate:
- shared notes
- moved notes
- semitone displacement if possible
- relative smoothness
- qualitative connection label such as:
  - smooth
  - moderate
  - bold
  - experimental

### 4. Glue Score
Glue score should be a simple heuristic for how connected two chords feel.
Possible factors:
- number of shared notes
- total movement between voices
- whether top note stays or moves smoothly
- whether bass/root movement is stable or dramatic

Initial output can be:
- score from 0 to 100
- label such as low / medium / high glue

### 5. Progression Support
A progression should support:
- list of chord slots
- inversion per slot
- genre preset metadata later
- playback order
- glue analysis across the sequence

## Genre Sensitivity
The engine should support style-aware interpretation later.
Examples:
- Trance: emotional, uplifting, open, melodic
- Progressive House: smooth, spacious, elegant
- Melodic Techno: darker, tenser, more hypnotic

## Avoid
- overengineering theory systems in MVP
- implementing advanced modulation first
- forcing full academic correctness at the expense of usability
