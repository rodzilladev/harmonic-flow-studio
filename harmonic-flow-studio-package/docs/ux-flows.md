# UX Flows

## Primary user flow

1. User opens app
2. User selects key, mode, style, mood
3. User lands on dashboard
4. User selects a chord
5. App shows notes, inversions, related chords, glue context
6. User adds chord to progression builder
7. User modifies inversion or voicing
8. User previews the result
9. User reviews glue score and style suggestions
10. User saves or exports the idea

## Screen map

### 1. Welcome / Setup
Inputs:
- key
- mode
- genre
- mood
- complexity

Output:
- recommended starting chords
- recommended style preset

### 2. Dashboard
Contains:
- current key and mode
- selected genre and mood
- chord detail card
- connection map
- progression builder summary
- glue score summary
- transport controls

### 3. Chord Detail Panel
Shows:
- chord name
- chord notes
- inversions
- suspended variants
- possible tonal functions
- suggested next chords
- emotional tags

### 4. Connection Map
Visual network of chord options.
Connection categories:
- shared tones
- voice-leading smoothness
- tonal function
- suspended relation
- experimental relation

### 5. Progression Builder
Grid for 4, 8, 16 bars.
Actions:
- add chord
- swap chord
- change inversion
- duplicate bar
- randomize within rules
- lock top note
- lock bass note

### 6. Glue Analyzer View
Shows:
- total glue score
- chord-by-chord glue score
- voice movement amount
- top voice contour
- bass contour
- smoothness vs contrast

### 7. Genre Adaptation View
Shows recommendations by style:
- trance
- progressive house
- melodic techno
- tech trance
- cinematic electronic

### 8. Audio Preview
Playback modes:
- full chords
- bass only
- top notes only
- pad style
- pluck style

## UX rules

- one-click preview wherever possible
- keep important context visible
- avoid deep nested panels for MVP
- make progression editing immediate
- chord exploration must feel visual and fun
