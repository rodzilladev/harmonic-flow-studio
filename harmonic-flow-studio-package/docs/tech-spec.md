# Technical Specification

## Frontend

- Next.js
- TypeScript
- Tailwind CSS
- Zustand for app state
- Tone.js for playback
- SVG or Canvas for graph visualization

## Backend

MVP can begin with Next.js server actions or API routes.
Move to a dedicated backend only if needed later.

## Data model

### Note
- id
- name
- pitchClass
- enharmonicNames

### Chord
- id
- root
- quality
- notes
- family
- tags

### Inversion
- id
- chordId
- name
- orderedNotes
- bassNote
- topNote

### Scale
- id
- name
- intervals
- notes

### TonalContext
- id
- key
- mode
- scaleId

### Connection
- id
- sourceChordId
- targetChordId
- sharedToneCount
- semitoneMovement
- glueScore
- relationType
- genreTags
- emotionalTags

### Progression
- id
- bars
- tonalContextId
- chords
- inversions
- overallGlueScore

### GenrePreset
- id
- name
- tags
- voicingHints
- progressionHints

## Core engines

### Chord engine
Responsibilities:
- generate chord notes
- provide inversions
- provide suspended variants
- map tonal memberships

### Connection engine
Responsibilities:
- compare two chords
- calculate shared tones
- calculate voice movement
- assign glue score
- tag relation type

### Progression engine
Responsibilities:
- store bar sequence
- apply inversions
- calculate overall metrics
- surface suggestions

### Audio engine
Responsibilities:
- chord playback
- progression playback
- alternate playback modes
- tempo sync support later

## MVP technical priorities

1. Static chord datasets
2. Chord engine
3. Connection engine
4. Progression state management
5. UI rendering
6. Audio playback

## Non-goals for MVP

- authentication
- payments
- collaborative editing
- advanced MIDI drag export
- DAW sync
- user cloud library
