---
name: ai-video-assembly
description: Assemble a micro-drama episode's approved clips into a vertical rough cut with ffmpeg, trimming each clip to its cut length in shot-list order, adding the voice-over recording and captions when available, and packaging everything for the operator's final edit (Canva or another editor). Use when every clip is approved and the operator says "assemble the episode", "make the rough cut", or "hand off the clips".
---

# Assembly (rough cut and handoff)

Produces a rough cut and a handoff package in `handoff/`. The rough cut proves timing and shot order; the operator does the final edit, music and publishing. Size, frame rate and background come from the episode's visual bible.

## When to use

- `steps.clips.status` is `approved`.
- The operator has recorded the voice-over and wants it laid against the picture.
- The operator asks for the handoff package only (skip the rough cut).

## Inputs to ask for

| Input | Required | If missing |
| --- | --- | --- |
| Episode folder, `episode.json` | yes | Ask. |
| `clips/<SHOT_ID>.mp4` for every shot (approved) | yes | Stop: run ai-video-clips. |
| `episode.md` shot list (order and cut length per shot) and voice-over lines `[mm:ss] text` | yes | Stop: the script owns them. |
| Voice-over recording (`audio/voiceover.wav` or `.m4a`) | no | Build a silent cut with captions from the script timings, and say so. |
| Music or sound bed | no | Never add one unless the operator supplies the file. |
| Burned-in captions | no | Default off: deliver `.srt` beside the video. |
| Bible: `clips.width`, `clips.height`, `clips.fps`, `background.rgb` | yes | From the pinned bible. |

## Tools needed

- ffmpeg and ffprobe. If they are not installed, ask before installing them (`brew install ffmpeg` on macOS, `winget install ffmpeg` on Windows).

## Procedure

1. **Gate.** Every clip approved; every shot in the shot list has a clip. Report gaps and stop.
2. **Edit decision list.** From `episode.md`, write `handoff/shot-order.csv`: order, shot id, scene, cut seconds, timeline in and out, source clip, source length. Total must match the script's runtime. Flag any shot whose cut is longer than its clip (it will hold the last frame).
3. **Conform each shot** (into `handoff/work/`), in order:
   ```bash
   ffmpeg -y -i clips/SHOT.mp4 -an \
     -vf "scale=W:H:force_original_aspect_ratio=decrease,pad=W:H:(ow-iw)/2:(oh-ih)/2:color=0xRRGGBB,fps=FPS,tpad=stop_mode=clone:stop_duration=HOLD" \
     -t CUT -c:v libx264 -pix_fmt yuv420p -crf 18 handoff/work/NN_SHOT.mp4
   ```
   `W`, `H`, `FPS` and the pad colour come from the bible; `HOLD` is the cut minus the clip length (0 when the clip is long enough).
4. **Join.** Write `handoff/work/list.txt` (`file 'NN_SHOT.mp4'` per line) and run `ffmpeg -y -f concat -safe 0 -i list.txt -c copy picture.mp4`. Check the duration with ffprobe against the EDL total.
5. **Captions.** Build `handoff/<EP>-captions.srt` from the voice-over lines: each `[mm:ss]` line runs until the next one starts (the last one until the end), split lines over about 42 characters. Label them as script timings, not the recorded read.
6. **Voice-over** (if supplied). Mux it: `ffmpeg -y -i picture.mp4 -i audio/voiceover.wav -map 0:v -map 1:a -c:v copy -c:a aac -b:a 192k handoff/<EP>-rough-cut.mp4`. If the read is longer than the picture, report by how much and which scenes run long; do not stretch shots without the operator's say. Without a recording, copy `picture.mp4` to `handoff/<EP>-rough-cut-silent.mp4`.
7. **Burned captions** only if asked: `-vf subtitles=<EP>-captions.srt` into a separate `<EP>-rough-cut-captioned.mp4`.
8. **Package.** In `handoff/`: the rough cut, `.srt`, `shot-order.csv`, `voiceover-script.md` (the voice-over text with timings), and `<EP>-clips.zip` (approved clips named `NN_SHOT_ID.mp4` so they sort in order for Canva), optionally the approved stills. Delete `handoff/work/` only after the operator approves.
9. **Review.** Tell the operator the rough cut path, runtime, any held frames or timing gaps, and what is in the package. The operator approves or sends notes (a shot to swap, a cut length to change). Apply notes to the EDL and rebuild; a clip change goes back to ai-video-clips.
10. **Close.** On approval set `steps.handoff.status` to `approved`, log it, and stop. Final edit, music, export and publishing are the operator's.

## Output

- `handoff/<EP>-rough-cut.mp4` (or `-silent.mp4`), optional `-captioned.mp4`
- `handoff/<EP>-captions.srt`, `shot-order.csv`, `voiceover-script.md`, `<EP>-clips.zip`
- Updated `episode.json`, `log.md`

## Guardrails

- Use only approved clips, in shot-list order. Never re-generate a clip here.
- Never add music, sound effects or titles that the operator did not supply or ask for.
- Never upload, post or publish the cut anywhere. Files stay in the episode folder unless the operator asks to move them.
- No paid tools; no secrets.

## Done checklist

- [ ] Clips gate checked; every shot has an approved clip
- [ ] `shot-order.csv` written; total matches the script runtime
- [ ] Every shot conformed to the bible's size, fps and background; holds flagged
- [ ] Picture joined and its duration checked
- [ ] Captions built from script timings and labelled as such
- [ ] Voice-over muxed (or silent cut made and said so); timing gaps reported
- [ ] Package complete; the operator told what is in it; approval recorded; nothing published
