---
name: ai-video-storyboard
description: Turn an approved micro-drama script into a storyboard of one still per shot, generated with the md_stills_maker Blocks agent from the episode's visual bible plates, checked, shown on a stills review page, and reworked shot by shot until the operator approves every frame. Use when the operator says "storyboard the episode", "make the stills", "rerun these shots", or pastes a stills fix list.
---

# Storyboard (one still per shot)

Produces `frames/<SHOT_ID>.png`, one approved still per shot, which become the first frame of every clip. Everything about the look comes from the episode's visual bible; nothing is hard-coded here.

Two modes:
- **full** (default): every shot in the approved script, at the bible's stills size and normal quality. This is the gate before clips.
- **rough**: about six key beats at low quality, to check the brief's story before the script is final. Rough frames go to `storyboard/` and never to `frames/`.

## When to use

- The script is approved and the bible step is approved or skipped.
- The operator pastes a stills fix list, or asks to rerun named shots (rerun only those ids).
- Rough mode: the operator wants a quick visual pass on a brief.

## Inputs to ask for

| Input | Required | If missing |
| --- | --- | --- |
| Episode folder and `episode.json` | yes | Ask. |
| `episode.md` (shot list, durations, voice-over) | yes | Stop: run the script step first. |
| `shot-prompts.json` | yes (full) | Stop. For rough mode, write prompts from the brief and label them derived. |
| Bible at the pinned ref | yes | From `episode.json`. Check that the working tree matches `pinned_ref`; if not, ask. |
| Shot ids to rerun | no | Default is every shot not yet approved. |

Each entry in `shot-prompts.json` should have: `id`, `prompt` (action and staging in plain words), `framing`, and `entities` as ids with an optional plate (`[{"id": "mara", "plate": "profile"}, {"id": "cafe"}]`). If an entry names a file path instead of an id, or names an id that is not in `registry.json`, stop and report it: the entity needs `ai-video-visual-library` first.

## Tools needed

- The visual bible: read its style file (`bible.config.json` or `style.json`) and `registry.json` directly. If the bible has `scripts/bible.py`, its `shot "<action>" <ids…>` command writes a correct request for one still and is the reference for the prompt layout.
- The Blocks agent `md_stills_maker`, called with the [Blocks caller skill](https://github.com/CagedEther/blocks-caller-skill/blob/main/blocks-caller/SKILL.md). Run `--inspect` first and map the prompt, size, quality and reference images onto the card's inputs. Save artifacts with `--output-dir`.
- Python with Pillow for the background check (or the kit's `checks`).
- A review page built as described in the README.

## Procedure

1. **Gate.** `steps.script` approved and `steps.bible` approved or skipped. Otherwise stop and say which step is missing.
2. **Load the bible** at the pinned ref: style block (`prompt_prefix`, `prompt_suffix`), background (`fixed`, `rgb`, `label`), stills aspect and size, forbidden list, style plates, and the registry.
3. **Build one request per shot.** For each shot id:
   - Prompt, in this order: the bible's style block; the shot's framing and action from `shot-prompts.json`; for each entity, its label and its required and forbidden marks from the registry; the exact background sentence when `fixed`; the bible's suffix and forbidden list.
   - References: the bible's style plates (role `style`), then each entity's plate (anchor unless the shot names another), each with the entity's display name as label and its kind as role. Up to 8 as files (`ref_1`…`ref_8`), up to 16 in total. If a shot needs more, drop style plates first and say so.
   - `size` from the bible's `image_sizes.stills`, `n` = 1 (2 for a flagged rerun), `quality` medium for full, low for rough.
   - Save it as `stills/requests/<SHOT_ID>.json` with the list of files to attach.
4. **Cost check.** "N stills, M calls, quality Q". Then proceed.
5. **Generate one call at a time.** Save every take to `stills/raw/<SHOT_ID>_t<k>.png` and the result JSON (no base64) next to it.
6. **Check each take.**
   - Background: when the bible's background is fixed, sample the frame's border and corners; flag the take if they are not within a small tolerance of `background.rgb`. If the bible ships a normaliser, run it; otherwise flag, never repaint silently.
   - Size and aspect match the bible.
   - By eye: each entity has its required marks and none of its forbidden ones, the right number of people, no text, logo or border, the action matches the shot.
   - A failing take gets one automatic retry with a tightened prompt. Record pass or fail and why in `reports/stills-report.md`.
7. **Package.** Copy the best take of each shot to `frames/<SHOT_ID>.png`. Set the shot's status to `in_review` in `episode.json` → `steps.stills.shots`.
8. **Review page.** Build `stills-review.html` at the episode root (picture, shot id and time range, chips, visual guidance, voice-over, shot and motion prompts collapsed, Needs fix and note, Copy fix list). Keep the notes key `ai-video-<series>-<episode>-stills-v1` across rebuilds. Confirm the shot count and total time printed match `episode.md`. Send the operator the path.
9. **Apply feedback.** Parse the pasted fix list (`SHOT_ID: note`) or "all approved". Unflagged shots become `approved`. Log every note in `feedback.md`, edit only the flagged shots' prompts (or the entity's plate choice), rerun only those ids from step 5 with n = 2, and rebuild the page. Show every take of a reworked shot.
10. **Close.** When every shot is approved, set `steps.stills.status` to `approved`, log it, and tell the operator: shot count, any shots that took several rounds, and "next: ai-video-clips".

## Output

- `stills/requests/`, `stills/raw/` (every take and its result JSON), `frames/<SHOT_ID>.png`
- `reports/stills-report.md` (per shot: takes, checks, notes)
- `stills-review.html`, updated `episode.json`, `log.md`, `feedback.md`
- Rough mode: `storyboard/<n>.png` and `storyboard/sheet.png` (a contact sheet), no gate

## Guardrails

- Every entity comes from its bible plate; never let a shot invent a second design. Unknown entity ids stop the run.
- Never edit the approved `episode.md`; if the review builder needs another layout, make a review-input copy.
- Never repaint or crop a still to pass a check without saying so.
- Clips never start until every still is approved.
- No extra paid generation beyond the stated batch without a yes. No secrets.

## Done checklist

- [ ] Script and bible gates checked; bible matches the pinned ref
- [ ] One request per shot built from the bible, with labelled references
- [ ] Cost stated; calls made one at a time; every take saved
- [ ] Background, size and marks checked; report written
- [ ] `frames/` holds one still per shot; review page count and time match the script
- [ ] Fix list applied to flagged ids only; notes logged
- [ ] Every still approved and recorded; the operator told the next step
