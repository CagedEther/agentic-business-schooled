---
name: ai-video-script
description: Turn an approved episode brief into a timed third-person voice-over, a shot list, one still prompt and one motion prompt per shot, and a Visual bible section listing any new entities, all following the active visual bible, then stop for the operator's approval. Use when the brief is approved and the operator says "write the script" or sends script notes.
---

# Episode script

Produces `episode.md`, `shot-prompts.json` and `motion-prompts.json` in the episode folder. The assistant writes the script itself; no hosted agent or outside model key is needed.

## When to use

- `steps.brief.status` is `approved`.
- The operator sends notes on a script already drafted (change the brief or notes first where the problem is the story).

## Inputs to ask for

| Input | Required | If missing |
| --- | --- | --- |
| Approved `brief.md` | yes | Stop: run `ai-video-brief`. |
| Active visual bible: registry of entity ids and plates, picture rules, style lock, motion rules | yes | From `episode.json`. Never assume a style. |
| Format rules: shot count range, seconds per shot (default 3 to 8), target total length, voice-over person (third person by default) | yes | Propose defaults and ask once. |

## Procedure

1. **Gate.** Brief approved. Otherwise stop and say so.
2. **Read** the brief, the bible's registry, picture rules and motion rules.
3. **Write a draft**: the full script in markdown, the still prompts and the motion prompts.
4. **Check the draft** and fix only what fails, up to three drafts:
   - Shot count within range; each shot one small action of a few seconds; total near the target.
   - Shot ids follow `ENN-SCnn-SHnn`; still and motion prompts cover the same shots in the same order.
   - Entity ids and style references come only from the bible. Anything new is listed in the Visual bible section, not invented in a prompt.
   - Every still prompt starts with `SUBJECT:`, states the aspect ratio and says `No text`.
   - Motion lines are small, use positive words only, keep mouths closed, and end with the camera (for example "Locked-off camera, minimal motion.").
   - The voice-over is third person and tells the story without describing the visuals.
5. **Save**:
   - `episode.md`: title, purpose, beats (hook, setup, development, turn, cliffhanger), `## Voice-over` with `[mm:ss]` lines, `## What the voice-over must not do`, shot list with ids and cut lengths, and a `## Visual bible` section with Characters / Scenes / Items tables (id, name, identity, required marks, forbidden marks, shots) or `None`.
   - `shot-prompts.json`: per shot `id`, `prompt`, `framing`, `entities` (ids with an optional plate).
   - `motion-prompts.json`: per shot `id`, `motion`, cut `duration`, optional `generate_seconds` and `camera`.
6. **Report** shot count, total seconds, drafts used and any check that still fails. Set `steps.script.status` to `in_review` and stop.
7. **Close.** On approval set `steps.script.status` to `approved`, log it, and tell the operator the next skill: `ai-video-visual-library` if the Visual bible section lists anything new, otherwise `ai-video-storyboard` (and mark `steps.bible` as `skipped`).

## Guardrails

- Stop at the script gate.
- Use only ids, plates and style references from the active visual bible.
- After approval, edit the script only for the operator's own changes or to point shots at newly approved plates.
- Never publish, post or store secrets.

## Done checklist

- [ ] Brief gate checked; bible read
- [ ] Draft checked; no more than three drafts
- [ ] `episode.md`, `shot-prompts.json`, `motion-prompts.json` saved
- [ ] Report sent; approval recorded; next skill named
