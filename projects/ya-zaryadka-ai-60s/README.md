# Я-Зарядка AI — 60-second explainer

This project folder contains the first Russian-language promo video brief for Я-Зарядка AI.

## Files
- `narration.txt` — Russian voiceover master.
- `storyboard.md` — timed scene plan, on-screen copy, audio cues, and factual guardrails.

## Render target
- 60 seconds, 16:9, 1920×1080, 30 fps.
- Russian voiceover, synchronized Russian subtitles, light upbeat music and restrained sound effects.
- Visual direction: original TED-Ed editorial cutout + bold vector motion graphics.
- Final delivery: H.264 MP4 plus poster frame and subtitle SRT.

## Engine workflow
Follow `skills/explainer-video/SKILL.md`:
1. Read the selected style guide and demo; use the full engine checkout.
2. Generate voice and word-aligned captions from `narration.txt`.
3. Author the scene under this project directory using the shared runtime.
4. Run dual-aspect readcheck before rendering.
5. Render the 16:9 MP4, extract review frames, and inspect them before release.

## Release gate
The video is not approved for public release until the privacy wording is checked against the actual shipped app build and all Russian titles/subtitles are visually reviewed.
