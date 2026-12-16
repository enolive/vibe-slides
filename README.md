# Playground for Powerpoint Karaoke with AI

This project will create a humorous presentations using AI meant for Powerpoint Karaoke.

The generated slides live under `decks`. 

## Build and run

```bash
# preview the file in the dev mode
npx slidev decks/file.md
# build a static version of the deck
npx slidev build decks/file.md
# serve it locally
serve decks/dist
```


## Prerequisites

- Node.js >= 22
- Some agent that can read `AGENTS.md` files which should in fact be the most
- Some agent that can run skills which should also be the most
- Access to an AI provider for chat models
- Access to an AI provider for image generation models
- installed `generate-image` skill, see below

## Skill for generating images

It depends on an existing `generate-image` skill. I have an example for that in
this [Repository](https://github.com/enolive/pi-setup/tree/main/skills/serious/generate-image).
It was tested with [pi](https://pi.dev) but should work with any other agent as well.

Why not put it into this repository? This is highly dependent on my AI setup, you might have a different one.
You can create your own `generate-image` skill and this project will use it.

## further information

see [AGENTS.md](AGENTS.md) for AI instructions.

