# GitHub Skills Integration Notes

If you already have GitHub Skills content or repositories, use this package as the product-definition layer above the code tasks.

## Recommended repo structure

- `README.md`
- `CLAUDE.md`
- `docs/vision.md`
- `docs/ux-flows.md`
- `docs/tech-spec.md`
- `docs/mvp-scope.md`
- `docs/task-list.md`
- `app/`
- `components/`
- `lib/`
- `data/`

## How to use with coding agents

### For Claude Code
Ask it to:
1. read `README.md` and `CLAUDE.md`
2. summarize the MVP
3. create an implementation plan
4. scaffold the app
5. begin with layout, models, and chord engine

### For Codex
Ask it to:
1. read all docs in `/docs`
2. create a development plan
3. generate the first milestone
4. implement one module at a time

## Best practice

Do not ask for the whole app in one prompt.
Use milestone-based prompts.

Recommended milestone order:
- layout and theme
- data models
- chord engine
- progression builder
- glue analyzer
- audio preview

## Example kickoff prompt

Build the MVP for Harmonic Flow Studio using Next.js, TypeScript, Tailwind, Zustand, and Tone.js. Read README.md, CLAUDE.md, and all docs in /docs first. Then create a milestone plan and start with the dashboard shell, chord engine, and progression builder.
