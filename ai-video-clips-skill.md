---
name: ai-video-clips
description: Animate every approved storyboard still of a micro-drama episode into a short vertical clip with the md_clips_animator Blocks agent (Runway Kling 4 or Seedance 2.5, or xAI Grok), using the episode's motion prompts and the visual bible's motion rules, check each clip, show them on a clips review page, re-roll flagged shots, then render approved drafts at final resolution. Use when the operator says "make the clips", "animate the stills", "rerun these clips", or pastes a clips fix list.
---

# Clips (image to video)

Produces `clips/<SHOT_ID>.mp4`, one approved clip per shot, animated from `frames/<SHOT_ID>.png`. Motion rules come from the episode's visual bible; the model and resolutions come from `episode.json`.

## When to use

- Every still is approved (`steps.stills.status` is `approved`).
- The operator pastes a clips fix list or names shots to rerun (rerun only those ids).
- The operator approves the drafts and wants the final render.

## Inputs to ask for

| Input | Required | If missing |
| --- | --- | --- |
| Episode folder, `episode.json` | yes | Ask. |
| `frames/<SHOT_ID>.png` for every shot | yes | Stop: storyboard not done. |
| `motion-prompts.json` (per shot: `id`, `motion`, cut `duration`, optional `generate_seconds`, optional `camera`) | yes | Stop: script step owns it. |
| Bible at pinned ref: `motion_rules`, `aspect.clips`, `clips` (width, height, duration, fps), background | yes | From `episode.json`. |
| Video plan in `episode.json` → `generators.video` | yes | Propose one (below) and ask once. |

`generators.video` shape:

```json
{ "agent": "md_clips_animator",
  "draft": { "model": "grok_video_lite", "resolution": "draft" },
  "final": { "model": "grok_video_lite", "resolution": "full" },
  "takes": 1, "max_rerolls": 2 }
```

Plans that work today (5-second clip from a still):
- **Cheapest:** Grok Lite drafts at 480p (about $0.11), finals at 720p `hd` ($0.16) or 1080p `full` ($0.71).
- **Kling 4 at full only:** 1080x1920 for about 118 Runway credits ($1.18). No drafts, so no draft-to-final mismatch. Kling rejects a seed (never send one) and always returns audio (strip it).
- **Seedance 2.5:** draft 480p about 100 credits, full about 340. Repeatable with a seed.

## Tools needed

- The Blocks agent `md_clips_animator`, called with the [Blocks caller skill](https://github.com/CagedEther/blocks-caller-skill/blob/main/blocks-caller/SKILL.md). Run `--inspect` first and map the still, the prompt and the options (`model`, `resolution`, `duration`, `clipType: image`, `fit: none`, `microDramaRules: false`) onto the card's inputs. Save artifacts with `--output-dir`.
- ffmpeg and ffprobe for checks and audio stripping. If they are not installed, ask before installing them.
- Python with Pillow for frame checks. Build the review page as described in the README.

## Procedure

1. **Gate.** All stills approved. Every shot id in `motion-prompts.json` has a frame, and the other way round. Report mismatches and stop.
2. **Format check.** The agent outputs 9:16 only. If the bible's `aspect.clips` is not 9:16, stop and say so rather than let it crop. Check each frame is already 9:16 (then send `fit: none`); otherwise ask before cropping.
3. **Build prompts.** For each shot: the motion line, then the camera (default: locked-off camera), then the bible's `motion_rules`. Send `microDramaRules: false` so the rules come from the bible. Duration: `generate_seconds`, else 5 when the cut is 5 s or less, else the cut length rounded up, capped at 8. Save to `clips/motion-used.json`.
4. **Cost check.** "N clips × model × resolution × seconds ≈ cost". Then proceed.
5. **Generate one call at a time.** Never in parallel. For each shot, save the MP4 at once to `clips/takes/<SHOT_ID>_t<k>.mp4` and the result JSON as a sidecar (model, exact prompt sent, seed if any, task id, estimated credits or `costUsd`, sizes). Strip audio (`ffmpeg -i in.mp4 -an -c:v copy out.mp4`). On an error code, log it and continue with the next shot; retry `rate_limited` and `timeout` once after a pause.
6. **Check each take.**
   - Format: duration, width and height, fps against the plan.
   - Background drift: when the bible's background is fixed, sample frames at 2 fps and compare border pixels to `background.rgb`.
   - Excess motion and redraw: compare sampled frames with the still; flag large changes outside the moving subject.
   - By eye from a contact strip (still plus 2 fps frames): mouths closed, no new people or objects, no line redraw, identity holds, motion matches the line.
   - A failed take is re-rolled with a tightened line (same still), up to `max_rerolls`. Keep every take.
7. **Package.** Copy the chosen take to `clips/<SHOT_ID>.mp4`; earlier takes to `clips/first-pass/`. Write `reports/clips-report.md` (per shot: takes, seed, checks, cost, reasons) and `clips/contact-sheet.png`.
8. **Review page.** Build `clips-review.html` at the episode root: clip looped and muted with the still as poster, **Loop the cut** on, motion line sent in front (original collapsed if it differs), earlier takes beside it, Needs fix and note, Copy fix list with seeds. Notes key `ai-video-<series>-<episode>-clips-v1`. Confirm "N of N clips" and total time. Send the operator the path and the batch cost so far.
9. **Apply feedback.** Parse the fix list. Unflagged shots become `approved` (as drafts if the plan has a final pass). Log notes in `feedback.md`, adjust only flagged lines, rerun only those ids (show every take), rebuild the page.
10. **Final render** (only when the plan's final differs from the draft). After every draft is approved, state the cost, render each approved shot at final resolution (same seed where the model takes one), run step 6 checks, and put the finals in `clips/`, keeping drafts in `clips/drafts/`. Rebuild the page for a quick second look, since a re-render can differ from the approved draft.
11. **Close.** When every final clip is approved, set `steps.clips.status` to `approved`, log the total cost, and tell the operator "next: ai-video-assembly".

## Output

- `clips/<SHOT_ID>.mp4` (approved), `clips/takes/`, `clips/first-pass/`, `clips/drafts/`, `clips/motion-used.json`, sidecars
- `reports/clips-report.md`, `clips/contact-sheet.png`, `clips-review.html`
- Updated `episode.json` (per-shot status, cost), `log.md`, `feedback.md`

## Guardrails

- Animate only approved stills. Never change a still or a motion line to hide a failure; show every take.
- Small motion, mouths closed, unless the bible says otherwise.
- One Blocks call at a time. No seed for Kling.
- No model, resolution or take count beyond the stated batch without the operator's yes. No secrets.
- Stop after the clips: no editing, music or publishing.

## Done checklist

- [ ] Stills gate checked; frames and motion ids match; aspect is 9:16
- [ ] Prompts built from motion line + bible motion rules; saved to `motion-used.json`
- [ ] Cost stated; calls made one at a time; every take saved with a sidecar; audio stripped
- [ ] Format, background and motion checks run; failures re-rolled at most twice
- [ ] Review page sent; fix list applied to flagged ids only
- [ ] Final render done and re-checked (if the plan has one)
- [ ] Every clip approved; total cost logged; the operator told the next step
