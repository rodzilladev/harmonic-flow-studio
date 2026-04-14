# CLAUDE.md

## Project identity

You are building **Harmonic Flow Studio**, a web app for electronic music producers.

This product is not a generic theory trainer.
It is a practical composition and production support tool for electronic music.

## Product intent

The app must help users:
- discover chord relationships visually
- build better progressions
- improve movement between chords
- use inversions intentionally
- hear ideas immediately
- adapt harmony to real electronic music workflows

## Audience

Primary users:
- trance producers
- progressive house producers
- melodic techno producers
- electronic composers seeking emotional and cinematic harmony

## Design rules

- dark, premium, music-tech interface
- fast interaction
- visual clarity over academic density
- avoid clutter
- every major screen should feel usable by a producer, not just a theory student

## UX rules

- audio preview should be easy to trigger
- progression editing should be frictionless
- important actions must be visible in the main screen
- suggestions must feel musical, not random
- genre context should be clear without boxing the user into one style

## Harmonic rules

When suggesting transitions, always consider:
- shared tones
- smooth voice leading
- inversion opportunities
- suspended alternatives when relevant
- emotional effect
- stylistic context in electronic music

## Output rules

When generating code:
- keep files small and modular
- use TypeScript strictly
- comment only where needed
- create reusable UI primitives
- avoid overengineering in MVP

## MVP hard limits

Do not build everything at once.
First deliver:
- dashboard shell
- chord engine
- progression builder
- glue analyzer
- audio preview
- genre presets

Leave advanced features for later:
- full modulation router
- neoriemannian explorer
- symmetry lab
- export packs
- user accounts

## Build sequence

1. Project scaffold
2. Data models
3. UI layout
4. Chord engine
5. Progression builder
6. Glue analyzer
7. Audio preview
8. Presets
9. Polish

## Decision principle

When in doubt, choose the option that makes the tool more useful for real-world electronic music production.
