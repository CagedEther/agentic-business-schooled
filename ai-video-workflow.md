# AI video episode workflow

Six skills that let an AI coding assistant (Claude Code, Codex or Cursor) make a short, vertical (9:16) AI-animated episode of about 90 to 120 seconds, one gated step at a time. Each skill does one step and stops. It tells you what is ready to review and which skill comes next.

Guide: [Building a short AI-animated episode](https://agenticbusinessschooled.com/building-ai-animated-episode/). Example: [YouTube Short](https://youtube.com/shorts/F4liNjnaUCE).

## Five stages

| Stage | Skill | Makes | You approve | Runs on |
| --- | --- | --- | --- | --- |
| 1. Visual bible | [`ai-video-visual-library`](ai-video-visual-library-skill.md) | Candidate plates for new characters, wardrobe, places and props | One plate per entity | Blocks: `md_stills_maker` |
| 2. Story script | [`ai-video-brief`](ai-video-brief-skill.md), [`ai-video-script`](ai-video-script-skill.md) | Brief and rough storyboard, then voice-over, shot list, still and motion prompts | The brief, then the script | Your assistant |
| 3. Clip images | [`ai-video-storyboard`](ai-video-storyboard-skill.md) | One still per shot | Every still | Blocks: `md_stills_maker` |
| 4. Video clips | [`ai-video-clips`](ai-video-clips-skill.md) | One short clip per shot from its still | Every clip | Blocks: `md_clips_animator` |
| 5. Final video | [`ai-video-assembly`](ai-video-assembly-skill.md) | Rough cut, captions and the clips packed for editing | The rough cut | Your computer (ffmpeg) |

For a new series, set up the visual bible first. For each episode the order is: `ai-video-brief` → `ai-video-script` → `ai-video-visual-library` (only if the script lists new entities) → `ai-video-storyboard` → `ai-video-clips` → `ai-video-assembly`. Then you record the voice-over, finish the edit in Canva or another editor, and publish.

## Setup

Tell your assistant:

> Set up this folder for making short AI-animated episodes:
> 1. Install the skills from https://github.com/CagedEther/agentic-business-schooled (the six `ai-video-*-skill.md` files; this overview is `ai-video-workflow.md`).
> 2. Install the Blocks caller skill from https://github.com/CagedEther/blocks-caller-skill/blob/main/blocks-caller/SKILL.md and run its one-time setup.
> 3. Clone https://github.com/CagedEther/dse-visual-bible into a `visual-bible` folder.
>
> When you need my Blocks API key, open the file it goes in so I can paste it there.

Each skill is one file. Your assistant saves each `ai-video-<step>-skill.md` as a skill named `ai-video-<step>`:

| Tool | Location |
| --- | --- |
| Claude Code / Claude desktop | `~/.claude/skills/ai-video-<step>/SKILL.md` |
| Codex | `~/.codex/skills/ai-video-<step>/SKILL.md`, or reference them from the project's `AGENTS.md` |
| Cursor | `.cursor/rules/ai-video-<step>.mdc` in the project |

You need:

- A [Blocks](https://app.blocks.ai) account and an [API key](https://app.blocks.ai/manage/api-keys), plus an invite to the agents `md_stills_maker` and `md_clips_animator` (ask the agent owner). Never paste the key into the chat.
- A visual bible. The [DSE visual bible](https://github.com/CagedEther/dse-visual-bible) is a worked example to use as-is or copy.
- ffmpeg for checks and assembly (the skills ask before installing it).

## Rules every skill follows

- **One step per skill, run by hand.** A skill never starts the next one.
- **General, not tied to one show.** Style, background, aspect, sizes, motion rules and cast all come from the episode's visual bible.
- **Files are the source of truth.** Progress is in `episode.json`, actions in `log.md`, your notes in `feedback.md`.
- **Every gate is yours.** A skill won't start until the step before it is approved.
- **Costs up front.** Before any batch of images or clips, the skill states the count and the estimated cost. Running the step is your yes for that batch; more takes, higher resolution or a different paid model need a new yes.
- **Blocks calls one at a time**, never in parallel. Save outputs at once (video links expire).
- **Nothing is published, posted, pushed or paid for** beyond the stated batch without your yes. API keys are never printed or stored in project files.

## Episode folder

```
<series>/<episode-id>/
  episode.json      progress and settings
  brief.md          ai-video-brief
  storyboard/       ai-video-brief (rough frames)
  episode.md        ai-video-script
  shot-prompts.json, motion-prompts.json
  bible-candidates/, plates-review.html     ai-video-visual-library
  frames/, stills/, stills-review.html      ai-video-storyboard
  clips/, clips-review.html                 ai-video-clips
  handoff/          ai-video-assembly
  reports/, log.md, feedback.md
```

`episode.json` (minimal shape):

```json
{
  "series": "my-series",
  "episode": "E01",
  "bible": { "path": "../../visual-bible", "pinned_ref": "<git commit or tag>" },
  "generators": {
    "video": {
      "agent": "md_clips_animator",
      "draft": { "model": "grok_video_lite", "resolution": "draft" },
      "final": { "model": "grok_video_lite", "resolution": "full" },
      "takes": 1,
      "max_rerolls": 2
    }
  },
  "steps": {
    "brief":   { "status": "pending" },
    "script":  { "status": "pending" },
    "bible":   { "status": "pending" },
    "stills":  { "status": "pending", "shots": {} },
    "clips":   { "status": "pending", "shots": {} },
    "handoff": { "status": "pending" }
  }
}
```

Statuses: `pending`, `in_progress`, `in_review`, `approved`, `skipped`. Record who approved, when and how.

## Review pages

Visual steps are reviewed on a single HTML page at the episode root (`plates-review.html`, `stills-review.html`, `clips-review.html`). One row per shot or entity, with the picture or looping clip, the shot id and time range, what the shot should show, the voice-over over it, a **Needs fix** tick and a note box, and a **Copy fix list** button that copies lines like `E01-SC02-SH01: her expression reads as a smile; make it neutral`. Notes are saved in the browser under a key like `ai-video-<series>-<episode>-<step>-v1` that stays the same across rebuilds. Paste the fix list back to the assistant; it reworks only the flagged items and rebuilds the page.
