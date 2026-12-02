# Shine Scenario — Asset Guide

## Project Structure

```
shine-scenario/
├── index.html          ← The app (single file, no build step)
├── scenario.json       ← All scenario content (editable)
├── ASSETS.md           ← This file
├── audio/              ← ElevenLabs MP3 narration files
│   ├── start.mp3
│   ├── 1A.mp3
│   ├── 1B.mp3
│   ├── 1C.mp3
│   ├── 2A.mp3
│   ├── 2B.mp3
│   ├── 2C.mp3
│   ├── 2D.mp3
│   ├── 2E.mp3
│   ├── 2F.mp3
│   ├── 2G.mp3
│   ├── 2H.mp3
│   ├── 3A.mp3
│   ├── 3B.mp3
│   ├── 3C.mp3
│   ├── 3D.mp3
│   ├── 3E.mp3
│   ├── 3F.mp3
│   ├── 3G.mp3
│   ├── 3H.mp3
│   ├── 4A.mp3
│   ├── 4B.mp3
│   ├── 4C.mp3
│   ├── 4D.mp3
│   ├── 4E.mp3
│   ├── 4F.mp3
│   ├── 4G.mp3
│   ├── end_excellent.mp3
│   ├── end_good.mp3
│   ├── end_adequate.mp3
│   ├── end_poor.mp3
│   └── end_lowest.mp3
└── images/             ← ChatGPT-generated scene & choice images
    │
    │  SCENE IMAGES (one per node — the default image shown)
    ├── start.jpg
    ├── 1A.jpg, 1B.jpg, 1C.jpg
    ├── 2A.jpg, 2B.jpg, 2C.jpg, 2D.jpg, 2E.jpg, 2F.jpg, 2G.jpg, 2H.jpg
    ├── 3A.jpg, 3B.jpg, 3C.jpg, 3D.jpg, 3E.jpg, 3F.jpg, 3G.jpg, 3H.jpg
    ├── 4A.jpg, 4B.jpg, 4C.jpg, 4D.jpg, 4E.jpg, 4F.jpg, 4G.jpg
    ├── end_excellent.jpg, end_good.jpg, end_adequate.jpg, end_poor.jpg, end_lowest.jpg
    │
    │  CHOICE PREVIEW IMAGES (shown when user hovers over a choice)
    ├── start_choice1.jpg, start_choice2.jpg, start_choice3.jpg
    ├── 1A_choice1.jpg, 1A_choice2.jpg, 1A_choice3.jpg
    ├── 1B_choice1.jpg, 1B_choice2.jpg, 1B_choice3.jpg
    ├── 1C_choice1.jpg, 1C_choice2.jpg
    ├── 2A_choice1.jpg, 2A_choice2.jpg, 2A_choice3.jpg
    ├── 2B_choice1.jpg, 2B_choice2.jpg
    ├── 2C_choice1.jpg, 2C_choice2.jpg
    ├── 2D_choice1.jpg, 2D_choice2.jpg
    ├── 2E_choice1.jpg, 2E_choice2.jpg
    ├── 2F_choice1.jpg, 2F_choice2.jpg
    ├── 2G_choice1.jpg, 2G_choice2.jpg
    ├── 2H_choice1.jpg, 2H_choice2.jpg
    ├── 3A_choice1.jpg, 3A_choice2.jpg, 3A_choice3.jpg
    ├── 3B_choice1.jpg, 3B_choice2.jpg
    ├── 3C_choice1.jpg, 3C_choice2.jpg
    ├── 3D_choice1.jpg, 3D_choice2.jpg
    ├── 3E_choice1.jpg, 3E_choice2.jpg
    ├── 3F_choice1.jpg, 3F_choice2.jpg
    ├── 3G_choice1.jpg, 3G_choice2.jpg
    ├── 3H_choice1.jpg, 3H_choice2.jpg
    ├── 4A_choice1.jpg, 4A_choice2.jpg, 4A_choice3.jpg
    ├── 4B_choice1.jpg, 4B_choice2.jpg
    ├── 4C_choice1.jpg, 4C_choice2.jpg
    ├── 4D_choice1.jpg, 4D_choice2.jpg
    ├── 4E_choice1.jpg, 4E_choice2.jpg
    ├── 4F_choice1.jpg, 4F_choice2.jpg
    └── 4G_choice1.jpg, 4G_choice2.jpg
```

## Image Totals

- **Scene images**: 26 (one per node)
- **Choice preview images**: 60 (one per choice button)
- **Total images needed**: 86

## Deployment to Cloudflare Pages

Same process as the Vernacular Translator:

1. Create a git repo with all the files above
2. Push to GitHub
3. Connect to Cloudflare Pages
4. Set build command to (blank) and output directory to `/`
5. Deploy

No build step, no API keys, no backend. Pure static files.


## Audio — What to narrate for each node

Each MP3 should narrate the **consequence** (if any) followed by the **scene text** for that node. The **prompt** (the question posed to the user) can optionally be narrated too, or left for the user to read.

Open `scenario.json` and find each node's `consequence` + `scene` fields. That's the narration script.


## Images — How the new hover-to-preview system works

Each node has **one scene image** (`sceneImage`) shown by default. When the user **hovers over a choice button**, the displayed image swaps to that choice's **preview image** (`choiceImage`). When the mouse leaves the choice, it reverts to the scene image.

### Scene Images
Depict the **scene** described in the node — the moment, the setting, the emotional beat. Think of it as the establishing shot.

### Choice Preview Images
Depict what would happen if the user **picks that choice** — a glimpse of the consequence or the action itself. These give the user a visual hint of where each path leads before they commit.

### Style guidelines
- Realistic illustration, warm lighting, modern healthcare office setting
- Diverse cast of characters
- Keep the same character appearances throughout (same person = same look)
- 16:9 aspect ratio (1920×1080 or 1280×720)
- Scene images should feel neutral/observational
- Choice images can be more dramatic — they're previewing a decision


## Customizing the scenario

Edit `scenario.json` to change:
- Story content (`scene`, `consequence`, `prompt`, choice `text`)
- Branching structure (change `nextNodeId` values)
- Scoring (`score` on each choice)
- Image references (`sceneImage` on nodes, `choiceImage` on choices)
- Audio file references (`narrationFile`)
- Title, subtitle, description

The app reads the JSON at load time — no code changes needed for content updates.
