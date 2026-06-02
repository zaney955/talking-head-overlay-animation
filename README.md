# Talking-Head Overlay Animation

Generate transparent HyperFrames overlay animations for talking-head videos from SRT subtitles, transcript timing, and video resolution.

This skill is designed for recorded speaker videos where the original footage should stay editable. It creates motion-graphics overlay assets by default, rather than compositing the final video automatically.

## Use Cases

- Add timed motion graphics to a talking-head video.
- Turn SRT subtitle timing into structured animation beats.
- Create transparent overlay files for Douyin, Reels, Shorts, Bilibili, YouTube, and similar platforms.
- Preserve safe areas for the presenter and editor-added captions.
- Export editable overlay assets without baking in the original footage.

## What It Produces

- A HyperFrames project folder.
- A transparent WebM overlay render.
- Optional preview MP4 files for review.
- Manual conversion instructions for editors that do not recognize WebM alpha.

## Workflow Summary

1. Parse the SRT file and determine the full video duration.
2. Group the transcript into 6 to 12 narrative beats.
3. Create or update `DESIGN.md` before writing composition HTML.
4. Build a transparent HyperFrames overlay at the target resolution.
5. Reserve presenter and caption safe areas.
6. Validate with HyperFrames lint and inspect.
7. Render the overlay and report conversion commands.

## Safe Areas

For vertical `1080x1920` videos, the skill assumes editor-added captions sit around one quarter up from the bottom, near `y=1440`. It keeps the approximate band from `y=1320` to `y=1580` mostly clear of opaque panels, large text, counters, and major animated cards.

For other resolutions, the caption band is centered near `height * 0.75`, with about `height * 0.07` reserved above and below.

## Render Commands

Render a transparent WebM:

```bash
npx --yes hyperframes render --format webm --quality draft --fps 24 --workers 2 --output renders/overlay.webm
```

Convert the WebM alpha overlay into a smaller `qtrle` alpha MOV:

```bash
ffmpeg -c:v libvpx-vp9 -i renders/overlay.webm \
  -c:v qtrle -pix_fmt argb \
  renders/overlay_qtrle_alpha.mov
```

If an editor shows WebM alpha as black, it may not support WebM alpha. In that case, use the `qtrle` alpha MOV workflow, or use a black-background overlay with Screen or Lighten blend mode.

## Installation

Copy this folder into your Codex skills directory:

```text
~/.codex/skills/talking-head-overlay-animation
```

Restart Codex after installation so the skill metadata is reloaded.

## Trigger

Use this skill when the user provides a talking-head script, SRT file, subtitle timeline, or asks for motion graphics, video packaging, transparent overlay assets, or non-composited animation files for recorded speaker footage.
