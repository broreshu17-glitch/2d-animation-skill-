# TechCM Creative - 2D Animation (skill)

One skill that makes four kinds of animated video from code: 2D water animation, documentary evidence-board videos, stickman stories, and Ottoman-Empire-style map history videos.

## Add it to Gemini

1. Open gemini.google.com on a computer and go to Skills.
2. Choose Create, then Upload, and select this zip (SKILL.md is at its top level).
3. In a chat, type `@` or `/`, pick **2d-animation**, and say what you want, or just say "start".

## How a video gets made

Pick a style, pick one of the suggested topics, pick 1, 3 or 6 minutes, copy the voiceover text into ElevenLabs or any voice tool, upload the MP3, and the skill renders the finished 1080p video with sound effects.

## What is inside

- `SKILL.md` - the instructions the assistant follows.
- `references/` - script, topics, motion and per-style guides.
- `scripts/techcm/` - the rendering engine (Python, numpy, pycairo, ffmpeg; works offline).
- `examples/` - one short worked film per style. Run `python3 examples/water_demo.py all` to render a sample.
- `assets/` - fonts, sound effects and map data, stored as text so the skill can be uploaded.

Licence: MIT. Third-party material is listed in `references/credits.md`.
