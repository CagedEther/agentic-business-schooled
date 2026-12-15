---
name: ai-video-brief
description: Turn the operator's idea for a short AI-animated episode into a structured episode brief (Follows, Opening hook, Setup, Development, Turn, Cliffhanger, Leave them knowing) and a rough six-frame storyboard for review before scripting, using the active visual bible's cast and plates. Use when the operator says "start an episode", "write a brief", or gives an idea for an episode.
---

# Episode brief and rough storyboard

Produces `brief.md` and a rough storyboard in the episode folder. It drafts only; the operator approves both before `ai-video-script` runs.

## When to use

- The operator has an idea or premise for a new episode.
- The operator sends notes on a brief or storyboard already drafted.

## Inputs to ask for

| Input | Required | If missing |
| --- | --- | --- |
| The idea or premise, and anything the episode must or must not reveal | yes | Ask. |
| Series and episode id (for example `my-series`, `E01`) | yes | Ask, and create the episode folder (see README). |
| Format: target length (default about 110 seconds), 9:16, voice-over only or dialogue, tone | yes | Propose the defaults and ask once. |
| The active visual bible (registry of cast ids and reference plates) | yes | Ask which bible. Never assume a style. |
| Standalone or part of a series with continuity | yes | Ask; do not assume. |

## Tools needed

- The visual bible's `registry.json` and plates.
- For the rough storyboard: the assistant's own image generation with the bible's plates as references, or the Blocks agent `md_stills_maker` through the [Blocks caller skill](https://github.com/CagedEther/blocks-caller-skill/blob/main/blocks-caller/SKILL.md) (or `ai-video-storyboard` in rough mode).

## Procedure

1. **Set up the episode.** Create the episode folder and `episode.json` if they do not exist (see README), with the bible path and pinned ref.
2. **Read** the idea and the bible's registry. Ask for anything missing rather than assuming a length, format or style.
3. **Draft the brief** in `brief.md`:
   - `episode_number`
   - `notes`: length, voice-over only or dialogue, what to leave out, tone
   - `brief`: Follows / Opening hook / Setup / Development / Turn / Cliffhanger / Leave them knowing
   Name characters by cast id. Do not describe hair, clothes, furniture or props; the pictures carry those. Build real tension: a deadline, a near miss and an inner cost. Keep the story self-contained unless the operator says otherwise.
4. **Draft a rough storyboard**: about six frames, one per beat, each with the beat, what is on screen, shot type and the voice-over line, in `storyboard/storyboard.md`.
5. **Draw the frames** (optional, ask first if it costs money): low quality, with the bible's plates as references, saved to `storyboard/<n>.png` plus a contact sheet. Check each frame against the plates and the bible's forbidden list.
6. **Present** the brief and storyboard. Set `steps.brief.status` to `in_review` and stop. Apply the operator's notes and redraft until approved.
7. **Close.** On approval set `steps.brief.status` to `approved`, log it, and tell the operator "next: ai-video-script".

## Output

- `brief.md`, `storyboard/storyboard.md`, optional `storyboard/*.png`
- Updated `episode.json`, `log.md`, `feedback.md`

## Guardrails

- Draft only. Nothing goes to scripting before the operator approves.
- Use only cast ids and plates from the active visual bible.
- No paid image generation without the operator's yes. Never publish, post or store secrets.

## Done checklist

- [ ] Idea, format and active visual bible confirmed; episode folder set up
- [ ] Brief follows the sections and names cast by id
- [ ] Story has a deadline, a near miss and an inner cost
- [ ] Rough storyboard drafted (frames drawn only with a yes)
- [ ] Operator's approval recorded; told "next: ai-video-script"
