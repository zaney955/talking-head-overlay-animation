---
name: talking-head-overlay-animation
description: Generate HyperFrames transparent overlay animations for talking-head videos from SRT subtitles, transcript timing, and video resolution. Use when the user provides a talking-head script, SRT file, subtitle timeline, or asks for motion graphics, video packaging, transparent overlay assets, or non-composited animation files for a recorded speaker video.
---

# Talking-Head Overlay Animation

## Purpose

Create a HyperFrames project that turns a talking-head video's SRT timeline into a transparent motion-graphics overlay. The default deliverable is an overlay asset, not a final composite with the user's original video.

Use the original video only as layout reference or optional preview scaffolding when the user explicitly provides it. Do not bake the original video into the final output unless the user explicitly asks for a composite render.

## Inputs

Collect or infer:

- SRT path or subtitle content.
- Video resolution and orientation, such as `1080x1920` vertical or `1920x1080` horizontal.
- Intended platform, such as Douyin, Reels, Shorts, Bilibili, or YouTube.
- Presenter position: centered, left, right, full-body, or unknown.
- Whether editor-added captions will be used. If unknown, assume yes.
- Optional original video path for layout reference only.

If only SRT and resolution are available, proceed with conservative safe-area assumptions instead of blocking.

## Output Contract

Default output:

- A HyperFrames project folder.
- A transparent overlay render, preferably WebM with alpha:
  `npx hyperframes render --format webm --quality draft --fps 24 --workers 2 --output renders/<name>_overlay.webm`
- An optional MP4 preview, clearly labeled as preview-only.
- Final delivery notes with manual conversion commands for:
  - rendering a transparent WebM overlay
  - converting the overlay to a smaller `qtrle` alpha MOV when the editor does not recognize WebM alpha

Do not automatically:

- Composite the overlay onto the original talking-head video.
- Add the original video as a base render layer.
- Export a final talking-head MP4.

Only create a final composite after explicit user approval. The user may need to align, replace, or continue editing the base footage manually.

## Workflow

1. Read the SRT.
   - Parse timestamps and subtitle text.
   - Determine total duration from the final subtitle end time.
   - Group the transcript into 6 to 12 narrative beats, not one animation per subtitle line.

2. Understand the content.
   - Identify the hook, context, evidence, conflict, turning point, rules, and closing question.
   - Extract visualizable material: numbers, comparisons, decisions, mistakes, rules, labels, flows, screenshot cues, and progress beats.
   - If the content is about public startup trials, preserve the user's position as a recorder of real experiments. Do not turn the speaker into a guru, mentor, or success-case authority unless the script explicitly does so.

3. Design the overlay.
   - Create or update `DESIGN.md` before writing composition HTML.
   - Build exactly for the requested resolution.
   - Reserve presenter safe area so the face, torso, and main gestures remain readable.
   - Reserve caption safe area by default. Talking-head captions often sit about one quarter up from the bottom.
   - Never show safe-area labels, debugging text, filenames, local paths, or production notes in the final visual.
   - Use overlays only when they add a second-read layer beyond the spoken words.

4. Write HyperFrames.
   - Scaffold new projects with `npx hyperframes init <project-name> --non-interactive`.
   - Use `data-composition-id`, `data-start`, `data-duration`, and `data-track-index` correctly.
   - Keep video and audio media out of the default overlay render unless explicitly requested.
   - Use finite GSAP repeats only. Do not use `repeat: -1`.
   - Register all timelines synchronously in `window.__timelines`.

5. Validate and preview.
   - Run `npx hyperframes lint`.
   - Run `npx hyperframes inspect` or `npm run check` when available.
   - Start preview only when useful, and report the Studio URL if started.
   - Fix track overlaps, missing timelines, text overflow, and off-canvas content before delivery.

6. Render the overlay.
   - Prefer transparent WebM for editable overlays.
   - If the editor shows a black background, explain that it may not support WebM alpha. Offer `qtrle` alpha MOV conversion, or a black-background overlay with Screen or Lighten blend mode.

## Visual Rules

Prioritize:

- Sparse, high-signal motion graphics.
- Beat markers, numbers, comparison cards, simple diagrams, arrows, progress rails, and short labels.
- Layouts that keep the presenter's face, body, and caption area readable.
- Visual structure that complements the speech instead of repeating it.

Avoid:

- Repeating every spoken sentence as on-screen text.
- Full caption layers unless the user requests them.
- Production labels, debug marks, filenames, local paths, and internal IDs.
- Top bars or watermarks that expose local project context.
- Generic neon technology styling when the video is reflective, documentary, or creator-led.
- Cards or title blocks that cover the presenter's face or caption area for long durations.

## Text Rules

Use on-screen text as editorial emphasis:

- Keep most text under 12 Chinese characters or 6 English words per element, depending on the video's language.
- Use one key phrase per beat.
- Turn repeated spoken ideas into numbers, comparisons, rules, flows, or diagrams.
- Remove duplicate text when the speech already carries the meaning.

Use captions only when explicitly requested. If captions are added, keep them on a separate layer and keep them concise.

## Safe-Area Strategy

Reserve three practical zones before placing graphics:

- Presenter safe area: where the speaker's face, torso, and main gestures likely sit.
- Caption safe area: where editor-added captions are likely to appear.
- Overlay action area: the remaining top band, side margins, and non-caption lower edges.

For vertical `1080x1920` videos, assume the caption baseline sits about one quarter up from the bottom, around `y=1440` from the top. Keep the approximate band from `y=1320` to `y=1580` mostly clear of opaque panels, large text, counters, and major animated cards unless the user confirms there will be no captions. Hairlines, tiny edge accents, and brief low-opacity motion may pass through only if they do not reduce caption readability.

For other resolutions, apply the same rule proportionally: center the caption band near `height * 0.75`, with about `height * 0.07` reserved above and below that center.

When presenter position is known:

- Centered presenter: keep the central 55% to 70% mostly clear. Place graphics in the top band, side margins, and non-caption lower edges.
- Left presenter: reserve the left and center-left area. Place graphics on the right and outside the caption band.
- Right presenter: reserve the right and center-right area. Place graphics on the left and outside the caption band.

When presenter position is unknown:

- Use top bands, side margins, and edge accents.
- Place major cards above the head area or outside the caption band.
- Avoid large opaque center panels.

Safe areas may be represented in code comments, but must never be visible in the final render.

## HyperFrames Tracks

Use this pattern for overlay-only projects:

- Track 0: persistent viewer-facing shell, edge rules, progress rail, or decorative layer.
- Track 1: beat-level motion scenes.
- Track 2: optional concise captions or callouts.

If the user explicitly asks for a composite preview:

- Track 0: muted base video.
- Track 1: overlay shell.
- Track 2: beat-level scenes.
- Track 3: captions or callouts.
- Track 4: separate audio.

In HyperFrames, video must use `muted playsinline`; audio must be a separate `<audio>` element.

## Render Scripts

Add scripts like:

```json
{
  "scripts": {
    "dev": "npx --yes hyperframes preview",
    "check": "npx --yes hyperframes lint && npx --yes hyperframes validate && npx --yes hyperframes inspect",
    "render:overlay": "npx --yes hyperframes render --format webm --quality draft --fps 24 --workers 2 --output renders/overlay.webm",
    "render:preview": "npx --yes hyperframes render --quality draft --workers 2 --output renders/preview.mp4"
  }
}
```

Use draft quality while iterating. Use standard or high quality only after layout and timing are accepted.

## Manual Conversion Notes

Always include a short manual conversion block in the final response after generating animation files. Adapt filenames to the actual project.

Render a transparent WebM from the HyperFrames project:

```bash
npx --yes hyperframes render --format webm --quality draft --fps 24 --workers 2 --output renders/overlay.webm
```

Convert a transparent WebM into a smaller `qtrle` alpha MOV:

```bash
ffmpeg -c:v libvpx-vp9 -i renders/overlay.webm \
  -c:v qtrle -pix_fmt argb \
  renders/overlay_qtrle_alpha.mov
```

When reporting these commands, state the practical boundary: if an editor shows WebM alpha as black, the editor may not support WebM alpha. In that case, use `qtrle` alpha MOV, or use a black-background overlay with Screen or Lighten blend mode.

## Delivery Notes

Report:

- Project folder path.
- Main composition file path.
- Preview URL if a server is running.
- Overlay render path if rendering succeeded.
- Any alpha-channel or editor-compatibility limitation.
- Manual commands for rendering WebM and converting to `qtrle` alpha MOV.

If the user asks how to use the overlay, explain:

- Put the original talking-head video on the lower track.
- Put the transparent overlay render on the upper track.
- Align both at `00:00:00`.
- If transparent areas appear black, the editor may not support that alpha format. Use `qtrle` alpha MOV, or continue with a user-approved final composite workflow.
