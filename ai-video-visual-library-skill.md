---
name: ai-video-visual-library
description: Build or extend a micro-drama episode's visual bible (the visual library) by drafting specs and generating up to three candidate plates per new character, wardrobe look, location or prop with the md_stills_maker Blocks agent, showing them on a plates review page, and promoting the operator's pick into the bible. Use when a script introduces new entities, when starting a new show's bible, or when the operator says "build the visual library", "make plates for…", or "add X to the bible".
---

# Visual library (visual bible plates)

Produces approved reference plates and specs in the episode's visual bible, so every later still and clip draws each entity the same way. The bible is whatever folder `episode.json` → `bible.path` names; it needs a style file, `registry.json` and `marks.md`, and may include the `scripts/bible.py` helper. Read the bible's `README.md` for the full how-to; this skill runs that process for one episode's new entities.

## When to use

- The approved script's **Visual bible** section lists new entities (characters, wardrobe looks, locations, props).
- The operator names entities to add ("add a lighthouse keeper and her lamp to the bible").
- A new show has no bible yet (bootstrap mode, below).
- Skip, and set `steps.bible.status` to `skipped`, when the script needs nothing new.

## Inputs to ask for

| Input | Required | If missing |
| --- | --- | --- |
| Episode folder | yes | Ask. Read `episode.json`. |
| Bible path and pinned ref | yes | From `episode.json`. If absent, ask which bible; never assume DSE. |
| New entities: id, kind, name, one-line description, who wears it (wardrobe) | yes | Derive from `episode.md` → Visual bible section and show the list for the operator's OK. |
| Extra angles a shot needs (profile, full body) | no | Read the shot list; propose only angles a shot actually uses. |
| Approval of the script | yes | Refuse to start unless `steps.script.status` is `approved` (or the operator is adding entities outside an episode). |

Never invent marks that clash with `marks.md`. Never reuse a plate from another show.

## Tools needed

- The bible's helper, if it has one: `python3 scripts/bible.py` (`check`, `new`, `prompt`, `pick`, `build`, `shot`), run from the bible root. If the bible has no helper (the [DSE example](https://github.com/CagedEther/dse-visual-bible) has none), do each step by hand: write the spec, build the prompt from the style block and the spec, save the picked plate in the entity's folder, and add the entity to `registry.json` and `marks.md`.
- Image generator: the Blocks agent `md_stills_maker`, called with the [Blocks caller skill](https://github.com/CagedEther/blocks-caller-skill/blob/main/blocks-caller/SKILL.md). Run `--inspect` first. `bible.py prompt` writes a request JSON in that agent's shape plus the list of files to attach as `ref_1`…`ref_8`.
- A plates review page built as described in the README.
- git, for a local commit in the bible. Push needs a separate yes.

If `md_stills_maker` fails, stop and report the error code. Do not switch to another paid image tool without a yes.

## Procedure

1. **Gate and load.** Check the gate. `cd` to the bible and run `python3 scripts/bible.py check`. If it reports placeholders or a stale registry, show the problems and stop until fixed (or the operator says go).
2. **Confirm the list.** Show the entities to make (id, kind, name, description, wearer) and the angles needed. Characters first, then wardrobe, then locations and props. Check each proposed required mark against `marks.md`; propose marks that no other entity owns.
3. **Draft specs.** For each entity: `python3 scripts/bible.py new <kind> <id> --name "<Name>" --episode <EP>`, then fill Identity, Required marks and Forbidden marks in `_drafts/<id>/spec.md` (and `wearer:` for wardrobe). Put the draft specs in the review page so the operator can edit the wording too.
4. **Cost check.** Say how many images will be made (3 per entity plus any angles) at the plate size and quality. Then proceed.
5. **Generate candidates, one call at a time.** `python3 scripts/bible.py prompt <id>` writes `_drafts/<id>/request-<plate>.json`, named after the kind's default plate (`request-front.json` for characters, `request-look.json` wardrobe, `request-establishing.json` locations, `request-insert.json` props), with n = 3 and style plates attached (for wardrobe the wearer's plate too). It refuses to run while the spec or the bible's `prompt_prefix` still has `<placeholders>`. Send it to `md_stills_maker` with each listed file in its slot. Save results as `_drafts/<id>/a.png`, `b.png`, `c.png` and the agent's `result` JSON as `_drafts/<id>/result.json` (strip base64 image data).
6. **Self-check** each candidate before showing it: every required mark present, no forbidden mark, background matches the bible (`background.rgb` when `fixed`), no text, logos or borders, matches the style plates. Regenerate a failing candidate once; note what you saw.
7. **Plates review page.** Write `plates-review.html` at the episode root (copy candidates to `bible-candidates/<id>/` so paths resolve). One row per entity: the spec, candidates a/b/c, a pick control per entity, a note box, and **Copy picks** that outputs lines like `mara: b` or `mara: none — hair too long`. Send the operator the page path and how to use it.
8. **Apply picks.** Parse the operator's pasted picks. For each pick, `python3 scripts/bible.py pick <id> <a|b|c>`. For `none`, log the note in `feedback.md`, tighten the spec and go back to step 5 for that id only.
9. **Extra angles.** For each angle needed: `python3 scripts/bible.py prompt <id> --plate <angle>` (anchors the new image to the approved plate), (n = 1), generate, show, save the result directly as `<kind dir>/<id>/<angle>.png`, add the angle to `plates:` in the spec, then run `build`.
10. **Build and verify.** `python3 scripts/bible.py build` then `check` until OK. Optional: `python3 scripts/bible.py shot "<action>" <ids…>` for one or two test stills that put the new entities with existing cast (requests are written to `tests/<slug>.json`).
11. **Commit and re-pin.** Commit in the bible locally (`git add -A && git commit -m "Add <ids> for <EP>"`). Move `episode.json` → `bible.pinned_ref` to the new commit. Ask before any `git push`.
12. **Close the step.** Set `steps.bible.status` to `approved` with the picked ids, log it, and tell the operator: entities added, the commit, and "next: ai-video-storyboard".

### Bootstrap mode (no bible yet)

Copy an existing visual bible (for example https://github.com/CagedEther/dse-visual-bible) to a new folder named for the show, then walk the operator through its setup (format, background, palette, line, camera, motion, prohibited; style block; 3 to 6 style plates) before any entity. Each decision is the operator's; offer two or three options with a recommendation. Then continue at step 2 above.

## Output

- Bible: `<kind dir>/<id>/spec.md` (status approved) and anchor plate (`front`, `look`, `establishing`, `insert`), extra angles, rebuilt `registry.json`, `marks.md`, `index.html`, one local commit.
- Episode: `bible-candidates/<id>/a.png b.png c.png spec.md`, `plates-review.html`, updated `episode.json` (pin and step status), `log.md`, `feedback.md`.

## Guardrails

- Only entities that recur get plates. Crowds and passers-by never do.
- One design per thing: never create a second plate design for an entity that already has one; add an angle instead.
- No two characters share a required mark.
- Nothing in `_drafts/` is ever referenced by an episode.
- No push, publish or extra paid generation without the operator's yes. No secrets in files or chat.

## Done checklist

- [ ] Script approved (or standalone request confirmed) and bible `check` run
- [ ] Entity list and marks confirmed against `marks.md`
- [ ] Cost stated before generating; calls made one at a time
- [ ] Every candidate self-checked; plates review page sent
- [ ] Picks applied with `bible.py pick`; rejected ids reworked
- [ ] `build` and `check` pass; local commit made; episode re-pinned
- [ ] `episode.json`, `log.md`, `feedback.md` updated; the operator told the next step
